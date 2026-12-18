# Flightctl Ansible Automation Portal plugin

This plugin adds fleet management pages to the Ansible Automation Portal for
Flight Control edge assets.

## What users can do

- Browse fleets and review device status summaries.
- Open fleet details to inspect devices, events, operating systems, and apps.
- Set a fleet's operating system target from the software catalog, when they
  have permission to update fleets.
- Open a fleet in the configured Flight Control UI for app, maintenance-window, and
  other device management.
- Switch Flight Control organizations when they have access to more than one.

The fleet pages are available at `/edge-management/fleets`. Opening
`/edge-management` redirects to the fleet list.

## Prerequisites

- An AAP Portal / RHDH host whose host API version matches the plugin's
  (`0.1.0`; see `COMPATIBILITY.md` in the repo root).
- A Flight Control API endpoint reachable over HTTPS from the portal backend.
- To login, your user needs at least one Flight Control organization matching a Portal
  organization they belong to; matches are narrowed to Portal organization
  memberships, so a user with no matching organization sees no fleets.

## Portal operator setup

Configure the plugin in the host Portal application's configuration:

```yaml
flightctlAapPortalPlugin:
  enabled: true
  brandName: Flight Control
  api:
    baseUrl: https://api.flightctl.example.com
    skipTlsVerify: false
  ui:
    baseUrl: https://ui.flightctl.example.com
```

`enabled` defaults to `true`. `brandName` defaults to `Flight Control` and
controls the name shown in the plugin's messages and links.

`api.baseUrl` is required and must point to the HTTPS Flight Control API. `ui.baseUrl`
is optional; when configured, the plugin shows links to the Flight Control UI.
`api.skipTlsVerify` defaults to `false`. Enable it only when a non-production
Flight Control endpoint uses a self-signed certificate.

When `api.baseUrl` is missing, every backend route returns 500 with
`Configure flightctlAapPortalPlugin.api.baseUrl.` and the plugin health status
reports `DEGRADED`.

Setting `enabled: false` hides the plugin's frontend pages; the backend keeps
serving its routes. Configuration (including the backend-only `api.*` keys)
lives in the host's app-config — the same file(s) that hold the `portal.*`
config — not in `dynamic-plugins.yaml`, which only installs and enables the
plugins.

## Fleet update authorization

The backend registers the host permission
`flightctl-aap-portal-plugin.fleet.update` (action `update`) and requires the
host permission policy to allow it before submitting a fleet update.
Grant the host permission only to users trusted to edit fleets. Flight Control's
`fleets.patch` permission allows changes to any writable fleet field, subject
to its validations. The plugin's current capabilities are only to edit the OS, while the
registered operation accepts changes under `/spec`; future UI features can be implemented
without making changes to the operation contract.

In an RHDH host using RBAC, enable the permission backend if it is not already
enabled and add an allow rule to the configured policy CSV:

```yaml
permission:
  enabled: true
  rbac:
    policies-csv-file: ./rbac/rbac-policy.csv
```

```csv
p, role:default/fleet-updaters, flightctl-aap-portal-plugin.fleet.update, update, allow
g, group:default/fleet-operators, role:default/fleet-updaters
```

Merge the YAML into the host's existing configuration and policy file, and
replace the example role and group with the entities used by your deployment.
Users also need the Flight Control `fleets.patch` permission in the selected
organization; the host permission and Flight Control permission are separate checks.

## Sidebar navigation

The Portal sidebar is configured by the host. Add this page to the existing
`portal.navigation.items` list to show an Edge fleets link:

```yaml
portal:
  navigation:
    items:
      - id: edge-fleets
        page: page:flightctl-aap-portal-plugin/fleets
        title: Edge fleets
```

Merge this item into the deployment's existing list. The `Edge` item declared
by `AppProfileMenuItemBlueprint` appears in the account menu; it does not add a
sidebar item.
