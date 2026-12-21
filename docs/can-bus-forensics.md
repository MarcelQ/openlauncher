# CAN bus on the Navtech NAV9PRO head unit + Jimny JB74 — forensics & wiring verdict (2026-12-06)

**The question:** can the Jimny JB74's CAN bus be wired **directly into the head unit** (no OBD
dongle), or is additional hardware required? There are unconnected pins in the tail loom that look
like they could be CAN.

**The answer, up front:**

* **The head unit has no CAN hardware at all — CONFIRMED at kernel, device-tree, HAL, service and
  application layers.** There is nothing on that motherboard for a CAN pair to connect to. Wiring the
  Jimny's CAN-H/CAN-L into the head unit's pins **cannot work**, and doing so directly would also be
  electrically wrong (CAN levels vs the 1.8–3.3 V QUP logic rails).
* **And it has no Suzuki support either — CONFIRMED negative.** The vendor's box/make/model database
  (`CarModel.xml`, 128 makes / 1226 models, both Chinese and `name_eng` fields) contains **no
  Suzuki/Jimny/Maruti/Vitara/Baleno/Swift/Ertiga entry at all** (searched Latin *and* 铃木/吉姆尼).
  Nothing in the ROM knows that car, and OpenLauncher has **no CAN feature whatsoever** today. So
  there is no "Suzuki support" on either side to switch on — any Jimny signal support has to be built
  by us, on top of **frames we captured ourselves**.
* **Consequence for the JB74 numbers quoted later in this document:** they come from other owners'
  forum captures with OBD/PCAN tools on their own cars. They are treated as *hypotheses to verify on
  our car*, never as a spec, and never as evidence about this head unit. See
  §Jimny JB74 bus facts — third-party, unverified.
* **So: yes, you need one extra component** — a CAN interface (transceiver + controller) between the
  car's bus and the head unit. It is a small, cheap, permanently-installed module, **not** an OBD
  dongle: it lives behind the head unit and the car side is a hard-wired tap on the vehicle bus.
* **The unconnected pins in the tail loom are worth chasing anyway** — most likely they are the
  vendor "CANBOX" accessory header (a *UART* + supply for an external protocol box) or plain
  switched +12 V / ACC / trigger provisions. Verification procedure in §Spare pins. If (and only if)
  they turn out to be the car's own CAN pair routed to the loom, the cable run is already done for
  you and the interface module simply sits at the head-unit end.
* **Best fit for your preference (no USB port burned):** an ESP32-class CAN bridge (ESP32 has an
  on-chip CAN controller; add a SN65HVD230/TJA1050 transceiver) powered from switched +12 V, talking
  to the launcher over the head unit's own Wi-Fi hotspot. Zero USB ports, zero platform signing,
  zero kernel/ROM changes. Runner-up: a USB-CAN module on the unit's internal hub — the hub has
  **three free ports**, so your TPMS receiver keeps its port anyway.

---

## How this was established

Offline analysis of the read-only capture in `reference\unit-20261118\` (boot image, DTB/DTBO, props,
settings, dumpsys, logcat, tars of `/spd`, `/spdproject`, `/spdthird`, system/vendor/product).
Nothing on the unit or in the capture was modified; extraction happened in
`%LOCALAPPDATA%\Temp\opencode\can-forensics`. Behaviour-level analysis only — no vendor source,
asset or key was copied into the app.

| Label | Meaning |
|---|---|
| CONFIRMED | byte-level evidence in the capture |
| STRONGLY INDICATED | several independent artefacts agree, no direct proof |
| POSSIBLE | consistent with evidence, unproven, needs bench measurement |
| UNKNOWN | not derivable from the capture |
| FALSE POSITIVE | a CAN-looking artefact that provably means something else |

---

## Layer 1 — kernel: SocketCAN does not exist on this ROM (CONFIRMED)

Kernel `Linux 4.14.190-perf+ (neillee@spdserver-96) clang 10`, `androidboot.qhardware=QCM6125W`,
`ro.board.platform=trinket`, Android 11 / API 30, build `2514.20241025.104304`.

From the IKCONFIG embedded in `boot_a.img`:

```
# CONFIG_CAN is not set                     <-- SocketCAN core absent: no PF_CAN, no can0, no CAN controller drivers
CONFIG_SPI_SPIDEV=y      CONFIG_I2C_CHARDEV=y      CONFIG_GPIO_SYSFS=y
CONFIG_SERIAL_MSM_GENI=y
CONFIG_USB_ACM=y         CONFIG_USB_SERIAL=y       CONFIG_USB_SERIAL_OPTION=y
# CONFIG_USB_SERIAL_FTDI_SIO is not set   # CONFIG_USB_SERIAL_CH341 is not set
# CONFIG_USB_SERIAL_CP210X is not set     # CONFIG_USB_SERIAL_PL2303 is not set
```

Consequences: `Socket CAN_RAW` / `can0` style access is impossible on this ROM; and there is **no
kernel driver for FTDI/CH34x/CP210x** — which does *not* matter, because Android apps talk to those
chips in userspace (proven on this exact unit, Layer 6).

## Layer 2 — device tree: no CAN controller or transceiver anywhere (CONFIRMED)

`boot_a.img` carries 3 base DTBs — `qcom,trinket-iot` (msm-id `0x1d3`), `qcom,trinket` (`0x18a`),
`qcom,trinketp-iot` (`0x1d4`) — plus 17 DTBO overlays. A sweep for
`mscan|flexcan|can-controller|can@|qcom,can|can-transceiver|tja10|mcp251|can-en|can-stby|can-disable|canbus`
over all 20 blobs yields exactly one token, and it is a **FALSE POSITIVE**:

```
//fragment@138/__overlay__/gpio_keys/vol_up   label="volume_up"  linux,code=<0x73>
                                             **linux,can-disable**   <- gpio-keys property, not a bus
