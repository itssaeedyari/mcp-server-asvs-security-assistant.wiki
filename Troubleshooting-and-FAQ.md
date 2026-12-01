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
| Many findings inside a library you vendor | Libraries that implement cryptography or TLS trigger the rules by design. Audit your own code folders. |

## FAQ

**Is this an official OWASP tool?**
No. It is an independent community project, not affiliated with, endorsed or certified by the OWASP Foundation.

**Does a clean scan mean my application meets ASVS?**
No. The scanners find common mistakes; most ASVS requirements (authorization, business logic, documentation) need a human review. Use the level checklist and `asvs_code_review_prompt` for that. Results are not an ASVS verification.

**Which version of ASVS does it cover?**
ASVS 5.0.0, all 345 requirements. IDs changed from 4.0.x: the same ID can mean a different requirement.

**Which level should I pick?**
Level 1 is the minimum for any application, level 2 suits most applications that handle sensitive data, and level 3 is for the most critical ones.

**Does anything leave my machine?**
The server makes no network calls. Your MCP client, however, sends your prompts and the tool results to its AI model, like any other tool. Results have secrets and card numbers masked, but anything you paste into the chat yourself is sent as-is, so never paste real secrets.

**Do I need the PCI DSS compliance assistant?**
No. Add it if your application handles payment card data; see [Working with PCI DSS](Working-with-PCI-DSS).

**Which languages does the code scanner support?**
Python, JavaScript/TypeScript, Java, PHP, Go, Ruby and C#. Some rules are language-specific; others, such as secrets and TLS verification, apply to every language, including config files.

**Why is the version 0.x?**
The tool names and finding fields may still change after the first real-world use. 1.0 follows once they settle; see the [Roadmap](Roadmap).

**Can I run the scanners in CI?**
Not directly yet: they are exposed as MCP tools. SARIF output for GitHub code scanning is on the [Roadmap](Roadmap).

**Can I reuse the ASVS text from this project?**
The bundled ASVS file is © OWASP Foundation under CC BY-SA 4.0: credit OWASP, link the license and share changes under the same license. The code is Apache-2.0.
