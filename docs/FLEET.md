# The CHCE fleet — who reads what

One page, canonical. Every member's `PROJECT_OVERVIEW.md` states its own boundary;
this is the boundary *between* them. When two members disagree with this page, this
page is wrong and should be corrected in the same commit as the code.

## The eight members

| Member | What it is | Reads | Writes |
|---|---|---|---|
| **HCS** | the source vault — the reference compressors the engines are built from | sources, not files | nothing at run time |
| **ziptastic** | the native engine — one binary, codecs linked in | `.dr` (CHCE magic `CHCE`) | `.dr` |
| **heavenzip** | the orchestrator — chains prebuilt binaries into one pipeline | `.hzpkg` (a manifest and the last tool's output) | `.hzpkg` |
| **kosh** | the workbench — split, squeeze, archive, verify, inspect; CLI and local UI | ZIP, TAR, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.tar.zst`, `.kosh`, and inspection of anything by magic | `.kosh`, `.zip`, `.tar*` |
| **lexora** | the text canonicaliser — canonical text, byte-exact recovery | text | canonical text plus a recovery sidecar |
| **compfactory** | the development workspace | — | — |
| **smlz** | the browser archive tool — no binary, no network, no CDN | ZIP, TAR, TAR.GZ, GZIP, raw and wrapped DEFLATE; detects a dozen more | ZIP, TAR, TAR.GZ, GZIP, DEFLATE |
| **a2z** | the browser front end — convert, compress, minify, unpack, inspect | what its page offers, plus `.dr` through ziptastic's WebAssembly build (vendored, fetched on demand) | the same |

## Who reads what

A format is read by exactly one member, and the others say so out loud.

| Format | Read by | Not by |
|---|---|---|
| ZIP, TAR, TAR.GZ, GZIP, DEFLATE | **smlz** (browser), **kosh** (CLI) | — |
| `.dr` (CHCE) | **ziptastic**; **a2z** in a browser, through ziptastic's WebAssembly build — shipped in ziptastic v1.5.0 and landed in a2z as phase-8 | smlz — it recognises the magic and stops |
| `.hzpkg` | **heavenzip** | everyone else — the format has no magic bytes, so detection is impossible by design |
| `.kosh` | **kosh** | everyone else |
| `.tar.xz`, `.tar.bz2`, `.tar.zst` | **kosh**, with Python's own decoders | smlz — no binary decoders |
| 7z, RAR, CAB, XAR, cpio, LZH, ISO | **kosh** inspects; the upstream tool extracts | smlz |
| bare `.xz`, `.bz2`, `.zst`, `.lz4`, LZMA | the upstream program (`xz`, `bzip2`, `zstd`, `lz4`) | every member |

**ziptastic is not a 7z reader.** It compresses to `.dr` and decompresses `.dr`. A
table that claimed otherwise was published in smlz 1.34.0 and corrected in 1.34.1;
it was written from the fleet's shape instead of from the members' READMEs, which is
the mistake this page exists to prevent.

## The handoff protocol

1. **A member that cannot read a file says what it is, who reads it, and links
   there.** A refusal with no next step is a dead end a reader has to solve alone.
2. **The tool named must be the one that does the job.** smlz's engine test fails
   if a refusal names a plausible sibling rather than a real tool.
3. **Detection is by magic bytes, never by extension.** `.dr` renamed to `.bin`
   still decodes; a `.zip` that is really a gzip stream opens as gzip.
4. **No member claims another's format.** Two tools that both claim the same magic
   are worse than one that defers.

## The browser rule

There are two browser members and they are not the same product:

- **smlz** ships no binary. One page, one engine, the platform's own codec, nothing
  fetched at run time, a 192 KB shell. Its value is that you can read the file you
  are running.
- **a2z** hosts the codec. ziptastic v1.5.0 compiles to `wasm32` and exposes
  `zt_compress` / `zt_decompress`; a2z vendors that build (2.1 MB wasm, 58 KB glue) and
  fetches it only when someone asks to decode a `.dr`, so "makes no network request"
  holds until it is asked, and `available()` answers without touching the network. A
  decoded `.dr` is verified block by block against the engine's own SHA-256s.

Putting a `.wasm` in smlz would mean a binary in a page whose promise is that it is
one readable file, a shell budget that no longer fits, and a second, slower answer
to a question a2z already answers.

## Where each member states its own boundary

| Member | File |
|---|---|
| HCS | `PROJECT_OVERVIEW.md` |
| ziptastic | `PROJECT_OVERVIEW.md` |
| heavenzip | `PROJECT_OVERVIEW.md` |
| kosh | `PROJECT_OVERVIEW.md` |
| lexora | `PROJECT_OVERVIEW.md` |
| smlz | `PROJECT_OVERVIEW.md` |
| a2z | `PROJECT_OVERVIEW.md` |

Last reviewed: 2026-12-18, against smlz 1.34.2, ziptastic 1.5.0 (WebAssembly shipped)
and a2z phase-8 (the module landed).
