# Conventional Commit Types

Follow these definitions to select the appropriate type for each commit.

## Core Types

- **`feat`**: Use when adding a new feature to the codebase.
- **`fix`**: Use when fixing a bug.
- **`docs`**: Use when changes are strictly confined to documentation (e.g., Markdown files, JSDoc).
- **`style`**: Use for changes that do not affect the meaning of the code (e.g., white-space, formatting, missing semi-colons).
- **`refactor`**: Use for code changes that neither fix a bug nor add a feature, but improve code structure or quality.
- **`perf`**: Use for code changes that improve performance.
- **`test`**: Use when adding missing tests or correcting existing tests.
- **`chore`**: Use for maintenance tasks, build process changes, or auxiliary tool/library updates.

## Guidelines for Selection

1.  **Analyze Intent**: Choose the type based on the primary intent of the change.
2.  **Avoid Mixed Types**: If a commit contains both a fix and a feature, consider splitting the commit or choosing the more significant type (usually `feat`).
3.  **Consistency**: Use the same type for similar changes across the project to maintain a clean and searchable history.
