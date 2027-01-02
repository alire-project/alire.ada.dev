---
layout: crate
crate: "adalabs_awsi"
authors: ["David Sauvage - AdaLabs Ltd"]
maintainers: ["David Sauvage - AdaLabs Ltd <david.sauvage@adalabs.com>"]
licenses: ["GPL-3.0-or-later WITH GCC-exception-3.1"]
websites: ["https://gitlab.com/adalabs/awsi"]
tags: ["aws",
"web",
"server",
"client",
"http",
"http2",
"http3",
"quic",
"https",
"websocket",
"soap",
"smtp"]
version: "0.1.0"
short_description: "Web server and client with the AWS API, HTTP/1.1, HTTP/2 and HTTP/3"
dependencies: [{crate: "gnat", version: ">=14 & <16"},
{crate: "libllhttp", version: "^9.2.1"},
{crate: "libnghttp2", version: "^1.0.0"},
{crate: "libnghttp3", version: "^1.8.0"},
{crate: "libngtcp2", version: "^1.11.0"},
{crate: "openssl", version: ">=3.5.0"},
{crate: "templates_parser", version: ">=25.0.0 & <28.0.0"},
{crate: "xmlada", version: ">=25.0.0 & <28.0.0"},
{crate: "zlib", version: "^1.2.0"}]
configuration_variables: []
configuration_values: []

---


