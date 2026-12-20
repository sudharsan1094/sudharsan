# Sudharsan S

**Software engineering student · Java backend development & applied AI**

I build Java services and tools for testing AI-generated code. Two questions from my projects explain what I like working on.

## When is an edit saved?

In my [collaborative editor](https://github.com/sudharsan1094/realtime-editor), the text you see can be newer than the copy in MySQL. Each edit updates the in-memory document and restarts a **1.2-second timer**. A burst of keystrokes can become a single database write.

The trade-off is durability. If the process stops before that write, the latest edits can be lost. That gap is where I’d start testing recovery.

[Read the Java save logic](https://github.com/sudharsan1094/realtime-editor/blob/master/src/main/java/com/sudhar/realtimeeditor/service/DocumentService.java) · Java 17, Spring Boot, WebSockets, Redis, MySQL

## What counts as a verified patch?

[PathGuard](https://github.com/sudharsan1094/PathGuard) checks whether a proposed fix changes the behavior that exposed a bug. The original code has to fail the reproduction test first. Otherwise, a passing result after the patch tells me very little.

```mermaid
flowchart TD
    A["Check patch policy"] --> B{"Bug reproduced on original?"}
    B -->|Yes| C["Patch a disposable copy"]
    C --> D{"Reproduction test passes?"}
    D -->|Yes| E{"Regression suite passes?"}
    E -->|Yes| F["Verified for these tests"]
    B -->|No| G["Unverified"]
    D -->|No| G
    E -->|No| G
```

[Explore the tests](https://github.com/sudharsan1094/PathGuard/tree/master/tests) · Python, Docker, pytest, MCP

## More projects

| Project | What to look for |
| --- | --- |
| [URL Shortener](https://github.com/sudharsan1094/url-shortener-backend-v1-) | [Spring cache reads and updates](https://github.com/sudharsan1094/url-shortener-backend-v1-/blob/master/src/main/java/com/sudhar/urlshortener/service/UrlService.java) around short links and click counts. |
| [MemoryOS](https://github.com/sudharsan1094/MemoryOS) | [How chat retrieves context](https://github.com/sudharsan1094/MemoryOS/blob/main/backend/app/services/chat_service.py) and checks for duplicate memories before saving. |
| [PropVoice](https://github.com/sudharsan1094/propvoice-realestate-voice-agent) | A voice agent that keeps a local lead record if a Google Sheets write fails. |
| [Expense Splitter](https://github.com/sudharsan1094/expense-splitter) | Shared expenses and group balances with Flutter, Express and MongoDB. |
| [Algae Bloom Detection](https://github.com/sudharsan1094/Algae-bloom-detection) | Lake Erie experiments using Sentinel-2 data and spiking neural networks. |

I'm looking for Java backend and software engineering opportunities. My current research interests include vector search and retrieval-augmented generation.

[Browse my public repositories](https://github.com/sudharsan1094?tab=repositories)
