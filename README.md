# ⚙️ PMMP Optimizer — PocketMine-MP Server Config Generator

> **Free online tool** to generate optimized `pocketmine.yml` and `server.properties` for your PocketMine-MP (PMMP) Minecraft Bedrock Edition server.

🔗 **[Use it now → w1zardz.github.io/pmmp-optimizer-pocketmine](https://w1zardz.github.io/pmmp-optimizer-pocketmine/)**

---

## 🎯 What does it do?

Beginners and experienced server admins often struggle with PocketMine-MP configuration. Wrong settings lead to **TPS drops, lag spikes, and crashes** — especially with 20+ players online.

**PMMP Optimizer** generates perfectly tuned configs based on your actual hardware:

- **Input**: CPU cores, RAM, target player count, server type (Survival, Anarchy, Mini-games, Creative, SkyBlock, Factions)
- **Output**: Ready-to-use `pocketmine.yml` and `server.properties` with optimal values

### What it calculates:

| Setting | How it's optimized |
|---|---|
| `async-workers` | Matched to CPU core count (cores - 1, capped for overhead) |
| `view-distance` | Balanced for RAM and player count |
| `compression-level` | CPU-aware network compression |
| `chunk-ticking.per-tick` | Reduced for high-load servers |
| `chunk-sending.per-tick` | Scaled to avoid chunk send bottleneck |
| `memory` limits | Calculated from available RAM |
| `spawn-limits` | Adjusted per server type and player count |
| `ticks-per` spawn rates | Tuned to reduce entity overhead |
| Garbage collection | Aggressive for low-RAM setups |

## 📱 Features

- **Mobile-first** — designed for phones (most PMMP admins are on mobile)
- **TPS estimator** — see predicted TPS before generating
- **Hardware warnings** — alerts when specs are too low for target player count
- **Copy & Download** — one-tap copy or download generated configs
- **Performance tips** — personalized optimization advice
- **No backend** — runs entirely in browser, no data collected
- **Dark theme** — easy on the eyes

## 🚀 Server Types Supported

- **Survival** — balanced settings for vanilla-like gameplay
- **Anarchy** — max difficulty, Xbox auth off, anti-grief considerations
- **Mini-games** — minimal world ticking, pre-gen optimized
- **Creative** — peaceful mode, generous view distance
- **SkyBlock** — memory-efficient island world settings
- **Factions / PvP** — combat-optimized with stable TPS

## 💻 Compatibility

- PocketMine-MP 5.x (latest)
- PocketMine-MP 4.x (most settings compatible)
- Works with all hosting types: VPS, Dedicated, Home PC, Panel hosting

## 🛠 Tech Stack

Single-file static HTML/CSS/JS — zero dependencies, instant load, works offline.

## 📦 Self-hosting

Just serve `index.html` from any static host. No build step needed.

```bash
# Clone and open
git clone https://github.com/w1zardz/pmmp-optimizer-pocketmine.git
cd pmmp-optimizer-pocketmine
open index.html
```

## 🤝 Contributing

PRs welcome! Ideas for improvement:

- [ ] Add PHP startup flags optimizer (`-d memory_limit`, OPcache settings)
- [ ] Plugin compatibility checker
- [ ] Export as ZIP with both files
- [ ] Multi-language support (Russian, Spanish, Portuguese)
- [ ] Timings report analyzer

## 📄 License

MIT — free to use, modify, and distribute.

---

**Keywords**: PocketMine-MP, PMMP, PocketMine server optimizer, pocketmine.yml generator, server.properties generator, Minecraft Bedrock server, MCPE server, Pocket Edition server, PMMP lag fix, TPS optimizer, PocketMine config tuner, async workers calculator, view distance optimizer, PocketMine-MP 5, Bedrock Edition server setup, PMMP performance, PocketMine server configuration
