# Floor3D Snapshot Card

Turn the 3D model behind a [floor3d-card](https://github.com/adizanni/floor3d-card), [floor3dpro-card](https://github.com/levonisyas/floor3dpro-card) or [floor3dx-card](https://github.com/FortranFour/floor3dx-card) into a **fast, tappable floor plan** with simple room controls — for wall tablets, phones, guests and anyone who doesn't need the full 3D experience.

Built-in sample:
![Card](docs/card.png)

Actual card created from existing floor3dx-card:
<img width="1260" height="737" alt="Screenshot 2026-10-16 191650" src="https://github.com/user-attachments/assets/c1a57fe4-2707-4400-99bc-a1c4d8619cdf" />


- **Static and light.** The card shows a pre-rendered isometric picture of your model. Tablets and phones download one ~34 KB module and two images (typically 100–200 KB); no 3D runs on them.
- **Tap a floor, get its controls.** Each room's floor is the button. The selected room is washed in your theme color, rooms with something on glow amber, and a mouse hover names the room. Pins stay hidden so the picture stays clean (a **Labels** toggle shows them).
- **Built from your floor3d card.** The visual editor finds floor3d cards in your dashboards, loads the model, detects rooms, names them, and places the card's lights, switches, fans, covers, media players, thermostats and locks into the room each one stands in. You review and edit.
- **Four styles.** Standard, or the Neon, Blueprint and Day look themes of [floor3dx-card](https://github.com/FortranFour/floor3dx-card), each on its own stage color.
- **See-through walls.** One slider makes every wall transparent by the amount you choose, so rooms behind walls show and can be tapped.
- **Any view angle.** Turn (Y), tilt (X) and roll (Z) the model in a live 3D preview in the editor. The picture is always an orthographic, true-scale projection.
- **Sunlight (optional).** Shading and wall shadows follow the real sun across your house through the day, from your Home Assistant location and a north direction you set. Dawn and dusk turn warm, night turns a muted blue, and rooms with lights on glow after dark.
- **Guest mode** (on by default): locks can only be locked, garage doors and gates only closed, alarms are read-only, TV volume is capped, thermostats can be limited to a range. Any entity can also be marked *Hide in guest mode* in the room editor (`guest_hidden: true`): while guest mode is on, it has no tile, doesn't count towards the room's lights-on, and the card won't control it.

| Editor | Phone |
|---|---|
| ![Editor](docs/editor.png) | ![Phone](docs/phone.png) |

## Install

**HACS:** HACS → ⋮ → *Custom repositories* → add `https://github.com/FortranFour/floor3d-snapshot-card` as type **Dashboard**, then install *Floor3D Snapshot Card*. HACS adds the resource `/hacsfiles/floor3d-snapshot-card/floor3d-snapshot-card.js`.

**Manual:** download all files attached to the [latest release](https://github.com/FortranFour/floor3d-snapshot-card/releases) into `/config/www/floor3d-snapshot-card/` and add `/local/floor3d-snapshot-card/floor3d-snapshot-card.js` as a JavaScript module resource. Keep the other files beside it — the editor loads them on demand.

## Set up (visual editor)

Add a card → **Floor3D Snapshot**, then work down the editor:

1. **Model** — *Find floor3d cards in my dashboards* lists every floor3d-family card you can read; pick one (or two, e.g. house and detached garage — the second is placed beside the first). Or paste a model URL (`.glb`, `.gltf` or `.obj` + `.mtl`).
2. **Rooms** — *Detect rooms from the model* (run it again any time: it adds newly detected entities to your rooms and keeps your edits, and entities you removed stay out until you press *Restore*) finds the floor objects (`room_N_1`, as Sweet Home 3D exports them), names each room from the floor3d entity bound to that floor (e.g. `input_button.floor3d_kitchen` → *Kitchen*), and assigns the floor3d card's entities to the room they stand in. Tick *Also add sensors* first if you want temperatures, doors and windows too. Then rename rooms, change icons, add or remove entities, set labels, reorder. Rooms without a floor object (a porch, or a group like *Outdoor Lighting*) show as a pin on an anchor object; the editor suggests anchors from the floor3d objects bound to the room's entities. A room with neither appears as a button under the map.
3. **Snapshot** — pick a style, set the view (open *Show 3D preview* and drag, or use the Turn / Tilt / Roll sliders), then *Render snapshot*. Rendering runs in your browser (a few seconds to ~20 s for a large house) and the two images are saved in Home Assistant's image store. If you later change rooms, models or the view, the editor marks the snapshot *Out of date*.
4. **Sunlight** — optional; see below.
5. **Display** — title, starting room, layout, height, guest-mode limits, and optionally the indoor temperature, the weather and the date and time beside the title. On a phone they wrap onto their own row under the title.

> Rendering needs WebGL in the browser you edit from (any desktop browser). Guests never need it.

## Filling the screen

On a wall tablet the card can be the whole page: put it alone in a **Panel** view and set `height` (*Display → Height*).

```yaml
height: 100dvh                                    # header hidden (kiosk mode)
# height: calc(100dvh - var(--header-height))     # header shown
```

The card is then exactly that tall. With the map beside the controls, the map fits the space under the title and a long room scrolls inside its panel; with the map above the controls (a phone), the two scroll together inside the card. `height` takes any CSS length, or a number of pixels. `dvh` falls back to `vh` in browsers without it. Without `height`, the card is as tall as its content, as before.

The card sizes itself, so this needs no styling add-on (card-mod, UIX) and is in place from the first frame. Sizing the card from such an add-on instead can fail on a first, uncached load: the add-on styles a card inside a wrapper card only when the card first draws, and misses it if it finishes loading after that.

## Styles

![Standard, Neon, Blueprint and Day on the demo house](docs/styles.png)

*Style* in the Snapshot section offers the standard clay look and the look themes of floor3dx-card 2.x. The first three come from NeonPlan 3D and NextFloor:

- **Neon:** dark navy surfaces with glowing edge lines; *Edge color* sets the glow (default `#37e0ff`).
- **Blueprint:** shades of blue with pale edge lines.
- **Day:** light grey surfaces with dark navy lines.
- **Paper** (0.6): an architect's drawing, cream card with ink lines.
- **Ember** (0.6): charcoal with a warm cast and amber lines.
- **Pastel** (0.6): the model's own colors, lightened and softened, on a pale stage.
- **Custom colors** (0.6): your own. Four pickers appear under the style: *Dark* (where the model is dark), *Light* (where it is bright), *Edges* and *Stage*; *More custom colors* adds separate light tones for walls and floors, a stage color for daytime, and how much of the model's own hue shows through. The same colors as floor3dx-card's `look.custom`, and *Find floor3d cards* copies them from a card that uses the custom theme.

Each theme recolors surfaces per pixel, so textures still show as pattern. Walls (`wall…` objects) and floors (`room…`, `floor…`) get their own tints. Bright, saturated colors keep their color. The card shows the picture on the theme's stage color; with sunlight on, the stage runs from its night color to its day color. If the floor3dx card you pick in *Find floor3d cards* has a `look.theme` or a `north`, the editor copies them in.

## A switch and the bulb behind it

A wall switch that powers a smart bulb has its on/off on one entity (`switch.…`) and its brightness on another (`light.…`). Give the room entry a `dimmer`: the tile still switches the switch, and while it's on, it shows the bulb's brightness and a slider that sets it. The editor shows a *Dimmer* field under every switch, and fills it automatically from the floor3d card's `color_entity` (floor3dx-card's link from a switch to the bulb behind it) when you detect rooms or run *Find floor3d cards*.

## Light controls

A light that is on can show up to three controls: a **brightness** slider, a **white warmth** slider (bulbs with color temperature), and a **color wheel** of pastel swatches, white in the middle and eight hues around it (color bulbs; the current color is ringed). Each appears only when the bulb supports it. *Display → Light controls* switches each one on or off for the whole card; color swatches are off by default while guest mode is on. A single tile can override that with *Light controls on this tile* in the room editor:

```yaml
- entity: light.living_room_lamp
  controls: [brightness, white]   # [] for on/off only; omit to follow the card
```

## Tabs

Turn on *Display → Property / Rooms / Comfort tabs* (`tabs: true`) for a tab bar under the title:

- **Property**: the map and the selected room's controls, as without tabs.
- **Rooms**: a button for every room, showing how many lights are on, beside the selected room's controls. Rooms with the same `group` (say *House*, *Garage*, *Outside*) are listed together under that heading.
- **Comfort**: every thermostat on the card in one place, with the same guest-mode limits as in its room. The tab appears only when the card has a thermostat.

`tabs` can also be a list, such as `[property, comfort]`, to show only some tabs. `default_tab` picks the tab the card opens on.

## Text and picture panels

A floor3d card often shows sensor values and pictures on flat panels in the model (`type3d: text` and `type3d: image`). In a static snapshot those are blank frames, so the card hides them: *Find floor3d cards* records, per model, the objects the card binds as text or pictures, and the render hides each one (resolved as floor3d does, by the first object of that name) together with unused spares beside it, i.e. flat objects of the same size and name family, such as the empty slots in a stack of label frames. Untick *Hide the floor3d card's text and picture panels* in the Snapshot section to keep them. *Hide objects matching* (Advanced) still hides anything else by name, in every model.

**Edge lines without the seams.** An exported model has lines that are not outlines: a straight wall exported in segments shows a joint where their end faces meet; a wall with a window is built from overlapping pieces (full height either side, one under the sill, one over the lintel) and shows a vertical line under each sill and over each lintel; two rooms' floors meet along a border no wall stands on. *No lines on wall seams and room borders* (on by default, in the Snapshot section next to *Outline edges*) drops those: edges are cut where other vertices lie on them, and each part is judged on its own, so a face pressed against another piece counts as hidden there and a surface that continues on the far side means no outline, while jambs, sills, corners and object contours keep theirs. Walls and floors are told apart by the *Wall objects* and *Floor objects* prefixes (Advanced). The same rule as floor3dx-card's `look.edge_skip: seams, floors`.

## Wall transparency

*Wall transparency* in the Snapshot section (0–90 %) makes every wall object see-through by that amount: one global setting, no per-wall configuration. Walls are the objects whose names start with `wall` (Sweet Home 3D's `wall_0_1`, `wall_0_2`…); change the prefix under *Advanced → Wall objects* if your model names them differently. Wall outlines stay, so the plan keeps its shape.

<img width="1340" height="940" alt="walls-your-house" src="https://github.com/user-attachments/assets/541546b7-47e1-4df8-b129-06f70baae06d" />


From 30 % up, walls no longer block taps: a floor seen through a wall can be tapped, and its selected or "on" tint is drawn only as strongly as the wall lets it show. It works with every style and with sunlight.

## View and 3D preview

![The editor's 3D preview](docs/preview.png)

*Show 3D preview* loads the model in the editor, styled as it will render. Drag horizontally to **turn** (Y) and vertically to **tilt** (X). The **Roll** slider (Z) turns the picture about the view axis, and the scroll wheel zooms the preview only. *Reset view* returns to the default isometric view (turn 45°, tilt 52°, roll 0°), and *Straight down* gives a plan view. Whatever the angle, the snapshot is an orthographic projection: no perspective, so rooms keep their true proportions and taps land where they look. Nothing changes for guests until you press *Render snapshot*.

## Sunlight

![A day of sunlight on the demo house](docs/sunlight.png)

The same on a real home (two floor3dx models, house and detached garage), mid-October:

![A day of sunlight on a real home, from dawn to 10 pm](docs/sunlight-real.png)

Tick **Simulate sunlight** in the editor's *Sunlight* section and render the snapshot again. The render then adds a small lighting image (typically 80–150 KB, downloaded only when sunlight is on). It holds each pixel's depth and surface direction, so the card can relight the picture in 2D. Guests' devices still run no 3D.

- **Sun position** is calculated from Home Assistant's home location (*Settings → System → General*) and the viewer's clock. It updates every 10 minutes, every 4 minutes around sunrise and sunset, and every 30 minutes deep in the night, with a slow cross-fade.
- **North** is in degrees clockwise from the top of the floor plan, the same as the compass *North direction* in Sweet Home 3D. The north arrow on the map lets you check it. Changing it doesn't need a new render.
- The layer only darkens and tints; it never brightens, so the picture can't wash out. **Strength** sets how far it goes.
- Drag **Preview today at…** to scrub through the day in the editor. The preview never reaches guests.

## Configuration

The editor writes everything. For reference:

```yaml
type: custom:floor3d-snapshot-card
title: Our Home
subtitle: Tap a room on the map to see its controls.
models:
  - url: /local/floor3d/house.glb
    panels: [1_13, 1_15, 1_24]   # written by "Find floor3d cards": its text/picture objects
  - url: /local/floor3d/garage.glb
    place: east            # east | west | north | south | as-is
    rotate: 0
view:
  style: neon              # standard | neon | blueprint | day | paper | ember | pastel | custom
  accent: '#37e0ff'        # neon edge color
  # custom: { dark: '#1c2230', light: '#6c7a96', edges: '#e8f0ff', stage: '#10141c',   # style: custom
  #           walls: '#6c7a96', floors: '#6c7a96', stage_day: '#10141c', hue: 0.15 }
  azimuth: 45              # turn (Y), degrees
  elevation: 52            # tilt (X), degrees; 90 looks straight down
  roll: 0                  # roll (Z), degrees
  wall_transparency: 40    # percent, 0–90; every wall object
  walls: wall              # name prefix(es) of wall objects
  room_colors: false       # pastel floors instead of neutral
  edges: true
  hide: "^room_\\d+_2$|^Frame"            # ceilings and text frames
  fixture_names: "^fan_|^Fluorescent_strip" # hanging fixtures to hide
rooms:
  - id: kitchen
    name: Kitchen
    icon: mdi:countertop-outline
    group: House           # optional: heading for this room on the Rooms tab
    floors: [{ model: 0, object: room_0_1 }]
    entities:
      - entity: light.kitchen_island
        name: Island           # optional label
      - entity: switch.kitchen_sink          # a wall switch…
        dimmer: light.kitchen_sink_bulb      # …and the bulb behind it, for brightness
      - entity: sensor.kitchen_temperature
        read_only: true        # show state only
      - entity: switch.arcade_machine
        guest_hidden: true     # not shown while guest mode is on
      - entity: media_player.family_room_tv
        remote: remote.family_room_tv        # optional: Ch −/+ and Info keys
        sources: [TV, HDMI 1]                # optional: limit the source list
      - entity: cover.shade1_bottom          # a top-down/bottom-up shade: bottom rail…
        top_entity: cover.shade1_top         # …and top rail; only one end opens at a time
  - id: porch
    name: Porch
    anchor: { model: 0, object: porch_light }   # pin-only room
    pin_offset: [2, -3]                          # nudge pin, % of image
    entities: [{ entity: light.porch }]
default_room: kitchen
layout: auto               # auto | side | stacked
room_list: ""              # "" (rooms the map can't show) | always | never
tabs: true                 # Property / Rooms / Comfort tabs (default off); or a list, e.g. [property, comfort]
default_tab: property      # property | rooms | comfort
height: 100dvh             # optional; a CSS length (or a number of pixels). See "Filling the screen"
indoor_entity: sensor.hall_temperature   # or a climate entity (its current temperature)
weather_entity: weather.home
clock: true                # date and time beside the title
sun:
  enabled: true
  north: 30                # degrees clockwise from the plan's top
  strength: 0.6            # 0.2–1
  shadows: true
  night_glow: true         # rooms with lights on glow after dark
  compass: true            # north arrow on the map
  # latitude: 47.6         # optional; defaults to Home Assistant's location
  # longitude: -122.3
brightness_slider: true    # light controls on tiles (default on)
white_slider: true
color_swatches: false      # default: off in guest mode, on otherwise
guest_mode: true
guest_mode_entity: input_boolean.guest_mode   # guest mode follows this switch (falls back to guest_mode)
guest_toggle: true         # show administrators the Guest mode chip (default on); false hides it for everyone
max_volume: 0.6
temperature_range: [64, 78]  # thermostat setpoints guests may choose
guest_thermostat: setpoint_power   # setpoint_power (default) | setpoint | full | view
snapshot:                  # written by the editor's Render button
  image: /api/image/serve/<id>/original
  index: /api/image/serve/<id>/original
  light: /api/image/serve/<id>/original      # with sunlight on
  aspect: 1.096
  rooms: { kitchen: { pin: [52.1, 47.3], code: 1 } }
```

### What each entity becomes

| Domain | Control |
|---|---|
| `light` | toggle; when on, brightness, white warmth and color, as far as the bulb supports them |
| `switch` with a `dimmer` | toggle; while on, the same light controls for the bulb behind it |
| `switch`, `input_boolean`, `remote`, `humidifier` | toggle |
| `fan` | toggle; Off/Low/Med/High when speeds are supported |
| `media_player` | power toggle; what's playing; volume slider or − / + (capped in guest mode) and mute; channel − / + (or previous/next); source list |
| `cover` | Open / Stop / Close and a position slider — *Close* only for garage, gate and door covers in guest mode |
| `cover` with a `top_entity` | a top-down/bottom-up shade: *Top* / *Close* / *Bottom* and a slider for the open end; only one end opens at a time |
| `climate` | on/off; − / + setpoint, or *Heat to* and *Cool to* in Heat/Cool mode; mode buttons (not for guests) |
| `lock` | Lock (tap twice to confirm); Unlock only with guest mode off |
| `scene`, `script`, `button`, `input_button` | Run (tap twice) |
| `sensor`, `binary_sensor`, `alarm_control_panel`, others | state only |

### Thermostats

The tile's switch turns the thermostat on and off (it resumes its last mode). In Heat/Cool (or Auto with two setpoints, as on an ecobee), the tile shows *Heat to* and *Cool to*, kept at least 2 °F (1 °C) apart; otherwise a single setpoint. With guest mode off, mode buttons (Heat/Cool, Heat, Cool, Dry, Fan…) appear, and setpoints go as far as the thermostat allows. In guest mode, what guests may do is set by `guest_thermostat` (*Display → Thermostats in guest mode*):

| `guest_thermostat` | Guests can… |
|---|---|
| `setpoint_power` (default) | change the temperature within `temperature_range` and turn it on or off |
| `setpoint` | change the temperature within `temperature_range` only |
| `full` | also change the mode |
| `view` | only look |

### TVs

A TV that's on shows what's playing (title, app or source), volume (a slider, or − / + for TVs that only step; both stop at `max_volume`, 0.6 by default in guest mode), mute, channel − / + and a source list. Channel buttons use the TV's remote entity when you name it in the room editor (*TV remote*): Samsung (`samsungtv`) and Android TV (`androidtv_remote`) remotes are known; for others, give the keys with `remote_commands: { channel_up: …, channel_down: …, info: … }`. A Samsung TV changes channel with its media player's next/previous too. Without a remote, players that skip tracks get previous, play/pause and next. *Info* shows the TV's own info banner. If a TV can't be turned on through its media player but its remote can, the power switch uses the remote.

### Top-down/bottom-up shades

Hunter Douglas PowerView and similar shades appear as two covers, one per rail. Add the bottom rail to the room and set *Top rail* (`top_entity`) to the other: they become one tile with *Top*, *Close* and *Bottom* and a slider for the open end. Opening one end first closes the other and waits until it reports closed, so both ends are never open at once. If both are found open (set elsewhere), the tile says so in red, and *Close* closes both.

## How it works

The editor loads three.js (only for you, while editing) and renders the model with ceilings, hanging fixtures and text frames removed, crease-only edge lines, and an isometric camera cropped to the building. It also renders a **room index**: each room's visible floor in a flat code color with walls and furniture occluding it. That PNG doubles as the picture's transparency mask, so the JPEG blends into any theme, light or dark. The card decodes the index once to know exactly which room a tap lands on and to paint the selected/active floor washes. Pins sit on each room's visible floor.

With sunlight on, the picture is rendered with even, overhead light, and a third pass bakes camera depth and surface direction at half resolution. On the viewer's device, the card computes the sun's azimuth and elevation, shades each surface by its angle to the sun, and traces shadows across the depth image toward the sun. It multiplies the result, tinted for the time of day, over the picture.

Images go to Home Assistant's built-in image store (`/api/image/upload`, served from `/api/image/serve/…`), the same place the picture-card editor uploads to; re-rendering deletes the previous pair. Choose *Embed in this dashboard* under *Snapshot → Advanced* to store them in the card configuration instead.

## Guest mode switch

Guest mode can follow a Home Assistant switch instead of a fixed setting. In *Display*, press **Create a Guest mode switch**: the editor creates the toggle helper `input_boolean.guest_mode` (in the card's current state, so nothing changes for guests) and points the card at it. Any toggle helper or switch can be picked instead. From then on, turn guest mode on or off from anywhere in Home Assistant: another dashboard, an automation (when a guest's phone arrives, on a calendar booking), a schedule or a voice assistant. Administrators also get a *Guest mode* chip beside the card's title that flips it; other users don't see that chip. To keep the chip off a dashboard (a wall tablet signed in as an administrator, say), clear *Show the Guest mode chip* (`guest_toggle: false`); guest mode still follows the switch. If the switch is unavailable, the card falls back to its own *Guest mode* setting, which is on by default.

The switch is an ordinary entity, so don't put it on a dashboard your guests use, and give guests a non-administrator account (see below).

## Security

A dashboard is not a security boundary. Give guests a non-administrator Home Assistant user and use Home Assistant's own permissions for anything that must be enforced. The card only ever calls services on the entities you put in its rooms.

## Development

```bash
npm install
npm run build            # dist/ (every file is a release asset)
node dev/make-demo.mjs   # regenerate the demo home model
node dev/test.mjs --demo # headless end-to-end test (editor → render → card → sunlight)
node dev/edges-test.mjs  # edge-line rules on a hand-built scene (no browser)
node dev/height-test.mjs # the `height` option at tablet and phone sizes
node dev/color-test.mjs  # one color swatch marked, at every hue
node dev/style-test.mjs --demo  # each style rendered and screenshotted
node dev/sun-test.mjs --demo --lat 47.6 --lon -122.3 --tz America/Los_Angeles   # screenshots through a day
node dev/server.mjs      # then open http://127.0.0.1:8123/?fixture=demo
```

`dev/` contains a harness with a simulated Home Assistant (dashboards, states, image store). Put your own model and dashboard JSON in `dev/private/` (git-ignored) to test against your home.

## Credits

Built on [three.js](https://threejs.org). The look themes are ported from [floor3dx-card](https://github.com/FortranFour/floor3dx-card)'s `look`, itself adapted from [NextFloor](https://github.com/therealMRBK/NextFloor) (MIT), after [NeonPlan 3D](https://github.com/Mastershort/neonplan3d). Sun position from the NOAA solar equations. Thanks to [adizanni/floor3d-card](https://github.com/adizanni/floor3d-card) and [levonisyas/floor3dpro-card](https://github.com/levonisyas/floor3dpro-card), whose model conventions this card reads. MIT licensed.
