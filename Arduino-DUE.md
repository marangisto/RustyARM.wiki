General background:

* [Arduino Due](http://rdiez.shoutwiki.com/wiki/Hacking_with_the_Arduino_Due)

To talk to the SAM boot-loader you need the bossac tool:

`sudo apt install bossa-cli`

You can then run:
`bossac --port=ttyACM0 --info`

```
Device       : ATSAM3X8
Chip ID      : 285e0a60
Version      : v1.1 Dec 15 2010 19:25:04
Address      : 524288
Pages        : 2048
Page Size    : 256 bytes
Total Size   : 512KB
Planes       : 2
Lock Regions : 32
Locked       : none
Security     : false
Boot Flash   : false
```

Get the Rust cross-compilation support for this platform:

`rustup target add thumbv7m-none-eabi`
