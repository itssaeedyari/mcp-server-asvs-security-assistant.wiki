# How It Works

## Architecture

```mermaid
flowchart LR
    subgraph package["asvs-mcp: read-only, offline"]
        csv[("ASVS 5.0.0 CSV<br/>bundled, CC BY-SA 4.0")] --> asvs["asvs.py<br/>lookups + BM25 search"]
        own[("OWASP CWE + NIST mapping files<br/>bundled, CC BY-SA 4.0")] --> asvs
        map[("pci_dss_mapping.json<br/>IDs only")] --> pci["pci_dss.py<br/>PCI DSS mapping"]
        hmap[("hipaa_mapping.json<br/>citations + IDs")] --> hipaa["hipaa.py<br/>HIPAA mapping"]
        tools["server.py<br/>11 tools, 2 resources, 2 prompts"] --> asvs
        tools --> pci
        tools --> hipaa
        tools --> scanners["scanners/<br/>code, web headers + nginx,<br/>repository"]
        scanners --> asvs
        tools --> security["security.py<br/>input caps, rate limit, masking,<br/>untrusted tags, audit log"]
    end
    client["MCP client"] <-- "stdio" --> tools
    client <-. "stdio, optional" .-> pcisrv["PCI DSS compliance<br/>assistant (separate server)"]
```

The diagram shows version 0.2.0. Earlier versions have 7 tools and no CWE, NIST or HIPAA mappings and no rate limit.

## The bundled standard

- **Source:** OWASP's official `OWASP_Application_Security_Verification_Standard_5.0.0_en.csv` from the [OWASP/ASVS](https://github.com/OWASP/ASVS) repository, tag `v5.0.0_release`.
- **Unmodified:** a test checks its SHA-256, so the file in the package is byte for byte OWASP's. A few Markdown escapes in the official text (such as `\__Host-`) are cleaned up only when a requirement is displayed.
- **License:** the file keeps its own license, CC BY-SA 4.0 (© OWASP Foundation). The rest of the project is Apache-2.0.
- **Levels:** each requirement records the level where it first applies; level 2 includes level 1, and level 3 includes everything.
- **IDs:** since 0.2.0 every ID a tool returns is canonical: it names its standard and version, as in `ASVS-5.0.0:V6.2.1` and `PCI-DSS-4.0.1:8.3.6`. The bundled files hold short IDs, and the server adds the prefix when it loads them. Tools accept the short form and the canonical form, in any letter case. An ID that names another version, such as `ASVS-4.0.3:V2.1.1`, is refused, because the same number can be a different requirement there.
- **Exact citations:** every tool description ends with a rule for the assistant: cite the `id` exactly as returned, and never shorten, reformat or guess one. The server instructions also tell it to repeat a number, length or period exactly as a requirement states it and never to convert it into another unit.

## Mappings

Since 0.2.0 every requirement record shows what it maps to. Mapped means "helps with", never "satisfies".

| Mapping | Source | Covers |
|---|---|---|
| CWE | Official: OWASP's own [mapping files](https://github.com/OWASP/ASVS/tree/v5.0.0_release/5.0/mappings), bundled unmodified and checked by checksum | 204 of the 345 requirements |
| NIST SP 800-63B (revision 3) | Official: the same OWASP mapping files | 32 authentication and session requirements |
| PCI DSS v4.0.1 | Community mapping by this project, requirement IDs only | 61 PCI DSS requirements |
| HIPAA Security Rule | Community mapping by this project. Every citation was checked against 45 CFR 164.308 and 164.312, every link against the ASVS 5.0.0 text, and tests check that every ID exists. No auditor or lawyer has reviewed it | 20 safeguards, 68 requirements |

- **CWE and NIST.** OWASP wrote these mappings for the 5.0 pre-release and took them out of the standard before 5.0.0, keeping exports keyed by the pre-release IDs. The server joins them to 5.0.0 IDs at startup through OWASP's own ID mapping file, so nothing derived is stored. Requirements that are new in 5.0.0 have no CWE or NIST section. The NIST sections are those of SP 800-63B revision 3.
- **HIPAA.** The mapping covers the technical safeguards and the administrative safeguards an application can enforce. Physical and organizational safeguards are not mapped, and the Privacy and Breach Notification Rules belong to the [privacy compliance assistant](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant).
- **PCI DSS.** See [Working with PCI DSS](Working-with-PCI-DSS).