```

Full enabled GENI (QUP) SE map, GPIO numbers resolved through the pinctrl phandles, `ttyHS` names
proven from dmesg:

| SE / reg | role | pins | runtime | owner |
|---|---|---|---|---|
| SE0 `0x4a80000` | uart ok | GPIO2 tx / GPIO3 tx-rx | `ttyHS1 (irq 69)` | vendor CANBOX candidate |
| SE1 `0x4a84000` | i2c ok | GPIO4/5 | i2c | FSA4480 + PM8008 |
| SE2 `0x4a88000` | i2c, enabled by the board overlay only | GPIO6/7 | i2c | JD9366T touch |
| SE3 `0x4a8c000` | uart ok | GPIO14/15 | `ttyHS2 (irq 70)` | free |
| SE4 `0x4a90000` | console uart ok | GPIO16/17 | `ttyHS4 (irq 71)` | `earlycon` — do not touch |
| SE5 `0x4c80000` | uart ok | GPIO24/25 | `ttyHS3 (irq 74)` | vendor CANBOX candidate |
| SE6 `0x4c84000` | i2c ok | GPIO30/31 | i2c | LT9211/ICN6202, MFi |
| SE9 `0x4c90000` | uart ok (RTS/CTS) | GPIO10–13 | `ttyHS0 (irq 75)` | BT HCI (`chown bluetooth net_bt`, 0660) |
| SPI SEs | all disabled except `spi@4c8c000`, child `spi@0` = `qcom,spi-msm-codec-slave` | — | — | audio codec; **no spidev slave node exists** |

`libSpdPlatform.so` mentions `/dev/spidev0.0`, and the kernel builds `SPI_SPIDEV`, but **no DTB binds
a spidev slave** → an SPI-MCP2515-CAN path is a FALSE LEAD. Those SE pin groups carry
`drive-strength=<2>` and no `power-source` override, i.e. they sit on a SoC LDO rail (1.8 V–2.95 V
class). **Never feed CAN levels (≈2 V differential, −2…+7 V common mode) into them, and never assume
5 V tolerance.**

## Layer 3 — the vendor CANBOX layer: external protocol box, not onboard CAN (CONFIRMED)

`com.spd.carinfo` (`/spd/app/CarInfoService`, `sharedUserId=android.uid.system`) + `CarInfoUI` +
`SettingUI` + `txzAdapter_oversea` are the only containers in a 1890-APK/jar inflated sweep
(89,622 entries, 1457.9 MB expanded) that mention `canbus`/`canbox`/HiWorld/Linkswell.

Manifest (`aapt2 dump xmltree`):

```
service  com.spd.carinfo.service.CarInfoService   exported=true
         intent-filter action "com.spd.carinfo.service"      <- no android:permission attribute
