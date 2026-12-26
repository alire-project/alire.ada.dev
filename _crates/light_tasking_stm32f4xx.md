---
layout: crate
crate: "light_tasking_stm32f4xx"
authors: ["AdaCore",
"Daniel King"]
maintainers: ["Daniel King <damaki.gh@gmail.com>"]
licenses: ["GPL-3.0-or-later WITH GCC-exception-3.1"]
websites: ["https://github.com/damaki/community-bb-runtimes"]
tags: ["embedded",
"runtime",
"stm32f4",
"stm32f411"]
version: "16.1.0"
short_description: "light-tasking runtime for the STM32F4XX SoC"
dependencies: [{crate: "gnat_arm_elf", version: "^16"}]
configuration_variables: [{name: 'AHB_Pre', type: 'Enum (DIV1, DIV2, DIV4, DIV8, DIV16, DIV64, DIV128, DIV256, DIV512)', default: "DIV1"},
{name: 'APB1_Pre', type: 'Enum (DIV1, DIV2, DIV4, DIV8, DIV16)', default: "DIV2"},
{name: 'APB2_Pre', type: 'Enum (DIV1, DIV2, DIV4, DIV8, DIV16)', default: "DIV1"},
{name: 'HSE_Bypass', type: 'Boolean', default: "false"},
{name: 'HSE_Clock_Frequency', type: 'Integer range 4000000 .. 26000000', default: "25000000"},
{name: 'Interrupt_Stack_Size', type: 'Integer range 1 .. 9223372036854775807', default: "1024"},
{name: 'LSE_Bypass', type: 'Boolean', default: "false"},
{name: 'LSE_Enabled', type: 'Boolean', default: "false"},
{name: 'LSI_Enabled', type: 'Boolean', default: "true"},
{name: 'MCU_Flash_Memory_Size', type: 'String', default: "E"},
{name: 'MCU_Pin_Count', type: 'Enum (C, R, V, Z, I)', default: "C"},
{name: 'MCU_Sub_Family', type: 'Enum (F411, F407, F417, F427, F429, F412, F446)', default: "F411"},
{name: 'PLL_M_Div', type: 'Integer range 2 .. 63', default: "8"},
{name: 'PLL_N_Mul', type: 'Integer range 50 .. 432', default: "168"},
{name: 'PLL_P_Div', type: 'Enum (DIV2, DIV4, DIV6, DIV8)', default: "DIV4"},
{name: 'PLL_Q_Div', type: 'Integer range 2 .. 15', default: "7"},
{name: 'PLL_R_Div', type: 'Integer range 2 .. 7', default: "2"},
{name: 'PLL_Src', type: 'Enum (HSI, HSE)', default: "HSI"},
{name: 'SYSCLK_Src', type: 'Enum (HSI, HSE, PLL)', default: "PLL"},
{name: 'Text_IO', type: 'Enum (None, Semihosting, Segger_RTT)', default: "Semihosting"},
{name: 'Text_IO_RTT_In_Buffer_Length', type: 'Integer range 2 .. 9223372036854775807', default: "32"},
{name: 'Text_IO_RTT_Mode', type: 'Enum (No_Block_Trim, Block_When_Full)', default: "No_Block_Trim"},
{name: 'Text_IO_RTT_Out_Buffer_Length', type: 'Integer range 2 .. 9223372036854775807', default: "1024"}]
configuration_values: []

---
## Usage

First edit your `alire.toml` file and add the following elements:
 - Add `light_tasking_stm32f4xx` in the dependency list:
   ```toml
   [[depends-on]]
   light_tasking_stm32f4xx = "*"
   ```
 - if applicable, apply any runtime configuration variables (see below).

Then edit your project file to add the following elements:
 - "with" the run-time project files. With this, gprbuild will compile the run-time before your application
   ```ada
   with "runtime_build.gpr";
   with "ravenscar_build.gpr";
   ```
 - Specify the `Target` and `Runtime` attributes:
   ```ada
      for Target use runtime_build'Target;
      for Runtime ("Ada") use runtime_build'Runtime ("Ada");
   ```
 - specify the `Linker` switches:
   ```ada
   package Linker is
     for Switches ("Ada") use Runtime_Build.Linker_Switches;
   end Linker;
   ```

The runtime is configurable via Alire crate configuration variables.
See the project website for full details of the available options.

