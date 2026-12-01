---
name: rustdocs
description: >
  Use the rustdocs MCP server (crates.io + docs.rs rustdoc JSON) for any
  question about published Rust crates: latest versions, item signatures,
  methods, trait impls, module contents, dependencies, and source files.
  Use when the user asks "what is the latest version of X", "how do I use X",
  "what methods does X have", "does X implement Send", "show me the source
  of X", or runs /rustdocs.
argument-hint: "[crate] [path] [version]"
when-to-use: rust docs, crate docs, latest version of crate, what methods does X have, how do i use X, does X implement, crate source, rustdocs, /rustdocs, axum, serde, tokio
user-invocable: true
---

# Rustdocs — Rust Crate Documentation

Reaches published Rust crate data through the rustdocs-mcp binary at
/data/rustdocs-mcp-rs/bin/rustdocs-mcp: crates.io for search, metadata,
versions and dependencies; docs.rs rustdoc JSON for items, signatures,
methods, trait impls and module contents; static.crates.io for raw source.
Every MCP tool also runs as a one-shot subcommand that prints the same JSON,
so the CLI is the default route and MCP stdio over the same binary is the
transport for MCP clients.

## Commands

```console
/data/rustdocs-mcp-rs/bin/rustdocs-mcp --help
/data/rustdocs-mcp-rs/bin/rustdocs-mcp search-crates 'json parser' --limit 5
/data/rustdocs-mcp-rs/bin/rustdocs-mcp crate-metadata serde
/data/rustdocs-mcp-rs/bin/rustdocs-mcp list-versions serde
/data/rustdocs-mcp-rs/bin/rustdocs-mcp resolve-version tokio 1.0
/data/rustdocs-mcp-rs/bin/rustdocs-mcp dependencies serde_json --version 1.0.140
/data/rustdocs-mcp-rs/bin/rustdocs-mcp get-item axum axum::Router
/data/rustdocs-mcp-rs/bin/rustdocs-mcp list-module axum axum::routing
/data/rustdocs-mcp-rs/bin/rustdocs-mcp list-methods serde_json Value
/data/rustdocs-mcp-rs/bin/rustdocs-mcp list-impls serde_json Value
/data/rustdocs-mcp-rs/bin/rustdocs-mcp search-items serde 'Serialize'
/data/rustdocs-mcp-rs/bin/rustdocs-mcp get-source serde src/lib.rs
mcp-call rustdocs --list
mcp-call rustdocs --describe rustdocs_get_item
mcp-call rustdocs rustdocs_resolve_version '{"krate":"tokio","req":"1.0"}'
```

Add /data/rustdocs-mcp-rs/bin to PATH to drop the absolute prefix. With no
subcommand the binary speaks MCP over stdio and is the registered server
command; it never serves a tool call from the terminal in that mode.

## Subcommands

Each subcommand is one tool handler. `--version` takes a concrete version such
as 1.0.140 and 404s when that version has no rustdoc JSON. Omit `--version`
for the latest non-yanked release. A range such as 1.0 or ^1 is not resolved
locally: it is passed to docs.rs, which 302-redirects the range to the newest
matching build, so the version echoed in the payload is the request string,
not the version that answered. Run resolve-version first and pass its output
when the answer must name a specific version.

| Subcommand | Arguments | Returns |
| --- | --- | --- |
| search-crates | QUERY, --limit (default 10, capped 25) | crates.io hits: name, max_version, downloads, links |
| crate-metadata | NAME | latest version, downloads, description, keywords, categories, dates |
| list-versions | NAME | every version, newest first, with yanked, downloads, created_at, rust_version |
| resolve-version | KRATE, REQ (default *) | concrete non-yanked version for a semver requirement |
| dependencies | KRATE, --version | crate_id, req, optional, default_features, features, kind, target |
| get-item | KRATE, PATH, --version | resolved_path, kind, signature, docs, span, module_items |
| list-module | KRATE, MODULE, --version | items with name, kind, path, doc snippet |
| list-methods | KRATE, TYPE_NAME, --version | inherent methods with signature and doc snippet |
| list-impls | KRATE, TYPE_NAME, --version | trait, generics, negative, synthetic, provided_methods |
| search-items | KRATE, QUERY, --version, --limit (default 30, capped 100) | matches with name, kind, path, doc snippet |
| get-source | KRATE, PATH, --version | source text, truncated flag at 20000 chars |

The matching MCP tools are rustdocs_<subcommand with underscores>, for
example rustdocs_get_item.

## Procedure

1. Choose the route. Run the subcommand for every lookup; it needs no
   handshake and no session.
