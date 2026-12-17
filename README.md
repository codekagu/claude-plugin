# CodeKagu

Find out whether a CodeKagu finding still applies to a GitHub pull request. Claude can compare the commit CodeKagu reviewed with the current PR head, summarize the discussion and point to the team rules or documentation behind a recommendation.

## Connect a workspace

Use a CodeKagu workspace where you are an owner or admin with management access to the GitHub repositories you want to inspect. Connect those repositories in CodeKagu first. For a walkthrough, pick a pull request with a completed review.

Enable the plugin and authenticate the CodeKagu connection in Claude. In Claude Code, open `/mcp` to sign in. Check the workspace and destination in your browser. Claude Code returns to a local callback on your computer. Hosted Claude returns to `https://claude.ai`. Select the repositories to share and approve read access. Revoke access in CodeKagu under **Settings → API Keys**.

## Try it

- Which workspace and repositories can I see through CodeKagu?
- For PR #42 in acme/site, which commit did CodeKagu review? Has the head changed?
- Which active team rules and documentation relate to the first finding?

Replace the example repository and PR number with your own. In Claude Code you can also use `/codekagu:review` followed by your question.

The skill reads hosted data through [CodeKagu’s MCP server](https://app.codekagu.com/api/mcp). Requests can include repository identifiers, PR numbers and search terms. Results can include private review text, GitHub discussions and documentation from the selected repositories. The skill does not upload your checkout, change files, start reviews or spend credits.

[Setup guide](https://codekagu.com/docs/integrations/claude-code) · [Privacy](https://codekagu.com/privacy/) · [Support](https://codekagu.com/docs/troubleshooting/support)
