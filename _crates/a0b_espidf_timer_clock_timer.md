---
layout: crate
crate: "a0b_espidf_timer_clock_timer"
authors: ["Vadim Godunko"]
maintainers: ["Vadim Godunko <vgodunko@gmail.com>"]
licenses: ["Apache-2.0 WITH LLVM-exception"]
websites: ["https://github.com/godunko/a0b-espidf_timer_clock_timer"]
tags: ["a0b",
"embedded",
"esp",
"esp32",
"espidf",
"clock",
"timer"]
version: "0.1.0"
short_description: "A0B: Clock and Timer implementation on ESP-IDF Timer"
dependencies: [{crate: "espidfada", version: "^0.3.0"}]
configuration_variables: []
configuration_values: []

---
Provides implementation of `a0b-time` and `a0b-timer` on top of ESP-IDF timer.


