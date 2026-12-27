# tsn-canopen

Embedded CANopen master and slave implementations based on FreeRTOS and NXP i.MX RT1176, designed for TSN integration.

The examples run on the Cortex-M7 core of the MIMXRT1170-EVKB board.

## Keil µVision 5

| Application | Keil project | Description |
| --- | --- | --- |
| Master | [master](examples/master/mdk/canfd_interrupt_transfer_cm7.uvprojx) | Runs a CANopen master using FlexCAN. |
| Master SDO | [master_sdo](examples/master_sdo/mdk/canfd_interrupt_transfer_cm7.uvprojx) | Reads and writes object dictionary entries on nodes 1 and 2 via SDO. |
| Slave | [slave](examples/slave/mdk/canfd_interrupt_transfer_cm7.uvprojx) | Runs a CANopen slave with its own object dictionary. |

## Repository layout

- `examples/<app>/` contains application code (`src`), the object dictionary (`dictionary`), protocol settings (`hardware`), and the Keil project (`mdk`). The SDO master uses its own pin configuration and handling of expedited upload responses.
- `middleware/` contains the shared FreeRTOS kernel and CANopen stack.
- `bsp/evkbmimxrt1170/` provides board initialization, clock and pin settings, and device configuration data (DCD).
- `sdk/` contains the NXP SDK, CMSIS, drivers, board resources, and license files.
- `tools/` contains SDK utilities.

[My CANopen notes](https://blog.csdn.net/weixin_61979510/category_12984567.html?spm=1001.2014.3001.5482)
