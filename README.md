# OpenWrt 24.10 – ZBT Z8109AX (128 MB NAND, MT7981, 4 modem)

OpenWrt 24.10 (kernel 6.6.159, MPTCP bekapcsolva) board-támogatás és kész image-ek a ZBT Z8109AX 128 MB-os változatához, 4 USB-s modemhellyel
(SIMCom SIM8202G-M2, Quectel RM520N-GL, Quectel RM510Q-GL, Fibocom L860-GL).

> **Állapot: hardveren NEM tesztelt.** Az image buildelve és statikusan ellenőrizve van (DTB, kernel config, image szerkezet), de boardon még nem futott.
> Mindig az `initramfs` képpel kezdj (RAM-ból indul, a flash-t nem írja).

## Tartalom

| Út | Mi ez |
|---|---|
| `firmware/*-initramfs-kernel.bin` | RAM-ból bootoló teszt kép – **ezzel kezdd** |
| `firmware/*-squashfs-sysupgrade.bin` | Telepítés `sysupgrade`-del (LuCI / SSH) |
| `firmware/*-squashfs-factory.bin` | UBI kép U-Boot recoveryhez / első telepítéshez |
| `firmware/sha256sums` | Ellenőrző összegek |
| `dts/` | A board device tree-je |
| `src/*.patch` | Patch az `openwrt-24.10` ághoz (alap commit: `78e857f`) |
| `src/*.config.seed` | Build konfiguráció (`make defconfig`) |

## Mi van a boardra támogatva

- MT7981, SPI-NAND + NMBM, partíciók a gyári/OMR DTS szerint (`bl2`, `u-boot-env`, `Factory`, `FIP`, `ubi`)
- MT7531 switch: `lan1`–`lan5`, WAN: `eth1` (belső GbE PHY), WiFi (MT7981 beépített)
- USB3 (xhci), külső GPIO-watchdog (GPIO2), reset gomb
- Státusz LED (GPIO11) + 4 modem LED (GPIO 8, 13, 9, 10)
- 4 modem tápkapcsoló (`modem1..4`) és 4 SIM kapcsoló (`sim1..4`) GPIO, LuCI-ból kapcsolható (*System → Startup → GPIO switches* / `/sys/class/gpio`)
- Modem csomagok: ModemManager + LuCI, libqmi/libmbim, uqmi/umbim, QMI/MBIM/NCM/RNDIS/ECM és option/qualcomm/acm USB driverek, usb-modeswitch
- Kernel MPTCP (`CONFIG_MPTCP`, IPv6), `mptcpd`, `ip-full`, `mwan3`, `iperf3`, `tcpdump`

A sysupgrade-kép elfogadja a régi board-neveket is (`z8109ax-128m` – OpenMPTCProuter, `zbtlink,z8109ax` – gyári), ezért nem kell `-F`.

## Telepítés

### 0. Előkészület (kötelező)

1. Mentsd le a jelenlegi flash-t, de legalább a `Factory` partíciót (WiFi-kalibráció és MAC-címek!). A futó rendszeren:
   ```sh
   cat /proc/mtd
   dd if=/dev/mtdN of=/tmp/factory.bin       # N = a "Factory" partíció száma a /proc/mtd-ből
   ```
   és másold le a gépedre (`scp`).
2. Tartsd meg a jelenlegi OMR sysupgrade képet és a gyári firmware-t a visszaálláshoz.
3. Ellenőrizd a fájlokat: `sha256sum -c firmware/sha256sums`.
4. Opcionális, de ajánlott: 3,3 V-os USB-UART adapter a soros konzolhoz (115200 8N1, `ttyS0`).

### 1. Teszt RAM-ból (initramfs) – a flash-t nem érinti

Soros konzolon, U-Boot promptban (a pontos parancsok az U-Boot-tól függnek, ellenőrizd `help`-pel):

