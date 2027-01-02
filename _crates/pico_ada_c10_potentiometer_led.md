---
layout: crate
crate: "pico_ada_c10_potentiometer_led"
authors: ["Martin Krischik <krischik@users.sourceforge.net>"]
maintainers: ["Martin Krischik <krischik@users.sourceforge.net>"]
licenses: ["GPL-3.0-or-later"]
websites: ["https://pi-ada-tutorial.sourceforge.io/pico_ada_c10_potentiometer_led"]
tags: ["raspberry",
"pi",
"pico",
"rp2040",
"tasking",
"light-tasking",
"ada2022",
"embedded"]
version: "1.10.0"
short_description: "Chapter 10: Potentiometer & LED - soft light, colourful light, rainbow"
dependencies: [{crate: "embedded_rp2040", version: "^16.1"},
{crate: "pico_bsp", version: "^2.2"},
{crate: "pico_xbsp", version: "^1.10"},
{crate: "rp2040_hal", version: "^2.7.1"}]
configuration_variables: []
configuration_values: [{crate: 'adacl_embedded', settings: [{name: 'Event_Log_Buffer_Size', value: "0"}, 
{name: 'Variant', value: "no_tasking"}]},
{crate: 'embedded_rp2040', settings: [{name: 'Board', value: "rpi_pico"}, 
{name: 'Max_CPUs', value: "2"}]},
{crate: 'pico_xbsp', settings: [{name: 'Variant', value: "tasking"}]},
{crate: 'rp2040_hal', settings: [{name: 'Interrupts', value: "bb_runtimes"}, 
{name: 'Use_Startup', value: "false"}]}]

---
Chapter 10 - Potentiometer & LED

Control LED brightness and RGB colour with potentiometers on the Raspberry Pi Pico in Ada.
Maps 12-bit ADC readings through a Percentage fixed-point type so the same value works for both the ADC and the PWM output.

Sketches:
- Soft Light: one pot controlling a single LED
- Soft Colorful Light: three pots mixing an RGB LED (includes the dead-zone and PWM TOP+1 fixes for true "off")
- Soft Rainbow Light: three pots in HSV driving an 8-NeoPixel ring
- Bonus Rainbow Wall: three pots in HSV driving an 8x8 NeoPixel grid

Chapter 10 - Potentiometer & LED: soft light, colourful light, rainbow Read the full tutorial at
[](https://pi-ada-tutorial.sourceforge.io/pico_ada_c10_potentiometer_led/), [GNATdoc
documentation](https://pi-ada-tutorial.sourceforge.io/gnatdoc/pico_doc/), [SourceForge
repository](https://sourceforge.net/p/pi-ada-tutorial/code/ci/master/tree/pico_ada_c10_potentiometer_led/)


