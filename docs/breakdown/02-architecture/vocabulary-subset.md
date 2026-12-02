# Vocabulary subset (archived)

This leaf records the RPR-derived vocabulary this repository once owned. It is
archived: the proto sources, generated bindings, reference messages, schema
table and field-by-field RPR/DIS mapping now live in `pyfmi_rpr` 0.3.0. See
`DEC-002`.

The vocabulary covered five areas:

- **Entity identity** — stable naming of an object across implementations; the
  RPR `site/application/entity` triple.
- **Spatial state and dead reckoning** — position, orientation and velocity,
  plus the dead-reckoning parameters a receiver needs to extrapolate.
- **Marking** — the human-readable label, never a key.
- **Force** — a small closed enumeration, not a free string.
- **Platform/aircraft class** — closed and additive kinds for symbol and
  kinematic defaults.

The areas composed by reference: a state message referred to an entity by
identity, and no area defined a second identity or spatial frame. Conversions
to `pysos_interop.EntityState` stayed in `pysos_interop`.
