# Installation

You need [uv](https://docs.astral.sh/uv/getting-started/installation/). It installs Python 3.11 or newer for you if needed. There is no dataset to download or build: the standard is part of the package.

## Recommended: uvx

Nothing to install up front. Add the server to your client ([Connecting Clients](Connecting-Clients)); the client starts it with:

```bash
uvx mcp-server-asvs-security-assistant
```

Run that once in a terminal to check it works. It prints `asvs-mcp: loaded 345 OWASP ASVS 5.0.0 requirements (bundled); search: BM25` on stderr and then waits for a client; press Ctrl+C to stop.

Always use the full package name with `uvx`.

## With pip

```bash
pip install mcp-server-asvs-security-assistant
```

This installs two equivalent commands, `mcp-server-asvs-security-assistant` and `asvs-mcp`. Use either as the `command` in your client config, with no `args`.

## Docker

A multi-arch image (amd64 and arm64) is published for every release:

```bash
docker run -i --rm --network none --read-only --cap-drop ALL --security-opt no-new-privileges \
  -v /path/to/your/project:/workspace:ro \
  ghcr.io/itssaeedyari/mcp-server-asvs-security-assistant:latest
```

The container needs no network and no write access. The volume is only needed for `audit_directory`: mount the project read-only and ask the assistant to audit `/workspace`. Pin a version tag such as `:0.1.1` instead of `:latest` if you prefer.

## From source

For development, or to run an unreleased version:

```bash
git clone https://github.com/itssaeedyari/mcp-server-asvs-security-assistant.git
cd mcp-server-asvs-security-assistant
uv sync
uv run asvs-mcp
```

In a client config, use `"command": "uv", "args": ["run", "--directory", "/ABSOLUTE/PATH/TO/mcp-server-asvs-security-assistant", "asvs-mcp"]`.

## Updating

- **uvx** caches the package. To get a new release, run `uvx mcp-server-asvs-security-assistant@latest` once, or pin a version in your client config: `"args": ["mcp-server-asvs-security-assistant@0.1.1"]`.
- **pip:** `pip install --upgrade mcp-server-asvs-security-assistant`.
- **Docker:** `docker pull ghcr.io/itssaeedyari/mcp-server-asvs-security-assistant:latest`, or change the pinned tag.

Then restart your client so it starts the new version. Release notes are on the [releases page](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/releases).
