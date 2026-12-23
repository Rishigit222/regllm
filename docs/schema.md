# Record schema

`regllm/schema.py` is the single source of truth. Both kinds of row are written
as JSON Lines.

## Provision

| Field | Required | Meaning |
| --- | --- | --- |
| `jurisdiction` | yes | Upper-case code: `US`, `EU`, `UK`, `SG`, ... |
| `regulator` | yes | Issuing body, for example `SEC` |
| `instrument` | yes | Instrument the provision belongs to, for example `17 CFR Part 240` |
| `provision_id` | yes | Citation, for example `17 CFR 240.10b-5`; used as the key everywhere |
| `title` | yes | Heading of the provision |
| `text` / `text_ref` | one of them | Provision text, or a path to it relative to the source file |
| `source_url` | yes | Official source page |
| `source_licence` | yes | Licence or status of the source text |
| `retrieved_at` | no | When the text was fetched (ISO 8601) |
| `position` | no | Redistribution position: `ships`, `fetch-for-user` or `user-files` (default `user-files`); see [legal-positions.md](legal-positions.md) |
| `language` | no | ISO 639-1 code of the text (`en`, `ar`, `pt`, `ja`); `null` if not recorded |
| `translation` | no | `true` if the text translates an authoritative text in another language (English versions of UAE and Saudi laws), `false` if it is the authoritative text, `null` if unknown |

## Record

| Field | Meaning |
| --- | --- |
| `id` | Deterministic id derived from task, citations, prompt and answer |
| `task` | `qa`, `compliance_check`, `scenario`, `definition` or `comparison` |
| `messages` | Chat-format prompt (`system` and `user` turns; the last is `user`) |
| `reference` | Reference answer for training or grading |
| `citations` | Provision ids the record is grounded in (at least one) |
| `provenance` | `provision_id -> sha256:<hex>` of the [provision text](#provision-hashes) after Unicode NFC and whitespace normalization |
| `split` | `train` or `eval`; assigned per provision so eval provisions never appear in train |
| `generator` | `template` or `llm:<model>` |
| `difficulty` | Optional integer 1 to 5 |
| `metadata` | Template name and version, jurisdiction, regulator, source URLs, `position`, and `language` / `translation` when the cited provisions record them |
| `schema_version` | Currently `1` |

## Provision hashes

Both projects collapse each run of whitespace to one space, trim both ends
and hash the UTF-8 bytes with SHA-256. [Lexcore's `text_sha256`](https://github.com/esploro-group/lexcore/blob/73ce1392baf6e1a0320732ffa8ec7b711c1ac7d3/src/lexcore/hashing.py#L45-L58)
stores the bare hexadecimal digest in `sha256`. [RegLLM's `text_hash`](../regllm/schema.py)
applies Unicode NFC normalization before collapsing whitespace and
prefixes the digest with `sha256:`.

For the same provision text already in NFC, add `sha256:` to the Lexcore
pin to get the RegLLM value, or remove that prefix to go back. This applies
to text pins only. Lexcore derives container hashes from their children.

The [Lexcore adapter](../regllm/sources/lexcore.py) provides `lexcore_sha256`
so you can compare the two forms without installing Lexcore:

```pycon
>>> from regllm.schema import text_hash
>>> from regllm.sources.lexcore import lexcore_sha256
>>> pin = lexcore_sha256("  Café   rules  ")
>>> text_hash("Café rules") == "sha256:" + pin
True
>>> decomposed = "Cafe\u0301 rules"
>>> text_hash(decomposed) == text_hash("Café rules")
True
>>> text_hash(decomposed) == "sha256:" + lexcore_sha256(decomposed)
False

```

In the last comparison, Lexcore hashes the separate `e` and combining accent.
RegLLM combines them into `é` first. Changing the prefix cannot reconcile
those digests. The adapter rejects the mismatched pin on import.
