# Groot2 save-behavior answers, fifth set — O-17: the thirteen writer edge cases (2026-12-03)

**Reference:** Groot2 v1.10.0, PRO tier, BT.CPP **4.10** target,
editor mode.

**Fixture set:** [`../fixtures/groot2/o-answers-5/`](../fixtures/groot2/o-answers-5/)
— thirteen self-authored BT.CPP v4-dialect inputs (the (h) input is
v3), the reference application's own written outputs for each, four
minimally-corrected copies of the inputs the reference refused to
load, a quarantine of three pre-filled-destination exports from the
(e) session, a
[`MANIFEST.md`](../fixtures/groot2/o-answers-5/MANIFEST.md) with every
hash re-derived at publication, and a
[`PROTOCOL-5.md`](../fixtures/groot2/o-answers-5/PROTOCOL-5.md)
describing how each measurement was taken. This is the continuation of
[`groot2-o-answers-4.md`](groot2-o-answers-4.md) (O-18b, the
include-form sweep).

Twelve sub-items are **ESTABLISHED** and (l) is **NARROWED**. The
exports in this set also copied tree files, which the second to
fourth sets' did not, because they went through a different dialog;
see O-18c under (e). The findings, in
spec order:

---

## O-17 (a) — built-in port emission — **ESTABLISHED**

**Question:** which ports of a built-in node are written, in what
order, and are unset ones written empty?

**Answer:** the every-declared-port rule extends to built-ins:
unset built-in ports are written **empty** (`msec=""`,
`num_cycles=""`, `num_attempts=""`), refuting the §3.2 rule 6
HYPOTHESIS that built-ins write only source-set ports. `SubTree`
writes `ID` first and nothing else; `_autoremap="true"` (when in the
source) is **preserved byte-for-byte** and is not defaulted to
`true`/dropped; a plain `<SubTree ID="Second"/>` stays a plain line
(nothing added). No built-in in this fixture emits more than one port,
so multi-port ordering for built-ins is not exercised. The rule is
scoped by (e): an unset port **without** a default is written empty,
but `WithDefaults`, whose only port declares `default="1"`, was
written bare (`<WithDefaults/>`), so the port with a default was
omitted.

The writer also **adds** `BTCPP_version="4.10"` to the root tag (two
attributes → the root tag wraps, one attribute per line) and appends
an empty `<TreeNodesModel/>` block (with its `<!-- Description of
Node Models (used by Groot) -->` comment). The tree **order in a per-file
save is not the source order** — `tree.xml`'s source had `SetPorts`
first, `Second` last; the written file has `Second` first. That is
ascending order by tree ID (`Second` < `SetPorts`), which also fits
(b) and (f), though there the source was already in that order, so
only this file separates it from source order. Recorded as an
observation, not a rule.

**Evidence:**
- [`out-o17a/tree.xml`](../fixtures/groot2/o-answers-5/out-o17a/tree.xml)
  `8f6dfedb…` — 2-attr root wraps; `_autoremap` preserved; tree order
  reversed.
- [`out-o17a/tree2.xml`](../fixtures/groot2/o-answers-5/out-o17a/tree2.xml)
  `f1f97392…` — **the decider**: `<Sleep/>` → `<Sleep msec=""/>`;
  `<Repeat>` → `<Repeat num_cycles="">`;
  `<RetryUntilSuccessful>` →
  `<RetryUntilSuccessful num_attempts="">`.

## O-17 (b) — explicit `<Action ID=…>` form and reserved
attributes — **ESTABLISHED**

**Question:** how does the reference handle the explicit form and the
reserved (`_`-prefixed) attributes — written, dropped, or refused?

**Answer:**

- **Load:** the reference does **not load** this input's explicit
  `<Action ID="X" name="n"/>` line, where `X` is **not declared** in
  any model block (it also carries `name`). It reads the **element name**
  `Action` as an undeclared node type, offers to create a
  zero-port `ID="Action"` model, and the offer **never converges** —
  accepting spawns an identical offer. Closing the importer aborts
  the whole project load. The project loads only after the
  explicit-`<Action>` line is removed (minimally corrected copy).
  This is not a refusal of the explicit form as such: in (f) the
  explicit form naming a **declared** model loads and is normalized
  on write. Which of the two differences (undeclared `ID`, or the
  `name` attribute) causes the refusal was not separated.
