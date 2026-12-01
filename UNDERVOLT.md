# Undervolting — 101

**Undervolting** means running a chip (GPU or CPU) at a **lower voltage** than the
operating voltage it would normally use for a given clock speed — ideally while
keeping the same clock speed, so you lose little or no throughput.

## The physics

In a digital circuit, dynamic power is roughly:

```
P ≈ α · C · V² · f
```

(activity α × capacitance C × voltage² × frequency f)

Voltage appears **squared** — that's the crux. Cutting voltage at a fixed clock
speed from 950 mV to 800 mV drops power demand at the same throughput by
about **30%**: `(0.8 / 0.95)² ≈ 0.71`.

Clock speed (`f`) contributes linearly; voltage (`V`) contributes quadratically.
That's why efficiency-focused guides say "undervolt, don't just downclock" —
the performance-per-watt win is much bigger with an honest voltage cut than
with a mere clock lock.

## How it works

Every GPU has a **voltage-frequency (VF) curve**: for each core clock, the
driver requests a specific voltage. "Undervolting" means applying a **negative
offset** to that curve (e.g., **-100 mV**). The driver then drives the same
clock at less voltage than stock. Whether the chip still works depends on
margin — the 5090's curve has a cliff where clocks collapse or the driver
refuses to run safely.

## What it looks like in practice (RTX 5090 + Linux)

The chat thread that sparked this question (X post by @PraveenPerera) compared
two options:

> *"just decrease your wattage... running at 450 W and temps become extremely
> manageable... or you could undervolt which is even better and you lose less perf"*

- The **power limit** (`nvidia-smi -pl 450`) is a ceiling: when the card wants
  more than 450 W, the driver backs off clocks (you see `SW Power Cap` in
  `nvidia-smi`). It costs ~5–6% throughput and never changes the voltage.
- The **undervolt** cuts voltage at the same clock, so you lose ~0–2% throughput
  while gaining a larger heat/power reduction.

On Linux, `nvidia-smi` has **no undervolt control** on GeForce cards — that's
the main reason for using a VF-offset tool instead of a power cap. Available
options:

| Method | How | Status |
|---|---|---|
| **LACT v0.9.0+** | `sudo pacman -S --needed --aur lact` (GUI): VF-curve offset, mem-clock offset, VRAM offset | Unofficial but works on 50-series |
| **`pynvml`** | `pip install nvidia-ml-py`; call `nvmlDeviceSetGpcClkVfOffset(...)` (a negative offset = undervolt) | Unofficial — small script |
| **nvuv / Green Curve** | Community VF-curve editors | Community |

Reported 5090 VF-curve results (LACT): ~2872 MHz at ~900 mV with a ~520 W cap.

Example recipe from a 5090 guide: power-cap at ~400 W **plus** a core-clock
lock (~2400–2550 MHz) delivers ~354 W sustained at ~93% of stock LLM
throughput — that is a power-cap/clock-lock combination, not a true undervolt,
but it is the low-effort step below 575–600 W stock.

## Risks

- Offset must stay within safe margin — too aggressive, and you get crashes,
  compute errors, or **silent training failures** (garbage loss curves, NaNs)
  long before anything looks visibly wrong.
- Too aggressive a VF shift also kills peak boost, so the *max throughput*
  drops even as efficiency rises.
- Not set-and-forget — validate under real load (temps, power, stability; in
  ML/inference, verify loss curves/outputs, not just "no crash").

## TL;DR — power limit vs. undervolt

|                  | Power limit (`-pl`)     | Undervolt              |
|------------------|--------------------------|-----------------------|
| What it does     | caps total watts; driver lowers clocks | lowers voltage at same clock |
| Perf cost        | ~5–6%                    | ~0–2%                 |
| Heat             | lower                    | meaningfully lower    |
| Linux support (50-series) | `nvidia-smi`          | LACT (AUR) / pynvml VF offset — unofficial |
| Available stock  | yes                      | no (GeForce)          |

## See also

- `/workspace/nvidia/nvidia-power-limit.service` — the systemd unit that
  re-applies the 450 W cap at boot.
- Recent status on this machine: cap is **450 W** (driver window: 400–600 W,
  stock 600 W), applied live and enabled at boot. True undervolting is the
  extra optional step on top, to be validated under load before trusting it.
