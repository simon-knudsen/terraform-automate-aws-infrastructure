# Complete CI/CD Pipeline with Terraform

An Infrastructure as Code (IaC) project that automates the provisioning of AWS infrastructure using Terraform, from a single EC2 instance to a managed Kubernetes cluster on AWS EKS.

The project demonstrates how to build repeatable cloud infrastructure, organize Terraform code into reusable modules and integrate infrastructure provisioning into a Jenkins CI/CD pipeline. It was developed through four iterations, gradually introducing more advanced infrastructure and automation.

## 🛠️ Technologies

| Category | Technologies |
|---|---|
| Infrastructure as Code | Terraform, Terraform Registry Modules |
| Cloud | AWS VPC, EC2, EKS, IAM |
| Networking | Subnets, Internet Gateway, NAT Gateway, Route Tables, Security Groups |
| Containers | Docker, Kubernetes |
| CI/CD | Jenkins |
| Operating System | Amazon Linux 2023 |
| Scripting | Bash, Shell |
| Version Control | Git, GitHub |

## ✨ Features

- **Infrastructure as Code:** Defines AWS infrastructure using Terraform instead of manual console configuration.
- **Automated provisioning:** Creates networking resources, EC2 instances and Kubernetes clusters using `terraform apply`.
- **Reusable modules:** Organizes infrastructure into reusable Terraform modules.
- **Automated server configuration:** Uses EC2 user data to install Docker and start an NGINX container during initial boot.
- **Managed Kubernetes:** Provisions an AWS EKS cluster with three worker nodes across three availability zones.
- **Network isolation:** Places EKS worker nodes in private subnets behind a NAT Gateway.
- **Infrastructure planning:** Uses `terraform plan` to review infrastructure changes before applying them.
- **CI/CD integration:** Integrates Terraform provisioning into a Jenkins pipeline to automate infrastructure deployment.

## ⚙️ The Process

The project was developed in four iterations, gradually introducing reusable infrastructure, Kubernetes and CI/CD automation.

### 🔄 Infrastructure Overview

Terraform manages the AWS infrastructure through configuration files stored in Git.

The provisioning process follows five steps:

1. **Configure:** Define environment-specific values such as CIDR blocks, availability zones, instance types and IP addresses in `terraform.tfvars`.
2. **Initialize:** Run `terraform init` to initialize Terraform and download the required providers and modules.
3. **Review:** Run `terraform plan` to review the resources Terraform intends to create or change.
4. **Provision:** Run `terraform apply` to create the AWS infrastructure.
5. **Tear Down:** Run `terraform destroy` to remove the provisioned resources when they are no longer needed.

<!-- NEW DIAGRAM: Save as images/terraform-infrastructure-architecture.png -->

![Terraform infrastructure architecture](images/terraform-infrastructure-architecture.png)

_Overview of the AWS infrastructure provisioned using Terraform._

---

### 🚀 Iteration 1 – Provision EC2 with Docker

The initial goal was to provision a complete AWS environment and deploy a containerized application without manually configuring the infrastructure.

- Created a VPC, subnet, Internet Gateway and route table.
- Configured a security group allowing SSH access only from my IP address and application traffic on port 8080.
- Used a Terraform data source to retrieve the latest Amazon Linux 2023 AMI.
- Provisioned a `t3.micro` EC2 instance with a public IP address.
- Used an EC2 `user_data` entry script (`entry-script.sh`) to install Docker and start an NGINX container automatically on boot.

![Terraform resources created](images/terraform-resources-created.png)

_Terraform provisioning the AWS networking resources._

![EC2 instance running](images/aws-ec2-instance-created.png)

_The EC2 instance running with all status checks passed._

![Docker container running](images/docker-container.png)

_The NGINX container running on the EC2 instance, started by the entry script._

![Application accessible through public IP](images/site-public-ip.png)

_The application accessible through the EC2 instance's public IP address._

---

### 🧩 Iteration 2 – Introduce Reusable Terraform Modules