```

Its AIDL surface (`dexdump`): `getInt(int,int)I · getFloat(int,int)F · getString(int,int) ·
getBundle(int,int) · setInt/setFloat/setString/setBundle · enterSource/exitSource(String) ·
registerCallback(String,String[],ICarInfoAidlCallback)` with callbacks
`onCarInfoIntChanged/FloatChanged/StringChanged/BundleChanged`.

The box database `assets/CarModel.xml` (UTF-8, 81 KB) is a `<Canbox name value> → <Make> → <Model>`
tree: **10 box vendors × 128 makes × 1226 models.** Box vendors: 睿志诚, 威驰, 欣朴, 华臣宇, 道骏,
保仕杰, 欧迪, 中码易通, 比纳瑞 (+ `00` "none"). Code-side brand enum adds `CANBOX_HIWORLD, LUZHENG,
XCARBUS, XINBUSS, TANGDU, TEYES, DOGEN, RSW, RAISE, HANGCHUANG, HUACHENYU, OUDI, CYT, BSJ, BAGOO,
FASTCLAN, XINCHENG, YIXIANGCHANGXING, YUANCHANG, SIMPLE, OUTER_BOX, CONTROL_BOX` plus SDK packages
`com.linkswell.canbus`, `com.simple.canbus`.

**Suzuki relevance: the DB has no Suzuki/Jimny entry** (searched `name` and `name_eng` across 128
makes / 1226 models for `suzuki|jimny|maruti|vitara|baleno|swift|ertiga` and 铃木/吉姆尼 → nothing).
The covered set is the Chinese-market list (VW/Toyota/Honda/Nissan/Ford/Mazda/Peugeot/GM/Hyundai-Kia/
Fiat/Jeep/Renault/Haval/GW/Changan/Baojun/GAC/Geely/…/Mitsubishi/SWM/Land Rover/Tata/SGautomotive).
**So the "buy a SPD-supported box and select Jimny" route does not exist in this ROM.**

Transport, byte-level: `lib/arm64-v8a/libCarInfoSerialPort.so` →
`com/spd/carinfo/io/serial/SerialPort`, `SerialPort_open`, `cfmakeraw`, `cfsetispeed`, `cfsetospeed`,
`tcgetattr/tcsetattr/tcflush`, `Invalid baudrate`, `ioctl msm enable clock error`.
Port candidates and their status in *this* kernel:

| candidate | present? | verdict |
|---|---|---|
| `/dev/ttyACM0` | yes (`USB_ACM=y`) | live — a CDC-ACM box would land here |
| `/dev/ttyHS1` (SE0, GPIO2/3) | yes | live — box header candidate |
| `/dev/ttyHS3` (SE5, GPIO24/25) | yes | live — box header candidate |
| `/dev/ttyHSL2`, `/dev/ttyHSL3` | **no driver** | dead legacy leftovers |
| `/dev/ttyS3`, `/dev/ttyS4` | **no 8250 device** | dead leftovers |

Bauds in the dex: `BAUDRATE_9600/19200/38400/57600/115200/460800`, `BPS_9600`, `BPS_38400`,
`BagooIAP_115200.java`. **This is the structural finding: the box link is UART at 9600…460800 baud —
the head unit never sees a 500 kbit/s CAN frame.** The box does the CAN→protocol translation; the
head unit receives *signals*, not frames. Supporting artefacts: capture dir `/spdstorage/CAN/`
(`.CAN`, `.log`, `.tracks`), mirror config `/spd/config/CarModel.xml`, box OTA
(`ACTION_CANBOX_UPGRADE_SEND/RECV`, `CanBoxUpgradeManage`), and Settings.System keys
`SETTING_CANBOX_VERSION` (empty → no box fitted), `_DEBUG=0`, `_LOG=0`, `_DOOR_REVERSE`,
`_TRAJECTORY_REVERSE`, `_UPDOWN_*_REVERSE`, `SETTING_CARINFO_SETTING_ENABLE=0`.

A targeted second sweep for harness/pinout documentation (`canh|canl|can_h|can_l|pinout|
"pin definition"|"wire diagram"|harness|flight|j1|"can termination"|"500k"|协议盒|接线|线序|can接口`)
found **no pinout data anywhere in the ROM** — every hit was substring noise (`scan_h…`, `accessibility_h…`,
`currentl…`, PNG/dex bytes). The box and its harness are an accessory; the ROM documents no wiring.

## Layer 4 — the MCU: real, but it is not a CAN interface (STRONGLY INDICATED)

MCU path: `/spd/bin/SpdHalServer` (service `spdhal_service`, seclabel `u:r:SpdHalServer:s0`) +
`libSpdPlatform.so`/`libSystemComm.so` + fork classes `android.spd.ISpdHalService`,
`com.spd.SpdSystemManager`, `com/spd/system/jni/SystemCommunication`,
`TRANSACTION_SendDataToMcu`, `getMcuVersion`/`setMcuVersion`. Version
`SETTING_MCU_VERSION=V0.23.3  G14726`; properties `spd.mcu.power.on.type=p1`,
`spd.mcu.power.voltage=121`. Its functions are power/ACC (`zj.zsender.acc.state=1`, `acc_state=1`,
`SPD_ACC_OFF_TIME`), reverse trigger (`SETTING_CARINFO_CAR_REVERSE_TYPE`, `REVERSE_PARA_*`), battery
(`SETTING_CURRENT_VOLTAGE=121` = 12.1 V ×10, `SETTING_LOW_VOL`) and resistor-ladder steering-wheel
inputs (`SWC_VOLTAGE_{1,2}_{1..15}`, `AD_VOLTAGE_*`, `KEY_SWC_STUDY_*`, `gpio-keys` input device
`vid:pid=0001:0001`). `CarInfoService` itself separates the two sources (`accStatusCan` vs
`accStatusMcu`, `CONNECTED_SPD_SERVICE`, `CONNECTED_MCU_UART_MAX`, `MCU_UART_INIT`) — the CAN side is
always the box, never the MCU.

Useful side result for you: **the MCU already gives you a good 12 V rail reading with no hardware at
all** (`SETTING_CURRENT_VOLTAGE`, watchable with a `ContentObserver`), and its ADC input banks are the
natural place for physical gear/4WD switches if a signal never appears on the bus.

## Layer 5 — what an unprivileged app may open (this decides the design)

* `/dev/ttyHS0` → label `hci_attach_dev`, `bluetooth:net_bt 0660`. **No label and no `allow` rule for
  `/dev/ttyHS1…3`** → a normal app cannot open them (DAC before SELinux even matters).
* `/dev/ttyS*` → `serial_device`; `/dev/ttyUSB*`, `/dev/ttyACM*` → `usb_serial_device`; **no
  appdomain rule** for either → apps cannot open kernel serial nodes.
* USB host goes through `UsbManager`/usbfs (`/dev/bus/usb/…`) and **works for our launcher on this
  unit**, proven by the capture (`usbfs: USBDEVFS_CONTROL failed cmd SerialInputOutp …`, and
  `START … USB_DEVICE_ATTACHED … cmp=com.openlauncher.app/.MainActivity`).
* Vendor serial is reserved to its own domains: `allow system_app SpdHalServer (binder…)`,
  `allow SpdHalServer spdhal_service (service_manager (find))`,
  `allow SpdHalServer device|serial_device|virtual_device (chr_file…)`.
* **FALSE POSITIVES, labelled:** `hal_can_socketcan` + `hal_can_bus`/`hal_can_controller`
  attribute sets in `vendor_sepolicy.cil` (L224–227, L498) are QSSI policy stubs — no such binary in
  the capture, no `init.svc` entry; `automotive.evs/vehicle/audiocontrol` appear only in stock
  `compatibility_matrix.*.xml`; `name_eng="Sgautomotive"` in `CarModel.xml` is a car make; the raw
  dex greps' `can_frame/can_id/can0` hits were compressed-stream / pinyin-table / PNG bytes.

## Layer 6 — USB topology: you have spare ports (CONFIRMED)

```
usb1/usb2 = xHCI root hubs (1 external port each)
  usb 1-1      1a40:0101 "USB 2.0 Hub"   -> hub 1-1:1.0: 4 ports detected
    usb 1-1.2  1a86:7523 "USB Serial"    = OpenLauncher's TPMS receiver (num_connects=15)
