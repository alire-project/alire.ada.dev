---
layout: crate
crate: "light_tasking_nrf52840"
authors: ["AdaCore",
"Daniel King"]
maintainers: ["Daniel King <damaki.gh@gmail.com>"]
licenses: ["GPL-3.0-or-later WITH GCC-exception-3.1"]
websites: ["https://github.com/damaki/community-bb-runtimes"]
tags: ["embedded",
"runtime"]
version: "16.1.0"
short_description: "light-tasking runtime for the NRF52840 SoC"
dependencies: [{crate: "gnat_arm_elf", version: "^16"}]
configuration_variables: [{name: 'Interrupt_Stack_Size', type: 'Integer range 1 .. 9223372036854775807', default: "1024"},
{name: 'LFCLK_Src', type: 'Enum (Xtal, RC, Synth)', default: "Xtal"},
{name: 'Text_IO', type: 'Enum (None, Semihosting, Segger_RTT)', default: "Semihosting"},
{name: 'Text_IO_RTT_In_Buffer_Length', type: 'Integer range 2 .. 9223372036854775807', default: "32"},
{name: 'Text_IO_RTT_Mode', type: 'Enum (No_Block_Trim, Block_When_Full)', default: "No_Block_Trim"},
{name: 'Text_IO_RTT_Out_Buffer_Length', type: 'Integer range 2 .. 9223372036854775807', default: "1024"},
{name: 'Time_Base', type: 'Enum (RTC0, RTC1, RTC2)', default: "RTC2"},
{name: 'Use_Reset_Pin', type: 'Boolean', default: "true"},
{name: 'Use_SWO_Trace', type: 'Boolean', default: "true"}]
configuration_values: []

---
## Usage

First edit your `alire.toml` file and add the following elements:
 - Add `light_tasking_nrf52840` in the dependency list:
   ```toml
   [[depends-on]]
   light_tasking_nrf52840 = "*"
   ```

Then edit your project file to add the following elements:
 - "with" the run-time project file. With this, gprbuild will compile the run-time before your application
   ```ada
   with "runtime_build.gpr";
   with "ravenscar_build.gpr";
   ```
 - Specify the `Target` and `Runtime` attributes:
   ```ada
      for Target use Runtime_Build'Target;
      for Runtime ("Ada") use Runtime_Build'Runtime ("Ada");
   ```


