# Security Policy

## Supported Versions

IPBar is a small, actively maintained open-source project. Only the
**latest release** is supported — please update before reporting an issue.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, use GitHub's private reporting flow:

1. Go to the [Security tab](https://github.com/NonBytes/IPBar/security).
2. Click **"Report a vulnerability"** to open a private advisory.

This keeps the report confidential until a fix is available.

You should expect an initial response within a few days. This is a
personal project maintained in spare time, so please be patient — valid
reports will be fixed and a new release cut as soon as reasonably possible.

## Scope

**In scope:**
- The IPBar application code (`Sources/`), build scripts (`build.sh`,
  `Tools/`), and anything shipped in a release `.dmg`/`.app`.

**Out of scope:**
- The third-party public-IP / geolocation providers IPBar queries
  (`ipify.org`, `icanhazip.com`, `ipwho.is`, `ipinfo.io`, `ipapi.co`) —
  report issues with those services to their own maintainers.
- Issues that require physical access to an already-unlocked Mac, or a
  Mac where the user has disabled standard macOS protections (Gatekeeper,
  SIP, etc.).

## What IPBar Does With Your Data

For context when assessing impact:

- All network/interface scanning (interfaces, ARP table, routes, open
  ports, LAN devices) happens **locally** via macOS APIs and syscalls —
  nothing is sent anywhere.
- The only network requests IPBar makes are to resolve your **public IP**
  and (optionally) its **ISP/country**, both of which can be disabled
  entirely in Settings.
- History (public-IP changes over time) is stored locally in
  `UserDefaults`; nothing is synced or uploaded.
- IPBar never handles passwords, tokens, or other credentials.

See the [README](README.md#data--persistence) for more detail.
