# merbl - straw hat marble run 🏴‍☠️

hii!! this is my custom 3d-printed marble race course made for the hack club merbl grant! i cadded the entire thing from scratch in onshape. it took me way too long and i almost lost my sanity trying to align and rotate everything at 3am, but we finally got it done and fitting completely inside the build plate haha.

---

## what is this?
its a gravity-powered marble track designed for an 8mm marble. the marble drops down a banked swooping track, shoots into a vortex funnel, spins around a few times and drops right on top of a custom luffy straw hat jolly roger base plate!

everything is arranged vertically in one merged printable body (`~152.1 x 150 mm` footprint) so it stays compact.

---
## Screenshots

### Final Printable Model (`Merbl.stl` / `Merbl.step`)
![Merbl Final 3D View](merbl-3d-view.png)

![Merbl Final Top View](merbl-top-view.png)

### Original Onshape WIP Screenshot
![Original Onshape CAD Screenshot](Screenshot%20from%202026-10-19%2004-39-22.png)

## the parts

### 1. straw hat base plate
* **size:** 150 x 150 x 3 mm (5 mm total with the 2 mm extruded logo)
* drew the base outline and extruded it up, then imported and extruded the straw hat pirate logo on top of it. this acts as both the bottom foundation and the finish area where the marble rolls out.

### 2. track 1 - "gomu whip"
* **inner diameter:** 9mm (gives 1mm clearance for the 8mm marble so it doesnt get stuck)
* **outer diameter:** 14mm (2.5mm wall thickness)
* made an angled plane (slanted down so gravity actually pulls the ball), drew the path with lines and smooth fillet curves, and swept the 2d u-channel track profile along it. 
* it banks the marble into an s-curve and exits inside the funnel bowl so the marble enters cleanly without overshooting the rim.

### 3. custom track - "black hole" funnel
* **outer diameter:** ~77.4mm dish with a raised vertical retaining rim wall (~22.7mm above the outer bowl edge) and a 45° self-supporting underside cone
* **drop spout:** 10mm open inner hole with 12mm clearance above the base plate so the 8mm marble drops cleanly out onto the base
* sketched half of the funnel cross-section with an angled entry ramp and used the **revolve** tool 360 degrees around the center axis, then added a tall outer rim wall (with a clearance notch for the incoming track) so the marble orbits around the drain hole before dropping out the bottom onto the base.

### 4. support pillars
* vertical support pillars connect the flat 150x150mm base plate up to the underside of the track (start, straight spans, curves) and funnel, merged into a single solid printable part so everything stays rigid and prints cleanly on FDM printers.

### 5. the marble (separate physical ball)
* designed for an 8mm steel ball bearing (excluded from `Merbl.step` / `Merbl.stl` so the print export is a single clean solid).

---

## cad tools & operations used in onshape
* **sketches & constraints:** dimension tool, coincident, horizontal/vertical, tangents, fillets, and equals.
* **angled reference planes:** created line-angle planes to give the tracks downward slopes.
* **sweep:** swept the 2.5mm thick u-channel profile along the 3d composite curve.
* **revolve:** revolved the funnel cross-section and the marble sphere around center axes.
* **transforms:** used `translate by xyz` heavily to stack all the floating parts vertically above each other and make sure everything stays inside the 150x150mm yellow base area.

---

## 3d printing & slicing notes
* **supports:** light tree / organic supports recommended under the curved track spans (the base plate sits 100% flat on the bed, the funnel has a 45° underside cone, and vertical pillars hold up the straight track sections).
* **print orientation:** print flat with the base sitting on the bed.
* **recommended material:** standard PLA or PETG (ordering via Hack Club Print Legion at printlegion.hackclub.com).

---

## links & files
* **onshape document (all original CAD & feature history):** https://cad.onshape.com/documents/ac52588e4772ac24bda94688/w/fd6abf1c60b54b968ae4d34f/e/f29a6cca8404a38cbf456f0e
* **cad export files:** `Merbl.stl` (for 3d printing) and `Merbl.step` (for universal cad editing) are saved in this repo.
* **3d printing quote:** Print Legion (`#printing-legion` / https://hackclub.slack.com/archives/C083P4FJM46/p1796832781954039) — 140g PLA ($7.00 print + $2.00 shipping = $9.00 total, see `BOM.csv`).

---

## Personal Experence
Oh hi !! i think that i was too much formal up !!
So well tbh JUST EVERYTHING BROKE AND I WASTED LOT'S OF HRS AND IN THE END ENEDED UP WITH JUST A TRACK FUNNEL AND MY BASE !!!!!! Uh i wasted lots of time !! :C but really it was not a waste :D since it taught me the CAD onshape for the first time yk i am 13 and i opened the openshape for the first time (My first cad was kicad which i opened for the week 1) but uh i lost the formating really above i formated really well but below uh yeah whatever 
so first of all i waked up all night today so i am sleepy if this readme doesn't apper good or there is any error just inform me i will eidt it (I have made time laspes of everything too !!! tho i named them like a boring old man !!!)

### Update after review (exams + grounded 💀)
okay quick honest update!! i have my exams going on rn AND i literally got grounded so i couldn't sit on my pc and redo everything in onshape again 😭😭 everything i actually built from scratch myself (the straw hat base, the track, the funnel, the pillars, the 10mm hole fix, all my sketches/sweeps/revolves and timelapses) is right there in the [onshape link](https://cad.onshape.com/documents/ac52588e4772ac24bda94688/w/fd6abf1c60b54b968ae4d34f/e/f29a6cca8404a38cbf456f0e) and `JOURNAL.md`! for the very final cleanup touches so `Merbl.step` / `Merbl.stl` actually pass review and print properly (shortening the track end, adding the funnel rim wall + 45° cone + clearance underneath, flattening the base bottom, and adding extra support pillars), i used AI locally to edit the exported files and switched the BOM quote to Print Legion (`$9.00` total — `$7.00` print + `$2.00` shipping). hope that's chill!!