- **Write** (per-file save of the corrected copy): the reserved
  attributes are **preserved byte-for-byte** — `_skipIf="true"`,
  `_successIf="true"`, `_onSuccess="x=1"`, `_post="y=2"`. The
  `Sleep` node's declared port `msec="1000"` is written **first**,
  then the reserved attributes in source order (`_onSuccess`,
  `_post`; source order and alphabetical order coincide here, so
  this input does not separate them), one per line (three-attribute tag wraps). The
  `SubTree`'s remapping attribute `target="x"` is **preserved on
  the node**, and the model block stays `<TreeNodesModel/>` — **no
  remapping row** is created.

**Evidence:**
- [`out-o17b/tree.xml`](../fixtures/groot2/o-answers-5/out-o17b/tree.xml)
  `e33b3781…`
- [`out-o17b-work/`](../fixtures/groot2/o-answers-5/out-o17b-work/)
  — minimally corrected input (the `<Action ID="X">` line removed);
  `proj.btproj` `e995e58b…`, `tree.xml` `d2f5e2b9…`

## O-17 (c) — non-spec root attributes — **ESTABLISHED**

**Question:** are non-spec root attributes preserved on a reference
save, and in what order relative to the stamp?

**Answer:** `main_tree_to_execute="Main"` is **preserved** and
written **after** the stamp attributes, one attribute per line:

```
<root BTCPP_format="4"
      BTCPP_version="4.10"
      main_tree_to_execute="Main">
```

The **unknown** root attribute `foo="bar"` is **dropped** — despite
the §2.1 parser-preservation rule, the writer drops root attributes
it does not recognize. The writer adds the `BTCPP_version` stamp
even though the input had only `BTCPP_format`.

**Evidence:**
- [`out-o17c/tree.xml`](../fixtures/groot2/o-answers-5/out-o17c/tree.xml)
  `ccaa41dd…`

## O-17 (d) — `<include>` in a tree file — **ESTABLISHED**

**Question:** does a per-file save of a tree **with** an
`<include>` preserve the include, and where?

**Answer:** the include line is **preserved at its source
position** (before the `<BehaviorTree>`), with the **path not
rewritten** (`other.xml` stays relative) and a **blank line**
separating the include from the `<BehaviorTree>`. The included
file's content does **not** appear in the written tree;
`other.xml` saved separately is a clean tree file (no include
line) with the usual empty `<TreeNodesModel/>` trailer.

**Evidence:**
- [`out-o17d/tree.xml`](../fixtures/groot2/o-answers-5/out-o17d/tree.xml)
  `0db686ff…`
- [`out-o17d/other.xml`](../fixtures/groot2/o-answers-5/out-o17d/other.xml)
  `91e210d3…`

## O-17 (e) — port `default` and model description in the
model block — **ESTABLISHED**

**Question:** how are a port's `default` attribute and the model's
`<description>` serialized when the export writes the model block?

**Answer:** `default="1"` is **preserved**, written **after**
`name` on the same line:

```
<input_port name="msec" default="1"/>
```

The model's `<description>…</description>` is **dropped** —
confirming the §3.2 rule 9 description-drop HYPOTHESIS. The
project-file model block indents four spaces, rows stay on one
line.

**The export also wrote the tree file, through a different dialog
from O-18 and O-18b.** The project was opened and exported with no
per-file save in between, and the export wrote `proj.btproj` **and**
a normalized `tree.xml` into `out-o17e/`. The include stayed the bare
`tree.xml`, now naming the copy beside it, where O-18's
save-project writes repointed their includes back at the source
(`../in-o18-proj/tree-a.xml`).
The three accidental pre-filled exports wrote the same pair. The
same happened in (l) and (m), also exported straight after opening,
and in (f), (i) and (k), where per-file saves came first into a
different directory. ((h)'s export landed in the directory its
per-file save had already written, so it cannot show this.)

