# Sega Master System / Game Gear for KriSTer (AMD Kria KV260)

KV260 port of **Sega Master System / Game Gear** (`sms`) built on the [`KriSTer-devel`](https://github.com/KriSTer-devel) FPGA framework.

## Verification Status

- **Category:** Console
- **Status:** **VERIFIED LIVE HDMI PASS**
- **Live HDMI Output:** 256x192 @ 59.92 Hz, AXI_ERR=0
- **Test Media:** Sega Master System cartridge ROM (.sms) *(no ROMs or BIOS files are included in this repository)*
- **PLL:** VCO `1000.000 MHz` (err `0.0035%`)

## Upstream Attribution

- **Upstream MiSTer Core:** [https://github.com/MiSTer-devel/SMS_MiSTer](https://github.com/MiSTer-devel/SMS_MiSTer)
- **Upstream Commit:** `bb77fbd8deca`

## Repository Layout

- `rtl/` — KV260-ported HDL sources (`pll.sv`, `emu_patched.sv`, `kv260_core_emu_adapter.sv`, and Vivado-patched upstream RTL)
- `kv260/` — Portable Vivado 2024.1 build Tcl (`build_sms_kv260.tcl`), clock-domain constraints (`core_async_clks.xdc`), drop-in core manifest (`sms.kvcore`), and `manifest.json`

## Building & Deploying

1. Clone the shared KriSTer base repositories alongside this core:
   ```bash
   git clone https://github.com/KriSTer-devel/Template_KriSTer.git
   git clone https://github.com/KriSTer-devel/Main_KriSTer.git
   git clone https://github.com/KriSTer-devel/SMS_KriSTer.git
   ```
2. Clone the upstream MiSTer core at commit `bb77fbd8deca`:
   ```bash
   git clone https://github.com/MiSTer-devel/SMS_MiSTer.git SMS_KriSTer/upstream
   git -C SMS_KriSTer/upstream checkout bb77fbd8deca
   ```
3. Run Vivado 2024.1 in batch mode:
   ```bash
   export KRISTER_TEMPLATE_DIR="$(pwd)/Template_KriSTer"
   export UPSTREAM_CORE_DIR="$(pwd)/SMS_KriSTer/upstream"
   vivado -mode batch -source SMS_KriSTer/kv260/build_sms_kv260.tcl
   ```
4. Deploy the generated `.bit.bin` and `kv260/sms.kvcore` using `Main_KriSTer` (`kv260-hps-daemon` / `kv260-menu`), providing your own legally obtained ROMs on `/media/fat/games`.

## License & Media Policy

This repository contains **source code only**. No copyrighted ROMs, BIOSes, bitstreams, or screenshots are distributed here. Upstream RTL retains its original open-source license from `https://github.com/MiSTer-devel/SMS_MiSTer`.
