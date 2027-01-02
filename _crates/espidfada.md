---
layout: crate
crate: "espidfada"
authors: ["Vadim Godunko"]
maintainers: ["Vadim Godunko <vgodunko@gmail.com>"]
licenses: ["Apache-2.0 WITH LLVM-exception"]
websites: ["https://github.com/godunko/espidfada"]
tags: ["a0b",
"embedded",
"esp",
"esp32",
"espidf"]
version: "0.3.0"
short_description: "ESP-IDF/Ada: base types and shared utilities"
dependencies: [{crate: "a0b_base", version: "^0.6.0"}]
configuration_variables: []
configuration_values: []

---
Base library for Ada bindings to the Espressif IoT Development Framework (ESP-IDF).

Provides common definitions and utilities used by the `espidfada_*` bindings crates:
- C-compatible types and ESP-IDF error codes;
- C string handling and conversion between Ada and C strings;
- error checking that raises `ESPIDF_Error` for unsuccessful ESP-IDF calls;
- ESP-IDF build integration for generating bindings constants for the current target and configuration.

Peripheral and service bindings are provided by separate crates.


