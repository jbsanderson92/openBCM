# openBCM — Saab 9-3 (2003–2006 / 9440) Body Control Module Protocol & Emulation Specification

> [!CAUTION]
> **Disclaimer:** This software is provided "as is", without warranty of any kind. I am not responsible for any damage, data loss, or other consequences resulting from your use of this project. Use at your own risk.

## Support

If you find this project useful and want to fuel more 3AM builds, consider [buying me a coffee / donating via PayPal](https://www.paypal.com/donate/?business=KK8LANY5RT7ZC&no_recurring=0&item_name=to+support+more+3AM+projects&currency_code=USD).

---

A hardware-agnostic, clean-room technical specification for understanding, monitoring, or replicating the **BCM (Body Control Module)** on a 2003–2006 Saab 9-3 (9440 / Trionic 8).

All CAN IDs, DLCs, and firmware offsets below are verified directly from GlobalTIS **`01_MOD5162_12779988AA.gbf`** (MY06 US latest revision, `MC9S12` HCS-12).

---

## 1. Bus Architecture & Node Identity

The BCM is an **I-Bus-only** module (33.333 kbps Single-Wire CAN). It acts as the primary cabin/exterior lighting controller, door-ajar and chime coordinator, and master vehicle clock.

| Parameter | Value |
| :--- | :--- |
| **Physical Bus** | I-Bus (33.333 kbps SWCAN, 11-bit standard IDs) |
| **VNMF Node ID** | `0x02` (`0x622` heartbeat) |
| **Security Response ID** | `0x041` (answers CIM challenge `0x040`) |
| **GMLAN Diag Request (RX)** | `0x242` (ISO 15765-2 / ISO-TP) |
| **GMLAN Diag Response (TX)** | `0x642` (USDT) / `0x542` (UUDT DTC stream) |
| **Functional Diag (RX)** | `0x101` (`0x28` DisableNormalComm, `0x3E` TesterPresent, `0x20` ReturnToNormal) |

---

## 2. Complete BCM Transmit (TX) Matrix — 15 Frames

Extracted from the BCM MSCAN TX descriptor table (`0x0FA120`–`0x0FA14C` in `12779988 AA`):

| CAN ID | DLC | Rate / Trigger | Role |
| :--- | :---: | :--- | :--- |
| **`0x041`** | 8 | On `0x040` RX | **Immobilizer / Marriage Security Response** |
| **`0x100`** | 0 | On Wake-Up | **SWCAN High-Voltage Wake-Up (`HVWU`)** |
| **`0x210`** | 8 | Event / Periodic | **Body & Comfort Controls** (locks, windows, interior state) |
| **`0x211`** | 4 | Event / Periodic | **Body Switch & Input Status** |
| **`0x300`** | 2 | 200 ms / Event | **Exterior Lighting Status** (low/high beam, fogs, parking) |
| **`0x445`** | 4 | Periodic / Event | **Body / Security / Lighting Auxiliary Status** |
| **`0x490`** | 2 | Event / Periodic | **Door Ajar & Audible Chime Requests** |
| **`0x520`** | 6 | 1000 ms | **Master Vehicle Clock & Date** |
| **`0x532`** | 3 | Periodic | **Accessory & Body Subsystem Status** |
| **`0x542`** | 8 | On `0xA9` Diag | **GMLAN UUDT DTC Stream** |
| **`0x571`** | 1 | Event | **Short Body Status Flag** |
| **`0x622`** | 8 | 3000 ms (Awake) | **VNMF Network Management Heartbeat (Node `0x02`)** |
| **`0x642`** | 8 | On `0x242` Diag | **GMLAN USDT Diagnostic Response** |
| **`0x680`** | 8 | Periodic | **BCM System / Power Mode Broadcast** |
| **`0x742`** | 8 | On Diag / Cal | **Extended Calibration / Engineering TX** |

---

## 3. Exact TX Byte & Bit Definitions

### `0x041` — Security / Marriage Response (DLC `8`)
* **Trigger:** Must be transmitted within ~50 ms of receiving CIM's `0x040` challenge on I-Bus.
* **Payload:** 8-byte vehicle-specific marriage response tied to the car's CIM security code.
* **Emulation Rule:** Log one key-on cycle from the stock BCM before removal and replay the captured 8-byte `0x041` payload whenever `0x040` arrives.

### `0x300` — Exterior Lighting Status (DLC `2`)
Broadcasts active exterior lighting states to MIU (dash telltales), ICM2, and REC.

| Byte | Bit(s) | Mask | Function |
| :---: | :---: | :---: | :--- |
| **Byte 0** | Bit 0 | `0x01` | Parking / Side Marker Lights ON |
| **Byte 0** | Bit 1 | `0x02` | Low Beam Headlights ON |
| **Byte 0** | Bit 2 | `0x04` | **High Beam Headlights ON** (triggers blue MIU telltale) |
| **Byte 0** | Bit 3 | `0x08` | **Front Fog Lights ON** (triggers green MIU telltale) |
| **Byte 0** | Bit 4 | `0x10` | **Rear Fog Light ON** (triggers amber MIU telltale) |
| **Byte 0** | Bits 5–7 | `0xE0` | Daytime Running Lights (DRL) / Auto-light flags |
| **Byte 1** | Bits 0–7 | `0xFF` | Lamp-out / bulb-check fault flags & auxiliary lighting state |

### `0x490` — Door Ajar & Audible Chime Requests (DLC `2`)
Drives the MIU door-open warning and ICM2/SID audible chime generator.

| Byte | Bit(s) | Mask | Function |
| :---: | :---: | :---: | :--- |
| **Byte 0** | Bit 0 | `0x01` | Driver Door Open |
| **Byte 0** | Bit 1 | `0x02` | Passenger Door Open |
| **Byte 0** | Bit 2 | `0x04` | Rear Left Door Open |
| **Byte 0** | Bit 3 | `0x08` | Rear Right Door Open |
| **Byte 0** | Bit 4 | `0x10` | Trunk / Boot Lid Open |
| **Byte 0** | Bit 5 | `0x20` | Hood / Bonnet Open (if equipped with alarm switch) |
| **Byte 0** | Bits 6–7 | `0xC0` | Interior dome light / courtesy state |
| **Byte 1** | Bits 0–7 | `0xFF` | Chime request flags (key-in-ignition, lights-left-on, seatbelt reminder) |

### `0x520` — Master Vehicle Clock & Date (DLC `6`)
Provides synchronized time to ICM2, SID, and MIU.

| Byte | Range | Function |
| :---: | :---: | :--- |
| **Byte 0** | `0x00`–`0x63` | Year offset (e.g., `2000 + b0`) |
| **Byte 1** | `0x01`–`0x0C` | Month (`1`–`12`) |
| **Byte 2** | `0x01`–`0x1F` | Day of Month (`1`–`31`) |
| **Byte 3** | `0x00`–`0x17` | Hour (`0`–`23`, 24-hour format) |
| **Byte 4** | `0x00`–`0x3B` | Minute (`0`–`59`) |
| **Byte 5** | `0x00`–`0x3B` | Second (`0`–`59`) |

### `0x622` — VNMF Heartbeat (DLC `8`)
* **Rate:** Every **3000 ms** while `0x060` indicates the bus is awake.
* **Payload:** `00 00 00 00 00 00 00 00` (standard awake node keep-alive).
* **Sleep Rule:** Stop transmitting immediately when `0x060` drops to `00 00` (or disappears for > 5 seconds) so I-Bus can enter sleep mode without battery drain.

### `0x642` / `0x542` — GMLAN Diagnostics (DLC `8`)
* **On `0x242` → `0xA9` (ReadDiagnosticInformation):** Reply on `0x542` with `81 00 00 00 7E` (end-of-list, 0 DTCs).
* **On `0x242` → `0x1A` (ReadDataByIdentifier):** Reply on `0x642` via ISO-TP with the BCM part number (`12779988` for MY06).
* **On `0x101` → `0x28` (DisableNormalComm):** Mute all periodic TX frames (`0x300`, `0x490`, `0x520`, `0x622`, etc.) until `0x101` → `0x20` (ReturnToNormal) or a 5-second timeout.

---

## 4. Complete BCM Receive (RX) Matrix — 31 Frames

Extracted from the BCM MSCAN RX descriptor table (`0x0FA246`–`0x0FA283` in `12779988 AA`):

| Category | CAN IDs | Purpose |
| :--- | :--- | :--- |
| **Power & Security** | `0x040`, `0x060`, `0x090`, `0x320` | CIM security challenge (`0x040`), ignition/sleep state (`0x060`), key status (`0x320`) |
| **Powertrain (Bridged)** | `0x108`, `0x170`, `0x183` | RPM/speed/coolant (`0x108` — used for auto-locking & DRLs), boost/load (`0x170`) |
| **Stalks, Doors & Lighting** | `0x290`, `0x310`, `0x370`, `0x460` | CIM turn/wiper stalks (`0x290`), ICM2 settings (`0x310`), REC fuel/rear body (`0x370`), ICM2 dimmer & Night Panel (`0x460`) |
| **Diagnostics & NM** | `0x100`, `0x101`, `0x242`, `0x670`, `0x690`, `0x700`, `0x740` | HVWU (`0x100`), functional diag (`0x101`), physical diag (`0x242`), network management |
| **Auxiliary Body** | `0x200`, `0x220`, `0x230`, `0x330`, `0x340`, `0x350`, `0x380`, `0x390`, `0x400`, `0x440`, `0x450`, `0x470`, `0x500` | Door modules (DDM/PDM), climate (ACC), seat/roof/convertible modules |

---

## 5. Factory BCM Firmware Map (`12779988 AA`)

Verified from GlobalTIS **`01_MOD5162_12779988AA.gbf`** (MY06 US latest revision; supersedes `12773077 AA`):

* **MCU:** Freescale `MC9S12` (`HCS-12:BE:16:default`, Big-Endian, banked flash via `PPAGE`)
* **SPS Flash Driver:** `02_MOD2361_12798235_XA.gbf` (Type `0x0002`, loads to RAM `0x2000`, `1,792` bytes)
* **GBF TransferData Chunk Stride:** **`16` bytes (`0x10`)** (zero extra padding on all 9 blocks)

| Region | Address Range | Contents |
| :--- | :--- | :--- |
| **Blocks 0–4** | `0x0E0000`–`0x0F3FFF` | Banked application code (`5 × 16 KB`) |
| **Blocks 5–6** | `0x0F4000`–`0x0F8FFF` | Body/lighting logic & diagnostic handlers |
| **Block 7** | `0x0FA000`–`0x0FBBFF` | **MSCAN TX Table (`0x0FA120`)**, **TX DLCs (`0x0FA13E`)**, **Handler Function Pointers (`0x0FA16C`)**, **RX Table (`0x0FA246`)**, **RX DLCs (`0x0FA284`)** |
| **Block 8** | `0x0FC000`–`0x0FDEFF` | Core startup & relocated vector/checksum region |

### Key Handler Function Pointers (`0x0FA16C` — `[ADDR_HI][ADDR_LO][PPAGE][0x00]`)
* `0x8280` (`PPAGE 0x38`), `0x828A` (`PPAGE 0x38`), `0xA8BA` (`PPAGE 0x3C`), `0x9E4A` (`PPAGE 0x3A`) — disassemble these in Ghidra to inspect bit-level packing for any variant-specific flags in `0x210`, `0x211`, `0x445`, or `0x680`.

---

## 6. Clean-Room `openBCM` Reference Emulator (C99)

```c
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

// Replace with your car's recorded 0x041 response from a stock key-on log
static const uint8_t CAR_0x041_RESP[8] = { 0x01, 0x02, 0x00, 0x00, 0x00, 0x00, 0x00, 0x00 };

typedef struct {
    bool     bus_awake;
    bool     comm_muted;
    uint32_t last_060_ms;
    uint32_t last_vnmf_ms;
    uint32_t last_light_ms;
    uint32_t last_clock_ms;

    // Controlled outputs
    uint8_t  ext_lights_b0;   // 0x300 byte 0
    uint8_t  doors_b0;        // 0x490 byte 0
    uint8_t  chimes_b1;       // 0x490 byte 1
    uint8_t  clock[6];        // YY, MM, DD, HH, MM, SS
} openbcm_t;

// Hardware-agnostic CAN hooks
void ibus_tx(uint32_t id, const uint8_t *data, uint8_t dlc);
void ibus_sleep(bool enable);

void openbcm_on_rx(openbcm_t *b, uint32_t id, const uint8_t *d, uint8_t dlc, uint32_t now_ms) {
    if (id == 0x060 && dlc >= 2) {
        b->last_060_ms = now_ms;
        bool awake = (d[0] != 0x00);
        if (awake != b->bus_awake) {
            b->bus_awake = awake;
            ibus_sleep(!awake);
        }
    }
    else if (id == 0x040 && dlc >= 6 && b->bus_awake) {
        ibus_tx(0x041, CAR_0x041_RESP, 8);
    }
    else if (id == 0x101 && dlc >= 2) {
        if (d[1] == 0x28) b->comm_muted = true;   // DisableNormalComm
        if (d[1] == 0x20) b->comm_muted = false;  // ReturnToNormal
    }
    else if (id == 0x242 && dlc >= 2) {
        if (d[1] == 0xA9) {
            const uint8_t no_dtcs[5] = { 0x81, 0x00, 0x00, 0x00, 0x7E };
            ibus_tx(0x542, no_dtcs, 5);
        }
    }
}

void openbcm_tick(openbcm_t *b, uint32_t now_ms) {
    if (b->bus_awake && (now_ms - b->last_060_ms > 5000)) {
        b->bus_awake = false;
        ibus_sleep(true);
        return;
    }
    if (!b->bus_awake || b->comm_muted) return;

    // 1. Exterior Lights (0x300) every 200 ms
    if (now_ms - b->last_light_ms >= 200) {
        uint8_t f300[2] = { b->ext_lights_b0, 0x00 };
        ibus_tx(0x300, f300, 2);
        b->last_light_ms = now_ms;
    }

    // 2. Master Clock (0x520) every 1000 ms
    if (now_ms - b->last_clock_ms >= 1000) {
        ibus_tx(0x520, b->clock, 6);
        b->last_clock_ms = now_ms;
    }

    // 3. VNMF Heartbeat (0x622) every 3000 ms
    if (now_ms - b->last_vnmf_ms >= 3000) {
        const uint8_t vnmf[8] = { 0 };
        ibus_tx(0x622, vnmf, 8);
        b->last_vnmf_ms = now_ms;
    }
}