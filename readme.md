# AWS Infrastructure Automation with Terraform, Ansible & Docker

A hands-on DevOps project focused on automating AWS infrastructure provisioning and application deployment.

The project uses **Terraform** to provision AWS resources, including a VPC, subnet, internet gateway, route table, security group, and EC2 instance. **Ansible** is then used to connect to the EC2 instance over SSH, install and configure Docker and deploy containerized applications using Docker Compose.

The deployment includes Nginx and Redis running in separate containers, communicating through a custom Docker network.

## Technologies Used

- **AWS:** Cloud infrastructure (EC2, VPC, Subnets, Security Groups, Internet Gateway)
- **Terraform:** Infrastructure as Code (IaC)
- **Ansible:** Configuration management and automation
- **Docker:** Containerization
- **Docker Compose:** Multi-container application deployment
- **Nginx:** Web server
- **Redis:** In-memory data store
- **Linux:** Server administration and configuration

## Project Objectives

- Automate AWS infrastructure provisioning using Terraform.
- Configure and manage EC2 instances using Ansible.
- Automate Docker installation and configuration.
- Deploy and manage multiple containers using Docker Compose.
- Establish communication between containers using Docker networking.
- Practice infrastructure automation and repeatable deployment workflows.

## Prerequisites

- AWS account with permissions to create VPC, EC2, networking, and key pair resources
- AWS CLI configured (`aws configure`) or AWS credentials available in your environment
- Terraform installed
- Ansible installed
- Docker Hub account (used by the playbook for `docker login`)
- SSH key pair available locally
- Linux/macOS shell (or equivalent terminal)

## Project Structure

```text
.
├── readme.md
├── .gitignore
├── deploy-docker-new-user.yaml
├── ansible/
│   ├── ansible.cfg
│   ├── deploy-docker-ec2-user.yaml
│   ├── docker-compose.yaml
│   ├── hosts
│   └── project-vars
└── terraform/
    ├── .terraform.lock.hcl
    ├── main.tf
    ├── providers.tf
    ├── terraform.tfstate
    ├── terraform.tfstate.backup
    └── terraform.tfvars
```

## Architecture / Workflow

```text
Local Machine
  ├── Terraform
  │    └── Provisions AWS infrastructure
  │         ├── VPC
  │         ├── Subnet
  │         ├── Internet Gateway
  │         ├── Route Table
  │         ├── Security Group (22, 8080)
  │         └── EC2 Instance (Amazon Linux 2023)
  │
  └── Ansible (SSH)
       └── Configures EC2 instance
            ├── Installs Docker
            ├── Installs Docker Compose plugin
            ├── Configures Docker user/group
            └── Deploys Docker Compose app
                 ├── Nginx container (host port 8080 -> container port 80)
                 └── Redis container (persistent volume)
                      └── Both on shared Docker network: app-network
```

## Setup and Configuration

1. Clone the repository and move into the project directory.
2. Configure AWS credentials for Terraform.
3. Create/update Terraform variables in `terraform/terraform.tfvars`.
4. Provision infrastructure with Terraform.
5. Get the EC2 public IP from Terraform output.
6. Update `ansible/hosts` with the EC2 public IP and SSH key path.
7. Update `ansible/project-vars` with Docker Hub credentials (prefer Ansible Vault).
8. Run the selected Ansible playbook.
9. Verify the deployment in a browser or with `curl`.

## Terraform Variable Definitions / Examples

Defined in `terraform/main.tf`:

- `vpc_cidr_block` - CIDR block for the VPC
- `subnet_cidr_block` - CIDR block for the subnet
- `avail_zone` - AWS availability zone
- `environment` - environment name/tag prefix (e.g., `dev`)
- `ip` - your public IP in CIDR format for SSH access (e.g., `x.x.x.x/32`)
- `instance_type` - EC2 instance type (e.g., `t3.micro`)
- `key_name` - AWS key pair name
- `public_key_location` - local path to your SSH public key

Example `terraform/terraform.tfvars`:

```hcl
vpc_cidr_block       = "10.0.0.0/16"
subnet_cidr_block    = "10.0.10.0/24"
avail_zone           = "us-east-1a"
environment          = "dev"
ip                   = "YOUR_PUBLIC_IP/32"
instance_type        = "t3.micro"
key_name             = "server-key"
public_key_location  = "/path/to/your/id_rsa.pub"
```

## Terraform Commands

Run from the `terraform/` directory:

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

To destroy resources:

```bash
terraform destroy
```

Useful output after apply:

```bash
terraform output
terraform output ec2_public_ip
```

## Ansible Inventory / SSH Configuration

Inventory file: `ansible/hosts`

