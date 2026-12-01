# RTX 5090 power limiting + undervolting on Arch Linux

A small personal repo for capping an NVIDIA GeForce **RTX 5090** to a
comfortable, power-efficient operating point — and for understanding when
**undervolting** (rather than a plain power cap) makes sense.

It contains:

- One systemd unit that re-applies a 450 W power limit at boot [2][3]
- A deep-dive doc for the true-undervolt approach and the 5090-specific caveats [4]
- MIT license

## What inspired it

The inspiration is an X thread in which a user reports that an RTX 5090 they
were running — at **stock** power settings — is "aAaaaanddddd….. it's gone",
with a photo of the damaged card [1]. Replies in the thread are overwhelmingly
using the same suggestion:

> "just decrease your wattage by like 50w and then you'll never have to deal
> with this and can run it 24/7/365 with only a like 5% perf decrease" [1]

> "i run my 5090 at 450 and temps become extremely manageable and i think i
> measured a 6% perf decrease. i'd take the peace of mind/longevity of being
> able to run the card forever for 6%. or you could undervolt which is even
> better and you lose less perf" [1]

> "What power setting are you running at?" → "stock" [1]

And the thread also points out the alternative path — true undervolting — and
the non-software suspects ("that looks like a Dark Power Pro cable… increase
your volumetric airflow" [1]).

This repo captures the power-cap side of that lesson. The undervolting side is
documented but deliberately *not* automated, because on GeForce/Linux it's an
unofficial VF-offset path that needs manual validation [4].

## What this repo does (and doesn't)

| Piece | Status |
|---|---|
| `nvidia-power-limit.service` (450 W cap at boot) | Installed / ready to `cp` + `systemctl enable --now` |
| UNDERVOLT.md | Doc-only — no automation |
| True undervolt via LACT / VF-offset | Not automated — see [4] |

The 450 W in the unit is a **starting point based on that thread**, not a
recommendation for your specific board — always read your card's own window
first [2][5] and validate under load [3][4].

## Quick start

```bash
# 1. Read your card's window (measured on this machine: 400-600 W, 600 W stock)
sudo nvidia-smi -q -d POWER

# 2. Set the cap (450 W)
sudo nvidia-smi -i 0 --power-limit=450

# 3. Make it survive reboots
sudo install -m 0644 nvidia-power-limit.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now nvidia-power-limit.service

# 4. Watch it hold
nvidia-smi --query-gpu=index,power.limit,power.draw,temperature.gpu --format=csv
```

A one-shot unit may **not** re-apply the cap after suspend/hibernate — either
re-apply it in a resume hook or confirm it still holds.

## Repo contents

- `nvidia-power-limit.service` — one-shot systemd unit that re-applies
  `nvidia-smi -i 0 --power-limit=450` after `nvidia-persistenced` starts
- `UNDERVOLT.md` — undervolting primer: the V² physics, VF curves, power-cap
  vs undervolt trade-offs, LACT / pynvml paths for the 5090, and the risks
- `LICENSE` — MIT

## Caveats

- **Power limit ≠ undervolt.** `nvidia-smi -pl` is a ceiling, not a target —
  when the cap is hit, the driver backs off clocks (you'll see
  `SW Power Cap` in `nvidia-smi`). It cuts heat/power with ~5–6% perf loss,
  not voltage [2].
- **`nvidia-smi` has no undervolt on GeForce/Linux.** The lever that actually
  cuts voltage (positive VF-curve offset) needs LACT or a `pynvml`-driven
  `nvmlDeviceSetGpcClkVfOffset` call — unofficial, and must be validated under
  load [4].
- **5090-specific gotcha:** a finite memory-clock maximum can silently cap core
  clocks (~2500–2600 MHz) and cost up to 32% performance — release locks with
  `nvidia-smi -rmc -rgc` when done [6].
- **Cables and airflow:** the card this was inspired by was reported as a
  blown, over-hung 12VHPWR-cable-adjacent failure, and the thread's strongest
  hardware advice is airflow, not settings [1]. A power cap alone doesn't fix a
  connector/cable or thermal problem.

## Sources

[1] X / PraveenPerera (@PraveenPerera), "Fuck not again" — https://x.com/PraveenPerera/status/2127526543912018007
[2] How to Set NVIDIA GPU Power Limits on Linux (fosslinux.com) — https://www.fosslinux.com/164757/how-to-set-nvidia-gpu-power-limits-on-linux.htm
[3] NVIDIA Tips and tricks (ArchWiki) — https://wiki.archlinux.org/title/NVIDIA/Tips_and_tricks
[4] Level1Techs Forums, Panchovix, "Some GPU (5090,4090,3090,A600) idle power consumption, headless on Linux (Fedora 42), and some undervolt/overclock info" — https://forum.level1techs.com/t/some-gpu-5090-4090-3090-a600-idle-power-consumption-headless-on-linux-fedora-42-and-some-undervolt-overclock-info/237064
[5] RTX 5090 power-efficiency notes (Pierpaolo Pernici, GitHub Gist) — https://gist.github.com/PierpaoloPernici/1f875a2bb79b6ddd3a28d2aaa0f4bd84
[6] NVIDIA open-gpu-kernel-modules issue #1266 — "RTX 5090: a finite memory-clock maximum silently constrains XBAR/SYS and changes performance by up to 32%" — https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1266
[7] MyMiningRig — nvidia-smi power-cap guide for AI rigs — https://myminingrig.com/ai-rigs/guides/nvidia-smi/
[8] hbfreed.com — GPU Power Limits and Undervolting on Linux (systemd oneshot + pynvml VF offset) — https://hbfreed.com/2026/03/12/power-limits-undervolting.html
[9] LACT — ilya-zlobintsev/LACT (MIT, non-fork) — https://github.com/ilya-zlobintsev/LACT
[10] r/nvidia — "What's the lowest power limit you can set a RTX 5090 to using nvidia-smi (linux)?" — https://www.reddit.com/r/nvidia/comments/1myfsbi/
[11] nvidia-smi(1) — https://man.archlinux.org/man/nvidia-smi.1.en
[12] nvtop — https://nvtop.org/
[13] nvidia-persistenced(1) — https://man.archlinux.org/man/extra/nvidia-utils/nvidia-persistenced.1.en
