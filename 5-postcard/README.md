# 5 – Vianočná pohľadnica: Adlerka

![Pohľadnica](postcard.png)

Zadanie: vianočná pohľadnica s tematikou **Adlerky** (SPŠE Karola Adlera). Scéna má
3 vlastnoručne vymodelované modely, materiály, osvetlenie a nastavenú kameru na render.

Téma je elektrotechnika v snehu: vianočný stromček z dosky plošných spojov,
integrovaný obvod zabalený ako darček a reťaz LED svetielok.

## Súbory

| Súbor | Popis |
| --- | --- |
| `postcard.blend` | Scéna pohľadnice (Blender 5.0+, Cycles), fonty sú zabalené v súbore |
| `postcard.png` | Kamera 1: pohľadnica (1800 × 1200, pomer 3 : 2) |
| `postcard-chip.png` | Kamera 2: detail čipu ADLERKA |
| `postcard-tree.png` | Kamera 3: detail stromčeka |
| `postcard-animation.mp4` | Animácia pohľadnice (5 s, 24 fps, Eevee) |
| `postcard-animation.gif` | Animovaný náhľad pohľadnice |
| `cube-animation.blend` | Animovaná kocka: pozícia, rotácia, mierka a farba (Eevee) |
| `cube-animation.mp4` | Video kocky (5 s, 1280 × 720, ide dokola) |
| `cube-animation.gif` | Animovaný náhľad kocky |

| Detail čipu | Detail stromčeka |
| --- | --- |
| ![](postcard-chip.png) | ![](postcard-tree.png) |

## Modely (vlastnoručne vymodelované)

**1. Stromček z dosky plošných spojov (PCB)**
- Obrys stromčeka nakreslený ako 2D krivka (3 poschodia, ovisnuté konáre), *Extrude* 3,2 mm = hrúbka dosky.
- Dve rovnaké dosky zasunuté do seba krížom (otočené o 90°), stojan je zaoblená kocka.
- Na doske je potlač **ADLERKA / REV 2027** (textový objekt).
- **LED diódy** na koncoch konárov: profil roztočený okolo osi (*Spin / Screw*: lem, telo, kupolka) a dve nožičky (valce).
- **Rezistory** ako ozdoby: roztočený profil (hrubšie konce, tenší stred), farebné prúžky a nožičky.
- Hviezda na vrchu: vytiahnutá 2D krivka so zaobleným okrajom (*Bevel*), zlatý kov.

**2. Integrovaný obvod DIP-16 ako darček**
- Puzdro: zaoblená kocka. Výrez na strane pinu 1 a jamka sú vyrezané *Booleanom (Difference)*.
- 16 nožičiek: rameno a ohnutá nožička z malých kvádrov.
- Potlač **ADLERKA / PF 2027 • SPŠE**, okolo puzdra červená stuha a mašľa (krivky z úlohy 4).

**3. Reťaz LED svetielok**
- Drôt je 3D Bézierova krivka s *Bevel Depth*.
- 19 LED rozmiestnených v rovnakých rozostupoch po dĺžke krivky, natočených podľa smeru drôtu.

Ďalej v scéne: 3D nápis **ADLERKA** (text s *Extrude* a *Bevel*) zapichnutý v snehu, ihličnany v pozadí a padajúci sneh.

## Materiály

| Materiál | Ako |
| --- | --- |
| PCB | zelená spájkovacia maska, procedurálne medené cesty (*Noise* + čiary z *Fract*) a zlaté plôšky, *Bump*, lak (*Coat*) |
| LED | farebné sklo (*Transmission*) so svietením (*Emission*), 5 farieb |
| Rezistory | modré telo s farebnými prúžkami (*Object Z → Color Ramp Constant*), 3 hodnoty: 1k, 4k7, 220 Ω |
| Čip | čierny epoxid, cínované kovové nožičky, biela potlač |
| Sneh | biela s *Subsurface*, *Bump* a trblietky (*Voronoi → Emission*) |
| Nočná obloha | prechod tmavomodrej (*Gradient*) a hviezdy (*Voronoi*) vo *World* shaderi |

## Osvetlenie

