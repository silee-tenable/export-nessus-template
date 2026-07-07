---
name: export-nessus-template
description: Export scans and policies from Nessus, Tenable.io, or Tenable.sc to Tenable.io, preserving configurations, targets, and schedules
args: "source_url scan_id_or_name [--access-key KEY --secret-key SECRET] or path to .nessus file"
tools: [Read, Bash, WebFetch, mcp__tenable__scan_create, mcp__tenable__policy_create, mcp__tenable__policy_list_policies, mcp__tenable__policy_template_details, mcp__tenable__scan_list_scans, mcp__tenable__scan_configure]
---

# Export Nessus/Tenable Scans and Policies

This skill exports scans and policies from source systems (Nessus, Tenable.io, Tenable.sc) and creates them in Tenable.io, preserving all configurations, targets, credentials, and schedules.

## Workflow

### Mode 1: Export from Live System (Nessus/Tenable.io/Tenable.sc)

1. **Authenticate to source system**:
   - Use credentials from arguments (`--access-key`, `--secret-key`) OR environment variables:
     - `NESSUS_URL`, `NESSUS_ACCESS_KEY`, `NESSUS_SECRET_KEY` for Nessus
     - `SOURCE_TENABLE_URL`, `SOURCE_TENABLE_ACCESS_KEY`, `SOURCE_TENABLE_SECRET_KEY` for source Tenable instances
   - Detect system type from URL (Nessus: port 8834, Tenable.io: cloud.tenable.com, Tenable.sc: on-prem)

2. **Fetch scan or policy from source**:
   - **If scan name/ID provided**: GET `/scans/{id}` to retrieve full scan configuration including:
     - Scan name, description, targets, schedule, notifications
     - Policy settings, plugin configurations
     - Credentials and compliance audits
   - **If policy name/ID provided**: GET `/policies/{id}` to retrieve policy template
   - Handle API differences between Nessus, Tenable.io, and Tenable.sc

3. **Transform and create in Tenable.io**:
   - Map source configuration to Tenable.io API format
   - Create policy if needed using `mcp__tenable__policy_create`
   - Create scan using `mcp__tenable__scan_create` with all settings
   - Apply schedule, credentials, and advanced settings via `mcp__tenable__scan_configure`

4. **Verify and report**:
   - Confirm creation in Tenable.io
   - Report scan/policy ID and UI link
   - Note any settings that couldn't be automatically mapped

### Mode 2: Import from .nessus File

1. **Parse the Nessus XML file**: Extract configuration from .nessus file
2. **Create in Tenable.io**: Same as steps 3-4 above

## Key considerations

- **API Authentication**:
  - Nessus API: `X-ApiKeys: accessKey={KEY}; secretKey={SECRET}`
  - Tenable.io/sc: `X-ApiKeys: accessKey={KEY}; secretKey={SECRET}`
  - Always use HTTPS and validate SSL certificates

- **API Endpoints**:
  - **Nessus**: `https://{host}:8834/scans/{id}`, `/policies/{id}`
  - **Tenable.io**: `https://cloud.tenable.com/scans/{id}`, `/policies/{id}`
  - **Tenable.sc**: `https://{host}/rest/scan/{id}`, `/policy/{id}`

- **Scan configuration mapping**:
  - Preserve: targets, schedule (rrules), email notifications, scan zones
  - Credentials: map SSH, Windows, SNMP, database credentials to Tenable.io format
  - Plugins: family selection, individual plugin IDs, plugin preferences
  - Compliance: audit files and compliance checks

- **Policy template mapping**:
  - Basic Network Scan → "basic"
  - Advanced Scan → "advanced"
  - Discovery Scan → "discovery"
  - Web Application Tests → "webapp"
  - PCI Quarterly External Scan → "pci_quarterly_external_scan"
  - Custom policies → create new policy with full settings

- **Nessus XML structure** (for .nessus file imports):
  ```xml
  <NessusClientData_v2>
    <Policy>
      <policyName>Scan Name</policyName>
      <Preferences>
        <ServerPreferences>
          <preference>
            <name>TARGET</name>
            <value>192.168.1.0/24</value>
          </preference>
        </ServerPreferences>
      </Preferences>
    </Policy>
  </NessusClientData_v2>
  ```

## Example usage

**Export from Nessus with credentials as arguments:**
```
/export-nessus-template https://nessus.example.com:8834 "Weekly Network Scan" --access-key abc123 --secret-key xyz789
```

**Export from Tenable.io using environment variables:**
```
export SOURCE_TENABLE_URL=https://cloud.tenable.com
export SOURCE_TENABLE_ACCESS_KEY=abc123
export SOURCE_TENABLE_SECRET_KEY=xyz789
/export-nessus-template https://cloud.tenable.com 1234
```

**Import from .nessus file:**
```
/export-nessus-template /path/to/scan-template.nessus
```

The skill will authenticate, fetch the scan/policy, transform it, create it in Tenable.io, and report the results with a link to the new scan.
