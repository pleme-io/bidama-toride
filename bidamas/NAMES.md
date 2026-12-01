# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Moved names

| bidama | old | new | since |
|---|---|---|---|
| `toride` | `write_atomic` | `fairu::write_atomic` | 0.1.0 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `toride` | 砦 | fort — split-horizon DNS for a machine that roams between sites: find the site it stands on from the default route, the interface address and the gateway's MAC (blind when unread, ambiguous when two sites tie), and serve each name its LAN address at home, its tailnet address elsewhere, or withhold it with a reason, rendered into dnsmasq | 2026-11-07 | KEEP_WITH_NOTE | Swept 2026-11-07 with a firing control (`shikumi` → 1905 files): every `-w toride` hit is this daemon itself — the Rust binary in `bifrost` that this bidama ports, its `toride-system` modules and fleet input in `nix`, and the design and substrate notes naming it (`substrate/lib/iroha`). No other repo, crate or keyword claims it; the name moves with the thing. |
