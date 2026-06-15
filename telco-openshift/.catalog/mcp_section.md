<!--
  Catalog fragment — maintain via create-collection workflow (assistant + maintainer + PR review).
  Golden sources: skills/*/SKILL.md, README.md, CLAUDE.md, marketplace/rh-agentic-collection.yml
-->

| Server | Role |
|--------|------|
| **openshift** | Kubernetes resource operations, pod logs, events — baseline cluster access. |
| **openshift-filesystem-mcp** | Read-only access to OpenShift node host paths (/etc, /sys, /proc, /usr) |
| **openshift-lowlevel-mcp** | Ethtool statistics, CPU MSR registers, list of processes or IRQs allowed to run on a specific CPU. |

Configure servers through **`mcps.json`**; skills must be invoked instead of calling MCP tools directly from the agent.
