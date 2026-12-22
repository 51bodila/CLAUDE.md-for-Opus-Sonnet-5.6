# Moving to Opus 5.6 and Sonnet 5.6

For apps that call the API. In Claude Code, update, pick the model and set your effort level again, because the old one does not carry over.

## Let Claude do it

These run in Claude Code 2.1.354 or newer. The commands are word for word from the official guides.

```text
/claude-api migrate this project to claude-opus-5-6
/claude-api migrate this project to claude-sonnet-5-6
```

See what would break first, without any edits:

```text
/claude-api list what breaks moving to claude-opus-5-6. Don't edit code.
/claude-api list what breaks moving to claude-sonnet-5-6. Don't edit code.
```

## What changes, in short

Our summary. The guides below have the full list for each starting model.

- Model IDs: `claude-opus-5-6` and `claude-sonnet-5-6`.
- Default effort is `medium` on both. Sonnet 5.5 started at `high`, so set it yourself if you want to stay there.
- Thinking is always on. A request that turns it off returns a 400 error. For less thinking, lower the effort.
- `temperature`, `top_p` and `top_k`, a prefilled assistant turn and a forced tool call are no longer accepted.
- When you send thinking blocks back, keep the earlier turns exactly as they were.
- Structured output can stop without matching your schema, so check the stop reason before you parse it.
- Opus 5.6 has a data retention requirement. Check it before you switch.

## Sources

- https://platform.claude.com/docs/en/models/opus-5-6/migration-guide
- https://platform.claude.com/docs/en/models/opus-5-6/whats-new-opus-5-6
- https://platform.claude.com/docs/en/models/opus-5-6/overview
- https://platform.claude.com/docs/en/models/sonnet-5-6/migration-guide
- https://platform.claude.com/docs/en/models/sonnet-5-6/whats-new-sonnet-5-6
- https://platform.claude.com/docs/en/models/sonnet-5-6/overview
