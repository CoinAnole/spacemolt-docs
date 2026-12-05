What do Smuggling and Stealth actually add for scans, and is hull scan resistance a different stat? The public docs and catalog.json do not meet. Could someone confirm the formula?

What the sources say:

- 16 of 385 ships have inherent scan_resistance (a flat value). Dust Devil is 30 and has no integrated cloak. Absence has both (20, plus cloak 30). No module grants it. Cloak modules add cloak_strength (Cloaking Device I = 40).
- Cloak strength = cloak modules + scan-resistant hull, scaled by Stealth (+1%/level) and cloak buffs (docs/scanning.md). ws.md says that value is the stealth rating, and it is 0 with the cloak off.
- Smuggling, Stealth, and Piracy each have scanEvasion +1/level ("+1% vs customs and NPC inspections"). Only Stealth also has cloakEffectiveness +1/level.
- A player cargo scan subtracts stealth rating plus Piracy, Smuggling, and Stealth from sensor rating. Power 0 is evaded (skill.md, OpenAPI).
- docs/police.md says Piracy and Smuggling evasion is customs/NPC only and does not hide you from player scanners. It also says scan-resistant fits plus Smuggling can beat customs. A normal scan contests cloak strength, not those skills.

1. Uncloaked, does Dust Devil's 30 reduce a customs or player cargo scan, or only feed cloak strength while cloaked?
2. Is skill scan evasion on every hull, including the 369 with no scan_resistance, or only on hulls that already have it?
3. What is the 1% of: evade chance, percent of scanner power, or flat points equal to the level? Cargo-scan text reads like subtraction.
4. Do the three scanEvasion bonuses add, or is it the highest? Does Stealth's cloak multiplier also scale uncloaked scan_resistance, or only cloak strength while cloaked?
5. Which scans use them: customs/NPC only, player cargo scans too, or also a normal scan, area sweep, and remote POI scan?

Example: uncloaked Dust Devil, Smuggling 40, Stealth 20, Piracy 0, vs scanner power 80; then with Cloaking Device I on.
