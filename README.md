# Terraform_Infra_code

🏗️ Modular Azure Infrastructure (Dev Environment)
This repository contains the Terraform configuration for deploying the Development Environment on Azure. It utilizes a modular architecture to separate the definition of resources (Modules) from the deployment configuration (Environment).

📂 Project Structure

```

Root/
├── environment/
│   └── dev/                        # 🟢 Development Environment (Entry Point)
│       ├── main.tf                 # Orchestration: Calls the modules below
│       ├── provider.tf             # Azure Provider configuration
│       ├── variable.tf             # Input variable definitions
│       ├── terraform.tfvars        # Actual values for variables
│       └── terraform.tfstate       # ⚠️ Local State File (Current Deployment State)
│
└── modules/                        # 🧩 Reusable Resource Logic
    ├── azurerm_compute             # Virtual Machines / Scale Sets
    ├── azurerm_key_vault           # Secret & Key Management
    ├── azurerm_networking_components # VNet, Subnets, NSGs
    └── azurerm_public_ip           # Public IP Addresses

```

```

Module Name                               Description
azurerm_networking_components             "The network foundation. Creates the Virtual Network (VNet), Subnets, and Network Security Groups (NSGs)."
azurerm_public_ip                         "Manages static or dynamic Public IPs, often required for Load Balancers or jump boxes."
azurerm_key_vault                         "Provisions an Azure Key Vault to securely store secrets, passwords, and certificates."
azurerm_compute                           "Deploys Virtual Machines (VMs). It likely depends on the networking module for NIC attachment.



👨‍💻 Author
  **Anmol Sharma**  
🔗 [LinkedIn](https://www.linkedin.com/in/anmol-sharma-7b3506246/)
