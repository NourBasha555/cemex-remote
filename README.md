# ريموت CEMEX

Android IR remote for a CEMEX satellite receiver (NEC, device address 0x10).

- OK is preset to the code IrCode Finder confirmed on the receiver: 10EFD02F (command 0xD0).
- The "دور على الأزرار" tab walks command bytes 00..FF and saves whichever one you confirm.
- Built without Gradle: aapt2 + javac + d8 + apksigner, see build.sh.

Download page: https://nourbasha555.github.io/cemex-remote/

bundle.zip.b64 holds the app sources and the signed APK; the publish workflow unpacks it into the Pages site.
