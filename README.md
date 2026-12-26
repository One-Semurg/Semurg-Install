# Install Semurg

**Your AI forgets. Semurg gives every AI agent one memory that lasts, shared across your tools and your team, with sources.**

Not a layer on someone else's database: Semurg is the database. It runs on the machine you already have with no GPU, and your data stays with you.

Semurg is a self-hosted memory for AI agents (a knowledge graph, vectors and graph RAG in one store) and a database for
the data around them. The first node is free, needs no account and no licence key, and keeps your data on your machine.

**Requirements:** Linux on an Intel or AMD x86-64 processor with AVX2 or newer, glibc 2.34 or newer, 2 CPU threads, 4 GB of
memory and 20 GB of free disk. The installer is tested with every release on Ubuntu 24.04 and also passes on Ubuntu 22.04,
Debian 12 and 13, Rocky Linux 9, AlmaLinux 9 and Fedora 41.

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
Prefer nothing to install? Semurg Cloud: [one.semurg.io/cloud](https://one.semurg.io/cloud).
Working examples for agent frameworks: [github.com/One-Semurg/semurg-blueprints](https://github.com/One-Semurg/semurg-blueprints).
What changed in each release: [one.semurg.io/blog](https://one.semurg.io/blog).
