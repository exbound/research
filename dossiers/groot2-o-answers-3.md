# Groot2 save-behavior answers, third set — O-18 and the duplicate-model question (2026-11-25)

**Reference:** Groot2 v1.10.0, PRO tier (30-day trial route, dossier
G-3), editor mode, target BT.CPP **4.10**.

**Fixture set:** [`../fixtures/groot2/o-answers-3/`](../fixtures/groot2/o-answers-3/)
— self-authored BT.CPP v4-dialect inputs, the reference's own written
outputs, a [`MANIFEST.md`](../fixtures/groot2/o-answers-3/MANIFEST.md)
with every hash re-derived at publication, and the
[`PROTOCOL-3.md`](../fixtures/groot2/o-answers-3/PROTOCOL-3.md)
describing how each measurement was taken. All paths cited below are
relative to that directory unless otherwise noted; every byte-level
claim carries the file that shows it and the MANIFEST hash that pins
it. This is the continuation of
[`groot2-o-answers-2.md`](groot2-o-answers-2.md)
(O-10…O-16), which in turn continued
[`groot2-o-answers.md`](groot2-o-answers.md) (O-1…O-9): **O-18 is
answered here**; the exporter file-copy question the second
set left NEEDS-MEASUREMENT is narrowed, plus a **duplicate-model-declaration**
behavior measured alongside it.

---

## O-18 — the export dialog's Save column: **ESTABLISHED**; the file-copy question: **OPEN**

*(Corrected by the fifth set's O-18c in
[`groot2-o-answers-5.md`](groot2-o-answers-5.md): the dialog this
set calls the export dialog is the reference's **save-project**
dialog, which writes only the project file into the destination. The
reference's **export** dialog,
used by the first and fifth sessions, copies the included files into
the destination by design, so the copy-and-flatten is answered.)*

**Question** (spec §3.3; carried open by the second set): the two
prior recorded sessions disagree on what a project export writes —
one copied all trees into the destination, the other wrote only the
project file. What is the rule?

**Input:** `in-o18-proj/` (`dfeafb16…` / `f3009289…` /
`2a04b394…`) — a minimal project with two includes in
flat-then-subdir order (`tree-a.xml`, then `sub/tree-b.xml`).

**Method:** the same project exported **four** times (PROTOCOL-3.md),
the tree state at export time the only variable: (1) unmodified,
(2) re-opened fresh, unmodified, (3) both trees opened in the canvas,
unmodified, (4) one port of one tree modified and left dirty. Each
destination directory was enumerated after its export.

**The dialog (observed structure):** a header (paraphrased: the included files are listed and the modified ones selected for saving); a two-column
table (`Save` | `File Name`) with one row per include — the
**basenames** of both files, **in the reverse of the project file's
include order** (`tree-b.xml` before `tree-a.xml`); a `Project Path`
field **pre-filled with the input project's own path** (accepting the
pre-fill exports onto the input tree — hit in this session, see
below); a Browse button beside the field; Cancel and OK buttons.

**Answer 1 — the Save column is driven entirely by tree dirtiness:**

- An **unmodified** tree's row reads `n/a` and carries **no control**:
  clicking the cell and pressing space on the focused row change
  nothing (both tested, exports 1–3). The ticked state is **not
  settable by hand** on an unmodified row.
- A **modified (dirty)** tree's row becomes a **real checkbox, ticked
  by default** (export 4: `tree-a.xml` ticked, `tree-b.xml` still
  `n/a`).

**Answer 2 — the tick does not copy the tree into the destination. It
saves the tree in place, at its own path:**

With the tick left on, export 4's destination received
`proj.btproj` **only** — no tree file. The modified tree was
**rewritten at its source path** (the include path): the reference
canonicalized it in place — the port change committed, the version
stamp added, the model block appended — which is what a reference-mode
save of that tree produces at that location. The save target is
**where the tree's include points**, not the export destination.

**Answer 3 — all four exports produced a byte-identical project file:**

| destination | bytes | sha256 |
|---|---:|---|
| `out-o18-copy/proj.btproj` | 289 | `fc53554a…` |
| `out-o18-only/proj.btproj` | 289 | `fc53554a…` |
| `out-o18-open/proj.btproj` | 289 | `fc53554a…` |
| `out-o18-mod/proj.btproj` | 289 | `fc53554a…` |

The written project file, verbatim (`out-o18-copy/proj.btproj`, and
byte-identical in all four):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<root BTCPP_format="4" BTCPP_version="4.10" project_name="O18">
    <include path="../in-o18-proj/sub/tree-b.xml"/>
    <include path="../in-o18-proj/tree-a.xml"/>
    <!-- Description of Node Models (used by Groot) -->
    <TreeNodesModel/>
