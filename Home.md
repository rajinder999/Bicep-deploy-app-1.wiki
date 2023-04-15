Welcome to the Bicep-deploy-app-1 wiki!
Main. bicep
param location string = resourceGroup().location
param StorageAccountName string = 'toylaunch${uniqueString(resourceGroup().id)}'
param appServiceAppName string = 'toylaunch${uniqueString(resourceGroup().id)}'

@allowed( [
  'nonprod'
  'prod'
])
param environmenttype string
var storageAccountSKUname = (environmenttype == 'prod') ? 'Standard_GRS' : 'Standard_LRS'


resource storage 'Microsoft.Storage/storageAccounts@2022-09-01' = {
  name: StorageAccountName
  location:  location
  sku: {
    name: storageAccountSKUname
  }
  kind: 'StorageV2'
  properties: {
    accessTier: 'Hot'
  }
}

module app 'appService.bicep' = {
  name: 'app'
  params: {
    appServiceAppName: appServiceAppName
    environmenttype: environmenttype
    location: location
  }
}

output appServiceAppHostName string = app.outputs.appServiceAppHostName




