# MANIFEST — o-answers-5 (O-17, the thirteen writer edge cases)

Publication date: 2026-12-03 (rig session 2026-12-03, published the same
day). Every hash re-derived with `sha256sum` at publication.

**Provenance:** every input file self-authored BT.CPP v4-dialect (the
`in-o17h-v3` input is v3), mirroring the established corpus conventions
(PROTOCOL-2/3/4): corrected-tree form, 2-space indent, double quotes, LF,
single trailing newline. All custom models go in `TreeNodesModel`. No
vendor-authored content. Four `out-o17*-work*` directories are minimally
corrected copies — the original input, with the minimum change needed to
load — published so the corrected inputs to the per-file saves are
reproducible. `out-o17e-accidental/` holds the quarantine of three
pre-filled-destination exports written during the (e) session; the
published `out-o17e/` is the intended export of `in-o17e-port-defaults`
to the intended destination, byte-identical to the quarantine (the
pre-fill hazard is the rig-mechanics lesson, the written bytes are the
measurement).

| path | bytes | sha256 |
|---|---:|---|
| `in-o17a-builtin-ports/proj.btproj` | 150 | `27debe3210e0edab9c547c2404c258151911ebc4a4004269247a3fea7c597779` |
| `in-o17a-builtin-ports/tree.xml` | 495 | `158f63e990fa81d5b5de725f2efc31465bcde2bba3cee166503cfc7d26150b22` |
| `in-o17a-builtin-ports/tree2.xml` | 337 | `ddad03fed00725a1d47d531893d52546896e068c46ce28860a933d603e7da92b` |
| `in-o17b-explicit/proj.btproj` | 120 | `e995e58be420eefd2d7e22f45c1d7449f9d5a341c3fd40360caeeae44f4a4514` |
| `in-o17b-explicit/tree.xml` | 423 | `d60a6371984aba50fe3d945b0ac1556f4b1a881542a50df0013956be7d712767` |
| `in-o17c-root-attrs/proj.btproj` | 120 | `03cbeee10ebb3d3042569f6713fbb0aa810c454a3842e30a82719a1d0e56736e` |
| `in-o17c-root-attrs/tree.xml` | 175 | `23fb79a2c42ac896f13ffa05ba5be6e5ad21de3c6033ee7808b19ec0b5977d20` |
| `in-o17d-tree-include/other.xml` | 138 | `d465b2ab3e977414b8d0b291e469489f2fef3f4c6185698cfaa90a8c24b4dede` |
| `in-o17d-tree-include/tree.xml` | 167 | `2d4e0391e6c98f661cad4203b232a4d920cc146789fa0887b6daf72e5fb4010a` |
| `in-o17e-port-defaults/proj.btproj` | 332 | `235bd6b4807d625e3141de58440eee920762c032559bc53d2d5a2afe92c98f71` |
| `in-o17e-port-defaults/tree.xml` | 169 | `ccda83efff22de63aeff2f1c1a4363eb0efac75cbfb2d00ddb5089e0d61b56f5` |
| `in-o17f-model-selection/proj.btproj` | 301 | `b8e804b26a83a214385bf0c0d2f7e72b4e2c604424276b435b6a4632a06f83ab` |
| `in-o17f-model-selection/second.xml` | 138 | `0c35172a179d5e39d6a9d32f620a8f0729d236a55e087bc5ec545e56b04d3fb2` |
| `in-o17f-model-selection/tree.xml` | 270 | `e9bc02f227ba956e473f01bd4ce96282e6f18d8d6a76e4223523a5732e3d4a68` |
| `in-o17g-long-attr/proj.btproj` | 120 | `7c794ebe5124760cf575e8b80d8e1e787835bae2239e447e917bf16465673c93` |
| `in-o17g-long-attr/tree.xml` | 291 | `036856c0314c11ddb90d933de160df101b37ddcffad269d5ea6bd9a4749a264e` |
| `in-o17h-v3/proj.btproj` | 120 | `ad4ce8756569ba8d74071fe0ca74aa0be945cf787a73f62bca94b1e51c92e87f` |
| `in-o17h-v3/tree.xml` | 294 | `6df72511b153df43f7856f35f9a3345bb9cbdcc410589939cf0b300aa6e6fc8c` |
| `in-o17i-builtin-model/proj.btproj` | 245 | `328189f138fb817743b1cc5506db5bd4b7438d9c3756678d5b7bcfa01c00f1a1` |
| `in-o17i-builtin-model/tree.xml` | 174 | `d94bbb452166bb70d60031ba9af6a64a80ea4b2b35dc27b23c1bb5386f2f0467` |
| `in-o17j-attr-order/proj.btproj` | 268 | `987c49e18266a2dcaed72c231b79d2c96ccb8636b78b67fd756d25b0d1a2b769` |
| `in-o17j-attr-order/tree.xml` | 180 | `f09f8513e8525538b8e026dffd97c84e353936487f002aaa48df31825c4d58a7` |
| `in-o17k-extra-attr/proj.btproj` | 242 | `4cdcabbd037cde6cf58117f12c0b604fd748a835cdedfd3545d723b8a5fe3ad6` |
| `in-o17k-extra-attr/tree.xml` | 178 | `11e4a4edcca5fbecc2d66d581fd5ec27f28359752b874e38db14260fd868fe7c` |
| `in-o17l-case-sort/proj.btproj` | 315 | `03ac65bdf18f6d071973e979dc6b9f5580dae54e2864cba672b3a7f8e48face6` |
| `in-o17l-case-sort/tree.xml` | 199 | `edc404557252f63628d16e101347b04eef44d698b8c9c95cd17bbc53b7980b70` |
| `in-o17m-port-kinds/proj.btproj` | 309 | `b7891fbd02115280644b68b5b7fccd335f43599bbc280190223d286d7c614268` |
| `in-o17m-port-kinds/tree.xml` | 188 | `56e3037beb37e5baa9dcc9a691a327485408f91f344d97eee5376c540058e103` |
| `out-o17a/tree.xml` | 613 | `8f6dfedbbd84e47734741438943914885f42bf6d6f68c5bfacacfa4681ae878f` |
| `out-o17a/tree2.xml` | 478 | `f1f97392c87958aa726421c92afa7603b795fdf51255e3e7d0daefefae3ffae7` |
| `out-o17b/tree.xml` | 535 | `e33b3781cbacef8bfc4b8f2b34f17ef7ec397157405960afe4926ad4ae378b53` |
| `out-o17b-work/proj.btproj` | 120 | `e995e58be420eefd2d7e22f45c1d7449f9d5a341c3fd40360caeeae44f4a4514` |
| `out-o17b-work/tree.xml` | 391 | `d2f5e2b9703ef3cfd1fb5efd61aa52f6ef98dce3952819c292967092156221dc` |
| `out-o17c/tree.xml` | 274 | `ccaa41ddd142b979c703c8cad13926dffeb43c2d17fbaa82ebf603e38011965f` |
| `out-o17d/tree.xml` | 271 | `0db686ffd5db7c581791b2462689008852f7bb42edc3b54d8458ad1d895e0357` |
| `out-o17d/other.xml` | 241 | `91e210d378a2e9c32f3eca58ab2ffcc05b3e06b0a57c551bdcb24146cb3da356` |
| `out-o17e/proj.btproj` | 361 | `d5d3c3897ca1d45aba597b9ef642351fb449d480c05fef99ca87aeb76ec98125` |
| `out-o17e/tree.xml` | 426 | `1ea21b359b6d302f002635aae90ca68fa6bfaeab79480fdeb32559dac5c1389e` |
| `out-o17e-accidental/proj.btproj` | 361 | `d5d3c3897ca1d45aba597b9ef642351fb449d480c05fef99ca87aeb76ec98125` |
| `out-o17e-accidental/tree.xml` | 426 | `1ea21b359b6d302f002635aae90ca68fa6bfaeab79480fdeb32559dac5c1389e` |
| `out-o17f-tree/tree.xml` | 484 | `2778cdc4a66af122afaaad1646416a4d0acb23f5e7a3ef435ab160ac80cb4fad` |
| `out-o17f-tree/second.xml` | 241 | `eb6f48777fa369e85e9b886582dbf08cf478cf7a4a2aba0e9248bdcb81b4e088` |
| `out-o17f/proj.btproj` | 376 | `49130936561b292a1fea988b87f33f5b8cebd1d16a80204c994029c1a2021c29` |
| `out-o17f/tree.xml` | 484 | `2778cdc4a66af122afaaad1646416a4d0acb23f5e7a3ef435ab160ac80cb4fad` |
| `out-o17f/second.xml` | 241 | `eb6f48777fa369e85e9b886582dbf08cf478cf7a4a2aba0e9248bdcb81b4e088` |
| `out-o17g/tree.xml` | 394 | `f5462b0e93968e8432755d46a24ba0342d982044311f9631616090429ab74907` |
| `out-o17h/proj.btproj` | 494 | `c7434e0789039a2774e154492383923cc5e721c4aca428011b18656be277f285` |
| `out-o17h/tree.xml` | 611 | `8507f143abebb42c235a04168b6397a525d3ee5345578e56161adf7d8bf908c4` |
| `out-o17h-work/proj.btproj` | 120 | `ad4ce8756569ba8d74071fe0ca74aa0be945cf787a73f62bca94b1e51c92e87f` |
| `out-o17h-work/tree.xml` | 301 | `66d20021d9aea78d20fcbdfac3bcecca20e3c947a4b6b895019fd5d9224f32fc` |
| `out-o17h-work2/proj.btproj` | 120 | `ad4ce8756569ba8d74071fe0ca74aa0be945cf787a73f62bca94b1e51c92e87f` |
| `out-o17h-work2/tree.xml` | 232 | `a74c234aabeb7218af30b5e065b73b712af5d16fa6ef1956d34fd4e7a4719134` |
| `out-o17i/tree.xml` | 277 | `4e55cfbff7d738bb9982c3a7326ebae9f349c6dcc4244c4390cd0acce319cb9b` |
| `out-o17i-export/proj.btproj` | 221 | `901757bed3da353a7919e0ba329dc00c928ef68cd3b1e17d876beac5b942c161` |
| `out-o17i-export/tree.xml` | 277 | `4e55cfbff7d738bb9982c3a7326ebae9f349c6dcc4244c4390cd0acce319cb9b` |
| `out-o17j/tree.xml` | 443 | `accba5cfb874744ca94706b49248a5ee2ea6eb0deaba55cf034fb68d24da02ef` |
| `out-o17k/tree.xml` | 385 | `67447b96c164e39a03afefd9346e9b020db631370791e66c0bded58ce960d85e` |
| `out-o17k-export/proj.btproj` | 339 | `58f1ed1ecd24163d8125eef5eabd9816d0fb51578a5fc2ea7e5be318601605bc` |
| `out-o17k-export/tree.xml` | 385 | `67447b96c164e39a03afefd9346e9b020db631370791e66c0bded58ce960d85e` |
| `out-o17k-work/proj.btproj` | 242 | `4cdcabbd037cde6cf58117f12c0b604fd748a835cdedfd3545d723b8a5fe3ad6` |
| `out-o17k-work/tree.xml` | 168 | `7f962d9af494fb636cc90d8aed55e523eafea79d3c6a060b9f4e724707bd33eb` |
| `out-o17l/proj.btproj` | 414 | `06f100ae857c614ed4f68ebf91be301b57dff6af4318d1b9f8f6d365a988f662` |
| `out-o17l/tree.xml` | 525 | `cd05e2d8ae4d589b6f8dcea290b08878c5bf713f167714fb34464fda5c21f700` |
| `out-o17m/proj.btproj` | 418 | `4e8ffc7d34d7e6fdb40e7060679af16ad9275fdedc86a5ead09170349915e8e7` |
| `out-o17m/tree.xml` | 502 | `6379affde1f33b1b82f5f36d5cb9d698f567ad8bb8729c709cd8ce07cb5c31ff` |

