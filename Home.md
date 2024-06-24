Welcome to the Terraform wiki!

Steps to setup Terraform with Azure.
1.Download Terraform
2. Add terraform to a path in environment variable
![image](https://github.com/KOLASINO/Terraform/assets/135536416/3ad6cfbc-1750-4e7c-af46-c7dd3625b3fa)
3.Terraform only supports authenticating to Azure with the Azure CLI.
4. Install Visual studio and some required extension on VS code.
5. In azure, create a Service principal using the steps in this link https://learn.microsoft.com/en-us/entra/identity-platform/howto-create-service-principal-portal#option-2-create-a-new-application-secret
6. pass the variables below in VS code, then you can run the following to create a Virtual machine in Azure portal using terraform
A. Terraform Init
B. Terraform plan
c. Terraform apply
D. Terraform destroy

terraform {
  required_providers {
    azuredevops = {
      source  = "microsoft/azuredevops"
      version = ">=0.1.0"
    }
  }
}

provider "azurerm" {
  subscription_id = "4c77a63e-eaeb-40b1-b02b-9e5394441c8c"
  client_id       = "02e57137-dd42-4e80-8a4f-a154b7020568"
  client_secret   = "Cju8Q~2gaY3sAQtckGy_fvwfBQcq-JWp5avugdv~"
  tenant_id       = "dcaf28f6-1670-4812-bf9f-eb4b4b10b5a3"
  features {

  }
}
resource "azurerm_resource_group" "example" {
  name     = "example-resources"
  location = "West Europe"
}

resource "azurerm_virtual_network" "example" {
  name                = "example-network"
  address_space       = ["10.0.0.0/16"]
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name
}

resource "azurerm_subnet" "example" {
  name                 = "internal"
  resource_group_name  = azurerm_resource_group.example.name
  virtual_network_name = azurerm_virtual_network.example.name
  address_prefixes     = ["10.0.2.0/24"]
}

resource "azurerm_network_interface" "example" {
  name                = "example-nic"
  location            = azurerm_resource_group.example.location
  resource_group_name = azurerm_resource_group.example.name

  ip_configuration {
    name                          = "internal"
    subnet_id                     = azurerm_subnet.example.id
    private_ip_address_allocation = "Dynamic"
  }
}

resource "azurerm_windows_virtual_machine" "example" {
  name                = "example-machine"
  resource_group_name = azurerm_resource_group.example.name
  location            = azurerm_resource_group.example.location
  size                = "Standard_F2"
  admin_username      = "adminuser"
  admin_password      = "P@$$w0rd1234!"
  network_interface_ids = [
    azurerm_network_interface.example.id,
  ]

  os_disk {
    caching              = "ReadWrite"
    storage_account_type = "Standard_LRS"
  }

  source_image_reference {
    publisher = "MicrosoftWindowsServer"
    offer     = "WindowsServer"
    sku       = "2016-Datacenter"
    version   = "latest"
  }
}