The dialog explains it. This session's dialog is an **export**
dialog: its header says that exporting creates a new project file
and saves a copy of each included file into the chosen directory,
overwriting files of the same name. It has a two-column table of
exported name and source file (the exported name is editable), a
project-directory field, a project-name field and an option to open
the exported project. The dialog the second, third and fourth sets
recorded is a different one, a **save-project** dialog: its header
asks which modified included files to save, and it has a save /
file-name table and a single project-path field. The second, third
and fourth sets' notes record that save-project dialog for O-11,
O-12, O-18 and O-18b, and those writes, like O-14's in the same
session as O-11, put only the project file in the destination. The first
session recorded the export dialog, and its export copied and
flattened the trees, the same behaviour as this set.

So O-18c is **answered in substance**. Copying is what the export
command does, by design. Writing only the project file into the
destination, with includes repointed destination-relative, is what
saving the project to a new path does. Clean trees are copied: (l)
and (m) were exported straight after opening, with nothing edited.
The include form does not stop the copy either: the first session's
O-4 project, with four include forms, was loaded and exported with
no edit recorded and had all four trees copied. No export-dialog
export was taken after an edit. (Through the
save-project dialog, a dirty tree is additionally saved in place at
its source, as O-11 and O-18 recorded.) What stays
open is only which project-row icon opens which dialog. The
sessions' notes disagree: the second to fourth sets record the
save-project dialog from the icon they call the floppy, and the
first session records the export dialog from the icon it calls the
floppy, at a different position. This session's note does not
record which icon opened the dialog that was used. One labelled
click per icon settles it.

**Evidence:**
- [`out-o17e/proj.btproj`](../fixtures/groot2/o-answers-5/out-o17e/proj.btproj)
  `d5d3c389…`
- [`out-o17e/tree.xml`](../fixtures/groot2/o-answers-5/out-o17e/tree.xml)
  `1ea21b35…` — the 2-attribute `WithDefaults` model tag wraps
  one-attribute-per-line; the node itself is written bare
  (`<WithDefaults/>`).

## O-17 (f) — model selection for explicit form and subtree
models — **ESTABLISHED**

**Question:** which models land in the saved tree's model block for
the explicit `<Action ID="…"/>` form and for declared `SubTree`
models?

**Answer:** the explicit form is **normalized on write** —
`<Action ID="UsedModel"/>` becomes **`<UsedModel p=""/>`**
(element name becomes the model's `ID`; the every-declared-port rule
applies even though the source set no ports — the port `p` is
written empty, consistent with (a)). The declared
`<SubTree ID="Sub"/>` model row **does not land** in the saved
tree's block — only the model actually **used** by an element-name
match. `second.xml`'s block is **empty** (its single node
`AlwaysSuccess` uses no declared model). Both routes (per-file save
and export) agree byte-for-byte on the tree copies.

**Evidence:**
- [`out-o17f-tree/tree.xml`](../fixtures/groot2/o-answers-5/out-o17f-tree/tree.xml)
  `2778cdc4…`
- [`out-o17f-tree/second.xml`](../fixtures/groot2/o-answers-5/out-o17f-tree/second.xml)
  `eb6f4877…`
- [`out-o17f/proj.btproj`](../fixtures/groot2/o-answers-5/out-o17f/proj.btproj)
  `49130936…` — 4-space-indent, single-line model block, `UsedModel`
  only

## O-17 (g) — one long attribute value — **ESTABLISHED**

**Question:** does a single long attribute value alone force
wrapping?

**Answer:** **no.** A tag with exactly **one** attribute stays on
one line, whatever the value length (the `Script` tag here is ~143
chars on a single line). Rule 7 confirmed.

**Evidence:**
- [`out-o17g/tree.xml`](../fixtures/groot2/o-answers-5/out-o17g/tree.xml)
  `f5462b0e…`

## O-17 (h) — V3-mode importer defaults and built-in set —
**ESTABLISHED**

**Question:** what does the V3-mode model importer create for
undeclared node types, with how many ports, and which node types
does v3 mode treat as built-in?

**Answer:**

- **Load refusal:** the original input is **refused** in v3 mode:
  the error names line 9 and says a `<Decorator>` element must carry
  an `ID` attribute (paraphrased). A `<Decorator>` without `ID`
  cannot load.
