# Pré-requisitos gerais
* Uma assinatura do Azure. Uma conta nova, com $200 em créditos da nuvem para ser usados em um mês, pode ser criada [aqui](https://azure.microsoft.com/pricing/purchase-options/azure-account?cid=msft_learn)
* Seu usuário precisa ter a função ["SQL Managed Instance Contributor"](https://learn.microsoft.com/pt-br/azure/role-based-access-control/built-in-roles#sql-managed-instance-contributor), que permite que você gerencie instâncias gerenciadas do SQL e a configuração de rede necessária,  atribuída à assinatura.

# Parte 1: criar Instância Gerenciada de SQL do Azure usando o portal Azure

## Parte 1A: criar usando o portal da Azure

1. Fazer log in na conta Azure e ir para [Hub SQL do Azure em aka.ms/azuresqlhub](https://aka.ms/azuresqlhub)

2. Na **Instância Gerenciada de SQL do Azure** (em inglês: **Azure SQL Managed Instance**) selecione **instâncias gerenciadas de SQL** (em inglês: SQL managed instances" )

![instâncias gerenciadas de SQL](./images/1-instâncias-gerenciadas-de-SQL.png)

3. No painel **instâncias gerenciadas de SQL** , selecione **+ Criar(Create)** e escolha a oferta da instância gerenciada de SQL para abrir a página **Criar uma instância gerenciada de SQL**. A opção free não funciona para usuários no período de 30 dias gratuitos, então selecione "SQL managed instance" em vez de "SQL managed instance(free)"

![Criar uma instância gerenciada de SQL](./images/2-createSQL.png)

4. Preencha os dados básicos

* Em **detalhes de projeto** selecione o modelo de subscrição e o resource group(grupo de recursos) que será associado à instância, ou crie um novo selecionando **criar novo(create new)**.

![Detalhes básicos](./images/3-detalhes-básicos.png)

* Selecione o **Nome da instância gerenciada(Managed Instance name)** e coloque um nome que não está em uso. Selecione a região onde onde a instância será criada(a opção padrão, East US, não está disponível para contas de avaliação, mas a West US 2 e outras estão).

* Selecione também se a instância pertencerá a um [pool de instâncias](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/instance-pools-configure?view=azuresql).

* Deixe a opção como padrão("General purpose"), uma vez que este teste não envolve uma aplicação crítica de negócio.

![Managed instance details](./images/4-managed-instance-details.png)

* Selecione o método de autenticação. Recomenda-se selecionar **autenticação SQL** para um início rápido, porém o [Microsoft Entra](https://learn.microsoft.com/pt-br/azure/azure-sql/database/authentication-aad-overview?view=azuresql) oferece mais segurança. Coloque um nome de administrador e senha para a instância.

![Autenticação](./images/5-autenticação.png)

5. Clique em próximo para ir na guia de rede(next: networking). As informação podem ser deixadas como padrão.

6. Aba segurança: para o início rápido, os valores padrões podem ser deixados.

7. Na aba **Configurações adicionais**, as opções podem ser deixadas como padrão. Opcionalmente você pode
 selecionar o **"Fuso horário"** como o da sua região, por exemplo, -3 para a maioria do Brasil.

8. **Etiquetas (tags)**: as [marcas](https://learn.microsoft.com/pt-br/azure/azure-resource-manager/management/tag-resources) ajudam você a organizar logicamente seus recursos, então é aconselhável criar pelo menos uma, com o nome de Proprietário a marca Ambiente para identificar se esse sistema é Produção, Desenvolvimento etc.

[Mais informações sobre tags](https://learn.microsoft.com/pt-br/azure/cloud-adoption-framework/ready/azure-best-practices/naming-and-tagging)

9. Por fim, selecione **Revisar + criar(review + create)** e selecione criar para criar sua implantação.

10. Depois que a implantação for concluída, navegue até o grupo de recursos para exibir sua instância gerenciada de SQL.

![Resources](./images/6-resources.png)

## Parte 1B: Criar uma Instância Gerenciada de SQL do Azure usando o PowerShell
Primeiro, defina suas variáveis. Substitua os valores relevantes

```PoweShell
$NSnetworkModels = "Microsoft.Azure.Commands.Network.Models"
$NScollections = "System.Collections.Generic"

# The SubscriptionId in which to create these objects
$SubscriptionId = '<Enter subscription ID>'
# Set the resource group name and location for your managed instance
$resourceGroupName = "myResourceGroup-$(Get-Random)"
$location = "eastus2"
# Set the networking values for your managed instance
$vNetName = "myVnet-$(Get-Random)"
$vNetAddressPrefix = "10.0.0.0/16"
$defaultSubnetName = "myDefaultSubnet-$(Get-Random)"
$defaultSubnetAddressPrefix = "10.0.0.0/24"
$miSubnetName = "MISubnet-$(Get-Random)"
$miSubnetAddressPrefix = "10.0.0.0/24"
#Set the managed instance name for the new managed instance
$instanceName = "mi-name-$(Get-Random)"
# Set the admin login and password for your managed instance
$miAdminSqlLogin = "SqlAdmin"
$miAdminSqlPassword = "ChangeThisPassword!!"
# Set the managed instance service tier, compute level, and license mode
$edition = "General Purpose"
$vCores = 8
$maxStorage = 256
$computeGeneration = "Gen5"
$license = "LicenseIncluded" #"BasePrice" or LicenseIncluded if you have don't have SQL Server licence that can be used for AHB discount
$dbname = 'SampleDB'

```

Depois, crie seu grupo de recursos:
```
# Set subscription context
Connect-AzAccount
$subscriptionContextParams = @{
    SubscriptionId = $SubscriptionId
}
Set-AzContext @subscriptionContextParams

# Create a resource group
$resourceGroupParams = @{
    Name = $resourceGroupName
    Location = $location
    Tag = @{Owner="SQLDB-Samples"}
}
$resourceGroup = New-AzResourceGroup @resourceGroupParams
```

Depois crise sua rede virtual:

```
# Configure virtual network, subnets, network security group, and routing table
$networkSecurityGroupParams = @{
    Name = 'myNetworkSecurityGroupMiManagementService'
    ResourceGroupName = $resourceGroupName
    Location = $location
}
$networkSecurityGroupMiManagementService = New-AzNetworkSecurityGroup @networkSecurityGroupParams

$routeTableParams = @{
    Name = 'myRouteTableMiManagementService'
    ResourceGroupName = $resourceGroupName
    Location = $location
}
$routeTableMiManagementService = New-AzRouteTable @routeTableParams

$virtualNetworkParams = @{
    ResourceGroupName = $resourceGroupName
    Location = $location
    Name = $vNetName
    AddressPrefix = $vNetAddressPrefix
}

$virtualNetwork = New-AzVirtualNetwork @virtualNetworkParams

$subnetConfigParams = @{
    Name = $miSubnetName
    VirtualNetwork = $virtualNetwork
    AddressPrefix = $miSubnetAddressPrefix
    NetworkSecurityGroup = $networkSecurityGroupMiManagementService
    RouteTable = $routeTableMiManagementService
}

$subnetConfig = Add-AzVirtualNetworkSubnetConfig @subnetConfigParams | Set-AzVirtualNetwork

$virtualNetwork = Get-AzVirtualNetwork -Name $vNetName -ResourceGroupName $resourceGroupName

$subnet= $virtualNetwork.Subnets[0]

# Create a delegation
$subnet.Delegations = New-Object "$NScollections.List``1[$NSnetworkModels.PSDelegation]"
$delegationName = "dgManagedInstance" + (Get-Random -Maximum 1000)
$delegationParams = @{
    Name = $delegationName
    ServiceName = "Microsoft.Sql/managedInstances"
}
$delegation = New-AzDelegation @delegationParams
$subnet.Delegations.Add($delegation)

Set-AzVirtualNetwork -VirtualNetwork $virtualNetwork

$miSubnetConfigId = $subnet.Id

$allowParameters = @{
    Access = 'Allow'
    Protocol = 'Tcp'
    Direction= 'Inbound'
    SourcePortRange = '*'
    SourceAddressPrefix = 'VirtualNetwork'
    DestinationAddressPrefix = '*'
}
$denyInParameters = @{
    Access = 'Deny'
    Protocol = '*'
    Direction = 'Inbound'
    SourcePortRange = '*'
    SourceAddressPrefix = '*'
    DestinationPortRange = '*'
    DestinationAddressPrefix = '*'
}
$denyOutParameters = @{
    Access = 'Deny'
    Protocol = '*'
    Direction = 'Outbound'
    SourcePortRange = '*'
    SourceAddressPrefix = '*'
    DestinationPortRange = '*'
    DestinationAddressPrefix = '*'
}

$networkSecurityGroupParams = @{
    ResourceGroupName = $resourceGroupName
    Name = "myNetworkSecurityGroupMiManagementService"
}

$networkSecurityGroup = Get-AzNetworkSecurityGroup @networkSecurityGroupParams

$allowRuleParams = @{
    Access = 'Allow'
    Protocol = 'Tcp'
    Direction = 'Inbound'
    SourcePortRange = '*'
    SourceAddressPrefix = 'VirtualNetwork'
    DestinationAddressPrefix = '*'
}

$denyInRuleParams = @{
    Access = 'Deny'
    Protocol = '*'
    Direction = 'Inbound'
    SourcePortRange = '*'
    SourceAddressPrefix = '*'
    DestinationPortRange = '*'
    DestinationAddressPrefix = '*'
}

$denyOutRuleParams = @{
    Access = 'Deny'
    Protocol = '*'
    Direction = 'Outbound'
    SourcePortRange = '*'
    SourceAddressPrefix = '*'
    DestinationPortRange = '*'
    DestinationAddressPrefix = '*'
}

$networkSecurityGroup |
    Add-AzNetworkSecurityRuleConfig @allowRuleParams -Priority 1000 -Name "allow_tds_inbound" -DestinationPortRange 1433 |
    Add-AzNetworkSecurityRuleConfig @allowRuleParams -Priority 1100 -Name "allow_redirect_inbound" -DestinationPortRange 11000-11999 |
    Add-AzNetworkSecurityRuleConfig @denyInRuleParams -Priority 4096 -Name "deny_all_inbound" |
    Add-AzNetworkSecurityRuleConfig @denyOutRuleParams -Priority 4096 -Name "deny_all_outbound" |
    Set-AzNetworkSecurityGroup
```
Por fim, crie sua instância:
```
# Create credentials
$secpassword = ConvertTo-SecureString $miAdminSqlPassword -AsPlainText -Force
$credential = New-Object System.Management.Automation.PSCredential -ArgumentList @($miAdminSqlLogin, $secpassword)

$managedInstanceParams = @{
    Name = $instanceName
    ResourceGroupName = $resourceGroupName
    Location = $location
    SubnetId = $miSubnetConfigId
    AdministratorCredential = $credential
    StorageSizeInGB = $maxStorage
    VCore = $vCores
    Edition = $edition
    ComputeGeneration = $computeGeneration
    LicenseType = $license
}

New-AzSqlInstance @managedInstanceParams
```

## Parte 1C: Criar uma Instância Gerenciada de SQL do Azure usando o CLI da Azure:

Primeiro, defina suas variáveis. Substitua os valores relevantes.

```
# Variable block
let "randomIdentifier=$RANDOM*$RANDOM"
location="East US"
resourceGroup="msdocs-azuresql-rg-$randomIdentifier"
tag="create-managed-instance"
vNet="msdocs-azuresql-vnet-$randomIdentifier"
subnet="msdocs-azuresql-subnet-$randomIdentifier"
nsg="msdocs-azuresql-nsg-$randomIdentifier"
route="msdocs-azuresql-route-$randomIdentifier"
instance="msdocs-azuresql-instance-$randomIdentifier"
login="azureuser"
password="Pa$$w0rD-$randomIdentifier"
dbname="SampleDB"

echo "Using resource group $resourceGroup with login: $login, password: $password..."
```

Depois, crie seu grupo de recursos. Substitua os valores relevantes:

```
echo "Creating $resourceGroup in $location..."
az group create --name $resourceGroup --location "$location" --tags $tag
```

Depois disso, crie sua rede virtual. Substitua os valores relevantes: 

```
echo "Creating $vNet with $subnet..."
az network vnet create --name $vNet --resource-group $resourceGroup --location "$location" --address-prefixes 10.0.0.0/16
az network vnet subnet create --name $subnet --resource-group $resourceGroup --vnet-name $vNet --address-prefixes 10.0.0.0/24 --delegations Microsoft.Sql/managedInstances

echo "Creating $nsg..."
az network nsg create --name $nsg --resource-group $resourceGroup --location "$location"

az network nsg rule create --name "allow_management_inbound" --nsg-name $nsg --priority 100 --resource-group $resourceGroup --access Allow --destination-address-prefixes 10.0.0.0/24 --destination-port-ranges 9000 9003 1438 1440 1452 --direction Inbound --protocol Tcp --source-address-prefixes "*" --source-port-ranges "*"
az network nsg rule create --name "allow_misubnet_inbound" --nsg-name $nsg --priority 200 --resource-group $resourceGroup --access Allow --destination-address-prefixes 10.0.0.0/24 --destination-port-ranges "*" --direction Inbound --protocol "*" --source-address-prefixes 10.0.0.0/24 --source-port-ranges "*"
az network nsg rule create --name "allow_health_probe_inbound" --nsg-name $nsg --priority 300 --resource-group $resourceGroup --access Allow --destination-address-prefixes 10.0.0.0/24 --destination-port-ranges "*" --direction Inbound --protocol "*" --source-address-prefixes AzureLoadBalancer --source-port-ranges "*"
az network nsg rule create --name "allow_management_outbound" --nsg-name $nsg --priority 1100 --resource-group $resourceGroup --access Allow --destination-address-prefixes AzureCloud --destination-port-ranges 443 12000 --direction Outbound --protocol Tcp --source-address-prefixes 10.0.0.0/24 --source-port-ranges "*"
az network nsg rule create --name "allow_misubnet_outbound" --nsg-name $nsg --priority 200 --resource-group $resourceGroup --access Allow --destination-address-prefixes 10.0.0.0/24 --destination-port-ranges "*" --direction Outbound --protocol "*" --source-address-prefixes 10.0.0.0/24 --source-port-ranges "*"

echo "Creating $route..."
az network route-table create --name $route --resource-group $resourceGroup --location "$location"

az network route-table route create --address-prefix 0.0.0.0/0 --name "primaryToMIManagementService" --next-hop-type Internet --resource-group $resourceGroup --route-table-name $route
az network route-table route create --address-prefix 10.0.0.0/24 --name "ToLocalClusterNode" --next-hop-type VnetLocal --resource-group $resourceGroup --route-table-name $route

echo "Configuring $subnet with $nsg and $route..."
az network vnet subnet update --name $subnet --network-security-group $nsg --route-table $route --vnet-name $vNet --resource-group $resourceGroup
```

Finalmente, crie sua instância. Substitua os valores relevantes.

```
# This step will take awhile to complete. You can monitor deployment progress in the activity log within the Azure portal.
echo "Creating $instance with $vNet and $subnet..."
az sql mi create --admin-password $password --admin-user $login --name $instance --resource-group $resourceGroup --subnet $subnet --vnet-name $vNet --location "$location"
```

# Parte 2: criar banco de dados

## Parte 2A: usando o portal

1. Entre no portal da Azure e acesse a [instância gerenciada de SQL](https://portal.azure.com/#view/HubsExtension/BrowseResource/resourceType/Microsoft.Sql%2FmanagedInstances). Selecione a instância que você criou.

2. Na visão geral, selecione **Novo banco de dados (New database")**

![DB Name](./images/7-db-name.png)

Selecione criar + revisar para criar um banco de dados vazio.

## Parte 2B: usando o PowerShell

Substituir os dados relevantes

```
$databaseParams = @{
    ResourceGroupName = $resourceGroupName
    InstanceName = $instanceName
    Name = $dbname
    Collation = 'Latin1_General_100_CS_AS_SC'
}

New-AzSqlInstanceDatabase @databaseParams
```

## Parte 2C: Usando o CLI do Azure

Substituir os dados relevantes

```
az sql midb create -g $resourceGroup --mi $instance -n $dbname --collation Latin1_General_100_CS_AS_SC
```

# Parte 3: recuperar detalhes da conexão para a instância

1. Voltar para o grupo de recursos(no exemplo: LAB003) e escolha o objeto de instância gerenciada de SQL que foi criado.

![grupo](./images/8-grupo.png)

2. Na guia **visão geral** localize a propriedade host

![host](./images/9-instancia.png)

O valor copiado representa um FQDN (nome de domínio totalmente qualificado) que pode ser usado para se conectar à Instância Gerenciada de SQL.

# Próxima etapa

[Conectar seu aplicativo à Instância Gerenciada de SQL do Azure
](https://learn.microsoft.com/pt-br/azure/azure-sql/managed-instance/connect-application-instance?view=azuresql)