# CulvertCert Compliance Reference

> **last updated**: sometime in 2018 I think. maybe early 2019. Fatima keep saying we need to re-verify
> the deadlines table but we haven't gotten around to it. use at your own risk — some of this might be
> stale especially the MS4 Phase II stuff after the 2022 EPA rulemaking

---

## NPDES Permit Types

National Pollutant Discharge Elimination System permits come in a few flavors and I keep
having to explain this to customers so here it is written down once and for all.

### Individual Permits

Site-specific. Negotiated between the permittee and the permitting authority (usually the state,
sometimes EPA directly in non-delegated states). Conditions are tailored. Takes forever to get.
If your culvert is discharging anything interesting you probably need one of these.

**Typical coverage:** Point source discharges to waters of the U.S.

**Duration:** Up to 5 years, then must be reissued. *Note: many permits operate under
"administrative continuance" — permit expired on paper but discharge is still legally authorized
while reissuance is pending. This is NOT a free pass, this is a trap.*

### General Permits

One permit document covers a category of similar dischargers. You submit a Notice of Intent (NOI)
to be covered. Much faster than individual permits, much more generic conditions.

Types you'll actually encounter in the field:

| General Permit Type | Common Use Case |
|---|---|
| Construction General Permit (CGP) | Land disturbance ≥ 1 acre |
| Multi-Sector General Permit (MSGP) | Industrial stormwater |
| Pesticide General Permit (PGP) | Aquatic pesticide applications |
| MS4 (see below) | Municipal separate storm sewer systems |

---

## MS4 Program — Phase I and Phase II

### What even is an MS4

Municipal Separate Storm Sewer System. The key word is *separate* — storm infrastructure that
is not a combined sewer. Pipes, ditches, catch basins, culverts (!), curbs, gutters. If it
conveys stormwater and it's publicly owned, it's probably part of an MS4.

A 1972 corrugated metal pipe that has been held together primarily by compacted sediment and
the structural memory of past floods is still an MS4 component. Yes I have had this argument.
Yes I won. The pipe's condition is irrelevant to its regulatory classification.

### Phase I MS4s

Regulated since 1990 (55 Fed. Reg. 47990). Covers:

- Municipalities in urbanized areas with population **≥ 100,000**
- 11 categories of industrial activity
- Construction activity ≥ 5 acres (now ≥ 1 acre, see Phase II)

Phase I operators must implement Best Management Practices across six program areas and
submit annual reports. The permit is typically individual or jurisdiction-specific general.

Permit term: 5 years. Renewal is required. **Many Phase I MS4 permits in the database
are operating under administrative continuance because states can't keep up with renewals.**
If a customer calls saying their permit expired in 2015, this is probably why. Still need
to flag it though — see ticket #441 for the saga of Riverside County.

### Phase II MS4s

Regulated since 1999 (64 Fed. Reg. 68722), effective 2003. Covers:

- Municipalities in urbanized areas with population **< 100,000** (but still in a Census
  Bureau Urbanized Area)
- Municipalities designated by the permitting authority on a case-by-case basis
- Certain non-municipal operators (universities, hospitals, military bases, DOT facilities)

Six Minimum Control Measures (MCMs) — same structure as Phase I but scaled down:

1. Public Education and Outreach
2. Public Participation/Involvement
3. Illicit Discharge Detection and Elimination (IDDE)
4. Construction Site Runoff Control
5. Post-Construction Stormwater Management
6. Pollution Prevention/Good Housekeeping

**Phase II general permits are state-issued** and vary enormously. I have seen Phase II
permits that are 8 pages long and Phase II permits that are 400 pages long. The 400-page
ones are usually California, obviously.

> TODO: need to add the 2022 EPA "Good, Better, Best" MS4 framework stuff here. Dmitri
> was supposed to send me notes from the conference but that was in March and I haven't
> followed up. Low priority until a customer asks about it. — actually no, medium priority,
> we're getting questions about this.

---

## EPA Reporting Deadlines

**⚠️ WARNING: this table was last verified in 2018. Some deadlines have shifted.**
**The CGP was reissued in 2022. The MSGP was reissued in 2021. Verify before you cite this.**

