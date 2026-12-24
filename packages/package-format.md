# System 488 package format

How a repository publishes System 488 parts, assemblies, builds and bought-part models so that system488.org can list them and an AI agent can use them. Draft of 23 December 2026. Items marked **(decided)** are Eric's decisions; everything else is **proposed**. Background is in [site-architecture-2026-12.md](https://github.com/System-488/system488.org/blob/main/docs/site-architecture-2026-12.md) in the site repository.

## Summary

- A **package** is a repository. It can hold many items **(decided)**.
- An **item** is a directory with a `system488.yaml` file in it **(decided)**. The item's kind is part, assembly, build, technique, kit or bought part.
- Everything on the site about parts, builds and techniques comes from a package **(decided)**. The site holds the list of packages and the page layout.
- An item's **name is the URL of its directory** **(decided)**. GitHub is one host among others: a GitHub shorthand is allowed but is not the definition.
- Each item directory holds its metadata (`system488.yaml`), its page text (`README.md`), its design intent and prompts (`DESIGN.md`), its source models, its STL files and its photos.
- The metadata matches the site's content schema, so the site imports it with a check, not a translation.
- The site never runs code from a package. It reads YAML, Markdown, STL files and images.
- A check tool tells a contributor whether the site can import their package, and what it would take from it **(decided)**.
- A template repository will give contributors the layout, the shared geometry library, a copy of the standard, agent instructions and skills. It comes after the existing packages have been worked through and consolidated **(decided)**.

## 1. Terms

| Term | Meaning |
|---|---|
| Package | A repository (or any directory tree served over HTTPS) with a `system488.yaml` at its root. |
| Item | A directory inside a package with its own `system488.yaml`. |
| Part | Something you always print whole, even if it prints in pieces that are glued or pinned. One page. |
| Assembly | Pieces you could also use on their own, combined. Its pieces need not be items themselves. |
| Build | A whole robot: parts, bought components, code and the prompts used to design it. |
| Bought part | A measured model of a component you buy (a motor, a board, a servo), for designing against. |
| Technique | How something is done and why, in words and pictures, such as a hole that prints without support. |
| Kit | The hardware a student starts from (Nezha, Cutebot Pro, XRP). A kit's page can come from a package. The list of kits is the site's. |

