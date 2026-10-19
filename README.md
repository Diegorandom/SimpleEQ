# SimpleEQ — a JUCE EQ plugin

A parametric EQ built with C++ and JUCE: a live filter graph, parameters attached to the audio processor, and a custom editor drawn with `juce::Path`.

![UI](UI.png)

**Inside**

- `Source/` — `PluginProcessor` (parameters + DSP), `PluginEditor`, filter-graph component
- `SimpleEQ.jucer` — Projucer project (VST3 / AU / standalone)
- `simpleEQ.filtergraph` — Projucer filter-graph export

**Build:** open `SimpleEQ.jucer` in Projucer, export to Xcode (macOS) or Visual Studio (Windows), build the VST3/AU target.

**Context:** a learning project, not a product. The production work — three commercial plugins for macOS and Windows, and the licensing platform behind them — is at [Casa Occidente](https://casaoccidente.com).
