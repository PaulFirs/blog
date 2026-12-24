---
title: "AI Agent Debugs STM32 on Its Own: Handing the VS Code Debugger to Claude via MCP"
description: "How to expose the VS Code debugger to an AI agent over MCP: a shared debug session, breakpoints and variables visible in your editor, RTT access, and autonomous PID tuning on a real STM32 board"
date: 2026-11-30
tags: ["mcp", "debugger", "MCU", "embedded"]
---

Have you noticed that AI assistants already write decent code, but become helpless as soon as hardware is involved? At best, they somehow connect: spin up a GDB server, attach a GDB client, do something, even look at variables. But all of that is hidden from you, and afterwards you have to read through what the agent actually did in there. What you really want is to see its actions right in your IDE and help it dig through the debugger. I borrowed this idea from SiLabs. They made a VS Code extension that exposes the built-in debugger as an MCP server. MCP (Model Context Protocol) is an open protocol from Anthropic that has become the de facto standard for connecting external tools to LLMs: the agent sees a list of tools and calls them like ordinary functions. The agent connects to the extension and works with the same debug session I see in my editor. I can set breakpoints and inspect variables, and the agent can do the same. Every agent action is visible in the familiar UI: a breakpoint in the gutter, a stop on a line, values in the VARIABLES panel.

I wanted the same to work with any other DAP debugger and any microcontroller. The result is the **Bare Metal Debug MCP** extension, which works with any DAP debugger installed in VS Code. I also wanted the agent to get access to RTT, so that it could read logs and send commands to the target's CLI. For that, the extension mirrors all RTT data into the VS Code Output panel, so I can see both the logs and the agent's commands.

Now I don't just ask the agent to write something and then debug it by hand. I can give it access to the debugger and RTT, it can investigate the problem on its own, and I can watch what it's doing. It can analyze literally everything happening in the debugger, immediately apply fixes, and re-flash the device to check its changes. It now has full control of my device.

The solution turned out surprisingly compact: a single plain Node.js file, not a single npm dependency. The extension is called **Bare Metal Debug MCP** and is available on the marketplace.

## Why VS Code instead of raw GDB

One idea was to simply give the agent access to `arm-none-eabi-gdb` in MI mode via a subprocess. Several tools already do this — for example, [gdb-mcp](https://github.com/Ipiano/gdb-mcp) (an MCP server over GDB/LLDB, a generic wrapper) and [embedded-debugger-mcp](https://github.com/Adancurusul/embedded-debugger-mcp) (a Rust server that talks to the hardware directly via probe-rs or OpenOCD, no GDB involved). Both have their merits, but for my scenario — "watching what the agent does in my own editor" — they share three drawbacks:

1. **Dual ownership of the probe.** There is one GDB server, one J-Link. If the agent starts its own instance, the debugger in my editor is dead — and I want to see what the agent is doing to my board.
2. **Reinventing the ecosystem.** cortex-debug already does it all: RTOS-aware task stacks, SVD peripheral views, flashing, RTT. gdb-mcp can't provide that by definition (it's just a wrapper around gdb), while embedded-debugger-mcp pulls in its own probe-rs/OpenOCD stack alongside what's already installed in VS Code.
3. **Transparency.** I want every agent action to be visible in the familiar UI: a breakpoint in the gutter, a stop on a line, values in the VARIABLES panel. The subprocess approach offers none of that — the agent works blind, and its actions have to be reconstructed from logs.

A short comparison of the approaches:

| | Bare Metal Debug MCP | gdb-mcp | embedded-debugger-mcp |
|---|---|---|---|
| Approach | VS Code extension | subprocess over gdb/LLDB (MI) | standalone server on probe-rs / OpenOCD |
| Debug session | shared with the editor | its own, parallel | its own, separate |
| Visibility in the VS Code UI | yes (gutter, VARIABLES, RTT) | no | no |
| SVD / RTOS-aware / RTT | yes (via cortex-debug) | no (just gdb) | partial (via probe-rs) |
| Targets | anything the installed debugger supports | anything gdb supports | ARM Cortex-M, RISC-V, Xtensa (ESP32) |

