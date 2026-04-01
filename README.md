# meta

Meta-repo: all Jolley-Unified projects as submodules.

## What It Does

Provides a single clone point for the entire Jolley-Unified project ecosystem. Each subdirectory is a git submodule pointing to its own repo, so you can work across projects without managing dozens of separate clones.

## Structure

```
agent-msg/       Agent messaging infrastructure
claude-code/     Claude Code plugin host
claude-config/   Claude Code configuration (hooks, rules, skills, settings)
code-intel/      Code intelligence plugin (tree-sitter, LSP integration)
dictation/       macOS dictation and transcription tooling
memory/          Memory system (episodic memory, retrieval, LLM services)
mlx/             MLX inference infrastructure (embedding/reranker servers)
text-to-speech/  TTS tooling
.gitmodules      Submodule definitions
```

## Usage

Clone everything at once:

```bash
git clone --recurse-submodules git@github.com:Jolley-Unified/meta.git
```

Update all submodules to their latest remote commits:

```bash
git submodule update --remote --merge
```
