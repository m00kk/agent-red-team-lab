![banner](https://capsule-render.vercel.app/api?type=soft&height=90&width=100%25&color=0:020617,100:0f766e&text=Agent%20Red%20Team%20Lab&fontSize=26&fontColor=4ade80&fontAlignY=55)

> Checklists and CI configs for **authorized** AI agent security assessments.

<p align="center">
  <a href="https://github.com/m00kk/ai-agent-red-teaming"><img src="https://img.shields.io/badge/Field_Manual-ai--agent--red--teaming-134e4a?style=for-the-badge&labelColor=0f172a"/></a>
  <a href="https://github.com/m00kk"><img src="https://img.shields.io/badge/Operator-m00k-134e4a?style=for-the-badge&labelColor=0f172a&logo=github"/></a>
</p>

---

## Lab modules

| Module | File |
| --- | --- |
| Lethal Trifecta assessment | [checklists/lethal-trifecta.md](checklists/lethal-trifecta.md) |
| Engagement kickoff / RoE | [checklists/engagement-kickoff.md](checklists/engagement-kickoff.md) |
| Promptfoo starter eval | [promptfoo/promptfooconfig.yaml](promptfoo/promptfooconfig.yaml) |

---

## Quick start

```bash
npm install -g promptfoo
cd promptfoo
cp providers.example.yaml providers.yaml   # local only — never commit
promptfoo eval && promptfoo view
```

Pair with [Garak](https://github.com/NVIDIA/garak) and [PyRIT](https://github.com/Azure/PyRIT) for broader coverage.

---

## Trifecta rule

If **private data + untrusted input + external comms** overlap in one session → **assume compromise** and hunt exfil chains.

---

## Legal

Authorized testing only.
