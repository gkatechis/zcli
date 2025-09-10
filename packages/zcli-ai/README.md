# ZCLI AI Package

AI-powered development tools for the Zendesk CLI.

## Changes Made to Main ZCLI Repository

This section tracks all modifications made outside the `packages/zcli-ai/` directory.

### 1. Main ZCLI Package Configuration
**File**: `packages/zcli/package.json`

**Changes Made**:
- Added dependency: `"@zendesk/zcli-ai": "^1.0.0-beta.53"`
- Added plugin to OCLIF plugins array: `"@zendesk/zcli-ai"`
- Added AI topic definition:
  ```json
  "ai": {
    "description": "AI-powered development tools"
  }
  ```

**Purpose**: Registers the zcli-ai package as a plugin with the main ZCLI binary, enabling `zcli ai:*` commands.

---

## Commands

### `zcli ai:ts`
AI-powered troubleshooting for Zendesk app development.

**Status**: In development

## Development Notes

This package follows the established ZCLI monorepo patterns:
- Uses OCLIF v1.12.0 for command framework
- Matches TypeScript configuration of existing packages
- Follows same build and test patterns
- Version synchronized with main ZCLI release cycle