# MANIFEST — o-answers-4 (O-18b, the include-form sweep)

Publication date: 2026-11-28 (rig session 2026-11-28, published 2026-12-03).
Every hash re-derived with `sha256sum` at publication.

**Provenance:** every input file self-authored; `out-*` directories are
the reference application's written output (one `proj.btproj` each). No
vendor-authored content. The input `in-original/proj.btproj` is published
with a neutral absolute include (`/abs/in-o4-paths/abs.xml`); the
measurement input held a machine-specific path (noted in PROTOCOL-4).
The written include lines that derive from it carry capture-tree
prefixes (`../../` forms); the path structure is the finding.

| path | bytes | sha256 |
|---|---:|---|
| `outside.xml` (set root) | 173 | `e826c43c602bb3630481a3b721a7ad6aa709871f35b1f4bfebc23df5c1162613` |
| `in-original/proj.btproj` | 242 | `a410c35c09e794e659952b1b017b78b81fa6ebfe23c5d2ecbf106df2876c3a60` |
| `in-original/abs.xml` | 177 | `9fcf75015145f18e8a30064835d7b3e4703c4a16d191b258ca1b9d5a6238444f` |
| `in-original/outside.xml` | 173 | `e826c43c602bb3630481a3b721a7ad6aa709871f35b1f4bfebc23df5c1162613` |
| `in-original/sub/tree.xml` | 173 | `64e3c096866ca46ea28b4364c2077fce32a47a056c2e7a85c98993114dc1b774` |
| `in-original/deep/nest/tree2.xml` | 176 | `5658488876b0ab1f4a6d54e3e4530f1eed32fab3f91d8fdc857ba696952e60f4` |
| `in-no-abs/proj.btproj` | 197 | `fc71799713c4d78eefd1744da90df58f70764d8c880815190e3dad8b4b70ec70` |
| `in-no-abs/abs.xml` | 177 | `9fcf75015145f18e8a30064835d7b3e4703c4a16d191b258ca1b9d5a6238444f` |
| `in-no-abs/outside.xml` | 173 | `e826c43c602bb3630481a3b721a7ad6aa709871f35b1f4bfebc23df5c1162613` |
| `in-no-abs/sub/tree.xml` | 173 | `64e3c096866ca46ea28b4364c2077fce32a47a056c2e7a85c98993114dc1b774` |
| `in-no-abs/deep/nest/tree2.xml` | 176 | `5658488876b0ab1f4a6d54e3e4530f1eed32fab3f91d8fdc857ba696952e60f4` |
| `in-no-abs-no-parent/proj.btproj` | 162 | `d90b22bb8c9c72e886910c5206010d8569202126b0b1a0862f797c19c4ff1633` |
| `in-no-abs-no-parent/abs.xml` | 177 | `9fcf75015145f18e8a30064835d7b3e4703c4a16d191b258ca1b9d5a6238444f` |
| `in-no-abs-no-parent/outside.xml` | 173 | `e826c43c602bb3630481a3b721a7ad6aa709871f35b1f4bfebc23df5c1162613` |
| `in-no-abs-no-parent/sub/tree.xml` | 173 | `64e3c096866ca46ea28b4364c2077fce32a47a056c2e7a85c98993114dc1b774` |
| `in-no-abs-no-parent/deep/nest/tree2.xml` | 176 | `5658488876b0ab1f4a6d54e3e4530f1eed32fab3f91d8fdc857ba696952e60f4` |
| `out-o18b-control/proj.btproj` | 321 | `4321fbe077c0afe48c6ed27f381df51b693f92f4b4b6018cc2d7fb571ae72c3f` |
| `out-o18b-original/proj.btproj` | 391 | `9ed5b92d545d3fd05716a6fb41230d4744d7f520be81cbf5370f4175fe365741` |
| `out-o18b-no-abs/proj.btproj` | 328 | `d45843c7dbe967e8087760f0b8f0b7da76aff6a04bc95be27cf33a6a1957b8c6` |
| `out-o18b-no-abs-no-parent/proj.btproj` | 311 | `58b02d6f9c6ab7dc6c036775faae7e81ed7b5bc1c5eac969905e233f99ac6d27` |

**Unreferenced files in `in-original/`:** `abs.xml` and `outside.xml`
are present on disk but not referenced by `proj.btproj` (the absolute
include resolves outside the set; `../outside.xml` resolves to the set
root). The same applies to `in-no-abs/outside.xml` (its include is
removed). These files exist so the remaining includes resolve; their
presence is not an export-behavior claim.

**Duplicate files:** `abs.xml` (177 B, `9fcf7501…`),
`outside.xml` (173 B, `e826c43c…`), `sub/tree.xml` (173 B,
`64e3c096…`), and `deep/nest/tree2.xml` (176 B, `56584888…`) are
byte-identical across all three variant directories; the variants
differ only in `proj.btproj` (include lines and `project_name`).

**Every destination received exactly one file** (`proj.btproj`; the
four `out-o18b-*` directories enumerated with `find`, recorded in
PROTOCOL-4). Unreferenced files were never copied to any destination.

**Include order in the written outputs:** ascending on the written path
in `out-o18b-control`, `out-o18b-no-abs`, and
`out-o18b-no-abs-no-parent`. In `out-o18b-original` the `../../`
include comes last though it sorts first by byte order — the order
there is not byte-ascending. The full set is consistent with ascending
on the resolved absolute path (a hypothesis; the capture layout is not
published).
