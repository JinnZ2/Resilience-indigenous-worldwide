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

## RSA-INTENT-01, case 1 read (2026-11-30, voice, co-authored)

Case: MN_7080 sewer-connection rule (1985; stated purpose "prevent groundwater
contamination from improper human waste disposal in high-density populations")
applied to a homestead at 4 people/km2, groundwater 8 m, 1 ha lot, 720 mm/yr rain,
composting toilet + graywater. The code reads the purpose as still acting
(INTENT PRESERVED).

```
operator reading  [stated] the purpose does not act there as a blanket rule; people
                  have lived without connected sewers throughout history; on the
                  reservation there are no sewers, outhouses are in use, some homes
                  near the casino are connected or run their own septic. Medications
                  in waste are contamination and a separate question. A rule is needed
                  where the operator lacks the skill to manage their own waste cycle;
                  that is the difference.
missing variable 1  PROPOSED  loading against attenuation: pathogen and nitrogen load per
                  area per time vs what the site's soil and biota break down. Site terms:
                  soil type, depth to water table, setback from the nearest well.
                  Density is a proxy for this, not the quantity.        [DERIVED]
missing variable 2  PROPOSED  operator skill: whether the people on the site manage the
                  waste cycle (siting, rotation, composting, return to soil). Unskilled:
                  load exceeds what they handle and the rule does the handling. Skilled:
                  the waste becomes soil input and the rule adds cost without lowering
                  risk.                                         [stated, operator]
separate measurand  persistent pharmaceuticals: not broken down by either system;
                  not settled by density or connection.             [DERIVED]
measurand         at matched density: well-water coliform and nitrate, soil and forest
                  health, at sites run by skilled vs unskilled operators. Tests whether
                  skill carries the outcome.                         [PROPOSED]
evidence anchors  named by the operator; sources below written from memory, VERIFY:
  terra preta     Amazonian dark earths: anthropogenic soils built over centuries from
                  charcoal, bone, ash and organic and human waste, still fertile today.
                  Skill carried across generations, recorded in the soil itself.
                  (Glaser & Birk 2012, Geochim. Cosmochim. Acta; Lehmann et al. 2003,
                  "Amazonian Dark Earths" -- VERIFY)
  Amish           communities living off public sewer under shared practice. Confound to
                  keep apart: livestock-manure nitrate on farmland is a different load
                  from household human waste. Don't pool them.       [DERIVED]
  native cultures communities without sewer access, now and historically. The operator
                  names her own community as one instance.
```

## RSA-INTENT-01, case 2 read (2026-11-30, voice, co-authored)

Case: STATE_BRIDGE_PERMIT_LEGACY (1972; stated purpose "ensure load-bearing safety on
permanent high-traffic vehicular bridges") applied to a community-built 6 m pedestrian
crossing over a seasonal creek, 14 households, 0 vehicles/day. The code reads the purpose
as still acting (INTENT PRESERVED).

```
operator reading  [stated] the load rating is wrong for it: a footbridge cannot put hundreds
                  of thousands of pounds across on foot, so the rule's load physics does not
                  act there.
order of size     a packed crowd on a 6 m span is a few tonnes; a vehicle-bridge rating is
                  tens of tonnes, moving and repeated.                    [DERIVED, VERIFY figures]
physics that does act  flood scour at the supports, debris load against the span in high
                  water, and crowd loading on the deck.                   [DERIVED]
missing variable 3  PROPOSED  actual load class (pedestrian / vehicle / livestock) read off
                  the crossing, plus the hydraulic load at the site (flood stage, debris).
                  Traffic count and span are proxies for this, not the quantity.
pattern across cases 1-2  [DERIVED] both rules carry their purpose as a proxy (density,
                  traffic) for a physical load (waste load against attenuation; structural +
                  hydraulic load); outside the proxy's range the default "purpose still acts"
                  is the claim the physics has to settle.
```
