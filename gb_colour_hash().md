`uint8_t gb_colour_hash(struct gb_s *gb)`

This function calculates a hash of the game title. This hash is calculated in the same way as the Game Boy Color to add colour to Game Boy games.

It is computed using the title in the ROM header from bytes 0x0134 to 0x0143 inclusive.

You can use this function to perform automatic palette selections, as can be seen in the SDL demo or in the short example below:

```
uint16_t selected_palette[12];
uint8_t game_checksum = gb_colour_hash(gb);
switch(game_checksum)
{
	/* Balloon Kid and Tetris Blast */
	case 0x71:
	case 0xFF:
	{
		const uint16_t palette[3][4] =
		{
			{ 0x7FFF, 0x7E60, 0x7C00, 0x0000 }, /* OBJ0 */
			{ 0x7FFF, 0x7E60, 0x7C00, 0x0000 }, /* OBJ1 */
			{ 0x7FFF, 0x7E60, 0x7C00, 0x0000 }  /* BG */
		};
		memcpy(selected_palette, palette, sizeof(selected_palette));
		break;
	}
	default:
	{
		// Default palette: white, light gray, dark gray, black
	        const uint16_t default_palette[3][4] =
	        {
	            { 0xFFFF, 0xC618, 0x8410, 0x0000 }, /* OBJ0 */
	            { 0xFFFF, 0xC618, 0x8410, 0x0000 }, /* OBJ1 */
	            { 0xFFFF, 0xC618, 0x8410, 0x0000 }  /* BG */
	        };
	        memcpy(selected_palette, default_palette, sizeof(selected_palette));
	        break;
	    }
}
```

Super Gameboy Palettes in a indexed 24-bit rgb888 formats can be found in [extras/sgb.h](https://github.com/Mr-PauI/Walnut-CGB/blob/master/extras/sgb.h)  
Gameboy Color Palettes in a indexed 24-bti rgb888 format can be found in [extras/cgb.h](https://github.com/Mr-PauI/Walnut-CGB/blob/master/extras/sgb.h)  