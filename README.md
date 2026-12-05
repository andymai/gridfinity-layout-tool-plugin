# Gridfinity Layout Tool plugin for Claude Code

This plugin connects Claude Code to the [Gridfinity Layout Tool](https://gridfinitylayouttool.com), a free web app that plans 3D-printed Gridfinity drawer organizers. With it, Claude can fit the grid to a drawer that you measured, place bins and design a custom bin. It can also split a baseplate for your print bed and estimate filament.

The plugin has two parts:

- **The MCP server.** It gives Claude the Layout Tool's own calculators as tools. The server is public and needs no account.
- **The Agent Skill.** It teaches Claude the steps: measure the drawer, size the bins, plan, then split the baseplate.

## Install

Run these two commands in Claude Code:

```text
/plugin marketplace add andymai/gridfinity-layout-tool-plugin
/plugin install gridfinity-layout-tool@gridfinity-layout-tool
```

Then ask for a plan, for example: "Plan a Gridfinity layout for a drawer that is 400 mm wide, 500 mm deep and 60 mm high."

A plan comes back as a link. The link opens the plan in the app, where you can change it, save it and export the files to print.

## Other assistants

The Claude apps and other assistants use the same server and Skill without this plugin. [Use the Layout Tool from an AI assistant](https://gridfinitylayouttool.com/docs/reference/ai-assistants) has the steps.

## Privacy

A tool call sends the tool's input to the Layout Tool's server, for example drawer sizes, bin sizes and labels. The server answers and keeps no input. It counts the tool name, the result, the time and the name of the assistant's software. [Your data and privacy](https://gridfinitylayouttool.com/docs/introduction/your-data#ai-assistants) has the details.

## Source

The Skill's source is in the [app's repository](https://github.com/andymai/gridfinity-layout-tool/tree/main/skills/gridfinity-layout-tool). A workflow copies each change to this repository one time each day. Report a problem in the [app's issues](https://github.com/andymai/gridfinity-layout-tool/issues).

## License

AGPL-3.0-only, the same as the app.
