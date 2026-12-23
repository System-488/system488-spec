# Why STL is required and STEP is optional

Decided December 2026. The rule is in [design/sources.md](../design/sources.md).

## Why STL is required

A person who wants to print a part needs a file that a slicer opens, with nothing else to install. Every slicer reads STL. It is also a file that almost every design program can produce, so it lets an author use any tool and still publish.

STL has a second use: it is the finished shape, so it can be checked the same way whatever made it, and it is the answer key when a source is rewritten or converted.

Its limits are the reason to want something more. It holds only flat triangles, with no dimensions, no units and no record of holes or edges. Changing a part from its STL is mostly guesswork.

## Why the source is recommended and not required

Requiring OpenSCAD would shut out people who design in another program. A printable part with no source is still useful, so it can be published.

## Why STEP is the alternative

STEP is a standard format that most CAD programs read and write. It keeps true curves and exact faces, so a 4.9 mm hole is still a 4.9 mm cylinder and not a ring of triangles. For a part designed in a CAD program, it is the best thing to share that does not depend on that program.

## Why STEP is not preferred over OpenSCAD

A STEP file is normally the result without the steps. It says where the faces are, not that the slot is there to clear a screw, or which number to change to make the part wider. OpenSCAD source keeps that.

The two also convert unequally:

- **OpenSCAD to STEP** means rebuilding the same steps with exact geometry. An agent can do that and check it against the STL.
- **STEP to OpenSCAD** means guessing the steps from the result. It is harder, and the reasons for the dimensions cannot be recovered.

So authors with OpenSCAD source need not supply a STEP file.

## Why every STL must be checked

In our [tests](cad-tool-tests.md), design libraries reported parts as valid when the shape was wrong or the surface was not closed. Checking the STL itself caught a fault that the library missed. The required checks are quick, but they do not find everything, so the rules also recommend comparing the part with its description.
