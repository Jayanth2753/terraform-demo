Terraform + Docker: Nginx Container Provisioning
📌 Project Overview
This project demonstrates how to provision a Docker container running Nginx using Terraform.
It follows Infrastructure as Code (IaC) principles to automate the creation, configuration, and destruction of containers — replacing manual Docker commands.

🛠 Tools & Technologies
Terraform → Infrastructure as Code tool.

Docker → Containerization platform.

Nginx → Web server for testing.

Windows PowerShell / Git Bash → For executing commands.

📂 Project Structure
bash
Copy
Edit
terraform-docker/
│── main.tf       # Terraform configuration file
│── README.md     # Documentation
│── screenshots/  # Folder to store images
🧾 Terraform Configuration (main.tf)
hcl
Copy
Edit
terraform {
  required_providers {
    docker = {
      source = "kreuzwerker/docker"
      version = "~> 3.0.1"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name = "nginx:latest"
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.latest
  name  = "nginx_server"
  ports {
    internal = 80
    external = 8080
  }
}
🚀 How to Run the Project
1️⃣ Prerequisites
Install Docker Desktop and keep it running.

Install Terraform from terraform.io.

Check installation:

bash
Copy
Edit
docker -v
terraform -v
2️⃣ Setup Project
bash
Copy
Edit
mkdir terraform-docker
cd terraform-docker
Create the main.tf file and paste the above code inside it.

3️⃣ Initialize Terraform
bash
Copy
Edit
terraform init
4️⃣ Preview Changes
bash
Copy
Edit
terraform plan
5️⃣ Apply Configuration
bash
Copy
Edit
terraform apply -auto-approve
6️⃣ Verify Nginx
bash
Copy
Edit
docker ps
Open browser → http://localhost:8080 (you should see Nginx welcome page)

7️⃣ Destroy Infrastructure
bash
Copy
Edit
terraform destroy -auto-approve
📸 Screenshots

terraform init output.
<img width="1035" height="368" alt="image" src="https://github.com/user-attachments/assets/db660d86-cf02-4843-b512-bf479cb80435" />

terraform apply output.
<img width="865" height="992" alt="image" src="https://github.com/user-attachments/assets/eb484fd6-6e12-431a-8542-20f254bca611" />

Browser window showing the Nginx welcome page.
<img width="1917" height="921" alt="image" src="https://github.com/user-attachments/assets/6fc1aa7f-efa7-403f-984e-450b2785a5c0" />


terraform-docker/
│── main.tf
│── README.md
│── screenshots/
    ├── terraform-init.png
    ├── terraform-apply.png
    ├── docker-ps.png
    ├── nginx-browser.png
📖 Concepts Learned
Using Terraform with Docker provider.

Infrastructure as Code basics.

Container lifecycle automation.

Terraform state management.