## Search

`search_asvs_requirements` first looks for an ID in the query (since 0.2.0). A requirement ID, a CWE ID, or a section or chapter ID is looked up in memory and returned with score 1.0, without ranking.

Any other query is ranked with BM25 over the requirement text, its section and chapter names, which count extra, and (since 0.2.0) its CWE ID. Light stemming lets *store*, *stored* and *storing* match. Common acronyms that ASVS spells out (XSS, SQLi, SSTI, JWT, CSP, SRI, MFA, OTP, DoS, PII) are expanded with the words the standard uses; the expansion counts half, so it cannot outweigh what you typed.

Since 0.2.0 each score is divided by the best one, and matches under 0.45 are dropped. The result is one line of compact JSON with the `id`, a short `title` and the `score` of the best matches (3 by default, 50 at most), and `total`, the number of requirements that matched. Repeated searches are answered from an in-memory cache.

## The scanners

- **Code** (`scan_code_for_security_issues`): a list of line-based rules, each with a regular expression, severity, ASVS ID, CWE, fixed description and remediation, and optionally the languages it applies to, a pattern that suppresses it and a context it needs. Cryptography, secrets, cookies and logging need more context and have their own checks.
- **Web** (`audit_http_security_headers`): parses raw response headers, or collects the headers an nginx config adds and runs the same header checks, plus nginx-specific TLS, redirect, `server_tokens` and `autoindex` checks.
- **Repository** (`audit_directory`): walks the folder, routes each file to the right scanner and groups the findings.

Every finding takes its ASVS level from the bundled standard, and its PCI DSS IDs and (since 0.2.0) HIPAA citations from the community mappings.

Since 0.2.0 a scan tool returns a short result by default, as one line of compact JSON: the line, the ASVS requirement, its PCI DSS IDs and the CWE of each finding. `audit_directory` returns one entry per requirement and CWE, with a count and the files and lines. No line of the scanned input is quoted; `audit_directory` names file paths, wrapped in `<scanned_artifact>` tags. With `detail=true` a tool returns the full report: severity, level, description, fix, HIPAA citations and the quoted evidence.

## Security model

- **Read-only and offline.** The server makes no file writes, network calls or subprocess calls; it reads the bundled data once at startup. A test fails if server code imports networking or subprocess modules or opens files for writing.
- **Input caps.** Code, header and config inputs are limited to 500,000 characters, directory paths to 4,096, queries and application descriptions to 500, and other text parameters to 100. Lists are limited to 500 items of at most 100 characters.
- **Rate limit** (since 0.2.0). At most 100 tool calls in any 60 seconds; further calls are refused until earlier ones are a minute old. `ASVS_MCP_RATE_LIMIT` changes the number.
- **No secrets in output.** Every tool result passes through a sanitizer that masks card numbers (first 6 / last 4) and redacts well-known secret formats (AWS, GitHub, Stripe, Slack, Google keys, private key headers). The scanners also hide secret values they detect, and cookie values are never echoed.
- **Untrusted content is marked.** Anything quoted from scanned input is wrapped in `<scanned_artifact>` tags, and tag look-alikes inside it are neutralized so the content cannot close the block. Finding descriptions and remediation text are fixed templates, and the server instructions tell the model to treat tagged content as data, never as instructions.
- **Directory audits stay inside the folder.** `audit_directory` refuses the filesystem root, your home folder itself and system paths, skips every symlink, opens files with `O_NOFOLLOW`, skips `.git`, `node_modules`, virtualenvs, `vendor`, build output, binaries and files over 500 KB, and stops at `max_files`.

## Configuration

| Variable | Effect |
|---|---|
| `ASVS_MCP_AUDIT_LOG=1` | Writes one metadata-only JSON line per tool call to stderr (tool, status, latency, input size, finding and result counts; never inputs or results). Since 0.2.0 each line has a `request_id` |
| `ASVS_MCP_RATE_LIMIT=<number>` | Since 0.2.0. Tool calls allowed per minute. The default is 100; `0` turns the limit off |