The second iteration focused on improving the Terraform code structure by splitting the infrastructure into reusable modules.

- Refactored the original `main.tf` into a root module and separate child modules.
- Created a `subnet` module containing the subnet, Internet Gateway and route table.
- Created a `webserver` module containing the security group, AMI lookup, key pair and EC2 instance.
- Used module inputs and outputs to connect the different infrastructure components.
- Moved environment-specific configuration into `terraform.tfvars`.

![Terraform module overview](images/moduels-overview.png)

_The root module calling the reusable `subnet` and `webserver` modules._

![Terraform project structure](images/modules.png)

_Project folder structure with each child module organized in its own directory._

---

### ☸️ Iteration 3 – Provision a Kubernetes Cluster with AWS EKS

The third iteration expanded the infrastructure from a single EC2 instance to a managed Kubernetes cluster.

- Used the official AWS VPC Terraform module to provision public and private subnets across three availability zones in `eu-central-1`.
- Configured an Internet Gateway and NAT Gateway for network connectivity.
- Used the official AWS EKS Terraform module to provision a managed Kubernetes cluster.
- Created a managed node group with three `t3.micro` worker nodes in private subnets.
- Enabled CoreDNS, kube-proxy, VPC CNI and EKS Pod Identity Agent add-ons.
- Configured cluster creator administrator permissions to allow access through `kubectl`.

![Terraform EKS apply complete](images/eks-apply-complete.png)

_Terraform successfully provisioning all 62 infrastructure resources._

![EKS worker nodes](images/eks-nodes.png)

_Three EKS worker nodes running with status Ready._

![Kubernetes workloads](images/eks-workloads.png)

_System pods running in the cluster, including CoreDNS, kube-proxy and the VPC CNI._

---

### 🔄 Iteration 4 – CI/CD with Jenkins

The final iteration introduced CI/CD automation to make infrastructure provisioning part of the application delivery process.

The goal was to connect application builds, infrastructure provisioning and application deployment through Jenkins.

- Automatically incremented the application version with Maven at the start of each build, so every Docker image gets a unique tag.
- Added a Terraform provisioning stage to a Jenkins pipeline.
- Integrated Terraform with the application build process.
- Automated EC2 infrastructure provisioning through the pipeline.
- Automated application deployment to the provisioned EC2 server.
- Committed the version bump back to GitHub at the end of the pipeline.

The Jenkins pipeline is implemented in a separate repository: [terraform-cicd](https://github.com/simon-knudsen/terraform-cicd).

<!-- NEW DIAGRAM: Save as images/terraform-cicd-architecture.png -->

![Terraform CI/CD architecture](images/terraform-cicd-architecture.png)

_High-level overview of the Jenkins pipeline integrating application builds, Terraform provisioning and deployment to EC2._

## 📚 What I Learned

During this project, I gained practical experience with Infrastructure as Code, AWS networking, reusable Terraform modules and infrastructure automation.

**Terraform and Infrastructure as Code:**

- Writing Terraform configuration files to provision AWS infrastructure.
- Using Terraform providers, resources, data sources, variables, outputs and modules.
- Understanding how Terraform determines resource dependencies and creation order.
- Using `terraform plan`, `terraform apply` and `terraform destroy`.
- Structuring infrastructure code into reusable modules.

**AWS and Networking:**

- Building VPCs, subnets, Internet Gateways and NAT Gateways.
- Configuring route tables and security groups.
- Provisioning EC2 instances using Terraform.
- Understanding public and private subnets and network connectivity.
- Deploying managed Kubernetes clusters using AWS EKS.

**Kubernetes and Containers:**

- Provisioning EKS clusters and managed node groups.
- Understanding the relationship between the EKS control plane and worker nodes.
- Configuring Kubernetes networking and cluster add-ons.
- Working with Docker and deploying containerized applications.

**Automation and CI/CD:**

- Using EC2 user data to automate server configuration.
- Integrating Terraform into Jenkins pipelines.
- Automating infrastructure provisioning and application deployment.
- Using Git branches to develop and manage different project iterations.
