# Telco 5G RAN and Network SRE

Agentic skills for OpenShift SR-IOV pod network health checking and diagnostic analysis.

## Overview

This module provides AI-powered skills for Network SREs and OpenShift Administrators working with 5G RAN, mobile core, and telco cloud infrastructure. The primary skill diagnoses and validates SR-IOV network configurations for OpenShift pods to ensure high-performance networking.

## Available Skills

### check-sriov-pod-network-health

Run a complete health check of the network for an OpenShift pod that uses SR-IOV. Use this when troubleshooting high latency, verifying SR-IOV configuration, or checking the health of a pod running high-performance workloads.

**What it does:**

- Checks OpenShift node configuration (CPU, PerformanceProfile)
- Validates pod configuration (annotations, QoS, throttling)
- Examines node network configuration (MTU, NIC errors)
- Inspects kernel networking settings (buffers, softnet, SMI)
- Generates a comprehensive health report with PASS/WARN/FAIL status

**Usage:**

```
Check SR-IOV network health for pod <name> in namespace <ns>
```

**References:**

| Resource | Description |
|----------|-------------|
| [SR-IOV Network Operator docs](https://docs.openshift.com/container-platform/latest/networking/network_sriov/understanding-sriov-operator.html) | OpenShift SR-IOV Operator documentation |
| [Performance Addon Operator docs](https://docs.openshift.com/container-platform/latest/scalability_and_performance/about-performance-addon-operator.html) | Performance profiles and cluster tuning |

## MCP Servers

This module is designed to work with the following MCP servers, configured in [mcps.json](mcps.json):

| Server | Role |
|--------|------|
| **openshift** | Kubernetes resource operations, pod logs, events -- baseline cluster access via Podman container. |
| **openshift-filesystem-mcp** | Read-only access to OpenShift node host paths (`/etc`, `/sys`, `/proc`, `/usr`). |
| **openshift-lowlevel-mcp** | Ethtool statistics, CPU MSR registers, process and IRQ affinity information. |

### Environment Variables

| Variable | Description |
|----------|-------------|
| `KUBECONFIG` | Path to your OpenShift kubeconfig file. Mounted read-only into the `openshift` MCP container. |
| `OPENSHIFT_FILESYSTEM_MCP_URL` | HTTPS URL for the filesystem MCP server HTTP endpoint. |
| `OPENSHIFT_LOWLEVEL_MCP_URL` | HTTPS URL for the lowlevel MCP server HTTP endpoint. |

## Installation

### Prerequisites

- Claude Code CLI or IDE extension
- OpenShift cluster with `oc`/`kubectl` access
- Podman (for the containerized OpenShift MCP server)

### Install via Lola

```bash
# One-time: add marketplace
lola market add telco-agentic-collections https://raw.githubusercontent.com/javierpena/telco-agent-collection/main/marketplace/telco-agentic-collection.yaml

# Install this module
lola install -f telco-openshift
```

### Install for a specific agent

```bash
# Claude Code
lola install -f telco-openshift -a claude-code

# Cursor
lola install -f telco-openshift -a cursor
```

Verify installation:

```bash
lola list
```

## Sample Workflow

```
User: "Check SR-IOV network health for pod <pod-name> in namespace <namespace>"
  -> check-sriov-pod-network-health performs multi-step diagnostic
  -> Reports PASS/WARN/FAIL for each check category

User: "What should I fix first?"
  -> check-sriov-pod-network-health suggests prioritized next steps
```

## License

Apache License 2.0 - see [LICENSE](../LICENSE) for details.
