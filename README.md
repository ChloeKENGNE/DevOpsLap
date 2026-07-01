  AutoLinux Factory

> **A complete DevOps project to provision, configure and automate Linux infrastructure on AWS using OpenTofu, Ansible and GitHub Actions.**

---

## 📖 Overview

AutoLinux Factory is an end-to-end DevOps project designed to automate the deployment and configuration of Linux servers on AWS.

The project follows **Infrastructure as Code (IaC)** and **Configuration as Code** principles while applying **Agile Scrum** practices throughout the development lifecycle.

The objective is to simulate a real-world DevOps environment by combining cloud infrastructure provisioning, server configuration management, CI/CD automation and technical documentation.

---

##  Objectives

* Provision AWS infrastructure using OpenTofu
* Configure Linux servers with Ansible
* Automate deployments using GitHub Actions
* Apply Infrastructure as Code best practices
* Follow an Agile Scrum workflow
* Build a production-like DevOps project

---

## Technology Stack

| Category                 | Technology     |
| ------------------------ | -------------- |
| Operating System         | Ubuntu (WSL2)  |
| Cloud Provider           | AWS            |
| Infrastructure as Code   | OpenTofu       |
| Configuration Management | Ansible        |
| Version Control          | Git & GitHub   |
| CI/CD                    | GitHub Actions |
| Scripting                | Bash & Python  |
| Methodology              | Agile Scrum    |

---

## 📁 Project Structure

```text
autolinux-factory/
│
├── ansible/
│   ├── inventories/
│   ├── playbooks/
│   ├── roles/
│   ├── group_vars/
│   └── host_vars/
│
├── opentofu/
│   ├── modules/
│   ├── environments/
│   └── providers/
│
├── scripts/
├── tests/
├── docs/
├── .github/
│   └── workflows/
│
├── Makefile
├── README.md
└── .gitignore
```

---

##  High-Level Architecture

```text
                 GitHub
                    │
                    │
          GitHub Actions (CI/CD)
                    │
        ┌───────────┴───────────┐
        │                       │
   OpenTofu                Ansible
        │                       │
        └───────────┬───────────┘
                    │
                   AWS
                    │
              EC2 Linux Servers
```

---

##  Getting Started

### Clone the repository

```bash
git clone https://github.com/ChloeKENGNE/DevOpsLap
cd autolinux-factory
```

### Prerequisites

* Ubuntu (WSL2)
* Git
* Python 3
* Ansible
* AWS CLI
* OpenTofu
* AWS Account

---

##  Project Roadmap

### Sprint 0 — Development Environment

* Environment setup
* Git configuration
* Python installation
* Ansible installation
* AWS CLI configuration
* SSH authentication

### Sprint 1 — Project Foundation

* Repository initialization
* Project architecture
* Documentation

### Sprint 2 — Infrastructure as Code

* Configure OpenTofu
* Create AWS networking
* Provision EC2 instances

### Sprint 3 — Configuration Management

* Create Ansible inventory
* Develop reusable roles
* Configure Linux servers

### Sprint 4 — Continuous Integration

* Configure GitHub Actions
* Run automated validation
* Execute infrastructure checks

### Sprint 5 — Continuous Deployment

* Deploy infrastructure automatically
* Configure servers after provisioning
* End-to-end automation

---

##  Learning Objectives

This project demonstrates practical experience with:

* Linux System Administration
* Infrastructure as Code
* Configuration Management
* Cloud Computing (AWS)
* CI/CD Pipelines
* Git Workflow
* Agile Scrum
* DevOps Best Practices

---

## 📄 License

This project is developed for educational purposes as part of a DevOps learning journey and portfolio.
