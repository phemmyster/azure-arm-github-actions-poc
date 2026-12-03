# Azure ARM GitHub Actions PoC

Three independent resource-group deployments in Sweden Central. Windows Server 2022 B2s VM (private IP only), StorageV2 Standard LRS, Windows App Service F1 (infrastructure only). Storage and web names are generated deterministically for global uniqueness. VM and disk incur charges. F1 and B2s availability depends on subscription and region.

## 1. Create a private GitHub repository
Create `azure-arm-github-actions-poc` at https://github.com/new (empty repository). Extract this ZIP, open a terminal in the extracted folder, then run `git init -b main`, `git add .`, `git commit -m "Initial ARM PoC"`, `git remote add origin https://github.com/YOUR-USERNAME/azure-arm-github-actions-poc.git`, `git push -u origin main`. Authenticate via Git Credential Manager or GitHub CLI. Ensure hidden .github folder is included.

## 2. Azure prerequisite setup (Cloud Shell Bash)
Select your subscription first with `az account set --subscription YOUR_SUBSCRIPTION_ID`. You need permission to create resource groups, register providers, create an Entra application and assign roles.

```bash
SUB=$(az account show --query id -o tsv)
for provider in Microsoft.Compute Microsoft.Network Microsoft.Storage Microsoft.Web; do
  az provider register --namespace "$provider" --wait
done
for target in vm storage webapp; do
  az group create -n "femi-$target-rg" -l swedencentral --tags Owner=Femi CostCenter=Lab
 done
az ad sp create-for-rbac --name femi-arm-github-poc --role Contributor --scopes "/subscriptions/$SUB/resourceGroups/femi-vm-rg" "/subscriptions/$SUB/resourceGroups/femi-storage-rg" "/subscriptions/$SUB/resourceGroups/femi-webapp-rg" --json-auth
```
####


SUB=$(az account show --query id -o tsv)   # get your subscription ID
echo $SUB                                    # verify it's not empty

az ad sp create-for-rbac \
  --name "femi-arm-github-poc" \
  --role Contributor \
  --scopes \
    "/subscriptions/$SUB/resourceGroups/femi-vm-rg" \
    "/subscriptions/$SUB/resourceGroups/femi-storage-rg" \
    "/subscriptions/$SUB/resourceGroups/femi-webapp-rg" \
  --output json > creds.json

cat creds.json


####
## create the rg
az group create \
  --name femi-storage-rg \
  --location swedencentral \
  --tags Owner=Femi CostCenter=Lab


az group create \
  --name femi-storage-rg \
  --location swedencentral \
  --tags Owner=Femi CostCenter=Lab


az group create \
  --name femi-webapp-rg \
  --location swedencentral \
  --tags Owner=Femi CostCenter=Lab

## verify
az group list --output table


Copy the JSON securely into GitHub Settings > Secrets and variables > Actions > New repository secret named `AZURE_CREDENTIALS`. Do not commit it. The CLI flag may show a deprecation warning; alternatively map appId/password/tenant from create-for-rbac to clientId/clientSecret/tenantId and add subscriptionId manually. Allow several minutes for RBAC propagation.

Create another repository secret `VM_ADMIN_PASSWORD`. Generate a unique password locally with Python: `python -c "import secrets; print('Aa9!' + secrets.token_urlsafe(24))"`. The VM parameter is secureString and intentionally absent from the parameter file; the workflow injects it at runtime.

## 3. Run
GitHub > Actions > Deploy ARM PoC > Run workflow > main > storage > Run workflow. Repeat for webapp then vm, or select all. The workflow logs in, validates and deploys in incremental mode. Manual triggering prevents accidental spending on commits.

## 4. Verify
```bash
az resource list -g femi-vm-rg -o table
az storage account list -g femi-storage-rg -o table
az webapp list -g femi-webapp-rg -o table
az vm get-instance-view -g femi-vm-rg -n femi-vm01 --query instanceView.statuses -o table
az webapp list -g femi-webapp-rg --query '[].defaultHostName' -o tsv
```
Browse the returned HTTPS hostname for the default App Service page. No application code is deployed. The VM has no public IP or public RDP; use Azure Run Command for a basic test: `az vm run-command invoke -g femi-vm-rg -n femi-vm01 --command-id RunPowerShellScript --scripts 'hostname'`. For interactive access add a secure connection separately.

## 5. Troubleshoot
AuthorizationFailed: verify service principal Contributor at all three RGs and allow propagation. RequestDisallowedByPolicy: inspect policy; common Owner/CostCenter tags included but adjust to your requirements. SkuNotAvailable: check `az vm list-skus -l swedencentral --size Standard_B2s --all -o table` and select supported size. F1 quota/availability: inspect subscription restrictions; do not silently upgrade to paid SKU. Name conflict: supply a unique name in parameters. Invalid credentials: check secret JSON and expiry.

## 6. Cleanup
Only delete these groups if dedicated to this lab. Deallocate VM to stop compute billing temporarily; disk charges remain.
```bash
az vm deallocate -g femi-vm-rg -n femi-vm01
for target in vm storage webapp; do az group delete -n "femi-$target-rg" --yes --no-wait; done
```
Remove GitHub secrets and delete the dedicated Entra application/service principal after confirming it is no longer needed. For production prefer federated OIDC instead of a client secret.

Reference: https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/deploy-github-actions
