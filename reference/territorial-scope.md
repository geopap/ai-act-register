# Territorial scope: does the AI Act apply outside the EU?

Art. 2(1) applies the AI Act to:

| Who | When | Article |
|---|---|---|
| **Providers**, wherever they are established | They place an AI system on the EU market or put it into service in the EU | Art. 2(1)(a) |
| **Deployers** | They are established or located in the EU | Art. 2(1)(b) |
| **Providers and deployers in a third country** | The **output** produced by the AI system is used in the EU | Art. 2(1)(c) |

The Digital Omnibus did not change these rules.

## Swiss companies (and other non-EU companies)

Switzerland is not in the EU and the AI Act does not apply there as such. It still reaches Swiss companies in three common situations:

1. **You sell or offer an AI system to EU customers** (a SaaS product, software, a device with AI). You are its provider under Art. 2(1)(a), with the same obligations as an EU provider. For high-risk systems you also need an **authorised representative in the EU**.
2. **The output of an AI system you use is used in the EU**: for example, scoring EU customers, ranking applicants for jobs in the EU, or content published to EU audiences. Art. 2(1)(c) applies.
3. **You have an establishment in the EU** (a subsidiary or branch) that uses the system. That EU entity is a deployer under Art. 2(1)(b).

An internal tool used only in Switzerland, whose output is not used in the EU, is generally **outside** the AI Act. Recheck when that changes.

**How to fill in the file:** set `company.euEstablished: false`, then for each system set `scope.placedOnEuMarket` or `scope.outputUsedInEu` to `true` where they apply. If unsure whether output reaches the EU, set `outputUsedInEu: true` and add the question to `uncertain`.

Swiss data protection law (the revised FADP) and any future Swiss AI rules apply separately and are outside this skill.

## Material exclusions (Art. 2)

| `scope.excluded` | Meaning | Article |
|---|---|---|
| `military` | Used exclusively for military, defence or national-security purposes | Art. 2(3) |
| `research` | Developed and put into service solely for scientific research and development | Art. 2(6) |
| `personal` | Used by a natural person for a purely personal, non-professional activity | Art. 2(10) |
