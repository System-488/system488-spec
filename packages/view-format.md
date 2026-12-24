# 3D view format

How an item in a package says what its 3D view shows. Draft of 24 December 2026; all of it is **(proposed)**. The rest of an item's files are in [package-format.md](package-format.md).

The view file is a variant of the one the Gears project uses for its 3D viewer. A program can make an item's drawings and a web page with a 3D view from it, without AI. The [`s488util`](https://github.com/System-488/s488util) tools do that.

## 1. The file

The file is `view.yaml`, beside the item's `system488.yaml`. It may be JSON instead, called `view.json`, with the same fields. An item must not have both.

| Kind of item | View file |
|---|---|
| Assembly, build | Recommended. Without one, its `system488.yaml` must have `pieces` (section 5) |
| Part, bought part | Optional. Without one, or `pieces`, a part is drawn from its `prints`, side by side |
| Technique, kit | Not allowed |

```yaml
system488: 1
from: [-1.0, -1.4, 0.9]
axes:
  y: Forward, away from the robot, is −Y
  z: Up
pieces:
  - id: frame
    group: Frame
    label: 9 g frame
    note: A floor of pin holes with the servo standing on it
    stl: assembly/frame.stl
    colour: "#8e5bd6"
  - { id: servo, group: Buy, label: 9 g servo, bought: bought/servo-9g, stl: assembly/servo.stl, colour: "#333333", explode: [0, 0, 45] }
  - { id: robot, label: The robot, stl: assembly/robot.stl, show: ghost }
```

## 2. Fields of the file

| Field | | What it is |
|---|---|---|
| `system488` | Required | The version of the standard: 1 |
| `pieces` | Required | The pieces, in the order the page lists them; at least 1 |
| `from` | Optional | The direction the drawing and the first 3D view are seen from: 3 numbers, the way from the model to the eye. It must not be straight up or down. The default is `[-1, -1.4, 0.95]` |
| `axes` | Optional | What `x`, `y` and `z` are on this item, in words, for the reader |

## 3. Fields of a piece

| Field | | What it is |
|---|---|---|
| `id` | Required | A name for the piece, used once in the file: letters, digits, `_` and `-` |
| `label` | Required | What the page calls it |
| `stl` | Required | Its shape, in its place in the assembly (section 4) |
| `colour` | Recommended | Six hex digits, as in `"#8e5bd6"`. The default is grey |
| `note` | Recommended | What it does or how it goes on, in at most 15 words |
| `group` | Optional | The heading it is listed under. The default is Print, or Buy for a piece with `bought` or `hardware` |
| `show` | Optional | How the 3D view starts: `solid` (the default), `ghost` (see-through) or `hidden`. The drawings show only the `solid` pieces |
| `explode` | Optional | Which way it moves when the view is pulled apart: 3 numbers. Without it, the piece stays where it is |
| `item` | Optional | The item it is, if it has its own page |
| `bought` | Required for a bought part | The bought item it is |
| `hardware` | Required for generic hardware | `true` for pins, axles, screws and the like |
| `model` | Recommended | How to make the STL again: `{ scad: <file>, set: { <variable>: <value> } }` |

The numbers in `explode` are relative to each other. At the end of the slider, the piece with the longest `explode` has moved by the radius of the whole model, and the others in proportion.

## 4. Shapes

- Every STL must be in millimetres, with Z up.
- Every STL must be in the same coordinates, so that the pieces are in place when they are all loaded as they are.
- The files should be in the item's `assembly/` folder. Files turned for printing go in `stl/`, and are listed in `prints` in `system488.yaml`.
- The STL files must be committed. A program that makes pages does not run the package's OpenSCAD files.
- If the model of a bought part is under a licence other than CC0-1.0, its piece is left out of the drawings and the 3D view. The page still lists it.

## 5. Pieces in system488.yaml

An item may have its `pieces` and `view` in `system488.yaml`, as packages did before this file. A piece there can't have `group`, `show` or `explode`. An item with a view file must not have `pieces` or `view` in `system488.yaml` too. New items should use a view file.

## 6. What a page shows

A page made from a view file should have:

- the drawing, as a still picture, for a reader without JavaScript;
- the 3D view, which turns, zooms and resets;
- buttons to see it from the front, back, left, right, top and underneath;
- a slider that pulls the pieces apart, if any has `explode`;
- a cut across X, Y or Z;
- the pieces under their groups, each with its label, note and colour, and buttons to show, ghost and hide it;
- the overall size of the printed pieces, in mm, and the `axes`;
- the files to print.

## 7. Descriptions

People write `label`, `note` and the item's `summary`. A program may write missing ones with AI, if the person running it asks for that. It must not run by itself in the checks or when pages are made, and a person should read what it wrote before committing it.

## Schema

[`schemas/view.schema.json`](../schemas/view.schema.json) describes this file for validators and editors. It covers the fields. The rules about files, licences and the item's kind need the check tool.
