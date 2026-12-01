# QA gate report — rustdocs-mcp CLI surface

Date: 2026-12-01
Branch: main
Binary under test: ./bin/rustdocs-mcp (rustdocs-mcp 0.1.1, 8,007,824 bytes, built Dec 1 09:27)
Reference: skills/rustdocs/SKILL.md and the binary's own --help output
Scope: read-only verification. No source files were modified.

Each surface below records the command, the outcome, and the evidence that
supports it. Evidence is quoted from the command output observed in this
session, not from the skill text.

## COMMAND top-level --help

Status: PASS

Evidence: exit 0. The help lists the invocation shape "rustdocs-mcp [COMMAND]",
states "Rust crate documentation: MCP server (no subcommand) or one-shot CLI",
and names exactly eleven operational subcommands plus the clap help command:

    search-crates, crate-metadata, list-versions, resolve-version, dependencies,
    get-item, list-module, list-methods, list-impls, search-items, get-source, help

Options are -h/--help and -V/--version. This matches the skill's Subcommands
table, which documents eleven rows, and its claim that the no-subcommand form
is the MCP server.

## COMMAND search-crates --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp search-crates [OPTIONS] <QUERY>" with
required QUERY and "--limit <LIMIT> [default: 10]". Skill row: QUERY, --limit
(default 10, capped 25). The help supplies the default 10, the skill supplies
the cap 25, and the cap is confirmed in source: src/main.rs:243 reads
`req.limit.unwrap_or(10).min(25)`. Flags, default, and cap agree.

## COMMAND crate-metadata --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp crate-metadata <NAME>" with one required
NAME argument and no options beyond help. Skill row: NAME. Agrees.

## COMMAND list-versions --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp list-versions <NAME>" with one required
NAME argument and no options beyond help. Skill row: NAME. Agrees.

## COMMAND resolve-version --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp resolve-version <KRATE> [REQ]" with REQ
shown as "[default: *]". Skill row: KRATE, REQ (default *). Agrees.

## COMMAND dependencies --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp dependencies <KRATE>" with required KRATE
and "--version <VERSION>" with no default. Skill row: KRATE, --version. Agrees.

## COMMAND get-item --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp get-item <KRATE> <PATH>" with both
arguments required and "--version <VERSION>". Skill row: KRATE, PATH,
--version. Agrees.

## COMMAND list-module --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp list-module <KRATE> <MODULE>" with both
arguments required and "--version <VERSION>". Skill row: KRATE, MODULE,
--version. Agrees.

## COMMAND list-methods --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp list-methods <KRATE> <TYPE_NAME>" with
both arguments required and "--version <VERSION>". Skill row: KRATE, TYPE_NAME,
--version. Agrees.

## COMMAND list-impls --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp list-impls <KRATE> <TYPE_NAME>" with both
arguments required and "--version <VERSION>". Skill row: KRATE, TYPE_NAME,
--version. Agrees.

## COMMAND search-items --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp search-items [OPTIONS] <KRATE> <QUERY>"
with "--version <VERSION>" and "--limit <LIMIT> [default: 30]". Skill row:
KRATE, QUERY, --version, --limit (default 30, capped 100). The help supplies
the default 30, the skill supplies the cap 100, and the cap is confirmed in
source: src/main.rs:394 reads `.unwrap_or(30).min(100)`. Flags, default, and
cap agree.

## COMMAND get-source --help

Status: PASS

Evidence: exit 0. Usage "rustdocs-mcp get-source <KRATE> <PATH>" with both
arguments required and "--version <VERSION>". Skill row: KRATE, PATH,
--version. Agrees.

## COMMAND crate-metadata serde

Status: PASS

Evidence: exit 0, empty stderr, well-formed JSON. Key fields observed:

    "name": "serde"
    "max_version": "1.0.229"
    "newest_version": "1.0.229"
    "downloads": 1817058559
    "description": "A generic serialization/deserialization framework"
    "documentation": "https://docs.rs/serde"
    "repository": "https://github.com/serde-rs/serde"
    "homepage": "https://serde.rs"
    "keywords": ["serialization", "no_std", "serde"]
    "categories": ["no-std", "encoding", "no-std::no-alloc"]
    "created_at": "2014-12-05T20:20:39.487502Z"
    "updated_at": "2026-07-18T23:05:13.266456Z"
    "default_version": "1.0.229"
    "num_versions": 316

The skill's crate-metadata row promises latest version, downloads, description,
keywords, categories, and dates; every promised field is present. This is a
live crates.io call, so the version and download counts move with releases.

## COMMAND resolve-version serde "^1.0"

Status: PASS

Evidence: exit 0, empty stderr, single-line JSON:

    {"crate":"serde","requirement":"^1.0","version":"1.0.229"}

A caret requirement was resolved to a concrete MAJOR.MINOR.PATCH version, as
the skill's Procedure step 3 and its payload field names describe.

## COMMAND no-subcommand stdio mode

Status: PASS

Evidence: `timeout 3 ./bin/rustdocs-mcp < <(sleep 4)` returned exit 124. The
process stayed alive serving the stdin/stdout stream until the 3-second
timeout killed it, instead of printing help or exiting; a process that printed
usage or returned immediately would have produced exit 0 or a clap exit 2.
This is the expected evidence that the bare binary speaks MCP over stdio, as
the skill states.

## Summary

All fifteen surfaces pass. Flags, positional arguments, and defaults in
skills/rustdocs/SKILL.md agree with the binary's own help; the two documented
caps are confirmed in source. The live calls returned well-formed payloads
with exit 0, and the bare binary blocks on stdio as an MCP server.

No source file was modified. This report is the only artifact.

verdict: overall PASS
