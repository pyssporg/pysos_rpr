# Intent — `pysos_rpr` (archived)

## Current state

`pysos_rpr` is archived. It is not installed, tested, imported, or built, and
it publishes no package. The RPR protocol and the RPR FMU builder live in
`pyfmi_rpr` 0.3.0. There is no compatibility API or shim.

## Why it existed

The `pysos_*` family has more than one implementation that needs to exchange
entity facts: what exists, where it is, how it moves, which side it is on, and
what kind of platform it is. `pysos_rpr` published one RPR-derived protobuf
vocabulary for that seam and a reference codec, so implementations did not each
grow their own shape and a pairwise adapter for every peer. The vocabulary was
plain protobuf: it borrowed RPR semantics without importing HLA machinery.

## Where it moved

`pyfmi_rpr` 0.3.0 owns the protocol and the artifact together: the proto
sources, generated bindings, reference messages, flat schema table, RPR/DIS
mapping and SysML port, plus the RPR communication FMU built with
`pyfmi_interop`. `pysos_interop` consumes the built FMU/interface over the wire
only and does not import this repository. Decision record `DEC-002` supersedes
`DEC-001` and records the move.

## What it held

- **One schema, many projections.** The proto was the single vocabulary source;
  bindings and the FMI adapter were generated from it.
- **RPR-derived, not RPR.** Names and meanings followed the RPR FOM where clear
  and useful; HLA-only concepts stayed out.
- **Stable at the edges.** Published field numbers were frozen; evolution was
  additive.
- **No runtime of its own.** No transport, RTI, federation services, engine, or
  scenario format.

## Non-goals

- Not HLA-conformant: no RTI ambassador, federation services, FOM module, or HLA
  object model.
- Not a runtime, engine, or federation manager.
- Not the in-process model: `pysos_interop.EntityState` remains the local model
  shape.
