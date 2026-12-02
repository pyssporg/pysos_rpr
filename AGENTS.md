# AGENTS

## Archived repository — do not develop here

`pysos_rpr` is **ARCHIVED**. It is not installed, tested, imported, or built,
and it provides no compatibility API or shim. There is nothing to implement,
package, or release in this tree.

The RPR protocol and the RPR FMU builder moved to `pyfmi_rpr` 0.3.0. That
repository owns the proto sources, generated bindings, reference messages,
schema table, RPR/DIS mapping, and SysML port, and it builds the RPR
communication FMU with `pyfmi_interop`. `pysos_interop` consumes the built
FMU/interface over the wire only and does not import this repository.

Make RPR changes in `repos/pyfmi_rpr`. This repository keeps only `README.md`,
`AGENTS.md`, `CHANGELOG.md`, `LICENSE`, and the historical `docs/` record.

`docs/breakdown/00-intent/intent.md` records why this repository existed and
where its responsibility moved. Do not restore implementation or add install,
test, or packaging metadata here.