This runtime crate supports the whole STM32F4 family, one MCU sub-family at
a time. By default, the runtime is configured for the STM32F411 sub-family,
targeting the STM32F411CEU6 (48-pin, 512KB flash -- e.g. the "WeAct
BlackPill" board). If you are using a different MCU, then you will need to
configure the runtime by adding the following to your `alire.toml`. For
example, to configure the runtime for the STM32F411RCT6 (64-pin, 256KB
flash):
```toml
[configuration.values]
light_tasking_stm32f4xx.MCU_Sub_Family         = "F411"
light_tasking_stm32f4xx.MCU_Pin_Count          = "R"
light_tasking_stm32f4xx.MCU_Flash_Memory_Size  = "C"
```

Or to configure the runtime for the STM32F407VET6 (100-pin, 512KB flash).
Note that STM32F405/407/415/417 have lower APB1/APB2 frequency limits (42 /
84 MHz) than STM32F411 (50 / 100 MHz), so the default clock tree (which
targets STM32F411's limits) must be paired with different APB prescalers:
```toml
[configuration.values]
light_tasking_stm32f4xx.MCU_Sub_Family         = "F407"
light_tasking_stm32f4xx.MCU_Pin_Count          = "V"
light_tasking_stm32f4xx.MCU_Flash_Memory_Size  = "E"

# APB1_Pre = DIV4 and APB2_Pre = DIV2 keep APB1/APB2 within their limits
# (25 MHz / 50 MHz) at the default 100 MHz HCLK.
light_tasking_stm32f4xx.APB1_Pre = "DIV4"
light_tasking_stm32f4xx.APB2_Pre = "DIV2"
```

Or to configure the runtime for the STM32F429ZIT6 (144-pin, 2MB flash).
STM32F427/429/437/439 have higher APB1/APB2 frequency limits (45 / 90 MHz)
than STM32F407/417 (42 / 84 MHz), so the default clock tree's APB
prescalers (tuned to stay within STM32F407/417's tighter limits) are also
safe to use unmodified on STM32F429. STM32F427/429 also supports a PLL P
output (SYSCLK) of up to 180 MHz (instead of the 168 MHz available on
STM32F407/417); the runtime automatically enables the PWR over-drive mode
whenever the configured SYSCLK exceeds 168 MHz on this sub-family:
```toml
[configuration.values]
light_tasking_stm32f4xx.MCU_Sub_Family         = "F429"
light_tasking_stm32f4xx.MCU_Pin_Count          = "Z"
light_tasking_stm32f4xx.MCU_Flash_Memory_Size  = "I"
```

By default, the runtime configures the clock tree for a 100 MHz system clock
from the high-speed internal (HSI) oscillator, using the PLL. If you want a
different clock configuration, then use the crate configuration variables to
specify the configuration you wish to use. For example, to configure the
runtime to generate a 100 MHz system clock from a 25 MHz HSE crystal
oscillator (matching many F411 boards, including the "WeAct BlackPill"):
```toml
[configuration.values]
# Configure a 25 MHz HSE crystal oscillator
light_tasking_stm32f4xx.HSE_Clock_Frequency = 25000000
light_tasking_stm32f4xx.HSE_Bypass = false

# Select the PLL as the SYSCLK source, driven from HSE. "PLL" always
# selects the main PLL's P output; on STM32F412/446, RCC_CFGR.SW also
# has a fourth encoding that selects the PLL's R output (PLLR) as SYSCLK
# instead, but this runtime does not support that -- there is no
# corresponding SYSCLK_Src value, so SYSCLK is always driven from the
# PLL's P output.
light_tasking_stm32f4xx.SYSCLK_Src = "PLL"
light_tasking_stm32f4xx.PLL_Src = "HSE"

# Configure the PLL VCO to run at 400 MHz from the 25 MHz HSE
# (fVCO = fHSE * (N/M) = 25 MHz * (400/25) = 400 MHz)
light_tasking_stm32f4xx.PLL_M_Div = 25
light_tasking_stm32f4xx.PLL_N_Mul = 400

# Configure the PLL P output (SYSCLK) to run at 100 MHz from the 400 MHz VCO
light_tasking_stm32f4xx.PLL_P_Div = "DIV4"

# Configure the PLL Q output (used by USB OTG FS / SDIO / RNG, must be
# <= 48 MHz) to run at 40 MHz from the 400 MHz VCO
light_tasking_stm32f4xx.PLL_Q_Div = 10

# Configure the PLL R output to run at 50 MHz from the 400 MHz VCO. This is
# only meaningful on STM32F446, where it clocks the I2S/SAI/SPDIF-Rx
# peripherals; it is ignored on other sub-families.
light_tasking_stm32f4xx.PLL_R_Div = 8

# Configure the AHB, APB1 and APB2 prescalers
light_tasking_stm32f4xx.AHB_Pre  = "DIV1"
light_tasking_stm32f4xx.APB1_Pre = "DIV2"
light_tasking_stm32f4xx.APB2_Pre = "DIV1"
```

The runtime will generate a compile time error when an invalid PLL
configuration is set, or when the APB1/APB2 frequency limits (50 MHz / 100
MHz) are exceeded.

The interrupt stack size is also configurable:
```toml
[configuration.values]
light_tasking_stm32f4xx.Interrupt_Stack_Size = 1024
```


