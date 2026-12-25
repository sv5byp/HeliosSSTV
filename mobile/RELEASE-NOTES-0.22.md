# Helios SSTV Mobile 0.22 Alpha (Android)

Android ARM64, Android 8+. Existing 0.21 users can update in Settings → Software updates. Same package and signing certificate as 0.21; Windows channels remain independent.

## Worldwide verified KiwiSDR pool
A one-time live check on **25 December 2026, 06:09–06:11 UTC** (08:09–08:11 Greece) used the public AetherSDR directory mirror snapshot and each receiver's own /status. The Helios WebSocket/PCM transport then tuned 14.230 MHz USB and closed immediately after receiving a valid PCM frame. No audio was retained. This confirms usable audio at the time, not 24/7 availability or actual SSTV propagation. API-disabled, unknown-policy and capacity-limited servers were not forced to connect.

- 65 endpoints evaluated, including all 17 previous defaults.
- 40 verified receivers in six continents: 5 retained + 35 new (net increase 23).
- One-time migration replaces retired unmodified defaults while retaining user-added/customized entries, favorites of retained stations, and earlier removals. Restore defaults is explicit.
- Scan all SSTV bands can be turned off to scan the selected frequency across receivers.
- An unavailable receiver is skipped across all frequencies for 5 minutes, or 10 minutes for refusal/full. Scan respects published current external-API restrictions, with one preflight per endpoint per 10 minutes.
- All existing 0.21 functionality remains. Real Android-device testing is still required.

## Audit of the previous factory list

| Receiver | Result |
|---|---|
| Rome, Italy — IZ0INA | Unreachable at test time — retired |
| Silesia, Poland — OKNO | External API disabled or directory flagged — retired |
| Dorohoi, Romania — YO8SGV | Full at test time — retired |
| Albstadt, Germany — DG2SAX | PCM verified — retained |
| Ahornalp, Switzerland — HB9DSE | PCM verified — retained |
| Bucharest, Romania — YO3BN | External API allowance not confirmed — retired |
| Thessaloniki, Greece — ELEKTRON | Unreachable at test time — retired |
| Warrenton, Virginia — K1RA | PCM verified — retained |
| Champaign, Illinois — W1CLM | External API disabled or directory flagged — retired |
| Oakland, California — KN6TYF | External API disabled or directory flagged — retired |
| Buenos Aires, Argentina — LU4AA | API allocation possibly occupied — retired |
| Brasilia, Brazil — PT2FHC | API allocation possibly occupied — retired |
| Okayama, Japan — JA4YUF | API allocation possibly occupied — retired |
| Udon Thani, Thailand — HS0ZGZ | External API disabled or directory flagged — retired |
| Townsville, Australia — VK4GFR | External API disabled or directory flagged — retired |
| Mt Barker, Australia — VK6BL | PCM verified — retained |
| Gqeberha, South Africa — ZS2JB | PCM verified — retained |

## New default directory (all 40 PCM verified)

### Europe (7)
- Albstadt, Germany — DG2SAX — `http://dg2sax.ddns.net:8074`
- Ahornalp, Switzerland — HB9DSE — `http://ahorn.proxy.kiwisdr.com:8073`
- Assen, Netherlands — PB8W — `http://pb8w.proxy.kiwisdr.com:8073`
- Wessex, UK — G8JNJ — `http://wessex.zapto.org:8074`
- Alvito, Italy — IZ6198SWL — `http://iz6198swl.proxy.kiwisdr.com:8073`
- Northwest Ireland — Kiwi #3 — `http://irelandnorthwest3.proxy.kiwisdr.com:8073`
- Sedlcany, Czech Republic — OK1DEK — `http://178.17.3.34:8073`

### North America (13)
- Warrenton, Virginia — K1RA — `http://kiwisdr.k1ra.us:8073`
- Lake Clear, Ontario, Canada — `http://22920.proxy.kiwisdr.com:8073`
- Troy, Alabama, USA — KH6RD — `http://kh6rd.sytes.net:8073`
- Jackson, Tennessee, USA — AG4ND — `http://ag4nd.proxy.kiwisdr.com:8073`
- Tustin, Michigan, USA — KX4AZ — `http://kx4az-t2.proxy.kiwisdr.com:8073`
- Pine Bush, New York, USA — KC2FD — `http://23175.proxy.kiwisdr.com:8073`
- Presque Isle, Wisconsin, USA — K9DXI — `http://k9dxikiwi.proxy.kiwisdr.com:8073`
- Oregonia, Ohio, USA — ND8D1 — `http://nd8d1.proxy.kiwisdr.com:8073`
- Westminster, Maryland, USA — W3HFU — `http://sdr.hfunderground.com:8073`
- Western Montana, USA — W0AY — `http://22034.proxy.kiwisdr.com:8073`
- Chelan, Washington, USA — K7ABJ — `http://k7abj.proxy.kiwisdr.com:8073`
- Ukiah, California, USA — N6VUD — `http://22049.proxy.kiwisdr.com:8073`
- Coronation, Alberta, Canada — VA6OK — `http://va6ok.ddns.net:8073`

### South America (6)
- Pardinho, Sao Paulo, Brazil — `http://pardinho.websdr.com.br:8073`
- Goiania, Brazil — PU2GER — `http://22702.proxy.kiwisdr.com:8073`
- San Carlos, Chile — XQ4KTM — `http://22560.proxy.kiwisdr.com:8073`
- Santiago, Chile — CE3PBR — `http://ce3pbr.proxy.kiwisdr.com:8073`
- La Serena, Chile — `http://22352.proxy.kiwisdr.com:8073`
- Brasilia, Brazil — PT2FHC Kiwi #1 — `http://kiwibsb1.proxy.kiwisdr.com:8073`

### Asia (4)
- Kuwait City, Kuwait — 9K-HF — `http://22784.proxy.kiwisdr.com:8073`
- Chiba, Japan — `http://22299.proxy.kiwisdr.com:8073`
- Khon Kaen, Thailand — E25ZWJ — `http://22848.proxy.kiwisdr.com:8073`
- Hsinchu, Taiwan — Kiwi #2 — `http://jjm0311.proxy.kiwisdr.com:8073`

### Oceania (7)
- Mt Barker, Australia — VK6BL — `http://22378.proxy.kiwisdr.com:8073`
- Rotorua, New Zealand — ZL1ROT — `http://sdr.rogerh.co.nz:8073`
- Masterton, New Zealand — ZL2P — `http://zl2p-3.proxy.kiwisdr.com:8073`
- Strathbogie, Australia — VK3SOL — `http://22568.proxy.kiwisdr.com:8073`
- Northam, Australia — VK6SEG — `http://vk6seg.proxy.kiwisdr.com:8073`
- Gore, New Zealand — Latham Road — `http://latham.proxy.kiwisdr.com:8073`
- Logan, Queensland, Australia — `http://22274.proxy.kiwisdr.com:8073`

### Africa (3)
- Gqeberha, South Africa — ZS2JB — `http://alg.twrmon.net:8073`
- Nairobi, Kenya — TWR — `http://nbo.twrmon.net:8073`
- Johannesburg, South Africa — TWR — `http://jnb.twrmon.net:8073`

Source: [AetherSDR directory schema and operator policy](https://github.com/aethersdr/AetherSDR/blob/main/docs/kiwisdr-public-directory.md); snapshot 2026-12-25 06:00 UTC. Individual server status and brief actual Helios audio tests, distinct endpoints. The Greece replacements tested were not accessible at the time of this audit and are not represented as working.
