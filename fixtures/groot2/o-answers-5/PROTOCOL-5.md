# O-17 capture protocol (Groot2 reference, set 5)

Purpose: byte-exact capture of Groot2 v1.10.0 (PRO tier, editor mode,
target BT.CPP **4.10**) save behavior for the thirteen writer edge
questions of the implementation spec's O-17 — `(a)` through `(m)` below.
Every input file is self-authored BT.CPP v4 dialect (`(h)` is v3),
mirroring the established corpus conventions (PROTOCOL-2/3/4):
corrected-tree form — no `Action` node with children — 2-space indent,
double quotes, LF, single trailing newline. All custom models go in
`TreeNodesModel`. No vendor content.

**Hypotheses under test** (the spec states these as HYPOTHESIS; this set
decides them):

- **Rule 6** (port emission): a **declared** model's node is written
  with every port of the model, unset ones as `=""`, in the model's
  declaration order, `name` first; **built-in** nodes write only the
  ports the source set, in library source order; `SubTree` writes
  `ID` first with nothing added.
- **Rule 7** (wrapping): a tag with zero or one attribute stays on
  one line, whatever the value length.
- **Rules 8/9** (model block): a written tree's model block holds
  exactly the declared models it uses, sorted by `ID` (byte order),
  ports as `<input_port|output_port|inout_port name="…"
  [type="…"]/>` in declaration order, `editable` written when
  declared, `<description>` dropped.
- **§3.5** (V3-mode importer defaults): an undeclared node type with
  no children and used with a constant attribute set becomes an
  `<Action ID="…" editable="true">` model with untyped input ports in
  source order; built-in node types get no model.
- **§3.7** (refusals): the writer under test refuses the explicit
  `<Action ID="…">` form, reserved-attribute nodes, a port `default`
  on a used model, and a declared model whose `ID` is a built-in's.
  The reference's own behavior on these is the open question; record
  load **and** write.

## Input set

| sub-item | input dir | tree(s) | node(s) under test |
|---|---|---|---|
| (a) | `in-o17a-builtin-ports/` | `tree.xml` `SetPorts`, `tree2.xml` `UnsetPorts` | `Sleep`, `Repeat`, `RetryUntilSuccessful`, `SubTree` with/without `_autoremap` |
| (b) | `in-o17b-explicit/` | `Main` | `<Action ID="X" name="n"/>`; `_skipIf`/`_successIf`/`_onSuccess`/`_post` on built-ins; `SubTree … target="x"` |
| (c) | `in-o17c-root-attrs/` | `Main` | root attributes `main_tree_to_execute`, `foo` |
| (d) | `in-o17d-tree-include/` | standalone `tree.xml` + sibling `other.xml` | `<include path="other.xml"/>` |
| (e) | `in-o17e-port-defaults/` | `Main` | port `default="1"`, model `<description>` |
| (f) | `in-o17f-model-selection/` | `Main`, `Plain` | explicit `<Action ID="UsedModel"/>`, `SubTree` with declared `<SubTree ID="Sub"/>` model |
| (g) | `in-o17g-long-attr/` | `Main` | single long-attribute tag `<Script code="q×120"/>` |
| (h) | `in-o17h-v3/` (**v3 project, v3 mode**) | `Main` | `Alpha a b`, `Beta x`, `Gamma`, `AlwaysSuccess`, `<Decorator><AlwaysFailure/></Decorator>` |
| (i) | `in-o17i-builtin-model/` | `Main` | declared model `Sleep` agreeing with built-in |
| (j) | `in-o17j-attr-order/` | `Main` | `<PQ q="2" p="1" name="n"/>` (source order ≠ model order) |
| (k) | `in-o17k-extra-attr/` | `Main` | `<OnlyP p="1" extra="x"/>` (`extra` not a declared port) |
| (l) | `in-o17l-case-sort/` | `Main` | four models `ABC`, `Abc`, `aBc`, `abc` |
| (m) | `in-o17m-port-kinds/` | `Main` | `<TriPort inn="1" out="2" mid="3"/>` with `input_port`/`output_port`/`inout_port` |

