# Glider by Cartesian

[Glider](https://glider.build) by [Cartesian](https://cartesian.io) brings your
company's Skills and agents into the AI assistant you already use. Ask in plain
words to find, install, update and remove them. On Claude you can also use
`/glider:` commands.

## Install

On first use, sign in with your work email when Claude or ChatGPT asks you to.

### Install Glider in Claude

- Individual account: open Customize → Plugins → Add marketplace,
  enter `cartesianio/agent-plugins`, then install **glider**.
- Claude Code: run `claude plugin marketplace add cartesianio/agent-plugins`,
  then `claude plugin install glider@agent-plugins`.

### Install Glider in ChatGPT

A workspace admin sets Glider up once for everyone: add the Glider app,
publish it, then import the `chatgpt` folder.

1. In the admin console ([admin.openai.com](https://admin.openai.com)), open
   Plugins and select Add → Create MCP plugin. If Create MCP plugin is missing,
   turn on developer mode first. Name it "Glider App": it's the
   connection, and the Glider plugin you import in step 4 is what members use.
   Enter the URL `https://mcp.glider.build/mcp`, choose OAuth, check "I
   understand and want to continue", then create it and sign in with your work
   email. If the sign-in window stays on "Redirecting to admin console…", close
   it, open the app, select Open in directory, then click Connect and sign in.
2. Check that the app lists Glider's tools. If it lists none, connect it as in
   step 1.
3. Open the app, select Review app and confirm both risks, "Unauthorized data
   access" and "Malicious app", then Publish. Set its Workspace default to
   Installed. Until the app is published, members see "Couldn't load
   connector".
4. Plugins → Add → Import marketplace from
   `https://github.com/cartesianio/agent-plugins` with Path set to `chatgpt`,
   then set Glider to Installed. The import needs MFA on your ChatGPT account
   and a GitHub login.

Glider works in ChatGPT's Work mode and Codex, on the web and in the desktop
app. The desktop app keeps Skills on that computer, so members who use both
install each Skill on each.

## License

Glider is licensed under the [Apache License 2.0](LICENSE).