| Permit / Program | Deadline Type | Deadline | Notes |
|---|---|---|---|
| NPDES Individual | Renewal Application | 180 days before expiration | 40 CFR 122.21(d) |
| Construction GP (CGP) | NOI Submission | ≥ 14 days before discharge | Was 7 days pre-2017 |
| Construction GP (CGP) | NOT Submission | Within 30 days of final stabilization | |
| MSGP | NOI Submission | ≥ 30 days before discharge | |
| MSGP | Annual Report | 60 days after permit year end | permit year = calendar year |
| MS4 Phase I | Annual Report | Varies by permit (typically March 31) | check your specific permit |
| MS4 Phase II | Annual Report | Varies by permit (state-specific) | |
| Spill / Reportable Release | Oral notification | Within 24 hours | 40 CFR 122.41(l)(6) |
| Spill / Reportable Release | Written follow-up | Within 5 days | |
| Impaired Waters (303d) | Listings update | Every 2 years (even-numbered) | |
| TMDL implementation | Per TMDL schedule | Varies — often 10-20 year horizons | |

*Non-delegated states (currently: MA, NH, NM, ID, AK, DC, and territories) — permits issued
directly by EPA Region offices. Deadlines technically the same but in practice EPA regional
offices operate on their own timelines. Ask me how I know.*

### Late Application Doctrine

40 CFR 122.21(d) requires renewal apps 180 days early. If a permittee misses this:

- The *permit* continues under administrative continuance
- The *permittee* is technically in violation of a permit condition
- Enforcement is discretionary and rarely pursued for small MS4s
- But it is absolutely a deficiency that will appear in an audit

For CulvertCert purposes, we flag any permit where application should have been filed
but wasn't. We do not make legal determinations. We flag, we report, customer deals with it.
See `FLAGGING_LOGIC.md` for the implementation. (that doc also needs updating, CR-2291)

---

## State Delegation Status

Most states have NPDES delegation (authority to issue permits themselves). A few don't
and EPA issues directly. Matters for which regulatory docket to check.

| Status | States |
|---|---|
| Delegated | Most of them — check EPA's current list, changes occasionally |
| Not delegated | MA, NH, NM, ID, AK + DC + territories |
| Partial delegation | Some states have stormwater delegation but not full NPDES |

*Note: Wyoming got full delegation at some point after 2018, I should check if this is
still accurate. Idaho is weird about this. Don't trust this table for production use
without verifying — я серьёзно, проверьте сначала.*

---

## Useful Regulatory Citations

```
40 CFR Part 122 — NPDES permit application and special NPDES program requirements
40 CFR Part 123 — State program requirements
40 CFR Part 124 — Procedures for decisionmaking
40 CFR Part 125 — Criteria and standards for the NPDES program
40 CFR Part 131 — Water quality standards
33 USC 1342     — Section 402 of the Clean Water Act (NPDES authority)
33 USC 1251     — CWA Section 101 (goals and policy)
```

The FR citations for MS4 rules:
- Phase I Final Rule: 55 Fed. Reg. 47990 (Nov. 16, 1990)
- Phase II Final Rule: 64 Fed. Reg. 68722 (Dec. 8, 1999)
- 2016 MS4 remand response: 81 Fed. Reg. 89320

---

## Customer FAQ (real questions we have received)

**Q: My permit expired in 2013. Am I in violation?**

A: Possibly not — if you submitted a timely renewal application you are likely covered
under administrative continuance. If you didn't submit a renewal application at all,
that's a different problem. Flag for legal review, not our call.

**Q: Is a culvert a point source?**

A: Yes. A culvert that discharges to waters of the U.S. is a point source under
33 USC 1362(14). This is not ambiguous. I don't know why people keep asking this.
The age of the culvert (e.g., "it was installed in 1972") does not affect whether
it is a point source. The material ("corrugated metal") does not affect whether it
is a point source. Yes even if it's mostly sediment at this point. POINT SOURCE.

**Q: Do we need an NPDES permit for a de minimis discharge?**

A: There is no *de minimis* exemption in the NPDES statute. There are general permits
that might cover you, agricultural exemptions (40 CFR 122.3), and stormwater exemptions
for very small construction. But "de minimis" is not a thing. Stop telling customers it is.

**Q: What's the difference between a NOI and an NOI?**

A: I wrote this wrong — Notice of Intent (to be covered under a general permit) vs
Notice of Termination. I always do this. NOI = start, NOT = end. Moving on.

---

*This document lives in `/docs/compliance_reference.md`. If you update it, update the
date at the top. That's it. That's the only rule. Fatima I'm looking at you.*