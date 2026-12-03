# O-Answers-4 protocol — the include-form sweep (O-18b)

Publication date: 2026-11-28 (republished 2026-12-03).

## Purpose

Measure whether any include form (subdirectory, parent-relative,
deep-nested, absolute) triggers the first session's copy-and-flatten
export behavior, by exporting the same project unmodified with
successively fewer include forms.

## Inputs

Three self-authored BT.CPP v4-dialect projects, each a minimal
two-tree set (a Sequence with a Script node and a Sequence with an
AlwaysSuccess node), differing only in their `proj.btproj` include
lines:

| variant | includes |
|---|---|
| `in-original` | subdirectory (`sub/tree.xml`), parent-relative (`../outside.xml`), deep-nested (`deep/nest/tree2.xml`), absolute (`/abs/in-o4-paths/abs.xml`) |
| `in-no-abs` | subdirectory, parent-relative, deep-nested |
| `in-no-abs-no-parent` | subdirectory, deep-nested |

The absolute include in `in-original` is published with a neutral
path; the measurement input held a machine-specific path that resolved
to a file outside this set. `in-original`'s `abs.xml` and
`outside.xml` are present on disk but unreferenced (the absolute
resolve goes elsewhere; `../outside.xml` resolves to the set root).

A control (the third set's O-18 two-include project) was exported
alongside as a known-behavior check.

## What was run

Four exports, each of an **unmodified** project (nothing opened in
the canvas, nothing dirtied):

1. The control project exported to `out-o18b-control/`.
2. `in-original` exported to `out-o18b-original/`.
3. `in-no-abs` exported to `out-o18b-no-abs/`.
4. `in-no-abs-no-parent` exported to `out-o18b-no-abs-no-parent/`.

The export used the reference's project-export flow, with the
destination set through a directory chooser (never the pre-filled
input path, which if confirmed would overwrite the input).

## Recorded results

Each destination, enumerated:

```
out-o18b-control/: proj.btproj
out-o18b-original/: proj.btproj
out-o18b-no-abs/: proj.btproj
out-o18b-no-abs-no-parent/: proj.btproj
```

**Every destination received exactly one file: `proj.btproj`.** No
tree file was copied into any destination, referenced or not.

Input hashes re-verified after all four exports: all three variant
trees and the control project byte-identical to their pre-run state.

## What this settles

The first session's copy-and-flatten (all four trees copied into a
fresh destination, flattened to basenames) did **not reproduce** on
the same include-form set under unmodified conditions. The remaining
hypothesis for what differs: all trees dirty/ticked simultaneously;
the pre-filled destination; or the last-saved association. What was
measured that narrows it: the third set's export of a single ticked
dirty tree to a separate destination also produced project-file-only,
so a single dirty tree does not trigger it.

## Written include lines

Every include in the written `proj.btproj` files is
**destination-relative**, pointing back at its **resolved source**
(not at the destination): subdirectory paths preserved; an absolute
include resolved then re-expressed as a relative path; unreferenced
files never copied. Each written project file is a Groot2-format
rewrite (4-space indent, `BTCPP_version="4.10"` stamp, the empty
`<TreeNodesModel/>` with its comment line appended) regardless of
input style. The exports are byte-distinct in their repointed
`path=` values, the number of includes, and their `project_name`
values.

**Include order:** ascending on the written path in
`out-o18b-control`, `out-o18b-no-abs`, and
`out-o18b-no-abs-no-parent`. In `out-o18b-original` the `../../`
include comes last though it sorts first by byte order — the written
order there is not byte-ascending. The full set is consistent with
ascending on the resolved absolute path (a hypothesis; the capture
layout is not published).