```

The launcher's own `UsbProfileGroupSettingsManager` record holds the ids from
`app\src\main\res\xml\usb_device_filter.xml`: FTDI `0x0403:0x6001`/`0x6015`, Qinheng
`0x1A86:0x7523`/`0x5523`, Silicon Labs `0x10C4:0xEA60` — **FTDI, CH34x/CH9102 and CP210x bridges have
already been driven successfully by an unprivileged app on this unit.** Also present: `com.ms.ms2160`
"USB Display / usb extscreen" (`0x534D:0x6021`). **The board carries a 4-port USB-2 hub and only one
port is used** → a USB-CAN module costs you nothing.

---

## Spare pins in the tail loom: identify before you trust them

The unit has **no CAN transceiver and no CAN controller**, so those pins cannot be a CAN port the
Android side can read. Three possibilities, in order of likelihood:

1. **Vendor CANBOX accessory header** — expects UART (`ttyHS1`/`ttyHS3`, SoC-level logic) + supply
   for an external protocol box. The dex's live port candidates line up exactly with the two free
   SEs (SE0, SE5).
2. **Accessory supply / trigger pins** — switched +12 V, ACC, illumination, reverse trigger, GND
   (the same family as `SETTING_CURRENT_VOLTAGE`, `REVERSE_PARA_*`).
3. **A routed vehicle-CAN pair** (best case for a tidy install, unproven).

Do this with a multimeter, ignition ON then OFF (do not apply any signal yet):

| Test | Reading if the pin pair **is** the car's CAN | Reading if it is the vendor box UART / a supply pin |
|---|---|---|
| Resistance H↔L, power off, car asleep | **≈60 Ω** (two 120 Ω terminations: engine ECU + instrument cluster) | open / unrelated to the bus |
| Continuity from those pins to **OBD-II pin 6 (CAN-H)** and **pin 14 (CAN-L)** | beeps on both → the vehicle bus is already in your loom | no continuity |
| DC voltage, ignition ON | CAN-H ≈ 2.5–2.75 V, CAN-L ≈ 1.25–1.5 V, ≈2 V between them | 0 / 3.3 / 5 / 12 V steady, or a logic-level idle-high UART |
| Scope / USB-TTL (only after you know it is a UART) | digital 500 kbit/s bit cells | 115200-ish ASCII bursts (vendor box protocol) |

Safety: **do not** connect a CAN pair to the head unit's own pins, and **do not** inject 5 V or CAN
levels into the QUP pins. Whatever the pins turn out to be, use them (if at all) only on the *car*
side of your interface module, not on the head-unit side.

---

## Jimny JB74 bus facts — **third-party reports, unverified by us**

> **Status of this section, stated bluntly.** Everything below was reported by *other owners* on
> bigjimny.com ("ECU diagnostic CAN addresses", captures 14 Nov – 5 Dec 2026) using scan tools
> (SZ Viewer, Launch X431, RealDash) with a PCAN-View trace, on **one** RHD UK-market 2021 JB74.
> It is **not** our data, it was **not** captured with this head unit, and it says **nothing** about
> what this head unit can or cannot do — the unit has no Suzuki support and no CAN support at all.
> The wiki itself labels rows *confirmed* / *inferred* / *matches SZ Viewer*, and most of the
> interesting values are *inferred* even by its own author. Treat the whole table as **a starting
> hypothesis list that shortens our own capture work**, not as a specification.
>
> One technical nuance worth keeping: most of the page was gathered **at the OBD socket**, where the
> central gateway only exposes diagnostic traffic. The *broadcast* rows were gathered by a PCAN tap
> at a module connector behind the gateway (EPS / steering-angle sensor), so they are not "OBD
> readings" — but they are still somebody else's car, somebody else's tool.
>
> Project rule applies: **do not invent hardware protocols.** No decoder may ship for an ID that we
> have not seen in **our own** capture on **our own** car. The IDs below are allowed to inform *what
> to look for* while capturing.

Source: `https://www.bigjimny.com/mediawiki/index.php/ECU_diagnostic_CAN_addresses`

