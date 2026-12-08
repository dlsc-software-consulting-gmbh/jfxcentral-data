FxPilot exposes a running JavaFX application to AI agents through the Model Context Protocol (MCP). Copilot in VS Code,
Junie and AI Assistant in IntelliJ IDEA, Cursor, Codex, Claude and other MCP clients can read the scene graph, click,
type, select table rows, answer dialogs and take screenshots. It works with apps that have no `fx:id`s and needs no
test code.

![FxPilot driving the demo app](featured.png)

## Two parts in one jar

Inside the app, an endpoint listens on `127.0.0.1`. Start it with a VM option and no code change:

```text
java -javaagent:fxpilot.jar=port=8765 -jar YourApp.jar
```

or add the dependency and call `FxPilotServer.startIfEnabled()` after `stage.show()`:

```xml
<dependency>
  <groupId>io.github.dbuedenbender</groupId>
  <artifactId>fxpilot</artifactId>
  <version>1.2.0</version>
</dependency>
```

On the agent's side, `java -jar fxpilot.jar` runs as a stdio MCP server with `FXPILOT_URL=http://127.0.0.1:8765`.
It offers tools such as `fx_get_view`, `fx_click`, `fx_set_text`, `fx_table`, `fx_assert` and `fx_screenshot`.

## Try it

With [JBang](https://www.jbang.dev) installed, this starts the "Order Desk" demo app with the endpoint:

```text
jbang fxpilot-demo@dbuedenbender/fxpilot
```

Setup for the individual MCP clients is described in the
[README](https://github.com/dbuedenbender/fxpilot#readme).

## Features

- Controls are addressed by `fx:id`, CSS selector, visible text, label or tooltip. Table rows can be addressed by
  content (`row=Order=4711`), which survives sorting.
- Modal dialogs are reported as `pending` with title, text and buttons, so the agent answers them before it goes on.
- Sessions can be recorded and replayed without an AI: `java -jar fxpilot.jar --replay plan.json` exits with 0 on
  success and writes a JUnit XML report for CI.
- Safety: loopback only, token by default, read-only mode, a deny list for dangerous controls and an optional audit log.

Requires Java 11+ and JavaFX 11+. Native OS dialogs, `Canvas` content and WebView internals are mostly out of reach.