The part and assembly rule is the one the site already uses (see `kind` in the site's [`src/content.config.ts`](https://github.com/System-488/system488.org/blob/main/src/content.config.ts)).

## 2. Names and references

**An item's name is the URL of its directory (decided).** For example:

```
https://github.com/League-Robotics/cad-cam-models/tree/main/parts/nezha-brick-cage
https://codeberg.org/someone/robots/src/branch/main/builds/sumo-1
https://example.org/system488/parts/wheel-hub/
```

The last part of the path is the item's slug. Two items can share a slug if their URLs differ. The site's importer stops if two items it lists would have the same page, and one has to be renamed.

**Fetching.** For any host, the indexer reads `<directory URL>/system488.yaml` and the other files the same way. For hosts whose directory URLs do not serve raw files (GitHub, GitLab, Codeberg), the indexer knows each host's raw-file rule. A host it does not know must serve the files at plain HTTPS paths under the directory URL.

**References inside `system488.yaml`** can take three forms:

| Form | Example | Means |
|---|---|---|
| Path in the same package | `parts/tt-motor-case` | Relative to the package root. |
| Full URL | `https://example.org/system488/parts/wheel-hub/` | Any item anywhere. |
| GitHub shorthand | `github:System-488/geared-gripper/parts/two-plate-gripper` | Expands to the GitHub URL on the default branch. |

A reference can pin a version with `@` and a tag or commit: `github:System-488/geared-gripper/parts/two-plate-gripper@v1.2`. Without a pin it follows the default branch. Builds should pin the parts they use from other packages, so a build does not change under its builders.

## 3. Package layout

```
my-robots/
  system488.yaml            # package manifest (section 4)
  README.md                # for people browsing the repository
  AGENTS.md                # for agents: what this is, read reference/, use the skills
  .claude/skills/          # skills from the template (section 7)
  reference/               # copy of the standard this package was designed against
  lib/system488.scad        # shared geometry: grid, pin holes, tapered holes
  parts/
    nezha-brick-cage/      # an item (section 5)
    tt-motor-case/
  builds/
    nezha-gripper/
  bought/
    nezha-breakout-v2/
  techniques/
    tapered-holes/
  .github/workflows/check.yml
```

The `parts/`, `builds/`, `techniques/`, `kits/` and `bought/` folders are a convention, not a rule. The indexer finds items by looking for `system488.yaml` files under the package root. An item directory cannot contain another item.

A package that is a single item can put the item's files at the root. The root `system488.yaml` then carries both the package fields and the item fields.

## 4. The package manifest

`system488.yaml` at the package root:

```yaml
system488: 1                 # version of the standard the package follows
package:
  title: League robot parts
  summary: Parts, grippers and cages for micro:bit robots.
  licence: CC0-1.0          # SPDX id; the default for every item in the package
  authors:
    - name: The LEAGUE of Amazing Programmers
      url: https://jointheleague.org
  homepage: https://3d.busboom.org   # optional
  ignore: [archive/, scratch/]       # optional: folders the indexer skips
```

The `system488: 1` line is required, and is how the indexer knows the file is meant for it.

## 5. An item

```
parts/nezha-brick-cage/
  system488.yaml     # metadata (section 6)
  view.yaml         # what the 3D view shows (view-format.md)
  README.md         # page text, shown on system488.org and on GitHub
  DESIGN.md         # intent, constraints, prompts
  src/              # source models: OpenSCAD recommended, STEP accepted
  stl/              # printable files, committed (required)
  photos/           # printed and assembled, as evidence that it fits
```

Which model files are required, and the checks they must pass, are in [design/sources.md](../design/sources.md).

An assembly or a build also has `assembly/`: every piece as an STL already in position, for the drawing and the 3D view. A build also has `code/`, the robot's program.

**`view.yaml`** lists the pieces the drawings and the 3D view show. Its fields are in [view-format.md](view-format.md) **(proposed)**. An item without one may have `pieces` and `view` in `system488.yaml` instead, as below.

**`README.md`** is the page. Use the same section headings as the site's part pages where they apply: *How it works*, *Printing*, *Putting it together*. Markdown, no front matter. HTML is shown as text, not used. Links and pictures are written the ordinary way, `[text](address)`, and pictures are files in the package. A link to another item's folder becomes a link to its page. It follows the site's writing rules, including generic names for generic hardware (friction pin, axle, pin hole, grid unit).

**`DESIGN.md`** is for the next designer, human or agent. It should let an agent regenerate the model if the files were lost:

- what the item is for and what it attaches to;
- the measurements it depends on and where they came from;
- the constraints (grid, clearances, print orientation, printer tolerance);
- the prompts used, in order, with what came back and what was changed;
- what was tried and did not work.

## 6. Item metadata

### Fields for every kind

```yaml
system488: 1
kind: part                  # part | assembly | build | technique | kit | bought
title: Nezha brick cage
summary: A cage around the Nezha breakout board, so it can be mounted any way up.
status: draft               # draft | proven  (build may also be planned)
kits: [nezha]               # site kit slugs; empty means any kit
licence: CC0-1.0            # optional; defaults to the package licence
authors: []                 # optional; defaults to the package authors
facts:
  - { label: Fits, value: ELECFREAKS Nezha Breakout Board V2, with its micro:bit }
  - { label: Size, value: 11 × 11 units, 6 high }
tags: [cage, mount]         # optional, free text
view: [-1.0, -1.4, 0.9]     # optional, for parts, assemblies and builds: the direction the drawing is seen from
```

`status: proven` means it has been printed and shown to fit. Who may claim it is an open question (section 9).

### Parts and assemblies

```yaml
group: robots               # one of the site's groups
hardware:
  - { item: Friction pins, 2 units long, count: 11 }
uses:                       # bought parts it is designed around
  - bought/nezha-breakout-v2
source: src/brick_frame.scad   # or a URL, e.g. an Onshape document
pieces:
  - id: side_j
    label: J side
    note: Bottom rail, top rail and two corner posts
    stl: stl/side_j.stl
    model: { scad: src/brick_frame.scad, set: { part: "side_j" } }   # optional, for regenerating
    colour: "#3b82c4"
  - id: brick
    label: Nezha breakout board
    bought: bought/nezha-breakout-v2
    stl: assembly/brick.stl
  - { id: pins, label: Friction pins, hardware: true, stl: assembly/pins.stl }
prints:
  - { title: J side, set: Cage, stl: [stl/side_j.stl], count: 1 }
  - { title: All four pieces, set: One bed, stl: [stl/cage_bed.stl], note: 122 × 114 mm }
```

`pieces` are what the 3D view and the drawings show, in position. In `view.yaml` they can also have groups, be see-through and move apart, so new items should put them there. `prints` are the files a person downloads and puts on the printer, which are often laid flat or combined on one bed. Every piece has an STL in its place. A piece you buy also names its bought item, or says `hardware: true` if it is generic. If a bought item's model is under a licence other than CC0, the site leaves that piece out of its drawings. A part with no `pieces` is drawn from its prints, side by side. A print can name the `item` it belongs to, if that is another item.

`model` records how the STL was made, so the package's own checks (and an agent) can remake it. The site does not use it.

### Builds

```yaml
kind: build
buy:
  - { item: ELECFREAKS Nezha brick and micro:bit, price: "$35", ref: bought/nezha-breakout-v2 }
  - { item: 9 g micro servo, price: "$3" }
print:
  - { item: "2 plates, 11 × 19 holes", ref: parts/plate-11x19, count: 2 }
  - { item: Gripper, ref: "github:System-488/geared-gripper/parts/two-plate-gripper@v1.2" }
code: code/                 # or a URL
pieces: []                  # as for parts, in position, usually in assembly/: the robot's drawing and 3D view
competitions: []            # optional, site competition slugs
techniques: []              # optional, site technique slugs
cost: "$95"                 # optional, total of buy
```

### Techniques

```yaml
system488: 1
kind: technique
title: Pin holes that print without support
summary: A pin hole has a step inside it. Printed flat on the bed, that step sags.
picture: hole-section.svg   # optional; without it, the drawing of the first part is used
parts: [parts/l-bracket]    # what it is used in; each of these pages links back
builds: []
kits: []                    # site kit slugs
```

`README.md` is the technique: what goes wrong, what to do instead and why, with its pictures beside it. A technique has no `status`.

### Kits

```yaml
system488: 1
kind: kit
title: Cutebot Pro
summary: A ready-made micro:bit robot with encoder motors.
status: started             # started | planned
start: builds/cutebot-pro-cute-cage   # the build to start with; its drawing is the kit's
facts:
  - { label: Controller, value: micro:bit }
```

### Bought parts

```yaml
kind: bought
title: Nezha Breakout Board V2
maker: ELECFREAKS
where: https://www.elecfreaks.com/...
measured: true              # measured by hand, not taken from the maker's drawing
pieces:
  - { id: brick, label: Board with micro:bit, stl: stl/brick.stl, step: src/brick.step }
```

A bought part is a stand-in: accurate where things attach (holes, edges, connectors), simplified elsewhere. `DESIGN.md` says how it was measured. These are worth more than anything else in a package, because an agent cannot regenerate them.

### What the site adds

The site keeps some fields itself: page order, which items are featured, redirects from old addresses, and the approved version of each package. A package does not set them.

## 7. The template repository

Not started. The order is: work through the existing packages, consolidate them, make the template from the result, then bring the packages in line with it **(decided)**.

A contributor starts from a template repository. It holds:

- **`AGENTS.md`**: what System 488 is, where the rules are, the layout above, and which skill to use for which job. Linked from `CLAUDE.md` and other agents' instruction files.
- **`reference/`**: the standard (grid spacing, pin hole and axle hole sizes, tolerances, wall thickness), the techniques, and the field reference for `system488.yaml`, all as Markdown.
- **`lib/system488.scad`**: the shared geometry the standard describes.
- **A schema** (`reference/system488.schema.json`) for checking `system488.yaml`.
- **Skills:**

| Skill | Does |
|---|---|
| new-part | Asks what the part is for and what it attaches to, makes the item directory, writes `DESIGN.md` first, then the model. |
| new-build | Makes a build directory, finds existing parts and bought parts to use, writes the buy and print lists. |
| measure-bought-part | Walks a person through measuring a component and models the stand-in. |
| describe | Fills in `system488.yaml` and `README.md` from the model and `DESIGN.md`. |
| render | Exports STL files from the source models and checks they are current. |
| check | Validates every `system488.yaml` against the schema, checks references resolve, checks files exist, makes the STL checks in [design/sources.md](../design/sources.md), and checks pin holes sit on the grid. |
| publish | Adds the `system488` topic, tags a release, and tells the person how listing works. |

- **`.github/workflows/check.yml`**: runs `render` and `check` on each push and fails if the committed STLs differ from what the sources produce.

**How the template is kept up to date** is open (section 9): files copied from a template go stale when the standard changes.

## 8. How the site uses a package

1. **The list.** `repos.yaml` in the site's repository lists the packages the site is built from, and `repos.lock.yaml` holds the approved commit of each one. Finding new packages by the `system488` topic on GitHub is a later step.
2. **Fetching.** The site's build clones each package into a folder that git ignores, at its approved commit. An update moves to the newest commits.
3. **Checking.** Each package is checked with the tool in section 8.1. If an item can't be imported, nothing is, and the last good site stays up.
4. **Building pages.** The importer maps each item's metadata to the site's content, uses `README.md` as the page's text, copies its pictures, and makes drawings and the 3D view from the STL files in `pieces`. **It never runs code from a package**, including OpenSCAD files.
5. **Layout.** `catalog.yaml` in the site's repository gives the order of the pages and what is featured. An item it doesn't name is listed last.
6. **Linking.** Downloads link to the package's own files, at the approved commit. The site holds only what it generates and the pictures.
7. **Review.** A person approves a package by adding it to the list, and approves each change by committing the new lock file.

### 8.1 The check tool

```bash
uvx --from git+https://github.com/System-488/s488util s488 check
```

Run in a package, it says item by item whether the site can import it, what its page would show, and what to fix. It checks the fields, that files exist and are inside the package, that STL files can be read and are closed, and that links and references inside the package lead somewhere. It does not check references to other packages, or that the STL files match their sources. The site's importer uses the same code, so the two can't disagree. The same tools make web pages with 3D views from a package. `uv run https://system488.org/tools/check.py` runs the same check.

## 9. Open questions

- Is the contributor's `status: proven` enough, or are photos in `photos/` required?
- Can a package propose a new kit or group, or only use the site's?
- Template updates: a GitHub template copied once, or a skill or command that also updates `reference/`, `lib/` and the skills when the standard changes?
- Should the `README.md` body be published as written, after review, or is the page text always written by the site?
- Hosts beyond GitHub: how are non-GitHub packages submitted, and which hosts does the indexer support at first?
- Is `system488: 1` the right version scheme for the standard?