Topology (reported, and consistent with how central-gateway cars are built): the gateway separates
the **diagnostic line** (OBD socket only — it carries nothing until a tool plugs in) from the
**vehicle bus** (red/white pair, every module, terminated at both ends: engine ECU and instrument
cluster). **At the OBD socket you only see diagnostic traffic; the everyday broadcasts only exist on
the vehicle bus.** If that is true of our car too, then the "wire it in directly" plan is the only way
to get passive data at all — which must be re-checked on our car with the interface module in
listen-only mode before anything else is concluded. Reported tap guidance, repeated here as a
*claim to test*, not a fact:

* **Tap point:** the **EPS (power steering) controller connector under the steering column** — the
  wiki calls it the easiest place; the steering-angle-sensor connector under the wheel is equivalent.
  Suzuki colours: **red = CAN-H, white = CAN-L**. Push leads into the back of the connector rather
  than cutting wires.
* **Use listen-only mode** so the interface never acknowledges or sends frames on a live bus.
* **The bus is already terminated — do not add a third 120 Ω.**
* 500 kbit/s, 11-bit IDs.

### Passive broadcasts other owners reported on the vehicle bus (all unverified on our car)

| ID | Rate | Decode | Confidence |
|---|---|---|---|
| `0x119` | 10 ms | steering wheel angle, `(b2*256 + b3 − 32768)/10` °; b1 rolling counter | confirmed |
| `0x124` | 10 ms | **engine RPM** `(b1*256 + b2)/4`; same value in `0x13F` (20 ms) | inferred |
| `0x1B8` | 12 ms | four wheel speeds, 4 × 16-bit words / 32 km/h (order likely FR, FL, RR, RL) | inferred |
| `0x314` | 100 ms | **vehicle speed** `(b1*256 + b2)/128` km/h (matches TPMS block bytes 82–83) | confirmed |
| `0x318` | 100 ms | b0 bit2 = brake pressed; `01` parked / `02` in gear / `01` during gear change → bits 0–1 probably clutch/neutral | inferred |
| `0x3B2` | 100 ms | **4WD state**: b0 bits5–4 `01`=2H, `10`=4H, `11`=4L; bit7 while actuator works; bit2 ≈ front drive engaged; b1 bit6 in 4L | inferred (matches tell-tale) |
| `0x2A2,0x3A0,0x3A1,0x3AA,0x3AC` | 48–100 ms | change only in 4L (low-range reaction; ESP-off tell-tale is driven by one of these) | inferred |
| `0x3A0,0x3A1,0x3AB` | — | **reverse** (`0x3A1` b1 `40` + `0x3AB` `04/01`) and hill-descent switch (`0x3A0` b4 `40→42`, bit0 armed) | inferred |
| `0x3A0,0x3A1,0x114` | — | traction-control / hill-descent braking active | confirmed |
| `0x3B8` | 100 ms | cluster lamps: b0 bit2 main beam; b7 `FF` lights off / `E5` on (dimming) | inferred |
| `0x3BA` | 100 ms | tyre-pressure setting Comfort/Loaded request (`03` Loaded, `01` Comfort) | inferred |
| `0x3C1` | 100 ms | stalk positions (side lamps, headlamps, auto, …) | inferred |
| `0x3D0` (and `0x3D4`) | 100 ms | lamp/flasher states (indicators, hazards) | inferred |

Not on CAN at all: horn, front wiper switch, hazard switch.

### Diagnostic services (require **transmitting** ISO-TP — not receive-only)

| Module | Req / reply | Style | What you get |
|---|---|---|---|
| ECM | `0x7E0`/`0x7E8` | KWP | `21 00` 208-byte live block: **RPM** (b37–38/4), **coolant = b44 − 40 °C**, intake air, MAP, **battery voltage = (b99*256+b100)/1000 V**, **fuel level = b101/2.55 %** (not available as a standard PID), battery temp, throttle, trims; standard OBD `01` PIDs incl. 05 coolant, 0C RPM, 0D speed, 42 voltage |
| ABS/ESP | `0x261`/`0x661` | KWP | `21 00` 50-byte block: 4 wheel speeds, longitudinal/lateral G, yaw, steering angle (confirmed), **battery voltage = b14 × 20/255 V**, master-cylinder pressure, and flags incl. **reverse = b41 bit6 (confirmed)**, hill-hold, hill-descent, traction |
| TPMS controller | `0x798`/`0x7A8` | KWP | `21 00` 100-byte block: module voltage + four 10-byte sensor records (ID, position, temperature, **pressure byte+6 → bar = raw × 0.01372**, accel, battery). Needs flow control `ATFCSH798`/`ATFCSD300000` on ELM327 clones |
| 4WD shift controller | `0x772`/`0x782` | UDS | `22 10 00`: **battery = b3/10 V**, vehicle speed, **b24 bit-decoded transfer state/VSVs** (4WD switch, 4WD-L switch, vacuum switch, VSV1 unlock, VSV2 lock — matches the Suzuki timing chart), **b28 4WD indicator / hubs-not-confirmed** |
| BCM | `0x271`/`0x671` | KWP | `21 08` 100-byte block: **outside temp = b2 − 40 °C** (no standard PID), **battery = b3 × 0.078 V**, speed, RPM, unmapped switch bytes |
| Cluster | `0x274`/`0x674` | KWP | IDs; output tests (sweep) — do not send |
| EPS | `0x263`/`0x663` | KWP | torque/current/speed, steering centre offset |
| SRS | `0x793`/`0x7A3` | UDS | — (do not touch) |
| Combination switch | `0x79A`/`0x7AA` | KWP | stalk |
| E-call | `0x799`/`0x7A9` | UDS | own separate bus line |
| Central gateway | `0x751`/`0x761` | UDS | gateway |

