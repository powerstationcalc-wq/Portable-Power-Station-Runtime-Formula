# Portable Power Station Runtime Formula

Calculate realistic off-grid battery hours instead of relying on basic `Wh ÷ Watts` math:

**Formula:** `Runtime (hrs) = (Battery Wh × 0.85) ÷ (Load Watts + 15W AC Idle Drain)`

### Key Variables Modeled:
- **85% AC / 93% DC Efficiency:** Accounts for BMS reserve and inverter conversion loss.
- **+15W AC Inverter Idle Overhead:** Continuous standby draw whenever 120V AC outlets are active.
- **Compressor Duty Cycles:** Models 30%–40% cycling loads for refrigerators and 12V coolers.
- **Winter Derating (-15%):** Simulates freezing temperature lithium capacity reduction.

### Live Interactive Tools & Guides:
- [MyPowerStationCalc - Main Runtime & Solar Simulator](https://mypowerstationcalc.com)
- [Starlink Battery Runtime Guide](https://mypowerstationcalc.com)
- [CPAP Battery Backup Calculator](https://mypowerstationcalc.com)
- [EcoFlow DELTA 2 Runtime Calculator](https://mypowerstationcalc.com)
