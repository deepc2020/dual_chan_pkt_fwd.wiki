Welcome to the dual_chan_pkt_fwd wiki!

This version is to use as a Home Assistant AddOn

You need to activate SPI in hass.io bi adding
`dtparam=spi=on
`
to /boot/config.txt

A working condig.json might be

`{
  "name": "Dragino Dual Channel TTN",
  "version": "1.1",
  "slug": "dragiondc",
  "description": "Dual Channel Package Forwarder Dragino.",
  "arch": ["armhf", "armv7", "aarch64", "amd64", "i386"],
  "startup": "before",
  "boot": "auto",
  "options": {},
  "schema": {},
  "gpio": true,
  "devices": ["/dev/mem:/dev/mem:rw", "/dev/gpiomem:/dev/gpiomem:rw","/dev/spidev0.0:/dev/spidev0.0:rw","/dev/spidev0.1:/dev/spidev0.1:rw"],
  "privileged" : ["SYS_MODULE", "SYS_RAWIO"],
  "apparmor" : false
}
`