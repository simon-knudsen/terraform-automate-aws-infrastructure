# Automating AWS Infrastructure with Terraform

**One `terraform apply` turns an empty AWS account into a live containerized app on EC2, or into a production-style EKS cluster with three worker nodes.**

## Overview

Infrastructure that is clicked together in the AWS console is slow to build and hard to repeat. Every environment ends up slightly different, changes can't be reviewed, and the knowledge leaves with the person who built it.

This project replaces that with Infrastructure as Code. The whole environment lives in Terraform files in Git, so it can be reviewed with `terraform plan`, recreated identically and torn down when it isn't needed. I built it in four iterations, each one adding a capability: a single server, then reusable modules, then a Kubernetes cluster, then a CI/CD pipeline.

## How it works

1. **Configure:** environment-specific values (CIDR blocks, availability zone, instance type, my IP) live in `terraform.tfvars`, not in the code.
2. **Review:** `terraform plan` shows exactly what will be created or changed before anything happens.
3. **Provision:** `terraform apply` builds the network (VPC, subnet, internet gateway, route table, security group), then the compute (latest Amazon Linux 2023 AMI, SSH key pair, EC2 instance).
4. **Deploy:** on first boot, a `user_data` entry script installs Docker and starts an nginx container, which is then reachable on `http://<public-ip>:8080`.
5. **Tear down:** `terraform destroy` removes everything, so the environment only costs money while it is in use.

![Architecture overview](images/overview.png)

_Architecture: VPC, subnet, route table and security group behind an internet gateway._

## Tech stack

| Category | Tools |
| --- | --- |
| Infrastructure as Code | Terraform, Terraform Registry modules (VPC, EKS) |
| Cloud | AWS VPC, EC2, EKS, IAM, NAT Gateway, Internet Gateway, Security Groups |
| Containers | Docker, Kubernetes, kubectl |
| OS and scripting | Amazon Linux 2023, Bash |
| CI/CD | Jenkins |
| Version control | Git, feature branches |

## Results

- **One command from nothing to a running app:** `terraform apply` creates the network, firewall, server and a container on a public IP.
- **No manual server setup:** Docker is installed and the container is started automatically on boot.
- **Repeatable and disposable:** the environment can be destroyed and recreated identically.
- **Kubernetes at scale:** the EKS version creates 62 resources, with three Ready worker nodes spread across three availability zones.
- **Secure and cheap by default:** SSH is restricted to my IP, and every instance uses a free-tier-friendly size.

## Project iterations

### 1. [EC2 + Docker](../../tree/master)

**Goal:** provision a complete AWS environment and deploy a Docker container to it with no manual steps.

- Built a VPC, subnet, internet gateway, route table and a security group that allows SSH only from my IP and opens port 8080
- Looked up the latest Amazon Linux 2023 AMI with a data source and launched a `t3.micro` EC2 instance with a public IP
- Used a `user_data` entry script (`entry-script.sh`) to install Docker and start nginx on boot

![Terraform resources created](images/terraform-resources-created.png)

_Terraform creating the VPC and subnet._

![VPC](images/vpc.png)

_The VPC in the AWS console._

![Subnet](images/subnet.png)

_The subnet inside the VPC._

![Internet Gateway](images/internet-gateway.png)

_The internet gateway attached to the VPC._

![Route Table](images/route-table.png)

_The route table sending traffic to the internet gateway._

![Security Group](images/security-group.png)

_The security group with SSH and port 8080 rules._

![Terraform EC2 instance](images/terraform-ec2-instance.png)

_Terraform creating the EC2 instance._

![EC2 instance running](images/aws-ec2-instance-created.png)

_The EC2 instance running with all status checks passed._

![Docker container running](images/docker-container.png)

_The nginx container running on the server, started by the entry script._

![nginx reachable on public IP](images/site-public-ip.png)

_The app live on the server's public IP._

### 2. [Modules](../../tree/feature/modules)

**Goal:** turn the single `main.tf` into reusable building blocks.

- **Root module** creates the VPC, calls the child modules and passes in values from `terraform.tfvars`
- **`subnet` module** holds the subnet, internet gateway and route table. **`webserver` module** holds the security group, AMI lookup, key pair and EC2 instance
- Modules are wired together through outputs and inputs: the VPC ID goes into both modules, the subnet ID goes into `webserver`, and the instance's public IP is printed by the root module

![Module overview](images/moduels-overview.png)

_Module structure: the root module calls the `webserver` and `subnet` modules._

![Project structure with modules](images/modules.png)

_Folder structure: each child module lives in its own folder under `modules/`._

### 3. [EKS](../../tree/feature/eks)

**Goal:** provision a Kubernetes cluster that is ready to run applications.

- Built the network with the official AWS VPC module: public and private subnets across all availability zones in `eu-central-1`, plus a NAT gateway
- Built the cluster with the official AWS EKS module: Kubernetes 1.37, a public API endpoint, and a managed node group of three `t3.micro` instances in the private subnets
- Enabled the CoreDNS, kube-proxy, VPC CNI and EKS Pod Identity Agent add-ons