1. PC-n TFTP szerver, a PC IP-je pl. `192.168.1.254`, az `initramfs-kernel.bin` a TFTP gyökérben.
2. U-Boot: `setenv serverip 192.168.1.254; setenv ipaddr 192.168.1.1; tftpboot 0x46000000 openwrt-mediatek-filogic-zbtlink_zbt-z8109ax-128m-initramfs-kernel.bin; bootm 0x46000000`
3. Ha elindul: `192.168.1.1`-en LuCI/SSH. Ellenőrizd:
   - `dmesg | grep -i -E 'nmbm|ubi|spi-nand'` – a partíciók megvannak-e
   - `cat /proc/meminfo | head -1` – a RAM mérete
   - `ip link` – `lan1..lan5`, `eth1`; a MAC-címek egyeznek-e a gyárival
   - `lsusb`, `dmesg | grep -i usb` – a modemek megjelennek-e
   - LED-ek, reset gomb, watchdog (a board nem indul újra pár másodperc után)

### 2a. Telepítés a futó rendszerből (soros port nélkül) – sysupgrade

Jelenlegi OMR vagy gyári firmware alatt:

- **LuCI:** *System → Backup / Flash Firmware → Flash image…* → `…-squashfs-sysupgrade.bin`, a „Keep settings” jelölést vedd ki.
- **SSH:**
  ```sh
  scp firmware/openwrt-mediatek-filogic-zbtlink_zbt-z8109ax-128m-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
  ssh root@192.168.1.1 'sysupgrade -n -v /tmp/openwrt-mediatek-filogic-zbtlink_zbt-z8109ax-128m-squashfs-sysupgrade.bin'
  ```

Fontos: ha az image nem bootol, soros porton vagy U-Boot recoveryvel lehet javítani. Ezért érdemes előbb az 1. lépést (initramfs) lefuttatni.

### 2b. U-Boot recovery (hálózaton)

A ZBT boardokon jellemzően van webes U-Boot recovery (reset gombot bekapcsoláskor nyomva tartva, a PC-t a LAN-portra kötve, böngészőből a `factory.bin` feltöltése). Ez ezen a boardon **nem ellenőrzött** – próbáld ki, mielőtt rá támaszkodsz.

### 3. Első beállítás (modemek)

1. Belépés: `http://192.168.1.1`, `root`, jelszó nélkül → állíts jelszót.
2. Modemek: *Network → Interfaces → Add new interface* → protokoll `ModemManager`, a megfelelő modem és APN. Modemenként külön interfész, `modem1..4`.
3. A modem és a SIM tápját a `modem1..4` és `sim1..4` GPIO-kapcsolók vezérlik. Alapértelmezés: minden 1 (vendor DTS szerint). Hogy a SIM-slotok kiosztása helyes-e, hardveren kell ellenőrizni.
4. Terheléselosztás/failover: `mwan3` (*Network → MultiWAN Manager*).
5. MPTCP: `ip mptcp endpoint add <helyi-ip> dev <wwanX> subflow` és `ip mptcp limits set subflows 4 add_addr_accepted 4`, vagy `mptcpd`. A tényleges sávszélesség-aggregációhoz szerver oldali MPTCP-s proxy/VPN kell (nincs belepakolva, külön döntés).

## Ismert kérdések / TODO

- RAM-méret: a DTS-ben a vendor DTS 256 MB-os értéke van; feltételezés, hogy az U-Boot a valós méretre javítja.
- `ubi` partíció mérete (`0x7e80000`) a vendor DTS / OMR értéke; a 128 MB-os NAND-nál az NMBM miatt kisebb lesz a tényleges.
- SIM GPIO polaritás és alapértékek ellenőrzése.
- Modemek: a „RM520M-GL” valószínűleg RM520N-GL; az RM510Q-GL (feltételezhetően UNISOC) ModemManager-támogatása gyengébb lehet. Egyik modemet sem teszteltük.
- Bonding gerinc (MPTCP szerver / proxy vagy VPN) még nincs kiválasztva.

## Újrabuildelés

```sh
git clone --depth 1 -b openwrt-24.10 https://github.com/openwrt/openwrt.git
cd openwrt
git checkout 78e857f            # a patch ezen a commiton készült
git apply ../src/z8109ax-128m-openwrt-24.10.patch
./scripts/feeds update -a && ./scripts/feeds install -a
cp ../src/z8109ax-128m.config.seed .config
make defconfig
make download -j8
make -j$(nproc)                 # root-ként: FORCE_UNSAFE_CONFIGURE=1
# eredmény: bin/targets/mediatek/filogic/
```

Build-függőségek (Debian/Ubuntu): `build-essential clang flex bison g++ gawk gettext git libncurses-dev libssl-dev python3-setuptools rsync swig unzip zlib1g-dev file wget`.
