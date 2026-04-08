# Scope Guidelines

Extract the scope strictly from the file path of the staged changes.

## Extraction Rules

1.  **Strict Path Derivation**: Derive the scope directly from the directory structure. Avoid interpreting the intent or functionality if it contradicts the path.
2.  **Priority 1: Module/Package**: Use the top-level or second-level directory name if all changes are contained within it.
    - Example: `src/components/Button.tsx` -> `components`
    - Example: `src/api/user.js` -> `api`
3.  **Priority 2: Platform**: Use `ios` or `android` for platform-specific changes.
    - Example: `ios/AppDelegate.mm` -> `ios`
4.  **Priority 3: Global Star**: Use `*` only if changes affect more than three top-level modules or involve root-level configuration (e.g., `package.json`, `.gitignore`).

## Best Practices

- **Keep it Concise**: Use lowercase and short identifiers.
- **Consistency**: Use the same scope name for the same directory across different commits.
- **Literal Names**: Prefer actual directory names over conceptual names.
