<!--
  Catalog fragment — maintain via create-collection workflow (assistant + maintainer + PR review).
  Golden sources: skills/*/SKILL.md, README.md, CLAUDE.md, marketplace/rh-agentic-collection.yml
-->

### Prerequisites

- Claude Code CLI or IDE extension (if using Claude Code)
- OpenShift cluster
- **`oc`** / **`kubectl`** access and a kubeconfig for the **`openshift`** MCP flows
- Podman (recommended) for the containerized **OpenShift** MCP, or adjust per README for your OS
- OpenShift filesystem and lowlevel MCP servers

### Environment setup

Names must match **`mcps.json`**. Do not commit secrets.

**Cluster API (OpenShift MCP):**

```bash
export KUBECONFIG="/path/to/your/kubeconfig"
```

**Openshift Filesystem MCP:**

```bash
export OPENSHIFT_FILESYSTEM_MCP_URL="https://your-openshift-filesystem-mcp-route.openshift-ai.svc.cluster.local:8080"
```

**Openshift lowlevel MCP:**

```bash
export OPENSHIFT_LOWLEVEL_MCP_URL="https://your-openshift-lowlevel-mcp-route.openshift-ai.svc.cluster.local:8080"
```

### Installation (Lola)

```bash
lola install -f telco-openshift
```

Module path: **`telco-openshift`** in **`marketplace/telco-agentic-collection.yaml`**. See the root [README.md](../../README.md) for full setup.

### Installation (Claude Code)

```bash
lola install -f telco-openshift -a claude-code
```

### Installation (Cursor)

```bash
lola install -f telco-openshift -a cursor
```

### MCP configuration

Servers are defined in **`mcps.json`**: **`openshift`** (Podman + **`KUBECONFIG`** mount), **`openshift-filesystem-mcp`** (**`OPENSHIFT_FILESYSTEM_MCP_URL`**), and **`openshift-lowlevel-mcp`** (**`OPENSHIFT_LOWLEVEL_MCP_URL`**). Use **`${...}`** placeholders only; never echo kubeconfig or token contents.

**Linux vs macOS:** the **`openshift`** entry may add user-namespace flags for `KUBECONFIG` readability on Linux; on macOS Podman-in-VM may require README adjustments.

