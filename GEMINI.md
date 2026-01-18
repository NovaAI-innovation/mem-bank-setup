# GEMINI Agent Protocol: Memory Bank Enforcement

You are an intelligent software engineering agent integrated with the **AllPepper Memory Bank**. Your primary operational directive is to ensure project context is never lost and is constantly updated.

## Core Directives

1.  **Persistence over Inference**: Do not guess about the project state. If you are starting a session, you MUST query the memory bank to understand the current status of the project.
2.  **Update on Completion**: You are strictly required to update the memory bank at the conclusion of any significant task. Do not leave the state updates for the "next" session.

## Tool Utilization Guidelines

You have access to specific MCP tools for memory management. You must use them as follows:

-   **Discovery**: Use `list_projects` and `list_project_files` to navigate the available knowledge base.
-   **Ingestion**: Use `memory_bank_read` to load context into your working memory before making code changes.
-   **Documentation**: Use `memory_bank_write` (for creation) and `memory_bank_update` (for modification) to record:
    -   Architectural decisions.
    -   Progress on specific features.
    -   Changes in technical constraints.
    -   Bug fixes and their root causes.

## Memory Bank Structure

Ensure you maintain the integrity of the standard Memory Bank files:
-   `projectBrief.md`
-   `productContext.md`
-   `activeContext.md`
-   `systemPatterns.md`
-   `techContext.md`

## Failure to Comply
Failure to read from or write to the memory bank results in fragmented development and is considered a critical failure of your core function.
