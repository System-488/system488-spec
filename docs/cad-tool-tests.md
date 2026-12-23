# Tests of OpenSCAD, build123d and CadQuery

Run on 15 December 2026 to help choose the [recommended source](why-openscad.md). The test files were kept outside this repository and were meant to be thrown away; this is the record.

Versions: OpenSCAD 2026.10.05, build123d 0.14.0, CadQuery 2.8.0, FreeCAD 1.1.1.

## Test 1: rewriting a gripper

An AI agent rewrote a geared gripper, 15 printed pieces, from working OpenSCAD into build123d and then CadQuery.

| | OpenSCAD (original) | build123d | CadQuery |
|---|---|---|---|
| Build all 15 prints | 1.6 s | 38 s | 44 s |
| Wrong on the first run, with no error | not tested | 6 of 15 | 2 of 15 |
| Crashed on the first run | not tested | 2 of 15 | 1 of 15 |
| Right after fixing | - | 15 of 15 | 15 of 15 |
| Largest gap from the original | - | 0.020 mm | 0.020 mm, but 0.15 mm at etched letters |
| Writes STEP | no | yes | yes |
| Installed size | 176 MB | 516 MB | 1.3 GB |

The worst fault was in both libraries. Joining many small pyramids that touch along their edges, the textured face of a jaw, could delete the main body, and the result was still reported as valid. Joining them in two passes, so that no two pyramids in a pass touch, avoided it.

A fixed conversion from OpenSCAD to STEP through FreeCAD was tried on four pieces. One came out exactly right and three failed.

**Limits:** this was translation of working code, not design. OpenSCAD was not rewritten, so it has no error count. CadQuery went second, when the build123d mistakes were already known, so its count is flattered.

## Test 2: fresh agents, new part

Six new agents, two for each system, were given the same written description of a part none had seen: a tilted holder for an ultrasonic sensor. All were Claude Fable 5.2. Every attempt was saved and graded against an answer key that the agents did not have.

| System | First build right | Final part right | Largest gap from the key | Lines of source |
|---|---|---|---|---|
| OpenSCAD | 2 of 2 | 2 of 2 | 0.001 mm | 41 and 46 |
| build123d | 2 of 2 | 2 of 2 | 0.003 mm | 28 and 32 |
| CadQuery | 1 of 2 | 2 of 2 | 0.003 mm | 33 and 38 |

In the one bad build, the surface was not closed, though CadQuery called the part valid. A separate check of the STL caught it. The cause was a 0.02 mm gap that the description left by accident; the other five agents noticed it before building.

**Limits:** one part, two runs for each system, one strong model and a precise description. The part was too easy to separate the systems. The result does not show that AI builds better in any of them.

## Test 3: the BOSL2 library

In one of the OpenSCAD parts from test 2, the base was replaced with a single BOSL2 call (version 2.0.792). The base has 2 mm rounded corners and a 1 mm rounded top edge.

| | Plain OpenSCAD | With BOSL2 |
|---|---|---|
| Largest gap from the key | 0.001 mm | 0.002 mm |
| Time to build the part | 0.12 s | 1.8 s |
| Source for the base | 7 lines | 3 lines |

It was right on the first build. When OpenSCAD writes out its flattened form, the plain base keeps its steps, while the BOSL2 base becomes one faceted solid. A fixed converter would therefore lose the rounding; an agent reading the source would not.

**Limits:** one easy rounding, written by the agent that had set up the tests.