So the architecture is: agent -> MCP (Streamable HTTP on localhost) -> extension -> the `vscode.debug` API and raw DAP (`DebugSession.customRequest`) -> any debugger installed in VS Code.

The same "one session for two" principle works in reverse, too: I can set a breakpoint manually at any moment, and the agent will continue from it.

## What it can do

Sixteen tools covering the usual debug cycle:

```
debug_start          run a configuration from launch.json (or an inline config)
debug_stop           stop the session
debug_status         session state + list of available configurations
debug_pause          break into (pause the running firmware)
debug_continue       resume
debug_step           step over / into / out
debug_set_breakpoints  breakpoints - through the VS Code model, visible in the gutter
debug_clear_breakpoints
debug_list_breakpoints
debug_stack          call stack (with FreeRTOS tasks!)
debug_variables      frame variables, expanded by reference
debug_evaluate       evaluate an expression in a frame context
debug_set_variable   write a value into a variable
debug_rtt_connect    connect RTT manually (for non-jlink servers)
debug_rtt_read       read SEGGER RTT output
debug_rtt_write      send text to the RTT down-buffer (target CLI)
```

## Demo: an RPLC board on STM32F765

![gif](https://raw.githubusercontent.com/BareMetalTestLab/vscode-bm-debug-mcp-extension/main/docs/demo.gif)

## A real-world case

Anyone who has ever tuned PID coefficients knows what a tedious job it is. In my case, the coefficients were stored in the motor driver configurations.

I added a few commands to the RTT CLI for interacting with the drivers and simply told the agent: "Tune the PID coefficients."

For the next 15 minutes, the agent experimented on its own: it changed the coefficients, ran the motors, watched the results, and adjusted the parameters.

In the end, it not only found suitable values, but also discovered that one of the motors behaved noticeably differently from the others given identical coefficients.

The agent suggested that the problem might be not in the PID settings but in a mounting defect on one of the motors (and it turned out to be true).

Two birds with one stone, basically.

By the way, if the coefficients lived in RAM, the agent could have tweaked them directly in memory without rewriting the driver configurations.

## Limitations

To be fair:

- **Localhost, no authentication.** This is a tool for local development. It binds to 127.0.0.1 only, but there is no token — don't expose it to the network. That said, if you run the GDB server remotely and want to debug against it, the agent can connect to it — you just need to tell it the IP where the GDB server is running.
- **Out-of-the-box RTT — J-Link only.** Auto-connect knows about port 19021 of JLinkGDBServer. openocd/BMP also serve RTT over TCP — connect manually via `debug_rtt_connect {port}`; it isn't discovered automatically.
- **One VS Code window = one port.** A stable port in the 7800-7899 range is derived per project; two windows with the same project don't conflict, but "many agents per window" wasn't a design goal.
- No watchpoints or "edit and continue" — haven't needed them yet. (Conditional breakpoints are supported: conditions, hit counts, and logpoints.)

## Give it a try

Marketplace: [Bare Metal Debug MCP](https://marketplace.visualstudio.com/items?itemName=BareMetalTestLab.vscode-bm-debug-mcp) (search for "Bare Metal Debug MCP").

Using it with Claude Code comes down to one file in the project root — `.mcp.json` (the extension creates it for you, but here is what it looks like):

```json
{
  "mcpServers": {
    "debug-bridge": {
      "type": "http",
      "url": "http://127.0.0.1:7819/mcp"
    }
  }
}
```

`NB! you will need to add it to .gitignore`

The port is stable per project, so registration is a one-time thing. From there, open the project in VS Code, plug in the probe, and tell the agent: "debug why X". It will call `debug_status` itself, launch the config itself, set the breakpoints itself — while you watch the same thing in your editor.
