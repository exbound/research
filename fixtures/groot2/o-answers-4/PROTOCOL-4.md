# O-Fixtures-4 — rig protocol (Groot2 reference, O-18b)

Purpose: isolate which include form in the O-4 project triggers the
copy-and-flatten export behavior measured in session 1
(`the first rig session's log (recorded, not published)`) — all four includes flattened
to basenames and copied next to the written `proj.btproj` — as opposed to
the project-file-only behavior of the O-18 control
(`o-fixtures-3`, session 2 era). The three variants differ from the O-4
source by removing one include form at a time; all other variables are held
at their O-4 values (unmodified trees, default dialog state, fresh
destination).

**Corrected-tree form** (carried over from PROTOCOL-3.md): no `Action` node
carries children.

**Rig mechanics** (carried over from PROTOCOL-3.md; see the referenced rig
logs for the full rationale):

- Export = **project row → floppy icon** ("Choose project path" dialog).
- Destination set through the **Browse chooser only**: click Browse, type the
  FULL destination path including the `proj.btproj` name in the chooser's
  File name field, Return, then OK the export dialog. The export dialog's own
  Project Path field pre-fills the INPUT project's path — typing into it is
  silently discarded; never accept the pre-fill.
- The dialog may be a zombie after OK (stays mapped): Escape it; clicking OK
  again re-fires the same export.
- Mouse clicks miss some dialog buttons; **keyboard works**: arrow keys move
  focus between buttons, Return fires the focused one. Verify focus by
  screenshot before firing.
- Dialog rows: record each row verbatim (path or basename, state token:
  `n/a`, ticked/unticked checkbox, or other) before touching anything.

## Required rig state (before any export)

- Groot2 launched, **idle, no project open, no tree open**, **editor mode**.
- **Format mode V4** (title bar reads "Groot2 PRO - BT.CPP 4.10").
- Inputs read-only: hash-verify every input file against MANIFEST.md before
  and after; never save in place over an input. All writes land in fresh
  `out-o18b-*` directories.
- The O-4 source tree `the first set's O-4 fixture tree (` must
  remain on disk, untouched — `in-original`'s absolute include resolves
  against its `abs.xml` there. The set-root `o-fixtures-4/outside.xml` (the
  parent-relative target for `in-original` and `in-no-abs`, per MANIFEST.md)
  must likewise not be moved.

## Input — three variants of the O-4 project

Each variant is a copy of the O-4 project with its full supporting tree,
placed under `o-fixtures-4/` so that a parent-relative include resolves to
the variant's **own** sibling `outside.xml` (copied in). Hashes are in
MANIFEST.md.

### `in-original/` (control; the O-4 project as-is)

- `proj.btproj` — `project_name="O4"`, all four includes:
  `sub/tree.xml`, `../outside.xml`, `deep/nest/tree2.xml`, and the
  **absolute** `/abs/in-o4-paths/abs.xml (the input as measured held a machine-specific path; published here neutralised)`
  (unre-pointed; resolves at its original location).
- `abs.xml` in-tree, `outside.xml` beside the project, `sub/tree.xml`,
  `deep/nest/tree2.xml`.

### `in-no-abs/`

Identical to `in-original/` except the absolute include is **removed** from
`proj.btproj` (three includes remain). `abs.xml` stays on disk in the same
relative location, **unreferenced** — this variant does not reference it, so
the still-original absolute path string never matters here.

### `in-no-abs-no-parent/`

Identical to `in-original/` except **both** the absolute include and the
parent-relative `../outside.xml` include are removed from `proj.btproj`
(two includes remain: `sub/tree.xml`, `deep/nest/tree2.xml`). `abs.xml` and
`outside.xml` stay on disk beside the project, **unreferenced**.

## Experiment — one export per variant, dialog left at defaults

For each variant, in the order below, run the same minimal sequence. The
dialog state is **not** manipulated (the O-18b question is what the default
state does to each include form, so any deliberate tick/untick would
confound it): open the project, read and record the dialog verbatim, set the
destination via Browse, OK, then enumerate and hash everything written.

### Step 0 — control: reproduce the known O-18 project-file-only result

- Open `the O-18 control project (from the third set)` (the
  two-include unmodified project from o-fixtures-3, known to export
  project-file-only in the session-2 era). **Do not modify anything.**
- Export with all rows at their default state to a fresh
  `o-fixtures-4/out-o18b-control/` directory: Browse →
  `this set out-o18b-control/proj.btproj` → Return →
  OK.
- Enumerate everything written (`find` the whole out dir), hash every file,
  and record the written `proj.btproj`'s include lines verbatim. **Expected:
  `proj.btproj` only** — if this export also copies trees, the O-18b variants
  below are measuring a changed Groot2 state and the run must be re-sequenced
  from a clean launch.

### Steps 1–3 — the three variants (same procedure)

For each variant `<name>` in {`original`, `no-abs`, `no-abs-no-parent`}:

1. **Open** `o-fixtures-4/in-<name>/proj.btproj` (freshly — close the
   previous project first if one is open; note any load warnings about
   missing includes; record whether every listed tree appears in the Trees
   panel, and which, so a missing reference is observable in the UI).
   **Do not modify anything.** Screenshot the Trees panel for the record.
2. **Project row → floppy icon** → read the "Choose project path" dialog
   **verbatim before touching it**: row count, exact row labels (full path
   vs. basename), exact state token per row (`n/a`, ticked/unticked, other),
   any copy-style option, the pre-filled Project Path text. Screenshot.
3. Set the destination via **Browse** → type
   `this set out-o18b-<name>/proj.btproj` → Return →
   OK (Return if the OK button misses under the mouse).
4. **Enumerate everything written**: `find` the whole
   `out-o18b-<name>/` tree, hash every file, and record which expected files
   (project file, `tree.xml`, `outside.xml`, `tree2.xml`, `abs.xml` — where
   referenced) were or were not written, and in what subdirectory structure
   (flattened to the destination root vs. subdirectory preserved).
5. Record the written `proj.btproj`'s include lines **verbatim** (basename-
   flattened, source-relative preserved, or repointed elsewhere) and whether
   any unreferenced on-disk files (the leftover `abs.xml`/`outside.xml` in
   the reduced variants) were copied anyway.
6. Close the zombie export dialog (Escape).

### Step 4 — post-verification

Re-hash every input file in all three variants against MANIFEST.md and
confirm the inputs and the O-4 source tree are untouched (no in-place
writes). Leave the app idle: welcome screen, editor mode, V4, no project.

## Expected answers this rig must settle

1. Which include form triggers copy-and-flatten? The variant in which removing
   the form makes the export project-file-only is the trigger; the O-4
   absolute path (`/abs/in-o4-paths/abs.xml`) is the leading
   candidate because it is the only include that does not resolve inside the
   project's own directory tree.
2. In the variants that still copy, do the surviving includes also get
   flattened to basenames, and is the written `proj.btproj`'s include text
   rewritten correspondingly (including for an absolute include that no
   longer exists at the destination)?
3. Are unreferenced files sitting beside the project ever copied into the
   destination?
4. Does `in-original` reproduce session 1's full copy-and-flatten output
   (five files at the destination root, includes rewritten to basenames)?
