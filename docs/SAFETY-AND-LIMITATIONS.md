# Safety and scope

## What can go wrong
- **Generated scenes run as Python inside Blender.** The model never writes code or numbers: it answers in words and the app's compiler writes the tool calls from a fixed tool set
  (see [DSL.md](DSL.md); unknown arguments are ignored). Blender still runs with the permissions of the user who starts it. Use a scratch session, do not run it where Blender can touch
  important files, and keep the MCP and live ports on localhost.
- **Resource use.** The tools can build large meshes (arrays, subdivision, booleans). The live add-on removes modifiers and objects that would push a scene past 100,000 faces per
  object or 400,000 in total.
- **No refusal training.** Content is limited by what the tools can express.
- **What "checked" means.** The scene satisfied the requested things, counts and sizes.

## Scope and measured results (0.2)
| What | Result | Where |
|---|---|---|
| 180-request yardstick | 23.3 % fully correct, 75.0 % usable (0.1: 28.3 % / 88.9 %); one run | [BENCHMARKS.md](BENCHMARKS.md) section 1 |
| Animation requests on the yardstick | 20 of 37 moved things as asked | same |
| Follow-up edits that add a new thing to a built scene | 14 of 30 changed the scene | same |
| Word edits, held-out change requests | 85.4 % of 726 did the change asked for | [BENCHMARKS.md](BENCHMARKS.md) section 2b |
| Lights, cameras and text | from a plain request a look-alike object is built (an animation that names a camera or a light gets a real one); from 0.2.2 a change to a built scene can add a camera, a light or a text | [FAQ.md](FAQ.md) |
| General tool calling | trained for Blender scenes; 0.1 scored 49.25 % on BFCL v4 simple_python | [BENCHMARKS.md](BENCHMARKS.md) section 3 |
| Tool set | 26 Blender tools: scene building, modifiers, materials, keyframes, geometry-node presets | [DSL.md](DSL.md) |
| Language and platform | English requests (in a small test, simple requests in four other languages were built right 8 times in 12; voice input in English or, with `--voice-lang multi`, many languages); Blender 5.2 LTS verified; serve with a context of 8,192 tokens | [USAGE.md](USAGE.md) |

## Responsible use
Do not present generated scenes as manually crafted work if that matters in your setting, and check licences of any asset you combine with them.
Report vulnerabilities as described in [SECURITY.md](../SECURITY.md).
