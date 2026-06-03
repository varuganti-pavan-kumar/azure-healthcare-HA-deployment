# Healthcare Patient Management — High Availability on Azure

## Project Overview
Deployed a highly available cloud infrastructure on Microsoft Azure for a healthcare client's patient management application. The solution required secure administrative access, redundant virtual machines, and a reliable backend database to ensure continuous availability of patient data.

---

## Architecture

```
                        ┌─────────────────────────────────┐
                        │         Azure Resource Group    │
                        │                                 │
                        │   ┌──────────┐  ┌──────────┐    │
                        │   │  VM 1    │  │  VM 2    │    │
                        │   │  (IIS)   │  │  (IIS)   │    │
                        │   └────┬─────┘  └────┬─────┘    │
                        │        │              │         │
                        │   ┌────▼──────────────▼─────┐   │
                        │   │      Azure SQL Database  │  │
                        │   └──────────────────────────┘  │
                        │                                 │
                        │   ┌──────────────────────────┐  │
                        │   │      Azure Bastion        │ │
                        │   │  (Secure Admin Access)    │ │
                        │   └──────────────────────────┘  │
                        └─────────────────────────────────┘
```

---

## Technologies Used

| Technology | Purpose |
|------------|---------|
| Azure Virtual Machines (x2) | Application hosting with redundancy |
| ARM Templates | Consistent, repeatable infrastructure deployment |
| IIS (Internet Information Services) | Web server on both VMs |
| Azure Bastion | Secure administrative access without public RDP/SSH |
| Azure SQL Database | Backend database for patient data |
| Azure Virtual Network | Network isolation and security |

---

## Problem Statement
A healthcare client needed a patient management application deployed on Azure with:
- High availability — no single point of failure
- Secure administrative access — no exposed management ports
- Reliable database backend — persistent and secure patient data storage

---

## Implementation Steps

### Step 1 — Infrastructure Deployment with ARM Templates
- Created ARM template defining two Azure Virtual Machines
- Deployed both VMs to the same Virtual Network for internal communication
- Used ARM templates to ensure consistent, repeatable deployment

### Step 2 — Application Deployment
- Installed IIS (Internet Information Services) on both VMs
- Deployed the patient management application code across both servers
- Configured both VMs to serve the application for redundancy

### Step 3 — Secure Administrative Access
- Configured Azure Bastion in the Virtual Network
- Administrators can now connect to VMs securely through the Azure portal
- No RDP (port 3389) or SSH (port 22) ports exposed to the public internet

### Step 4 — Database Setup and Troubleshooting
- During testing, the patient module was not functioning
- Investigated and identified the backend database had not been configured
- Provisioned Azure SQL Database
- Updated the application connection string on both VMs to point to the database
- Re-tested and confirmed patient data was being retrieved successfully

### Step 5 — Validation
- Verified application was accessible and fully functional
- Confirmed patient data retrieval working correctly on both VMs
- Confirmed Bastion access working without public port exposure

---

## Outcome
- ✅ High availability achieved — two VMs ensure no single point of failure
- ✅ Secure access — no public RDP or SSH ports exposed
- ✅ Database integrated — patient data retrieved successfully
- ✅ Repeatable deployment — ARM templates enable consistent future deployments

---

## Key Learnings
- ARM Templates ensure infrastructure consistency and eliminate manual configuration errors
- Azure Bastion significantly improves security posture by removing public management port exposure
- Always validate backend connectivity during testing — database connection string issues are a common cause of application failures
- High availability requires redundancy at the application layer, not just infrastructure

---

## Azure Services Reference

| Service | Documentation |
|---------|--------------|
| Azure Virtual Machines | https://learn.microsoft.com/en-us/azure/virtual-machines/ |
| Azure Bastion | https://learn.microsoft.com/en-us/azure/bastion/ |
| Azure SQL Database | https://learn.microsoft.com/en-us/azure/azure-sql/ |
| ARM Templates | https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/ |
