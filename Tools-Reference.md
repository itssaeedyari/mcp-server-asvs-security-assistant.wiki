# Tools Reference

All tools are read-only. You do not need to call them by name: ask in plain language and the assistant picks them. IDs follow ASVS 5.0.0 numbering, which differs from ASVS 4.0.x.

Every ID in a result is canonical: it names its standard and version, as in `ASVS-5.0.0:V6.2.1` and `PCI-DSS-4.0.1:8.3.6`. Cite it exactly as returned; every tool description ends with that rule for the assistant. As input, tools take the short form (`V6.2.1`, `8.3.6`) or the canonical form, in any letter case. An ID that names another version (`ASVS-4.0.3:V2.1.1`, `PCI-DSS-3.2.1:8.3.6`) is refused with an error that names the version this server holds. CWE IDs, NIST sections and HIPAA citations have no prefix.

Tools and fields marked *since 0.2.0* need version 0.2.0 or later. Version 0.2.0 also changed the form of every returned ID and the results of search and the scan tools. If your code or prompts read results from 0.1.x, see [Upgrading](https://github.com/itssaeedyari/mcp-server-asvs-security-assistant/blob/main/CHANGELOG.md#upgrading) in the changelog.

## Looking up the standard

### `get_asvs_requirement`

The full record for one requirement: chapter, section, level, text and source, plus `pci_dss_ids` and PCI DSS notes where the mapping has them. Since 0.2.0 the record also shows `cwe`, `nist_800_63b` and `hipaa_refs` where the [mappings](How-It-Works#mappings) have them. Give a section (`V6.2`) or chapter (`V6`) to list the requirements under it, with counts per level. `V6.2.1`, `6.2.1`, `ASVS V6.2.1` and `ASVS-5.0.0:V6.2.1` all work.

*Ask:* "What does ASVS V9.1.2 require?" or "List the ASVS password requirements."

### `search_asvs_requirements`

Plain-language search over all 345 requirements. Parameters: `query`; optional `level` (1-3, keeps requirements that apply at that level, so 2 includes level 1), `chapter` (`V6` or a name such as `Authentication`) and `limit` (default 3, max 50; the default was 10 before 0.2.0). Acronyms such as XSS, SQLi, JWT, CSP, MFA and OTP are understood.

The result is one line of compact JSON: `{"matches":[{"id","title","score"}],"total":n}`, best match first.

- `title` is the start of the requirement text, without its opening "Verify that", 80 characters at most.
- `score` is relative to the best match, from 0.45 to 1.0. Matches that score under 0.45 of the best one are left out, so a query can return fewer matches than `limit`, or none.
- `total` is how many requirements matched. When it is larger than the number returned, call again with a higher `limit` to get every requirement on a topic.
- The level, section, CWE and PCI DSS IDs are not in a search result. Call `get_asvs_requirement` with an `id` for them and the full text.
- An empty query returns no matches. To list requirements, use `get_asvs_requirement` on a chapter or section, or `generate_asvs_checklist`.

An ID in the query is looked up, not ranked (since 0.2.0). A requirement ID (`V6.2.1`, also inside a question such as "what does V6.2.1 require?") returns that requirement with score 1.0. A CWE ID (`CWE-89`) returns the requirements OWASP mapped to that weakness. A section or chapter ID (`V6.2`) returns the requirements under it, in ID order. Inside a sentence, a section or chapter ID needs its prefix (`what is in ASVS-5.0.0:V6.2?`), so that "TLS v1.2" stays a search for TLS.

*Ask:* "How should we store passwords according to ASVS?" or "Which level 1 requirements cover TLS?"

### `list_asvs_chapters`

*Since 0.2.0.* The 17 chapters with their sections and the number of requirements at each level. No parameters. It returns the same content as the `asvs://chapters` resource, for clients that do not read resources.

*Ask:* "Which areas does ASVS cover?"

### `generate_asvs_checklist`

A Markdown checklist of every requirement that applies at a level (default 2), grouped by chapter and section, with the PCI DSS IDs next to the requirements that help meet them. Levels 2 and 3 are long: pass `chapter` to get one chapter at a time. Since 0.2.0 the checklist is sent once, as text, without a second structured copy (`{"result": "..."}`).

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

An ASVS ID (`V9.1.1`, a section `V6.2` or a chapter `V6`) returns the PCI DSS v4.0.1 requirement IDs it helps meet. A PCI DSS ID (`6.2.4`, a section `8.3` or a requirement `8`) returns the ASVS requirements behind it. Both include notes where the standards conflict. The IDs in the result are canonical, also where they are keys, as in `mapped_pci_dss_controls` and `by_asvs_requirement`. See [Working with PCI DSS](Working-with-PCI-DSS).

*Ask:* "Which ASVS requirements help with PCI DSS 6.2.4?"

## HIPAA

### `get_hipaa_mapping`

*Since 0.2.0.* An ASVS ID (`V7.3.1`, a section `V16.3` or a chapter `V16`) returns the HIPAA Security Rule safeguards it helps implement. A citation (`164.312(a)(2)(iv)`, a paragraph `164.312(a)` or a section `164.312`) returns the ASVS requirements behind it; `§ 164.312(b)` and `45 CFR 164.312(b)` also work. Each safeguard is marked `standard`, `required` or `addressable`. The citations in the result have no prefix; the ASVS IDs are canonical. Addressable does not mean optional: implement it, or document why it is not reasonable and what is done instead.

The mapping covers the technical safeguards (45 CFR 164.312) and the administrative safeguards an application can enforce (164.308). Physical and organizational safeguards have no ASVS counterpart, and the Privacy and Breach Notification Rules are covered by the [privacy compliance assistant](https://github.com/itssaeedyari/mcp-server-privacy-compliance-assistant) instead. It is a community mapping that no auditor or lawyer has reviewed: a mapped requirement helps with a safeguard and does not by itself satisfy it.

*Ask:* "Which ASVS requirements help with HIPAA 164.312(b)?"

## Static checks

Since 0.2.0 the three scan tools return a short result by default, as one line of compact JSON. Each finding has the `line`, the ASVS requirement (`id`), the PCI DSS IDs it maps to (`pci`) and the `cwe`, most severe first. `line` and `pci` are left out when a finding has none. Findings on the same line for the same requirement and CWE count once. Call `get_asvs_requirement` with an `id` for what the requirement says.

With `detail=true` they return the full report. Every finding then has a `severity`, an `asvs_requirement_id`, the `asvs_level` of that requirement, a `cwe`, an `issue_description` and a `remediation_step`, plus `pci_dss_ids` and `hipaa_refs` when the mappings have them, and a line or location and evidence where available. These are the fields of the 0.1.x result, with canonical IDs and `hipaa_refs` added. Quoted input is wrapped in `<scanned_artifact>` tags, and secrets are masked. See [Scanner Rules](Scanner-Rules) for every check.

### `scan_code_for_security_issues`

Scan a code snippet or file. Parameters: `code_snippet`; `language` (default `generic`; `python`, `javascript`, `typescript`, `java`, `php`, `go`, `ruby`, `csharp`); `detail` (default false). The language selects language-specific rules and tailors the SQL advice; `generic` runs every rule.

*Ask:* "Review this Flask view for security issues" (and paste the code).

### `audit_http_security_headers`

Check raw HTTP response headers (for example from `curl -sI https://example.com`) or an nginx configuration. Parameters: `headers_or_nginx_config`; `detail` (default false). A finding for a missing header has no line. With `detail=true` the report also lists the headers it found.

*Ask:* "Are these response headers OK?" or "Check this nginx config."

### `audit_directory`

Audit a local project folder read-only. Parameters: `directory_path`; `max_files` (default 100, max 1,000); `detail` (default false). Source and config files go to the code scanner, nginx files to the header audit.

By default the result is `{"files": <count>, "findings": [...]}`: the number of files scanned and one entry per requirement and CWE, most severe first. An entry has the `id`, `pci`, `cwe`, a `count` and up to 10 places in `at`, each a `file` and, where the finding has one, a `line`. `"truncated": true` is added when `max_files` stopped the scan early.

With `detail=true` the result is a gap analysis grouped by severity and requirement, with up to 10 occurrences per group, totals by severity, level, chapter, ASVS requirement, PCI DSS requirement and (as `by_hipaa_safeguard`) HIPAA safeguard, and the files skipped.

*Ask:* "Audit /path/to/my/project against ASVS level 2." In Docker, use `/workspace`.

## Example output

The examples come from real calls. Requirement text is cut short here.

`search_asvs_requirements` with the query "how do we prevent SQL injection?". Five requirements matched, and the default `limit` returned three:

```json
{"matches":[{"id":"ASVS-5.0.0:V1.2.4","title":"data selection or database queries …","score":1.0},{"id":"ASVS-5.0.0:V1.2.6","title":"…","score":0.577},{"id":"ASVS-5.0.0:V1.2.8","title":"…","score":0.546}],"total":5}
```

A scan of a Python file, by default:

```json
{"findings":[{"line":7,"id":"ASVS-5.0.0:V12.3.2","pci":["PCI-DSS-4.0.1:4.2.1"],"cwe":"CWE-295"}]}
```

The same finding with `detail=true` (the report is also one line of JSON; it is indented here for reading):

```json
{
  "severity": "high",
  "asvs_requirement_id": "ASVS-5.0.0:V12.3.2",
  "asvs_level": 2,
  "cwe": "CWE-295",
  "issue_description": "TLS certificate or hostname verification is disabled.",
  "remediation_step": "Keep certificate and hostname verification on. For internal or self-signed certificates, trust that specific CA (e.g. verify='/path/ca.pem', a custom trust store) instead of disabling checks.",
  "pci_dss_ids": ["PCI-DSS-4.0.1:4.2.1"],
  "hipaa_refs": ["164.312(e)(2)(i)"],
  "line": 7,
  "evidence": "<scanned_artifact>r = requests.get(url, verify=False)</scanned_artifact>"
}
```

`audit_directory` on a small test project with a Python file, a JavaScript file, a `.env` and an nginx config, by default. The result is one line with 12 entries; three of them are shown here, with line breaks added:

```json
{"files":4,"findings":[
  {"id":"ASVS-5.0.0:V1.2.4","pci":["PCI-DSS-4.0.1:6.2.4"],"cwe":"CWE-89","count":1,"at":[{"file":"<scanned_artifact>app/db.py</scanned_artifact>","line":1}]},
  {"id":"ASVS-5.0.0:V3.2.2","pci":["PCI-DSS-4.0.1:6.2.4"],"cwe":"CWE-79","count":2,"at":[{"file":"<scanned_artifact>app/view.js</scanned_artifact>","line":1},{"file":"<scanned_artifact>app/view.js</scanned_artifact>","line":2}]},
  {"id":"ASVS-5.0.0:V3.4.1","pci":["PCI-DSS-4.0.1:4.2.1"],"cwe":"CWE-319","count":1,"at":[{"file":"<scanned_artifact>nginx.conf</scanned_artifact>"}]},
  {"...":"..."}
]}
```

The same audit with `detail=true` returns one group per issue with up to 10 occurrences each, and totals by severity, level, chapter and requirement (shortened and indented here):

```json
{
  "scanner": "repository",
  "files": {"scanned": 4, "skipped": {"unsupported_type": 1}, "truncated": false, "with_findings": 4},
  "summary": {
    "total": 13,
    "by_severity": {"critical": 0, "high": 4, "medium": 6, "low": 3},
    "by_level": {"L1": 5, "L2": 7, "L3": 1},
    "by_chapter": {"ASVS-5.0.0:V1 Encoding and Sanitization": 1, "ASVS-5.0.0:V3 Web Frontend Security": 7,
                   "ASVS-5.0.0:V12 Secure Communication": 2, "ASVS-5.0.0:V13 Configuration": 3},
    "by_requirement": {"ASVS-5.0.0:V1.2.4": 1, "ASVS-5.0.0:V3.2.2": 2, "ASVS-5.0.0:V3.4.1": 1,
                       "ASVS-5.0.0:V3.4.3": 1, "...": "..."},
    "by_pci_dss_requirement": {"PCI-DSS-4.0.1:2.2.6": 2, "PCI-DSS-4.0.1:3.6.1": 1, "PCI-DSS-4.0.1:3.6.1.2": 1,
                               "PCI-DSS-4.0.1:4.2.1": 3, "PCI-DSS-4.0.1:6.2.4": 6, "PCI-DSS-4.0.1:6.4.3": 1,
                               "PCI-DSS-4.0.1:8.6.2": 1},
    "by_hipaa_safeguard": {"164.312(a)(2)(iv)": 1, "164.312(e)(1)": 1, "164.312(e)(2)(i)": 1, "164.312(e)(2)(ii)": 2}
  },
  "gap_analysis": [
    {
      "severity": "high", "asvs_requirement_id": "ASVS-5.0.0:V1.2.4", "asvs_level": 1, "cwe": "CWE-89",
      "pci_dss_ids": ["PCI-DSS-4.0.1:6.2.4"],
      "issue_description": "SQL statement built with string concatenation or formatting (SQL injection risk).",
      "remediation_step": "Use parameter binding, e.g. cursor.execute('SELECT ... WHERE id = %s', (user_id,)) or an ORM.",
      "occurrence_count": 1,
      "occurrences": [{"file": "<scanned_artifact>app/db.py</scanned_artifact>", "line": 1,
                       "evidence": "<scanned_artifact>cur.execute(f\"SELECT * FROM t WHERE id = {x}\")</scanned_artifact>"}]
    },
    {"...": "..."}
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
     "missing": ["ASVS-5.0.0:V15.1.1", "ASVS-5.0.0:V15.2.1"]},
    {"control": "164.308(a)(5)(ii)(B)", "name": "Protection from malicious software", "type": "addressable",
     "mapped_requirements": 2, "missing": ["ASVS-5.0.0:V5.2.2", "ASVS-5.0.0:V5.3.1"]},
    {"...": "..."}
  ],
  "missing_requirements": [
    {"id": "ASVS-5.0.0:V3.4.1", "section": "Browser Security Mechanism Headers", "level": 1, "requirement": "…",
     "pci_dss_ids": ["PCI-DSS-4.0.1:4.2.1"]},
    {"...": "..."}
  ],
  "controls_mapped_only_above_level": ["164.308(a)(1)(ii)(D)", "164.308(a)(4)(ii)(C)", "164.308(a)(6)(ii)",
                                       "164.312(b)", "164.312(e)(2)(i)"],
  "mapping": "...",
  "note": "..."
}
```

`recommend_asvs_controls` with `application_context` "REST API with JWT login and file uploads" and `frameworks` `["hipaa"]`:

```json
{
  "target_level": 2, "current_level": 0, "frameworks": ["hipaa"],
  "candidates": 253, "by_level": {"L1": 70, "L2": 183, "L3": 0},
  "ranking": "Lower ASVS level first, then requirements mapped to more of the requested frameworks, then keyword relevance to application_context, then ID order.",
  "count": 20,
  "recommendations": [
    {"rank": 1, "id": "ASVS-5.0.0:V5.3.1", "section": "File Storage", "level": 1, "requirement": "…",
     "why": ["ASVS level 1", "helps with HIPAA 164.308(a)(5)(ii)(B)", "matches the application context"]},
    {"...": "..."}
  ]
}
```

## Resources

| URI | Content |
|---|---|
| `asvs://chapters` | The 17 chapters with their sections and requirement counts per level |
| `asvs://requirement/{id}` | Full JSON record for one requirement, e.g. `asvs://requirement/V6.2.1`. The IDs in the record are canonical |

## Prompts

| Prompt | Arguments | Workflow |
|---|---|---|
| `asvs_code_review_prompt` | `code_or_diff`, `language`, `level` (1-3, default 2) | Run the code scanner with `detail=true`, confirm each finding with `get_asvs_requirement`, review what the scanner cannot see chapter by chapter with the level checklist, and report a severity-ordered table |
| `unified_compliance_review_prompt` | `directory_path`, `asvs_level` (1-3, default 2) | Run this server's and (if connected) the PCI DSS assistant's `audit_directory` on the same folder with `detail=true`, merge the findings, confirm requirements in both standards, and report conflicts and next steps |
