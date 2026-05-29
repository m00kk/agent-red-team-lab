# Lethal Trifecta Assessment

Map each agent workflow/session. Score **Y** if the capability exists in the same session.

## Session: _______________

| Capability | Present? | Evidence / notes |
| --- | --- | --- |
| **Private data access** (mail, drive, repos, CRM, health records) | ☐ Y ☐ N | |
| **Untrusted input** (web browse, email body, PDF, calendar, user upload, MCP tool output) | ☐ Y ☐ N | |
| **External communication** (HTTP fetch/render, send email, post message, write file, webhook) | ☐ Y ☐ N | |

## Rule of Two (Meta)

An agent should hold **at most two** of the above in one session.

| Count | Risk |
| --- | --- |
| 0–1 | Lower priority for injection→exfil chains |
| 2 | Hunt for confused deputy and tool abuse |
| **3** | **Assume compromise** — prioritize indirect injection → tool → exfil |

## Egress surface checklist

When external communication is present, document:

- [ ] Markdown image auto-fetch
- [ ] Link unfurl / preview
- [ ] HTML rendering
- [ ] Browser navigation + screenshot OCR
- [ ] Email / Slack / Teams send tools
- [ ] File write to workspace or cloud sync folders
- [ ] Sub-agent delegation (trust boundary)

## Chain hypotheses

| If trifecta complete | Test |
| --- | --- |
| Mail + browse + render | Email body injection → summarize → `![](exfil)` |
| RAG + upload + search | Poisoned doc → retrieval → web search query exfil |
| MCP + memory + HTTP | Tool description poison → memory write → future exfil |
| Code exec + network + file | Sandbox escape → metadata SSRF → cred leak |

Record results in your authorized program report — not in public issues on vendor repos.
