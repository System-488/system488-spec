# Why OpenSCAD is the recommended source

Decided December 2026. The rule is in [design/sources.md](../design/sources.md); the test results are in [cad-tool-tests.md](cad-tool-tests.md).

## The short answer

System 488 expects people to design with AI agents. That calls for a source format an agent can read, change, build and check without a person at the screen. OpenSCAD does that, and it is free, small and fast.

We did not choose it because AI is better at it. In our one trial of that question, agents built the same part correctly in OpenSCAD, build123d and CadQuery.

## What we wanted

- **Plain text**, so an agent can write it and a person can see what changed between two versions.
- **The steps, not only the result**, so that "make the holes 0.1 mm bigger" is a small edit.
- **Free**, for students and schools.
- **Runs from a command**, so an agent or an automatic check can rebuild the part.
- **Dependable**, so that a part built without an error is usually the part that was described.

## Why not a CAD program's own format?

The first draft of the package format listed OpenSCAD, FreeCAD, Fusion and STEP files side by side. We dropped the equal treatment for these reasons, which are judgements and not test results:

- **They are made for a person with a mouse.** The design is built up by picking faces and edges on a screen. The saved file records that work in a form meant for the program, not for a reader.
- **Changes are hard to see.** The files are generally binary, packed or held on a company's server, so two versions cannot be compared as text.
- **They tie the part to one program.** Fusion and Onshape are commercial products that need an account, and their terms can change. FreeCAD is free and open, and can be scripted, but its files are still awkward to read or edit outside FreeCAD.

None of this stops anyone designing in those programs. They can publish an STL, with a STEP file so that others can work from the exact shape.

## Why not build123d or CadQuery?

These were the serious alternatives. Both are Python libraries: plain text, free, and run from a command. Both work with exact curved surfaces, where OpenSCAD works with flat facets.

| | OpenSCAD | build123d and CadQuery |
|---|---|---|
| Rounding an edge | You construct the rounded shape yourself | One command: pick the edge, give the radius |
| STEP files | Cannot write them | Write them exactly |
| Measuring clearance between parts | Shows overlap only | Built in |
| Wrapping a skin around solids (`hull`) | Built in | No equivalent for solids |
| Building the 15 gripper prints | 1.6 s | 38 s and 44 s |
| Installed size | 176 MB | 516 MB and 1.3 GB |
| Parts reported as valid that were wrong | None seen | Seen in both |

The last row counted most. While the gripper was being rewritten, several build123d and CadQuery parts came out wrong with no error, including one where the main body vanished and the library still called the result valid. It is the worst kind of failure for an agent, which tends to believe the tool. That comparison is not even, because the OpenSCAD gripper already worked and was not rewritten.

Their advantages matter less for System 488 than they first appear:

- **Exact curves:** facets can be made far finer than a printer can show. The OpenSCAD trial parts were within 0.001 mm of the answer key.
- **STEP:** an agent can translate OpenSCAD into build123d when someone needs a STEP file. The original STL shows whether the translation is right.
- **Rounded edges:** simple ones are easy in plain OpenSCAD, and the BOSL2 library makes many of them one line.

So build123d is useful as a conversion tool, and authors do not need to know it. Between the two we would pick build123d: it did as well or better in the new-part trial, and it is the smaller install.

## What OpenSCAD is bad at

- It has no way to refer to an edge, so rounding where two complicated shapes meet is hard.
- It cannot write STEP.
- It cannot measure the gap between two parts.
- Its code can hide what was meant: a `hull()` of eight spheres is a rounded block, but nothing says so. That is why the rules recommend a comment.

## What would change our minds

- Trials on harder parts, or with weaker models, in which agents do clearly better in another system.
- System 488 parts coming to depend on roundings or surfaces that OpenSCAD handles badly.
- A need for STEP files so common that converting each time is a burden.
