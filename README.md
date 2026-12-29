# Hekate demo · Who calls the tool?

**Design walkthrough.** The application has not been built. Follow one question through five sequence diagrams before implementing the [downstream demo](https://github.com/black-belt-badger/hekate/issues/32).

> What is the first filing EDGAR lists for Starbucks, CIK 0000829224?

The model can propose `latest_filing({"cik":"0000829224"})`. That proposal contains a function name and arguments. Only the application can decide to act on it. The model learns the filing from the result that the host sends back.

| Read in order | What changes? | Place in this project |
| --- | --- | --- |
| [1. Direct tools](#1-direct-tools) | The CLI runs a local function. | First runnable comparison |
| [2. MCP alone](#2-mcp-alone) | A client talks to a separate server. No model is needed. | Protocol exercise |
| [3. Ollama with MCP](#3-ollama-with-mcp) | The CLI coordinates both conversations. | Recommended design |
| [4. On-demand discovery](#4-on-demand-discovery) | The model first asks which tools are available. | Optional design study |
| [5. Managed MCP](#5-managed-mcp) | Another runtime owns the MCP client. | Comparison only |

Read time from top to bottom. Blue boxes belong to the application, amber marks inference, and green marks the executor. A dashed arrow returns information. A **break** box ends that path when its condition holds. The numbers label steps in a drawing. They are separate from request IDs.

## 1. Direct tools

The CLI sends [Ollama a chat request](https://docs.ollama.com/api/chat) with the question and a `tools` array describing permitted functions. It sends a schema, without Haskell code or SEC data. A tool-capable model can return zero, one or several proposals.

![The CLI asks Ollama, validates a proposed call, reads EDGAR locally and sends the result back](diagrams/01-direct.svg)

[PlantUML source](diagrams/01-direct.puml)

The native endpoint is `POST /api/chat`. Ollama also provides an [OpenAI-compatible endpoint](https://docs.ollama.com/api/openai-compatibility) at `POST /v1/chat/completions`. The demo will use the native endpoint through the Haskell Ollama packages. Keep the two message formats separate.

**What does “require the model to use a tool” mean?** In this exercise the host accepts exactly one matching structured proposal. A correct-looking answer without a call fails. The host checks the function, CIK and limits before doing any work. If it proceeds, it keeps the assistant call in the conversation, appends the corresponding tool result and asks for the final answer. The host checks the facts and renders the source link from the observed result. See the [tool-calling examples](https://docs.ollama.com/capabilities/tool-calling).

**Try predicting the outcome.** If the first assistant message guesses the right accession without a call, how many EDGAR requests should appear in the trace? Zero. The run is unverified.

## 2. MCP alone

The host knows which server it is allowed to start. For this demo that is a local executable connected over [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio). Discovery happens **inside that connection**. It does not search the machine or the internet for servers.

![A Hekate client discovers the tools capability, lists the filing tool and calls it without Ollama](diagrams/02-mcp-only.svg)

[PlantUML source](diagrams/02-mcp-only.puml)

| Question | Answer on the wire |
| --- | --- |
| Can this server offer tools? | Its capabilities include `tools`. |
| What tools are available and what do they take? | `tools/list` returns declarations with names, descriptions and schemas. Follow a returned cursor when present. |
| Will you run this particular tool? | `tools/call` carries a name and arguments. Match its response by JSON-RPC ID and check for a tool error. |

The [November 2025 profile](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) starts with `initialize` and an ID-less `notifications/initialized`. Hekate’s July 2026 profile uses `server/discover` and dated request metadata. [July versioning](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) also permits modern peers to skip that discovery request in some circumstances. The diagrams show [Hekate’s actual profiles](https://github.com/black-belt-badger/hekate/blob/956ed3181445225a1c7a3b2398b4ba83a505a3e4/docs/user/operations.md#2-what-a-remote-client-can-ask-the-hekate-server).

A user clicking a button, a deterministic test or a model can motivate an invocation. [MCP tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) leave that interaction design to the host. A pure protocol exercise proves the client and server work together. It cannot establish that a model requested anything.

## 3. Ollama with MCP

The CLI is both an HTTP client of Ollama and an [MCP host](https://modelcontextprotocol.io/docs/learn/architecture). It contains a Hekate MCP client. The EDGAR publisher is a separate Haskell process. Ollama only needs the function description, its arguments and the result.

![The host checks a declaration, offers it to Ollama, approves a proposal, runs the MCP tool and verifies the answer](diagrams/03-combined.svg)

[PlantUML source](diagrams/03-combined.puml)

The host already knows the CIK and requested count. Hekate’s [`withReviewed`](https://github.com/black-belt-badger/hekate/blob/956ed3181445225a1c7a3b2398b4ba83a505a3e4/packages/hekate-client/src/Hekate/Client.hs#L103-L129) starts from a typed request. Check the matching server declaration, expose the permitted function to Ollama and authorize only a proposal matching that reviewed choice. A changed offer stops the run. The drawing shows a second listing for revalidation. Observe actual listings independently of the single business call.

**What proves the call happened?** Correlate the structured assistant proposal, host decision, outbound call, server handler, source observation, matching response, tool message and final checked fields under one run ID. Keep the model call ID, if supplied, distinct from the JSON-RPC ID. Label a host-assigned ID. Only the server reads EDGAR in this mode. Record cleanup separately. A lost reply after dispatch leaves execution uncertain. Do not retry automatically.

Use one controlled change to teach causality. Change the accession and document link coherently in a labelled synthetic fixture while keeping the prompt fixed. The checked answer must change. A guessed or stale answer fails even when it sounds convincing. Avoid publishing contact headers, private model reasoning or full SEC responses.

## 4. On-demand discovery

![Ollama requests a host helper, then requests one of the returned tools on a later turn](diagrams/04-on-demand.svg)

[PlantUML source](diagrams/04-on-demand.puml)

An app can initially offer a helper such as `find_filing_tools`. If the model requests it, the host uses its configured MCP client, checks the declarations, returns a filtered result and supplies the selected function definitions on the next model turn. A third turn produces the answer after execution. The helper is an application convention. MCP still uses ordinary discovery, listing and invocation.

This approach can reduce the initial tool menu for a large catalogue. It adds a model turn and a new failure path. For a known CIK and one selected tool, start with host-led discovery. A useful comparison is [deferred tool search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) in other runtimes.

## 5. Managed MCP

![An MCP-aware service coordinates the model, approval and an MCP client on behalf of the application](diagrams/05-managed.svg)

[PlantUML source](diagrams/05-managed.puml)

Some runtimes provide their own MCP client. For example, the [OpenAI Responses API](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) supports remote MCP servers and reports listing and invocation events. A remote runtime needs a supported connection to its server. It cannot open the CLI’s local child-process pipes by being told a file name.

The [Ollama native chat request](https://github.com/ollama/ollama/blob/9866e30ad541368fd4bd264ce508aa2bdc87e052/api/types.go#L140-L179) takes tools and messages. It has no field for configuring an MCP connection. A local app or bridge can combine Ollama with an MCP client. Identify that component explicitly when deciding who controls execution and what evidence you can inspect.

## What is possible, and what should we build?

- **Build first** — direct execution, a model-free protocol check, then the combined host-led flow. Keep the question, CIK, result checks and data fixtures comparable.
- **Possible extension** — add model-requested discovery when there are enough tools to make selection an interesting exercise. Keep the available servers and permitted functions under host control.
- **Possible but poor teaching design** — ask the model to produce raw JSON-RPC or give it a generic relay. A program still has to connect, validate, correlate messages and handle failures. This mixes transport details with the model’s task and obscures the decision to run a specific business function.
- **Different direction** — [MCP sampling in November](https://modelcontextprotocol.io/specification/2025-11-25/client/sampling) lets a server ask a supporting client for model inference. That does not turn Ollama into an MCP client. Hekate’s filing example does not need sampling.

## Repository boundary

This repository owns the proposed executables, docs, diagrams, fixtures, demo dependencies and downstream tests. Use only public packages from pinned Hekate candidate archives or verified releases. A clean checkout must work without Hekate source or a sibling repository. Real library gaps belong in separate Hekate issues. The [design review](https://github.com/black-belt-badger/hekate/issues/42) and [library review](https://github.com/black-belt-badger/hekate/issues/20) gate implementation.

## Render the diagrams

From the repository root, with Docker and the pinned [PlantUML](https://plantuml.com/sequence-diagram) image already available, run the following command to regenerate the five SVGs.

```sh
image=plantuml/plantuml@sha256:88e00271ee81ad30adef459fe640977f30a66d8049239465580c986247753ed5
for file in diagrams/*.puml; do
  docker run --rm -i --platform linux/amd64 --network none "$image" -charset UTF-8 -failfast2 -nometadata -tsvg -pipe < "$file" > "${file%.puml}.svg"
done
```

Review the diagrams alongside their sources. The messages illustrate intended behavior and are not captured transcripts.
