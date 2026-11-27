Status: brainstorm
Topics: openrx-eprescribing-delta-marley
Date: 2026-11-27

# Delta E1 — E-Prescribing Networks, EPCS & Transmission (OpenEMR's Lead)

## What the capability is

Electronic transmission of prescriptions directly to pharmacies:
formulary/eligibility awareness, medication history import from
networks, prior-auth status, controlled-substance (EPCS) transmission
with DEA identity-proofing and two-factor, and renewal/change-request
flows from pharmacy back to prescriber.

## How the leader implements it

OpenEMR integrates with Surescripts-routed partner networks (NewCrop
and Weno currently), embedded in the medication-list and encounter
workflows with NPI/DEA validation. It is mature, network-certified,
and a legal necessity for US prescribing at any scale.

## Where the other system stands

Marley records drug prescriptions internally (a Medication/Medication
Request via its encounter) but transmits nothing: the workflow ends at
print/file export. No network, no EPCS, no medication-history feeds.

## Implication for OpenRx

This is OpenRx's reason to exist. The delta defines the product
surface: prescriber-facing rx authoring inside the chart context,
transmission-adjacent lifecycle (status, renewals, pharmacy messages),
and conformance plumbing. Strategic boundaries:

1. v1 (private-pay / PR launch): medication list + print/digital rx
   document is acceptable — network transmission defers entirely.
2. US-insured scope: partner with an eRx network (NewCrop/Weno or
   direct Surescripts, NCPDP SCRIPT conformance). This is a licence +
   certification project, not a greenfield build.
3. Never: own controlled-substance transmission infra. EPCS
   identity-proofing is a certified-vendor space.

Every safety gate in the transmit path consumes openChart's
interaction service rather than duplicating drug knowledge (see
medication-safety-boundary atomic).

## Build / adopt options

- v1: internal rx document + lifecycle states, no network.
- US scope: vendor eRx network integration (licence + NCPDP conformance).
- Never: self-hosted EPCS transmission.

## Verification links

- OpenEMR prescription workflows: https://open-emr.org/wiki
- Surescripts / NCPDP SCRIPT standard