![EKS architecture](images/eks-architecture.png)

_Architecture: the EKS control plane and worker nodes spread across three availability zones in a VPC._

![Terraform plan](images/eks-terraform-plan.png)

_Terraform plan: 62 resources to add._

![Terraform apply complete](images/eks-apply-complete.png)

_Terraform apply complete with all 62 resources created._

![EKS cluster active](images/eks-cluster-active.png)

_The `myapp-eks-cluster` cluster active in the EKS console._

![VPC created](images/eks-vpc.png)

_The `myapp-vpc` VPC created by Terraform._

![EC2 instances](images/eks-ec2-instances.png)

_The worker nodes as EC2 instances, one in each availability zone._

![EKS nodes](images/eks-nodes.png)

_Three worker nodes in the cluster, all with status Ready._

![Kubernetes workloads](images/eks-workloads.png)

_System pods running in the cluster, including CoreDNS, kube-proxy and the VPC CNI._

![kubectl get node](images/eks-kubectl-nodes.png)

_`kubectl get node` confirming the three worker nodes are Ready._

### 4. [CI/CD with Jenkins ↗](https://github.com/simon-knudsen/terraform-cicd)

**Goal:** make infrastructure provisioning part of the delivery pipeline.

- Added a Terraform provisioning stage to a Jenkins pipeline that builds the app, provisions the EC2 server and deploys to it
- Kept in a separate repository, linked in the heading above

## Key design decisions and trade-offs

| Decision | Why | Trade-off |
| --- | --- | --- |
| Terraform instead of the AWS console | Setup is versioned in Git and reviewable with `terraform plan` | Learning curve, and the state file has to be managed |
| Configure the VPC's default route table and security group | Same result with fewer resources and no unused leftovers | Less explicit than dedicated resources |
| AMI data source instead of a hardcoded ID | Works in any region and always gets the latest patched image | A new release can change the server on the next apply |
| `user_data` entry script with `user_data_replace_on_change` | Server is ready on boot, and script changes produce a fresh server instead of being silently ignored | Any script change replaces the instance and gives it a new public IP |
| Split the code into `subnet` and `webserver` modules | Reusable for other environments, and network and server can change independently | More files and wiring between modules |
| Official registry modules for the VPC and EKS | Battle-tested defaults instead of 60+ hand-written resources | Less control, and module versions must be tracked |
| EKS worker nodes in private subnets behind one NAT gateway | Nodes aren't directly reachable from the internet | A single NAT gateway is a single point of failure |
| `t3.micro` instances | Free-tier friendly | Very little capacity for real workloads |
| Local Terraform state | Simple for a solo project | Not safe for a team, with no locking or shared history |
| Single availability zone for the EC2 version | Simple and cheap | An outage in that zone takes the app down |
| Public EKS API endpoint and plain HTTP on port 8080 | Easy access while learning | Larger attack surface, and no TLS |

## Challenges and lessons learned

- **The AMI filter picked the wrong OS.** `amzn2-ami-kernel-*` matched Amazon Linux 2, not 2023. Each AL2023 release also ships several kernel variants with the same creation time, so `most_recent = true` can't choose between them. I pinned the filter to the 6.18 kernel to get a predictable result.
- **Indentation broke the `user_data` script.** In a `<<EOF` heredoc, indentation pushed `#!/bin/bash` off the start of the file, and AWS skipped the script without an error. Moving it to `entry-script.sh` fixed it and made it easier to edit.
- **Networking is most of the work.** The EC2 instance is a few lines. Most of the code is the VPC, subnet, gateway, routing and firewall that make it reachable.
- **Terraform works out the order.** References between resources (such as `aws_vpc.myapp-vpc.id`) tell Terraform to create the VPC before the subnet and the gateway before the route.
- **`user_data` only runs on first boot.** Changing the script does nothing to a running server unless the instance is replaced.
- **Free tier depends on the instance type, not the image.**
- **EKS needs specific subnet tags** (`kubernetes.io/role/elb` and `internal-elb`) so Kubernetes can find where to place load balancers.
- **Cluster access isn't automatic.** `enable_cluster_creator_admin_permissions` is needed so the IAM identity that created the cluster can use `kubectl`.

## Next steps: path to production

| Area | Today | Production |
| --- | --- | --- |
| State | Local state file | Remote state in S3 with state locking |
| Availability | One AZ (EC2), single NAT gateway (EKS) | Multiple AZs and one NAT gateway per AZ |
| Traffic | Plain HTTP on port 8080 | Application Load Balancer with HTTPS |
| Server access | SSH on port 22 | AWS Systems Manager Session Manager, with no open SSH port |
| Container resilience | `docker run` on first boot only | `systemctl enable docker` and `docker run -d --restart unless-stopped` |
| Variables | Untyped variables | Typed variables with descriptions and validation |
| Environments | One environment | dev, staging and prod built from the same modules |
| EKS API endpoint | Public | Private, or restricted to known IP ranges |
