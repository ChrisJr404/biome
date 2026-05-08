---
"@biomejs/biome": patch
---

Fixed [#10295](https://github.com/biomejs/biome/issues/10295): The Markdown parser now correctly recognizes a sibling list item whose tab indentation places it at four columns or more. Previously a line like `\t- second` following `\t- first` was glued onto the preceding paragraph instead of being parsed as a sibling of the nested list.
