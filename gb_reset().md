`void gb_reset(struct gb_s *gb)`

Can be called at anytime to reset the context. Functionally the equivalent of resetting a Gameboy during gameplay. Initializes startup values for a DMG or CGB console. This **must** be called after [gb_set_bootrom()](https://github.com/Mr-PauI/Walnut-CGB/wiki/gb_set_bootrom()) (if in use)

Example usage:
```
    gb_set_bootrom(&gb,&gb_boot_rom_read);
    gb_reset(&gb);
```