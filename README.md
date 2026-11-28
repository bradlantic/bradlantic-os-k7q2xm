# Brad OS — AI operating system hub

This public repository hosts the browser-based Brad OS interface. **A dashboard is not evidence that NOVA agents or cross-app integrations are running.**

## Open
- [Main dashboard](https://bradlantic.github.io/bradlantic-os-k7q2xm/)
- [AI operating system](https://bradlantic.github.io/bradlantic-os-k7q2xm/ai-operating-system.html)
- [Command center](https://bradlantic.github.io/bradlantic-os-k7q2xm/command-center.html)
- [Fleet audit](https://bradlantic.github.io/bradlantic-os-k7q2xm/fleet-audit.html)

## How it works
`index.html` hosts four same-origin tabbed iframes. `manifest.webmanifest` supplies home-screen installation metadata. `sw.js` fetches documents network-first and uses cached pages offline.

The header's **Live** label is presentation text, not a verified agent-health measurement. File timestamps are not automation-success evidence.

## Verification checklist
1. Check the commit and successful GitHub Pages deployment in [Actions](https://github.com/bradlantic/bradlantic-os-k7q2xm/actions).
2. Open the deployed site on phone and desktop. Check all four tabs and reload.
3. Test offline caching after one successful online visit. Restore connectivity and verify fresh content.
4. Compare each claimed agent/integration with actual authorized provider logs, representative task output, and private Notion status records.
5. Keep new spend at $0. Do not store keys, personal details or private project-memory dumps in this public repository.

## Continuity and operational standards
Shared AI Memory in Notion is the project continuity record. Consult **Active** Facts and **Continuity Rules + Project Status** before workflow changes.

An agent is operational only when its software has been installed into an authorized isolated runtime, configured with a permitted $0 inference provider, completed a representative real task, produced verified output, and reported back. A fleet diagram, GitHub repository discovery, or configured button alone does not count.

## Engineering backlog
- Implement a real authenticated health feed before displaying operational status.
- Add free automated HTML/link validation and smoke tests.
- Track per-agent source/license, isolated installation, quota, tests and failures in the authorized registry.
- Stage updates, verify deployment, and retain rollback before replacing working flows.
