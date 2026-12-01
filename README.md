# ⚡ RTX 5090 power limiting + undervolting on Arch Linux

A small personal repo for capping an NVIDIA GeForce **RTX 5090** to a
comfortable, power-efficient operating point — and for understanding when
**undervolting** (rather than a plain power cap) makes sense.

It contains:

- One systemd unit that re-applies a 450 W power limit at boot
- A deep-dive doc for the true-undervolt approach and the 5090-specific caveats
- MIT license

## What inspired it

The inspiration is an X thread in which a user reports that an RTX 5090 they
were running — at **stock** power settings — is "aAaaaanddddd….. it's gone",
with a photo of the damaged card [^1]. Replies in the thread are overwhelmingly
using the same suggestion:

> "just decrease your wattage by like 50w and then you'll never have to deal
> with this and can run it 24/7/365 with only a like 5% perf decrease" [^1]

> "i run my 5090 at 450 and temps become extremely manageable and i think i
> measured a 6% perf decrease. i'd take the peace of mind/longevity of being
> able to run the card forever for 6%. or you could undervolt which is even
> better and you lose less perf" [^1]

> "What power setting are you running at?" → "stock" [^1]

And the thread also points out the alternative path — true undervolting — and
the non-software suspects ("that looks like a Dark Power Pro cable… increase
your volumetric airflow" [^1]).

This repo captures the power-cap side of that lesson. The undervolting side is
documented but deliberately *not* automated, because on GeForce/Linux it's an
unofficial VF-offset path that needs manual validation [^2].

## What this repo does (and doesn't)

| Piece | Status |
|---|---|
| `nvidia-power-limit.service` (450 W cap at boot) | Installed / ready to `cp` + `systemctl enable --now` |
| UNDERVOLT.md | Doc-only — no automation |
| True undervolt via LACT / VF-offset | Not automated — see UNDERVOLT.md |

The 450 W in the unit is a **starting point based on that thread**, not a
recommendation for your specific board — always read your card's own window
first [^3][^4] and validate under load [^2].

## Quick start

Read your card's own window first — `nvidia-smi -q -d POWER`, with the
`power.*` values as the authoritative source — see the `nvidia-smi(1)` man
page [^5].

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

For a live per-process view of clocks and power while the cap is being
tested, run `nvtop` [^6].

A one-shot unit may **not** re-apply the cap after suspend/hibernate — either
re-apply it in a resume hook or confirm it still holds [^7][^8].

## Repo contents

- `nvidia-power-limit.service` — one-shot systemd unit that re-applies
  `nvidia-smi -i 0 --power-limit=450` after `nvidia-persistenced` starts [^9]
- `UNDERVOLT.md` — undervolting primer: the V² physics, VF curves, power-cap
  vs undervolt trade-offs, LACT / pynvml paths for the 5090, and the risks
- `LICENSE` — MIT

## Caveats

- **Power limit ≠ undervolt.** `nvidia-smi -pl` is a ceiling, not a target —
  when the cap is hit, the driver backs off clocks (you'll see
  `SW Power Cap` in `nvidia-smi`). It cuts heat/power with ~5–6% perf loss,
  not voltage [^8].
- **`nvidia-smi` has no undervolt on GeForce/Linux.** The lever that actually
  cuts voltage (a negative VF-curve offset) needs LACT [^10] or a `pynvml`-
  driven `nvmlDeviceSetGpcClkVfOffset` call [^11] — unofficial, and must be
  validated under load [^2].
- **5090-specific gotcha:** a finite memory-clock maximum can silently cap core
  clocks (~2500–2600 MHz) and cost up to 32% performance — release locks with
  `nvidia-smi -rmc -rgc` when done [^12].
- **Cables and airflow:** the card this was inspired by was reported as a
  blown, over-hung 12VHPWR-cable-adjacent failure, and the thread's strongest
  hardware advice is airflow, not settings [^1]. A power cap alone doesn't
  fix a connector/cable or thermal problem.

[^1]: X / PraveenPerera (@PraveenPerera), "Fuck not again" — the blown-5090 thread: [link to post](https://x.com/PraveenPerera/status/2127526543912018007)
[^2]: Level1Techs Forums, Panchovix, "Some GPU (5090,4090,3090,A600) idle power consumption, headless on Linux (Fedora 42), and some undervolt/overclock info": [link](https://forum.level1techs.com/t/some-gpu-5090-4090-3090-a600-idle-power-consumption-headless-on-linux-fedora-42-and-some-undervolt-overclock-info/237064)
[^3]: RTX 5090 power-efficiency notes (Pierpaolo Pernici, GitHub Gist): [link](https://gist.github.com/PierpaoloPernici/1f875a2bb79b6ddd3a28d2aaa0f4bd84)
[^4]: r/nvidia — "What's the lowest power limit you can set a RTX 5090 to using nvidia-smi (linux)?": [link](https://www.reddit.com/r/nvidia/comments/1myfsbi/)
[^5]: nvidia-smi(1) — [link](https://man.archlinux.org/man/nvidia-smi.1.en)
[^6]: nvtop — [link](https://nvtop.org/)
[^7]: NVIDIA Tips and tricks (ArchWiki): [link](https://wiki.archlinux.org/title/NVIDIA/Tips_and_tricks)
[^8]: How to Set NVIDIA GPU Power Limits on Linux (fosslinux.com): [link](https://www.fosslinux.com/164757/how-to-set-nvidia-gpu-power-limits-on-linux.htm)
[^9]: nvidia-persistenced(1) — [link](https://man.archlinux.org/man/extra/nvidia-utils/nvidia-persistenced.1.en)
[^10]: LACT — ilya-zlobintsev/LACT (MIT, non-fork): [link](https://github.com/ilya-zlobintsev/LACT)
[^11]: hbfreed.com — GPU Power Limits and Undervolting on Linux (systemd oneshot + pynvml VF offset): [link](https://hbfreed.com/2026/03/12/power-limits-undervolting.html)
[^12]: NVIDIA open-gpu-kernel-modules issue #1266 — "RTX 5090: a finite memory-clock maximum silently constrains XBAR/SYS and changes performance by up to 32%": [link](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1266)
