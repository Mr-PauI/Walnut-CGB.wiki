```
enum gb_init_error_e gb_init(struct gb_s *gb,
			            uint8_t (*gb_rom_read)(struct gb_s*, const uint_fast32_t),
			            uint16_t (*gb_rom_read16)(struct gb_s*, const uint_fast32_t),
			            uint32_t (*gb_rom_read32)(struct gb_s*, const uint_fast32_t),
			            uint8_t (*gb_cart_ram_read)(struct gb_s*, const uint_fast32_t),
			            void (*gb_cart_ram_write)(struct gb_s*, const uint_fast32_t, const uint8_t),
			            void (*gb_error)(struct gb_s*, const enum gb_error_e, const uint16_t),
			            void *priv)
```
This function initializes a walnut-gb instance in the gb_s structure. The following functions mist be define and passed to gb_init():  

[gb_rom_read](https://github.com/Mr-PauI/Walnut-CGB/wiki/gb_rom_read())         : 8-bit rom read function  
[gb_rom_read_16bit](https://github.com/Mr-PauI/Walnut-CGB/wiki/gb_rom_read_16bit())   : 16-bit rom read function  
[gb_rom_read_32bit](https://github.com/Mr-PauI/Walnut-CGB/wiki/gb_rom_read_32bit())   : 32-bit rom read function  
gb_cart_ram_read    : 8-bit cartridge ram read function  
gb_cart_ram_write   : 8-bit cartridge ram write function  
gb_error            : Called when an error in emulation occurs  

in addition a pointer to a private data structure(*priv) can be used for any additional data that you might want to pass to any of the above functions through the gb_s structure. It's usage is implementation specific, left to the programmer to decide how/if they want to use it. One common thing passed in that structure would be a pointer to the frame buffer if not global, or a pointer to the ROM data or cartridge RAM. If not in use this can be set to null.

Internally this function will also call gb_reset() setting the system up for rom execution if no bootrom is used. [gb_set_bootrom()](https://github.com/Mr-PauI/Walnut-CGB/wiki/gb_set_bootrom()) can be called AFTER gb_init, but after setting a new bootrom gb_reset() should be called again.

To setup LCD output a [lcd_draw_line](https://github.com/Mr-PauI/Walnut-CGB/wiki/lcd_draw_line-example-%7C-Rendering-the-frame-for-DMG-and-CGB) function must be defined and passed to gb_init_lcd().

Below is a sample of initializing walnut-cgb

```
    // Initialize GameBoy emulation context.
    static struct gb_s gb;
    static struct priv_t priv; 
    enum gb_init_error_e ret;

    gb.direct.interlace = 0;  // This can be toggled at any-time

    // Load the ROM file, via paging, xip, dram or psram - whatever your implementation demands at this point 


    ret = gb_init(&gb, &gb_rom_read_external_, &gb_rom_read16_internal_, &gb_rom_read32_internal_, &gb_cart_ram_read, &gb_cart_ram_write, &gb_error, &priv);
    if (ret != GB_INIT_NO_ERROR) {
      // error reporting
      switch (ret)
      {
        case GB_INIT_INVALID_CHECKSUM:
          printf("GB_INIT chksum!!!\n");
          break;
        case GB_INIT_CARTRIDGE_UNSUPPORTED:
          printf("GB_INIT unsupported cart\n");
          break;    
        default:
          printf("GB_INIT error!!!\n");
      }
    }

    gb_init_lcd(&gb, &lcd_draw_line);  // Presumably we would want some visual output, we set the callback function here

    // Cartridge SRAM can be loaded at this point to facilitate regular save functions.

   gb_set_bootrom(&gb,&gb_boot_rom_read); // (optional but must be after init call)
   gb_reset(&gb); // required after gb_set_bootrom(), otherwise optional.
```