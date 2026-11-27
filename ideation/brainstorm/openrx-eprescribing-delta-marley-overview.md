Status: brainstorm
Topics: openrx-eprescribing-delta-marley
Date: 2026-11-27

# OpenRx E-Prescribing Deltas — Marley Health vs OpenEMR (Overview)

Whole-system lens over the prescribing-side capability deltas between
Marley Health (Frappe/ERPNext health app, formerly Frappe Health) and
OpenEMR, captured from the 2026-11-27 competitive analysis.

This packet owns the e-prescribing delta, split out of the openChart
clinical packet (`openchart-clinical-delta-marley`) when OpenRx was
created as the dedicated pharmacy/prescribing product. Medication
safety decision-support stays in openChart; dispensing inventory stays
in openPractice; transmission and fulfillment-facing prescribing
workflows belong here.

All deltas are unverified working claims — research notes from a survey
of upstream documentation, not staged requirements. Verify against
upstream before any document leaves `Status: brainstorm`.

## Delta inventory

| # | Delta | Lead | Doc |
|---|-------|------|-----|
| E1 | E-prescribing networks, EPCS, transmission | OpenEMR | [erx-networks](openrx-eprescribing-delta-marley-erx-networks.md) |
| E2 | Medication-safety & product boundary across openChart/OpenRx/openPractice | n/a (design) | [medication-safety-boundary](openrx-eprescribing-delta-marley-medication-safety-boundary.md) |

## Pattern

OpenEMR's lead here is network maturity, not model sophistication:
the prescription object itself is simple in both systems, but OpenEMR
terminates in live national networks and Marley terminates in print.
OpenRx's strategy is therefore interface-first — own the prescription
lifecycle and its safety contract, partner with networks rather than
imitating them.

## Cross-references

- openChart clinical packet: `openchart-clinical-delta-marley` — C1
  (CDS/interactions), C3 (interoperability), and their privacy/context
  envelopes for prescribing decisions.
- openPractice admin packet: `openpractice-admin-delta-marley` — A4
  (pharmacy stock/dispensing) and A8 (billing for dispensed items).

## Primary sources

- OpenEMR prescription workflows: https://open-emr.org/wiki
- Marley Health: https://marley.health and https://github.com/earthians/marley
- Surescripts / NCPDP standards for eRx
