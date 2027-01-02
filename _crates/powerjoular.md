---
layout: crate
crate: "powerjoular"
authors: ["Adel Noureddine"]
maintainers: ["Adel Noureddine <adel.noureddine@outlook.com>"]
licenses: ["GPL-3.0-only"]
websites: ["https://www.noureddine.org/research/joular/powerjoular"]
tags: ["linux",
"windows",
"macos",
"freebsd",
"power",
"energy",
"cpu",
"gpu",
"monitoring"]
version: "2.0.0"
short_description: "Monitor the power consumption of platforms, processes and applications"
dependencies: [{crate: "cpuload", version: "~0.1.0"},
{crate: "joularcore", version: "~0.1.1"}]
configuration_variables: []
configuration_values: []

---
PowerJoular monitors, in real time, the power consumption of hardware components (CPU, GPU), processes and applications, on Linux, macOS, Windows and FreeBSD.
It follows one process or one whole application, and exports power values to the terminal, to CSV files, and to a shared memory ring buffer.


