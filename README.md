# BMO Magic Switch

A cute desk console in **one HTML file**. A BMO-style face that blinks, reacts and talks, shows your **3D printers**, and switches your **lights and smart plugs** with a magic-circle spell. Made to run full-screen on an old tablet or handheld (I use a Nintendo Switch running Android with Fully Kiosk). It talks to **Home Assistant**.

> Fan-made, non-commercial project. Not affiliated with or endorsed by Cartoon Network. BMO and Adventure Time belong to their owners.

| Face | Printers | Magic circle |
|---|---|---|
| ![BMO face](docs/face.png) | ![Printer page](docs/printers.png) | ![Magic circle light switch](docs/magic-circle.png) |

## What it does
- **Page 1 – Face:**
  - BMO blinks, looks around and follows your finger.
  - Poke BMO and it reacts with a face, plus a voice if you add sound clips.
  - It reads tiny books when bored and falls asleep at night.
  - Printing printers show as progress bars at the top, sorted by least time left. Problems show as red lines.
- **Page 2 – Printers:** one card per printer, with progress, time left, finish time, layer, temperatures, the camera picture and errors.
- **Pages 3 and 4 – Magic circle:**
  - Your lights and plugs sit on a turning magic circle. Tap one to "cast" it on or off with a spark spell.
  - Also has **All on / All off**, and a **Colour** button with a hue ring for colour lights.
  - Plugs show their watts.
- **Demo mode:** with no Home Assistant it shows a pretend printer and pretend lights, so you can try it right away.
- **Self-update:** when you replace `bmo.html` on the server, open screens reload by themselves within a few minutes.

## Try it in 10 seconds
Download this repo and open `bmo.html` in Chrome or Edge. It starts in **demo mode**.

How to use it:
- **Swipe left/right** (or use the arrow keys) to change pages.
- **Hold a finger on the screen for 1 second** (or press `S`) to open **Settings**.

> Opening the file straight from a folder works for demo mode. For sounds and Home Assistant, serve it from a web server (next step).

## Use it with Home Assistant
1. **Copy the files to Home Assistant:** put `bmo.html` and the `Sound` folder into `/config/www/`. You can use the *File editor* or *Samba share* add-on.
2. **Open it:** go to `http://<your-home-assistant>:8123/local/bmo.html`.
3. **Log in:** if you are logged in to Home Assistant in the same browser, it connects by itself.
   - For a kiosk that should never need a login, make a **long-lived access token**: Home Assistant → your profile → *Security* → *Long-lived access tokens* → *Create token*.
   - Paste the token into BMO **Settings → Home Assistant → Access token**.
4. **Kiosk device:** on the tablet or Switch, open the same address full-screen. **Fully Kiosk Browser** works well.

> 🔒 Keep your token private. Paste it only into the Settings screen, **never into `bmo.html`**. Files in `/config/www` can be opened by anyone on your network without a password.

### What it finds by itself
- **3D printers:** any printer from the **[Bambu Lab integration](https://github.com/greghesp/ha-bambulab)** (HACS), found through its `sensor.*_print_progress` entity. Up to 6 printers are shown.
- **Lights:**
  - Every `light.*` appears on the magic circle, up to 18 per page.
  - Lights with **เขียว** ("green") in their name go to the second, green circle page. Edit `ROOMS` in the code to use your own word.
- **Plugs:** every `switch.*` whose device class is `outlet`.
- **Hidden on purpose:** printer lights and printer plugs (chamber light, "A1", "P1S", "3D" …), so *All off* never cuts power to a print. Edit `PRINTER_WORDS` to change this.

## Sounds
- **Light and magic sounds:** `Sound/light*.MP3` and `Sound/magic*.MP3`. These are included.
- **BMO's voice:** not included. Add your own short clips (your own recording, or ones you have the right to use) to `Sound/Bmo/`.
  - List each one in `VOICE_LIST` in `bmo.html`: `['hello.mp3', 'talk', 'u']`.
  - The second value is the face to make: `'talk'`, `'angry'`, `'cry'`, `'excited'` …
  - The third value is the eyes while talking: `'u'` = happy and shut, `'dot'` = open.
  - Two more clips are played on print events:
    - `Sound/Bmo/Start.MP3` when a print starts;
    - `Sound/Bmo/ปริ้นเสร็จแล้ว.mp3` ("print finished") when a print ends.
    - Rename them in `SND` if you like.
- A browser only plays sound after the screen has been touched once.
- **Settings → Sound test** shows whether the sound engine is running. **🔧 Fix sound** restarts it.
- Settings has a **Sounds On/Off** switch.

## The parcel box (optional extra)
- The small parcel box on the face prints a shipping label on a Bluetooth label printer: BMO "throws up" a rainbow while it prints.
- It needs two `shell_command` services in your own Home Assistant:
  - `check_label_printer`: should exit with code 0 when the printer answers.
  - `print_shop_label`: prints your saved label picture.
- Without them the box simply stays grey. If you don't want it, delete the `lbl` button in the HTML.

## Make it yours
Everything is in `bmo.html` (HTML + CSS + JavaScript, no build step, no libraries). Good places to start:

| Change | Look for |
|---|---|
| Colours of the face page | `--bg`, `--ink` at the top of the `<style>` |
| Faces and reactions | `EXPR = {` (each face is a few `pose(...)` frames) |
| Book titles BMO reads | `BOOK_TITLES` |
| Which lights go on which page | `ROOMS` |
| Hide more devices | `PRINTER_WORDS` |
| Spell colours | `SPELL` |

The face is drawn on a 1280×720 canvas and scales to any screen.

## Tested with
- Fully Kiosk Browser on Android (Nintendo Switch).
- Chrome and Edge on a PC.
- Home Assistant OS on a Raspberry Pi 4.

## License
- **Code:** MIT (see `LICENSE`).
- **Sound effects in `Sound/`:** shared for use with this project.
- BMO and Adventure Time are trademarks of their owners. This is a fan project.
