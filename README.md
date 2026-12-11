# SSB by SPARX

**An alert is only the beginning.** SSB is an on-site security system being built in Japan. It uses an AI agent to support authorized incident response. It is designed for small teams that need to decide what to protect, what they can do after an alert, and how to tell whether that action worked.

**Current stage:** The [project site](https://sparx-vps.com/ssb/) is live. The security product is in development, not a production deployment. The [Orynth project](https://www.orynth.dev/projects/ssb) is the listing, not a proof of product readiness.

![SSB workflow: agree on scope, detect a change, act with permission, and verify the result.](gallery/01-idea.jpg)

## Why now

Japan’s Personal Information Protection Commission handled **5,951 personal data breach and related incident reports** in July–September 2026. The figure measures reports handled, not confirmed cyberattacks. [Source: quarterly report, 25 November 2026](https://www.ppc.go.jp/files/pdf/261125quarter-report_roueihoukoku.pdf#page=1). The practical question for a team is what to do when an alert touches work that needs to keep running.

## The workflow

1. **Scope:** Choose one important workflow and agree on what can be observed, what must keep running, and who owns the first response.
2. **Observe:** A dedicated on-site security PC reads approved signals, such as system logs or mirrored traffic, without sitting inline. The core includes a local security console where authorized staff can review events and approve nondelegated actions. A central approval server is not part of the base design.
3. **Respond:** The local engine is designed to start the first response automatically when it is pre-authorized and supported. The agent investigates, decides and acts within the delegated scope. A human must approve actions outside that scope; if neither authority nor evidence is sufficient, notify and leave systems unchanged.
4. **Verify:** Check the result separately and record both the action and any remaining unknowns. A request is not proof that an action took effect.

Website monitoring is one use case, not the whole product. A dedicated VPS may add an external view of agreed reachable services; it is not sold on its own. SSB is designed to work alongside existing security tools and people, not replace them.

## Read more

- [Development status and evidence](docs/STATUS.md)
- [Fictional member-site scenario and validation plan](docs/MEMBER-SITE.md)
- [Gallery and text equivalents](docs/GALLERY.md)
- [Project notes and update history](CHANGELOG.md)
- [Reporting a security concern](SECURITY.md)
- [日本語の概要](README.ja.md)

This repository contains public documentation and diagrams, not the product source code. Diagrams explain the design; they are not live screenshots or production results.

Follow the build on [@SparxCS](https://x.com/SparxCS).