- **Importer defaults** (recorded for `Alpha` with two source
  attributes, `Beta` with one, `Gamma` with zero): each becomes an
  `<Action ID="…" editable="true">` model, ports are **untyped
  input ports** in **source order**, all of them carried over.
  `Gamma` (zero attributes) becomes a **self-closing** empty model.
  `Decorator` (a decorator node with a child) — when the load is
  corrected to load — its Model Importer offer defaults the **Type
  to Decorator** (not Action) with **empty ports**.
- **Built-in set in v3:** `Sequence`, `SetBlackboard`, `SubTree`,
  `AlwaysFailure`, `AlwaysSuccess`, `ScriptCondition`, and the
  Control kind (`Fallback`, `IfThenElse`, `Parallel`,
  `ReactiveFallback`, `ReactiveSequence`, `Sequence`,
  `SequenceStar`, `Switch2`, …) — **no `Sleep`, no `Script`** under
  `Action`. The v3 built-in set differs from v4's.

**Written model block** (per-file save + export of the corrected
input, `Alpha`/`Beta`/`Gamma`):

```
<Action ID="Alpha" editable="true">
    <input_port name="a"/>
    <input_port name="b"/>
</Action>
<Action ID="Beta" editable="true">
    <input_port name="x"/>
</Action>
<Action ID="Gamma" editable="true"/>
```

The root tag in v3 saves does **not** gain a `BTCPP_version`
stamp (it stays `<root BTCPP_format="3">`). The `Alpha` node's two
source-set attributes wrap one-per-line (v4-style wrapping is not
version-gated).

**Evidence:**
- [`out-o17h/tree.xml`](../fixtures/groot2/o-answers-5/out-o17h/tree.xml)
  `8507f143…`
- [`out-o17h/proj.btproj`](../fixtures/groot2/o-answers-5/out-o17h/proj.btproj)
  `c7434e07…`
- Corrected inputs: [`out-o17h-work/`](../fixtures/groot2/o-answers-5/out-o17h-work/)
  (`<Decorator>` → `<Decorator ID="X">`, `tree.xml` `66d20021…`),
  [`out-o17h-work2/`](../fixtures/groot2/o-answers-5/out-o17h-work2/)
  (Decorator node removed, `tree.xml` `a74c234a…`)

## O-17 (i) — declared model agreeing with a built-in —
**ESTABLISHED**

**Question:** what happens at open and at save when a declared
model's `ID` and ports exactly match a built-in?

**Answer:** **at open** the reference shows a dialog saying the
model `Sleep` is a built-in and cannot be overridden (paraphrased);
after OK
the project **still loads**, but the declaration is **dropped**
(the Models panel shows `Sleep` as a plain built-in, no pencil
icon). **At save** neither a declared `Sleep` row nor any other
trace of the declaration appears: the written model block is empty.
The built-in keeps serving the tree.

**Evidence:**
- [`out-o17i/tree.xml`](../fixtures/groot2/o-answers-5/out-o17i/tree.xml)
  `4e55cfbf…` — `<Sleep msec="1000"/>` unchanged; empty
  `<TreeNodesModel/>`
- [`out-o17i-export/proj.btproj`](../fixtures/groot2/o-answers-5/out-o17i-export/proj.btproj)
  `901757be…` — exported model block also empty

## O-17 (j) — out-of-order ports and `name` in the source —
**ESTABLISHED**

**Question:** when the source sets a node's `name` and ports in an
order that differs from the model's declaration order, does the
writer reorder?

**Answer:** **yes, it reorders.** `name` is written **first**, then
the ports in the model's **declaration order** — not source order.
The 3-attribute tag wraps one-attribute-per-line:

```
<PQ name="n"
    p="1"
    q="2"/>
```

**Evidence:**
- [`out-o17j/tree.xml`](../fixtures/groot2/o-answers-5/out-o17j/tree.xml)
  `accba5cf…`

## O-17 (k) — attribute not a port of a declared model —
**ESTABLISHED**

**Question:** does the reference refuse a non-port attribute on a
declared model's node, like the writer under test?

**Answer:** **yes, it refuses at load**: the dialog says node
`OnlyP` has an attribute `extra` in the XML that matches none of the
model's ports (paraphrased), and the load **aborts**. A non-port attribute therefore
**can never be written**; `extra` never gains a port row anywhere.
The minimally corrected copy (with `extra="x"` stripped) loads
clean and writes `<OnlyP p="1"/>` with the model block holding
`input_port name="p"` only.

