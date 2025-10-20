
---

# 🧩 Ad-Hoc Automation on Azure — Terraform + Ansible

A cloud automation project demonstrating how to **deploy a static website to multiple Azure Linux VMs** using **Ansible multi-play playbooks**. This project focuses on configuration and orchestration — leveraging infrastructure that was provisioned in a previous project.

**Note:** The Azure VMs for this task were **already deployed** in [this repository](https://github.com/lakunzy7/adhoc-azure-automation). Learners can reuse that infrastructure to follow along, or provision their own VMs if desired.

---

## 🧠 Overview

This project uses **Ansible** to:

* Install and configure **Nginx** on multiple web servers
* Deploy a **custom static website**
* Verify the deployment automatically on all servers

By reusing the pre-provisioned VMs, learners can focus directly on **automation with Ansible**, saving time and avoiding repetitive setup tasks.

**Project Highlights:**

* Multi-server website deployment using Ansible
* Automated Nginx installation and configuration
* Idempotent playbooks (safe to rerun without breaking)
* Verification of HTTP responses on all servers

---

## 🏗️ Architecture

### Azure Infrastructure Overview

The VMs were deployed in a previous project using Terraform. Here's a summary:

```
Azure Subscription (Free Tier)
│
└── Resource Group: adhoc-rg
    ├── Virtual Network: adhoc-vnet
    │   ├── Subnet: adhoc-subnet
    │   │   ├── web01 (Web Server)
    │   │   ├── web02 (Web Server)
    │   │   └── web03 (Web Server)
    │   │
    │   └── Public IPs (3)
    │
    └── Network Security Group: adhoc-nsg
        ├── Allow SSH (22)
        ├── Allow HTTP (80)
        └── Allow HTTPS (443)
```

**Note:** If you want to provision your own VMs instead of reusing the existing ones, see [VM Provisioning Repo](https://github.com/lakunzy7/adhoc-azure-automation).

---

## 💻 Tech Stack

* **Configuration Management:** Ansible
* **Cloud Platform:** Microsoft Azure (Free Tier)
* **Operating System:** Ubuntu 22.04 LTS
* **Web Server:** Nginx

---

## 📂 Project Structure

```
adhoc-ansible/
│
├── ansible/
│   ├── site.yml           # Main playbook (install, deploy, verify)
│   └── inventory.ini      # Custom inventory with VM IPs
│
├── files/
│   └── index.html         # Static website file to deploy
│
└── screenshots/           # Deployment screenshots
```

---

## ⚡ Getting Started

### Prerequisites

* Azure VMs (reuse [adhoc-azure-automation](https://github.com/lakunzy7/adhoc-azure-automation))
* Passwordless SSH configured for `azureuser`
* Ansible installed on your control node

### Inventory Configuration

Create `ansible/inventory.ini` using the VM IPs from the linked repository:

```ini
[webservers]
web01 ansible_host=<ip_from_repo>
web02 ansible_host=<ip_from_repo>
web03 ansible_host=<ip_from_repo>

[all:vars]
ansible_user=azureuser
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

---

## ⚙️ Deployment

Run the playbook to deploy the website:

```bash
ansible-playbook site.yml -i ansible/inventory.ini
```

This will:

1. Install and configure **Nginx** on all webservers
2. Deploy `index.html` to `/var/www/html`
3. Reload Nginx if necessary
4. Verify that each server responds with HTTP 200

---

## 🖼️ Screenshots

All screenshots are stored in `/screenshots`, including:

* Ansible playbook execution
* Nginx service status
* Website live on all servers

---

## 🌟 Key Features

* End-to-end multi-server automation with **Ansible**
* Reusable infrastructure from a prior Terraform project
* Idempotent and safe-to-run playbooks
* Automated verification of deployment

---

## 💬 Reflection

By reusing pre-provisioned VMs, this project emphasizes **configuration automation** rather than infrastructure provisioning. Ad-hoc and playbook-driven automation simplifies repetitive tasks, ensures consistency, and is scalable to more servers without additional effort.

---

## 🧹 Cleanup

No need to destroy VMs if reusing the existing infrastructure.
If you provisioned your own VMs, you can clean up with Terraform:

```bash
terraform destroy -auto-approve
```

---

## 🤝 Contributing

Contributions are welcome. Open an issue or submit a pull request for improvements.

---

## 📜 License

This project is for **educational and portfolio purposes only**.

---

## 📚 Resources

* [Terraform Azure Provider Documentation](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs)
* [Azure Virtual Network Overview](https://docs.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview)
* [Ansible Ad-Hoc Commands](https://docs.ansible.com/ansible/latest/user_guide/intro_adhoc.html)

---

**Author:** Owofola Olakunle (Lakunzy)
**Project Type:** DevOps Infrastructure Automation
**Platform:** Microsoft Azure (Free Tier)
**Date:** October 2025
[Ansible Ad-Hoc Commands](https://docs.ansible.com/ansible/latest/user_guide/intro_adhoc.html)
**YouTube Channel:** [CyberLab Chronicles](https://www.youtube.com/@CyberLabChronicles)

---
