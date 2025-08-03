# 🌟 Day 1: Azure DevOps Overview – Getting Started

## ✅ Objective
Understand what Azure DevOps is, explore its core services, and set up your first DevOps organization and project.

---

## 🔹 What is Azure DevOps?

Azure DevOps is Microsoft’s **end-to-end DevOps toolchain** for developing and deploying software. It includes:

| 🔧 Service        | 📝 Description |
|------------------|----------------|
| **Azure Boards** | Work item tracking, Kanban, Scrum |
| **Azure Repos**  | Git repositories with pull request & code review support |
| **Azure Pipelines** | CI/CD pipelines for build & deployment |
| **Azure Test Plans** | Manual and exploratory testing |
| **Azure Artifacts** | Hosting packages like NuGet, npm, Maven |

---

## 🧭 Step-by-Step: Setup Azure DevOps

### 🔐 Step 1: Sign In / Sign Up

1. Visit: [https://dev.azure.com](https://dev.azure.com)
2. Sign in using your Microsoft account (or create one).
3. Once logged in, you’ll be redirected to create your **first organization**.

![Azure DevOps Home](https://learn.microsoft.com/en-us/azure/devops/organizations/accounts/media/create-organization/create-org.png)

---

### 🏗️ Step 2: Create a New Organization & Project

#### ➤ Create Organization

- Name: `vinoji-devops-org`
- Choose a nearby region (e.g., Central India)

#### ➤ Create Project

- Name: `azure-devops-learning`
- Visibility: **Private**
- Version control: Git ✅
- Work item process: Agile/Scrum

![Create Project](https://learn.microsoft.com/en-us/azure/devops/organizations/projects/media/create-project/create-project.png)

---

## 🔍 Explore Core Services

Click into your project and explore the left-hand menu:

| Icon | Section     | What to Explore                     |
|------|-------------|--------------------------------------|
| 📋   | Boards      | Epics, Features, Stories, Tasks      |
| 📁   | Repos       | Files, Commits, Branches, Pushes     |
| 🔄   | Pipelines   | CI/CD pipelines, releases            |
| 🔬   | Test Plans  | Manual & exploratory test cases      |
| 📦   | Artifacts   | Feeds for packages (NuGet, npm)      |

![Project Navigation](https://learn.microsoft.com/en-us/azure/devops/organizations/projects/media/create-project/project-dashboard.png)

---

## 🖥️ (Optional) Install Azure CLI

If you want to prepare for automation & Azure integration, install the Azure CLI:

```bash
# Windows (PowerShell)
winget install Microsoft.AzureCLI

# macOS (Homebrew)
brew update && brew install azure-cli

# Login
az login
