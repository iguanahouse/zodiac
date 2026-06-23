# Chinese Zodiac Wheel

A single-file, vanilla-JS + inline-SVG zodiac wheel for iPhone Safari.

Two concentric wheels share a fixed pointer at 12 o'clock: the **outer ring**
holds the 12 animals (30° each) and the **inner ring** holds the 5 elements as a
10-cell ring (36° each, each element spanning two adjacent cells). Both wheels are
driven by one continuous `year` value and geared differently
(`-(year-4)*30°` vs `-(year-4)*36°`), so the active animal + element always line
up centred under the pointer — they only fully realign every 60 years.

**Interactions**
- **Spin** — rotational drag (Pointer Events) tracks your finger 1:1 on the animal
  ring; release for momentum that decelerates and clicks into the nearest whole year.
- **Pick** — tap the year readout for an iOS-style drum picker to jump to any year.

Anchors verified: 2020 Metal Rat · 2014 Wood Horse · 1968 Earth Monkey · 2026 Fire Horse.

## Run

```sh
python3 -m http.server 8000
```

Then open `http://<your-computer-ip>:8000/` in iPhone Safari (same Wi-Fi network).
