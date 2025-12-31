# Bug Bounty Playbook

## Recon output requirements

Before running any tools that read from the `recon/` directory, ensure the aggregator step has produced the consolidated files below for the current target:

- `recon/{target}_subdomains.txt` (combined output from subdomain tooling such as `subfinder`, `assetfinder`, `amass`, etc.)
- `recon/{target}_urls.txt` (combined output from URL tooling such as `gau`, `waybackurls`, `hakrawler`, etc.)

These files are the canonical inputs for downstream recon tooling that expects `recon/` inputs.
