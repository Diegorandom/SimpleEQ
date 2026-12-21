# SimpleEQ — a JUCE EQ plugin

A parametric EQ built with C++ and JUCE: a live filter graph, parameters attached to the audio processor, and a custom editor drawn with `juce::Path`.

![UI](UI.png)

**Inside**

- `Source/` — `PluginProcessor` (parameters + DSP), `PluginEditor`, filter-graph component
- `SimpleEQ.jucer` — Projucer project (VST3 / AU / standalone)
- `simpleEQ.filtergraph` — Projucer filter-graph export

**Build:** open `SimpleEQ.jucer` in Projucer, export to Xcode (macOS) or Visual Studio (Windows), build the VST3/AU target.

**Context:** a learning project, not a product. The production work — three commercial plugins for macOS and Windows, and the licensing platform behind them — is at [Casa Occidente](https://casaoccidente.com).

## Community

This is the official Casa Occidente Plugins Discord server, run by Diego Ortega, who makes the plugins.
Use it for questions, bug reports and release news: [Join the Discord](https://discord.gg/2gS79N9pu4).

What to expect: plugin updates, occasional discount codes and direct replies. No DMs. Joining is free and optional. Leave anytime.
