# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Salesforce SFDX project for the **Distrigo** demo org. Target org alias: `claudeorg` (`storm.9f965bf8c22e84@salesforce.com`). All metadata lives under `force-app/` and is deployed to / retrieved from that org.

## Common Commands

```bash
# Deploy everything
sf project deploy start --source-dir force-app --target-org claudeorg

# Deploy a single metadata type or component
sf project deploy start --metadata "CustomField:Account.Potential__c" --target-org claudeorg
sf project deploy start --metadata "Layout:Account-SDO - Account" --target-org claudeorg

# Retrieve a component from the org (to sync local files after manual changes in Setup)
sf project retrieve start --metadata "Layout:Account-SDO - Account" --target-org claudeorg

# Validate (dry-run deploy, no changes applied)
sf project deploy start --source-dir force-app --target-org claudeorg --dry-run

# Run anonymous Apex
sf apex run --file path/to/script.apex --target-org claudeorg

# SOQL query
sf data query --query "SELECT Name, Automated_Visit_Duration__c FROM Account WHERE Name LIKE 'Distrigo%'" --target-org claudeorg
```

## Architecture

### What's deployed

| Component | Path | Purpose |
|---|---|---|
| 4 picklist fields on Account | `force-app/main/default/objects/Account/fields/` | `Potential__c`, `Performance__c`, `Visit_Frequency__c`, `Customer_Type__c` |
| 1 formula field on Account | same | `Automated_Visit_Duration__c` — calculates visit duration (10–120 min) |
| Page layout | `force-app/main/default/layouts/` | SDO - Account layout with a "Visit Planning" section |
| Permission set | `force-app/main/default/permissionsets/Distrigo_Fields.permissionset-meta.xml` | Grants read/edit FLS on all 5 fields; must be assigned to any user who needs to see them |

### Formula logic (`Automated_Visit_Duration__c`)

Three-tier hierarchy evaluated in order:
1. `Potential=A + Frequency=Weekly + Performance=1` → **120**
2. `Potential=C + Performance=3 + Frequency=Yearly`:
   - Customer Type is Authorised Repairers, Bodyshops, or IMTs → **30**
   - Customer Type is Fleets or Eurorepar → **60**
3. Everything else → **60**

### FLS note

New custom fields on this org require the `Distrigo_Fields` permission set to be visible/queryable. After any new field deployment, assign the PS if the field isn't appearing:
```bash
sf data create record --sobject PermissionSetAssignment --target-org claudeorg \
  --values "AssigneeId='<userId>' PermissionSetId='<psId>'"
```

### Demo records

Three Account records exist in the org to showcase the formula:
- **Distrigo Demo - Max Visit** → 120 min
- **Distrigo Demo - Low Tier Fleet** → 60 min
- **Distrigo Demo - Low Tier Repairer** → 30 min
