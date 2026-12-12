## GitHub Copilot Chat

- Extension: 0.74.0 (prod)
- VS Code: 1.146.0 (69047191fc427f2f92828279aae1d90d8eeda7ab)
- OS: darwin 25.5.0 arm64
- GitHub Account: prasanthmohanbtech

## Network

User Settings:
```json
  "http.systemCertificatesNode": true,
  "telemetry.telemetryLevel": "all",
  "github.copilot.advanced.debug.useElectronFetcher": true,
  "github.copilot.advanced.debug.useNodeFetcher": false,
  "github.copilot.advanced.debug.useNodeFetchFetcher": true
```

Connecting to https://api.github.com:
- DNS ipv4 Lookup: 20.207.73.85 (37 ms)
- DNS ipv6 Lookup: ::ffff:20.207.73.85 (1 ms)
- Proxy URL: None (2 ms)
- Electron fetch (configured): HTTP 200 (40 ms)
- Node.js https: HTTP 200 (94 ms)
- Node.js fetch: HTTP 200 (103 ms)

Connecting to https://api.individual.githubcopilot.com/_ping:
- DNS ipv4 Lookup: 140.82.114.22 (1 ms)
- DNS ipv6 Lookup: ::ffff:140.82.114.22 (1 ms)
- Proxy URL: None (1 ms)
- Electron fetch (configured): HTTP 200 (319 ms)
- Node.js https: HTTP 200 (1021 ms)
- Node.js fetch: HTTP 200 (797 ms)

Connecting to https://proxy.individual.githubcopilot.com/_ping:
- DNS ipv4 Lookup: 20.199.39.224 (9 ms)
- DNS ipv6 Lookup: ::ffff:20.199.39.224 (8 ms)
- Proxy URL: None (3 ms)
- Electron fetch (configured): HTTP 200 (178 ms)
- Node.js https: HTTP 200 (581 ms)
- Node.js fetch: HTTP 200 (612 ms)

Connecting to https://mobile.events.data.microsoft.com/OneCollector/1.0?cors=true&content-type=application/x-json-stream (Electron fetch): HTTP 200 (379 ms)
Connecting to https://telemetry.individual.githubcopilot.com/telemetry (Node.js https): HTTP 200 (985 ms)
Connecting to https://default.exp-tas.com/vscode/ab (Node.js fetch): HTTP 200 (93 ms)

Number of system certificates: 2

## Notes

- Active fetcher: Electron fetch.
- For corporate networks also see: [Troubleshooting firewall settings for GitHub Copilot](https://docs.github.com/en/copilot/troubleshooting-github-copilot/troubleshooting-firewall-settings-for-github-copilot).