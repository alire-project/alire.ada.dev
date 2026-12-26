---
layout: crate
crate: "sparrow_http"
authors: ["Michael Hardeman"]
maintainers: ["Michael Hardeman <michael.hardeman@protonmail.com>"]
licenses: ["MIT"]
websites: ["https://github.com/michael-hardeman/sparrow"]
tags: ["http",
"server",
"web",
"epoll"]
version: "2.0.0"
short_description: "Sparrow web stack: non-blocking HTTP/1.1 and HTTPS server and router"
dependencies: [{crate: "sparrow_core", version: "~2.0.0"},
{crate: "sparrow_crypto", version: "~2.0.0"},
{crate: "sparrow_io", version: "~2.0.0"},
{crate: "sparrow_json", version: "~2.0.0"},
{crate: "gnat", version: ">=13"}]
configuration_variables: []
configuration_values: []

---


