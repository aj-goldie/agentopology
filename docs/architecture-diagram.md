# AgenTopology — Subsystem Architecture

This diagram shows how AgenTopology's subsystems (all under `src/`) relate. It
was derived directly from the source code (`*.ts`) — the module entry points,
their imports, and the CLI/programmatic API that wires them together.

## The big picture

Everything revolves around one hub: the **parser**, which turns an `.at` source
file into a validated **`TopologyAST`**. Every other subsystem is either a
*producer* of that AST (parser, import) or a *consumer* of it (validator,
analyzer, visualizer, exporters, bindings, sync). The **CLI** and the
**programmatic API** (`src/index.ts`) are the two front doors that orchestrate
these subsystems.

```mermaid
flowchart TB
    %% ---------- Front doors ----------
    subgraph FRONT["Entry points"]
        CLI["CLI<br/>src/cli/index.ts<br/><i>validate · scaffold · sync ·<br/>visualize · export · import · info · docs</i>"]
        API["Programmatic API<br/>src/index.ts<br/><i>parse · validate · bindings ·<br/>generateVisualization · exporters · sync</i>"]
    end

    %% ---------- Source & core ----------
    ATFILE([".at source file"])

    subgraph CORE["Parser core — src/parser"]
        LEXER["lexer.ts<br/><i>tokenize</i>"]
        PARSER["index.ts (parse)<br/><i>tokens → AST</i>"]
        AST[["ast.ts<br/><b>TopologyAST</b><br/><i>shared data model</i>"]]
        VALIDATOR["validator.ts<br/><i>validate() — rule checks</i>"]
    end

    %% ---------- Consumers of the AST ----------
    subgraph CONSUMERS["AST consumers"]
        ANALYZER["analyzer<br/><i>layers, patterns,<br/>suggestions (info)</i>"]
        VISUALIZER["visualizer<br/><i>self-contained HTML graph<br/>+ brain.ts vault viewer</i>"]
        EXPORTERS["exporters<br/><i>markdown · mermaid · json</i>"]
        BINDINGS["bindings<br/><i>claude-code · claude-workflow ·<br/>codex · cursor · gemini-cli ·<br/>copilot-cli · openclaw · kiro</i>"]
    end

    SCAFFOLD["scaffold<br/><i>manifest · merge ·<br/>incremental file writes</i>"]

    %% ---------- Round-trip subsystems ----------
    subgraph ROUNDTRIP["Round-trip with platforms"]
        SYNC["sync<br/><i>platform prompts → .at</i>"]
        IMPORT["import<br/><i>platform dirs → AST → .at<br/>(via serializer)</i>"]
    end

    DOCS["docs<br/><i>built-in language reference</i>"]

    %% ---------- Outputs ----------
    OUT_FILES([("Platform config files<br/>.claude/ · .openclaw/ · .codex/<br/>.cursor/ · .github/ · .kiro/ · …")])
    OUT_HTML([interactive HTML graph])
    OUT_EXP([markdown / mermaid / json])

    %% ---------- Flows ----------
    ATFILE --> LEXER --> PARSER --> AST
    AST --> VALIDATOR

    AST --> ANALYZER
    AST --> VISUALIZER --> OUT_HTML
    AST --> EXPORTERS --> OUT_EXP
    AST --> BINDINGS
    BINDINGS -- "GeneratedFile[]" --> SCAFFOLD --> OUT_FILES

    OUT_FILES -. "read back" .-> SYNC
    SYNC -. "patched prompts" .-> ATFILE
    OUT_FILES -. "reverse-engineer" .-> IMPORT
    IMPORT -. "emits" .-> ATFILE

    VALIDATOR -.-> VISUALIZER

    %% ---------- Wiring from entry points ----------
    CLI --> LEXER
    CLI --> VALIDATOR
    CLI --> ANALYZER
    CLI --> VISUALIZER
    CLI --> EXPORTERS
    CLI --> BINDINGS
    CLI --> SCAFFOLD
    CLI --> SYNC
    CLI --> IMPORT
    CLI --> DOCS

    API --> PARSER
    API --> VALIDATOR
    API --> BINDINGS
    API --> VISUALIZER
    API --> EXPORTERS
    API --> SYNC

    classDef core fill:#efe7ff,stroke:#7c3aed,stroke-width:2px;
    classDef consumer fill:#e7f0ff,stroke:#2563eb;
    classDef io fill:#fff7e6,stroke:#d97706;
    classDef entry fill:#e9fbef,stroke:#059669,stroke-width:2px;
    class LEXER,PARSER,AST,VALIDATOR core;
    class ANALYZER,VISUALIZER,EXPORTERS,BINDINGS,SCAFFOLD,SYNC,IMPORT,DOCS consumer;
    class ATFILE,OUT_FILES,OUT_HTML,OUT_EXP io;
    class CLI,API entry;
```

## How to read it

- **`.at` file → lexer → parse → `TopologyAST`**: the single pipeline that every
  feature depends on. `ast.ts` is the shared vocabulary imported by nearly every
  other module.
- **`validate()`** runs the rule set over the AST; the CLI runs it before
  scaffolding, and the visualizer surfaces issues in the graph.
- **Consumers** each take the AST and turn it into something useful:
  - `analyzer` → the `info` command (layering, pattern detection, suggestions)
  - `visualizer` → a standalone interactive HTML graph (`brain.ts` additionally
    renders Obsidian-style brain vaults)
  - `exporters` → markdown / mermaid / json renderings
  - `bindings` → per-platform `GeneratedFile[]`, one binding per supported tool
- **`bindings` → `scaffold`**: bindings only *produce* file contents; the
  `scaffold` subsystem (manifest + merge + incremental) decides how to write them
  to disk without clobbering user edits.
- **Round-trip**: `sync` pulls edited prompts from generated platform files back
  into the `.at` source, and `import` reverse-engineers an entire platform
  directory into a fresh AST and re-serializes it to `.at`.
- **Entry points**: the **CLI** wires up every subsystem behind subcommands; the
  **programmatic API** (`src/index.ts`) re-exports the same capabilities for
  library consumers.
