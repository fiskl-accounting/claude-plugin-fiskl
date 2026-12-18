# fiskl

Connects Claude to your Fiskl accounting data, and adds the domain expertise to work
with it correctly.

This repo is the published build of the `fiskl` production plugin. Source of truth,
build tooling, and the staging (sandbox) variant live in Fiskl's internal repo; this repo
holds only the plugin contents Anthropic's marketplace pulls in for review and serving.

## Where your data goes

The plugin's skills use one connector, the Fiskl server at `https://my.fiskl.com/mcp`.
What Claude reads comes from your Fiskl company through it, and what Claude records is
stored in your Fiskl company through it.

One step sends data somewhere other than that connector. When you ask Claude to scan a
receipt or supplier bill from a file, the `record-transactions` skill uses an upload link
that the Fiskl connector returns:

- In Claude Code, with the file on disk, Claude sends the file itself to that link. The
  link points at Fiskl's file storage on Amazon S3, works for 15 minutes, and accepts only
  that one file.
- Everywhere else, Claude gives you a link to a Fiskl page where you pick the file
  yourself.

Either way the file ends up in your Fiskl company, where Fiskl's AI expense scanner reads
it. No skill sends data to any other service.

See [help.fiskl.com](https://help.fiskl.com/integrations/public-api/connect-ai-assistant)
for setup and usage.