| Svetlo | Typ | Účel |
| --- | --- | --- |
| Moon | Sun, uhol 1°, modrastý | mesačné svetlo, ostré tiene na snehu |
| Key light (warm) | Area | teplé hlavné svetlo spredu zľava |
| Rim light | Area | studený obrys stromčeka zozadu |
| Tree glow 1, 2 | Point | teplé svetlo od LED na sneh |
| LED, svetlá v diaľke | Emission | svietiace diódy, bokeh v pozadí |

**Kompozícia** (*Compositor*): *Glare → Bloom*, žiara okolo LED a svetiel.

## Kamera

- `Camera 1 - postcard`: 40 mm, f/5,6, ostrí na stromček, pozadie je rozmazané (hĺbka ostrosti).
- Text pohľadnice (**Veselé Vianoce**, **a úspešný nový rok 2027**, **praje Adlerka**) je rodičovaný ku kamere, takže je vždy v zábere.
- `Camera 2 - chip detail`, `Camera 3 - tree detail`: detailné zábery.
- Detailné kamery sa zapínajú ručne (*Ctrl+Numpad 0*), na časovej osi je kvôli animácii len marker kamery pohľadnice.

Render: Cycles, 192 vzoriek, denoising, AgX, 1800 × 1200.

## Animácia

![Animácia pohľadnice](postcard-animation.gif)

Podľa videí [Animation for Beginners](https://www.youtube.com/watch?v=CBJp82tlR3M)
a [Animation Quick Start Guide](https://www.youtube.com/watch?v=1_WbNMZplIQ) (Ryan King Art):
kľúčové snímky (*I*), typy interpolácie a easing v *Graph Editore* a F-Curve modifikátory.

| Čo | Ako | Snímky |
| --- | --- | --- |
| Kamera sa priblíži | `location` a `focus distance`, *Bezier* (ease in / ease out) | 1 → 100 |
| Čip spadne do snehu a odrazí sa | `location Z`, interpolácia *Bounce*, *Ease Out* | 12 → 40 |
| Text pohľadnice „vyskočí“ | `scale` 0 → 1, interpolácia *Back* (prekmit), postupne po riadkoch | 34 → 68 |
| Hviezda sa točí stále dokola | `rotation Z`, *Linear* + modifikátor *Cycles* | celá animácia |
| LED blikajú | *Emission Strength* materiálov, *Constant* + *Cycles*, každá farba posunutá | celá animácia |
| Sneh padá | `location Z` celého objektu snehových vločiek, *Linear* | 1 → 120 |
| Svetlo stromčeka bliká | `energy` bodových svetiel + modifikátor *Noise* | celá animácia |

- 120 snímkov pri 24 fps (5 s). Animáciu som renderoval v Eevee (900 × 600), lebo Cycles by trval asi 12 minút na snímok. Statické obrázky sú z Cycles.
- Markery detailných kamier som z časovej osi odstránil, aby animácia ostala celý čas na kamere pohľadnice. Detailné kamery sú v súbore ďalej.

## Animovaná kocka

![Animovaná kocka](cube-animation.gif)

Cvičná animácia podľa tých istých videí: kocka s očami (aby bolo vidieť otáčanie), 12 kľúčových
snímkov na štyroch vlastnostiach, 120 snímkov pri 24 fps.

| Vlastnosť | Čo robí | Ako |
| --- | --- | --- |
| **Pozícia** (`location`) | skočí doprava, potom sa vráti späť na štart | kľúče *I → Location*, dopady *Linear*, let *Bezier* |
| **Rotácia** (`rotation_euler`) | salto pri skoku (Y −180°), otočka okolo zvislej osi (Z 360°), prevrátenie pri skoku doprava (X 180°) | kľúče *I → Rotation* |
| **Mierka** (`scale`) | *squash & stretch*: pri odraze a dopade sa sploští (1,3 × 1,3 × 0,7), vo vzduchu natiahne, v strede narastie na 1,6× | kľúče *I → Scale* |
| **Farba** (*Base Color* materiálu) | červená → žltá → zelená → modrá → fialová → červená | kláves *I* nad farbou v materiáli |

- Posledný kľúč (snímka 120) je rovnaký ako prvý a všetky krivky majú modifikátor *Cycles*, takže animácia ide plynule dokola.
- Pri sploštení sa kocka zároveň posunie nadol, aby stále stála na podlahe.
- Scéna: štúdiové pozadie so šachovnicou na podlahe (aby bol pohyb čitateľný), *Sun* s ostrým tieňom, modrastý *Fill*, kamera 45 mm. Eevee s *Motion Blur*.

