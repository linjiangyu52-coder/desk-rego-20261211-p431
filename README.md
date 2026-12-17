# Rego in JavaScript — desk round entry

![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)
![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p431/rank.svg)
![reward](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p431/reward.svg)

Entry for the [Rego in JavaScript desk round on make.fun](https://make.fun/bounty/desk-spec-rego-20261211).

This repository is the round entry for the `spec-rego` campaign: `DESK.json`
names the campaign, and the work itself is built and checked on the campaign
desk, leaf by leaf, against OPA v1.23.0 outcomes.

## What this entry is

- `DESK.json` — exactly `{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}`.
- `LICENSE` — MIT, an OSI-approved licence.
- The entry carries no code by design: leaves of the Rego design are sent to
  the desk separately, where hidden cases are run through each build and
  compared with the house's OPA v1.23.0 reference outcomes.
