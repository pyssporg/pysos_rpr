---
id: INFO-003
type: info
title: FMI projection (archived)
summary: Archived record of the former flat schema table and rpr FMI backend; the schema table, SysML port and RPR FMU builder now live in pyfmi_rpr.
date: 2026-11-19
status: archived
---

# FMI projection

This leaf records the projection design this repository once owned. It is
archived; none of the paths below are active here.

The projection turned the vocabulary into a flat schema table and an `rpr`
FMI 2.0 payload backend. The schema table mapped each flat port attribute name
to its dotted proto path and pinned the proto type (`bytes` fields were omitted
because the dialect has no representation for them). The `rpr` backend used
`rpr.v2.PhysicalEntity` as its payload and identity frame mode as an interop
stand-in, not RPR conformance.

The schema table, the `EntityState` SysML port and the RPR communication FMU
builder now live in `pyfmi_rpr` 0.3.0, which builds the FMU with
`pyfmi_interop`. See `DEC-002`.
