# Automode OpenWiki

Automode is a repository-scoped Pi extension launched with `/automode`. A guarded Main Session owns the Coordinator, which dispatches independent Ticket Sessions through four selectable stages: Auto-Triage, Auto-Grilling, Auto-Implement, and Auto-Review.

The launch Bridge hands the child process an immutable **Automode Runtime Snapshot**. Auto-Grilling and Auto-Review use three fixed Panel seats—Pi / `openai-codex/gpt-6-astra`, Pi / `github-copilot/claude-fable-5`, and Pi / `azure-foundry/FW-Kimi-K3`—and add the captured Main Session execution as a fourth seat only when its provider/model matches none of the fixed seats. Personal-WeChat remains outside the Automode MVP.

## Start here

- [Detailed quickstart](quickstart) — task routing, source entry points, focused tests, and minimal validation commands.
- [Architecture overview](Architecture-overview) — system boundaries, durable run state, startup ordering, and lifecycle controls.
- [Launch and automation](Launch-and-automation) — `/automode` handoff, snapshot integrity, stage selection, and local documentation refresh.
- [Coordinator](architecture-coordinator) — tracker reconciliation, dispatch, retries, and Ticket Session lifecycle.
- [Dashboard](architecture-dashboard) — loopback dashboard, supervision projection, and Tailscale exposure.
- [Panels](architecture-panels) — fixed/inherited seats and review or grilling behavior.
- [Skills catalog](skills-catalog) — bundled skill ownership, attestation, and stage mapping.
- [Operations](Operations) — issue coordination and local-only OpenWiki maintenance.

## Source anchors

- [`README.md`](https://github.com/stanley50z/sz-pi-auto-mode/blob/main/README.md)
- [`CONTEXT.md`](https://github.com/stanley50z/sz-pi-auto-mode/blob/main/CONTEXT.md)
- [`docs/automode-launch.md`](https://github.com/stanley50z/sz-pi-auto-mode/blob/main/docs/automode-launch.md)
- [`src/capability-profile.ts`](https://github.com/stanley50z/sz-pi-auto-mode/blob/main/src/capability-profile.ts)
