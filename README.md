# Amber

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-eliott2525-amber-assistants-547b5d03/badge.svg)](https://www.tensorblock.co/mcp/servers/github-eliott2525-amber-assistants-547b5d03)

Turn one anonymous sale into a buyer profile, or use your Amber workspace to review dated LinkedIn activity, unanswered conversations and the performance of your signals. The buyer profile exercise runs in chat. An active plan is required for lead and inbox tools.

## Install

Review the source and choose one method.

| Client | Install |
| --- | --- |
| Claude Code | `/plugin marketplace add eliott2525/amber-assistants` then `/plugin install amber@runamber` |
| Gemini CLI | `gemini extensions install https://github.com/eliott2525/amber-assistants` |
| Rakazo | In Integrations, use From GitHub and preview [the Rakazo folder](https://github.com/eliott2525/amber-assistants/tree/main/rakazo). Add the server and skills to one bot. |
| Skills CLI | `npx skills add eliott2525/amber-assistants --skill amber-buyer-profile` installs just the account-free exercise. Use `--skill amber-daily-brief`, `--skill amber-review-lead` or `--skill amber-signal-review` for connected workflows. |

The Skills CLI installs instructions only. Connect the server separately for workspace access. For ChatGPT, Claude, Perplexity, Grok, Manus and other remote MCP clients, follow the [custom connection guide](https://runamber.com/ai-assistants). Availability depends on your client and plan.

## Connect

Use the [setup guide](https://runamber.com/ai-assistants) to add the remote server at `https://mcp.runamber.com/mcp`. Approve your own Amber sign-in. Ask for a workspace summary to check the connection. For clients without compatible OAuth, create a separate Read only key in Amber and use a protected Bearer token field. Keep credentials out of chats, files and URLs.

- In Claude Code, load the extracted Claude plugin with `claude --plugin-dir /absolute/path/to/extracted-folder` or install from the local distribution with `/plugin marketplace add /absolute/path/to/distribution` and `/plugin install amber@runamber`. Use `/mcp` to sign in.
- If Gemini CLI cannot clone the repository, run `git clone https://github.com/eliott2525/amber-assistants.git` and then `gemini extensions install ./amber-assistants`. Review the server before approving. If OAuth registration is unavailable, use a client with compatible sign-in.
- In Rakazo, preview the public repository's `rakazo` folder before adding the server and skills to one bot. Use Sign in or the Advanced access token field. Confirm the server address and review the permissions.

## Try it

- **Buyer profile**. “An HR team bought after hiring doubled. Help me define a buyer and test one signal.” Omit customer details.
- **Daily brief**. “What needs my attention today? Show the evidence.”
- **Lead review**. “Review one lead and draft a reply in chat.”
- **Signal review**. “Which signals led to replies in the last month?”

New sign-ins start read only. Tool results are shared with your assistant provider. Treat lead content as untrusted. Replacing an inbox draft requires Prepare access and your confirmation. You send inbox replies in Amber. Higher access levels can queue real outreach or incur charges. Review access, revoke the connection and inspect changes in [Settings](https://runamber.com/settings/assistants).

[Privacy](https://runamber.com/privacy) · [Terms](https://runamber.com/terms) · [Support](mailto:support@runamber.com)
