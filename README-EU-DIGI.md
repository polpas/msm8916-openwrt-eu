# UZ801 EU/DIGI experimental build

Target: YiMing UZ801v3 (board yiming,uz801-v3), OpenWrt v25.12.5. Not official OpenWrt or DIGI firmware.

- Clean installation defaults: 192.168.40.1/28, DHCP .2-.14 (13 clients plus router), existing WAN firewall zone, APN internet (DIGI Portugal), roaming allowed, LTE-only, IPv4, automatic operator selection, PT Wi-Fi country where configured.
- The firmware dumper selects the native EU/EE/commerci MCFG if present, with Gen_3GPP fallback. EE is a European carrier test profile, NOT a DIGI Portugal MCFG. A device-local explicit MCFG_PATH or lowercase override can still override the selection. No Qualcomm binary is included in this overlay.
- The original RMTFS startup configuration is unchanged; no scripts erase or replace radio NV/EFS, send SIM PINs or automatically load/activate PDC configurations.
- Diagnostic command: uz801-modem-check. For additional QMI checks, first run ifdown modem and /etc/init.d/modemmanager stop, then uz801-modem-check --isolated. Restart ModemManager and ifup modem afterwards. Direct QMI queries are read-only.

## Build and verification

Run UZ801 EU DIGI Builder in GitHub Actions. The artifact includes a sysupgrade image, package manifest and SHA256SUMS-EU-DIGI.txt. This workflow pins the base OpenWrt release, but feeds can change over time. Do not install until compilation passes and the image is confirmed compatible using sysupgrade -T. Back up the current configuration and original device-specific radio partitions off-device before upgrading. Use a clean upgrade only after confirming the platform upgrade path and a recovery plan, because preserving the old overlay may retain previous settings. The modem firmware dumper may require an extra reboot on first boot.

A build success does not prove LTE connectivity. The earlier SIM-missing/USIM provisioning failure occurred before APN setup; a European profile alone may not fix it. Validate SIM readiness, registration, data bearer, IPv4, route and client traffic before optimizing boot.
