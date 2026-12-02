# pysos_rpr — ARCHIVED

**ARCHIVED.** This repository is not installed, tested, imported, or built.
It publishes no package and offers no compatibility API or forwarding shim.

`pysos_rpr` was the shared RPR-derived protobuf vocabulary for the `pysos_*`
family. The RPR protocol and the RPR FMU builder now live in
[`pyfmi_rpr`](https://github.com/pyssporg/pyfmi_rpr) 0.3.0:

- `pyfmi_rpr` owns the proto sources, generated bindings, reference messages,
  schema table, RPR/DIS mapping, and SysML port.
- `pyfmi_rpr` builds the RPR communication FMU with `pyfmi_interop`.
- `pysos_interop` consumes the built RPR FMU/interface over the wire only; it
  does not import this repository.

Historical intent and decision records remain under `docs/`. Use `pyfmi_rpr`
for all current work.
