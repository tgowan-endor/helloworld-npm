# helloworld-npm

Minimal private npm package used to probe Endor Labs **Google Artifact Registry** package-manager integrations with GitHub App (agentless) scans.

- Published to GAR: `us-central1-npm.pkg.dev/gowan-sandbox/endor-probe-npm`
- Consumed by [`test-private-package-npm`](https://github.com/tgowan-endor/test-private-package-npm)
- No secrets in this repo; Endor PackageManager supplies scan-time auth

```js
const pkg = require("@tgowan-endor/helloworld-npm");
console.log(pkg.success); // true
```
# lab full-scan probe 2026-12-11T08:20:51.1977501-06:00
