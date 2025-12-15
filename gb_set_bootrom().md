`void gb_set_bootrom(struct gb_s *gb, uint8_t (*gb_bootrom_read)(struct gb_s*, const uint_fast16_t))`  

This optional function allows you to set a pointer to a gb_bootrom_read() function. This allows bootroms stored in memory to used(ram,xip or psram).