**Evidence:**
- [`out-o17k/tree.xml`](../fixtures/groot2/o-answers-5/out-o17k/tree.xml)
  `67447b96…`
- [`out-o17k-export/proj.btproj`](../fixtures/groot2/o-answers-5/out-o17k-export/proj.btproj)
  `58f1ed1e…`
- [`out-o17k-work/`](../fixtures/groot2/o-answers-5/out-o17k-work/)
  — corrected input (`tree.xml` `7f962d9a…`)

## O-17 (l) — model-block sort key for case-differing IDs —
**NARROWED**

**Question:** what order does the written model block use for four
IDs that differ only in case — source declaration order, byte sort,
or case-insensitive sort?

**Answer:** **consistent with byte order; not separated from a
case-insensitive sort with a byte-order tie-break.** The four IDs
byte-wise are `ABC` (`41 42 43`), `Abc` (`41 62 63`), `aBc`
(`61 42 63`), `abc` (`61 62 63`), and the written block is in
exactly that order. That refutes source declaration order
(`abc`, `Abc`, `ABC`, `aBc`) and a case-insensitive **stable** sort,
which would keep that source order. But all four IDs fold to the
same key, so a case-insensitive sort that breaks ties by bytes gives
the same block. An input with models `a` and `B` would separate the
two (byte order puts `B` first). The tree's `Sequence` node
order (the source order) is untouched — only the **model block** is
sorted.

**Evidence:**
- [`out-o17l/proj.btproj`](../fixtures/groot2/o-answers-5/out-o17l/proj.btproj)
  `06f100ae…` — four `<Action ID="…"/>` rows in byte order
- [`out-o17l/tree.xml`](../fixtures/groot2/o-answers-5/out-o17l/tree.xml)
  `cd05e2d8…` — tree copy's block in the same order

## O-17 (m) — `output_port` and `inout_port` rows —
**ESTABLISHED**

**Question:** how are the `output_port` and `inout_port` rows
serialized in the model block — same layout as `input_port`, or
with extra attributes or different ordering?

**Answer:** **exactly like `input_port` rows** — element name +
`name` attribute, untyped, in declaration order, no extra
attributes, no reordering. The node tag keeps all three source-set
attributes **in model declaration order**, 3-attribute tag wraps
one-attribute-per-line. The model declares the ports as input,
output, inout, so declaration order and grouping by port kind
coincide here; this input does not separate them.

**Evidence:**
- [`out-o17m/proj.btproj`](../fixtures/groot2/o-answers-5/out-o17m/proj.btproj)
  `4e8ffc7d…` — `<input_port name="inn"/>`, `<output_port
  name="out"/>`, `<inout_port name="mid"/>`
- [`out-o17m/tree.xml`](../fixtures/groot2/o-answers-5/out-o17m/tree.xml)
  `6379affd…`

---

## What this closes and what stays open

- **Closes O-17 (a)–(k) and (m)**: the declared-port rule (with
  the default-port exception in (e)), the wrapping rule, the
  model-block content rules, the v3 importer defaults and built-in
  set, the refusal cases, and the attribute-reordering behavior are
  **ESTABLISHED** with file-and-hash evidence. (l), the model-block
  sort key, is **NARROWED** (see above).
- **O-18c, answered in substance:** the export dialog copies the
  included files beside the new project file, by design; the
  save-project dialog used in the second to fourth sets writes only
  the project file into the destination. This also accounts for the first session's
  copy-and-flatten, which went through the export dialog, and it
  refutes the fourth set's all-trees-dirty hypothesis, since (l) and
  (m) were clean. Still open: which project-row icon opens which
  dialog (see (e)).
- **Still open from the spec:** O-3 (V3 `TreeNodesModel` rule,
  deferred); O-7 (reconnect back-off, non-blocking).
- **Forward note:** the explicit `<Action ID=…>` line in (b), naming
  an **undeclared** model and also carrying `name`, is a
  **load-time** refusal (which of the two causes it was not
  separated): the reference
  reads the element name as an undeclared node type and its importer
  offer loops. Naming a **declared** model (f), the explicit form
  loads and is written in the element-name form.