## Required reference state (before any input)

- Groot2 launched, **idle, no project open, no tree open**, in
  **editor mode** (not Log Replay).
- **Format mode V4** (Settings → BTCPP format = 4), target 4.10.
- `(h)` additionally switches the app to **V3 mode** (Settings →
  BTCPP format = 3) and restores V4 after.

## Measurement route

For each sub-item, the written bytes land in a dedicated `out-o17X/`
directory:

- **Per-file save** = Trees panel → right-click the tree entry →
  *Save as…* → type the full output path (the save dialog's pre-filled
  input path is replaced).
- **Export** = a project-row icon → the export dialog → Browse →
  choose the destination directory in the directory chooser → OK.
  This is the export dialog, which copies the included files beside
  the new project file; the second to fourth sets went through a
  different, save-project dialog (O-18c in the dossier). The session
  notes do not record which of the row's icons opened it. The
  dialog's directory field discards typed edits, so the destination
  is set through the chooser only.

Inputs are read-only for the whole session; hash-verify every input
against `MANIFEST.md` before and after.

| sub-item | route |
|---|---|
| (a) | per-file save `tree.xml`, `tree2.xml` → `out-o17a/` |
| (b) | (load refused — see dossier) minimally-corrected copy `out-o17b-work/`; per-file save → `out-o17b/` |
| (c) | per-file save → `out-o17c/` |
| (d) | per-file save `tree.xml`, `other.xml` → `out-o17d/` (standalone, include-load prompt accepted) |
| (e) | export → `out-o17e/` (three accidental pre-filled exports quarantined to `out-o17e-accidental/`) |
| (f) | per-file save both trees → `out-o17f-tree/`; export → `out-o17f/` |
| (g) | per-file save → `out-o17g/` |
| (h) | (V3 mode) per-file save → `out-o17h/`; export, which landed in the same `out-o17h/`; corrected copies `out-o17h-work/`, `out-o17h-work2/` |
| (i) | per-file save → `out-o17i/`; export → `out-o17i-export/` |
| (j) | per-file save → `out-o17j/` |
| (k) | (load refused — see dossier) minimally-corrected copy `out-o17k-work/`; per-file save → `out-o17k/`; export → `out-o17k-export/` |
| (l) | export → `out-o17l/` |
| (m) | export → `out-o17m/` |

## Load-time refusals (paraphrased)

- **(b)** Opening `in-o17b-explicit/proj.btproj` triggers the Model
  Importer dialog, which says the node type is missing from the model
  block (paraphrased): the element name `Action` is read as an
  undeclared node type. Accepting the offer spawns another identical
  offer; the loop never converges, and closing the importer aborts the
  whole project load. The minimally corrected copy deletes only the
  explicit-`<Action>` line.
- **(h)** Opening `in-o17h-v3/proj.btproj` in V3 mode is refused
  with an error naming line 9 and saying a `<Decorator>` must carry
  an `ID` attribute. The minimally corrected copy #1 changes `<Decorator>`
  to `<Decorator ID="X">`; copy #2 removes the Decorator node
  entirely.
- **(i)** Opening `in-o17i-builtin-model/proj.btproj` is refused
  with a dialog saying `Sleep` is a built-in model and cannot be
  overridden, but the project still loads after OK, and the
  declaration is dropped.
- **(k)** Opening `in-o17k-extra-attr/proj.btproj` is refused with
  a dialog saying node `OnlyP` has an attribute `extra` that matches
  none of the model's ports, and the load **aborts** (the
  minimally corrected copy strips `extra="x"`).

## Byte-comparison rule

For every written file, diff against the matching input (after
re-deriving the input's hash) and against the canonical style of the
spec; record the sha256 of every written file. The full table is in
`MANIFEST.md`.

## What is **not** published

The rig-mechanics of the capture — window IDs, click coordinates,
screenshot filenames, app-restart/recovery sequences — are rig
internal and are not published with the fixtures.
