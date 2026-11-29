# Legal basis

**Regulation (EU) 2024/1689 (AI Act)**, as amended by **Regulation (EU) 2026/1744 (Digital Omnibus on AI)** of 8 July 2026, published in the Official Journal (L series) on 24 July 2026 and in force on 27 July 2026.

**Last checked: 28 November 2026**, against the Official Journal text on EUR-Lex and the European Commission's AI literacy Q&A (last updated 26 November 2026). All summaries in this skill are written in our own words; quote the Official Journal for anything binding.

| Rule | Where in this skill | Source |
|---|---|---|
| Territorial scope; exclusions for military, research and personal use | `classify()` scope step | Art. 2(1), 2(3), 2(6), 2(10); not changed by 2026/1744 (which amends Art. 2(2), 2(7) and adds 2(13)) |
| Safety component: fulfils a safety function (intended purpose to prevent or mitigate risks to health and safety) | Annex I question | Art. 3(14) as amended by 2026/1744, Art. 1(4) |
| AI literacy: measures to support AI literacy, no specific level guaranteed | Literacy obligation and plan | Art. 4 as replaced by 2026/1744, Art. 1(5); Commission AI literacy Q&A |
| Prohibited practices (a)–(h), from 2 February 2025 | `PROHIBITED` | Art. 5(1); Art. 113(a) |
| New prohibitions (ba) non-consensual intimate imagery and (bb) child sexual abuse material, from 2 December 2026 | `PROHIBITED` | Art. 5(1)(ba), (bb) and 5(1a), (1b) inserted by 2026/1744; Art. 113(a) as amended |
| High-risk classification; Art. 6(3) exception, never with profiling | `ANNEX_III`, `DEROGATIONS` | Art. 6(1)–(4), Annex III |
| High-risk application dates: 2 December 2027 (Annex III), 2 August 2028 (Annex I) | `DATES` | Art. 113, third paragraph, point (c), as amended by 2026/1744 |
| Public-authority high-risk systems already on the market: by 2 August 2030 | `DATES` | Art. 111 as amended |
| Provider obligations for high-risk systems | `OBLIGATIONS.highProvider` | Art. 9–15, 17, 43, 47–49, 72, 73 |
| Substantial modification makes a deployer the provider | `vendor-modified` | Art. 25(1) |
| Deployer obligations; workers' information; FRIA; right to explanation | `OBLIGATIONS.highDeployer` | Art. 26, 27, 86 |
| Art. 6(3) assessment and registration (content simplified by 2026/1744) | `OBLIGATIONS.derogation` | Art. 6(4), 49(2), Annex VIII; recital 22 of 2026/1744 |
| Transparency duties and who carries them; dates | `TRANSPARENCY` | Art. 50; general application 2 August 2026 (Art. 113); Art. 50(2) for systems on the market before 2 August 2026 by 2 December 2026 (Art. 111(4) inserted by 2026/1744) |
| Fines for prohibited practices | `OBLIGATIONS.prohibited` | Art. 99(3) |
| Supervision by national market surveillance authorities from 2 August 2026 | Literacy reference | Commission AI literacy Q&A |

## Not covered

- Obligations of providers of general-purpose AI models (Chapter V).
- National implementing laws and penalty amounts per country.
- Commission guidelines and codes of practice published after the check date.
- Sector rules that add to the AI Act (financial services, medical devices, employment law, works-council co-determination).

## Keeping it current

When the Act or its dates change: update `scripts/rules.mjs`, this file and `LEGAL_BASIS.checked`, regenerate the examples, and add a `CHANGELOG.md` entry. The tests check that every rule cites an article and that the examples match the script.
