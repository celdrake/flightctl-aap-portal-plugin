# Compatibility matrix

| Plugin version | Backstage | AAP Portal host API | flightctl |
| -------------- | --------- | ------------------- | --------- |
| 0.1.0-alpha.0  | 1.54.9    | 0.1.0               | 1.4.x     |

- **Backstage**: `backstage.json` in the repo root; it is also exported as `supported-versions` in each package's `dist-dynamic/package.json`.
- **AAP Portal host API**: `FLIGHTCTL_AAP_PORTAL_API_VERSION` in `plugins/flightctl-aap-portal-plugin/src/manifest.ts`. It must match the host's `HOST_API_VERSION` (pre-1.0.0: major and minor).
- **flightctl**: this table is the only place the supported flightctl version is declared; the repo has no in-repo source of truth. Check the flightctl release notes before bumping.

Update this file in the same PR that bumps `backstage.json`, the host API version, or the supported flightctl version.
