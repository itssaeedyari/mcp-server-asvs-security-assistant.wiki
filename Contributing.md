# Contributing

Contributions are welcome: bug reports, new scanner rules, better mappings and documentation fixes.

- **Guide:** [CONTRIBUTING.md](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/blob/develop/CONTRIBUTING.md) covers the content rules, the workflow, setup, the checks to run, how to add a scanner rule, how to change the PCI DSS and HIPAA mappings and when to re-render the demo GIF.
- **Issues:** use the [bug report or feature request](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/issues/new/choose) forms.
- **Pull requests:** the template includes the checklist your change must pass.

## How a change gets in

The project follows gitflow: `main` holds releases and `develop` collects new work. Both branches are protected, so every change goes in through a pull request that passes CI.

1. Open an issue with one of the forms.
2. Agree on the approach in the issue and wait for a maintainer to assign it to you.
3. Fork the repository and branch from `develop`: `feature/<issue>-<short-name>` or `fix/<issue>-<short-name>`.
4. Make the change with tests, run the checks, and add a line under Unreleased in `CHANGELOG.md` if users will notice the change.
5. Open a pull request into `develop` with `Closes #<issue>` in the description.
6. A maintainer reviews it and squash-merges it into `develop`; it ships with the next release.

## The content rules

- The bundled ASVS file and OWASP's three mapping files (CWE, NIST and the ID mapping) stay unmodified; tests check their checksums.
- Refer to ASVS requirements by ID and describe them in your own words: the ASVS text lives only in the bundled file.
- Never paste text from PCI SSC documents. The PCI DSS mapping uses requirement IDs only.
- Never put real secrets, credentials, card numbers or personal data in code, tests, issues or pull requests.

## Quick start for contributors

```bash
git clone https://github.com/<your-username>/mcp-server-asvs-security-assistant.git
cd mcp-server-asvs-security-assistant
uv sync --all-extras
uv run ruff check .
uv run pytest
```

If you changed search or what a scan tool returns, also run `uv run python benchmark_mcp.py`. It measures the latency and size of the results, checks that every returned ID is canonical, and exits 1 when search misses a target.

## Adding a scanner rule, in short

Most code rules are one `Rule(...)` entry in `src/asvs_mcp/scanners/code_scanner.py`: a regex, severity, ASVS ID, CWE, fixed description and remediation. Write the short ID (`V1.2.4`): the server adds the `ASVS-5.0.0:` prefix that every result carries. Add a line that must trigger it to `test_rule_fires` and a safe form to `test_safe_code_is_quiet`, and update the rule tables on the [Scanner Rules](Scanner-Rules) page. The full steps are in CONTRIBUTING.md.

## Changing the PCI DSS mapping, in short

Edit `src/asvs_mcp/data/pci_dss_mapping.json`: IDs only, plus a short note in your own words where the standards conflict. The file holds short IDs; the server adds the `PCI-DSS-4.0.1:` and `ASVS-5.0.0:` prefixes when it loads it. Explain each change in the pull request; `tests/test_pci_mapping.py` checks every ID.

## Changing the HIPAA mapping, in short

Edit `src/asvs_mcp/data/hipaa_mapping.json`: Security Rule citations from 45 CFR 164.308 and 164.312 only, in regulation order, each with its name, its type (`standard`, `required` or `addressable`) and the short ASVS IDs (`V7.3.1`) whose text is clearly about the same control. Explain each link in the pull request; `tests/test_compliance.py` checks the citations and every ID.

## Updating the demo GIF

If a change alters what the README's quick tour shows (scanner findings, tool counts, setup commands), re-render `docs/demo.gif` with `uv run python scripts/make_demo_gif.py` and commit it. It needs the DejaVu Sans Mono font. The tool results in it are real calls, and it shows only IDs, levels, CWEs, counts, scores and the project's own finding text, never requirement text from the standard.
