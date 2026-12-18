# Fovea-Film
Film simulation mod for the Olympus PEN E-PL3: 120 film looks, Polaroids, light leaks and a date stamp, built on fovea. Includes a browser patcher for the firmware.
Built on [fovea](https://github.com/leanderkuehnel0/fovea), an open-source E-PL3 firmware mod,
with film looks from [M-Film](https://github.com/HNGSeries/mfilm-canon-film-simulation).

**[Firmware patcher](https://ofo10.github.io/Fovea-Film/)** ·
**[Download the latest release](https://github.com/ofo10/Fovea-Film/releases/latest)**


## Features
-Keeps all of Fovea's features 

- **Film picker on the Fn button**: scroll through film canisters, sorted into Color, Slide,
  Cinema, Cross, Instant, B&W and custom looks. Strength, grain, grain size and warmth can be
  adjusted in the picker.
- **120 film looks**:
  - 73 from M-Film (color tables by Pat David and spektrafilm, fitted to the E-PL3's own tone curves)
  - 21 Polaroid instant films: PX-70, PX-680, PX-100, Time Zero, 669, 690, Polachrome, 664, 665,
    667 and 672, with warm and cold versions
  - Tri-X 400, HP5 Plus, Velvia 50, Superia 400 and Acros Red from Pat David's film tables
  - Custom looks such as Aerochrome, Rose Matte, Cinestill and Bleach Bypass
- **Light leak**: when on, every shot gets its own random warm leak from the film edge, added to
  the raw image before the camera develops it.
- **Date stamp**: ' in the corner, in orange or red, like a film camera's date back.
- **Film grain and halation**, added to the raw image.
- **Live view shows the film**, and the film's name goes into the photo's EXIF.
<img width="853" height="1452" alt="p" src="https://github.com/user-attachments/assets/39bd6b24-bcbf-4686-8d05-2f54de61f477" />
<img width="2316" height="1305" alt="85806ff2-2272-40c4-abc1-b50c3c6e733a" src="https://github.com/user-attachments/assets/9c9cc29f-55f7-41c0-9062-4d892412b41d" />
<img width="2328" height="1428" alt="84d2bf07-441e-403f-8b10-4c170a519c44" src="https://github.com/user-attachments/assets/6b857e44-7701-4286-9c0f-9fb5a3f9dcbc" />

### What's different from M-Film

No "develop" mode: there's no loading a roll and developing it afterwards. Pick a film, shoot,
done.

## Install

You need an **Olympus PEN E-PL3 on body firmware 1.6** (Setup menu, Firmware). fovea supports no
other camera or version. If you are not on 1.6 update the camera beforehand

1. **Get the stock firmware** `OLY_E_086_1600_0000_0000.BIN`. It can't be shared here: find it
   yourself (dumps circulate online, or extract it from the Olympus updater).

 2.  .**Patch it** with the [firmware patcher](https://ofo10.github.io/Fovea-Film/). It runs
   in your browser, your file never leaves your computer, and it checks the file before and after
   patching. You get a zip containing `DCOLYMP/E0869999.BIN`.
   
3. **Flash it once**: the patcher page has the full steps. In short: full battery, lens off, unzip
   onto a freshly formatted card, hold **OK** while switching on, and wait for the orange lamp to
   finish. Then delete `DCOLYMP` from the card.
   
5. **Copy the plugin**: from the [latest release](https://github.com/ofo10/Fovea-Film/releases/latest),
   unzip `fovea-v9-sd-card.zip` and copy `FOVEA.BIN` and the `FOVEAART` folder into the root of
   the card.

To update later, just replace `FOVEA.BIN` and `FOVEAART`. You never need to flash again.

> [!CAUTION]
> Modified firmware can brick your camera. Never switch off or open the battery or card door
> while the orange lamp is lit, and never run a USB firmware update from a PC with `FOVEA.BIN` on
> the card. Use at your own risk.

## Using it

- **Fn button**: opens the film picker. Left and right change the film, up and down change the
  category, INFO adjusts, OK or a half press uses the film, the trash button turns the film off.
- **Settings**: MENU > Custom menu, tab J, last row **Fovea**. Light leak, date stamp, grain and
  the rest are there.
- Film grain takes about 4 to 5 seconds per photo to add. Turn it off if you want a quicker
  camera.

## Status

v9 is new. The Polaroid looks and the light leak haven't had much use on the camera yet. Issues
and sample photos are welcome.

## Known limitations

- **E-PL3 on body firmware 1.6 only.** fovea doesn't support other cameras or versions.
- **You need your own copy of the stock firmware**, and flashing modified firmware always carries a small risk of bricking the camera.
- **Film grain and effects are slow:** it adds about 4 to 5 seconds per photo, with the screen dark while it works. Turn it off for normal shooting speed. Some complicated effects can take longer 
- **Light leak adds time too.** I estimate about 1 to 2 seconds per photo, but it hasn't been measured on the camera yet.
- **Live view is a preview, not the final photo.** Grain, light leaks and the date stamp only appear in saved photos, and some films look simpler in live view than in the photo.
- **The film looks are close, not exact.** They're fitted to the E-PL3's own color, so everyday scenes match well, but very saturated colors can drift. MF IR 400, Kodachrome 25 and the XPro films are the weakest matches.
- **The date stamp uses the camera's clock**, so set the date and time correctly. On vertical photos the date runs up the side, as it did on film.
- **RAW+JPEG is untested.** The looks are designed for JPEGs.
- **The plugin's memory is almost full**, so only small features can be added from here.

## Possible future updates

- Faster light leak and grain, by splitting the work across both of the camera's processor cores.
- A light leak strength setting (subtle / strong).
- A favorites list in the film picker for quick access to the looks you use most.
- Better film accuracy, by refitting looks against real test photos from the camera.
- Freeing up memory to make room for more films or features.

## Credits and licenses

- [fovea](https://github.com/leanderkuehnel0/fovea) (MIT), built on
  [fenykl](https://github.com/atx/fenykl)
- [M-Film](https://github.com/HNGSeries/mfilm-canon-film-simulation) (GPL-2.0): the picker's
  canister art and film list
- Film color tables by Pat David (RawTherapee Film Simulation Collection) and spektrafilm by
  Andrea Volpato (CC BY-SA 4.0)

The source code, with each part's license notice, is in `fovea-v9-source.zip` in every release.
Film names are trademarks of their owners and only say which film a look imitates. This project
isn't affiliated with OM Digital Solutions, Olympus, fovea's authors, M-Film or any film maker.
