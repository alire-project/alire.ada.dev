---
layout: crate
crate: "espidfada_driver_gpio"
authors: ["Vadim Godunko"]
maintainers: ["Vadim Godunko <vgodunko@gmail.com>"]
licenses: ["Apache-2.0 WITH LLVM-exception"]
websites: ["https://github.com/godunko/espidfada_driver_gpio"]
tags: ["a0b",
"embedded",
"esp",
"esp32",
"espidf",
"gpio"]
version: "0.1.0"
short_description: "ESP-IDF/Ada: GPIO driver bindings"
dependencies: [{crate: "espidfada", version: "^0.3.0"}]
configuration_variables: []
configuration_values: []

---
Ada bindings for the ESP-IDF general-purpose input/output (GPIO) driver
(`esp_driver_gpio`).

Provides pin configuration, digital input and output, and GPIO interrupt handling.


