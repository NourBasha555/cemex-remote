# ريموت CEMEX

Android IR remote for a CEMEX satellite receiver (NEC, device address 0x10 by default).

- The code that is known to work on the receiver is 10EFD02F: address 0x10, command 0xD0.
- Two bit orders: "معكوس MSB" puts the bytes on the wire as read (10 EF D0 2F), like IrCode Finder; "قياسي LSB" is standard NEC. Settings switches it and shows the four bytes sent.
- Search stage 1 walks the address byte, stage 2 walks the command bytes on the confirmed address.
- Built without Gradle: aapt2 + javac + d8 + apksigner, see build.sh.

Download page: https://nourbasha555.github.io/cemex-remote/

bundle.zip.b64 holds the sources and the signed APK; the publish workflow unpacks it into the Pages site.