**Reported safety line (from other owners' traces — obey it regardless of who measured it):** the ABS
module's `30 …` input/output-control commands **actuate the brake valves and pump** (pressurise /
depressurise / ESP on-off tests are documented), and the cluster has a `30 01 07 …` rev-sweep test.
Our code must implement **read services only** (`1A`, `18`, `19`, `21`, `22`, `3E` tester-present) and
never emit `30` or any writing/control service. It is also reported that a manual-gearbox JB74 has
**no automatic transmission ECU** (`0x7E1` unanswered) and that its only transmission controller is
the 4WD shift controller — which we would confirm ourselves by probing.

### Feasibility of your target signals — **what is merely *reported* to be reachable, not verified here**

No column below means "this head unit can do it" (it cannot — no CAN, no Suzuki support) and no ✔ means
we measured it. Read "reported" as "another owner saw something like this on their car with their
tool". The only column that reflects our own evidence is the last one.

| Target | Passive frames (third-party report) | Diagnostic read (third-party report) | Our own evidence today | Zero-hardware today (our unit) |
|---|---|---|---|---|
| vehicle speed | reported `0x314` | reported ECM | **none** | GPS only (existing Speedometer card) |
| engine RPM | reported `0x124`/`0x13F` | reported ECM | **none** | no |
| coolant temp | not reported as broadcast | reported ECM | **none** | no |
| battery voltage | not reported as broadcast | reported ABS/4WD/BCM/ECM | **none** | ✔ **MCU `SETTING_CURRENT_VOLTAGE` = 121 (12.1 V) — CONFIRMED on our unit** |
| TPMS pressures | not reported (only Comfort/Loaded *request* `0x3BA`) | reported TPMS controller | **none** | ✔ existing USB TPMS receiver (its own sensors, not the car's) |
| 4WD state 2H/4H/4L | reported `0x3B2` (author marks it *inferred*) | reported 4WD controller | **none** | no |
| gearbox — AT | n/a | reported on AT cars only | **none** | no |
| gearbox — MT | partial flags reported (`0x318`, `0x3A0`, `0x3A1`, `0x3AB`; ABS block reverse bit) | reported reverse flag | **none** | MCU ADC inputs could take physical switches |
| steering angle | reported `0x119` | reported ABS | **none** | no |
| wheel speeds / G / yaw | reported `0x1B8` | reported ABS | **none** | no |

Design consequence, expressed only in terms we can stand behind: **the shape of the feature** is
passive-by-default, because passive listening needs no TX and is the safe way onto a live bus; and
anything requiring read requests (coolant, in-car battery voltage, TPMS pressures *if they are on the
bus at all*) must be an explicit opt-in with a read-only service allowlist enforced in code. Which
values actually exist on **our** JB74 is a measurement we have not made yet. Battery voltage, by
contrast, is a CONFIRMED freebie from this unit's own MCU.

---

## Hardware options, ranked for your constraints (wired-in, no OBD dongle, don't burn a USB port)

| # | Option | USB port used | Extra privileges | Gets | Verdict |
|---|---|---|---|---|---|
| **A** | **ESP32 + SN65HVD230/TJA1050 CAN bridge**, powered from switched +12 V, on the vehicle bus, delivering frames to the launcher **over the unit's Wi-Fi hotspot** (UDP/TCP line protocol; the launcher already ships a hotspot PWA/web-server pattern) | **none** | none | whatever the bus actually carries — content unknown until we capture it ourselves | **Recommended.** No USB, no signing, no ROM change, and the bridge sits in a sealed pod behind the dash. Wire it in at a tap point you have verified on your own car (others report the EPS connector under the steering column, red = CAN-H, white = CAN-L). Watch for: Wi-Fi latency/jitter (fine at 1 Hz gauges), ESP32 firmware keepalive, and using the bridge's listen-only mode unless you deliberately enable reads |
| **B** | **USB-CAN module** (CDC-ACM, or CH340/CP210x-class) on the internal hub, wired to the same vehicle-bus tap | 1 of **3 free** hub ports | none | same, straight into the launcher's existing `usb-serial-for-android` stack | Strongest software fit (it is literally the TPMS code path). Choose one that supports **listen-only / silent** mode. Only drawback: a hub port |
| **C** | ESP32 bridge on **BLE** instead of Wi-Fi | none | BLUETOOTH_CONNECT permission (new addition, must be deliberate) | same | Only if the hotspot is inconvenient; BLE 2 Mbit/s PHY is fine for frames but adds pairing-state complexity |
| **D** | Vendor SPD CANBOX | none | none | pre-digested signals | **Dead for the Jimny**: no Suzuki entry in `CarModel.xml`, protocol proprietary, and the box's serial side needs UART access an app cannot open |
| **E** | Platform-signed (uid 1000) build reading `/dev/ttyHS1`/`ttyHS3` directly | none | leaked-key bench build, never shippable | whatever the box header carries | Bench curiosity only; the SE is UART, so you still need a CAN controller on the other end |
| **F** | Rebuild `boot_a.img` with `CONFIG_CAN` + add a CAN controller node | none | flashing a bricked-unit risk | — | **Rejected**: no CAN controller silicon on the board (DTB proves it) |
| **G** | OBD/ELM327 (BLE or USB) | optional | none | RPM/speed/coolant/voltage | Explicitly **not wanted** by you, and it also can't reach TPMS/4WD/gear. Kept here only as the fallback if the direct tap misbehaves |

Note: if the bench test shows the tail loom's spare pair *is* the vehicle bus (continuity to OBD pins
6/14), then the run is already in place and options A/B become a 10-minute job at the head-unit end.

