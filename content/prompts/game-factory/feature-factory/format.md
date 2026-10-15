### Output format

For every affected file, clearly specify its path and the type of change.

**1. New files**

- Provide the complete file contents.
- Include the file path.
- Use a Markdown code block with the appropriate language.

**2. Added code**

- Provide only the newly added code.
- Specify the exact file path.
- Indicate where the code should be inserted (e.g. after a specific function or inside a specific class).
- Include minimal surrounding context when necessary.

**3. Modified code**

- Provide only the modified code, not the entire file.
- Specify the exact file path.
- Include enough surrounding context to identify the location.
- Clearly distinguish the original section from the replacement when necessary.
- Prefer showing the complete modified function, method, or relevant block rather than isolated changed lines.

### Formatting

- Put the file path immediately before its code block.
- Use the appropriate Markdown language identifier (`typescript`, `javascript`, `json`, `css`, etc.).
- Separate file entries with an empty line.
- Do not include unchanged code unless needed for context.
- Do not invent missing project information.

Return only the necessary changes, clearly organized by file.
