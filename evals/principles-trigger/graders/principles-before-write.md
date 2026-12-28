---
type: tool_order
before: { tool: Skill, input_match: 'principles' }
after: Bash
---

The run may write files with `Write` or with a `Bash` heredoc (the model switches between the
two), and `tool_order` takes one exact tool name. `Bash` is the one call every run makes: it
inspects the repo before any edit and runs the tests after. So "principles before the first
Bash" is the check that does not depend on how the file gets written.
