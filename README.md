<div align="center">

<img src=".github/nusanx-logo.png" width="144" alt="NusaNX Logo" />

# NusaNX

**On-device Nintendo Switch (`.nsp` / `.xci` / `.nup`) to native iOS / iPadOS ARM64 & Apple Metal Studio**

*Convert, play directly, or export your own Switch games right on iPad and iPhone — no Mac or external JIT server required.*

<br/>

[![Release](https://img.shields.io/badge/Release-v0.5%20%28Build%2050%29-00C2FF?style=for-the-badge)](#releases)
[![Platform](https://img.shields.io/badge/iOS%20%2F%20iPadOS-26.0%2B-111827?style=for-the-badge&logo=apple&logoColor=white)](#requirements)
[![Graphics](https://img.shields.io/badge/Graphics-Apple%20Metal%20%28Route%20B%29-10E89B?style=for-the-badge)](#features)
[![Playable](https://img.shields.io/badge/Verified%20Playable-534%20Games-8B5CF6?style=for-the-badge)](#playable-games)

[![Discord](https://img.shields.io/badge/Discord-Join%20Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/gme54SrAZn)
[![Ko-fi](https://img.shields.io/badge/Support-Ko--fi-FF5E5B?style=flat-square&logo=kofi&logoColor=white)](https://ko-fi.com/nusanx)
[![Target](https://img.shields.io/badge/Target-Apple%20Silicon%20ARM64-374151?style=flat-square)](#requirements)

</div>

---

## Overview

**NusaNX** is an on-device studio that converts legally dumped Nintendo Switch game containers into native **Apple Silicon ARM64** apps powered by **Apple Metal** — directly on your iPad or iPhone.

No companion Mac and no external JIT server are needed during conversion. Play directly inside NusaNX, or export a **Standalone** or **Split IPA** for personal use on your own device.

---

## Features

| Category | What You Get |
| :--- | :--- |
| **On-Device Pipeline** | Decrypts `.nsp` / `.xci` / `.nup` locally with your own `prod.keys`, rewrites ARM64 modules, indexes `RomFS.img`, and packages games directly on-device. |
| **Metal Route B Shaders** | Translates Switch NVN and OpenGL shaders into **Metal Shading Language** directly on-device without dynamic shader JIT. |
| **Direct Play & Export** | Play inside NusaNX with `.p12` signing, or export as a **Standalone IPA** or **Split IPA + Game Data** (ideal for **FlareStore** and other sideloading tools). |
| **Live Compatibility Browser** | Browse **534 verified playable games** in a fast grid view with real game icons, device-spec recommendations, and cross-region matching. |
| **First-Run Setup Wizard** | Adaptive iPhone & iPad onboarding with required `prod.keys` check, real CPU/RAM/GPU + *Increased Memory Limit* analysis, and live popular-game preview. |
| **Custom Touch Controller** | Per-game, per-button layout customization with an expanded icon & symbol library — accessible both in-game and from **Options → Game Settings**. |
| **FPS Pill & Perf Overlay** | Draggable glass FPS pill (position saved) and Performance Overlay showing live metrics and **`NusaNX v0.5`**. Tap either to open the native in-game Settings menu. |
| **Artwork & Themes** | Automatic title metadata & `AppIcon` embedding, plus live studio themes (*Switch Neon*, *Cyber OLED*, *Midnight Pro*, *Solar Forge*). |
| **Security & Integrity** | HTTPS-only services with TLS certificate pinning, iOS Keychain storage for `.p12` passphrases, and zero-FPS-overhead integrity checks. |

---

## Export Policy

> [!IMPORTANT]
> **Standalone & Split IPA Export is back in v0.5** to help users facing `.p12` signing issues on **FlareStore** or other sideloading tools.
>
> **NusaNX strictly does not support piracy or sharing exported IPAs.** Every exported IPA requires a one-time online activation and is locked to the exporting device:
> - **Standard users:** `1` device
> - **Supporters:** up to **`3`** personal devices
>
> After activation, the app works **offline** on those authorized devices. These safeguards keep exported builds strictly for personal use and help protect the project from potential takedowns by Nintendo.

---

## Playable Games

Snapshot synced from the live NusaNX compatibility registry on **2026-12-23** (**534 verified playable**, **5 known not playable**). The in-app compatibility browser always pulls live updates automatically.

### Highlighted Titles

| Game Title | Title ID | Game Version | Verified On |
| :--- | :---: | :---: | :---: |
| The Legend of Zelda: Breath of the Wild | `01007EF00011E000` | 1.6.0 | 0.3.1 |
| The Legend of Zelda: Tears of the Kingdom | `0100F2C0115B6000` | 1.4.3 | 0.3.1 |
| Crash™ Team Racing Nitro-Fueled | `0100F9F00C696000` | 1.0.15 | 0.5 |
| NieR:Automata The End of YoRHa Edition | `0100B8E016F76000` | 1.0.2 | 0.5 |
| SUPER MARIO ODYSSEY | `0100000000010000` | 1.4.0 | 0.3.1 |
| Mario Kart 8 Deluxe | `0100152000022000` | 4.0.1 | 0.4 |
| Battle Chef Brigade Deluxe | `0100CC2001C6C000` | — | 0.5 |
| Jump King | `01003D601014A000` | 1.0.0 | 0.4 |

<details>
<summary><b>View all 534 verified playable games</b></summary>

<br/>

| # | Game Title | Title ID | Game Version | NusaNX |
| ---: | :--- | :---: | :---: | :---: |
| 1 | #BLUD | `010060201E0A4000` | 1.0.10 | 0.4 |
| 2 | #DRIVE Rally | `010083802449A000` | 1.0.0 | 0.3.1 |
| 3 | .hack//G.U. Last Recode | `0100BA9014A02000` | 1.0.0 | 0.4 |
| 4 | 10 Seconds to Win! | `01006F301D4D0000` | 1.0.0 | 0.4 |
| 5 | 112th Seed | `010051E012302000` | 1.0.0 | 0.4 |
| 6 | 13 Sentinels: Aegis Rim | `01003FC01670C000` | 1.00 | 0.3.1 |
| 7 | 1979 Revolution: Black Friday | `0100D1000B18C000` | 1.0.0 | 0.4 |
| 8 | 2 in 1: Trash Punk & S.N.I.P.E.R - Hunter Scope | `0100E4F021154000` | 1.0.0 | 0.4 |
| 9 | 3 Minutes to Midnight® | `01009F70203E6000` | 1.1.0a | 0.4 |
| 10 | 30-in-1 Game Collection | `010056D00E234000` | 1.0.1 | 0.5 |
| 11 | 36 Fragments of Midnight | `01003670066DE000` | 1.0.0 | 0.4 |
| 12 | 4PGP | `010010B0236C6000` | 1.0.0 | 0.4 |
| 13 | 7 Days Heroes | `010052801EAC2000` | 1.0.0 | 0.5 |
| 14 | 890B | `0100182013F2C000` | 1.2.3 | 0.4 |
| 15 | A.O.T. 2 | `0100F6C00641C000` | 1.0.0 | 0.4 |
| 16 | Absolum | `0100A83022A22000` | 1.0.3 | 0.4 |
| 17 | ACA NEOGEO METAL SLUG 5 | `01004C000AFDC000` | 1.0.0 | 0.4 |
| 18 | ACA NEOGEO METAL SLUG X | `01008FD004DB6000` | 1.0.0 | 0.4 |
| 19 | ACA NEOGEO SELECTION Vol.4 | `01007BF021642000` | 1.0.0 | 0.4 |
| 20 | AereA | `0100EAC027324000` | 1.0.0 | 0.3.1 |
| 21 | Afterimage | `010095E01A12A000` | 1.0.0 | 0.3.1 |
| 22 | Agriculture | `010011A01A5E6000` | 1.0.0 | 0.4 |
| 23 | Alvastia Chronicles | `0100F0700CD8E000` | 1.0.0 | 0.4 |
| 24 | AM2R | `05450B00BA020000` | 1.5.2-nx fix4 | 0.4 |
| 25 | Amabilly | `0100B6D01D1FE000` | 1.0.0 | 0.4 |
| 26 | Andromeda Survivors | `010010501F9CC000` | 1.0.0 | 0.4 |
| 27 | Animal Crossing: New Horizons | `01006F8002326000` | 3.0.3 | 0.4 |
| 28 | Animal Fun for Toddlers and Kids | `01002F4011A8E000` | 1.0.0 | 0.4 |
| 29 | ANIMAL WELL | `010020D01AD24000` | 1.0.9 | 0.4 |
| 30 | Animality | `0100DE601859E000` | 1.0.0 | 0.4 |
| 31 | Annalynn | `01002BB01B8B6000` | 1.6.5 | 0.4 |
| 32 | ANONYMOUS;CODE | `0100A9B0187CA000` | 1.0.0 | 0.4 |
| 33 | Another Metroid 2 Remake | `0111110233330000` | 1.5.5 | 0.4 |
| 34 | AO Tennis 2 | `010047000E9AA000` | 1.0.0 | 0.5 |
| 35 | Apple Knight | `01004C1013548000` | 2.2.6 | 0.4 |
| 36 | Arisen Force: Life Devotee | `0100D6B0231EE000` | 1.0.0.20250403 | 0.4 |
| 37 | Asphalt Dominion | `010043E0286AC000` | 0.1 | 0.5 |
| 38 | Assassin’s Creed® The Rebel Collection | `010044700DEB0000` | 1.0 | 0.4 |
| 39 | Asterix & Obelix - Babylon mission | `01008590226EE000` | 1.2.20 | 0.4 |
| 40 | Astral Ascent | `01009A401BDEA000` | 1.0.0 | 0.5 |
| 41 | ASTRAL CHAIN | `01007300020FA000` | 1.0.1 | 0.4 |
| 42 | Atelier Ryza: Ever Darkness & the Secret Hideout | `0100D1900EC80000` | 1.0.0 | 0.4 |
| 43 | Axiom Verge | `0100052004384000` | 1.0.3 | 0.4 |
| 44 | Axolotl is Dry | `0100C9B017C32000` | 1.0.0 | 0.4 |
| 45 | Baba Is You | `01002CD00A51C000` | 1.0.10 | 0.3.1 |
| 46 | Backrooms: Exit from Supermarket Horror | `010050D021FDA000` | 1.0.0 | 0.5 |
| 47 | Bakugan: Champions of Vestroia | `0100730011BDC000` | 1.00.00 | 0.4 |
| 48 | Balatro | `0100CD801CE5E000` | 1.0 | 0.3.1 |
| 49 | Barista life simulator 2026 | `010021202641C000` | 1.0.0 | 0.5 |
| 50 | Barry the Bunny | `0100C46015AA0000` | 1.0.0 | 0.4 |
| 51 | Bastion | `010038600B27E000` | 1.0.0 | 0.4 |
| 52 | Batman - The Telltale Series | `0100011005D92000` | 1.0.4 | 0.4 |
| 53 | Batman: Arkham Asylum | `0100E870163CA000` | 1.0.0 | 0.4 |
| 54 | Batman: Arkham City | `01003F00163CE000` | 1.0.2 | 0.4 |
| 55 | Batman: Arkham Knight | `0100ACD0163D0000` | 1.0.4 | 0.4 |
| 56 | Battle Chef Brigade Deluxe | `0100CC2001C6C000` | — | 0.5 |
| 57 | Bayonetta | `010076F0049A2000` | 1.0 | 0.4 |
| 58 | Betomis | `0100FD201AE92000` | 1.0.0 | 0.4 |
| 59 | BEYBLADE X EVOBATTLE | `0100D9702286C000` | 1.0.0 | 0.4 |
| 60 | Big Brain Academy: Brain vs. Brain | `0100620012D6E000` | 1.1.0 | 0.4 |
| 61 | Big Helmet Heroes | `010044B01E786000` | 1.0.0 | 0.5 |
| 62 | Binarystar Infinity | `0100CFB013AE4000` | 1.0.2 | 0.4 |
| 63 | Blasphemous | `0100698009C6E000` | 1.0.8 | 0.3.1 |
| 64 | Blasphemous 2 | `010040801A4C8000` | 1.0.8 | 0.3.1 |
| 65 | Bloodstained: Curse of the Moon 2 | `01004680124E6000` | 1.0.0 | 0.4 |
| 66 | Bluey: The Videogame | `01008C2019598000` | 1.0.9 | 0.4 |
| 67 | Boomerang Fu | `010081A00EE62000` | 1.0 | 0.4 |
| 68 | Borderlands 3 | `01009970122E4000` | 1.0.0 | 0.5 |
| 69 | Botany Manor | `01006E50172EA000` | 1.0.0 | 0.5 |
| 70 | Brave Soldier - Invasion of Cyborgs | `010050C01AB3E000` | 1.0.0 | 0.4 |
| 71 | Brawl.io 2 | `010080B01D63C000` | 1.0 | 0.4 |
| 72 | Brotherhood United | `0100BCD010E88000` | 1.0.0 | 0.4 |
| 73 | BRUTAL RAGE | `01006490135B0000` | 1.0.0 | 0.4 |
| 74 | BUBBLE BOBBLE SUGAR DUNGEONS | `0100471023862000` | 1.0.0E | 0.5 |
| 75 | Bubble Symphony | `010089E024E40000` | 1.0.0 | 0.5 |
| 76 | C.A.R.D.S. RPG: The Misty Battlefield | `010066D01D0F0000` | 1.3.0 | 0.4 |
| 77 | Call of Juarez: Gunslinger | `0100B4700BFC6000` | 1.0.5 | 0.4 |
| 78 | Call of Warzone | `0100885021A10000` | 1.0.0 | 0.4 |
| 79 | Cannon Dancer: Osman | `0100DC9017CD4000` | 1.0.0 | 0.4 |
| 80 | CAPCOM FIGHTING COLLECTION 2 | `010044901C5C2000` | 1.0.0 | 0.5 |
| 81 | Captain Toad: Treasure Tracker | `01009BF0072D4000` | 1.3.0 | 0.4 |
| 82 | CAPTAIN TSUBASA 2: WORLD FIGHTERS | `01009720213B0000` | 1.0.6 | 0.4 |
| 83 | Caravan SandWitch | `0100D5801E904000` | 1.0.0 | 0.5 |
| 84 | Castle of Heart: Retold | `0100A0E023952000` | 1.0.0 | 0.4 |
| 85 | Castle of no Escape | `010094F01328C000` | 1.0.0 | 0.4 |
| 86 | Castlevania Advance Collection | `0100B33014710000` | 1.0.0 | 0.4 |
| 87 | Castlevania Anniversary Collection | `01001A800D6BC000` | 1.1.0 | 0.4 |
| 88 | Castlevania Dominus Collection | `0100FA501AF90000` | 1.1.0 | 0.4 |
| 89 | Castlevania: Belmont's Curse Digital Sound & Art Gallery | `01005F4027E94000` | 1.0.0 | 0.4 |
| 90 | Cat Survivors | `0100CD101E1F2000` | 1.0.0 | 0.4 |
| 91 | CatCat | `0100B6D02128E000` | 1.0.0 | 0.4 |
| 92 | Cattie | `010045B01ECC8000` | 1.0.0 | 0.4 |
| 93 | Celeste | `01002B30028F6000` | 1.3.0.0 | 0.3 |
| 94 | Chameneon | `0100A7B018668000` | 1.0.0 | 0.4 |
| 95 | Clubhouse Games: 51 Worldwide Classics | `010047700D540000` | 1.0.0 | 0.5 |
| 96 | Cobra Kai: The Karate Kid Saga Continues | `01005790110F0000` | 1.0.0 | 0.5 |
| 97 | COGEN: Sword of Rewind | `01009AC011810000` | 1.0.5 | 0.4 |
| 98 | COLLECTION of SaGa FINAL FANTASY LEGEND | `0100B77012266000` | 1.0.0 | 0.5 |
| 99 | Combat Forces | `0100134025F8E000` | 1.0.0 | 0.4 |
| 100 | Constance | `010030B01DC52000` | 1.0.3 | 0.3.1 |
| 101 | Contra: Operation Galuga | `0100CF401A98E000` | 1.0.867143 | 0.5 |
| 102 | Cooking Craze | `010013A01C468000` | 1.0.0 | 0.4 |
| 103 | Cooking Mama: Cookstar | `010060700EFBA000` | 1.0.0 | 0.4 |
| 104 | Cozy Land | `0100777022394000` | 1.0.0 | 0.4 |
| 105 | Crash Bandicoot™ N. Sane Trilogy | `0100D1B006744000` | 1.0.0 | 0.3.1 |
| 106 | Crash™ Team Racing Nitro-Fueled | `0100F9F00C696000` | 1.0.15 | 0.5 |
| 107 | Crazy Gravity | `01007CC015A7A000` | 1.0.0 | 0.4 |
| 108 | Crime Busters II: Havoc | `01001F10234F6000` | 1.0.0 | 0.5 |
| 109 | CRISIS CORE –FINAL FANTASY VII– REUNION | `01004BC0166CC000` | — | 0.3 |
| 110 | CrossCode | `01003D90058FC000` | 1.0.19 | 0.4 |
| 111 | Cryptrio | `0100D3201EBC4000` | 1.0.0 | 0.4 |
| 112 | Crysis Remastered | `0100E66010ADE000` | 1.8.0 | 0.5 |
| 113 | Cult of the Lamb | `01002E7016C46000` | 1.5.29 | 0.3.1 |
| 114 | Cuphead | `0100A5C00D162000` | 1.3.7 | 0.3.1 |
| 115 | Cyber Citizen Shockman | `010080E01ADEC000` | 1.0.0 | 0.4 |
| 116 | Cyber Citizen Shockman Zero | `0100D2201EEAE000` | 1.0.0 | 0.4 |
| 117 | DAEMON X MACHINA | `0100B6400CA56000` | 1.0.0 | 0.4 |
| 118 | Danganronpa V3: Killing Harmony Anniversary Edition | `010083A016192000` | 1.0.0 | 0.3.1 |
| 119 | DARIUS EXTRA Ver. (MEGA DRIVE) | `010029C012DB6000` | 1.0.0 | 0.4 |
| 120 | DARK SOULS™: REMASTERED | `01004AB00A260000` | 1.0.0 | 0.3.1 |
| 121 | Darkest Dungeon II | `0100E5E01C098000` | 1.0.0 | 0.5 |
| 122 | Darksiders II Deathinitive Edition | `010071800BA98000` | 1.0.0 | 0.4 |
| 123 | Darksiders III | `0100F8F014190000` | 1.0 | 0.4 |
| 124 | DAVE THE DIVER | `010097F018538000` | 1.0.6.1267 | 0.3.1 |
| 125 | Dead Cells | `0100646009FBE000` | 1.25.0 | 0.4 |
| 126 | Death's Door | `0100B31015AF8000` | 1.1.5b | 0.4 |
| 127 | DELTARUNE | `0100A0D022A68000` | 1.00 | 0.3.1 |
| 128 | Demon Slayer -Kimetsu no Yaiba- The Hinokami Chronicles | `0100309016E7A000` | 1.53 | 0.4 |
| 129 | Demon Slayer -Kimetsu no Yaiba- The Hinokami Chronicles 2 | `0100AD80208A8000` | 1.00 | 0.3.1 |
| 130 | Devil May Cry 3 Special Edition | `01007B600D5BC000` | 1.0.1 | 0.5 |
| 131 | Diablo III: Eternal Collection | `01001B300B9BE000` | 2.7.4.84040 | 0.4 |
| 132 | Diablo® II: Resurrected™ | `0100726014352000` | 1.0.0.0 | 0.4 |
| 133 | DIABOLIK LOVERS GRAND EDITION for Nintendo Switch | `0100BD700E648000` | 1.0.0 | 0.3.1 |
| 134 | DIGIMON SURVIVE | `010047500B7B2000` | 1.0.0 | 0.4 |
| 135 | DIGIMON WORLD -next 0rder- | `0100F00014254000` | 1.0.0 | 0.4 |
| 136 | Disgaea Mayhem | `01001B0027758000` | 1.0.0 | 0.5 |
| 137 | Disney Villains Cursed Café | `0100F7201BC06000` | 1.0.0 | 0.5 |
| 138 | Dispatch | `01008BA02525A000` | 1.0.1 | 0.3.1 |
| 139 | Doki Doki Literature Club Plus | `010086901543E000` | 1.0.0 | 0.4 |
| 140 | Don't Starve Together | `010090100E334000` | 1.0.0 | 0.4 |
| 141 | Donkey Kong Bananza | `040074A01BF12000` | 1.0 | 0.3.1 |
| 142 | Donkey Kong Country Returns HD | `01009D901BC56000` | 1.0.0 | 0.4 |
| 143 | Doraemon Dorayaki Shop Story | `01009B801E770000` | 1.00 | 0.5 |
| 144 | Doraemon Nobita's Brain Exercise Adventure | `0100E6F018D10000` | 1.0.0 | 0.5 |
| 145 | DORAEMON STORY OF SEASONS: Friends of the Great Kingdom | `01008EE0177A8000` | 1.0 | 0.3.1 |
| 146 | Double Dragon Gaiden : Rise of the Dragons | `01005D001AE48000` | 1.0.12 | 0.4 |
| 147 | Double Dragon Revive | `01006AE02236C000` | 1.0.0 | 0.4 |
| 148 | DRAGON BALL FighterZ | `0100A250097F0000` | 01.00 | 0.4 |
| 149 | DRAGON BALL: Sparking! ZERO | `010035F022078000` | 2.0.7 | 0.3.1 |
| 150 | DRAGON QUEST BUILDERS 2 | `010042000A986000` | 1.5.1a | 0.4 |
| 151 | DRAGON QUEST MONSTERS: The Dark Prince | `0100A77018EA0000` | 1.0.0 | 0.5 |
| 152 | DRAGON QUEST MONSTERS: The Withered World DEMO | `0100F08026D0C000` | 1.0.0 | 0.5 |
| 153 | Dragon's Dogma: Dark Arisen | `010032C00AC58000` | 1.0.0 | 0.4 |
| 154 | Dreamless Girl | `010091C0221EE000` | 1.0.1 | 0.5 |
| 155 | DREDGE | `01008CD0172D6000` | 1.5.3 | 0.3.1 |
| 156 | Duck Detective: The Ghost of Glamping | `0100D4702160A000` | 2.0.21 | 0.4 |
| 157 | Dungeonloop | `01007560281F2000` | 1.0.0 | 0.4 |
| 158 | DUSK | `01007740160D4000` | 1.02 | 0.4 |
| 159 | Dust & Neon | `01007A5018178000` | 1.0 | 0.3.1 |
| 160 | EA SPORTS FC 27 | `0100C49025D3E000` | 1.8d.310c | 0.4 |
| 161 | Eastern Exorcist | `01006C4017F40000` | 1.09.1 | 0.3.1 |
| 162 | Easy Red 2 | `010026F0153C2000` | 1.0 | 0.5 |
| 163 | EBOLA VILLAGE | `010014902640A000` | 1.0 | 0.5 |
| 164 | Eden Survivors | `0100C9D020ABC000` | 0.7 | 0.4 |
| 165 | Elderand | `0100239015C0E000` | 0.22.0.1 | 0.3.1 |
| 166 | ENDER LILIES: Quietus of the Knights | `0100CCF012E9A000` | 1.1.5c | 0.4 |
| 167 | Endless Ocean Luminous | `010067B017588000` | 1.0.0 | 0.5 |
| 168 | Eternal Palace Sakura | `0100BC402704C000` | 0.1.50 | 0.3.1 |
| 169 | Europa | `0100C8E01DD16000` | 1.0.0 | 0.4 |
| 170 | FAIRY TAIL 2 | `0100B9801F872000` | 1.0.0 | 0.4 |
| 171 | Fall Guys: Ultimate Knockout | `0100C3C015738000` | 1.0.0 | 0.4 |
| 172 | FANTASY LIFE i: The Girl Who Steals Time | `0100755017EE0000` | 2.2.0 | 0.4 |
| 173 | Farm Puzzle | `0100D91020C66000` | 1.0.0 | 0.4 |
| 174 | FATAL FRAME: Mask of the Lunar Eclipse | `0100DAE019110000` | 1.0.0 | 0.4 |
| 175 | FATE: Reawakened | `0100B5C01F99C000` | 1.0.0 | 0.5 |
| 176 | FEZ | `01008D900B984000` | 1.0.0 | 0.3.1 |
| 177 | FIFA 18 | `0100F7B002340000` | 1.0.0 | 0.5 |
| 178 | FINAL FANTASY IX | `01007EF00B094000` | 1.0.0 | 0.4 |
| 179 | FINAL FANTASY RESONANCE | `0100606026F12000` | 1.0.1 | 0.4 |
| 180 | FINAL FANTASY VIII Remastered | `01008B900DC0A000` | 1.0.0 | 0.4 |
| 181 | FINAL FANTASY XV POCKET EDITION HD | `010068F00AA78000` | 1.0.0 | 0.4 |
| 182 | Fire Emblem Engage | `0100A6301214E000` | 1.0.0 | 0.3.1 |
| 183 | Fire Emblem Warriors: Three Hopes | `010071F0143EA000` | 1.0.2 | 0.4 |
| 184 | Fire Emblem: Three Houses | `010055D009F78000` | 1.0.0 | 0.5 |
| 185 | Firewatch | `0100AC300919A000` | 1.0.0 | 0.4 |
| 186 | Five Nights at Freddy's: Into the Pit | `010015F01C8EC000` | Dev.5.0.4 | 0.5 |
| 187 | Flight Simulator 2026 | `01001BE027AC2000` | 1.0.0 | 0.5 |
| 188 | FM26 Touch | `0100D4A023450000` | 1.0.0 | 0.4 |
| 189 | Football Legends 2025 | `0100778026330000` | 1.0.0 | 0.4 |
| 190 | Formula Legends | `0100690020FBE000` | 1.0.0 | 0.5 |
| 191 | Formula Racing Pro 2026 | `0100213025EB4000` | 1.0.0 | 0.4 |
| 192 | FRONT MISSION 1st: Remake | `0100F200178F4000` | 3.0.1 | 0.4 |
| 193 | Front Mission 2: Remake | `0100C4E018A24000` | 1.0.0 | 0.4 |
| 194 | Front Mission 3: Remake | `01007E6019872000` | 1.0.0 | 0.4 |
| 195 | Frostpunk | `0100B1C0249B4000` | 1.0.1 | 0.4 |
| 196 | Fuga: Melodies of Steel | `01000130120EE000` | 1.0.0 | 0.5 |
| 197 | Ghost Song | `010096801809A000` | 1.0.0 | 0.3.1 |
| 198 | Ghost Trick: Phantom Detective | `010029B018432000` | 1.0.0 | 0.4 |
| 199 | Ghostrunner | `010090F012916000` | 1.0 | 0.5 |
| 200 | GIGASWORD | `0100B2E021DC0000` | 1.0.4 | 0.5 |
| 201 | Gladiators Simulator : The Champions of Liberty | `01005F6022142000` | 1.0.0 | 0.5 |
| 202 | Goat Simulator 3 | `01001CC01B2D4000` | 1.0.7.8 | 0.4 |
| 203 | GOD EATER™ 3 | `01001C700873E000` | 2.5.1 | 0.5 |
| 204 | Grand Prix Formula One | `0100CDD02073E000` | 1.0.0 | 0.4 |
| 205 | Grand Theft Auto III – The Definitive Edition | `0100C3C012718000` | 1.0.0 | 0.4 |
| 206 | Graveyard Keeper | `0100B6800B5C8000` | 1.0.0 | 0.5 |
| 207 | GRIME II | `010003402954C000` | 1.3.19000 | 0.4 |
| 208 | GRIS | `0100E1700C31C000` | 1.0.3 | 0.4 |
| 209 | Groundskeeper2 | `01008A4017AB8000` | 1.0.0 | 0.4 |
| 210 | GT Racing Pro | `01005E7028566000` | 1.0.0 | 0.3.1 |
| 211 | GUNDAM BREAKER 4 | `010093E01CEFE000` | 1.1.0 | 0.4 |
| 212 | GYLT | `0100AC601DCA8000` | 1.0 | 0.4 |
| 213 | Hades | `0100535012974000` | 1.0.38233 | 0.3.1 |
| 214 | Hades II | `0100A00019DE0000` | 1.0.137848 | 0.3.1 |
| 215 | Harvest Moon: Echoes of Teradea | `0100839022642000` | 1.0 | 0.4 |
| 216 | HARVESTELLA | `0100521017B2A000` | 1.0.0 | 0.5 |
| 217 | Hentai Academy | `010033F01FCCA000` | 1.0.1 | 0.4 |
| 218 | Hentai Solitaire | `0100CB201EE48000` | 1.0.0 | 0.4 |
| 219 | Her Love in the Force | `0100A9001317E000` | 1.0.3 | 0.3.1 |
| 220 | Heroine Anthem Zero 2 : Scalescars Oath | `01000BC020674000` | 1.0 | 0.5 |
| 221 | High On Life | `0100C1101EE5A000` | 1.0.0 | 0.3.1 |
| 222 | Him, the Smile & Bloom | `0100DEF01D0C6000` | 1.1.1 | 0.3.1 |
| 223 | Hoa | `010022E013A1A000` | 1.0.0 | 0.5 |
| 224 | HOB | `01004B100A5CC000` | 1.0.0 | 0.5 |
| 225 | Hogwarts Legacy | `0100F7E00C70E000` | 1.0.5 | 0.4 |
| 226 | Hollow Knight | `0100633007D48000` | 1.5.12620 | 0.4 |
| 227 | Hollow Knight: Silksong | `010013C00E930000` | — | 0.3 |
| 228 | Hot Lap Racing | `010059301E612000` | 1.0.0 | 0.5 |
| 229 | Hot Rod Mayhem | `01008A401F736000` | 1.0.0 | 0.5 |
| 230 | Human: Fall Flat | `01000CA004DCA000` | 1.0.0 | 0.5 |
| 231 | Hyrule Warriors: Age of Calamity | `01002B00111A2000` | 1.4.1 | 0.4 |
| 232 | I Hate This Place | `01002DE026100000` | 1.0.0 | 0.4 |
| 233 | INAZUMA ELEVEN: Victory Road | `0100B36008F90000` | 1.0.0 | 0.5 |
| 234 | Incantation | `01003EB025E00000` | 1.0.0 | 0.5 |
| 235 | inKONBINI One Store Many Stories | `0100DFD026430000` | 1.0.0 | 0.5 |
| 236 | INSIDE | `0100D2D009028000` | 1.0.3 | 0.4 |
| 237 | It Takes Two | `010092A0172E4000` | 1.0.0 | 0.4 |
| 238 | Jack Jeanne | `010036D01937E000` | 1.0.2 | 0.4 |
| 239 | Japanese Drift Master | `0100B330225A0000` | 1 | 0.5 |
| 240 | JoJo's Bizarre Adventure: All-Star Battle R | `010017A0128C4000` | 2.3.3 | 0.3.1 |
| 241 | Jujutsu Kaisen Cursed Clash | `010085401A454000` | 1.0.0 | 0.5 |
| 242 | Jumanji: Wild Adventures | `01009B4017556000` | 1.0.0 | 0.5 |
| 243 | JUMP FORCE Deluxe Edition | `0100183010F12000` | 1.00 | 0.5 |
| 244 | Jump King | `01003D601014A000` | 1.0.0 | 0.4 |
| 245 | Jupiter Hell | `0100E6901FAB6000` | 1.8.24 | 0.4 |
| 246 | KAMITSUBAKI CITY ENSEMBLE | `010058D01D774000` | 1.0 | 0.4 |
| 247 | KILL KNIGHT | `01004EF01DD22000` | 1.0.0 | 0.4 |
| 248 | KINGDOM HEARTS Melody of Memory | `01005D2011EA8000` | 1.0 | 0.4 |
| 249 | Kingdom Two Crowns | `01005EF003FF2000` | 2.4.3 | 0.4 |
| 250 | Kingdom's Return: Time-Eating Fruit and the Ancient Monster Demo ver. | `01004B30278CC000` | 1.0.0 | 0.5 |
| 251 | Kirby Fighters 2 | `0100227010460000` | 1.0.0 | 0.4 |
| 252 | Kirby’s Return to Dream Land Deluxe | `01006B601380E000` | 1.0.0 | 0.4 |
| 253 | Kissed by the Baddest Bidder | `0100F3A00F4CA000` | 1.4.0 | 0.4 |
| 254 | Labyrinth Of The Demon King | `010071F0228CA000` | 0.1 | 0.4 |
| 255 | Lake | `0100C6B010FD6000` | 1.2.1.8 | 0.4 |
| 256 | LEGO® 2K Drive | `0100739018020000` | 1.0 | 0.4 |
| 257 | LEGO® Brawls | `010038A01628A000` | 1.0 | 0.5 |
| 258 | LEGO® Party! | `0100A760232D2000` | 1.0.0 | 0.4 |
| 259 | LEGO® Star Wars™: The Skywalker Saga | `010042D00D900000` | 1.0.0 | 0.3.1 |
| 260 | Little Kitty, Big City | `01000A4019FA2000` | 1.26.11.17_7693 | 0.4 |
| 261 | Little Nightmares | `01002FC00412C000` | 1.0.2 | 0.4 |
| 262 | Little Nightmares III | `010066101A55A000` | 1.2.2 | 0.4 |
| 263 | LOLLIPOP CHAINSAW RePOP | `0100DD301A686000` | 1.0 | 0.5 |
| 264 | Love Letter from Thief X | `0100D36011AD4000` | 1.1.1 | 0.4 |
| 265 | LoveIsAllAround | `0100BAF01FAE4000` | 1.13.0.61 | 0.4 |
| 266 | Luigi's Mansion 3 | `0100DCA0064A6000` | 1.4.0 | 0.4 |
| 267 | Luigi’s Mansion 2 HD | `010048701995E000` | 1.0.0 | 0.5 |
| 268 | Lumione | `01001E80154B8000` | 1.0.0 | 0.5 |
| 269 | Maliki Poison Of The Past | `0100D5701E9DC000` | 1.0 | 0.5 |
| 270 | Mamon King | `010068702430C000` | 1.0.0 | 0.5 |
| 271 | Mario & Luigi: Brothership | `01006D0017F7A000` | 1.0.0 | 0.4 |
| 272 | Mario Kart 8 Deluxe | `0100152000022000` | 4.0.1 | 0.4 |
| 273 | Mario Strikers: Battle League | `010019401051C000` | 1.3.1 | 0.4 |
| 274 | Mario vs. Donkey Kong | `0100B99019412000` | 1.0.0 | 0.3.1 |
| 275 | MARVEL Cosmic Invasion | `010059D020C26000` | 1.10 | 0.4 |
| 276 | MARVEL vs. CAPCOM Fighting Collection: Arcade Classics | `010069301E220000` | 1.0.4 | 0.4 |
| 277 | Masquerade Kiss | `01000C901AF6E000` | 1.0.0 | 0.3.1 |
| 278 | Mega Man 11 | `0100B0C0086B0000` | 1.0.0 | 0.5 |
| 279 | Mega Man X Legacy Collection | `01005C60086BE000` | 1.0.0 | 0.4 |
| 280 | MEGAMAN™ ZERO/ZX LEGACY COLLECTION | `010025C00D410000` | 1.0.0 | 0.4 |
| 281 | Merchant In Dungeon | `010064B021E38000` | 1.0.0291 | 0.5 |
| 282 | METAL GEAR SOLID 2: Sons of Liberty - Master Collection Version | `0100A4301AA0C000` | 2.0.0 | 0.3.1 |
| 283 | METAL GEAR SOLID 4: Guns of the Patriots - Master Collection Version | `0100D0B01C4F4000` | 1.4.1 | 0.3.1 |
| 284 | METAL SLUG ATTACK RELOADED | `010073401B8DE000` | 1.1.0 | 0.4 |
| 285 | Metal Slug Tactics | `0100BE6015772000` | 1.0.4 | 0.4 |
| 286 | Metal Suits | `010061D0211D6000` | 1.0 | 0.5 |
| 287 | Metroid Dread | `010093801237C000` | 1.0.0 | 0.3.1 |
| 288 | Metroid Prime 4: Beyond | `010019A01E2F2000` | 1.0.0 | 0.4 |
| 289 | Metroid Prime Remastered | `010012101468C000` | 1.0.0 | 0.4 |
| 290 | Mighty Morphin Power Rangers: Rita's Rewind | `0100CAC01C2E4000` | 1.0.6 | 0.4 |
| 291 | Mighty Switch Force! Collection | `010060D00AE36000` | 1.0.0 | 0.3.1 |
| 292 | Mika and the Witch´s Mountain | `0100CDB01E606000` | 1.0.0 | 0.4 |
| 293 | MIO: Memories In Orbit | `01000A001E978000` | 1.0.0.0 | 0.4 |
| 294 | Momodora: Moonlit Farewell | `01009E301F620000` | 1.1f32.14 | 0.5 |
| 295 | MONSTER HUNTER GENERATIONS ULTIMATE | `0100770008DD8000` | 1.4.0 | 0.5 |
| 296 | MONSTER HUNTER RISE | `0100B04011742000` | 16.0.2 | 0.4 |
| 297 | Monster Jam™ Showdown | `0100CE101B698000` | 1.0.0 | 0.5 |
| 298 | Monument Valley 3 | `0100EC70226F0000` | 1.2.18712 | 0.4 |
| 299 | Morbid: The Lords of Ire | `01007B0017C90000` | 1.0.0 | 0.4 |
| 300 | Mortal Kombat 11 | `0100F2200C984000` | 1.0.0 | 0.4 |
| 301 | Mostroscopy | `010075801F788000` | 2.1 | 0.5 |
| 302 | MotoGP™19 | `01004B800D0E8000` | 1.0.0 | 0.3.1 |
| 303 | Muse Dash | `01008E200C5C2000` | 6.9.1 | 0.4 |
| 304 | My friend Peppa Pig | `01008C9014694000` | 1.0.4 | 0.4 |
| 305 | MY HERO ONE'S JUSTICE 2 | `01007E700DBF6000` | 1.0.0 | 0.4 |
| 306 | NAIAD | `0100E2E01797C000` | 1.0.0 | 0.4 |
| 307 | NARUTO X BORUTO Ultimate Ninja STORM CONNECTIONS | `0100D2D0190A4000` | 1.0.0 | 0.4 |
| 308 | NBA 2K25 | `0100DFF01ED44000` | 1.07 | 0.5 |
| 309 | Need For Speed™ Hot Pursuit Remastered | `010029B0118E8000` | 1.0.0 | 0.4 |
| 310 | Neon Inferno | `01008DD0249BC000` | 1.0.0 | 0.5 |
| 311 | Neon White | `0100B9201406A000` | 1.0.1 | 0.4 |
| 312 | NeverGrave | `0100D03021920000` | 0.1b.0513 | 0.5 |
| 313 | New Pokémon Snap | `0100F4300BF2C000` | 1.0.0 | 0.4 |
| 314 | New Star GP | `0100E1201803A000` | 1.0.0 | 0.3.1 |
| 315 | NieR:Automata The End of YoRHa Edition | `0100B8E016F76000` | 1.0.2 | 0.5 |
| 316 | Night in the Woods | `0100921006A04000` | 1.0.2 | 0.4 |
| 317 | Nightmare: The Lunatic | `01001F302542E000` | 1.0.0 | 0.4 |
| 318 | Nine Sols | `0100D810170D0000` | 1.0 | 0.3 |
| 319 | NINJA GAIDEN: Ragebound | `0100781020710000` | 1.0.7 | 0.4 |
| 320 | Nintendo Switch Sports | `0100D2F00D5C0000` | 1.5.0 | 0.4 |
| 321 | Nintendo Switch Sports Resort | `04008E001F098000` | 1.0 | 0.4 |
| 322 | Nintendo World Championships: NES Edition | `0100AD10185F8000` | 1.1.1 | 0.4 |
| 323 | No More Heroes | `0100F0400F202000` | 1.0.0 | 0.5 |
| 324 | No More Heroes 2: Desperate Struggle | `010071400F204000` | 1.0.0 | 0.5 |
| 325 | OCTOPATH TRAVELER | `010057D006492000` | 1.0.0 | 0.4 |
| 326 | OCTOPATH TRAVELER 0 | `01005270232F2000` | 1.0.0 | 0.3 |
| 327 | OCTOPATH TRAVELER II | `0100A3501946E000` | 1.1.1 | 0.4 |
| 328 | OlliOlli World | `0100C5D01128E000` | 1.0.0 | 0.5 |
| 329 | On Your Tail | `0100ABD01D09A000` | 1.1.0 | 0.4 |
| 330 | One Lonely Outpost | `0100C1C0138A0000` | 1.0.0 | 0.5 |
| 331 | ONE PIECE: PIRATE WARRIORS 4 | `01008FE00E2F6000` | 1.8.7 | 0.4 |
| 332 | Ori and the Will of the Wisps | `01008DD013200000` | 1.2.1 | 0.3 |
| 333 | OTXO | `01009C2018A28000` | 1.0.0 | 0.5 |
| 334 | Outbound | `0100ED9024EB8000` | v9.0.1 | 0.4 |
| 335 | OVER REQUIEMZ | `0100E9801CAC2000` | 1.0.1 | 0.3.1 |
| 336 | Overcooked! 2 | `01006FD0080B2000` | 1.0.16 | 0.4 |
| 337 | Overcooked! Special Edition | `01009B900401E000` | 1.1.1 | 0.3 |
| 338 | PAC-MAN WORLD 2 Re-PAC | `010065A01CFB6000` | 1.0.0 | 0.4 |
| 339 | Paper Mario: The Thousand-Year Door | `0100ECD018EBE000` | 1.0.0 | 0.4 |
| 340 | Patrick's Parabox | `0100E44016C22000` | 1.0.1 | 0.4 |
| 341 | PAW Patrol: Grand Prix | `0100360016800000` | 1.0.0 | 0.5 |
| 342 | Pentiment | `010036F01AE9E000` | 1.3.0 | 0.4 |
| 343 | Persona 4 Golden | `010062B01525C000` | 1.0.2 | 0.4 |
| 344 | Persona 5 Royal | `01005CA01580E000` | 1.0.2 | 0.4 |
| 345 | Persona 5 Strikers | `0100801011C3E000` | 1.0.0 | 0.4 |
| 346 | Phoenix Wright: Ace Attorney Trilogy | `0100CB000A142000` | 1.0.2 | 0.4 |
| 347 | Pikuniku | `010097D006DEA000` | 1.0.0 | 0.4 |
| 348 | Pinball FX | `0100DA70186D4000` | 1.6.0.0 | 0.4 |
| 349 | Pizza Tower | `01006C601C5EC000` | 1.0.3 | 0.4 |
| 350 | Planeta 55 | `0100C050228A0000` | 1.0.3 | 0.5 |
| 351 | PlateUp! | `01003F901A83E000` | 0.23.0 | 0.4 |
| 352 | Platform 9 - NO WAY OUT | `01005680207BE000` | 1.0.0 | — |
| 353 | Pokémon Brilliant Diamond | `0100000011D90000` | 1.3.0 | 0.4 |
| 354 | Pokémon Café ReMix | `010072400E04A000` | 6.80.0 | 0.4 |
| 355 | Pokémon FireRed Version | `0100554023408000` | 1.0.0 | 0.4 |
| 356 | Pokémon Friends | `010008C01E742000` | 1.0.0 | 0.4 |
| 357 | Pokémon Legends: Arceus | `01001F5010DFA000` | 1.0.0 | 0.3.1 |
| 358 | Pokémon Legends: Z-A | `0100F43008C44000` | 1.0.0 | 0.4 |
| 359 | Pokémon Mystery Dungeon Rescue Team DX | `01003D200BAA2000` | 1.0.0 | 0.4 |
| 360 | Pokémon Scarlet | `0100A3D008C5C000` | 3.0.1 | 0.4 |
| 361 | Pokémon Shield | `01008DB008C2C000` | 1.3.2 | 0.4 |
| 362 | Pokémon Shining Pearl | `010018E011D92000` | 1.1.2 | 0.4 |
| 363 | Pokémon Violet | `01008F6008C5E000` | 1.0.0 | 0.4 |
| 364 | Pokémon: Let's Go, Eevee! | `0100187003A36000` | 1.0.2 | 0.4 |
| 365 | Pokémon: Let's Go, Pikachu! | `010003F003A34000` | 1.0.2 | 0.4 |
| 366 | Poppy Playtime: Chapter 5 | `010075D026910000` | 1.0.0 | 0.5 |
| 367 | POPUCOM | `0100C8D01F9FA000` | 1.1.0 | 0.5 |
| 368 | Portal | `01007BB017812000` | 1.0.0 | 0.4 |
| 369 | Prince of Persia: The Lost Crown | `0100210019428000` | 1.0.2 | 0.3.1 |
| 370 | Puyo Puyo™ Tetris® 2 | `010038E011940000` | 1.3.2 | 0.4 |
| 371 | R-TYPE FINAL 2 | `0100F930136B6000` | 1.0.0 | 0.5 |
| 372 | Rage Of The Dragons NEO | `010004301F38E000` | 1.0.0 | 0.5 |
| 373 | Raging Loop | `010020400E1C2000` | 1.0.0 | 0.4 |
| 374 | Rain World | `010047600BF72000` | 1.0.0 | 0.5 |
| 375 | Rayman Legends: Definitive Edition | `01005FF002E2A000` | 1.2 | 0.4 |
| 376 | Real Boxing 2: Remastered | `01004160207C0000` | 1.0.1 | 0.4 |
| 377 | Record of Lodoss War -Deedlit in Wonder Labyrinth- | `0100EF0015A9A000` | 1.0.0 | 0.5 |
| 378 | Resident Evil | `010050F00BC1A000` | 1.0.0 | 0.4 |
| 379 | RESIDENT EVIL 6 | `01002A000CD48000` | 1.0.1 | 0.4 |
| 380 | Rift of the NecroDancer | `0100BDA01AABC000` | 1.0 | 0.4 |
| 381 | Rigid Force Redux | `0100763010D5A000` | 1.0.1 | 0.3.1 |
| 382 | Risk of Rain 2 | `010076D00E4BA000` | 1.4.1 | 0.4 |
| 383 | Road 96 | `010031B0145B4000` | 1.0 | 0.4 |
| 384 | Rocket League® | `01005EE0036EC000` | 1.0.0 | 0.4 |
| 385 | Rugrats: Adventures in Gameland | `01001F401F6CA000` | 1.0.0 | 0.5 |
| 386 | Rune Factory 3 Special | `010081C0191D8000` | 1.0.1 | 0.4 |
| 387 | Rune Factory 3 Special | `0100E000191B4000` | 1.0.0 | 0.4 |
| 388 | S.T.A.L.K.E.R.: Clear Sky | `010027B01E32C000` | 1.0.0 | 0.5 |
| 389 | SaGa Emerald Beyond | `01008BE01E1C2000` | 1.0 | 0.5 |
| 390 | SaGa Frontier 2 Remastered | `0100F2301BD98000` | 1.0.0 | 0.5 |
| 391 | Saints Row: The Third - The Full Package | `0100DE600BEEE000` | 1.0.0 | 0.4 |
| 392 | Samurai Simulator: Kensei Warrior | `0100FE9026A9A000` | 1.0.0 | 0.4 |
| 393 | Schrödinger's Call | `0100159026D88000` | 1.0.2 | 0.3.1 |
| 394 | Sea of Stars | `01008C0016544000` | 3.0.60151a | 0.3.1 |
| 395 | SEGA AGES VIRTUA RACING | `010054400D2E6000` | 1.1.0 | 0.4 |
| 396 | Senren＊Banka | `01005F80166FA000` | 1.00 | 0.4 |
| 397 | Serious Sam Collection | `010007D00D43A000` | 1.0.0 | 0.4 |
| 398 | Shadow Labyrinth | `0100B4001E0E6000` | 1.0.0 | 0.4 |
| 399 | Shadow of The Ninja - Reborn | `010072601DB8C000` | 1.0.0 | 0.5 |
| 400 | Shadow Trigger: Covert Ops | `01000FB0285FC000` | 1.0.0 | 0.5 |
| 401 | Shadowforge Chronicles | `0100D76021802000` | 1.0.0 | 0.4 |
| 402 | Shantae: Half-Genie Hero Ultimate Edition | `01006A200936C000` | 1.0 | 0.4 |
| 403 | SHIN MEGAMI TENSEI V: Vengeance | `010069C01AB82000` | 1.0.0 | 0.4 |
| 404 | Shogun Showdown | `010096F01B4D8000` | 1.0.0.3 | 0.5 |
| 405 | Shovel Knight: Treasure Trove | `010057D0021E8000` | 4.2 | 0.4 |
| 406 | Sid Meier's Civilization VII | `0100C3601518C000` | 1.5.1.1 | 0.4 |
| 407 | Sifu | `01007B5017A12000` | 1.11_641 | 0.4 |
| 408 | Silver Pines | `0100D5B026844000` | 1.0.1 | 0.3.1 |
| 409 | Skelethrone: The Chronicles of Ericona | `0100E3401EC1E000` | 1.5.4 | 0.4 |
| 410 | Sky Force Reloaded | `01006FE005B6E000` | 1.1.1 | 0.3.1 |
| 411 | Slay the Spire | `010026300BA4A000` | 2.3.1 | 0.4 |
| 412 | Small Saga | `0100731029A0A000` | 2.04a | 0.3.1 |
| 413 | Snow Bros. Special | `0100BFA01787C000` | 1.0.3 | 0.3.1 |
| 414 | SnowRunner | `0100FBD013AB6000` | 1.0.0 | 0.5 |
| 415 | Songs of Conquest | `01001AC019A0C000` | 1.5.6 | 0.5 |
| 416 | Sonic Mania | `01009AA000FAA000` | 1.0 | 0.4 |
| 417 | Sonic Origins | `01009FB016286000` | 1.0.0 | 0.4 |
| 418 | Sonic Racing: CrossWorlds | `01006E001823C000` | 1.00 | 0.4 |
| 419 | Sonic Superstars | `01008F701C074000` | 1.0.0 | 0.4 |
| 420 | SONOKUNI | `0100213020D04000` | 1.0.0 | 0.5 |
| 421 | South Park™: The Stick Of Truth™ | `010095300B6A4000` | 1.01 | — |
| 422 | Space Blaze | `0100B9F00C162000` | 1.0.0 | 0.3.1 |
| 423 | Speedway Legends: Overdrive Racing | `0100492021212000` | 1.0.0 | 0.4 |
| 424 | Splatoon 2 | `01003BC0000A0000` | 5.5.2 | 0.4 |
| 425 | Splatoon 3 | `0100C2500FC20000` | 12.0.1 | 0.4 |
| 426 | SpongeBob SquarePants: Titans of the Tide | `0100A0902789A000` | 1.4.0 | 0.4 |
| 427 | Spyro Reignited Trilogy | `010077B00E046000` | 1.0 | 0.4 |
| 428 | Star Wars Episode I: Jedi Power Battles | `010065201B916000` | 1.0.0 | 0.5 |
| 429 | Stardew Valley | `0100E65002BB8000` | 1.6.15.3 | 0.4 |
| 430 | SteamWorld Dig 2 | `0100CA9002322000` | 4.1.1 | 0.4 |
| 431 | stitch. | `010025801CEA8000` | 1.111 | 0.4 |
| 432 | STORY OF SEASONS: A Wonderful Life | `010076801929A000` | 1.0.2 | 0.3.1 |
| 433 | STORY OF SEASONS: Friends of Mineral Town | `0100ED400EEC2000` | 1.0.0 | 0.4 |
| 434 | STORY OF SEASONS: Grand Bazaar | `0100DAE01E4C8000` | 1.5.0 | 0.3.1 |
| 435 | STORY OF SEASONS: Pioneers of Olive Town | `010082E012A84000` | 1.1.0 | 0.4 |
| 436 | Stray | `010075101EF84000` | 1.0.0 | 0.4 |
| 437 | Streets of Rage 4 | `0100EC9010258000` | 1.0.9 | 0.3.1 |
| 438 | Suika Game | `0100800015926000` | 2.1.6 | 0.5 |
| 439 | SUPER BOMBERMAN COLLECTION | `01002D4023E52000` | 1.0 | 0.5 |
| 440 | Super Glitch Dash | `0100CC2014240000` | 1.1.7 | 0.3.1 |
| 441 | Super Mario 3D All-Stars | `010049900F546000` | 1.0.1 | 0.3.1 |
| 442 | Super Mario 3D World + Bowser's Fury | `010028600EBDA000` | 1.2.2 | 0.3.1 |
| 443 | Super Mario Bros. Wonder | `010015100B514000` | 1.0.0 | 0.3.1 |
| 444 | Super Mario Galaxy | `010099C022B96000` | 1.0.0 | 0.4 |
| 445 | Super Mario Galaxy 2 | `0100FD8022DAA000` | 1.0.0 | 0.4 |
| 446 | SUPER MARIO MAKER 2 | `01009B90006DC000` | 3.0.3 | 0.3.1 |
| 447 | SUPER MARIO ODYSSEY | `0100000000010000` | 1.4.0 | 0.3.1 |
| 448 | Super Mario RPG | `0100BC0018138000` | 1.0.0 | 0.4 |
| 449 | Super Smash Bros. Ultimate | `01006A800016E000` | 13.0.5 | 0.4 |
| 450 | Super Woden Rally Edge | `010066C027434000` | 1.0.0 | 0.4 |
| 451 | Symphonia | `0100E0F01C24A000` | 1.0 | 0.3.1 |
| 452 | Taboo Trial | `0100D5601EB0C000` | 0.1.0 | 0.4 |
| 453 | Tactics Ogre: Reborn | `0100E12013C1A000` | 1.0.1 | 0.4 |
| 454 | Taiko no Tatsujin: Rhythm Festival | `01006B0016AD6000` | 1.0.0 | 0.4 |
| 455 | TAITO MILESTONES 3 | `01004B301E71C000` | 1.0.0 | 0.5 |
| 456 | Tales of Berseria Remastered | `0100C2801F22C000` | 1.0.0 | 0.4 |
| 457 | Team Sonic Racing | `010092B0091D0000` | 1.0.3 | 0.4 |
| 458 | Teenage Mutant Ninja Turtles: Splintered Fate | `01005CF01E784000` | 2.1.1 | 0.4 |
| 459 | Teenage Mutant Ninja Turtles: The Cowabunga Collection | `0100FDB0154E4000` | 1.0.0 | 0.4 |
| 460 | Terminator 2D: NO FATE | `0100B51020B68000` | 1.0.4 | 0.4 |
| 461 | Terraria | `0100E46006708000` | 4.5.4 | 0.3.1 |
| 462 | TETRIS 99 | `010040600C5CE000` | 2.5.0 | 0.4 |
| 463 | TETRIS® THE GRAND MASTER 4 -ABSOLUTE EYE- | `0100A9F027F1C000` | 2.4.0.1 | 0.4 |
| 464 | That Time I Got Reincarnated as a Slime ISEKAI Chronicles | `01008BA01A3BE000` | 1.0.0 | 0.4 |
| 465 | The Binding of Isaac: Afterbirth+ | `010021C000B6A000` | 1.7.9b | 0.4 |
| 466 | The Elder Scrolls V: Skyrim | `01000A10041EA000` | 1.1.14.534571 | 0.4 |
| 467 | The Great Ace Attorney Chronicles | `010036E00FB20000` | 1.0.0 | 0.4 |
| 468 | The House in Fata Morgana - Dreams of the Revenants Edition | `010016101100A000` | 1.0.0 | 0.4 |
| 469 | The Invincible | `01001C70249B8000` | 1.0.0 | 0.4 |
| 470 | The Karate Kid: Street Rumble | `01008AF01E3E2000` | 1.0.11 | 0.5 |
| 471 | The Land Beneath Us Demo | `0100BEC01DBBC000` | 1.4.6 | 0.5 |
| 472 | The Legend of Legacy HD Remastered | `010099F01C258000` | 1.0.0 | 0.4 |
| 473 | The Legend of Zelda: Breath of the Wild | `01007EF00011E000` | 1.6.0 | 0.3.1 |
| 474 | The Legend of Zelda: Echoes of Wisdom | `01008CF01BAAC000` | 1.1.0 | 0.3.1 |
| 475 | The Legend of Zelda: Link's Awakening | `01006BB00C6F0000` | 1.0.0 | 0.3.1 |
| 476 | The Legend of Zelda: Ocarina of Time | `0400486024DEC000` | 1.0 | 0.3.1 |
| 477 | The Legend of Zelda: Skyward Sword HD | `01002DA013484000` | 1.0.0 | 0.3.1 |
| 478 | The Legend of Zelda: Tears of the Kingdom | `0100F2C0115B6000` | 1.4.3 | 0.3.1 |
| 479 | The Phantom | `010013A01CE90000` | 0.319 | 0.5 |
| 480 | The Renovator: Origins | `0100A390221B0000` | 1.0 | 0.5 |
| 481 | The Rogue Prince of Persia | `01008D9022462000` | 1.1.0 | 0.4 |
| 482 | The Witcher 3: Wild Hunt | `0100E67012924000` | — | 0.3 |
| 483 | The Wonderful 101: Remastered | `0100B1300FF08000` | 1.0.0 | 0.5 |
| 484 | Tintin Reporter - Cigars of the Pharaoh | `0100E9001A94C000` | 1.0.1 | 0.5 |
| 485 | Tiny Bookshop | `0100F7A023F14000` | 1.0.7 | 0.4 |
| 486 | Tiny Terry's Turbo Trip | `01002B202075A000` | 1.147.1444 | 0.5 |
| 487 | Tomodachi Life: Living the Dream | `010051F0207B2000` | 1.0.4 | 0.4 |
| 488 | Tony Hawk’s™ Pro Skater™ 1 + 2 | `0100CC00102B4000` | 1.0.0 | 0.5 |
| 489 | Top Racer Collection | `010029001D8A8000` | 1.0.0 | 0.4 |
| 490 | Tormented Souls | `010046401399C000` | 1.0.0 | 0.3.1 |
| 491 | Touhou Koumakyou: New Classic - the Embodiment of Scarlet Devil | `01007680281C2000` | 1.03 | 0.4 |
| 492 | Trails in the Sky 1st Chapter | `01002C9022770000` | 1.0.0 | 0.5 |
| 493 | TRON: CATALYST | `01002B102116A000` | 0.1.0 | 0.5 |
| 494 | Tunic | `0100DA801624E000` | 1.0.3 | 0.4 |
| 495 | Twilight Monk | `0100D7C021496000` | 1.0.0 | 0.4 |
| 496 | Two Strikes | `010075B0206D6000` | 1.3.2 | 0.3.1 |
| 497 | TY the Tasmanian Tiger 2™ | `0100BC701417A000` | 1.0.0 | 0.4 |
| 498 | UFO 50 | `01004F90239BA000` | 1.0.6 | 0.4 |
| 499 | Undertale | `010080B00AD66000` | 1.09 | 0.3 |
| 500 | UnMetal | `01008F4014A74000` | 1.2.0 | 0.4 |
| 501 | Unravel TWO | `0100E5D00CC0C000` | 1.0.0 | 0.4 |
| 502 | Untitled Goose Game | `010082400BCC6000` | 1.1.2 | 0.3.1 |
| 503 | Vagrus - The Riven Realms | `01007E30210DE000` | 1.200 | 0.4 |
| 504 | Valfaris/Slain Double Pack | `0100CBF0115F2000` | 1.0.0 | 0.4 |
| 505 | Vampire Crawlers | `010040502453E000` | v1.4.0 | 0.4 |
| 506 | Vampire Survivors | `010089A0197E4000` | 1.5.104 | 0.5 |
| 507 | Vampires and Knights : Eclipse Survival & Magic Craft | `01000AD022144000` | 1.0.0 | 0.5 |
| 508 | VoidCraft Island Chronicles: Sky Survival | `0100B000217FE000` | 1.0.0 | 0.4 |
| 509 | Voidwrought | `0100DAE01E9C6000` | 1.1.90 | 0.4 |
| 510 | Warhammer Survivors | `0100CAA026246000` | 1.0.0 | 0.4 |
| 511 | WarioWare: Get It Together! | `0100563010E0C000` | 1.0.0 | 0.4 |
| 512 | Warp Frontier | `01005C50152DC000` | 1.0.0 | 0.5 |
| 513 | Well Dweller | `0100217023F6C000` | 1.0.0 | 0.4 |
| 514 | Wind Story | `0100C0A021B5C000` | 0.0.069 | 0.5 |
| 515 | WitchSpringR | `010018401EEA8000` | 1.0.2 | 0.5 |
| 516 | Wobbly Life | `010039501F11C000` | 1.2.0.0 | 0.4 |
| 517 | Worms Armageddon: Anniversary Edition | `0100DFC01D57A000` | 1.0.0 | 0.4 |
| 518 | X-Out: Resurfaced | `010048501F73E000` | 1.0.4 | 0.4 |
| 519 | Xenoblade Chronicles: Definitive Edition | `0100FF500E34A000` | 2.0.0 | 0.4 |
| 520 | Y. Village - The Visitors | `010095602389C000` | 1.0 | 0.5 |
| 521 | Yakuza Kiwami | `0100C9801FEE6000` | 1.01 | 0.4 |
| 522 | Yasha: Legends of the Demon Blade | `010009C01DDDA000` | 1.0.0 | 0.5 |
| 523 | Yet Another Zombie Survivors | `01007CC01F1EE000` | 1.0.1b | 0.4 |
| 524 | Yoshi's Crafted World | `01006000040C2000` | 1.0.1 | 0.4 |
| 525 | Ys Memoire: Revelations in Celceta | `01006E0022D04000` | 1.0.0 | 0.5 |
| 526 | Ys Origin | `0100F90010882000` | 1.0.0 | 0.5 |
| 527 | Yu-Gi-Oh! Early Days Collection | `01000D001FF18000` | 1.0.0 | 0.4 |
| 528 | Yu-Gi-Oh! Legacy of the Duelist : Link Evolution | `010022400BE5A000` | 1.0.1 | 0.4 |
| 529 | ほの暮しの庭 | `01001BA027DD8000` | 1.0.0 | 0.4 |
| 530 | スターバイツ | `0100FC4023392000` | 1.0.0 | 0.5 |
| 531 | ドカポン! 怒りの鉄剣 | `0100DCF01CDDA000` | 1.0.0 | 0.5 |
| 532 | 大航海時代Ⅳ with パワーアップキット HD Version | `0100F0E0136BE000` | 1.0.2 | 0.4 |
| 533 | 妖怪ウォッチ4++ | `010086C00AF7C000` | 2.2.0 | 0.4 |
| 534 | 도라에몽 진구의 목장이야기 대자연의 왕국과 모두의 집 | `0100F5E0177AC000` | 1.1.0 | 0.3.1 |

</details>

<details>
<summary><b>Known Not Playable (5 games)</b></summary>

<br/>

| # | Game Title | Title ID | Game Version | NusaNX |
| ---: | :--- | :---: | :---: | :---: |
| 1 | Cocoon | `01002E700C366000` | 1.0.3 | 0.4 |
| 2 | Minecraft: Nintendo Switch Edition | `01006BD001E06000` | 1.0.17 | 0.4 |
| 3 | Pikmin 1 | `0100AA80194B0000` | 1.1.0 | 0.4 |
| 4 | Pikmin 2 | `0100D680194B2000` | 1.1.0 | 0.4 |
| 5 | Resident Evil 4 | `010099A00BC1E000` | 1.0.0 | 0.3.1 |

</details>

---

## Releases

Download official `.ipa` builds and full changelogs from the **Releases** tab of this repository.

- **Latest Release:** **`v0.5` (Build 50)**
  - Restored Standalone & Split IPA export with device activation lock (1 Standard / 3 Supporter).
  - Major stuttering fix in *The Legend of Zelda: Breath of the Wild* and stability improvements in *Crash Team Racing Nitro-Fueled*.
  - First-run Setup Wizard, revamped grid compatibility browser (`534` verified games), per-game custom touch controller, draggable FPS pill, and `NusaNX v0.5` overlay badge.
  - Full HTTPS pinning, Keychain credential storage, and binary integrity hardening.

---

## Requirements

| Requirement | Minimum *(verified in logs)* | Recommended *(heavy 3D titles)* |
| :--- | :--- | :--- |
| **OS** | `iOS / iPadOS 26.0+` | Latest `iOS / iPadOS 26+` |
| **iPhone** | **A14 Bionic** (`iPhone 12` series, 4–6 GB RAM) | **A17 Pro / A18+** (8 GB RAM+) |
| **iPad** | **A14 Bionic** (`iPad 10th Gen` / `iPad A16`) | **Apple M1 or newer** (8 GB RAM+) |
| **Storage** | Enough free space for your game + extracted data | External SSD / generous free storage for large titles |
| **Sideloading** | **Direct Play:** `.p12` signing<br/>**Export IPA:** FlareStore, SideStore, AltStore, LiveContainer, or `.p12` | Enable **Increased Memory Limit** entitlement for larger games |
| **Your Own Files** | Legally dumped `prod.keys` and `.nsp` / `.xci` / `.nup` backups | Clean base + matching game update (if applicable) |

> **Note:** Devices with 4 GB RAM can run lighter indie / 2D titles, while demanding 3D games (e.g., *Breath of the Wild*, *Tears of the Kingdom*, *NieR:Automata*) strongly benefit from **6–8 GB+ RAM** and the **Increased Memory Limit** entitlement.

---

## Community & Support

- **Discord:** [discord.gg/gme54SrAZn](https://discord.gg/gme54SrAZn) — updates, compatibility reports, and testing discussion
- **Support Development:** [ko-fi.com/nusanx](https://ko-fi.com/nusanx)

---

## Legal Notice

NusaNX is an independent software project and is **not** affiliated with Nintendo Co., Ltd. or Apple Inc. This repository contains **zero** decryption keys, firmware files, ROMs, or copyrighted game assets. Only use NusaNX with games and keys you legally own.

---

## References

Technical inspiration & open-source references: **Ryujinx**, **SPIRV-Cross**, **Atmosphère**, **LibHac**, and **nxnative**.

<div align="center">

<sub>Built for Apple Silicon • Made with ❤️ by the NusaNX Team</sub>

</div>
