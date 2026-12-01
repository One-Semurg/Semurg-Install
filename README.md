# Install Semurg

Semurg is a self-hosted memory for AI agents (a knowledge graph, vectors and graph RAG in one store) and a database for
the data around them. The first node is free, needs no account and no licence key, and sends nothing home.

**Requirements:** Linux on an Intel or AMD x86-64 processor with AVX2 or newer, glibc 2.34 or newer, 2 CPU threads, 4 GB of
memory and 20 GB of free disk. The installer is tested with every release on Ubuntu 24.04 and also passes on Ubuntu 22.04,
Debian 12 and 13, Rocky Linux 9, AlmaLinux 9 and Fedora 41. On Windows, one PowerShell line runs the Linux build in a
WSL2 distro: `irm https://one.semurg.io/install.ps1 | iex`.

## Install

```bash
curl -fsSL https://one.semurg.io/install | less        # read it first
curl -fsSL https://one.semurg.io/install | sudo bash
export SEMURG_API_TOKEN="$(sudo grep '^SEMURG_API_TOKEN=' /etc/semurg/semurg.env | cut -d= -f2-)"
```

The installer ends with a SUCCESS banner that names where the token is kept and the one command that reads it (the last
line above). The API token is never printed, so it stays out of terminal logs and agent transcripts.

## The Python client

```bash
pip install semurg
```

Then connect an agent over MCP, or use the REST API and the clients: [one.semurg.io/install](https://one.semurg.io/install)
has every step, and [github.com/One-Semurg/semurg-mcp](https://github.com/One-Semurg/semurg-mcp) the agent setup.
Tested examples for eleven agent frameworks: [github.com/One-Semurg/semurg-examples](https://github.com/One-Semurg/semurg-examples).
What changed in each release: [CHANGELOG](https://github.com/One-Semurg/semurg-mcp/blob/main/CHANGELOG.md).
