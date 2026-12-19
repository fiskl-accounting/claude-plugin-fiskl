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

One step moves a file outside that connector. When you ask Claude to scan a receipt or
supplier bill from a file, the `record-transactions` skill gives you a single-use link to
a Fiskl page, and you pick the file there yourself. The file goes from your browser to
Fiskl, which keeps it in its file storage on Amazon S3 as part of your Fiskl company,
where Fiskl's AI expense scanner reads it. The skill does not have Claude send the file or run a command from the
connector's answer.

The connector's upload tool also returns a direct upload link to the same storage, for
clients that can send a file themselves. The skills do not use it. No skill sends data to
any other service.

See [help.fiskl.com](https://help.fiskl.com/integrations/public-api/connect-ai-assistant)
for setup and usage.
