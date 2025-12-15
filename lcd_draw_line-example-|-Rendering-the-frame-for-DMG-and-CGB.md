The drawing function is a little different than a standard Peanut-GB implementation. In order to render to an existing framebuffer for the gameboy color, 12 colour gameboy modes AND 4 colour modes the follow logic can be used(or whatever portion you decide to use in your implementation). This is a sample implementation for handling all possible colour output modes:
  

```#define DEST_H 144  
uint16_t fb565[DEST_H][160]; // Example framebuffer  
bool USING_4_COLORS; // if you have a 12-colour palette for this game you would set this to true  
uint16_t *CURRENT_PALETTE_RGB565; // points to the desired 4 or 12 colour palette  
 
/* Draws scanline into framebuffer. */  
void lcd_draw_line(struct gb_s *gb, const uint8_t pixels[160],  
      const uint_fast8_t line) {  
      struct priv_t *priv = (priv_t *)gb->direct.priv; // if your frame buffer is in the priv structure you can access it like this(optional)  
      int yplot=line * DEST_H / LCD_HEIGHT; // (optional) this is our scaling calculation, done once per horizontal line.  
                                            // Skipping non-visible lines provides a small boost. LCD_HEIGHT is defined in walnut-cgb.h  
 	if (gb->cgb.cgbMode)    
 	{ // Gameboy Color RGB565 rendering   
 		for (unsigned int x = 0; x < LCD_WIDTH; x++)    
 		{    
                    fb565[yplot][x] = gb->cgb.fixPalette[pixels[x]]; // change to one time conersion of palettes    
 		}    
 	}  
 	else if (USING_4_COLORS)  
        { // Using a 4 colour palette  
             for (unsigned int x = 0; x < LCD_WIDTH; x++)  
                fb565[yplot][x]=CURRENT_PALETTE_RGB565[ (pixels[x])&3] ; // A 4-element uint16_t array  
        }  
        else  
        { // Using 12-colour palette  
             for (unsigned int x = 0; x < LCD_WIDTH; x++)        
                    fb565[yplot][x]=CURRENT_PALETTE_RGB565[ ((pixels[x]&18)>>1) | (pixels[x]&3) ]; // A 12-element uint16_t array  
        }  
}  
```  
  
with this function defined you can attach it to the walnut_gb instance with the following function:  
  
`gb_init_lcd(&gb, &lcd_draw_line); // gb= gb_s structure for a given instance`