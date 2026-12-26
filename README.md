# Evangelion: Jo – English & French patch / Patch anglais et français

**English** | [Français](#français)

English and French translation patches for **Evangelion: Jo** (ヱヴァンゲリヲン：序) on PlayStation 2 (SLPS-25932).

| ![Misato in a daily-life conversation](images/dialogue.png) | ![Subtitles added to an in-game 3D cutscene](images/subtitles3d.png) |
|:---:|:---:|
| Daily-life conversations (French patch) | Subtitles added to the 3D cutscenes (French patch) |
| ![Translated tutorial page and diagram](images/tutorial.png) | ![Main menu with the patch credit](images/menu_en.png) |
| Tutorials, text and diagrams (French patch) | Main menu (English patch) |

---

## English

### About the game

*Evangelion: Jo* is a 3D action-adventure game by BEC, published by Namco Bandai Games in Japan only on June 4, 2009 (PS2 and PSP). It follows *Evangelion: 1.0 You Are (Not) Alone*, from Shinji's arrival in Tokyo-3 to Operation Yashima, then goes on with later events of the TV series.

- **Daily life**: walk around NERV HQ, school and Tokyo-3, talk with Misato, Rei, Asuka and the others, and choose conversation topics. A hidden attention value changes how each character treats Shinji, unlocks special scenes and leads to different endings. NERV's budget buys weapons and buildings, develops Eva skills and pays for repairs; mock battles let you train against Angels already defeated.
- **Battles**: real-time 3D fights against the Angels in the streets of Tokyo-3. Lock-on, dodge, guard, melee combos, rifles and the positron rifle. Neutralise the Angel's AT Field, watch your own field, the umbilical cable and the battery, and lure Angels into the armament buildings. Quick Trigger sequences replay the famous scenes of the series.

### Status

**Version 1.0.1: complete.**

The whole game is translated, in English or in French. Both patches were tested on PCSX2. Some mistakes may still be left: if you find one, please open an issue.

### What's translated

* Story scenes, daily-life conversations and forms of address
* Menus, profiles, loading screens, missions and tutorials
* Episode titles, title cards and credits
* Graphical elements containing text (HUD, tutorial diagrams, buttons, maps, etc.)
* Memory card messages
* **New**: subtitles for the in-game 3D cutscenes (Eva launches, battles…), which had none in the Japanese version
* **New**: subtitles for the in-battle radio calls ("Unit-01 here", "Power building destroyed!"…), which had no on-screen text originally

Voices stay in Japanese. The translation follows the official Evangelion terms (Eva Unit-01, Angel, AT Field, Third Child, NERV, GeoFront…).

### Installation

The patches are provided as **xdelta** files and must be applied to the original Japanese ISO of the game. Download them from the [Releases](../../releases) page.

#### Requirements

* A legal copy of the original Japanese ISO, unmodified
  (`Evangelion - Jo (Japan).iso`, `1 254 031 360` bytes, MD5 `d2295393df3d9b1003ff2d69c323a1dc`)
* `Evangelion_Jo_en.xdelta` (English) or `Evangelion_Jo_fr.xdelta` (French)
* An xdelta patching tool (Delta Patcher, xdelta UI, UniPatcher…)

The patch does not work on a compressed image (.chd, .cso…): decompress it to .iso first.

#### Applying the patch

1. Open your xdelta patching tool.
2. Select the original ISO as the source file.
3. Select the `.xdelta` file of your language as the patch.
4. Choose the name and location of the patched ISO, then start patching.
5. Play the patched ISO in PCSX2.

Command line: `xdelta3 -d -s "Evangelion - Jo (Japan).iso" Evangelion_Jo_en.xdelta Evangelion_Jo_EN.iso`

| Patched ISO | MD5 |
|---|---|
| `Evangelion_Jo_EN.iso` | `d429b376a5cc1ded6af5cbdb8b0c3755` |
| `Evangelion_Jo_FR.iso` | `fcb2dacd363407b2ff65ac4ea4d4f323` |

Tested on PCSX2 only, not on a real PS2.

### Known limitations

* Pictures taken from the anime (gallery, transitions), the small kanji building icons on the map and some screenshots inside tutorial pages keep their Japanese text.
* In battle, long radio subtitles overlap the portrait and gauges, as in the Japanese version.

### Credits

* Translation and patch: **[ChefBanXIII](https://github.com/ChefbanXIII)**, made with the help of Claude (Anthropic's AI)

Evangelion: Jo © khara, © GAINAX, © 2009 Namco Bandai Games. This is a free fan translation, not affiliated with Bandai Namco or khara. **This repository contains no game data**: never share the ISO, and requests for it will be closed.

---

## Français

Patchs de traduction anglaise et française pour **Evangelion: Jo** (ヱヴァンゲリヲン：序) sur PlayStation 2 (SLPS-25932).

| ![Le menu principal avec le crédit du patch](images/menu_fr.png) | ![Un combat contre un Ange](images/combat.png) |
|:---:|:---:|
| Menu principal (patch français) | Les combats contre les Anges |
| ![Les cartons de l'introduction](images/intro.png) | ![Les tutoriels traduits](images/tutorial.png) |
| Les cartons de l'introduction | Les tutoriels, texte et schémas |

### Le jeu

*Evangelion: Jo* est un jeu d'action-aventure en 3D de BEC, édité par Namco Bandai Games uniquement au Japon le 4 juin 2009 (PS2 et PSP). Il suit *Evangelion: 1.0 You Are (Not) Alone*, de l'arrivée de Shinji à Tokyo-3 jusqu'à l'opération Yashima, puis continue avec des événements plus tardifs de la série TV.

- **Le quotidien** : on se promène dans le QG de la NERV, au collège et dans Tokyo-3, on parle avec Misato, Rei, Asuka et les autres en choisissant les sujets de conversation. Une jauge d'attention cachée change l'attitude de chaque personnage envers Shinji, débloque des scènes spéciales et mène à plusieurs fins. Le budget de la NERV sert à acheter armes et immeubles, à développer les compétences de l'Eva et à payer les réparations ; les combats simulés permettent de s'entraîner contre les Anges déjà vaincus.
- **Les combats** : des affrontements en 3D et en temps réel contre les Anges, dans les rues de Tokyo-3. Verrouillage, esquive, garde, enchaînements au corps à corps, fusils et fusil positronique. Il faut neutraliser le Champ AT de l'Ange, surveiller le sien, le câble d'alimentation et la batterie, et attirer les Anges vers les immeubles d'armement. Les séquences Quick Trigger rejouent les grandes scènes de la série.

### État

**Version 1.0.1 : terminée.**

Tout le jeu est traduit, en anglais ou en français. Les deux patchs ont été testés sur PCSX2. Il peut rester des erreurs : si tu en trouves une, ouvre une issue.

### Ce qui est traduit

* Scénario, conversations du quotidien et appellations
* Menus, fiches, écrans de chargement, missions et tutoriels
* Titres d'épisodes, cartons et crédits
* Éléments graphiques contenant du texte (HUD, schémas des tutoriels, boutons, cartes, etc.)
* Messages de la carte mémoire
* **Nouveau** : sous-titres des cinématiques 3D (lancement des Eva, combats…), absents de la version japonaise
* **Nouveau** : sous-titres des annonces radio en combat (« Ici l'Unité-01 », « Immeuble d'alimentation détruit ! »…), muettes à l'écran à l'origine

Les voix restent en japonais. La traduction suit les termes officiels français d'Evangelion (Unité-01, Ange, Champ AT, Troisième Enfant, NERV, Geofront…).

### Installation

Les patchs sont fournis au format **xdelta** et s'appliquent sur l'ISO japonaise d'origine. Télécharge-les sur la page [Releases](../../releases).

#### Prérequis

* Une copie légale de l'ISO japonaise d'origine, non modifiée
  (`Evangelion - Jo (Japan).iso`, `1 254 031 360` octets, MD5 `d2295393df3d9b1003ff2d69c323a1dc`)
* `Evangelion_Jo_fr.xdelta` (français) ou `Evangelion_Jo_en.xdelta` (anglais)
* Un outil de patch xdelta (Delta Patcher, xdelta UI, UniPatcher…)

Le patch ne fonctionne pas sur une image compressée (.chd, .cso…) : décompresse-la d'abord en .iso.

#### Appliquer le patch

1. Ouvre ton outil de patch xdelta.
2. Choisis l'ISO d'origine comme fichier source.
3. Choisis le fichier `.xdelta` de ta langue comme patch.
4. Choisis le nom et l'emplacement de l'ISO patchée, puis lance le patch.
5. Lance l'ISO patchée dans PCSX2.

En ligne de commande : `xdelta3 -d -s "Evangelion - Jo (Japan).iso" Evangelion_Jo_fr.xdelta Evangelion_Jo_FR.iso`

| ISO patchée | MD5 |
|---|---|
| `Evangelion_Jo_FR.iso` | `fcb2dacd363407b2ff65ac4ea4d4f323` |
| `Evangelion_Jo_EN.iso` | `d429b376a5cc1ded6af5cbdb8b0c3755` |

Testé uniquement sur PCSX2, pas sur une vraie PS2.

### Limites connues

* Les images tirées de l'anime (galerie, transitions), les petites icônes en kanji des immeubles sur la carte et certaines captures d'écran des tutoriels gardent leur texte japonais.
* En combat, les sous-titres radio longs passent par-dessus le portrait et les jauges, comme dans la version japonaise.

### Crédits

* Traduction et patch : **[ChefBanXIII](https://github.com/ChefbanXIII)**, réalisés avec l'aide de Claude (l'IA d'Anthropic)

Evangelion: Jo © khara, © GAINAX, © 2009 Namco Bandai Games. Traduction de fan gratuite, sans lien avec Bandai Namco ni khara. **Ce dépôt ne contient aucune donnée du jeu** : ne partage jamais l'ISO, les demandes en ce sens seront fermées.