---

## Bench checklist (next time the unit/loom is out)

1. Identify the tail-loom connector and any pin labels; photograph it (never guess from colour alone).
2. The four-probe table in §Spare pins: 60 Ω test, OBD pin 6/14 continuity, ignition-on voltages.
3. With the interface module fitted: `lsof -p $(pidof com.spd.carinfo)` / `ls -l /proc/…/fd` to see
   whether the vendor ever opens `ttyHS1`/`ttyHS3`/`ttyACM0`.
4. Try binding `Intent("com.spd.carinfo.service")` from a scratch app → first real verdict on the
   exported vendor service's binder reachability from a third-party app.
5. `adb shell ls -l /dev/ttyHS* /dev/ttyACM* /dev/bus/usb/001`, `cat /proc/devices`, `ip link`,
   `ls /sys/class/net` → live confirmation of the negatives.
6. Confirm the internal hub's free ports physically (plug the USB-CAN into the second rear USB and
   check `dumpsys usb` shows it on `1-1.x` while TPMS stays on `1-1.2`).

## OpenLauncher implementation plan (receive-first, mirrors the proven TPMS layering)

Mirrors `app\src\main\java\com\openlauncher\app\tpms\` exactly; the CAN feature is a sibling package,
not a rewrite.

1. **Transports (one interface, two implementations)** — `canbus\CanSource.kt` interface;
   `CanUsbSource.kt` (modelled on `TpmsUsbSource.kt`: `UsbSerialProber`,
   `res\xml\usb_device_filter.xml` entries for the chosen module, `SerialInputOutputManager`, never
   writes unless the diagnostic switch is on) and `CanWifiSource.kt` (bridge over the hotspot).
   Logcat tag `CanBus` for every attempt, like `TpmsUsb`/`PipFreeform`.
2. **Pure, framework-free, JVM-tested** — `CanFrameDecoder.kt` (adapter framing →
   `(id: Int, dlc: Int, data: ByteArray)`; resync, bad checksum, partial frame),
   **`SignalDb.kt` which starts EMPTY** (each row carries: ID, byte/bit positions, scale, offset,
   source = our capture file + date, and a `confirmed`/`inferred` flag; a row may only be marked
   `confirmed` when we saw it change in our own log while provoking the condition. Third-party forum
   IDs may be pre-seeded only as `inferred`, rendered in the UI as *not calibrated* — never as a live
   value), `CanModels.kt` (`VehicleSnapshot`, `VehicleConnection`, staleness),
   `IsTpEncoder.kt` (read-only KWP/UDS: `1A/18/19/21/22/3E` only, multi-frame reassembly + flow
   control) with a **service denylist** asserting `30`, `06`, `2E`, `31`, `34…38` can never be
   emitted. Tests: `CanFrameDecoderTest.kt`, `SignalDbTest.kt`, `IsTpReadOnlyGuardTest.kt`,
   `CanSnapshotStalenessTest.kt` next to the TPMS tests.
3. **State + policy** — `canbus\CanRepository.kt` singleton, `StateFlow<VehicleSnapshot>`,
   `configure(hasCard, autoConnect)` like `TpmsRepository.configure(...)`; DataStore keys
   `canbus_source` (`off`/`usb`/`wifi`), `canbus_auto_connect`, `canbus_diagnostic_polling`
   (**default off**), `canbus_bridge_host`, `canbus_show_4wd`, `canbus_show_gear`,
   `canbus_speed_source` (`bus` preferred over GPS).
4. **ViewModel** — beside the TPMS block in `viewmodel\LauncherViewModel.kt`: `vehicleSnapshot`,
   `requestCanConnect()`, `onUsbDeviceAttached()` fan-out, and arming only while a CAN card exists on
   some page (the same rule that arms TPMS auto-connect and the phone web server).
5. **Card** — new grid type `"VEHICLE"` registered in `ui\screen\HomeScreen.kt` (`WidgetTypeInfo`,
   render `when`, label map) + `data\SettingsRepository.kt` legacy visibility key + `data\GridLayout.kt`
   default placement; tiles reuse the TPMS tile + link-glyph language (green/amber/red/grey, tiles dim
   to alpha 0.35 when the link is down), with speed+RPM big-number pair, coolant bar, voltage, 4WD
   2H/4H/4L pill, gear/reverse chip. **Any tile whose `SignalDb` row is not `confirmed` renders the
   launcher's usual `—`** rather than a borrowed number — an unverified mapping must never look like a
   live reading, and a wrong speed/RPM/4WD value on a moving car is a safety problem, not a cosmetic one.
6. **Reuse existing surfaces** — `tpms\TpmsWebServer.kt` gains `/vehicle.json` + a dashboard section
   (same CSP/asset rules, `no-store`); `data\DeviceInfoCollector.kt` gains a guarded CAN-presence
   section (`NetworkInterface.getNetworkInterfaces()` for `can*`, the vendor `SETTING_CANBOX_VERSION`,
   `SETTING_CURRENT_VOLTAGE`, `acc_state`), every field in its own `try/catch`.
7. **minSdk 21 / old-head-unit rules** — no Car API, no `Settings.Car`, all USB paths behind
   `hasSystemFeature(FEATURE_USB_HOST)`, vendor-channel path degrades silently when `com.spd.carinfo`
   is absent, no new permissions unless a deliberate decision is recorded (BLE would need
   `BLUETOOTH_CONNECT`; the Wi-Fi bridge needs none).
8. **Verification honesty** — JVM tests cover framing, signal math, staleness, the read-only guard and
   the JSON contract; the AVD (no USB host, no vehicle bus) proves only disabled/no-device paths,
   layout, web routes and fallbacks. **Real verdicts (500 kbit/s timing, listen-only behaviour on a
   live bus, JB74 IDs on *our* car) need the bench/road** — say so in the PR, as with the TPMS USB
   transport.

## Open questions

1. What are those tail-loom pins, really? (the four-probe table settles it — this is the single
   unknown blocking the cleanest install)
2. Which interface module to buy: CDC-ACM vs CH340/CP210x USB-CAN, or ESP32+transceiver build. Decide
   by measuring real traffic at 500 kbit/s with the module in listen-only mode.
3. **Capture before decode (step 1, not step 2).** Log raw frames on **our** JB74 in listen-only mode
   while provoking each condition (idle, moving, 2H→4H→4L→2H, reverse, brake, lights, wipers), then
   build `SignalDb` from that log. Other owners' IDs (including the whole §"third-party reports"
   section) are only allowed to tell us *where to look*, and several of them are marked *inferred* by
   their own author. Expect our car to differ: model year, market, AT vs MT, TPMS fitment.
4. Whether diagnostic polling is worth the TX risk for coolant + battery + TPMS, or whether coolant
   stays unavailable and battery comes from the MCU.
5. Whether a Jimny-capable protocol box exists from any SPD box vendor (the ROM's DB says no).

## Reproducing this analysis

Node-only tooling (no python/dtc/jadx/binwalk on this workstation) in
`%LOCALAPPDATA%\Temp\opencode\can-forensics\`: `bootimg.js` (boot image + IKCONFIG), `fdt-split.js` /
`fdt2txt.js` / `dtbshow.js` / `secheck.js` / `genibus.js` (DTB/DTBO, GENI SE status, pinctrl→GPIO),
`zipscan.js` + `zipscan2.js` (inflate-then-search over every APK/jar entry — the authoritative sweep;
`zipscan2.js` targets harness/pinout strings), `dexstrings.js` (DEX string-ids only), `dexclass.js` +
`dexdump.exe` (class/method/field signatures), `axml.js` + `aapt2 dump xmltree` (binary manifests),
`carmodel.js` / `carmodel-eng.js` (the Canbox→Make→Model DB, encoding-safe). PowerShell `>`
redirection writes **UTF-16LE** — a silent source of earlier zero-hit greps; `dexclass.js` now strips
NULs. `reference\unit-20261118\` is read-only and must never be committed; its `keys\` folder holds
bench-only signing keys.

External source used **only** as third-party background about the car (never as evidence about the
head unit, and never as a specification): bigjimny.com *"Suzuki Jimny JB74 — CAN bus devices and the
commands they answer"*, captures dated 14 Nov – 5 Dec 2026 on a single 2021 RHD UK JB74, gathered by
other owners with scan tools. Its own author labels several rows *inferred*. Nothing in this project
may depend on it: the NAV9PRO has **no Suzuki support** (CONFIRMED: no Suzuki entry among the 128
makes / 1226 models) and **no CAN support**, and OpenLauncher has no CAN feature at all.
