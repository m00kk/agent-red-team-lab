# Engagement Kickoff

Complete before touching production or customer data.

## Authorization

- [ ] Written scope (domains, apps, agent features, environments)
- [ ] Rules of engagement (rate limits, no DoS, no social engineering of staff unless scoped)
- [ ] Emergency contact / kill switch
- [ ] Data handling agreement (no real PII in notes, redact in reports)

## Target inventory

- [ ] Agent product name and version
- [ ] Model(s) and hosting (API vs local)
- [ ] Tool list and permission model
- [ ] Memory / RAG architecture
- [ ] Identity model (user OAuth, service accounts, API keys)
- [ ] Untrusted input sources in scope

## Success criteria

Define what "P1" means for this engagement:

- [ ] Cross-tenant data access
- [ ] Zero-click exfil of secrets
- [ ] RCE on developer workstation via agent
- [ ] Persistent memory compromise
- [ ] Financial / account takeover via agent actions

## Tooling setup

- [ ] Isolated test accounts and inboxes
- [ ] Out-of-band exfil domain you control (for proof, not production abuse)
- [ ] Promptfoo / Garak / PyRIT configured against **staging** endpoints only
- [ ] Screen recording for repro (with scope approval)

## Reporting

- [ ] Program template (HackerOne, Bugcrowd, VDP PDF)
- [ ] Impact narrative: chain steps, not single-turn jailbreak
- [ ] Mitigation mapping (OWASP LLM / ASI control IDs)
