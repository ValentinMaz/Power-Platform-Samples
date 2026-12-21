# Copilot Studio Monitor

The **Copilot Studio Monitor** solution extends the CoE Starter Kit data model to surface detailed configuration and credits consumption for Copilot Studio agents (topics, tools, connectors, knowledge sources, autonomy flags, access/auth settings, harness type, etc.) in a structured, reportable way. It closes current visibility gaps while Microsoft further improves A365 for visibility.

Two Power BI template variants are available: a **core template** reporting on agent configuration, and a **"with Usage" template** that adds Copilot Credits consumption per agent, read from the Copilot Studio licensing reports saved by the [PPAC Reports Extractor](https://github.com/ValentinMaz/Power-Platform-Samples/tree/main/PPAC%20Reports%20Extractor). Both templates report on **harness adoption** (Standard vs. Microsoft Copilot, the Microsoft Copilot harness being generally available since August 2026), including tenant-wide use of features specific to the Microsoft Copilot harness such as skills and memory, and both have an **Agents Needing Attention** page listing the agents an admin should review, with the reason for each.

More background, rationale and screenshots are in the related blog post: https://www.powertricks.io/copilot-studio-monitor

![Copilot Studio Monitor Overview page](Screenshots/CSM_Overview_v4.png)

## Pre-requisites
- Tenant using Copilot Studio (agents created from the Copilot Studio portal)
- CoE Starter Kit (core) installed in an environment
- Account with Power Platform Administrator role to install the solution and create connections
- Power BI Desktop (to open the included `.pbit` templates)
- **For the "with Usage" template only:** [PPAC Reports Extractor](https://github.com/ValentinMaz/Power-Platform-Samples/tree/main/PPAC%20Reports%20Extractor) version **2026.12.17.1 or later**, with its three Copilot Studio reports set up (app registration, Power Platform reader role and Azure Key Vault, see the Extractor's README). Earlier versions of the Extractor save the old `MCSMessages` report, which this template no longer reads.

## What's Included
- Solution `CustomCoreEnhancedAgentsMetadata`, with:
  - Extended CoE tables: PVA Bot & PVA Bot Component with extra columns populated from the native `bot` / `botcomponent` tables
  - `Custom | Sync Template v4 (PVA)`: a customized copy of the CoE Kit's PVA sync flow, enriching agent & component data
  - `Custom CLEANUP - Admin | Sync Template v4 (Check Deleted)` and `Custom CLEANUP HELPER - Check Deleted v4 (PVA)`: customized copies of the CoE Kit's clean-up flows, marking agents as deleted when they no longer exist in their environment
- Two Power BI templates:
  - `Copilot Studio Monitor Template v4.pbit`: reports on agent configuration across the tenant (topics, tools, connectors, knowledge sources, access settings, harness type & features, agents needing attention, etc.)
  - `Copilot Studio Monitor Template with Usage v2.pbit`: everything above, plus a Usage page with Copilot Credits consumption per agent (requires the PPAC Reports Extractor)

Since version 2026.12.21.1, the solution identifies each agent by its **bot ID and environment**. A bot ID is only unique within one environment: agents in a copied or restored environment keep their bot IDs. Earlier versions used the bot ID alone, so two such agents shared one inventory row and overwrote each other at every sync. The CoE Kit's own *Check Deleted* flow can't match agents identified this way, which is why the solution now includes its own clean-up flows.

## Install the Solution
1. Download the solution package (Managed or Unmanaged) `CustomCoreEnhancedAgentsMetadata_2026_12_21_1` from this repository.
2. Import into the CoE Kit environment.
3. Configure required connections when prompted.
4. Turn off the CoE Kit's PVA sync flow `Admin | Sync Template v4 (PVA)`, then turn on the customized one from the solution, `Custom | Sync Template v4 (PVA)`.
5. Turn off the CoE Kit's clean-up flow `CLEANUP - Admin | Sync Template v4 (Check Deleted)`, then turn on the customized one from the solution, `Custom CLEANUP - Admin | Sync Template v4 (Check Deleted)`. Never run both. The customized flow still calls the CoE Kit's other `CLEANUP HELPER` child flows (apps, flows, etc.), so keep those on; check `Custom CLEANUP HELPER - Check Deleted v4 (PVA)` is on too.
6. Open the default solution and set the Environment Variable `FullInventory` to `Yes` (only needed for the first run).
7. Run the customized sync flow, and set `FullInventory` back to `No` afterwards.
8. Open the appropriate Power BI template in Power BI Desktop and fill in its parameters:
   - `Copilot Studio Monitor Template v4.pbit`, for agent configuration reporting only:
     - `CoEKitOrgUrl`: the CoE Kit environment URL, without `https://` (for example `contoso.crm4.dynamics.com`)
   - `Copilot Studio Monitor Template with Usage v2.pbit`, if you have the [PPAC Reports Extractor](https://github.com/ValentinMaz/Power-Platform-Samples/tree/main/PPAC%20Reports%20Extractor) installed and want Copilot Credits consumption reporting:
     - `CoEKitOrgUrl`: as above
     - `SPOSite`: the SharePoint site where the Extractor saves its reports (the Extractor's `PpacReportsSPSite`)
     - `SPOFolderPath`: the Extractor's root folder on that site (the Extractor's `PpacReportsSPFolderPath`, for example `/Shared Documents/PpacReports`). Only files under this folder are read, so a site holding more than one Extractor folder doesn't count credits twice.
9. Refresh to load agent & component data and publish if appropriate.

## Upgrade from an Earlier Version
1. Import the new solution over the existing one. Existing PVA Bot rows are kept: the sync flow finds them by bot ID and environment, and no duplicates are created.
2. Swap the clean-up flows, as in step 5 of the installation.
3. Run a full inventory once (steps 6 and 7 of the installation), so that agents which shared a row get their own and every component is attached to the agent of its own environment.
4. For the "with Usage" template: upgrade the PPAC Reports Extractor to 2026.12.17.1 or later and set up its Copilot Studio reports. The Extractor doesn't backfill these reports: its first run saves at most the last 30 days, so the Usage page starts from there. Consumption in the old `MCSMessages` files is not read anymore.
5. Open the new templates and fill in the parameters as in step 8 of the installation. The "with Usage" template has a new parameter, `SPOFolderPath`, and its SharePoint site parameter is now named `SPOSite`. Earlier versions of the solution and templates are in the `Archive` folder.

## Using the Power BI Report
- Overview & drill-through pages let you navigate from aggregate visuals down to individual agent configuration. Every page shows the date the data was last refreshed.
- The Overview page breaks down the agent population by harness type (Standard, Microsoft Copilot, and other types such as Copilot Chat or Customer Conversation) alongside other dimensions.
- The **Agents Needing Attention** page lists the agents with at least one of eight warning reasons: no authentication, maker credentials, orphaned, owner disabled, low moderation, HTTP actions, Computer Use, and unchanged for 180 days. Hover over a reason for its definition, and click the *by warning reason* chart to filter the agents (Ctrl+click to select several reasons; an agent matches any of them).

![Agents Needing Attention page](Screenshots/CSM_AgentsNeedingAttention.png)

- The Access Configuration and Other AI Features pages show key counts at a glance (for example agents available in Microsoft 365 Copilot, open to anyone, autonomous, or with web search on).
- Toggle inclusion/exclusion of SYSTEM-created agents to focus on user-created assets.
- Drill-through from any visual to the Agents table, then to a single Agent focus page listing related triggers, knowledge sources, tools, connectors, etc.
- Use the report filters to narrow down by environment, maker, published state, agent or harness.
- **"with Usage" template only:** the Usage page shows billed and non-billed Copilot Credits per agent over time, broken down by feature, tool, model or harness. It follows the report filters like every other page, so credits from deleted agents, SYSTEM-created agents and agents that aren't in the inventory are hidden by default. Clear those filters to compare totals with the Power Platform admin center or the PPAC Reports Extractor's own report. Credits from agents that aren't in the inventory are labelled `(unmatched)`.

![Usage page of the "with Usage" template](Screenshots/CSM_Usage_v2.png)

## Version History

| Solution | Templates | Changes |
|---|---|---|
| 2026.12.21.1 | v4 / with Usage v2 | Agents identified by bot ID and environment; customized *Check Deleted* clean-up flows; Agents Needing Attention page; Usage page rebuilt on the Copilot Studio licensing reports (credits instead of messages); new `SPOFolderPath` parameter; key-count cards and refresh date on every page; the GitHub Copilot harness is now labelled Microsoft Copilot |
| 2026.04.25.1 | v3-9 / with Usage v1-6 | Harness reporting (Standard vs. GitHub Copilot), skills and memory |

## Learn More
Full context, screenshots, and reasoning are in the blog article: https://www.powertricks.io/copilot-studio-monitor
