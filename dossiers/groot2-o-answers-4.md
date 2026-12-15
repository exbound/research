# Groot2 save-behavior answers, fourth set — O-18b: the include-form sweep (2026-11-28)

**Reference:** Groot2 v1.10.0, PRO tier (30-day trial route, dossier
G-3), editor mode, target BT.CPP **4.10**.

**Fixture set:** [`../fixtures/groot2/o-answers-4/`](../fixtures/groot2/o-answers-4/)
— three self-authored BT.CPP v4-dialect project variants (the first
set's O-4 project with all four include forms; the same with the
absolute include removed; the same with both absolute and
parent-relative removed), plus the four exports' written project
files, a [`MANIFEST.md`](../fixtures/groot2/o-answers-4/MANIFEST.md)
with every hash re-derived at publication, and a
[`PROTOCOL-4.md`](../fixtures/groot2/o-answers-4/PROTOCOL-4.md)
describing how each measurement was taken. The input
`in-original/proj.btproj` is published with a neutral absolute include
path (the measurement input held a machine-specific path); the written
include lines that derive from it are shown with their capture-tree
prefixes. This is the continuation of
[`groot2-o-answers-3.md`](groot2-o-answers-3.md) (O-18 and the
duplicate-model behavior).

---

## O-18b — the include-form sweep: **ESTABLISHED**

**Question** (from O-18, spec §3.3): does any include form
(subdirectory, parent-relative, deep-nested, absolute) trigger the
first session's copy-and-flatten export behavior?

**Answer: no.** The control (the O-18 two-include project)
reproduced project-file-only, and all three variants — including the
original O-4 project carrying all four include forms — also produced
project-file-only exports. Every destination contained exactly one
file (`proj.btproj`; the four destinations enumerated by `find` in
PROTOCOL-4). No tree file was copied into any destination, referenced
or not.

The spec §3.3 rule for unmodified trees is therefore:
*write the project file; rewrite each include destination-relative,
pointing back at its resolved source, subdirectory paths preserved;
an absolute include is re-expressed as a relative path (resolved,
then rewritten); stamp it; append the project-level model list.*
Through the dialog this set used, no copy-and-flatten happened for
unmodified trees.

*(Corrected by the fifth set's O-18c in
[`groot2-o-answers-5.md`](groot2-o-answers-5.md): the writes this
set calls exports went through the reference's **save-project**
dialog, which writes only the project file into the destination. The
reference's **export** dialog,
used by the first and fifth sessions, copies the included files into
the destination by design, so the copy-and-flatten is answered.)*

### What was measured

Four exports, each of an unmodified project (nothing opened in the
canvas, nothing dirtied, no tree modified):

| input | includes | destination contents |
|---|---|---|
| control (O-18 two-include project) | flat + subdirectory | proj.btproj only |
| `in-original` | subdirectory + parent-relative + deep-nested + absolute | proj.btproj only |
| `in-no-abs` | subdirectory + parent-relative + deep-nested | proj.btproj only |
| `in-no-abs-no-parent` | subdirectory + deep-nested | proj.btproj only |

**Evidence:** every output `proj.btproj` hash in
[`MANIFEST.md`](../fixtures/groot2/o-answers-4/MANIFEST.md); the
destination enumerations in
[`PROTOCOL-4.md`](../fixtures/groot2/o-answers-4/PROTOCOL-4.md).

### Written include lines

Every include is rewritten **destination-relative**, pointing back
at its **resolved source** (not at the destination): subdirectory
paths preserved; an absolute include resolved then re-expressed as a
relative path; unreferenced files never copied. Each written
`proj.btproj` is a Groot2-format rewrite (4-space indent,
`BTCPP_version="4.10"` stamp, empty `<TreeNodesModel/>` appended)
regardless of input style.

**Include order** (from the bytes): ascending on the written path
in three of the four outputs. In `out-o18b-original` the
`../../` include comes **last** though it sorts first by byte
order — the written order is not simply byte-ascending there. The
order is **consistent with ascending on the resolved absolute path**
(a HYPOTHESIS: the capture layout is not published, so this cannot be
checked from the published bytes alone). The export dialog's rows
match the written include order, not the reverse of the project
file's input order.

### The first session's copy-and-flatten — **HYPOTHESIS**

*(Superseded: the fifth set's O-18c attributes the copy to the
reference's export dialog, which the first session used and this set
did not. See the closing section.)*

The first session's O-4 export (all four trees copied into a fresh
destination, flattened to basenames) did **not reproduce** under
unmodified conditions on the same include-form set. The remaining
hypothesis for what differs:

- **all trees dirty/ticked simultaneously** (the third set's export
  with a single ticked tree produced project-file-only; this premise
  that the first session had modified multiple trees is not borne
  out by its record, where O-4 was loaded and exported unedited);
- the **pre-filled destination** (the first session's export may have
  used the input's own directory as the destination — the O-4
  in-place repeat did);
- the **last-saved association** (the second set records the exporter
  resolving includes from the tree's last-saved location, which
  persists across a close/reopen within one session).

What was measured: the third set's export #4 (a ticked dirty tree
exported to a separate destination) also produced project-file-only,
so a single dirty tree does not trigger it. What remains untested is
the all-trees-dirty case, the pre-filled-destination case, and the
last-saved-association case.

---

## What this closes and what stays open

- **Closes the O-18b question**: no include form triggers
  copy-and-flatten; the dialog this set used writes the project file
  only for unmodified trees.
- **The spec §3.3 rule is established** for unmodified trees.
  *(Corrected by the fifth set's O-18c in
  [`groot2-o-answers-5.md`](groot2-o-answers-5.md): these writes went
  through the reference's save-project dialog, not its export dialog,
  so the rule is the one for saving a project to a new path. The
  export dialog copies the included files, which accounts for the
  first session's copy-and-flatten and refutes the all-trees-dirty
  hypothesis above.)*
- **Still open**: O-3 (V3 `TreeNodesModel` rule,
  deferred); O-7 (reconnect back-off, non-blocking).
- **Forward note on the first set** ([`groot2-o-answers.md`](groot2-o-answers.md)):
  O-4's in-place export (into the project's own directory) also
  produced flattened basenames. That is the export dialog's
  behaviour (fifth set, O-18c), not the include forms.
