# Jammed Vending Machine & Alarm Clock Smash Lab (Vanilla HTML5 Canvas + Web Audio)

Zero-dependency, MIT-licensed interactive HTML5 Canvas & Web Audio sandbox demonstrating a **24-item jammed vending machine snack avalanche**, **damped cabinet rocking physics**, **exploding clockwork brass gears & coiled springs**, and **zero-asset procedural metallic/glass Web Audio SFX** in a single standalone file (~13 KB, 60 FPS on desktop & mobile).

- **Live Demo (GitHub Pages):** https://yhlzluo.github.io/vending-machine-and-clock-smash-demo/
- **Full 56-Toy Interactive Collection (VentNow):** https://ventnow.top/
- **Full Jammed Vending Machine Smasher (24 items + free loot counter):** https://ventnow.top/tools/vending-machine-smash/
- **Full Alarm Clock Smasher (Twin-Bell Brass / 06:00 LED / Office Wall Clock):** https://ventnow.top/tools/alarm-clock-smash/

## Highlights

1. **Damped Cabinet Rocking & 24-Item Snack Avalanche**:
   - Click the cabinet to rock the vending machine (`rockAngle *= -0.76`) and shake stuck snacks loose, or smash the display glass to unleash all 24 soda cans, chip bags, and chocolate bars with damped floor bounce (`e = 0.38`) and can-clatter synthesis.
2. **Procedural Clockwork Explosion**:
   - Vibrating 06:00 AM twin-bell alarm clock shatters into 50+ spinning 12-tooth brass gears, zigzag watch springs, and glass shards.
3. **Zero-Asset Web Audio SFX**:
   - Synthesizes heavy cabinet bangs (`105 Hz -> 34 Hz` triangle pitch drop), highpass glass shatter bursts (`> 2200 Hz`), and multi-partial brass bell clangs with zero external audio downloads.

## Run Locally

Open `index.html` directly in any modern browser — no build step, no `npm install`, no server required.

## Related Open-Source Demos

- [laminated-windshield-shatter-demo](https://github.com/yhlzluo/laminated-windshield-shatter-demo) — Laminated safety glass & porcelain shard physics lab
- [canvas-screen-crack-and-clicker-demo](https://github.com/yhlzluo/canvas-screen-crack-and-clicker-demo) — OLED ink bleed, RGB glitch bars & CPS overdrive demo
- [browser-physics-smash-demo](https://github.com/yhlzluo/browser-physics-smash-demo) — Matter.js wrecking ball & neon bottle shatter demo
- [VentNow Virtual Rage Room (56 zero-signup browser toys)](https://ventnow.top/)

## License

MIT
