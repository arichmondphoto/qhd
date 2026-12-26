# QHD for FTEQW

Faithful high-definition packs for Quake, made for our FTEQW fork:
**https://github.com/arichmondphoto/fteqw**

The packs are attached to this repository's Releases. They need the original Quake game data
(`id1/pak0.pak` and `pak1.pak`), which is not included. There are also packs for three mission packs: *Scourge of
Armagon*, *Dissolution of Eternity* and *Dimension of the Past*. Those need the mission pack's own game data too.

<img width="1280" height="802" alt="qhd-before-after-1280" src="https://github.com/user-attachments/assets/6f1a9edd-8763-421c-87a2-35bc1468e893" />

## Installing

You need our FTEQW build and the original Quake game data (`pak0.pak` and `pak1.pak` in your `id1` folder).

### From the Updates menu (recommended)

Our FTEQW build lists these packs in its Updates menu and downloads them for you.

1. Start the game and choose **Updates** from the main menu (or type `menu_download` in the console).
2. The first time, the game asks two questions:
   - **"Query updates list?"** Choose **Okay**.
   - **"Enable QHD packs from github.com/arichmondphoto/qhd"** Choose **Enable**.
3. Open the **QHD** and **Community** groups, and select each pack you want, so it's marked for
   installing. Selecting it again unmarks it. **QHD Normal Maps** also marks **QHD Textures**, which it
   needs.
4. Choose **Apply**, check the list of changes, and confirm. The packs download into your `id1` folder;
   `qhd_textures` and `qhd_normals` are large (about 375 MB and 760 MB), so they take a while.

The mission packs are in the **QHD** group too. *Scourge of Armagon* and *Dissolution of Eternity* also download their
status bar graphics, into the mission pack's own folder. Older builds of our FTEQW list those as separate HUD entries.

When a new release comes out, open **Updates** and choose **Mark Updates**, then **Apply**. To remove a pack,
select it again in the menu and apply.

### By hand

Download the `.pk3` files from this repository's Releases and put them in your Quake `id1` folder, next to
`pak0.pak` and `pak1.pak`. Two of them go somewhere else:

- `qhd_hipnotic_hud.pk3` goes in your `hipnotic` folder.
- `qhd_rogue_hud.pk3` goes in your `rogue` folder.

### Then

To use the Modern FPS particle style, choose **Modern FPS** in the particle menu (Options → Video Options →
Particles Options).

## The packs

### Made by us

| Pack | What it is |
|---|---|
| `qhd_textures.pk3` | High-resolution remakes of Quake's map textures. |
| `qhd_normals.pk3` | Normal and gloss maps for those textures, for per-pixel lighting. |
| `qhd_models.pk3` | Redesigned high-resolution skins for the player, monsters, weapons and items. They were designed for the original models in the original Quake (from the version 1.06 paks), not the 25th-anniversary remaster's models, so they won't line up on other models. |
| `qhd_particles.pk3` | **Modern FPS**, a particle style: modern explosions, impacts, smoke and lightning, with dark Quake 3-style wall marks and blood matched to the gibs. |
| `qhd_entities.pk3` | Entity files for the id1 maps, based on the Quake 25th-anniversary remaster, including its volumetric fog. It also has entity and lighting (`.lit`) files for the remaster's extra maps (*The Edge*, *Acrophobia*, *Base 32*, *Death 32*); those maps aren't included, and the files only apply if you have them. The five maps in `dm_maps.pk3` get fog too. |

#### Mission packs

Each one covers what's new in that mission pack. The mission packs also use many of the original game's textures and
models, so install `qhd_textures.pk3`, `qhd_normals.pk3` and `qhd_models.pk3` as well.

| Pack | Mission pack | Size | What it is |
|---|---|---|---|
| `qhd_hipnotic.pk3` | Scourge of Armagon | 390 MB | Textures and model skins, with normal and gloss maps. |
| `qhd_hipnotic_hud.pk3` | Scourge of Armagon | 11 MB | Status bar and console graphics. Goes in `hipnotic`. |
| `qhd_rogue.pk3` | Dissolution of Eternity | 625 MB | Textures and model skins, with normal and gloss maps. |
| `qhd_rogue_hud.pk3` | Dissolution of Eternity | 21 MB | Status bar and console graphics, and its extra skins for the original game's monsters. Goes in `rogue`. |
| `qhd_dopa.pk3` | Dimension of the Past | 155 MB | Textures, with normal and gloss maps. It has no new models or status bar graphics. |

