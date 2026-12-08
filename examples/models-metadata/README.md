# models-metadata example: the route's own facts, read from the listing

A self-contained example for the [models-metadata](https://github.com/0xCopy/models-metadata)
contract, generated from its Arazzo workflows. A listing item may carry `describedby` (OCI
descriptors); the first `application/json` descriptor's inline `data` is the facts document
for that model (context window, output cap, modalities, limits).

## Integration point in Codex

Where the catalog `context_window` is read (`codex-rs/protocol/src/openai_models.rs`,
models-manager): facts `limit.context` would feed the same field, under the user's
`model_context_window` config override and over the bundled catalog (contract precedence C4 in
[integrations/CONTRACT.md](https://github.com/0xCopy/models-metadata/blob/per-provider-capture/integrations/CONTRACT.md)).

## Generated from Arazzo

`effective.json` is generated, not hand-written: `scripts/resolve.py` in the spec repo resolves
the `codex_on_chatgpt_plan` workflow of `arazzo/openai/arazzo.json` statically (facts documents
only, no network) into the merged model/provider/account layers a client adapter reads first.
Regenerate it upstream whenever the workflow or facts change; the descriptor digests in
`server-listing.json` pin the exact facts bytes the same way.

    jq '.effective.limit' effective.json
    # {"context": 500000, "input": 922000, "output": 128000, ...}

Any failure upstream (no descriptor, bad digest) is a warning and the client behaves exactly
as it does today (contract C5).

Files: `server-listing.json` + `server-facts.json` (host side, contract H1-H4),
`effective.json` (Arazzo-generated client input), `grammar.v0.paths.tsv` (the v0 grammar).
Spec: https://github.com/0xCopy/models-metadata
