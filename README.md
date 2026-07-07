# Export Nessus Template

A Claude Code skill that exports scans and policies from Nessus, Tenable.io, or Tenable.sc to Tenable.io, preserving all configurations, targets, and schedules.

## What it does

This skill automates the migration of vulnerability scans and policies between Tenable platforms. It can:

- Export scans from Nessus, Tenable.io, or Tenable.sc
- Import scans from `.nessus` XML files
- Recreate scans in Tenable.io with full configuration preservation
- Map scan settings, targets, schedules, credentials, and plugin configurations
- Handle API differences between source platforms

## Prerequisites

- **Claude Code** with the Tenable MCP server configured
- **Source system credentials** (Nessus, Tenable.io, or Tenable.sc access keys)
- **Destination Tenable.io credentials** (configured in your MCP server)

## Installation

1. Copy `SKILL.md` to your Claude Code skills directory:
   ```bash
   cp SKILL.md ~/.claude/skills/export-nessus-template.md
   ```

2. Ensure the Tenable MCP server is configured with your Tenable.io credentials

## How to use

### Export from a live system

Provide the source URL and scan name/ID, along with credentials:

```
/export-nessus-template https://nessus.example.com:8834 "Weekly Network Scan" --access-key abc123 --secret-key xyz789
```

Or use environment variables:

```bash
export SOURCE_TENABLE_URL=https://cloud.tenable.com
export SOURCE_TENABLE_ACCESS_KEY=abc123
export SOURCE_TENABLE_SECRET_KEY=xyz789
```

Then invoke:
```
/export-nessus-template https://cloud.tenable.com 1234
```

### Import from a .nessus file

```
/export-nessus-template /path/to/scan-template.nessus
```

## How it works

1. **Authenticates** to the source system (Nessus, Tenable.io, or Tenable.sc)
2. **Fetches** the scan or policy configuration via REST API
3. **Transforms** the configuration to Tenable.io format, mapping:
   - Scan targets and schedules
   - Email notifications and scan zones
   - Credentials (SSH, Windows, SNMP, database)
   - Plugin families and individual plugin settings
   - Compliance audit files
4. **Creates** the scan in Tenable.io using MCP tools
5. **Reports** the new scan ID and UI link

## Supported platforms

- **Source systems**: Nessus (Professional/Manager), Tenable.io, Tenable.sc
- **Destination**: Tenable.io
- **File formats**: `.nessus` XML export files

## Integrations

- Tenable.io (via Tenable MCP server)
- Nessus
- Tenable.sc

## Known limitations

- Some advanced Tenable.sc-specific features may not have direct Tenable.io equivalents
- Custom compliance policies may need manual review
- Scan zones must exist in the destination Tenable.io instance

## License

MIT
