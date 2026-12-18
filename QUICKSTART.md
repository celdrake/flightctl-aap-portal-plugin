# Quickstart: deploy the plugin in an AAP Portal host

Minimal end-to-end setup for deploying the published OCI artifact in a target
Ansible Automation Portal. For the full reference, see
[plugins/flightctl-aap-portal-plugin/README.md](plugins/flightctl-aap-portal-plugin/README.md)
and [build-oci-artifacts.md](build-oci-artifacts.md).

## Prerequisites

- An AAP Portal / RHDH host whose host API version matches the plugin
  (`0.1.0`; check [COMPATIBILITY.md](COMPATIBILITY.md) and the host before
  deploying). The artifact is only valid inside the AAP Portal runtime; the
  frontend keeps `@ansible/aap-app-auth` and `@ansible/portal-extension-api`
  as host-provided peers.
- A Flight Control API endpoint reachable over HTTPS from the portal backend.
- The login user needs at least one Flight Control organization matching a Portal
  organization they belong to. Users whose Portal organizations match no
  Flight Control organization see no fleets.
- The tag of `flightctl-aap-portal-plugin` to deploy.

## 1. Install the dynamic plugins

Reference the same image twice in the host's `dynamic-plugins.yaml`, once per
package, and enable both:

```yaml
plugins:
  - package: oci://quay.io/flightctl/flightctl-aap-portal-plugin:<tag>!internal-backstage-plugin-flightctl-aap-portal-plugin
    enabled: true
  - package: oci://quay.io/flightctl/flightctl-aap-portal-plugin:<tag>!internal-backstage-plugin-flightctl-aap-portal-plugin-backend
    enabled: true
```

`dynamic-plugins.yaml` only installs and enables the plugins. Configuration
goes in the host's app-config (the same file(s) that hold the `portal.*`
config), not in `dynamic-plugins.yaml`.

## 2. Configure the plugin

Merge into the host app-config:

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

- `api.baseUrl` is **required** and must use HTTPS. The backend uses it for
  organization discovery and all calls to the Flight Control API. If it is missing, every
  backend route returns 500 with `Configure flightctlAapPortalPlugin.api.baseUrl.`
  and the plugin health status reports `DEGRADED`.
- `api.skipTlsVerify` defaults to `false`; enable only for non-production
  endpoints with self-signed certificates.
- `brandName` (default `Flight Control`), `ui.baseUrl`, and `enabled: false`
  are optional. `ui.baseUrl` enables links out to the Flight Control UI; when unset,
  those links are hidden. `enabled: false` hides the frontend pages but the
  backend keeps serving its routes.

## 3. Grant permission for fleet updates (optional)

Only needed to let users change a fleet's OS target. Reading fleets requires
no host permission.

Enable the permission backend and allow the operation in the policy CSV:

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

Replace the example role and group with your deployment's entities. Only users with permission to edit fleets
in Flight Control for the selected organization will be allowed to update fleets in this plugin.

## 4. Add a sidebar entry (optional)

The `Edge` item in the account menu is always contributed by the plugin. To
also show an Edge fleets link in the sidebar, merge into the existing
`portal.navigation.items` list:

```yaml
portal:
  navigation:
    items:
      - id: edge-fleets
        page: page:flightctl-aap-portal-plugin/fleets
        title: Edge fleets
```

## 5. Verify deployment readiness

- Backend health shows `READY` (not `DEGRADED`) once `api.baseUrl` is set.
- Open `/edge-management/fleets` (or `/edge-management`, which redirects).
- If the fleet list loads but a user cannot update an OS target, check both
  authorization layers: the host allow rule and the Flight Control
  `fleets.patch` permission in the selected organization.
