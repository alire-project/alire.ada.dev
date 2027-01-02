---
layout: crate
crate: "shall"
authors: ["Pure State Labs, Inc."]
maintainers: ["Pure State Labs, Inc. <info@purestatelabs.com>"]
licenses: ["Apache-2.0 WITH LLVM-exception"]
websites: ["https://github.com/PureStateLabs/shall"]
tags: ["spark",
"embedded",
"requirements",
"safety",
"monitoring",
"debounce",
"watchdog",
"plc",
"control"]
version: "0.1.0"
short_description: "Proven building blocks for 'shall' requirements in control software"
dependencies: []
configuration_variables: []
configuration_values: []

---
Ada/SPARK packages for "shall" sentences like these ones:

"If electrical power at a panoramic irradiator is lost for longer than 10 seconds, the sources must automatically return to the shielded position." (10 CFR 36.37)

"All alerters shall provide an audio alarm upon expiration of the timing cycle interval. An alerter on a locomotive that is placed in service for the first time on or after June 10, 2013, shall display a visual indication to the operator at least five seconds prior to an audio alarm." (49 CFR 229.140)

"Visually annunciate until the alarm is manually acknowledged and the alarm condition is cleared; Audibly annunciate until manually acknowledged; Not prevent annunciation of subsequent alarms because of previous alarm acknowledgement" (46 CFR 62.25-20)

There is one small package for each: Holds, Deadlines, Heartbeats, Alarms, Levels, Interlocks, Cycling, Voting, Rotation and Slew. All of it is proven with GNATprove 16.2.0. No heap, no exceptions, and you pass the time in. Not certified, and not run on real equipment.


