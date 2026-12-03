# Tools Reference

All tools are read-only. You do not need to call them by name: ask in plain language and the assistant picks them. IDs follow ASVS 5.0.0 numbering, which differs from ASVS 4.0.x.

Tools and fields marked *since 0.2.0* need version 0.2.0 or later.

## Looking up the standard

### `get_asvs_requirement`

The full record for one requirement: chapter, section, level, text and source, plus `pci_dss_ids` and PCI DSS notes where the mapping has them. Since 0.2.0 the record also shows `cwe`, `nist_800_63b` and `hipaa_refs` where the [mappings](How-It-Works#mappings) have them. Give a section (`V6.2`) or chapter (`V6`) to list the requirements under it, with counts per level. `V6.2.1`, `6.2.1` and `ASVS V6.2.1` all work.

*Ask:* "What does ASVS V9.1.2 require?" or "List the ASVS password requirements."

### `search_asvs_requirements`

Plain-language search over all 345 requirements. Parameters: `query`; optional `level` (1-3, keeps requirements that apply at that level, so 2 includes level 1), `chapter` (`V6` or a name such as `Authentication`) and `limit` (default 10, max 50). An empty query lists the filtered requirements in ID order. Acronyms such as XSS, SQLi, JWT, CSP, MFA and OTP are understood. Since 0.2.0 a CWE ID such as `CWE-89` finds the requirements OWASP mapped to that weakness.

*Ask:* "How should we store passwords according to ASVS?" or "Which level 1 requirements cover TLS?"

### `list_asvs_chapters`

*Since 0.2.0.* The 17 chapters with their sections and the number of requirements at each level. No parameters. It returns the same content as the `asvs://chapters` resource, for clients that do not read resources.

*Ask:* "Which areas does ASVS cover?"

### `generate_asvs_checklist`

A Markdown checklist of every requirement that applies at a level (default 2), grouped by chapter and section, with the PCI DSS IDs next to the requirements that help meet them. Levels 2 and 3 are long: pass `chapter` to get one chapter at a time.

*Ask:* "Give me the ASVS level 2 checklist for session management."

| Level | Meant for | Requirements |
|---|---|---|
| 1 | The minimum for every application | 70 |
| 2 | Most applications that handle sensitive data, such as personal or payment data | 253 (including level 1) |
| 3 | The most critical applications: high-value transactions, health data, critical infrastructure | 345 (all) |

## Planning

### `recommend_asvs_controls`

*Since 0.2.0.* The requirements to work on first. Parameters: `target_level` (default 2); `current_level` (default 0, meaning nothing is verified yet); `application_context`, a short description of the application such as "REST API with JWT login and file uploads"; `frameworks` (`pci_dss`, `hipaa`); `limit` (default 20, max 50). It ranks the requirements between the two levels: lower level first, then requirements mapped to more of the frameworks you name, then keyword relevance to the description, then ID order. Each result has a `why` list with the reasons for its rank, and the result says how many candidates there are per level. The ranking is a starting order, not a risk assessment.

*Ask:* "We are building a patient portal with password login. Which ASVS controls should we do first for HIPAA?"

### `get_compliance_gap_analysis`

*Since 0.2.0.* What is still missing for a framework. Parameters: `framework` (`pci_dss` or `hipaa`); `level` (default 2), the ASVS level the application aims for; `implemented_requirements`, the ASVS IDs already in place, where a section (`V12.1`) or chapter (`V12`) counts everything under it. It returns each framework control that still has missing requirements, the missing requirements, the share of mapped requirements in place (`coverage_percent`) and the controls whose mapped requirements all sit above the level. `coverage_percent` trusts the list you give it and covers application security only, so it is not a compliance score.

*Ask:* "We have done all of V12 and V6.2. What is still missing for HIPAA at ASVS level 2?"

## PCI DSS

### `get_pci_dss_mapping`

An ASVS ID (`V9.1.1`, a section `V6.2` or a chapter `V6`) returns the PCI DSS v4.0.1 requirement IDs it helps meet. A PCI DSS ID (`6.2.4`, a section `8.3` or a requirement `8`) returns the ASVS requirements behind it. Both include notes where the standards conflict. See [Working with PCI DSS](Working-with-PCI-DSS).

*Ask:* "Which ASVS requirements help with PCI DSS 6.2.4?"

## HIPAA

### `get_hipaa_mapping`

*Since 0.2.0.* An ASVS ID (`V7.3.1`, a section `V16.3` or a chapter `V16`) returns the HIPAA Security Rule safeguards it helps implement. A citation (`164.312(a)(2)(iv)`, a paragraph `164.312(a)` or a section `164.312`) returns the ASVS requirements behind it; `§ 164.312(b)` and `45 CFR 164.312(b)` also work. Each safeguard is marked `standard`, `required` or `addressable`. Addressable does not mean optional: implement it, or document why it is not reasonable and what is done instead.

The mapping covers the technical safeguards (45 CFR 164.312) and the administrative safeguards an application can enforce (164.308). Physical and organizational safeguards have no ASVS counterpart, and the Privacy and Breach Notification Rules are covered by the [privacy compliance assistant](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant) instead. It is a community mapping that no auditor or lawyer has reviewed: a mapped requirement helps with a safeguard and does not by itself satisfy it.

*Ask:* "Which ASVS requirements help with HIPAA 164.312(b)?"

## Static checks

Every finding has a `severity`, an `asvs_requirement_id`, the `asvs_level` of that requirement, a `cwe`, an `issue_description` and a `remediation_step`, plus `pci_dss_ids` and (since 0.2.0) `hipaa_refs` when the mappings have them, and a line or location and evidence where available. Quoted input is wrapped in `<scanned_artifact>` tags, and secrets are masked. See [Scanner Rules](Scanner-Rules) for every check.

### `scan_code_for_security_issues`

Scan a code snippet or file. Parameters: `code_snippet`; `language` (default `generic`; `python`, `javascript`, `typescript`, `java`, `php`, `go`, `ruby`, `csharp`). The language selects language-specific rules and tailors the SQL advice; `generic` runs every rule.

*Ask:* "Review this Flask view for security issues" (and paste the code).

### `audit_http_security_headers`

Check raw HTTP response headers (for example from `curl -sI https://example.com`) or an nginx configuration. Parameter: `headers_or_nginx_config`. Returns the findings and the headers it found.

*Ask:* "Are these response headers OK?" or "Check this nginx config."

### `audit_directory`

Audit a local project folder read-only. Parameters: `directory_path`; `max_files` (default 100, max 1,000). Source and config files go to the code scanner, nginx files to the header audit. The result is a gap analysis grouped by severity and requirement, with up to 10 occurrences per group and totals by severity, level, chapter, ASVS requirement, PCI DSS requirement and (since 0.2.0, as `by_hipaa_safeguard`) HIPAA safeguard.

*Ask:* "Audit /path/to/my/project against ASVS level 2." In Docker, use `/workspace`.

## Example output

`search_asvs_requirements`:

```json
{
  "query": "how do we prevent SQL injection?",
  "asvs_version": "5.0.0",
  "count": 10,
  "results": [
    {"id": "V1.2.4", "section": "Injection Prevention", "level": 1, "requirement": "Verify that data selection or database queries …", "score": 12.4804},
    {"id": "V1.2.5", "...": "..."}
  ]
}
```

A scanner finding:

```json
{
  "severity": "high",
  "asvs_requirement_id": "V12.3.2",
  "asvs_level": 2,
  "cwe": "CWE-295",
  "pci_dss_ids": ["4.2.1"],
  "hipaa_refs": ["164.312(e)(2)(i)"],
  "issue_description": "TLS certificate or hostname verification is disabled.",
  "remediation_step": "Keep certificate and hostname verification on. For internal or self-signed certificates, trust that specific CA ...",
  "line": 7,
  "evidence": "<scanned_artifact>r = requests.get(url, verify=False)</scanned_artifact>"
}
```

`audit_directory` returns one group per issue with up to 10 occurrences each, and totals by severity, level, chapter and requirement (sample from a small test project with a Python file, a JavaScript file, a `.env` and an nginx config):

```json
{
  "scanner": "repository",
  "files": {"scanned": 4, "skipped": {"unsupported_type": 1}, "truncated": false, "with_findings": 4},
  "summary": {
    "total": 13,
    "by_severity": {"critical": 0, "high": 4, "medium": 6, "low": 3},
    "by_level": {"L1": 5, "L2": 7, "L3": 1},
    "by_chapter": {"V1 Encoding and Sanitization": 1, "V3 Web Frontend Security": 7, "V12 Secure Communication": 2,
                   "V13 Configuration": 3},
    "by_requirement": {"V1.2.4": 1, "V3.2.2": 2, "V3.4.1": 1, "V3.4.3": 1, "...": "..."},
    "by_pci_dss_requirement": {"2.2.6": 2, "3.6.1": 1, "3.6.1.2": 1, "4.2.1": 3, "6.2.4": 6, "6.4.3": 1, "8.6.2": 1}
  },
  "gap_analysis": [
    {
      "severity": "high", "asvs_requirement_id": "V1.2.4", "asvs_level": 1, "cwe": "CWE-89", "pci_dss_ids": ["6.2.4"],
      "issue_description": "SQL statement built with string concatenation or formatting (SQL injection risk).",
      "remediation_step": "Use parameter binding, e.g. cursor.execute('SELECT ... WHERE id = %s', (user_id,)) or an ORM.",
      "occurrence_count": 1,
      "occurrences": [{"file": "<scanned_artifact>app/db.py</scanned_artifact>", "line": 1,
                       "evidence": "<scanned_artifact>cur.execute(f\"SELECT * FROM t WHERE id = {x}\")</scanned_artifact>"}]
    }
  ],
  "errors": [],
  "note": "..."
}
```

`get_compliance_gap_analysis` for HIPAA at level 1, with chapters V6, V7 and V8 reported as implemented:

```json
{
  "framework": "hipaa",
  "asvs_level": 1,
  "summary": {"controls": 15, "controls_with_gaps": 7, "mapped_requirements": 27, "implemented": 15, "missing": 12,
              "coverage_percent": 56},
  "gaps": [
    {"control": "164.308(a)(1)(ii)(B)", "name": "Risk management", "type": "required", "mapped_requirements": 2,
     "missing": ["V15.1.1", "V15.2.1"]},
    {"control": "164.308(a)(5)(ii)(B)", "name": "Protection from malicious software", "type": "addressable",
     "mapped_requirements": 2, "missing": ["V5.2.2", "V5.3.1"]},
    {"...": "..."}
  ],
  "missing_requirements": [
    {"id": "V3.4.1", "section": "Browser Security Mechanism Headers", "level": 1, "requirement": "…"},
    {"...": "..."}
  ],
  "controls_mapped_only_above_level": ["164.308(a)(1)(ii)(D)", "164.308(a)(4)(ii)(C)", "164.308(a)(6)(ii)",
                                       "164.312(b)", "164.312(e)(2)(i)"],
  "note": "..."
}
```

`recommend_asvs_controls` with `application_context` "REST API with JWT login and file uploads" and `frameworks` `["hipaa"]`:

```json
{
  "target_level": 2, "current_level": 0, "frameworks": ["hipaa"],
  "candidates": 253, "by_level": {"L1": 70, "L2": 183, "L3": 0},
  "ranking": "Lower ASVS level first, then requirements mapped to more of the requested frameworks, then keyword relevance to application_context, then ID order.",
  "recommendations": [
    {"rank": 1, "id": "V5.3.1", "section": "File Storage", "level": 1, "requirement": "…",
     "why": ["ASVS level 1", "helps with HIPAA 164.308(a)(5)(ii)(B)", "matches the application context"]},
    {"...": "..."}
  ]
}
```

## Resources

| URI | Content |
|---|---|
| `asvs://chapters` | The 17 chapters with their sections and requirement counts per level |
| `asvs://requirement/{id}` | Full JSON record for one requirement, e.g. `asvs://requirement/V6.2.1` |

## Prompts

| Prompt | Arguments | Workflow |
|---|---|---|
| `asvs_code_review_prompt` | `code_or_diff`, `language`, `level` (1-3, default 2) | Run the code scanner, confirm each finding with `get_asvs_requirement`, review what the scanner cannot see chapter by chapter with the level checklist, and report a severity-ordered table |
| `unified_compliance_review_prompt` | `directory_path`, `asvs_level` (1-3, default 2) | Run this server's and (if connected) the PCI DSS assistant's `audit_directory` on the same folder, merge the findings, confirm requirements in both standards, and report conflicts and next steps |
