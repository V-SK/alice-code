<p align="center"><strong>Alice Code</strong> is the Alice AI coding agent — a fork of OpenAI's Codex CLI, repointed at Alice's OpenAI-compatible gateway (default <code>https://api.aliceprotocol.org/v1</code>, model <code>alice-lite-4b@contract</code>) — that runs locally on your computer. It is a fork of OpenAI's Codex CLI, so its UX and most of its docs carry over.</p>

> **Heads up: the public hosted Alice gateway is not open yet.** The default
> endpoint (`https://api.aliceprotocol.org/v1`) does not serve public inference
> at this time — there is no free anonymous tier to connect to yet (**Coming
> soon**). Until it launches, point Alice Code at your own Alice endpoint
> (self-hosted or otherwise) via `ALICE_BASE_URL`, or configure a different
> OpenAI-compatible provider — see
> [Pointing at a different gateway or using a key](#pointing-at-a-different-gateway-or-using-a-key).

---

## Quickstart

### Installing and running Alice Code

Alice Code is currently distributed as source. Build it from this repository
with a recent Rust toolchain (pinned to `1.95.0` via `rust-toolchain.toml`):

```shell
# From the repository root
cd codex-rs
cargo build --release --bin alice-code
```

The resulting binary is at `codex-rs/target/release/alice-code`. Add it to your
`PATH` (or symlink it) and run:

```shell
alice-code
```

By default Alice Code points at the Alice gateway at
`https://api.aliceprotocol.org/v1` using the `alice-lite-4b@contract` model.
The public hosted gateway is **not open yet**, so out of the box this endpoint
will not serve requests — set `ALICE_BASE_URL` to your own Alice endpoint, or
configure a different OpenAI-compatible provider (see below).

> Prebuilt release binaries and package-manager installs (npm / Homebrew) are
> not yet published for Alice Code; build from source for now.

### Choosing a model

Alice Code defaults to the lightweight `alice-lite-4b@contract` model. The full
set of available models is discovered at runtime from the gateway's
`GET /v1/models` endpoint, so whatever tiers the gateway currently serves show up
automatically. To see the live list and switch, run the `/model` command inside
the TUI. To pin a default, set it in `~/.alice-code/config.toml`:

```toml
model = "alice-27b"
```

### Pointing at a different gateway or using a key

Override the gateway with the `ALICE_BASE_URL` environment variable, and (if
your tier requires it) supply a bearer token via `ALICE_API_KEY`. To use a
fully different provider such as OpenAI, set `model_provider = "openai"` in
`~/.alice-code/config.toml` and configure that provider's auth as usual.

## Docs

- [**Contributing**](./docs/contributing.md)
- [**Installing & building**](./docs/install.md)
- [**Configuration**](./docs/config.md)

The fork's CLI, configuration, and sandbox behavior are inherited from Codex
CLI; the upstream [Codex documentation](https://developers.openai.com/codex)
remains a useful reference for features Alice Code has not yet re-documented.

This repository is licensed under the [Apache-2.0 License](LICENSE).
