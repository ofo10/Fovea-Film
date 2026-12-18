# Fovea-Film
<img width="2400" height="1776" alt="fovea-1-picker-favorites" src="https://github.com/user-attachments/assets/a7933685-40fe-4a7b-af3e-6bd7d106e8d9" />
<img width="2400" height="1730" alt="fovea-2-film-looks" src="https://github.com/user-attachments/assets/2fe2d3d1-7fd7-4753-b84e-b0ed73579b69" />
<img width="2400" height="1552" alt="fovea-3-extras" src="https://github.com/user-attachments/assets/1eba6167-7b82-48d7-8c55-38b6ea0b056f" />
<img width="2400" height="2470" alt="fovea-4-xpan-zebra-date-leak" src="https://github.com/user-attachments/assets/6556e9c3-abb8-4544-88a1-fb4813f3ef99" />


Film simulation mod for the Olympus PEN E-PL3: 161 film looks, Polaroids, light leaks and a date stamp, built on fovea. Includes a browser patcher for the firmware.

Built on [fovea](https://github.com/leanderkuehnel0/fovea), an open-source E-PL3 firmware mod,
with film looks from [M-Film](https://github.com/HNGSeries/mfilm-canon-film-simulation).

**[Firmware patcher](https://ofo10.github.io/Fovea-Film/)** ·
**[Download the latest release](https://github.com/ofo10/Fovea-Film/releases/latest)**

**Film looks**

- **161 film looks in 7 tabs, by maker:** Kodak, Fujifilm, Polaroid, Leica, Other, B&W
  and Extras. Includes M-Film's film emulations, Polaroid instant films and 16 Leica looks.
- **Film picker:** press Fn in live view for an M-Film style carousel of film canisters. Left/Right
  picks a film, Up/Down changes tab, INFO adjusts, OK uses it, DEL turns the film look off.
- **Favorites:** press Fn on any look in the picker to star it. Starred looks get their own
  first tab, and the stars are saved on the card.
- **Live colours:** the chosen look shows in live view, not only on the photo.
- **Per-film adjustments:** strength and warmth, plus each film's own grain.

**Film character**

- **Film grain** in two sizes, from a real film scan.
- **Halation:** a red glow around bright highlights, like film without an anti-halation
  layer.
- **Light leaks:** a different random leak on each shot.
- **Date stamp:** orange or red, like a 90s point-and-shoot.
- **XPan frame:** black bars outside a 65:24 panoramic strip, in live view and on the photo.

**Extras: 25 fun looks**

- **Retro screens and cameras:** Game Boy, Game Boy Camera, Game Gear, Virtual Boy,
  Tamagotchi, 8-bit PC, 1-Bit Mac, CRT Phosphor.
- **Special effects:** Night Vision, Heat Vision, Thermal, X-Ray, Wireframe, Etch Sketch,
  Swirl Glass, Acid Trip.
- **Print and film styles:** Newspaper, Receipt, Comic, Solarize, Redscale, Disposable,
  35mm Print, Expired.
- **Effects on/off:** switch off a look's picture effect to keep its colours and save at
  normal speed (looks may produce no/little difference with effects off).

**Shooting aids**

- **Focus peaking:** Low, Medium or High.
- **Zebra:** stripes over the brightest areas, at 95% or 100%.
- **Live histogram:** red when highlights clip. With XPan on, it counts only the strip.
- **On-screen info:** focus meter, focus distance, depth of field, battery percentage and
  the current film's name.
- **Manual lenses:** set the focal length and aperture of a lens without contacts, and they
  are written into the photo's EXIF.
- **MySet support:** saving a MySet saves the film look and fovea's settings with it.

### What's different from M-Film

No "develop" mode: there's no loading a roll and developing it afterwards. Pick a film, shoot,
done.

## Install

You need an **Olympus PEN E-PL3 on body firmware 1.6** (Setup menu, Firmware). fovea supports no
other camera or version. If you are not on 1.6 update the camera beforehand

1. **Get the stock firmware** `OLY_E_086_1600_0000_0000.BIN`. It can't be shared here: find it
   yourself (dumps circulate online, or extract it from the Olympus updater).
2. **Patch it** with the [firmware patcher](https://ofo10.github.io/Fovea-Film/). It runs
   in your browser, your file never leaves your computer, and it checks the file before and after
   patching. You get a zip containing `DCOLYMP/E0869999.BIN`.
3. **Flash it once**: the patcher page has the full steps. In short: full battery, lens off, unzip
   onto a freshly formatted card, hold **OK** while switching on, and wait for the orange lamp to
   finish. Then delete `DCOLYMP` from the card.
4. **Copy the plugin**: from the [latest release](https://github.com/ofo10/Fovea-Film/releases/latest),
   unzip `fovea-v19-sd-card.zip` and copy `FOVEA.BIN` and the `FOVEAART` folder into the root of
   the card.

To update later, just replace `FOVEA.BIN` and `FOVEAART`. You never need to flash again.

> [!CAUTION]
> Modified firmware can brick your camera. Never switch off or open the battery or card door
> while the orange lamp is lit, and never run a USB firmware update from a PC with `FOVEA.BIN` on
> the card. Use at your own risk.

## Opening the fovea menu

1. **Show the Custom menu.** Press MENU, open the Setup menu (wrench), choose
   **Menu Display** and set **Custom Menu** to **On**. Without this, the camera hides the
   Custom menu (gear icon) and the fovea row with it.
2. Press **MENU**, open the **Custom menu** (gear) and go to tab **J**.
3. The last row of tab J is **Fovea**. Press **OK**.
4. Use **Up/Down** to choose a row and **Left/Right** to change it. Changes apply at once and
   are saved two seconds later. **MENU** goes back.
5. **More** (the last row) opens a second page: lens settings, the extra on-screen info
   (depth of field, focus distance) and diagnostics.

In live view, **Fn** opens the film picker. Inside the picker, Fn stars a look for the
Favorites tab and MENU closes it.

If there is no Fovea row in tab J, the plugin is not running, or it could not install its
menu: check `FOVEA.LOG` on the card for a line starting `ui install`.

## Using it

- **Fn button**: opens the film picker. Left and right change the film, up and down change the
  category, INFO adjusts, OK or a half press uses the film, the trash button turns the film off.
- **Settings**: MENU > Custom menu, tab J, last row **Fovea**. Light leak, date stamp, grain and
  the rest are there.
- Film grain takes about 4 to 5 seconds per photo to add. Turn it off if you want a quicker
  camera.

## Known limitations

**Cameras**

- Made for the Olympus E-PL3 with body firmware 1.6.
  
**Film looks and effects**

- Film looks are close fits, not exact copies: each one (M-Film's films, the Leica looks
  fitted from LUTs) is rebuilt from the camera's own colour matrix and tone curves, which
  cannot reproduce every LUT perfectly.
- Picture effects (the Extras marked with a clock: pixels, scan lines, Swirl Glass and so
  on) take a few seconds after each shot, during which the camera is busy. Set
  **Effects: Off** to keep a look's colours and save at normal speed.
- Live view shows a look's colours, not its picture effect: you see the effect only on the
  photo.
- What these do to RAW (ORF) files has not been checked
- Some Extras depend on the scene: Etch Sketch and Wireframe want clear shapes on plain
  backgrounds (busy textures turn to noise), 1-Bit Mac is very sensitive to exposure,
  and Heat Vision/Thermal colour by brightness, not real heat. Their effects have fixed
  settings for now.

**XPan**

- XPan is a frame, not a crop: the JPEG stays full size with black bars above and below a
  65:24 strip. Crop the bars off afterwards for a panoramic file.

**On-screen info**

- On some boots fovea's on-screen info (battery %, focus meter, film tag) does not appear;
  switching the camera off and on again fixes it.

**Card and files**

- The film looks, picker screens and grain live in the `FOVEAART` folder on the card. A
  missing or partly copied folder shows "FOVEAART missing on card"; copy the whole folder
  again and let the copy finish before removing the card.
- Settings are in `FOVEA.CF0`/`FOVEA.CF1` and favorites in `FOVEA.FAV`; delete them to
  reset. Delete `FOVEA.BIN` to boot the camera as stock.

## Possible future updates

- Faster effects: time every Extras effect on the camera and speed up the slowest.
- Better film accuracy, by refitting looks against real test photos from the camera.
- Freeing up memory to make room for more films or features.
- **More cameras:** a porting guide for other Olympus PEN and OM-D bodies, and a supported
  cameras table.

## Credits and licenses

- [fovea](https://github.com/leanderkuehnel0/fovea) (MIT), built on
  [fenykl](https://github.com/atx/fenykl)
- [M-Film](https://github.com/HNGSeries/mfilm-canon-film-simulation) (GPL-2.0): the picker's
  canister art and film list
- Film color tables by Pat David (RawTherapee Film Simulation Collection) and spektrafilm by
  Andrea Volpato (CC BY-SA 4.0)

The source code, with each part's license notice, is in `fovea-v19-source.zip` in every release.
Film names are trademarks of their owners and only say which film a look imitates. This project
isn't affiliated with OM Digital Solutions, Olympus, fovea's authors, M-Film or any film maker.
