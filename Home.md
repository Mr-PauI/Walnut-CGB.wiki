Welcome to the Walnut-CGB wiki!

Walnut-CGB is a performance oriented rewrite of Peanut-GB targeting 16-bit and 32-bit little endian MCU's(such as the ESP32-series). The largest architectural difference between the two projects is the [CPU dispatch model](https://github.com/Mr-PauI/Walnut-CGB/wiki/CPU-opcode-dispatch-model).

16-bit and 32-bit DMA options are optional, 32-bit DMA is enabled by default. This provides the largest boost to DMA operations, but requires a 32-bit MCU. Default Peanut-GB behaviour is to perform these operations in 8-bit. That behaviour can still be enabled by not using either DMA option flag. 