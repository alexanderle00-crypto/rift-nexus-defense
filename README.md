# Rift Nexus Defense

A crossover tower defense game. 19 heroes from Jujutsu Kaisen, ULTRAKILL, Murder Drones,
Chainsaw Man, Undertale, Vocaloid, Hollow Knight and Demon Slayer hold a winding path against waves of rift orbs
that split into weaker rifts when hit. 40 waves, a Rift Titan boss every 10, then endless freeplay.

| Hero | From | Style | Ultimate |
|---|---|---|---|
| Yuji Itadori | Jujutsu Kaisen | Close-range punches, Black Flash crits | — |
| Satoru Gojo | Jujutsu Kaisen | Piercing beam → Hollow Purple | Domain: Infinite Void (freezes all rifts) |
| Ryomen Sukuna | Jujutsu Kaisen | Random slashes in range | Malevolent Shrine |
| Megumi Fushiguro | Jujutsu Kaisen | Homing Divine Dogs | — |
| V1 | ULTRAKILL | Coin ricochet chain shots | Blood is Fuel (+lives) |
| V2 | ULTRAKILL | Shotgun spread | — |
| Gabriel | ULTRAKILL | Piercing holy spears | — |
| Minos Prime | ULTRAKILL | Slow, crushing area blows | DIE! (huge blast) |
| Uzi Doorman | Murder Drones | Long-range railgun | Solver Overload (hits everything) |
| Serial Designation N | Murder Drones | Very fast claws | — |
| Serial Designation J | Murder Drones | Explosive shots | — |
| Cyn | Murder Drones | Drags rifts back down the path | — |
| Denji | Chainsaw Man | Chainsaw crowd shredding | — |
| Power | Chainsaw Man | Piercing blood spears | — |
| Sans | Undertale | Bone pulse that slows | — |
| Undyne | Undertale | Spear rain on random rifts | — |
| Hatsune Miku | Vocaloid | Support: speeds up nearby heroes | — |
| The Knight | Hollow Knight | Quick nail strikes | — |
| Tanjiro Kamado | Demon Slayer | Water Breathing sweeps | — |

## Play

- **Browser / iPhone:** open https://alexanderle00-crypto.github.io/rift-nexus-defense/, then in Safari tap Share → *Add to Home Screen*
  for a full-screen app icon. It updates itself whenever `main` changes.
- **Windows:** download `Rift-Nexus-Defense-Setup-x.y.z.exe` from [Releases](https://github.com/alexanderle00-crypto/rift-nexus-defense/releases/latest). The installed game checks
  for new releases and updates itself.

## Releasing an update

1. Change the game in `web/index.html` and push to `main` (the web version redeploys automatically).
2. To ship a new Windows installer, raise `"version"` in `package.json` (for example `1.0.0` → `1.0.1`)
   and push to `main`. GitHub Actions builds the .exe and publishes it as a release; installed copies
   pick it up on their next launch. (You can also run the *Build Windows app* workflow from the Actions tab.)

## Develop

```bash
npm install
npm start
```

Unofficial fan-made game. All characters belong to their respective creators.
