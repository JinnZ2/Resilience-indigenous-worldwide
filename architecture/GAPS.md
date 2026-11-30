# GAPS (regulatory_scope_audit.py)

Status: marked 2026-11-30, co-authored (Claude Opus 5.5 with Kavik). A marked gap, not a finding about any regulation or case. No logic changed.

```
GAP_ID           RSA-INTENT-01
DOMAIN           regulatory scope audit / first-principle intent
STATE            unasked
KIND             knowledge
WHAT_EXISTS      audit(reg, sit, intent_check=None) in regulatory_scope_audit.py; when no intent_check
                 is supplied the line `intent_applicable = True if intent_check is None else ...`
                 reads the regulation's purpose as still applicable, so an out-of-scope case reports
                 OUT OF SCOPE -- INTENT PRESERVED with no label saying intent was never declared.
                 The same line sits in three repos: thermodynamic-accountability-framework
                 (core/regulatory_scope_audit.py:191), infrastructure-stability-model
                 (audit/regulatory_scope_audit.py:190), Resilience-indigenous-worldwide
                 (architecture/regulatory_scope_audit.py:183).
WHAT_IS_MISSING  whether the regulation's first-principle intent still acts in the out-of-scope
                 situation, read off the physics of that situation (for the demo: groundwater
                 contamination at 4 people/km2 with composting; structural load from foot traffic on
                 a 6 m span). In TAF's A/B/C experiment (PR #73, closed unmerged) 5 of 8 cases flip
                 verdict on this one default; declared True/False cases do not move.
ENTRY_POINT      supply intent_check per regulation from the physics of the situation, or carry
                 TAF #73's three-way switch (void / assumed-PROPOSED / baseline) here and run it.
                 Source: method-layer experimental/default-sweep (PR #46), REPORT.md.
```
