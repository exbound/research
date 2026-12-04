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

All thirteen sub-items are **ESTABLISHED**. The findings, in
spec order:

---

## O-17 (a) — built-in port emission — **ESTABLISHED**

**Question:** which ports of a built-in node are written, in what
order, and are unset ones written empty?

**Answer:** the **every-declared-port rule extends to built-ins**.
Unset built-in ports are written **empty** (`msec=""`,
`num_cycles=""`, `num_attempts=""`), refuting the §3.2 rule 6
HYPOTHESIS that built-ins write only source-set ports. `SubTree`
writes `ID` first and nothing else; `_autoremap="true"` (when in the
source) is **preserved byte-for-byte** and is not defaulted to
`true`/dropped; a plain `<SubTree ID="Second"/>` stays a plain line
(nothing added). No built-in in this fixture emits more than one port,
so multi-port ordering for built-ins is not exercised.

The writer also **adds** `BTCPP_version="4.10"` to the root tag (two
attributes → the root tag wraps, one attribute per line) and appends
an empty `<TreeNodesModel/>` block (with its `<!-- Description of
Node Models (used by Groot) -->` comment). The tree **order in a per-file
save is not the source order** — `tree.xml`'s source had `SetPorts`
first, `Second` last; the written file has `Second` first. The
order here is not derivable from a simple source-rotation or
reverse rule; record it as an observation.

**Evidence:**
- [`out-o17a/tree.xml`](../fixtures/groot2/o-answers-5/out-o17a/tree.xml)
  `8f6dfedb…` — 2-attr root wraps; `_autoremap` preserved; tree order
  reversed.
- [`out-o17a/tree2.xml`](../fixtures/groot2/o-answers-5/out-o17a/tree2.xml)
  `f1f97392…` — **the decider**: `<Sleep/>` → `<Sleep msec="">`;
  `<Repeat>` → `<Repeat num_cycles="">`;
  `<RetryUntilSuccessful>` →
  `<RetryUntilSuccessful num_attempts="">`.

## O-17 (b) — explicit `<Action ID=…>` form and reserved
attributes — **ESTABLISHED**

**Question:** how does the reference handle the explicit form and the
reserved (`_`-prefixed) attributes — written, dropped, or refused?

**Answer:**

- **Load:** the reference does **not load** the explicit
  `<Action ID="X" name="n"/>` form. It reads the **element name**
  `Action` as an undeclared node type, offers to create a
  zero-port `ID="Action"` model, and the offer **never converges** —
  accepting spawns an identical offer. Closing the importer aborts
  the whole project load. The project loads only after the
  explicit-`<Action>` line is removed (minimally corrected copy).
- **Write** (per-file save of the corrected copy): the reserved
  attributes are **preserved byte-for-byte** — `_skipIf="true"`,
  `_successIf="true"`, `_onSuccess="x=1"`, `_post="y=2"`. The
  `Sleep` node's declared port `msec="1000"` is written **first**,
  then the reserved attributes in source order (`_onSuccess`,
  `_post`), one per line (three-attribute tag wraps). The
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

- **Load refusal:** the original input is **refused** in v3 mode —
  *"Error at line 9: When using <Decorator>, the attribute [ID] is
  mandatory."* A `<Decorator>` without `ID` cannot load.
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

**Answer:** **at open** the reference refuses with *"The model
'Sleep' is builtin model and can not be overridden."* — after OK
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

**Answer:** **yes, it refuses at load** — *"Node 'OnlyP' contains
port 'extra' in the XML that doesn't match a any of the ports in
the model"* (verbatim, including the double-article typo "a
any") — and the load **aborts**. A non-port attribute therefore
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
**ESTABLISHED**

**Question:** what order does the written model block use for four
IDs that differ only in case — source declaration order, byte sort,
or case-insensitive sort?

**Answer:** **byte order.** The four IDs byte-wise are
`ABC` (`41 42 43`), `Abc` (`41 62 63`), `aBc` (`61 42 63`),
`abc` (`61 62 63`), and the written block is in exactly that
order — refuting both the case-insensitive-stable hypothesis and
the source-declaration-order hypothesis. The tree's `Sequence` node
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
one-attribute-per-line.

**Evidence:**
- [`out-o17m/proj.btproj`](../fixtures/groot2/o-answers-5/out-o17m/proj.btproj)
  `4e8ffc7d…` — `<input_port name="inn"/>`, `<output_port
  name="out"/>`, `<inout_port name="mid"/>`
- [`out-o17m/tree.xml`](../fixtures/groot2/o-answers-5/out-o17m/tree.xml)
  `6379affd…`

---

## What this closes and what stays open

- **Closes O-17 (a)–(m)**: every declared-port rule, the wrapping
  rule, the model-block content/order rules, the v3 importer
  defaults and built-in set, the four refusal cases, and the
  attribute-reordering behavior are all **ESTABLISHED** with
  file-and-hash evidence.
- **Still open from the spec:** O-3 (V3 `TreeNodesModel` rule,
  deferred); O-7 (reconnect back-off, non-blocking); the
  first-session copy-and-flatten trigger (see the fourth set).
- **Forward note:** the explicit-`<Action ID=…>` form (b) is now
  pinned as a **load-time** divergence — the reference reads the
  element name as an undeclared node type and loops. Any
  implementation matching the reference must refuse the same way,
  not merely refuse it at save time.
