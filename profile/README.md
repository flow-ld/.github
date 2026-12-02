# Flow-LD

**Flow-LD** is a language for dataflow pipelines written as JSON documents
(*flows*). Their building blocks run shell commands, read and write files,
evaluate [jq](https://jqlang.github.io/jq/) filters and run other flows,
including flows computed at run time. The goal is pipelines that are modular
when they are designed, and that an engine can merge and optimize before it
runs them. Flows are also meant to become linked data.

| Repository | Content |
|---|---|
| [flow-ld-spec](https://github.com/flow-ld/flow-ld-spec) | The specification and its conformance suite |
| [flow-ld-shell](https://github.com/flow-ld/flow-ld-shell) | Engine in POSIX `sh` and jq |
| [flow-ld-jq](https://github.com/flow-ld/flow-ld-jq) | jq library for filters and for writing flows in jq (`import "flow-ld/flow-ld-jq"`) |

Flow-LD is at 0.x versions: until 1.0, any version may change the language
incompatibly.

Specification: https://w3id.org/flow-ld/spec/
