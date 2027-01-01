# RFC 0005: Preserve the Original Manifest Path for Batch Metadata Writing

- **Status:** proposed
- **Affects:** `provider-protocol@1`, `media.metadata.write-batch@1`

## Problem

The engine stages input files in its content-addressed store before invoking a provider. The staged path is not necessarily the directory containing the user's original manifest.

A batch metadata provider needs the original manifest path to resolve relative asset paths correctly. For example, a manifest referencing `photos/cover.jpg` may fail during pipeline execution if the provider only receives the staged manifest path.

This can also cause inconsistent behavior between direct provider invocations and normal engine execution.

## Proposal

For `media.metadata.write-batch@1`, the engine preserves the absolute path of the original manifest and passes it as `source_path` alongside the existing staged `path` and `format` fields.

The executor forwards `source_path` only for this capability. The provider uses the directory containing `source_path` to resolve relative asset paths, falling back to the input `path` when `source_path` is unavailable during direct invocation.

The existing staged `path` remains unchanged. Absolute manifest asset paths and paths containing `..` remain permitted. This proposal does not change the existing path policy.

## Compatibility

Existing capabilities retain their current provider inputs. The additional `source_path` field is scoped to `media.metadata.write-batch@1` and is not forwarded to unrelated capabilities.

However, the provider protocol does not currently define this additional input field. Its compatibility with existing provider implementations and validation rules requires confirmation from core maintainers before the change is accepted.

This proposal does not introduce a general provenance field for all providers or require a new protocol version. Any broader protocol change should be considered separately if maintainers identify a need for it.

## Alternatives

- **Remove original-path forwarding:** Avoids changing provider inputs but prevents reliable resolution of relative manifest paths during pipeline execution.
- **Resolve and stage all referenced files in the engine:** Keeps provider inputs unchanged but requires the engine to understand and parse the batch manifest's CSV/JSON format, coupling general pipeline logic to capability-specific behavior.
- **Use the staged manifest directory:** Does not preserve the original manifest directory and may resolve relative paths incorrectly.
- **Add a generic provenance field to every provider input:** Could support other provenance-aware utilities, but expands protocol behavior for all capabilities without an established need. The current proposal keeps the change limited to batch metadata writing.
