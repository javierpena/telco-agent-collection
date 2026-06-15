# Agentic Collections for Telco operations on Red Hat OpenShift clusters

**AI skills and automation for Telco operations on Red Hat OpenShift clusters** — specialized collections for SREs, network engineers, and operators working with 5G RAN, mobile core, and telco cloud infrastructure.

## Installation (Lola package manager)

Install collections using [Lola](https://github.com/LobsterTrap/lola), the AI skills package manager. **Installation applies to the current folder only** — run commands from your project directory.

### One-time setup: add marketplace

```bash
lola market add telco-agentic-collections https://raw.githubusercontent.com/javierpena/telco-agent-collection/main/marketplace/telco-agentic-collection.yaml
```

### Install a module

```bash
lola install -f telco-openshift
```

---

## Available Collections

| Pack | Skills | Description | Persona |
|------|--------|-------------|---------|
| [telco-openshift](telco-openshift/README.md) | 1 |  SR-IOV pod network health checking and comprehensive diagnostics for OpenShift pods using SR-IOV. | Network SRE |
| **Total** | **1** | — | — |

---

## Installation

```bash
lola market add telco-agentic-collections https://raw.githubusercontent.com/javierpena/telco-agent-collection/main/marketplace/telco-agentic-collection.yaml
lola install -f telco-openshift
```

Verify installation:
```bash
lola list
```

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on adding new skills or packs.

---

## License

Apache License 2.0 - see [LICENSE](LICENSE) for details.
