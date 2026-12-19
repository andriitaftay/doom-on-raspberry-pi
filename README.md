# doom-on-raspberry-pi

### Chocolate Doom

To compile:

in chocolate-doom/  
```bash
cmake -S . -B build
cmake --build build -j"$(nproc)"
```

To run: 
```bash
chocolate-doom/build/src/chocolate-doom -iwad wad/freedoom1.wad
```



