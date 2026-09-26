# Files

- [Sidebar](_Sidebar)
- [Automode capability boundary](architecture-capability-boundary) - Defines the allowlisted skills, tools, models, settings, guidance, and project-resource rules exposed to Automode sessions, plus canonical provenance attestation.
- [Automode Coordinator and Ticket Sessions](architecture-coordinator) - Runtime coordination for GitHub workflow discovery, stage precedence, Ticket Session dispatch, bookkeeping recovery, retries, and isolated Git workspaces.
- [Automode Coordinator dashboard and Stage Lanes](architecture-dashboard) - The local Coordinator-owned web dashboard that projects Stage Candidates and Ticket Session activity, exposes safe supervision commands, and keeps process-local Stage Operating State separate from the Automode Run Record.
- [Files](architecture-index)
- [Architecture overview](Architecture-overview) - Runtime architecture for the Automode bridge, immutable runtime snapshot, fail-closed startup, controlled capability session, Main Session, and repository Coordinator lifecycle, including relaunch configuration replacement.
- [Review Panel and controlled advisory seats](architecture-panels) - The configurable Panel runtime used by Auto-Grilling and Auto-Review, including fixed and inherited Pi seats, isolated child processes, immutable context, hidden peers, execution profiles, and read-only advisory tools.
- [Automode OpenWiki](Home) - Concise landing page for the Automode architecture, launch workflow, Coordinator, dashboard, Panels, skills, integrations, and operations documentation.
- [Automode fast mode](integrations-fast-mode) - The controlled `/fast` extension persists an OpenAI priority-request toggle, scopes it to supported APIs, and synchronizes state across sessions.
- [Files](integrations-index)
- [Launch and automation](Launch-and-automation) - The Automode launch workflow from normal Pi through launch-baseline stage selection, immutable runtime snapshot, child-process handoff, fail-closed startup, capability attestation, and guarded Main Session startup.
- [Operations](Operations) - Repository operating conventions for GitHub issue coordination, local OpenWiki maintenance, and narrow validation of the TypeScript package.
- [OpenWiki quickstart](quickstart) - Entry point for navigating the Automode repository architecture, launch workflow, capability boundary, bundled skills, integrations, and focused validation paths.
- [Bundled Automode and native skills](skills-catalog) - Map of the repository's native shared/support skills and Automode stage-specific skills, including how capability profiles select them.
- [Files](skills-index)
- [Integrations: personal WeChat](WeChat-integration) - Planned Personal-WeChat/OpenClaw channel integration; the repository contains no implementation or stable message contract yet.
- [Files](workflows-index)
