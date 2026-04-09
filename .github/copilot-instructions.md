# LaTeX CV Editing Rules

## Structural Integrity
- **DO NOT** modify the document class, preamble, or any global styling commands.
- **DO NOT** add, remove, or reorder LaTeX packages.
- **DO NOT** introduce standard LaTeX formatting (like \textbf or \textit) if there are custom commands defined for those purposes.

## Content Injection
- Only modify the content within the arguments of existing commands (e.g., the text inside `{}`).
- Maintain the exact usage of custom environments (e.g., `\begin{cvlist} ... \end{cvlist}`).
- If adding a new entry, strictly follow the pattern of the existing entries. 

## Technical Constraints
- Always escape special characters: `&` must be `\&`, `%` must be `\%`, etc.
- If the user provides a JSON, map the fields to the corresponding LaTeX commands without changing the command names.