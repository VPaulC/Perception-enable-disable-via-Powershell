# Perception-enable-disable-via-Powershell
Perception enable/disable via Powershell
$subscriptionId = "******"

Set-AzContext -SubscriptionId $subscriptionId

$resourceId = "/subscriptions/$subscriptionId/resourceGroups/security-billing-rg/providers/Microsoft.Security/serviceEntitlements/perceptionpayasyougo"

$uri = "${resourceId}?api-version=2026-09-01-preview"

$current = (Invoke-AzRestMethod -Path $uri -Method GET).Content |
    ConvertFrom-Json

$body = @{
    location = $current.location
    tags = $current.tags
    properties = @{
        serviceType = "Perception"
        state = "Enabled"
    }
} | ConvertTo-Json -Depth 10

$result = Invoke-AzRestMethod `
    -Path $uri `
    -Method PUT `
    -Payload $body

$result.StatusCode
$result.Content
#Verify Perception is enabled
(Invoke-AzRestMethod -Path $uri -Method GET).Content |
    ConvertFrom-Json |
    ConvertTo-Json -Depth 10
  #Expected result:

"properties": {
    "serviceType": "Perception",
    "state": "Enabled",
    "provisioningState": "Succeeded"
}  
#Enable or disable at any time

#You can reuse the same script by changing the state property.

#Desired outcome	PowerShell
#Enable Perception	state = "Enabled"
#Disable Perception	state = "Disabled"
