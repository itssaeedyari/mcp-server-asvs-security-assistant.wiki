# ASVS Security Assistant: MCP server

An independent, community-maintained [MCP](https://modelcontextprotocol.io) server that brings the **OWASP Application Security Verification Standard (ASVS) 5.0.0** into your AI assistant. Ask which security requirements apply to what you are building, search all 345 requirements in plain language, get a checklist for the ASVS level your application needs, see what to do first and what is still missing for PCI DSS or HIPAA, and check code, HTTP headers, nginx configuration and whole projects against the standard. It works with any MCP client, such as Claude Desktop, Cursor, VS Code and Claude Code, and it runs offline as soon as it is installed.

![Quick tour: connect with uvx, ask about the standard, scan code and headers, then audit a whole project with PCI DSS](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/raw/main/docs/demo.gif)

> **⚠️ Disclaimer & Legal Notice**
>
> * **Experimental Release:** This tool is released as an **experimental, community-maintained open-source project**. It is provided *"as-is"* without warranties of any kind and is under active development.
> * **ASVS Content:** The bundled OWASP ASVS 5.0.0 file and OWASP's CWE and NIST mapping files are © OWASP Foundation and licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). They are distributed unmodified; see [NOTICE](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/blob/main/NOTICE).
> * **No Official Affiliation:** This project is an independent developer utility and is **not** affiliated with, endorsed, sponsored, or certified by the OWASP Foundation or PCI Security Standards Council. OWASP is a registered trademark of the OWASP Foundation, Inc. *PCI DSS* and *PCI Security Standards Council* are registered trademarks of PCI Security Standards Council, LLC.
> * **PCI DSS Mapping:** The PCI DSS v4.0.1 mapping is a community mapping of requirement IDs. It contains no PCI SSC text and does not mean that meeting an ASVS requirement satisfies a PCI DSS requirement.
> * **HIPAA Mapping:** The HIPAA mapping is a community mapping of Security Rule citations (45 CFR Part 164, Subpart C) to ASVS requirement IDs. It is not endorsed by the U.S. Department of Health and Human Services, it is not legal advice, and it does not mean that meeting an ASVS requirement satisfies a HIPAA safeguard.
> * **Not a Verification:** Results support application security work. They are not an ASVS verification or certification, and they do not replace a security review by qualified people.

## Start here

| If you want to... | Read |
|---|---|
| Install it (one line in your client config) | [Installation](Installation) |
| Use it from Claude Desktop, Cursor, VS Code, Claude Code or Docker | [Connecting Clients](Connecting-Clients) |
| Know what each tool does and how to ask for it | [Tools Reference](Tools-Reference) |
| See every check the scanners run, with its ASVS requirement and CWE | [Scanner Rules](Scanner-Rules) |
| Use it together with the PCI DSS compliance assistant | [Working with PCI DSS](Working-with-PCI-DSS) |
| Understand the architecture, search and security model | [How It Works](How-It-Works) |
| Fix a problem or find a quick answer | [Troubleshooting and FAQ](Troubleshooting-and-FAQ) |
| Report a bug, suggest a rule or send a pull request | [Contributing](Contributing) |

## At a glance

- **11 read-only tools, 2 resources, 2 prompts** (7 tools before version 0.2.0): requirement lookup and search, level checklists, prioritized recommendations, PCI DSS and HIPAA mappings with a gap analysis, and static checks for code, HTTP headers, nginx configuration and whole project folders.
- **Mappings on every requirement** (since 0.2.0): CWE and NIST SP 800-63B sections from OWASP's own mapping files, PCI DSS IDs and HIPAA Security Rule safeguards from community mappings. See [How It Works](How-It-Works#mappings).
- **All 345 ASVS 5.0.0 requirements**, bundled from OWASP's official file and verified by checksum. Nothing to download or build.
- **Exact IDs, short results** (since 0.2.0): every ID in a result is canonical (`ASVS-5.0.0:V6.2.1`, `PCI-DSS-4.0.1:8.3.6`), so an assistant can cite it as returned. Search and the scans return a few short lines by default and the full detail when asked. See the [Tools Reference](Tools-Reference).
- **Every finding names its ASVS requirement and CWE**, plus the related PCI DSS requirements where the mapping has them. With `detail=true` it also has a severity, the requirement's level, the HIPAA safeguards, a description and a fix.
- **Offline and read-only:** no network calls, no file writes. Secrets and card numbers are masked in every result.
- **Licenses:** code under Apache-2.0; the bundled ASVS file and OWASP's mapping files stay © OWASP Foundation under CC BY-SA 4.0. See the [repository](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant), the [releases](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/releases), the [PyPI package](https://pypi.org/project/mcp-server-asvs-security-assistant/) and the [issue tracker](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/issues).
