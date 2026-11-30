# Agent Evidence Kit

English · [简体中文](README.zh-CN.md)

When an MCP server stops working after a config change or a streamed reply cuts off, turn the configuration or captured stream into a card you can attach to a bug report. It shows the fields or events a maintainer needs while keeping commands, credentials and reply text on your machine.

## Try a stream with a missing end marker

From the root of a source checkout, run this built-in sample with Python 3.11 or newer. The CLI uses only the standard library and works offline.

```sh
python -m agent_evidence_kit stream demo --case finish-only --format md --lang en
```

The Markdown card reports `FINISH_WITHOUT_DONE` with the following evidence.

```text
- finish evidence: yes
- [DONE] evidence: none
- events: 2
```

The capture contains a finish event and ends before a `[DONE]` marker appears. Exit code `1` flags the finding for review. A second capture can help narrow down where the marker went missing.

## Check a file

**Compare two streams.** Use saved Chat Completions SSE captures (`.sse` or `.txt`, up to 8 MiB each). With the two fixtures below, both streams report `finish_reason` of `stop`. Only the baseline contains `[DONE]`. The comparison returns `1` for the observed difference.

```sh
python -m agent_evidence_kit stream compare --baseline examples/demo-stream-normal.sse --candidate examples/demo-stream-finish-only.sse --format md --lang en
```

![Stream evidence card showing the captured events alongside a normal sample](docs/screenshots/en-stream-dark.png)

**Inspect an MCP config.** Use a JSON or TOML file up to 256 KiB. In this example the `type` and `transport` declarations disagree. The card labels the service `server-1`, reports `TRANSPORT_CONFLICT` and points you to the declarations to check. The check reads the file locally and never runs its commands.

```sh
python -m agent_evidence_kit config --input examples/demo-transport-conflict.toml --format md --lang en
```

![Config evidence card with an anonymous service, field types and findings](docs/screenshots/en-config-light.png)

Replace the example paths with your own, or use `--format json` for structured output. For a single capture, use `stream --input` with the same output options. [Sample files](examples)

## Preview a card before sharing

In an activated Python 3.11+ virtual environment, run these commands from the repository root. Installation may download dependencies. The package includes the built web interface.

```sh
python -m pip install -e ".[web]"
python -m agent_evidence_kit web
```

The browser opens a local workspace (normally `http://127.0.0.1:7411`). Choose a sample, paste text or drop a file. Analysis stays on this machine, requires no API key and sends no telemetry. Raw input is visible in the input box and used in temporary parse memory. The local service keeps only the structural result in memory.

Preview the Markdown or JSON before copying or downloading it. Even service counts, transport types and event order can disclose details of your setup. **Clear** reports whether the local session results were removed. Clipboard contents and downloaded files stay with you.

## Development and reporting

Source version 0.2.0 is an experimental candidate. The contributor guide covers core and browser tests, frontend builds and package checks. To refresh the README images, use the screenshot script. [Contributing](CONTRIBUTING.md) · [Screenshot script](scripts/capture_screenshots.py) · [Maintainer guide](docs/MAINTAINING.md)

Use a synthetic example in public issues. Report vulnerabilities privately through the security policy. [Issue tracker](https://github.com/xiaofeilovecoding/agent-evidence-kit/issues) · [Security policy](SECURITY.md)

© 2026 Agent Diagnostic Card contributors. [MIT license](LICENSE) · [Frontend third-party licenses](frontend/public/THIRD_PARTY_LICENSES.txt)
