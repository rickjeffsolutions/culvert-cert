# CHANGELOG

All notable changes to CulvertCert are noted here. I try to keep this up to date but honestly sometimes I batch the entries after the fact.

---

## [2.4.1] - 2026-05-30

- Fixed a regression in the MS4 annual report PDF export where certain permit condition tables were rendering with the wrong column widths — only triggered if you had more than 12 permit conditions in a single BMP category, which apparently several counties do (#1337)
- NPDES renewal deadline reminders now correctly account for leap years and the weird edge cases around permits issued on Feb 28/29; this was causing some users to get reminder emails a day late and that's not acceptable for compliance tooling (#1401)
- Minor fixes to the inspection photo attachment workflow

---

## [2.4.0] - 2026-04-11

- Added downstream risk weighting to the auto-scheduler — culverts flagged as high-consequence (roads with ADT > 1000 or within 500ft of a receiving waterbody) now get bumped up in inspection priority queue automatically. This was the most-requested feature since launch and I'm glad it's finally in (#892)
- GIS layer ingestion now supports ESRI File Geodatabase format in addition to shapefiles; should eliminate the "export to shapefile first" workaround most of you were doing
- Reworked the EPA NeT submission draft module to match the updated DMR XML schema that went into effect in March — old schema was still working but I didn't want to wait for it to break during an actual submission window (#1289)
- Performance improvements

---

## [2.3.2] - 2026-02-03

- Patched an issue where the asset age calculation was pulling from installation date instead of last-certified date when both fields were populated. This was causing some culverts to show as overdue when they weren't, and a few counties flagged it during their Q1 reviews. Sorry about that one (#441)
- The shared schedule export (the iCal feed) now includes the permit number and jurisdiction in the event title so it's actually readable in Google Calendar instead of just saying "Inspection"

---

## [2.2.0] - 2025-08-19

- First pass at the inspection checklist templating system — you can now define custom checklist templates per asset type (box culvert, round pipe, arch culvert, etc.) and they'll attach to the generated work order automatically. Templates persist per jurisdiction so you set it once (#388)
- Significantly reduced load times on the asset map view for jurisdictions with large inventories; the previous approach was not smart about how it was fetching GIS features and it showed
- Added a bulk-import mode for migrating from spreadsheets — it handles the most common column naming conventions I've seen in the wild and flags anything it can't confidently map for manual review. No more one-row-at-a-time entry for new customers
- Minor fixes