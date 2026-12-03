# Troubleshooting and FAQ

## Troubleshooting

| Symptom | Fix |
|---|---|
| The client says the server failed to start | Use the full path to `uvx` as `command` (`which uvx` / `where uvx`): desktop apps often do not see your shell's `PATH`. |
| `uvx: command not found` | Install [uv](https://docs.astral.sh/uv/getting-started/installation/). |
| The server is not shown in the client | Check the JSON (a missing comma breaks the whole file), make sure the `"asvs"` entry sits next to your other servers, and fully restart the client. |
| You still get an old version | uvx caches packages: run `uvx mcp-server-asvs-security-assistant@latest` once, or pin the version in `args`. |
| A prompt fails with `Error rendering prompt` | Check its arguments: `level` and `asvs_level` must be 1, 2 or 3. |
| `No HTTP response headers or nginx directives found` | Paste raw headers (`curl -sI https://example.com`) or an nginx config, not a URL. |
| `audit_directory`: `directory_path does not exist or cannot be resolved` | Check the path. In Docker, pass the container path (`/workspace`), not the folder's path on your machine. |
| `audit_directory`: `Refusing to scan ...: it is a system or home root` | Point it at a project folder. The filesystem root, your home folder itself and exact system paths are refused; their subfolders are fine. |
| `audit_directory` reports `"truncated": true` | Raise `max_files` (up to 1,000) or audit subfolders separately. |
| `Rate limit reached: 100 tool calls per minute` | Wait for the time the message gives. For long reviews, set `ASVS_MCP_RATE_LIMIT` in the server's `env` to a higher number, or to `0` for no limit (since 0.2.0). |
| `get_hipaa_mapping` says `No ASVS mapping for this citation` | The citation is outside application security (physical, organizational or privacy obligations) or not mapped. For the Privacy and Breach Notification Rules, use the [privacy compliance assistant](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant). |
| `'ASVS-4.0.3:V2.1.1' is an ASVS 4.0.3 ID. This server holds ASVS 5.0.0, whose IDs differ.` | The ID names another ASVS version, and the numbering differs between versions. Find the 5.0.0 requirement with `search_asvs_requirements`. A PCI DSS ID of another version is refused in the same way. |
| A search returns only 3 matches | That is the default since 0.2.0. `total` says how many requirements matched: ask again with a higher `limit` (up to 50). |
| A search returns no matches | Matches that score under 0.45 of the best one are dropped, and an empty query matches nothing. Rephrase the question, or list a chapter or section with `get_asvs_requirement`. |
| Scan findings have no severity, description or fix | Since 0.2.0 the scan tools return a short result by default. Pass `detail=true` for the full report. |
| Code or a prompt written for 0.1.x no longer finds `results`, `asvs_requirement_id` or short IDs such as `V6.2.1` | Version 0.2.0 changed these results. Follow [Upgrading](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/blob/main/CHANGELOG.md#upgrading) in the changelog. |
| Many findings inside a library you vendor | Libraries that implement cryptography or TLS trigger the rules by design. Audit your own code folders. |

## FAQ

**Is this an official OWASP tool?**
No. It is an independent community project, not affiliated with, endorsed or certified by the OWASP Foundation.

**Does a clean scan mean my application meets ASVS?**
No. The scanners find common mistakes; most ASVS requirements (authorization, business logic, documentation) need a human review. Use the level checklist and `asvs_code_review_prompt` for that. Results are not an ASVS verification.

**Which version of ASVS does it cover?**
ASVS 5.0.0, all 345 requirements. IDs changed from 4.0.x: the same ID can mean a different requirement. Since 0.2.0 an ID that names another version, such as `ASVS-4.0.3:V2.1.1`, is refused.

**Why do IDs look like `ASVS-5.0.0:V6.2.1`?**
Since 0.2.0 every ID in a result names its standard and version, so it cannot be mistaken for an ID of ASVS 4.0.x or another PCI DSS version. You can still type the short form (`V6.2.1`, `8.3.6`). The short form of a returned ID is the part after the colon.

**Which level should I pick?**
Level 1 is the minimum for any application, level 2 suits most applications that handle sensitive data, and level 3 is for the most critical ones.

**Does anything leave my machine?**
The server makes no network calls. Your MCP client, however, sends your prompts and the tool results to its AI model, like any other tool. Results have secrets and card numbers masked, but anything you paste into the chat yourself is sent as-is, so never paste real secrets.

**Do I need the PCI DSS compliance assistant?**
No. Add it if your application handles payment card data; see [Working with PCI DSS](Working-with-PCI-DSS).

**Does full coverage in the gap analysis mean we comply with HIPAA or PCI DSS?**
No. `get_compliance_gap_analysis` counts the mapped ASVS requirements you report as implemented. The mappings cover application security only and are community work that no auditor has reviewed. Use the result to plan work, not as evidence of compliance.

**Why does a requirement have no CWE or NIST section?**
The CWE and NIST mappings are OWASP's own, written before ASVS 5.0.0 was final. Requirements that are new in 5.0.0 have none, and the NIST mapping covers only authentication and session requirements. See [How It Works](How-It-Works#mappings).

**Which languages does the code scanner support?**
Python, JavaScript/TypeScript, Java, PHP, Go, Ruby and C#. Some rules are language-specific; others, such as secrets and TLS verification, apply to every language, including config files.

**Why is the version 0.x?**
The tool names and finding fields may still change after the first real-world use. 1.0 follows once they settle. Version 0.2.0 changed the search and scan results and the form of IDs; the [changelog](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/blob/main/CHANGELOG.md) says what to do when you update.

**Can I run the scanners in CI?**
Not directly: they are exposed as MCP tools.

**Can I reuse the ASVS text from this project?**
The bundled ASVS file and OWASP's mapping files are © OWASP Foundation under CC BY-SA 4.0: credit OWASP, link the license and share changes under the same license. The code is Apache-2.0.
