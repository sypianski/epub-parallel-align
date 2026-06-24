# epub-parallel-align

A minimal open specification for bilingual EPUB paragraph alignment.

Lets different tools produce and consume the same sidecar file — so an aligner built in Python can feed a reader built in Lua, a Calibre plugin, or a browser extension, without each reinventing the format.

## The problem

Position-based alignment (line numbers, element indices) breaks when:
- the same book appears in multiple EPUB editions with different markup
- a reader reflowing text changes pagination
- a translator joined or split paragraphs

This spec uses **content hashes** as keys: `MD5(normalize(src_paragraph))`. The hash is stable across editions as long as the prose is the same, and computing it requires no EPUB parsing beyond extracting text.

## Sidecar location

```
<book.epub>.sdr/rosetta-aligned.json
```

The `.sdr/` directory is KOReader's standard per-book metadata folder. Syncing `.sdr/` via Syncthing, rsync, or any file sync tool carries alignment data alongside the book.

For non-KOReader consumers, any agreed-upon location alongside the EPUB works.

## Schema

See [`schema/v1.json`](schema/v1.json) (JSON Schema 2020-12).

Minimal valid example:

```json
{
  "rosetta_align_version": 1,
  "src": { "file": "book-it.epub", "lang": "it" },
  "tgt": { "file": "book-pl.epub", "lang": "pl" },
  "method": "embeddings",
  "generator": "paraligilo 0.2.0",
  "created_at": "2026-06-24T12:00:00Z",
  "stats": { "src_paragraphs": 3214, "matched": 3098, "low_confidence": 51 },
  "by_hash": {
    "a3f1c8...": { "tgt": "Był sobie raz...", "confidence": 0.97 }
  }
}
```

## Normalization algorithm

Both writer and reader **must** compute the hash identically:

1. Apply the quote/invisible-char folding table below.
2. Remove stray inline footnote numbers: `word 3 word` → `word word` (ASCII word boundaries, run twice).
3. Collapse all runs of whitespace (including NBSP U+00A0, tab, newline) to a single ASCII space.
4. Strip leading and trailing whitespace.
5. Lowercase the result.
6. MD5 hex of the resulting UTF-8 bytes.

### Folding table

| Sequence (UTF-8 bytes) | Unicode | Folds to |
|---|---|---|
| `\xC2\xA0` | U+00A0 NBSP | ` ` (space) |
| `\xC2\xAD` | U+00AD soft hyphen | `` (delete) |
| `\xEF\xBB\xBF` | U+FEFF BOM/ZWNBSP | `` |
| `\xE2\x80\x8B` | U+200B zero-width space | `` |
| `\xE2\x80\x8C` | U+200C ZWNJ | `` |
| `\xE2\x80\x8D` | U+200D ZWJ | `` |
| `\xE2\x80\x9E` | U+201E „ | `"` |
| `\xE2\x80\x9D` | U+201D " | `"` |
| `\xE2\x80\x9C` | U+201C " | `"` |
| `\xC2\xAB` | U+00AB « | `"` |
| `\xC2\xBB` | U+00BB » | `"` |
| `\xE2\x80\x9A` | U+201A ‚ | `'` |
| `\xE2\x80\x99` | U+2019 ' | `'` |
| `\xE2\x80\x98` | U+2018 ' | `'` |
| `\xE2\x80\xB9` | U+2039 ‹ | `'` |
| `\xE2\x80\xBA` | U+203A › | `'` |
| `\xE2\x80\x93` | U+2013 – | `-` |
| `\xE2\x80\x94` | U+2014 — | `-` |
| `\xE2\x88\x92` | U+2212 − | `-` |
| `\xE2\x80\xA6` | U+2026 … | `...` |

## Multi-paragraph alignments

When a translator merged two source paragraphs into one, both source hashes map to the same `tgt` string. Readers that detect consecutive identical `tgt` values should render the block only once.

When a translator split one source paragraph into two target paragraphs, the entry stores both joined with `\n\n` in `tgt`.

## Confidence

`confidence` ∈ [0, 1]. Suggested reader threshold: **0.6** — below that, treat the entry as absent and fall back to on-the-fly translation or display the source text. Typical ranges by method:

| Method | Typical range |
|---|---|
| `gale-church` | 0.50 – 0.95 |
| `embeddings`  | 0.70 – 0.99 |
| `llm`         | 0.90 – 1.00 |
| `hybrid`      | 0.85 – 1.00 |
| `manual`      | 1.00 |

## Versioning

`rosetta_align_version` is an integer. This document describes version **1**. Breaking changes (new required fields, changed normalization) increment the version. Additive changes (new optional fields) do not.

## Known implementations

| Tool | Role | Language |
|---|---|---|
| [paraligilo](https://github.com/sypianski/paraligilo) | writer (aligner) | Python |
| [Rosetta](https://github.com/sypianski/koreader-rosetta) (KOReader plugin) | reader | Lua |

Add yours via pull request.

## License

CC0 1.0 — public domain dedication. No attribution required.
