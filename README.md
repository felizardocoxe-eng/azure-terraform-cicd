# Azure Terraform CI/CD

## Overview

This repository demonstrates the automation and deployment of Microsoft Azure infrastructure using **Terraform**, **GitHub Actions**, and **OpenID Connect (OIDC)** authentication.

The main objective is to implement a secure and automated Infrastructure as Code (IaC) workflow, following DevOps best practices.

## Objectives

- Configure secure GitHub Actions authentication with Microsoft Azure using OIDC.
- Automate infrastructure provisioning with Terraform.
- Implement CI/CD pipelines for infrastructure deployments.
- Manage Terraform remote state in Azure Storage.
- Apply version control and deployment approval practices.
- Separate infrastructure environments.

## Architecture

```text
Developer
   |
   v
GitHub Repository
   |
   v
GitHub Actions
   |
   +---- OIDC Authentication
   |          |
   |          v
   |    Microsoft Entra ID
   |          |
   |          v
   |     Azure Subscription
   |
   +---- Terraform Init
   |
   +---- Terraform Validate
   |
   +---- Terraform Plan
   |
   +---- Approval
   |
   +---- Terraform Apply
              |
              v
       Azure Infrastructure
```

## Technologies

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure |
| Microsoft Entra ID | Identity and authentication |
| Terraform | Infrastructure as Code |
| GitHub Actions | CI/CD automation |
| OpenID Connect | Passwordless authentication |
| Azure Storage | Terraform remote state |
| Git | Version control |

## Repository Structure

```text
azure-terraform-cicd/
│
├── .github/
│   └── workflows/
│       ├── azure-authentication.yml
│       ├── terraform-plan.yml
│       └── terraform-apply.yml
│
├── terraform/
│   ├── environments/
│   ├── modules/
│   ├── providers.tf
│   ├── versions.tf
│   ├── variables.tf
│   ├── main.tf
│   └── outputs.tf
│
├── documentation/
│   ├── architecture/
│   └── deployment/
│
├── scripts/
│
├── .gitignore
└── README.md
```

## Authentication

GitHub Actions authenticates to Azure using OpenID Connect (OIDC).

This approach eliminates the need to store long-lived Azure client secrets in GitHub.

Authentication requires:

- Microsoft Entra ID App Registration.
- Federated Identity Credential.
- GitHub Actions OIDC permissions.
- Azure RBAC role assignments.
- GitHub repository secrets containing the required identifiers.

## CI/CD Workflow

The deployment process follows these stages:

1. Developer pushes changes to GitHub.
2. GitHub Actions starts the workflow.
3. Azure authentication is performed using OIDC.
4. Terraform initializes the backend.
5. Terraform validates the configuration.
6. Terraform generates an execution plan.
7. Changes are reviewed and approved.
8. Terraform applies the approved infrastructure changes.

## Security Practices

- Use OIDC instead of long-lived client secrets.
- Apply the principle of least privilege.
- Store sensitive values in GitHub Secrets.
- Protect the main branch.
- Require pull request reviews.
- Keep Terraform state in a remote Azure Storage backend.
- Exclude sensitive Terraform files from version control.

## Learning Objectives

This project is designed to develop practical skills in:

- Azure identity and access management.
- Terraform infrastructure automation.
- GitHub Actions workflows.
- CI/CD implementation.
- Cloud infrastructure security.
- Infrastructure lifecycle management.

## Project Status

**Status:** In Progress

New infrastructure components, automation workflows and documentation will be added as the project evolves.

## Author

**Felizardo Coxe**

Cloud Infrastructure | Networking | Azure | Terraform | DevOps
