# Working in this repo

ESPHome configurations and the hardware of the van's 12 V door locks (variants A, B, C); see
[README.md](README.md). The boards here follow the jaskier repo's standards.

## Boards and parts

- **Soldering guides:** every hand-soldered board (`hardware/door-lock-c`) has one, made with the
  jaskier repo's generator to its standard, `C:\Code\jaskier\hardware\SOLDERING.md`
  (`python ../jaskier/tools/soldering_guide.py hardware/door-lock-c`).
- **Parts are counted in ms-inventory**, through the `ms-inventory` MCP: before ordering, check each
  line of the board's `jlcpcb/bom.csv` with `find_items` (LCSC number); add an arrived order with
  `add_items`; after the owner solders boards, record what they used with `use_item`, the note
  naming the board and how many. The rules: "Parts in ms-inventory" in that `SOLDERING.md`.
- `secrets.yaml` holds the ESPHome secrets and is ignored by git: never print or quote it.