```ini
[docker_server]
<EC2_PUBLIC_IP> ansible_ssh_private_key_file=/path/to/your/private_key ansible_user=ec2-user
```

Ansible config: `ansible/ansible.cfg`

```ini
[defaults]
host_key_checking = False
inventory = hosts
```

Notes:
- Use the **private** SSH key file for `ansible_ssh_private_key_file`.
- Ensure key permissions are restrictive (for example, `chmod 400 ~/.ssh/id_rsa`).
- If you run Ansible from the repository root, pass the inventory path explicitly or update the inventory path accordingly.

## Ansible Secrets / Variables Setup

The playbooks load variables from `ansible/project-vars`:

```yaml
docker_password: <your_docker_hub_password_or_token>
```

Recommended (Ansible Vault):

```bash
ansible-vault encrypt ansible/project-vars
ansible-vault edit ansible/project-vars
```

When using an encrypted vars file, run playbooks with `--ask-vault-pass` (or a vault password file).

## Playbook Usage

Available playbooks:

- `ansible/deploy-docker-ec2-user.yaml` - installs Docker/Compose, adds `ec2-user` to docker group, copies compose file, logs in to Docker Hub, starts containers.
- `deploy-docker-new-user.yaml` - installs Docker, creates a new user (`riley`), installs Docker Compose for that user, copies compose file, logs in to Docker Hub, starts containers.

Run from the `ansible/` directory (uses `ansible.cfg` inventory setting):

```bash
cd ansible
ansible-playbook deploy-docker-ec2-user.yaml
```

Run the new-user playbook from the repository root:

```bash
ansible-playbook -i ansible/hosts deploy-docker-new-user.yaml
```

If `project-vars` is encrypted:

```bash
ansible-playbook deploy-docker-ec2-user.yaml --ask-vault-pass
ansible-playbook -i ansible/hosts deploy-docker-new-user.yaml --ask-vault-pass
```

## Deployment Verification / Access

1. Get the EC2 public IP:
   ```bash
   cd terraform
   terraform output ec2_public_ip
   ```
2. Open Nginx in a browser:
   ```text
   http://<EC2_PUBLIC_IP>:8080
   ```
3. Verify containers on the EC2 instance:
   ```bash
   ssh -i /path/to/private_key ec2-user@<EC2_PUBLIC_IP>
   docker ps
   docker compose ps
   ```

## Expected Outputs / Results

- Terraform provisions AWS networking and an EC2 instance.
- Terraform outputs include:
  - `aws_ami_id`
  - `ec2_public_ip`
- Ansible installs Docker and Docker Compose on the EC2 instance.
- Docker Compose starts:
  - `nginx-server` (Nginx) exposed on port `8080`
  - `redis-server` (Redis) with a persistent Docker volume (`redis-data`)
- Nginx and Redis run on the same custom Docker network (`app-network`).

## Cleanup / Teardown

1. (Optional) Stop containers on the EC2 host:
   ```bash
   docker compose -f /home/ec2-user/docker-compose.yaml down
   ```
2. Destroy Terraform-managed infrastructure:
   ```bash
   cd terraform
   terraform destroy
   ```

## Security Notes

- Do not commit secrets. `ansible/project-vars` currently contains a plaintext Docker password and should be encrypted with Ansible Vault or replaced with a secret manager/CI secret.
- Do not commit Terraform state files (`terraform.tfstate`, `terraform.tfstate.backup`) to version control; they may contain sensitive data. Use a remote backend with proper access controls.
- Restrict SSH access (`ip` variable) to your own public IP (`/32`) only.
- Avoid hardcoding public IPs, usernames, and local key paths in inventory files; use placeholders or generated inventory.
- The Ansible inventory should reference a private SSH key, not a `.pub` file.
- Review `.gitignore` to ensure state files, tfvars, and secret files are excluded before pushing.

## Troubleshooting

- **SSH connection fails:** confirm EC2 public IP, security group allows port `22` from your IP, and the correct private key is used.
- **Ansible host unreachable:** verify `ansible/hosts` values (`ansible_user`, key path, IP) and instance is running.
- **Docker permission denied:** reconnect SSH session after group changes or rerun the playbook (the `ec2-user` playbook includes `reset_connection`).
- **Port 8080 not accessible:** confirm security group ingress allows `8080`, container is running (`docker ps`), and you are using the EC2 public IP.
- **Terraform apply fails:** validate AWS credentials/region, variable values, and AMI/key pair settings.
- **Docker login fails:** verify Docker Hub credentials in `ansible/project-vars` and use a token/password that is valid.

## License

No license file is currently included in this repository. Add a `LICENSE` file (for example, MIT) if you plan to share or reuse this project publicly.
