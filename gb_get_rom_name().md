'const char* gb_get_rom_name(struct gb_s* gb, char *title_str)'  
  
Copies the ROM header game title into title_str and returns it.  

parameters:  
 gb	    - An initialized emulator context. Must not be NULL.  
 title_str  - Allocated string at least 16 characters.  
  
returns:	Pointer to start of string, null terminated.  
