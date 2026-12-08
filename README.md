# deepwiki-rs (Litho)

**deepwiki-rs**, also known as **Litho**, is a Rust command-line tool that reads a source tree and writes
C4-style architecture documentation (Markdown plus Mermaid diagrams) with the help of an LLM. The
`[package]` section of `Cargo.toml` describes it as "a high-performance automatic generation engine for C4
architecture documentation" that analyzes project structures, identifies core components, parses dependency
relationships and calls an LLM to produce the documentation. `src/cli.rs` names the binary `Litho (deepwiki-rs)`.

This repository is a fork of <https://github.com/sopaco/deepwiki-rs> (the `repository` field in `Cargo.toml`
and the MIT `LICENSE`, copyright Sopaco, still point upstream). On top of upstream `main` it carries one
owner feature: the `semantic-docs` and `semantic-docs-replay` subcommands in `src/semantic.rs`, which compile
Rustdoc JSON into deterministic RDF with a replayable receipt. Upstream has since moved its own focus to
[Terrain](https://github.com/sopaco/terrain); the upstream README positions Litho as "the fast, focused C4
doc generator".

## What it does

- Scans a project and extracts structure, dependencies and existing comments per language
  (`src/generator/preprocess/`).
- Runs research agents over that material (system context, domain modules, workflow, boundaries, key
  modules) through a configurable LLM (`src/generator/research/`).
- Composes the documents with editor agents and writes them to an output directory
  (`src/generator/compose/`, `src/generator/outlet/`).
- Caches LLM responses under `.litho/cache` (`src/cache/`) so re-runs skip work.
- Optionally mounts local PDF, Markdown, SQL, YAML/JSON and text files as knowledge sources
  (`src/integrations/local_docs.rs`).
- In this fork: compiles Rustdoc JSON to a TriG graph plus a JSON receipt (`src/semantic.rs`).

Language processors registered in `src/generator/preprocess/extractors/language_processors/mod.rs`
(`LanguageProcessorManager::new`): Rust, JavaScript, TypeScript, PHP, React, Vue, Svelte, Kotlin, Python,
Java, C# and Swift. Go files are scanned as backend source (`structure_extractor.rs`, `file_explorer.rs`)
but have no dedicated language processor.

## Processing pipeline

`src/generator/workflow.rs` (`launch`) drives four stages; three of them have a `--skip-...` flag in
`src/cli.rs` (`--skip-preprocessing`, `--skip-research`, `--skip-documentation`):

```mermaid
flowchart TD
    A[Input: source repository] --> B[Preprocess: scan, extract, summarize directories]
    B --> C[Research: system context, domains, workflow, boundary, key modules]
    C --> D[Compose: overview, architecture, workflow, boundary, key-module editors]
    D --> E[Outlet: write DocTree, fix Mermaid, summary report]
    E --> F[Output: Markdown with C4 Mermaid diagrams]
```

LLM calls go through `src/llm/client/`; a ReAct loop (`react.rs`, `react_executor.rs`) can read project files
with the preset tools in `src/llm/tools/` unless `--disable-preset-tools` is passed.

## Getting started

Prerequisites: a Rust toolchain with Cargo. `Cargo.toml` declares `edition = "2024"`, which needs Rust 1.85
or later; dependencies such as `rig-core`, `clap`, `tokio` and `sha2` are resolved by Cargo.

Install the upstream crate from crates.io (`Cargo.toml` says version 1.6.0):

```sh
$ cargo install deepwiki-rs
```

Or build this fork from source, which is what gives you the `semantic-docs` subcommands:

```sh
$ git clone https://github.com/seanchatmangpt/deepwiki-rs.git
$ cd deepwiki-rs
$ cargo build --release
# the binary lands in target/release/deepwiki-rs
```

## Usage

Generate documentation for a project:

```sh
$ deepwiki-rs -p ./my-project -o ./docs

# Target language (zh, en, ja, ko, de, fr, ru, vi; TargetLanguage in src/i18n.rs)
$ deepwiki-rs --target-language en -p ./my-project

# Skip stages
$ deepwiki-rs --skip-preprocessing --skip-research
$ deepwiki-rs --skip-documentation

# Point at an OpenAI-compatible endpoint and pick the two models
$ deepwiki-rs -p ./src --llm-provider openai \
    --llm-api-base-url <base-url> --llm-api-key <key> \
    --model-efficient <fast-model> --model-powerful <strong-model>

# Turn off the ReAct file-scanning tools
$ deepwiki-rs -p ./src --disable-preset-tools

# Cache controls
$ deepwiki-rs -p ./my-project --no-cache
$ deepwiki-rs -p ./my-project --force-regenerate
```

With no `-o`, output goes to `./litho.docs`. Every run also uses `.litho/` inside the project path
(`Args::to_config` sets `internal_path` to `<project>/.litho`). The CLI flags above are read from `Args` in
`src/cli.rs`; the provider names come from `LLMProvider` in `src/config.rs` (`openai`, `moonshot`, `deepseek`,
`mistral`, `openrouter`, `anthropic`, `gemini`, `ollama`). With no configuration, `LLMConfig::default` reads
the key from `LITHO_LLM_API_KEY`, uses `https://api-inference.modelscope.cn/v1` as base URL and the
`Qwen/Qwen3-Next-80B-A3B-Instruct` and `Qwen/Qwen3.5-397B-A17B` models.

## Configuration

A `litho.toml` in the current working directory (or `--config <path>`) overrides the defaults;
`litho-example.toml` is a commented example. CLI flags win over the file. The most-used sections:

```toml
project_name = "Example Project"
project_path = "."
output_path = "./litho.docs"
target_language = "en"

[llm]
provider = "openai"            # see LLMProvider in src/config.rs
api_base_url = "https://..."
api_key = "..."
model_efficient = "..."
model_powerful = "..."

[cache]
enabled = true
cache_dir = ".litho/cache"

# Mount local documents as knowledge sources (src/integrations/local_docs.rs)
[knowledge.local_docs]
enabled = true
cache_dir = ".litho/cache/knowledge/local_docs"

[[knowledge.local_docs.categories]]
name = "architecture"
paths = ["docs/architecture/**/*.md", "docs/design/**/*.pdf"]
target_agents = ["SystemContextResearcher", "ArchitectureResearcher", "ArchitectureEditor"]
```

Knowledge categories (`architecture`, `database`, `api`, `deployment`, `adr`, `workflow`, `general`) route
documents to specific research and compose agents. `src/integrations/knowledge_sync.rs` backs the subcommand
that refreshes that cache:

```sh
$ deepwiki-rs sync-knowledge
$ deepwiki-rs sync-knowledge --force
```

SQL projects (`.sqlproj` and `.sql` files) get a database chapter with ER diagrams
(`src/generator/research/agents/database_overview_analyzer.rs`, `compose/agents/database_editor.rs`).

## Semantic documentation (this fork)

`docs/en/7.Semantic-Documentation.md` is the design document for the owner's addition. The `semantic-docs`
subcommand compiles a Rustdoc JSON file into a TriG graph with two named graphs (source evidence and
documentation evidence) and writes a JSON receipt (`litho.semantic-documentation.receipt/v3`). The vocabulary
is `https://ggen.dev/ontology/semantic-documentation#`; authority is fixed at `none` and standing at
`PARTIAL_ALIVE` (constants at the top of `src/semantic.rs`).

```sh
# 1. Produce Rustdoc JSON with a nightly toolchain
$ cargo +nightly rustdoc -- --output-format json -Z unstable-options

# 2. Compile it; repository and a full commit id are required (or GITHUB_REPOSITORY / GITHUB_SHA)
$ cargo run -- semantic-docs \
    --rustdoc-json target/doc/<crate>.json \
    --repository owner/repo \
    --revision <40-hex-commit-sha> \
    --output semantic-docs.trig

# Optional: fail-closed RDF validation through the Open Ontologies binary
$ cargo run -- semantic-docs --rustdoc-json ... --open-ontologies-bin /path/to/open-ontologies

# 3. Replay the receipt: re-hash, recompile byte-for-byte, recheck every field
$ cargo run -- semantic-docs-replay --receipt semantic-docs.trig.receipt.json
```

The command refuses before writing anything when the revision is symbolic or abbreviated, the repository
identity is empty, the output or receipt path aliases the input (including hard links), or a Rustdoc index
entry is not an object. Replay prints `REPLAYED` only when every recomputed field matches; otherwise it exits
non-zero with a typed refusal (the list is in `docs/en/7.Semantic-Documentation.md`). The subcommand does not
replace the Markdown pipeline; the doc states the invariant "RDF is documentation; prose is a projection".

## Output structure

Files are written directly under the output path. English names come from `TargetLanguage::get_doc_filename`
and `get_directory_name` in `src/i18n.rs` (other target languages use translated names):

```
litho.docs/
├── 1.Overview.md             # project overview, core functionality, technology stack
├── 2.Architecture.md         # overall architecture, core modules, module breakdown
├── 3.Workflow.md             # overall workflow, core processes
├── 4.Deep-Exploration/       # one file per detected domain
├── 5.Boundary-Interfaces.md  # API endpoints, external integrations
└── 6.Database-Overview.md    # schema, tables, relationships (SQL projects only)
```

`DiskOutlet::save` in `src/generator/outlet/mod.rs` removes the output directory if it already exists before
writing, so point `-o` at a directory that holds nothing else.

The repository's own `docs/en/`, `docs/zh/` and `docs/zh_se/` directories are Litho output for this codebase,
plus the hand-written `docs/en/7.Semantic-Documentation.md`; together they are the architecture reference for
this codebase.

## Development

- `.github/workflows/rust.yml` builds and runs the test suite on every push and pull request to `main`.
- Unit tests live next to the code; `src/semantic.rs` holds the semantic-docs tests
  (`#[cfg(test)]` modules), with fixtures under `tests/fixtures/semantic/` (a tiny crate, a pinned
  Rustdoc JSON file, `regen.sh` to regenerate it with `nightly-2026-09-14`, and `bench.sh`). Recorded
  benchmark numbers are in `tests/fixtures/semantic/BENCH.md`.
- `AGENTS.MD` and `.terrain/` describe a Terrain agent environment (Chinese); `.agents/skills/` and
  `.claude/skills/` hold the matching skills. `skills/smart-docs/` is a separate Claude Code skill for
  documentation generation, and `assets/skill-litho/` ships a skill plus CI setup scripts.
- `README_zh.md` is the Chinese README (upstream text; it does not cover the semantic-docs subcommands).

## Contributing

Upstream takes issues and pull requests at <https://github.com/sopaco/deepwiki-rs/issues>; this fork's
`semantic-docs` work arrived as pull request #1 on `seanchatmangpt/deepwiki-rs`.

## License

MIT, per `LICENSE` (copyright Sopaco).

## Repository status

| Item | Value |
|---|---|
| As-of commit | `36ee516018` (`git rev-parse --verify '36ee516018bdb1bf0a536da1d1cafb1454b56e7e^{commit}'`) |
| Branch | `main` |
| Primary language | Rust: 26,604 lines in 92 `.rs` files; Markdown is next at 22,933 lines in 90 `.md` files (commands below) |
| Active source lines | 26,604 (`.rs`, excludes `target/` by construction: the tree has no build output) |
| Last commit date | 2026-09-26T06:15:53-07:00 (`git log -1 --format=%cI 36ee516018`) |
| Status | dormant |
| Evidence | 73 days between the last commit and 2026-12-08; the five owner commits are dated 2026-09-14 to 2026-09-26 |

Commands run against the tip (counts re-derived 2026-12-08; `-c core.quotePath=false` so the 49 non-ASCII
paths are listed unquoted and the `.md` / `.rs` suffix greps match every file):

```sh
git -c core.quotePath=false ls-tree -r --name-only 36ee516018bdb1bf0a536da1d1cafb1454b56e7e | wc -l            # 218 files
git -c core.quotePath=false ls-tree -r --name-only 36ee516018bdb1bf0a536da1d1cafb1454b56e7e | grep '\.rs$' | wc -l   # 92
git -c core.quotePath=false ls-tree -r --name-only 36ee516018bdb1bf0a536da1d1cafb1454b56e7e | grep '\.rs$' \
  | xargs -I{} git show 36ee516018bdb1bf0a536da1d1cafb1454b56e7e:{} | wc -l                 # 26604
git -c core.quotePath=false ls-tree -r --name-only 36ee516018bdb1bf0a536da1d1cafb1454b56e7e | grep '\.md$' | wc -l   # 90
git -c core.quotePath=false ls-tree -r --name-only 36ee516018bdb1bf0a536da1d1cafb1454b56e7e | grep '\.md$' \
  | xargs -I{} git show 36ee516018bdb1bf0a536da1d1cafb1454b56e7e:{} | wc -l                 # 22933
git log --format='%h %cI %s' 27dbd3e..36ee516018bdb1bf0a536da1d1cafb1454b56e7e               # 5 owner commits
```