**Corrected copies.** The four `out-o17*-work*` directories each hold
the input with exactly the minimum change needed to load: `out-o17b-work`
deletes the explicit `<Action ID="X" name="n"/>` line; `out-o17h-work`
changes `<Decorator>` to `<Decorator ID="X">`; `out-o17h-work2` removes
the Decorator node entirely; `out-o17k-work` strips the non-port
attribute `extra="x"` from the `OnlyP` node. The inputs are
unchanged.

**Quarantine.** `out-o17e-accidental/` holds three pre-filled-destination
exports written during the (e) session before the correct
Browse-to-destination route was exercised. Its two files are
byte-identical to `out-o17e/` — the same exported project, only the
destination differed.

**Duplicate file groups** (byte-identical across multiple paths, so
a single published hash covers each group):

- `out-o17e/proj.btproj` ≡ `out-o17e-accidental/proj.btproj`
  (361 B, `d5d3c389…`), `out-o17e/tree.xml` ≡
  `out-o17e-accidental/tree.xml` (426 B, `1ea21b35…`)
- `out-o17f-tree/tree.xml` ≡ `out-o17f/tree.xml` (484 B,
  `2778cdc4…`), `out-o17f-tree/second.xml` ≡ `out-o17f/second.xml`
  (241 B, `eb6f4877…`)
- `out-o17i/tree.xml` ≡ `out-o17i-export/tree.xml` (277 B,
  `4e55cfbf…`)
- `out-o17k/tree.xml` ≡ `out-o17k-export/tree.xml` (385 B,
  `67447b96…`)

**Every exported project carries the same two files** — a `proj.btproj`
(project file) and the exported tree copies — so the project's own model
block and the tree's own (used-models) block are both on disk. This
set used the reference's export dialog, which copies the included
files; the third and fourth sets' writes went through its
save-project dialog and wrote the project file only (O-18c in the
dossier).
