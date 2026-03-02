Open questions about trying to access PY32C648, PY32C642, PY32C645, PY32C616 type parts via SWD.

The Romo Hex POD & base PCBs are quite nicely designed, very low form-factor, and have lil 5V SMPSes attached. Combo makes them attractive targets for reuse.

There are other PCBs that behave "mostly OK", including:

 * `DL-F01_V1.1` // PY32C642
 * `HT-630-M-V1.3` // PY32C642

Unfortunately, big mysteries abound with regards to interfacing with the ROMO / PY32C648s via SWD.

 * black magic running on ST-LINK V2 clone - completely fails to detect!
 * [black magic running on ESP32C3](https://github.com/power-collective/esp32_blackmagic), 10K (technically, 13k?) pull-up on SWDIO, 130ohm series on SWDIO/SWCLK
   * completely fails to detect 9/10 times at a reasonable SWCLK frequency (200KHz)
   * at 10KHz, fails to detect 1/2 times, 1/10 times parity error / ACK

```
(gdb) monitor swdp_scan
Exception: SWD invalid ACK
SWD scan failed!
Failed
(gdb) monitor swdp_scan
Target voltage: not supported on this platform.
Please report unknown device with Designer 0x43b Part ID 0x4c0
Exception: SWD parity error
```

Suspecting this is an issue with pull strength on the PY32C6xx family parts?

Evidence for this:
 * had even *less* luck with a 2K pull-up resistor (note: a 5K *pull-down* resistor is always present, via the CC1/CC2 pins being setup for 5V)
 * changing resistor to 12k improved things considerably
 * behavior slightly correlated with clock speed, but there is *no* known frequency that works reliably
 * unusually enough, there is a programming header breakout for pogopins on some of the PY32C6xx bearing vape PCBs, instead of *just* having SWD/SWC available
   via the USB-C "power-only" port
 *

-----

No differences in PUYA-provided .dbgconf files for the closest-described part!

```
// File: PY32C642xx.dbgconf                                   | // File: PY32F002xx.dbgconf
// Version: 1.0.0                                               // Version: 1.0.0

// <<< Use Configuration Wizard in Context Menu >>>             // <<< Use Configuration Wizard in Context Menu >>>

// <h> Debug MCU configuration register (DBGMCU_CR)             // <h> Debug MCU configuration register (DBGMCU_CR)
//   <o.1>  DBG_STOP                 <i> Debug stop mode        //   <o.1>  DBG_STOP                 <i> Debug stop mode
// </h>                                                         // </h>
DbgMCU_CR = 0x00000002;                                         DbgMCU_CR = 0x00000002;

// <h> Debug MCU APB freeze1 register (DBG_APB_FZ1)             // <h> Debug MCU APB freeze1 register (DBG_APB_FZ1)
//                                   <i> Reserved bits must b   //                                   <i> Reserved bits must b
//   <o.31> DBG_LPTIM_STOP           <i> LPTIM stopped when c   //   <o.31> DBG_LPTIM_STOP           <i> LPTIM stopped when c
//   <o.12> DBG_IWDG_STOP            <i> Independent watchdog   //   <o.12> DBG_IWDG_STOP            <i> Independent watchdog
// </h>                                                         // </h>
DbgMCU_APB_Fz1 = 0x00000000;                                    DbgMCU_APB_Fz1 = 0x00000000;

// <h> Debug MCU APB freeze2 register (DBG_APB_FZ2)             // <h> Debug MCU APB freeze2 register (DBG_APB_FZ2)
//                                   <i> Reserved bits must b   //                                   <i> Reserved bits must b
//   <o.17> DBG_TIM16_STOP           <i> TIM16 counter stoppe   //   <o.17> DBG_TIM16_STOP           <i> TIM16 counter stoppe
//   <o.11> DBG_TIM1_STOP            <i> TIM1 counter stopped   //   <o.11> DBG_TIM1_STOP            <i> TIM1 counter stopped
// </h>                                                         // </h>
DbgMCU_APB_Fz2 = 0x00000000;                                    DbgMCU_APB_Fz2 = 0x00000000;

// <<< end of configuration section >>>                         // <<< end of configuration section >>>
```

Setting this mystery aside and getting back to working with the `PY32F030` parts, which *just work* TM.
