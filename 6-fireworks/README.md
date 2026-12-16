# 6 – Ohňostroj (časticové systémy)

![Ohňostroj](fireworks-preview.gif)

▶ **[Video so zvukom: `fireworks.mp4`](fireworks.mp4)** (10 s, 1280 × 720, AAC stereo)

Podklady k zadaniu:
- [Blender manuál: Particles](https://docs.blender.org/manual/en/latest/physics/particles/index.html)
- videá: [1](https://www.youtube.com/watch?v=TR3iSBU2tms), [2](https://www.youtube.com/watch?v=pcthKcjc2aY), [3](https://www.youtube.com/watch?v=R_W6fbvnT2A), [4](https://www.youtube.com/watch?v=OhU-GV1CAF4)

Novoročný ohňostroj nad jazerom: 12 rakiet so 4 typmi výbuchov, odraz v hladine, mestečko na brehu
a dvaja diváci na móle.

## Súbory

| Súbor | Popis |
| --- | --- |
| `fireworks.blend` | Scéna (Blender 5.0+, Eevee), 240 snímkov pri 24 fps (10 s) |
| `fireworks.mp4` | Vyrenderovaná animácia so zvukom (1280 × 720, 24 fps) |
| `fireworks-preview.gif` | Animovaný náhľad pre README (640 px, 12 fps, bez zvuku) |
| `assets/fireworks-synth.wav` | Zvuk ohňostroja (vlastný, vygenerovaný presne podľa animácie) |

## Časticové systémy

Každá raketa sa skladá z dvoch emitorov s časticovým systémom typu *Emitter*.

**1. Raketa (stopa)**
- Malá ikosféra animovaná kľúčovými snímkami zo zeme do výšky. Interpolácia *Sine*, *Ease Out*, takže hore spomalí.
- *Emission*: od štartu po výbuch, *Emit From: Verts*, *Object Velocity* −0,15 (iskry odletujú dozadu), náhodná rýchlosť.
- *Lifetime* 14 snímkov, gravitácia 0,35. Emitor sa nerenderuje (*Show Emitter* vypnuté).

**2. Výbuch**
- Ikosféra na mieste výbuchu. Všetky častice sa vypustia počas jedného snímku (*Frame Start ≈ End*).
- *Normal Velocity* je rýchlosť rozletu, *Damping* 0,035 je odpor vzduchu, gravitácia 0,2–0,6.
- *Render As: Object* (inštancia iskry), *Rotation: Velocity*: iskra je pretiahnutá a natočená podľa smeru letu, takže zanecháva krátku stopu.
- Typy výbuchov:

| Typ | Nastavenie |
| --- | --- |
| Peony (pivonka) | 700 častíc, rýchlosť 26, krátka životnosť, *Children: Simple* |
| Willow (vŕba) | pomalší rozlet, dlhá životnosť (70 snímkov), silná gravitácia, iskry padajú dole |
| Ring (kruh) | emitor sploštený do disku a naklonený, takže vznikne prstenec |
| Crossette | menej častíc, každá s 8 deťmi (*Children: Simple*), rozpadá sa na zhluky |

- **Záblesk**: pri každom výbuchu bodové svetlo vo farbe ohňostroja (animovaná *Power*: rýchly záblesk a pomalé zhasnutie). Osvetlí mólo, divákov aj hladinu.

## Materiály

- **Iskra**: *Emission*, farba z *Color Ramp* (svetlé jadro → farba → tmavšia farba), jas sa náhodne mení podľa *Particle Info → Random*.
- **Jazero**: tmavá lesklá voda s jemnými vlnkami (*Noise → Bump*), odráža ohňostroj.
- **Breh a les**: tmavá silueta (posunutá mriežka so šumom). **Mestečko**: svietiace bodky (*Emission*).

## Nočná obloha a zvuk

- **Obloha**: HDRI `dikhololo_night_4k.exr` z Poly Haven (*World → Environment Texture*).
  Keď súbor v `assets/` chýba, scéna použije procedurálnu oblohu (prechod + hviezdy z *Voronoi*).
- **Zvuk**: `assets/fireworks-synth.wav` je vo *Video Sequenceri* (kanál 1, od snímku 1),
  pri renderi do FFmpeg sa uloží ako AAC. Zvuk je vlastný, zložený zo samostatných zvukov:
  - pri štarte každej rakety **hvizd** (stúpajúci tón + šum) počas celého letu,
  - pri výbuchu **rana** (hlboký úder + šum s dozvukom), posunutá o 7 snímkov (asi 0,3 s), lebo zvuk letí pomalšie než svetlo,
  - pri vŕbe, crossette a pivonke **praskanie** iskier,
  - stereo poloha podľa toho, kde na oblohe výbuch je (vľavo / vpravo).

> **Stav:** pôvodné súbory zo zadania (`dikhololo_night_4k.exr`, `fireworks.wav`) som nemal k dispozícii.
> Obloha je preto procedurálna (prechod + hviezdy) a zvuk je vlastný. Výmena za súbory zo zadania:
> 1. *World* → *Environment Texture* s `//assets/dikhololo_night_4k.exr` → *Background Color*.
> 2. *Video Sequencer* → vymeniť zvukovú stopu za `//assets/fireworks.wav` (*Add → Sound*) na snímky
>    výbuchov + 7 (40, 58, 70, 92, 106, 132, 144, 168, 176, 194, 208, 216 → zvuk od 47, 65, 77, …).
> 3. *Output → FFmpeg Video*, *Audio Codec: AAC* a vyrenderovať animáciu (*Ctrl+F12*).

## Render

- Eevee, 24 vzoriek, *Compositor → Glare (Bloom)* na žiaru, AgX High Contrast.
- *Motion Blur* je vypnutý: v Eevee rozmazával inštancie častíc. Stopu iskier robia pretiahnuté iskry natočené podľa rýchlosti.
- Kamery: `Camera 1 - from the pier` (24 mm, z móla) a `Camera 2 - wide` (18 mm, celok).
