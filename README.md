# merbl - straw hat marble run 🏴‍☠️

hii!! this is my custom 3d-printed marble run made for the hack club merbl grant! i cadded it in onshape from scratch (first time ever using onshape too haha). it took way too long and broke a bunch of times, especially when i had to go back and fix the funnel, track exit, base, and pillars after review — but now it's finally one clean solid part that actually works and prints!

---

## what is this?
it's a gravity-powered marble track made for an 8mm steel marble. you drop the marble at the top, it rolls down the s-curve track into the vortex funnel, spins around inside the tall rim wall, drops through the 10mm hole in the middle, and rolls out right onto the straw hat jolly roger base plate!

everything is stacked vertically as one merged piece (~155 x 150 x 95 mm).

---

## screenshots

![Onshape Final 1](onshape-final-1.png)

![Onshape Final 2](onshape-final-2.png)

![Onshape Final 3](onshape-final-3.png)

![Merbl 3D View](merbl-3d-view.png)

![Merbl Top View](merbl-top-view.png)

---

## the parts (all merged into one solid)

### 1. straw hat base plate
* **size:** 150 x 150 mm square, 5 mm thick with the extruded straw hat logo on top
* flattened the bottom so the whole base sits flush on the print bed with no floating corners.

### 2. track 1 - "gomu whip"
* **inner width:** 9 mm (gives 1 mm clearance for the 8 mm marble)
* **outer width:** 14 mm (2.5 mm wall thickness)
* swept a u-channel profile along a sloped s-curve path and shortened the exit end so it drops the marble straight into the funnel bowl instead of shooting off the edge.

### 3. "black hole" vortex funnel
* **dish size:** ~77.4 mm bowl with a raised outer rim wall (~83.4 mm outer diameter) going up higher than the track exit, plus a notch cut out where the track comes in
* **drop hole:** open 10 mm hole in the center with ~12 mm of gap underneath the spout so the 8 mm marble drops cleanly out onto the base and doesn't get stuck

### 4. support pillars
* vertical cylindrical pillars going straight up from the base to hold the top track arm, curves, and funnel so nothing floats in mid-air after printing.

### 5. marble (not in the print file)
* meant for a separate 8 mm steel ball bearing (left out of `Merbl.step` and `Merbl.stl` so the export is just one clean printable body).

---

## cad tools used in onshape
* sketches & constraints (dimensions, tangent, coincident, fillets)
* angled reference planes for the downward track slopes
* sweep (for the u-channel track) and revolve (for the funnel)
* extrude add/remove (base, logo, rim wall, entry notch, track trim, pillars)

---

## 3d printing & bom
* **print orientation:** flat on the bed (base down)
* **supports:** light tree/organic supports under the curved track and shallow funnel underside
* **material:** PLA
* **quote:** Print Legion (`#printing-legion`) — 140g PLA, **$7.00 print + $2.00 shipping = $9.00 total** ([Slack quote](https://hackclub.slack.com/archives/C083P4FJM46/p1796832781954039), also in `BOM.csv`).

---

## links & files
* **onshape document:** https://cad.onshape.com/documents/ac52588e4772ac24bda94688/w/fd6abf1c60b54b968ae4d34f/e/f29a6cca8404a38cbf456f0e
* **exported files:** `Merbl.stl` (for printing) and `Merbl.step` (for CAD)

---

## personal experience
tbh EVERYTHING broke the first night and i wasted a lot of hrs fighting onshape before it finally clicked. i'm 13 and this was my first time using onshape (week 1 was kicad), so learning sweeps, revolves, and planes at 3am was rough — and then going back to fix the funnel wall, track exit, flat base, and pillars after review took even more time. still glad i stuck with it tho because now i actually know how to fix my own CAD! all my timelapses are in `JOURNAL.md`.
