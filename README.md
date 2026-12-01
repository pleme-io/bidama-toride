# bidama-toride

toride (砦): fort — split-horizon DNS for a machine that roams between sites: find the site it stands on from the default route, the interface address and the gateway's MAC (blind when unread, ambiguous when two sites tie), and serve each name its LAN address at home, its tailnet address elsewhere, or withhold it with a reason, rendered into dnsmasq

toride (砦): a blue bidama: fort — split-horizon DNS for a machine that roams between sites

## Use

In a project's Bluefile:

```
source("bidama-toride", "github:pleme-io/bidama-toride", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("toride", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/toride/toride.b
```

`nix flake update blue` takes a new blue.

## Regenerate

The locks and the catalogue are generated, never edited:

```
blue lock . bidamas/*/
nix flake lock
nix run .#regen
```

Every other file but `bidamas/` and `heni/` is rendered by repo-forge from this repository's `(defrepo bidama-toride ...)` row in pleme-io/repo-forge `repos.lisp`; `repo-forge check --catalog repos.lisp --only bidama-toride` says where it drifted.

## History

Split from pleme-io/blue's `bidamas/toride` with its history.
