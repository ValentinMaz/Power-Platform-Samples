# PPAC Reports Extractor
The PPAC Reports Extractor is heavily inspired from [Nicolas Kirmann's github repository to analyze requests consumption](https://github.com/Nicokirr/PPRequestAnalyzer).
The **PPAC Reports Extractor** is a free Solution to automatically download Power Platform tenant consumption reports on a daily basis and save them on SharePoint. Admins can use this to connect to such reports with Power BI and monitor platform usage across the tenant, which can in turn help them to anticipate demand, plan budget, and prevent service interruption if users over consummes their request entitlements. The reports in scope are:
- **AIByUserAndEnvironment**: AI Builder consumption
- **ApiByLicensedUser**: Power Platform Requests consumption for licensed users
- **ApiByNonLicensedUser**: Power Platform Requests consumption for non licensed users
- **ApiByFlow**: Power Platform Requests consumption for licensed flows
- **PowerPagesAnonymous**: Power Pages consumption reports for Anonymous users
- **PowerPagesAuthenticated**: Power Pages consumption reports for Authenticated users
- **FeatureDetailsPerResource**: Copilot Studio credit consumption by resource and feature
- **BillingDetailsPerEnvironment**: Copilot Studio billing consumption by environment
- **FeatureDetailsPerResourcePerUser**: Copilot Studio credit consumption by resource, feature and end user

> **Note:** The `MCSMessages` report of earlier versions has been replaced by the three Copilot Studio licensing reports above. They report credits and billing data, not messages. The solution no longer writes to the old `CopilotStudio/Messages` folder.

More information about this solution can be found on this blog post: https://www.powertricks.io/automatically-download-tenant-reports 

## Pre-requisites
- An environment where these connectors are allowed by your data policies: **HTTP with Microsoft Entra ID (preauthorized)**, **HTTP**, **Microsoft Dataverse**, **Office 365 Outlook** and **SharePoint**.
- Environment Maker access (or more) on that environment, to import the solution.
- An account with a tenant administrator role (Power Platform Administrator or Global Administrator) that owns the connections and runs the flows. The six PPAC reports are downloaded with this account's delegated sign-in.
- A Power Automate Premium license for this account, as the flows use premium connectors (HTTP, HTTP with Microsoft Entra ID, Dataverse).
- A SharePoint site to store the CSV reports.
- For the three Copilot Studio reports:
    - A **Microsoft Entra app registration** with a client secret. It needs no API permissions and no admin consent.
    - Someone with the **Power Platform Administrator** role (or **Power Platform role-based access control administrator**) to give that app the **Power Platform reader** role.
    - An **Azure subscription** in the same tenant, with an **Azure Key Vault** to hold the client secret, and someone who can assign roles on that vault.
- For the Power BI template, access to the default Dataverse environment and to the environment where the [CoE Starter Kit](https://aka.ms/CoeStarterKit) is installed.

## The solution
The Solution principally contains:
- 1 Child Flow 'Data Load Executor' to generate the reports and store them on SharePoint when prompted
- 1 Cloud Flow 'Daily Data Load Requestor' to request each report every day. The six PPAC consumption reports use a rolling window of 10 days by default; the three Copilot Studio reports use a rolling window of 30 days by default. Both windows end yesterday and can be configured through environment variables.
- 1 Cloud Flow 'One-Off - Request Last Days' to request the last X days of one of the six PPAC consumption reports, ending yesterday, with one file per day. This can be helpful as a one-off after the first installation. It does not backfill the Copilot Studio reports.
- 1 Power Apps Canvas App 'PpaReports - Manual Request' to request a report for specific start and end dates. Once a request is accepted, the app shows a receipt with a button to follow the request's flow run and a button to open the report's SharePoint folder; the report itself is generated in the background and can take several minutes.

The screenshot below shows an earlier version of the app.

![PPAC Report Extractor App](Screenshots/PPAC%20Reports%20Extractor%20-%20App.png)
- 1 Cloud Flow 'Manual Data Load Requestor', triggered from the App to request the report generation

The manual app supports the three Copilot Studio reports for dates within the last 30 days, ending no later than yesterday. In the app, start and end dates must be different and no more than 45 days apart.

The six PPAC reports use the undocumented Power Platform licensing API, which can change without notice. The three Copilot Studio reports call the Copilot Studio licensing reports API (`api.powerplatform.com`, in preview) directly, signed in as your app registration; its client secret is read from Azure Key Vault and is never stored in the solution.

Each report is saved as a CSV file in its own sub-folder of **PpacReportsSPFolderPath**:

| Report | Folder |
|---|---|
| AIByUserAndEnvironment | `AIBuilder` |
| ApiByLicensedUser | `Requests/LicensedUsers` |
| ApiByNonLicensedUser | `Requests/NonLicensedUsers` |
| ApiByFlow | `Requests/Flows` |
| PowerPagesAnonymous | `PowerPages/AnonymousUsers` |
| PowerPagesAuthenticated | `PowerPages/AuthenticatedUsers` |
| FeatureDetailsPerResource | `CopilotStudio/FeatureDetailsPerResource` |
| BillingDetailsPerEnvironment | `CopilotStudio/BillingDetailsPerEnvironment` |
| FeatureDetailsPerResourcePerUser | `CopilotStudio/FeatureDetailsPerResourcePerUser` |

## Install the solution
Do steps 1 to 3 before importing the solution: the import asks for the values they produce. Steps 1 to 3 are only needed for the three Copilot Studio reports.

### 1. Create the app registration
1. In the [Microsoft Entra admin center](https://entra.microsoft.com), go to **App registrations** > **New registration**. Give it a name (for example `PPAC Reports Extractor`), keep **Single tenant**, and register it. No redirect URI is needed.
2. Note the **Application (client) ID** and the **Directory (tenant) ID**.
3. Under **Certificates & secrets**, create a **client secret** and copy its value. Note its expiry date: the Copilot Studio reports stop when it expires (see *Renew the client secret* below).
4. Leave **API permissions** as they are. The app needs no API permissions and no admin consent.
5. Go to **Enterprise applications**, open the app with the same name, and note its **Object ID**. This is the service principal's object ID, not the app registration's.

### 2. Give the app the Power Platform reader role
The Copilot Studio licensing reports API checks Power Platform role-based access control. Assign the role through the Power Platform API: assigning it to an app from the Power Platform admin center may not work.

Signed in as a Power Platform Administrator, run in a terminal with the [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli) (`az login` first, to the right tenant):

```
az rest --method post --resource https://api.powerplatform.com --url "https://api.powerplatform.com/authorization/roleAssignments?api-version=2024-10-01" --body "{\"principalObjectId\": \"<service principal object ID>\", \"principalType\": \"ApplicationUser\", \"roleDefinitionId\": \"c886ad2e-27f7-4874-8381-5849b8d8a090\", \"scope\": \"/tenants/<tenant ID>\"}"
```

`c886ad2e-27f7-4874-8381-5849b8d8a090` is the **Power Platform reader** role. To check the assignment, run the same command with `--method get` and no `--body`: the list should contain your service principal's object ID. The role usually reaches new tokens within a few minutes.

More information: [Tutorial: assign a role with the Power Platform API](https://learn.microsoft.com/power-platform/admin/programmability-tutorial-rbac-role-assignment).

### 3. Store the client secret in Azure Key Vault
1. In the [Azure portal](https://portal.azure.com), open the subscription that will hold the vault. Under **Settings** > **Resource providers**, make sure **Microsoft.PowerPlatform** is **Registered** (register it if not). Without it, Power Platform can't read the secret.
2. Create a Key Vault (or use an existing one) in that subscription, using the **Azure role-based access control** permission model.
3. Under **Objects** > **Secrets**, create a secret (for example `PpacReportsClientSecret`) whose value is the client secret from step 1.
4. Under **Access control (IAM)**, give the **Dataverse** application the **Key Vault Secrets User** role on the vault. To find it, search for `Dataverse` when selecting members; its application ID is `00000007-0000-0000-c000-000000000000`. With the legacy access policy model instead, give it a policy with the **Get** secret permission.
5. Make sure the person who will import the solution and enter the secret reference can at least read the vault (for example the **Key Vault Reader** role).
6. Build the secret reference, which you'll enter in the import:  
   `/subscriptions/<subscription ID>/resourceGroups/<resource group>/providers/Microsoft.KeyVault/vaults/<vault name>/secrets/<secret name>`  
   Leave out the secret version, so the solution always reads the latest one.  
   Tip: open the vault's **Properties** page and copy its **Resource ID**, then add `/secrets/<secret name>` to the end.  
   Example: `/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/rg-coe/providers/Microsoft.KeyVault/vaults/kv-coe/secrets/PpacReportsClientSecret`

More information: [Use Azure Key Vault secrets in environment variables](https://learn.microsoft.com/power-apps/maker/data-platform/environmentvariables-azure-key-vault-secrets).

### 4. Import the solution
1. Download the solution package. Both Managed and Unmanaged solutions are provided, so that you can pick according to your preference.
2. Import the solution in the target environment, signed in as the tenant administrator account that will own the flows.
3. Configure the connections when prompted, all with the tenant administrator account:
    - **PpacReports - PP Licensing API** (HTTP with Microsoft Entra ID (preauthorized)): create a connection to `https://licensing.powerplatform.microsoft.com/`.
    - **PpacReports - Dataverse** (Microsoft Dataverse): used to read the client secret from Key Vault.
    - **PpacReports - SharePoint** and **PpacReports - Office 365 Outlook**.

![Licensing API connection](Screenshots/connection-licensing-api.png)

4. Configure the Environment Variables:
    - **PpacReportsEmailAdmins**: the email address receiving the failure alerts if a flow fails to extract a report
    - **PpacReportsSPSite**: the SharePoint site to upload the reports
    - **PpacReportsSPFolderPath**: this variable corresponds to the relative path of the folder where each report will be uploaded (for example `/Shared Documents/PpacReports`). If the folder is not already created when the flow runs, it will be automatically generated. Sub-folders are then automatically created inside.
    - **PpacReportsNumberDelay**: the delay in minutes between checks for report completion. The default is 1; increase it if needed.
    - **PpacReportsNumberConsumptionDays**: the rolling daily window for the six PPAC consumption reports, ending yesterday. The default is 10 days.
    - **PpacReportsNumberCopilotCreditDays**: the rolling daily window for the three Copilot Studio licensing reports, ending yesterday. The default and maximum are 30 days.
    - **PpacReportsTenantId**: the tenant ID
    - **PpacReportsClientId**: the Application (client) ID of the app registration from step 1
    - **PpacReportsClientSecret**: the Key Vault secret reference from step 3, in this format (no secret version at the end):  
      `/subscriptions/<subscription ID>/resourceGroups/<resource group>/providers/Microsoft.KeyVault/vaults/<vault name>/secrets/<secret name>`  
      This is a secret environment variable: only the reference is stored, never the secret.
5. After the import, check that the three cloud flows are **On**, and share the app **PpaReports - Manual Request** with the people who should be able to request reports.

### 5. Check the installation
1. Open the cloud flow **Daily Data Load Requestor** and run it once (**Run**). It calls the **Data Load Executor** once per report.
2. After a few minutes, check that the nine runs of **Data Load Executor** succeeded, and that each report folder in SharePoint has a new CSV file. Folders for reports with no usage in your tenant may get a file with headers only.
3. Optionally, run **One-Off - Request Last Days** to backfill past days of a PPAC report. Start it from the flow's **Run** button: its Outlook connection is provided by the person who runs it.

The daily requestor then runs every night on its own.

## Upgrade from an earlier version
The previous release (`2026_05_27`, now in the *OlderVersions* folder) downloaded a single Copilot Studio report, **MCSMessages**, from the licensing API with the tenant administrator's connection, and saved it to `CopilotStudio/Messages`. From this version, that report is replaced by the three Copilot Studio licensing reports, which are requested as an app registration. The daily requestor also changes: instead of one day, a fixed number of days ago (**PpacReportsNumberSoonestReport**), it now downloads a rolling window ending yesterday. To upgrade:
1. Do steps 1 to 3 of the installation (app registration, Power Platform reader role, Key Vault secret).
2. Import the new package over the existing solution (as an upgrade, for the managed package).
3. When prompted, create the **PpacReports - Dataverse** connection, and enter **PpacReportsClientId** and **PpacReportsClientSecret**. Check that **PpacReportsTenantId** is set. Your other connections and values are kept.
4. Check the two new environment variables, **PpacReportsNumberConsumptionDays** (default 10) and **PpacReportsNumberCopilotCreditDays** (default 30). **PpacReportsNumberSoonestReport** is no longer used.
5. Check that the flows are **On**, then follow *Check the installation* above. The three `CopilotStudio/...` report folders are created on the first run. Nothing more is written to `CopilotStudio/Messages`; its existing files are kept.
6. Open the app **PpaReports - Manual Request** once in Power Apps Studio if the receipt buttons don't appear, refresh the **Manual Data Load Requestor** flow in its Data pane, then save and publish.
7. The connection reference **PpacReports - PP For Admins** and the environment variable **PpacReportsNumberSoonestReport** are no longer in the solution, and no flow uses them. An upgrade may leave them in your environment; you can delete them, along with the connection.
8. Replace your Power BI report with the new template (see *The Power BI Template* below). The previous template (v4-2) reads the retired `CopilotStudio/Messages` files.

## Renew the client secret
Before the app registration's client secret expires, create a new one, and add it as a **new version** of the same Key Vault secret. Nothing changes in the solution, as long as the reference has no version in it. Then delete the old client secret from the app registration.

## Customize the solution
You can customize the Look & Feel of the App by updating the App Formulas for the colors, font size, logo, etc...

## Troubleshoot
- If you get a 'BadRequest' error when the flow "Data Load Executor" runs, it is likely that your connection references are not mapped properly.
![Bad request screenshot](Screenshots/PPAC%20Reports%20Extractor%20-%20Bad%20Request.png)
In this case:
    - If you are using the managed solution, go to the default solution and identify the connection references called 'PpacReports - PP Licensing API'.
    - If you are using the unmanaged solution, directly identify this connection reference in the solution
    - Make sure that the licensing API reference is mapped to the connection for `https://licensing.powerplatform.microsoft.com/`, created by a tenant administrator.
- If a Copilot Studio report fails at **Get Client Secret** in 'Data Load Executor', Power Platform can't read the Key Vault secret. Check that **Microsoft.PowerPlatform** is registered in the vault's subscription, that the **Dataverse** application has the **Key Vault Secrets User** role on the vault, and that **PpacReportsClientSecret** holds the exact secret reference.
- If a Copilot Studio report fails at **HTTP - Generate Licensing Report** with `401` or `403`, check that **PpacReportsTenantId** and **PpacReportsClientId** are right, that the client secret hasn't expired, and that the app's service principal has the **Power Platform reader** role (step 2). A new role assignment can take a few minutes to apply.
- If you get an error 'Not ready' when trying to download the report in the flow 'Data Load Executor', it is probably that the waiting delay is too low for the size of the report. Try to increase the amount of minutes in the variable **PpacReportsNumberDelay** (10, 30, 45, 120, ...)
![Not Ready error screenshot](Screenshots/PPAC%20Reports%20Extractor%20-%20Error%20NotReady.png)
- If you get the error below when trying to download the report in the flow 'Data Load Executor', it is that the report is too big. If you were trying to download the report from the Canvas App, try a shorter period of time to decrease the size of the report.
*'Http request failed as there is an error: 'Cannot write more bytes to the buffer than the configured maximum buffer size: 104857600.'*
![Size error screenshot](Screenshots/PPAC%20Reports%20Extractor%20-%20Error%20Size.png)

## The Power BI Template to analyze the data
A template 'Daily Consumption Report v5.pbit' is provided to facilitate reporting. It reads the CSV files from SharePoint, and user, environment, flow and agent names from Dataverse, and contains eight pages:
- **AI Builder**: AI Builder credits by user, environment and month.
- **Requests - Flows**: Power Platform requests consumed by flows with a per-flow licence. Each flow's average and peak daily requests are compared with its daily entitlement, and days above the entitlement are counted.
- **Requests - Licensed Users**: users above their daily request entitlement, and the add-ons needed, based on each user's worst day in the period.
- **Requests - Non Licensed Users**: requests by non-licensed users (application users and flows), by flow or caller and environment.
- **Power Pages**: anonymous and authenticated billed usage by environment and month.
- **Copilot - Billing**: capacity pack, pay-as-you-go and allocated Copilot credits, and the estimated pay-as-you-go cost, by environment.
- **Copilot - Credits**: billed and non-billed Copilot credits by agent, with a chart you can break down by feature, agent, owner, channel or model.
- **Copilot - Users**: Copilot credits by end user, from the **FeatureDetailsPerResourcePerUser** report: active users, credits per user, and the share of all credits that Microsoft traces to a user. Users are matched to the default environment's users on their Entra object ID; users not found there (guests, external or anonymous channel users) show as *Unresolved user*.

Compared with the previous template (v4-2), the **Power Pages**, **Copilot - Billing** and **Copilot - Users** pages are new, and **Copilot - Credits** replaces the **Copilot Studio Credits** page, which was based on the retired MCSMessages report. Older templates are kept in the *OlderVersions* folder.
When opening it for the first time, you will be prompted to configure the below parameters:
- **SPOSite**: the SharePoint site Url where the reports are saved
- **SPOFolderPath**: the root folder path below the site, matching **PpacReportsSPFolderPath**
- **DefaultEnvironmentUrl**: the Url of the default environment
- **CoEKitEnvironmentUrl**: the Url of the environment where the CoE Kit is installed
- **CopilotCreditPrice**: the price per Copilot credit used to estimate costs; set this to your rate and billing currency. The estimate is not an invoice.

**Please Note**: daily files overlap so that later extracts can include updated data. The template selects one extract per report and consumption date to avoid double counting. Daily and one-off backfill files take priority over `Adhoc_` files; the SharePoint creation day and then the end date in the filename determine the winner among files of the same kind. Avoid deleting and re-uploading individual CSVs, as their new creation dates can affect this selection.

**Copilot cost estimates**: *PAYG-equivalent value* prices all billed credits at **CopilotCreditPrice**; *Est. Pay-as-you-go Cost* prices only pay-as-you-go credits. Neither includes prepaid pack purchase costs, discounts or taxes.

The screenshots below show the report with demo data; user, agent and environment names and email addresses are blurred.

![AI Builder page](Screenshots/report-v5-ai-builder.png)

![Requests - Flows page](Screenshots/report-v5-requests-flows.png)

![Requests - Licensed Users page](Screenshots/report-v5-requests-licensed-users.png)

![Requests - Non Licensed Users page](Screenshots/report-v5-requests-non-licensed-users.png)

![Power Pages page](Screenshots/report-v5-power-pages.png)

![Copilot - Billing page](Screenshots/report-v5-copilot-billing.png)

![Copilot - Credits page](Screenshots/report-v5-copilot-credits.png)

![Copilot - Users page](Screenshots/report-v5-copilot-users.png)