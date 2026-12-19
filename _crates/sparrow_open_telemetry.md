---
layout: crate
crate: "sparrow_open_telemetry"
authors: ["Michael Hardeman"]
maintainers: ["Michael Hardeman <michael.hardeman@protonmail.com>"]
licenses: ["MIT"]
websites: ["https://github.com/michael-hardeman/sparrow"]
tags: ["opentelemetry",
"otlp",
"tracing",
"http"]
version: "1.0.0"
short_description: "Sparrow web stack: trace export to OpenTelemetry collectors"
dependencies: [{crate: "sparrow_client", version: "~1.0.0"},
{crate: "sparrow_core", version: "~1.0.0"},
{crate: "sparrow_http", version: "~1.0.0"},
{crate: "sparrow_io", version: "~1.0.0"},
{crate: "sparrow_json", version: "~1.0.0"},
{crate: "gnat", version: ">=13"}]
configuration_variables: []
configuration_values: []

---


