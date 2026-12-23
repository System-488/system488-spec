# Dimensions of LEGO parts

Collected on 20 December 2026. System 488 parts are meant to connect to LEGO Technic parts, so the [physical standard](../physical/) needs the best available numbers for the grid, the holes and the things that go in them. This is the record of what was found and how far each number can be trusted.

The brand is named here because its parts are what was measured. Features keep their generic names: stud, pin hole, friction pin, axle, beam.

## What is official

The LEGO Group publishes no dimensions and no tolerances for its parts. Every number below except one comes from people measuring parts.

The one official number is on the company's history site: after the change to ABS plastic in 1963, moulding "is now done to an accuracy of 1/200 mm", which is 0.005 mm ([LEGO history: Quality in every detail](https://www.lego.com/en-gb/history/articles/d-quality-in-every-detail)). That is the accuracy of the mould, not a tolerance on any feature of a part.

Figures of 0.002 mm and 0.01 mm are repeated widely. No LEGO document was found behind either.

## How far to trust each source

| Source | What it is | Trust |
|---|---|---|
| Cailliau, [General considerations](https://web.archive.org/web/2016/http://www.robertcailliau.eu/Alphabetical/L/Lego/Dimensions/General%20Considerations/) and [More dimensions](https://www.cailliau.org/Alphabetical/L/Lego/Dimensions/More%20Dimensions/BBEditPreviewTemp.html), 2013 to 2014 | Measurements of many parts, with the method shown, given to 0.1 mm | Best single source |
| Munafo, [LUGNET, July 1999](https://news.lugnet.com/faq/?n=673) | Pitch measured over a wall 100 studs long | Best for pitch |
| Avery, [LUGNET, July 2003](https://news.lugnet.com/technic/?n=10961) | Dial calipers read to 0.0002 in, mean of four parts, in inches | Best for pin and hole diameters |
| Bartneck, [drawings of three parts](https://www.bartneck.de/2019/04/21/lego-brick-dimensions-and-measurements/), 2019 | Dimensioned drawings from his own models; the beam with holes was cut open | Good; nominal values, no tolerances |
| [LDraw parts library](https://library.ldraw.org/) | The community's models of every part, in units of 0.4 mm | A drawing convention, not a measurement |
| AGH student drawings of parts [32524](https://cdn.hackaday.io/files/1748567481039104/Lego,%2032524,%20Technic,%20Liftarm%201x7%20Thick%20Drawing%20v3.pdf) and [32136](https://cdn.hackaday.io/files/1748567481039104/Lego,%2032136,%20Technic,%20Pin%20Double%20with%20Axle%20Hole%20Drawing%20v1.pdf) | Dimensioned drawings, method not stated | Use only as a cross-check |

## The grid

| Dimension | Design value | Measured | Source of the measurement |
|---|---|---|---|
| Horizontal pitch | 8.0 mm | 7.986 mm ± 0.002 mm at 25 °C | Munafo: 798.5 mm ± 0.2 mm over 100 studs, steel tape, parts made 1996 to 1998 |
| | | 7.993 mm ± 0.007 mm | Cailliau: 295.75 mm ± 0.25 mm over 37 studs on a base plate |
| Vertical pitch (brick height) | 9.6 mm | 9.6 mm ± 0.013 mm | Cailliau: 192.0 mm ± 0.25 mm over 20 bricks |
| Plate height | 3.2 mm | not measured directly | one third of a brick |
| Play on each vertical side | 0.1 mm | 0.107 mm | Cailliau: from the bend of a wall of 25 bricks |
| Width of a part n studs wide | n × 8.0 mm − 0.2 mm | 7.85 mm for n = 1 | Avery |

Both pitch measurements come out 0.1 % to 0.2 % under 8 mm. Cailliau puts this down to shrinkage and still treats 8.0 mm as the exact design value. Five bricks are as high as six studs are wide: 5 × 9.6 mm = 6 × 8.0 mm = 48 mm.

The play grows with length. Cailliau found the gap between bricks was near 0.2 mm for bricks 3 to 4 studs long, less for shorter bricks and more for longer ones.

ABS expands by 73.8 × 10⁻⁶ per kelvin (Cailliau's figure), which is 0.03 mm over 380 mm for each 1 °C.

## Studs

| Dimension | Design value | Measured | Source |
|---|---|---|---|
| Diameter | 4.8 mm | 4.90 mm | Avery (4.900 mm); Cailliau (4.9 mm) |
| Height | 1.6 mm to 1.8 mm | 1.8 mm | Cailliau; Bartneck draws 1.7 mm and 1.8 mm; LDraw uses 1.6 mm |
| Bore of a hollow stud | 3.2 mm | not found | Bartneck |

The stud is 0.1 mm larger than the 4.8 mm it is usually given. The gap between two studs is then 3.1 mm, which is why a 3.2 mm plate wedges between them.

## Pin holes

| Dimension | Design value | Measured | Source |
|---|---|---|---|
| Hole diameter | 4.8 mm | 4.84 mm | Avery: 0.1904 in, standard deviation 0.0004 in |
| | | 4.90 mm | Cailliau: worked out from two axles crossed in one hole |
| Counterbore diameter | 6.2 mm | 6.14 mm | Avery: 0.2418 in. Cailliau and Bartneck give 6.2 mm; LDraw draws 6.4 mm |
| Counterbore depth | 0.8 mm | 0.8 mm | Cailliau; LDraw also uses 0.8 mm |
| Length of the hole between counterbores | 6.2 mm | not measured directly | Cailliau: 7.8 mm − 2 × 0.8 mm |
| Spacing of holes | 8.0 mm | as the pitch | |
| Hole centre above the base of a beam with studs | 5.8 mm | 5.8 mm | Cailliau; Bartneck. LDraw uses 5.6 mm |
| Hole centre from the end of a beam with studs | 7.9 mm | not found | Bartneck: holes sit between the studs |

The two measurements of the hole diameter differ by 0.06 mm. Avery measured directly with calipers, which read small on a concave surface, as Cailliau notes. Cailliau's method is indirect. The true value is most likely between them. Avery found that a hole drilled at 4.85 mm (a number 11 drill) lets an axle turn freely and a 4.76 mm hole (3/16 in) is too small.

A stud fits a pin hole tightly, which agrees with a hole a little under 4.9 mm.

## Friction pins

| Dimension | Design value | Measured | Source |
|---|---|---|---|
| Shaft diameter | 4.8 mm | 4.68 mm | Avery: 0.1843 in |
| Collar diameter | 6.0 mm | 6.01 mm | Avery: 0.2368 in. The AGH drawing gives 6.0 mm |
| Collar length, each side | 0.8 mm | 0.9 mm | Cailliau gives 1.6 mm for both sides; a [forum measurement](https://www.eurobricks.com/forum/forums/topic/75308-lego-pin-and-axle-standard) gives 0.9 mm for one |
| Length of one side | 8.0 mm | not found | |
| Lip at the tip | 5.2 mm diameter, 0.8 mm long | not found | LDraw only |
| Slot in the tip | 0.8 mm to 1.0 mm wide | not found | LDraw; AGH drawing |

Avery measured a pin that has a stud on its other side. No good measurement was found of the ridges that give a friction pin its friction, or of the lip.

The collar, 6.0 mm across and 0.8 mm to 0.9 mm long, sits in the counterbore, 6.2 mm across and 0.8 mm deep. That is what lets two beams joined by a pin touch face to face.

## Axles

| Dimension | Design value | Measured | Source |
|---|---|---|---|
| Diameter across the cross | 4.8 mm | 4.75 mm | Cailliau, as quoted on the Eurobricks thread |
| Thickness of each arm | 1.6 mm to 1.8 mm | about 1.8 mm | LDraw draws 1.6 mm; an LDraw forum post reports about 1.8 mm on real axles |
| Length of an axle n units long | n × 8.0 mm | 15.6 mm for n = 2 | Cailliau. LDraw forum: 15.7 mm, 23.4 mm and 31.7 mm for n = 2, 3 and 4 |

This is the weakest part of the record. No careful measurement of the axle's cross-section or of the axle hole was found.

## Beams without studs

| Dimension | Design value | Measured | Source |
|---|---|---|---|
| Height, across the direction of the holes | 7.4 mm | 7.4 mm, 7.5 mm and 7.6 mm on different parts | Cailliau. The AGH drawing gives 7.35 mm |
| Thickness, along the holes | 7.8 mm or 8.0 mm | sources disagree | 7.8 mm follows from the counterbore figures; the AGH drawing gives 8.0 mm |
| End radius | half the height | 3.68 mm | AGH drawing |
| Length of a beam n holes long | (n − 1) × 8.0 mm + height | 55.35 mm for n = 7 | AGH drawing |

Cailliau found three values of the height in production and concluded that it is not a controlled dimension: it only has to be less than 7.8 mm.

Parts that slide onto an axle were 7.8 mm long in older production and are 8.0 mm now, so that a row of them keeps to the grid (Cailliau).

## What this means for System 488

These are observations for the physical standard to use, not rules.

- The 8.0 mm grid unit is the exact design value. Moulded parts come out up to 0.2 % under it, which is 0.2 mm over 100 mm.
- The nominal 4.8 mm is not the size of anything. Studs are 4.9 mm, pin holes 4.84 mm to 4.90 mm, pin shafts 4.68 mm and axles about 4.75 mm.
- A pin hole needs its counterbore, 6.2 mm across and 0.8 mm deep, or a pin's collar will hold two parts apart.
- A part should be 0.2 mm short of its grid size in each horizontal direction.
- The differences that matter are 0.05 mm to 0.2 mm, which is at or below what a home printer holds. Printed holes will need their own sizes, found with a gauge print.

## Still to find or measure

- The axle cross-section and the axle hole.
- The ridges and the lip of a friction pin.
- The thickness of a beam without studs: 7.8 mm or 8.0 mm.
- One claim not checked: a [guide](https://brickfact.com/blog/guidebooks/lego-brick-dimensions) says a LEGO patent gives the brick dimensions and allows them to vary by 1 %. It names no patent, and none was found.

The gaps are best closed by measuring parts ourselves with a micrometer and pin gauges, and recording the results here.
