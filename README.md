---

![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white) 

---

**Infrastructure-as-code (IaC) written in Terraform** to provision resources (VPC, Subnets, Route Tables, EC2 Instances, etc.) in AWS.

## Use Case
This infrastructure is designed for deploying core networking and compute resources in AWS using Terraform. It provides a structured approach for creating a foundational VPC network and provisioning EC2 instances, serving as an excellent starting point for infrastructure automation on Amazon Web Services.

## Minimum Requirements
To build and execute this project, the following minimum requirements must be met:
- **Terraform:** Installed locally on the execution environment.
- **AWS Account:** An active AWS account.
- **IAM Role:** Create an IAM Role with the required policies (`VPCFullAccess`, `AmazonEC2FullAccess`, `AmazonS3FullAccess`, etc.) and attach it to the EC2 Instance where Terraform will be executed.

## Architecture
```mermaid
flowchart TD
    Internet([Internet])
    
    subgraph AWS ["AWS Region"]
        subgraph VPC ["VPC Configuration"]
            Subnet["Subnets"]
            RT["Route Tables"]
            EC2["EC2 Instances (Redhat)"]
            
            Subnet --- RT
            EC2 --- Subnet
        end
    end
    
    Internet <--> VPC
```

## Tech Stack
- **Infrastructure as Code:** Terraform
- **Cloud Provider:** Amazon Web Services (AWS)

## Features
- **Network Creation:** Base VPC, Subnets, and Route Table setups.
- **Compute Provisioning:** Launching and configuring Redhat EC2 Instances.
- **Automated Infrastructure:** Reproducible infrastructure building and destruction via code.

## Project Structure
```text
.
├── VPC/                        # VPC and related resource configurations
├── README.md                   # Project documentation
```

## Step-by-Step Execution Guide
Follow these steps to automatically deploy the infrastructure using manual Terraform commands:

### 1. Provision an Execution Environment
- Launch a Redhat EC2 Instance to use as a bastion/execution environment.
- Attach the created IAM Role with correct permissions to this EC2 Instance to avoid supplying explicit access keys.

### 2. Install Terraform
Run the following commands on your Redhat instance to install Terraform:
```bash
sudo yum install wget unzip -y
wget https://releases.hashicorp.com/terraform/0.12.26/terraform_0.12.26_linux_amd64.zip
sudo unzip terraform_0.12.26_linux_amd64.zip -d /usr/local/bin/

# Add path permanently for current user
echo 'export PATH="$PATH:/usr/local/bin"' >> ~/.bashrc
source ~/.bashrc
```

### 3. Clone the Repository
Open your terminal and clone the repository, then navigate into the project directory:
```bash
git clone https://github.com/mpandey95/Terraform_Scripts.git
cd Terraform_Scripts
```

### 4. Configure Variables
> [!IMPORTANT]  
> **Update Your Key Name in `variables.tf` file before executing terraform scripts.**

### 5. Deployment (Terraform)
Navigate to the module directory and execute standard Terraform commands to create the infrastructure:
```bash
# Initialise to install plugins
terraform init VPC/

# Validate terraform scripts
terraform validate VPC/

# Plan terraform scripts which will list resources which are going to be created
terraform plan VPC/

# Apply to create resources
terraform apply --auto-approve VPC/
```

## Cleanup Procedures
To cleanly remove all components and avoid AWS charges associated with the resources, run:
```bash
terraform destroy --auto-approve VPC/
```

---

**Manish Pandey** — Senior DevOps/Platform Engineer

### 🛠️ Technology Stack
#### ☁️ Cloud & Platforms
![GCP](https://img.shields.io/badge/GCP-Expert-blue?style=flat-square&logo=google-cloud)
![AWS](https://img.shields.io/badge/AWS-Expert-FF9900?style=flat-square&logo=amazon-aws)

#### ⚙️ Platform & DevOps
![Kubernetes](https://img.shields.io/badge/Kubernetes-Expert-blue?style=flat-square&logo=kubernetes)
![Docker](https://img.shields.io/badge/Docker-Expert-2496ED?style=flat-square&logo=docker)
![Terraform](https://img.shields.io/badge/Terraform-Advanced-7B42BC?style=flat-square&logo=terraform)
![Helm](https://img.shields.io/badge/Helm-Advanced-0F1689?style=flat-square&logo=helm)
![Ansible](https://img.shields.io/badge/Ansible-Expert-EE0000?style=flat-square&logo=ansible)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Expert-green?style=flat-square&logo=github-actions)

#### 🔐 Security & Ops
![IAM](https://img.shields.io/badge/IAM-Expert-red?style=flat-square)
![Networking](https://img.shields.io/badge/Networking-Advanced-blue?style=flat-square)
![Monitoring](https://img.shields.io/badge/Monitoring%20%26%20Logging-Expert-green?style=flat-square&logo=grafana)
![Secrets Management](https://img.shields.io/badge/Secrets%20Mgmt-Advanced-yellow?style=flat-square&logo=vault)

#### 🧑‍💻 Programming
![Python](https://img.shields.io/badge/Python-Advanced-3776AB?style=flat-square&logo=python)
![Bash](https://img.shields.io/badge/Bash-Advanced-4EAA25?style=flat-square&logo=gnu-bash)
![YAML](https://img.shields.io/badge/YAML-Advanced-CB171E?style=flat-square)

#### 💾 Database
![SQL](https://img.shields.io/badge/SQL-Advanced-CC2927?style=flat-square&logo=mysql)
![MongoDB](https://img.shields.io/badge/MongoDB-Advanced-13AA52?style=flat-square&logo=mongodb)

### Connect With Me
- **GitHub:** [@mpandey95](https://github.com/mpandey95)
- **LinkedIn:** [manish-pandey95](https://linkedin.com/in/manish-pandey95)
- **Email:** <mnshkmrpnd@gmail.com>

### License
See **LICENSE** | Support: [GitHub](https://github.com/mpandey95) • [LinkedIn](https://linkedin.com/in/manish-pandey95)