The status bar graphics are made to match the ones in `qrp_hud_menus.pk3`.

#### How they were made

The textures and skins were remade with AI image models from the originals, then finished and checked
with our own tools. Throughout, efforts were made to retain Quake's original colour palette and the
features of each original texture (shapes, patterns, wear and lighting cues), so the game keeps its
original look at a higher resolution. The normal and gloss maps were generated from the remade textures.

The particle effects are drawn procedurally by our own tools, apart from the particle sheet described
under Credits below.

### From others

| Pack | What it is |
|---|---|
| `qrp_hud_menus.pk3` | High-resolution HUD, menu and console-font graphics from the Quake Revitalization Project. |
| `vispatches.pk3` | Visibility data for the id1 maps, so water surfaces can be drawn transparent. |
| `dm_maps.pk3` | Five classic community deathmatch maps. We added high-resolution versions of the mission pack textures that some of them use. |
| `quake_sound_bulb.pk3` | Higher quality versions of Quake's original sounds, by DeevDaRabbit. |

## Licence for our packs

`qhd_textures.pk3`, `qhd_normals.pk3`, `qhd_models.pk3`, `qhd_particles.pk3`, `qhd_entities.pk3`, the mission packs
and the textures we added to `dm_maps.pk3` are licensed under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/):
you may share and adapt them for any purpose, as long as you give credit. There are two exceptions (see below): the
particle sheet inside `qhd_particles.pk3`, which is GPL-3.0-or-later, and the parts of the two mission pack HUD files
that come from the Quake Revitalization Project. The packs from others keep their own terms.

## Credits and licences

**Quake** is a trademark of id Software. These are fan-made packs, not affiliated with or endorsed by
id Software, Bethesda or Nightdive Studios.

- **Quake Revitalization Project (QRP)**, http://qrp.quakeone.com (also http://facelift.quakedev.com) —
  HUD, menu and font graphics in `qrp_hud_menus.pk3`, from QRP's item textures v0.73 (2010): textures by
  Moon[Drunk], HUD faces by PrimeviL. QRP's readme is included in the pack. The QRP textures are copyright
  their respective authors and, collectively, the project, and are free to use in any project on the
  condition that it credits the Quake Revitalization Project and its URL. `qhd_hipnotic_hud.pk3` and
  `qhd_rogue_hud.pk3` are partly made from these graphics.
- **Deathmatch maps** (`dm_maps.pk3`), with the authors' readmes included where we have them. The maps and readmes are unmodified:
  - *Aerowalk* — Mattias "Preacher" Konradsson
  - *Ultrav* — Adriano "Escher" Lorenzini
  - *ztndm6* — Sten "ztn" Uusvali. Copyright (c) 1998 Sten Uusvali; may be distributed electronically
    only free of charge and unmodified, with its text file included unmodified.
  - *povdmm4* — povo-hat
  - *Skull* — author unknown
- **Vispatches** (`vispatches.pk3`) — community visibility patches for the id1 maps; author not
  recorded in the pack.
- **Quake Sound Bulb** (`quake_sound_bulb.pk3`), by DeevDaRabbit —
  higher quality versions of Quake's sounds, from [Slipseer](https://www.slipseer.com/index.php?resources/quake-sound-bulb-higher-quality-audio-for-quake-1.110/).
  Two sounds (`doors/doormv1.wav` and `plats/medplat1.wav`) had their loops repaired for QHD.
- **Particle sheet** (`particles/fteparticlefont.png` in `qhd_particles.pk3`) — derived from Xonotic's
  particle sheet, copyright Team Xonotic and its contributors, under the GNU General Public License
  version 3 or later; the flare and bubble tiles are our own. The pack includes its credits file and
  the GPL-3 text.
