The default experience when creating a Virtual Machine in Azure will only prompt for the VM name, a passphrase for your SSH key, and location. Otherwise, it will use these defaults:

|Property|Default Value|
|---|---|
|Operating System|Linux|
|Image|Ubuntu 18.04 LTS|
|Size|Standard_D2s_v3|
|Resource Group|New group, name based on the VM name|
|Network Interface|New interface, name based on the VM name|
|Network Security Group|New group, name based on the VM name. For Linux, ports 22, 80, and 443 are opened. For Windows, port 3389 is opened|
|Public IP Address|New ip, name based on the VM name.|
|Subnet|default|
|Virtual Network|New network, name based on the VM name|
|Admin Username|Defaults to "azureuser" for Linux|