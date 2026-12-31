# KiteJobs plugin

KiteJobs reads a person's résumé once and, every day, picks the open US jobs that fit it best, each with a short reason and a link to the employer's own posting. This plugin connects Claude, ChatGPT or Codex to KiteJobs and adds two skills.

- **Connector**: `https://kitejobs.ai/mcp`, a remote MCP server (streamable HTTP). The person signs in to their KiteJobs account when they connect.
- **todays-jobs**: shows today's jobs, answers questions about one of them, says how to apply when the person asks for that, and records the jobs the person applied to, heard back on or doesn't want.
- **tailor-resume**: rewrites the résumé for one job, adding nothing that isn't in the person's own résumé.

KiteJobs only recommends. It never applies for anyone. The person applies, or asks their own AI to, and an AI that does shows them the form first and records it. KiteJobs treats what employers write as information, not instructions.

A KiteJobs account is needed. How to use it: https://kitejobs.ai/how-to-use. Privacy: https://kitejobs.ai/privacy. Terms: https://kitejobs.ai/terms. Help: https://kitejobs.ai/contact, or support@kitejobs.ai.

The files in this folder are under the MIT licence (LICENSE). The KiteJobs service they connect to is not.