2. Run mcp-call only when an MCP client needs the call framed as MCP. It
   starts the same binary from the config.toml command and is not a rescue
   for a missing binary: both routes fail together.
3. Pin the version. Omit --version for the newest release. For a requirement
   such as 1.0, ^1.5 or >=1, <2, run resolve-version first and pass the
   returned version string to the other subcommands.
4. Orient on an unfamiliar crate. Run crate-metadata for links and the latest
   version, then get-item on the crate root (get-item serde serde) or a known
   path.
5. Drill in. Run list-module for a module's contents, list-methods and
   list-impls for a type, search-items to find a name inside a crate,
   get-source for the implementation, dependencies for the dependency tree.
6. Parse the JSON. A tool-level failure still exits 0 and prints an object
   with an error field, so read that field before trusting exit status; clap
   usage errors exit 2 with a message on stderr. Pipe to jq for field
   selection.
7. Report the version that answered. Payloads carry the version used, but a
   range passed to --version is echoed unchanged while docs.rs answers for the
   newest match. Cite the version only when it came from resolve-version or
   was passed as a concrete MAJOR.MINOR.PATCH.

## Verification

Run the version resolver and confirm a concrete version comes back with exit
0:

```console
/data/rustdocs-mcp-rs/bin/rustdocs-mcp resolve-version tokio 1.0
{"crate":"tokio","requirement":"1.0","version":"1.54.1"}
```

The version number moves with releases; the shape and the exit code do not.
Confirm the binary is the registered server with:

```console
open-grok mcp list --json | jq '.[] | select(.name=="rustdocs")'
```

Expect scope "user", a command path ending in bin/rustdocs-mcp, and enabled
false, which is the required state; do not change it. Confirm the tool
surface without starting a session:

```console
mcp-call rustdocs --list
```

Expect eleven tools, rustdocs_search_crates through rustdocs_get_source.

## Failure Handling

- Exit 127 or "No such file or directory": the binary path is wrong. Check
  ls -la /data/rustdocs-mcp-rs/bin/rustdocs-mcp and rebuild with the rust-build
  skill when it is absent.
- Exit 2 with "unrecognized subcommand" or "missing required argument": a
  usage error. Read the same subcommand with --help and resend.
- Exit 2 with "tool not found" from mcp-call: wrong MCP tool name. Take the
  exact name from mcp-call rustdocs --list.
- "MCP server 'rustdocs' not found" from open-grok mcp doctor: doctor reports
  this for every configured server on this machine and exits 1, so it is not
  evidence of a missing registration. Read the registration from
  open-grok mcp list --json instead.
- HTTP 404 from https://crates.io/api/v1/crates/NAME: the crate name is
  wrong or unpublished. Confirm the spelling with search-crates.
- docs.rs returned HTTP 404 for .../json.zst: that version has no rustdoc
  JSON. Check list-versions for a published version, run resolve-version, or
  use get-source, which reads the crate archive instead.
- cannot parse rustdoc JSON or a format_version mismatch: the docs.rs build
  predates the supported format. Fall back to get-source for that version.
- item not found: the path does not resolve. Run search-items with the last
  path segment, then resend the canonical path.
- ambiguous path: the error carries a candidates array. Rerun get-item with a
  full crate::mod::Name path from the candidates.
- file not found in NAME-VERSION.crate: the path is not in the archive.
  Paths are relative to the crate root, for example src/lib.rs or
  examples/hello.rs.
- invalid semver requirement: resolve-version rejected the string. Use a
  concrete version, *, latest, newest, or a valid cargo requirement.

## Notes That Change Behaviour

- Each subcommand is a fresh process, and the rustdoc cache is a per-process
  map (src/docs_rs.rs, load_rustdoc, keyed krate@version), so every CLI
  invocation downloads the rustdoc JSON again. Measured on this machine for
  serde: about 1.0 s per call, 117 KiB compressed and 3.2 MiB decompressed
  per download; axum 0.8.9: 0.3 s to 0.9 s, 236 KiB compressed and 5.1 MiB
  decompressed. The
  cache serves repeated calls inside one stdio server session and never two
  CLI invocations.
- A path that resolves only by name returns fuzzy_match true alongside the
  canonical resolved_path; cite resolved_path.
- For a crate checked out under /data, read that working tree directly.
  rustdocs answers for published crates only.

## Related Skills

- rust-build: build this project with the shared builder; the release binary
  lands in bin/.
- crates-io: publish, yank, and manage this machine's crates on crates.io.
- repo-docs: repository layout, README template, and badges.
- rust-env: install, update, or verify the Rust toolchain.
- rust-dev-standards: lint, CI, and quality rules when editing Rust code.
