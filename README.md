# Knowledge Internalization Engine

> 拒絕知識囤積，專注知識內化。

A personal knowledge internalization system powered by the 4! Thinking Framework, SCAMPER, Socratic iteration, spaced repetition, and gamification.

## System architecture

![Knowledge Internalization Engine system architecture](docs/architecture/system_architecture.png)

> 若圖片未立即顯示，可直接開啟 [流程架構圖 PNG](docs/architecture/system_architecture.png)，或查看 [Mermaid 原始檔](docs/architecture/system_architecture.mmd)。

The architecture connects the complete path from input and capture, through AI-assisted processing and practice, to internalized library knowledge, output, gamification, notifications, and dashboard feedback.

## Knowledge lifecycle

`Input → Capture → Practice → Library → Output → Evolution`

The repository is organized around a simple principle: knowledge is not considered complete when it is collected; it becomes useful when it can be explained, applied, connected, and reused.

## Try SCAMPER without a bot

1. Read sections 1 and 3 of the [SCAMPER example](03_Library/Core_Frameworks/scamper_method.md). Pick one of the seven ways to change a process.
2. Close your notes. Explain that idea to a beginner in your own words and give an everyday example of your own.
3. Reopen the example and compare it with your answer. What changed in your example, and how does it illustrate the idea? If the connection is unclear, try the [teaching prompt in section 5.5](docs/specifications/knowledge_system_prd.md).

## Repository map

- `00_Inbox/` — zero-friction capture area
- `01_Input_Data/` — classified input and source material
- `02_Practice/` — review, Socratic iteration, SCAMPER, and output validation
- `03_Library/` — internalized frameworks and reusable knowledge nodes
- `04_Output/` — articles, project reviews, and other outputs
- `99_System/` — automation designs, prompts, bots, dashboard, and workflows
- `docs/` — product requirements, architecture, setup guides, and design specifications

## Included design artifacts

The initial design set is included in the repository. The newly provided file **個人知識內化系統 (Personal Knowledge Internalization System, PKIS)** has the same SHA-256 content as `docs/specifications/knowledge_system_prd.md`, so it is already included there under a normalized filename to keep the repository portable across systems.

Key documents include:

- [PKIS product requirements document](docs/specifications/knowledge_system_prd.md)
- [Product requirements](docs/specifications/product_requirements.md)
- [Repository structure](docs/specifications/repo_structure.md)
- [Folder structure](docs/specifications/folder_structure.md)
- [System architecture source](docs/architecture/system_architecture.mmd)
- [System architecture image](docs/architecture/system_architecture.png)

## Status

This is the initial architecture and documentation baseline. Automation scripts, bots, and dashboard implementations can be added incrementally without changing the knowledge lifecycle model.

## License

MIT
