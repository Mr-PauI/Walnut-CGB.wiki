IRAM_ATTR void gb_run_frame_dualfetch(struct gb_s *gb)

This function executes one frames worth of emulation using the new [dual-fetch chained opcode dispatch](https://github.com/Mr-PauI/Walnut-CGB/wiki/CPU-opcode-dispatch-model) method. This is the default method expected to be used with Walnut-CGB.