</root>
```

From the input (`dfeafb16…`): the version stamp **added**, the include
order ascending on the written path (byte order; consistent with the first set's O-4 ascending basenames and the second set's sorted-on-write observation)
rewritten **destination-relative** — the subdirectory segment
**preserved** (`sub/tree-b.xml` keeps its `sub/` prefix; nothing is
basename-flattened) — 4-space indent, and an empty
`<TreeNodesModel/>` appended. This matches the second set's
exporter include rule; the new fact is that the copy behavior does
not change a single byte of it.

**Answer 4 — the two prior sessions' results and the open question:**

- The **second session's** "project file only" is the **unmodified**
  case: nothing tickable, no in-place save triggered, project file
  with repointed includes only. This set's exports confirm it.
- The **first session's** O-4 result (all four trees copied into a
  FRESH destination, flattened to basenames) is **not explained** by
  the Save-column rule — the sources could not have pointed at a
  directory that did not exist, and O-18 shows a ticked dirty tree
  saves in place, not to the destination. The sessions differ at least in
  the include forms (parent-relative, absolute, deep subdirectory);
  dirty state and the dialog's pre-filled destination are also
  candidates. This is the open question.

What O-18 establishes for this input: the Save column controls
in-place saves, and unmodified trees produce project-file-only
exports. What stays open: the first session's copy-and-flatten
result (a fresh destination, all trees copied, basenames). The
deciding experiment (O-18b) re-runs the first set's O-4 fixture
unmodified into a fresh directory, then with the absolute include
removed, then with the parent-relative include removed.
*(O-18b, run in
[`groot2-o-answers-4.md`](groot2-o-answers-4.md), ruled out the
include forms: every variant wrote the project file only. The copy
itself is answered by the fifth set's O-18c: it is the export
dialog's behaviour, and this set used the save-project dialog.)*

**Answer 5 — the dialog's structure (as observed, all four exports):**

Two rows — the subdirectory tree (`tree-b`) is listed **first**, i.e.
in the **reverse of the project file's include order** — a
`Project Path` field **pre-filled with the input project's own path**
(accepting the pre-fill writes the export onto the input tree; hit
three times this session, inputs restored byte-exact each time), and
**Browse** / **Cancel** / **OK** buttons. The Browse and OK hit
areas nearly overlap (the input-rewrite incidents of the next
paragraph).

**Incidents (recorded for future sessions):** confirming the export
dialog while its Project Path field still held the pre-filled **input**
path rewrote the input project file in place, with the reference's
canonical rewrite of that file (stamp added, include order changed, 4-
space indent, model block appended) — hit three times before the
Browse/OK button placement was observed; the input was restored
byte-exact each time and re-verified against the MANIFEST
(`dfeafb16…`). The Browse and OK buttons' hit areas nearly
overlap, so clicks aimed at Browse fired OK. The port editor
accepts a code-completion popup on Return (it must be escaped
first). The dialog's Project Path field
left-scrolls and can render without the leading slash (the written
path was verified absolute each time).

---

## Duplicate model declarations — **ESTABLISHED**

**Question:** a project's `TreeNodesModel` and an included tree's own
`TreeNodesModel` both declare the **same** model entry — accepted,
warned, or refused? If accepted, what does a save write?

**Fixture:** `o18-dupmodel/` — `proj.btproj` (`55f46f98…`) declares
`<Action ID="X"/>` in its own model block and includes `tree-x.xml`,
whose **own** model block declares the **byte-identical** line
(one `    <Action ID="X"/>` in each file).

**Result:**

- **Accepted silently.** The project loaded with **no dialog, no
  warning, no error**. The model list showed the entry **once** (two
  byte-identical declarations did not produce two UI entries), and
  the `X` node instantiated in the canvas with no complaint.
- **A per-file save writes the entry once.** Dirtying the tree and
  saving it (project-tree panel, per-file Save) rewrote
  `tree-x.xml` to the published post-save bytes (`c1af551b…`,
  339 B): the written model block contains the entry **exactly
  once** (`grep -c 'Action ID="X"'` on the written file returns 1),
  with the port change committed and the version stamp added
  (reference-normalized, 2-space body, same shape as the in-place
  export save above). The tree already carried the identical entry
  before the save, so merging the project's declaration in and then
  deduplicating would give the same bytes. Whether the save merges
  is therefore not measured; only that it wrote the entry once.
- **The project file is untouched by the tree save** —
  `proj.btproj` hash unchanged before and after
  (`55f46f98…`); the project's own declaration survives.

**Combined answer:** a byte-identical duplicate declaration across
the project and its included trees is a **legal, silent** input; the
reference merges it to a single model on load, and a per-file save emits the
entry once. A compatible loader must not refuse this input, and a
compatible writer writes the entry once (whether a save would add a
project-declared model the tree lacks was not tested).

---

## What this closes and what stays open

- **Closes the second set's NEEDS-MEASUREMENT in part:** the Save
  column's behavior (tick = in-place save at the include path) and
  the project-file-only export for unmodified trees. For spec §3.3:
  *write the project file; rewrite includes relative to the
  destination (ascending, subpaths preserved); stamp it; append the
  project-level model list; and for every dirty tree, save it in
  place at its include path.* The file-copy question (what triggers
  the first session's copy-and-flatten) is **open**, pending O-18b
  (since run: see the note below).
- **Still open from the earlier sets:** O-3 (V3 `TreeNodesModel`
  rule, deferred to the later editing milestone), O-7 (reconnect
  back-off, non-blocking timing property). O-18b has since been
  answered (next bullet), and the copy-and-flatten by the fifth
  set's O-18c.
- **Forward pointer:** O-18b is answered in
  [`groot2-o-answers-4.md`](groot2-o-answers-4.md). No include form
  reproduced the copy-and-flatten. The fifth set's O-18c
  ([`groot2-o-answers-5.md`](groot2-o-answers-5.md)) answers it: the
  copy is the export dialog's, and this set used the save-project
  dialog.

---

## Wall statement

This set contains text files only — no screenshots or images. No
capture-tooling or rig details appear in it; the record is the
input/output bytes, the MANIFEST hashes, and this findings record.
The incident notes describe the reference's own dialogs and buttons,
not the rig that drove them.
