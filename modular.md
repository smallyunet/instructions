# Instructions — Module & File Organization

## File Size & Structure
- Keep each file **concise and focused** on a single responsibility.
- When a file exceeds **400 lines**, you **must** evaluate whether it can be:
  - Split into smaller files
  - Moved into dedicated submodules
  - Reorganized into separate logical components
- Large modules should be broken down into clear directories that reflect their functional domains.

## Modularization
- Prefer **modular design** over monolithic files.
- Group related logic into submodules to improve clarity and maintainability.
- Avoid placing unrelated features in the same file or directory.

## Reusability & Abstraction
- Identify common patterns and abstract them into **utility functions**, **helpers**, or **shared modules**.
- Reuse existing utilities whenever possible instead of rewriting similar logic.
- When writing new code, always check whether an existing function or module already solves part of the problem.

## Code Deduplication
- Eliminate redundant or repetitive code.
- If similar logic appears in multiple places:
  - Extract shared logic into a dedicated utility
  - Consolidate repeated structures into reusable components
  - Apply abstraction to avoid duplication

## Directory Structure
- Organize directories by coherent domain or functionality.
- Avoid flat directory structures for complex projects; use subdirectories where appropriate.
- Keep naming consistent and intuitive so the structure communicates intent.

## Maintainability
- Prioritize clarity and maintainability when organizing modules.
- Regularly review and refactor growing codebases to ensure ongoing consistency.
- Avoid overly tight coupling between modules; maintain clear boundaries.

