Status: brainstorm
Topics: openrx-eprescribing-delta-marley
Date: 2026-11-27

# Delta E2 — Medication-Safety & Product Boundary (Design Delineation)

## What the capability is

Not a competitive feature delta but a three-product boundary brought
into focus by the comparison: prescribing touches clinical safety
(openChart), transmission (OpenRx), and physical dispensing timber
(openPractice) — and both incumbent systems smear these together, each
in a different way.

## How the incumbents blur it

OpenEMR collapses everything into one PHP monolith: interactions,
prescribing, transmission, and simple dispensing all live in the same
domain. Marley splits dispensing from charting (Stock vs. healthcare
app) but keeps interaction knowledge implicit — safer organization,
weaker safety.

## The OpenRx position

Delineate rigorously:

- openChart owns *decision*: allergies, interaction warnings,
  contraindications surfaced at prescribe-time via its CDS service
  (openChart packet C1), plus the versioned drug-knowledge licence
  feeding it.
- OpenRx owns *transmission & lifecycle*: the prescription document,
  renewal/cancel/change flows, pharmacy-facing status, and the network
  integration (E1). OpenRx must query openChart's safety interface
  before any transmit action — never embed interaction pairs locally.
- openPractice owns *fulfillment economics*: stock decrement, batch/
  expiry, billing for dispensed items (their A4/A8).

## Implication

The safety interface is the real deliverable: a small, versioned
contract (patient context in, structured warnings out, provenance on
every warning) that all three repos consume. It is cheaper to write
than any of their modules and prevents the classic harm pattern where
dispensing-admin tooling silently bypasses clinical checks. Prefer
Frappe-side contract in `contracts/` of each spec repo so the three
legs stay consistent.

## Build / adopt options

- Define the safety-interface contract first, before E1 network work.
- Keep drug-knowledge vendor licensing in openChart scope
  (single source), consumed read-only by OpenRx.

## Cross-references

- openChart packet: `openchart-clinical-delta-marley-cds-rules-cqm.md`
- openPractice packet: `openpractice-admin-delta-marley-pharmacy-supplies-inventory.md`
