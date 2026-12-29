# Hekate demo · Who calls the tool?

**Design for review.** This repository will exercise [Hekate](https://github.com/black-belt-badger/hekate) as a separate consumer. The commands below describe the [planned application](https://github.com/black-belt-badger/hekate/issues/32). There is no runnable demo yet.

> Which filing does EDGAR list first for Starbucks, CIK 0000829224?

The model can suggest `latest_filing({"cik":"0000829224"})`. Who decides whether to run it? Who talks to the server? Who reads EDGAR? Follow the same question through the diagrams and look for the **one source read** in each successful lookup.

## Choose a route

| CLI choice | Who chooses the action? | Who speaks MCP? | Who reads the source? |
| --- | --- | --- | --- |
| [Ask directly](#1-direct-tools) | Model proposes, CLI approves | Nobody | Local function |
| [Inspect](#2-mcp-alone) | User selects a tool to inspect | CLI via Hekate | Nobody |
| [Call](#2-mcp-alone) | User approves a lookup | CLI via Hekate | Local server |
| [Ask via MCP](#3-ollama-with-mcp) | Model proposes, CLI approves | CLI via Hekate | Local server |
| [Ask via managed MCP](#5-managed-mcp-over-https) | Model proposes, CLI approves | OpenAI Responses | Hekate server via [HTTPS](#5-managed-mcp-over-https) or [a private tunnel](#7-managed-mcp-through-a-private-tunnel) |

The two application-driven AI routes work with **Ollama local, Ollama Cloud or OpenAI**. [Diagram 6](#6-openai-function-calls) shows exactly what changes on the model side for OpenAI. [Diagram 4](#4-on-demand-discovery) adds an optional search turn.

```sh
hekate-filings inspect --via mcp --provider none --cik 829224 --protocol 2025-11-25
hekate-filings call --via mcp --provider none --cik 829224 --source recorded
hekate-filings ask --via direct --provider ollama-local --cost free --model "$LOCAL_MODEL" --cik 829224
hekate-filings ask --via mcp --provider ollama-cloud --cost paid --model "$CLOUD_MODEL" --cik 829224
hekate-filings ask --via mcp --provider openai --cost paid --model "$OPENAI_MODEL" --cik 829224
hekate-filings ask --via managed-mcp --connect tunnel --provider openai --cost paid --model "$OPENAI_MODEL" --cik 829224
```

**Inference and data are separate choices.** The default `--cost free` permits no hosted inference. A local run needs a local model and [cloud disabled in Ollama](https://docs.ollama.com/faq#how-do-i-disable-ollamas-cloud-features). A loopback address alone can still route to the cloud. `--cost paid` permits the selected hosted provider within the run limits. Never switch providers or download a model implicitly. [Ollama Cloud](https://ollama.com/pricing) can meter usage even on a zero-dollar subscription. [OpenAI API billing](https://help.openai.com/en/articles/9039756-billing-settings-in-chatgpt-vs-platform) is separate from ChatGPT.

`--source recorded` reads a saved excerpt. Its first row is a 10-K filed on 2025-11-14, accession `0000829224-25-000114`. This makes no claim about today's filings. `--source live` opts into one [SEC submissions](https://www.sec.gov/search-filings/edgar-application-programming-interfaces) lookup with an identifying user agent. A hosted model can still cost money with recorded data. For a managed server, verify its configured source before approving a call.

Read each diagram from top to bottom. Dashed arrows carry replies. A **break** ends that path. The step numbers are for reading the diagram only.

## 1. Direct tools

The CLI sends [Ollama](https://docs.ollama.com/api/chat) the question and one permitted function schema at `POST /api/chat`. The model can ask for a call by name and arguments. Only the CLI has the code to run it here.

![Ollama proposes a call, the CLI runs a function and returns the filing](diagrams/01-direct.svg)

[PlantUML source](diagrams/01-direct.puml) · [Ollama tool calling](https://docs.ollama.com/capabilities/tool-calling)

The CLI checks the name, CIK and requested count. It keeps the assistant call in history, appends the tool result and asks for the answer. A correct guess without a structured call fails this exercise. Even an empty or wrong proposal must leave the source untouched.

## 2. MCP alone

The host starts a configured server over [stdio](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio). Discovery concerns that server. The host already knows where to find it.

![A Hekate client inspects a declaration and optionally calls the tool without a model](diagrams/02-mcp-only.svg)

[PlantUML source](diagrams/02-mcp-only.puml) · [Hekate protocol profiles](https://github.com/black-belt-badger/hekate/blob/956ed3181445225a1c7a3b2398b4ba83a505a3e4/docs/user/operations.md#2-what-a-remote-client-can-ask-the-hekate-server)

1. **Capability** answers “Can this server offer tools?” The [November profile](https://modelcontextprotocol.io/specification/2025-11-25/basic/lifecycle) uses `initialize` and `notifications/initialized`. Hekate uses `server/discover` with its [July profile](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning).
2. **Listing** answers “What tools are available and what do they take?” Follow `tools/list` cursors as needed. Verify the declaration for the requested filing operation. The `inspect` command stops here.
3. **Invocation** asks “Will you run this tool with these arguments?” The `call` command requires a decision. Match the `tools/call` reply by JSON-RPC ID and check the tool outcome.

## 3. Ollama with MCP

The CLI coordinates two conversations. It talks to Ollama over HTTP and to the publisher through its own [MCP client](https://modelcontextprotocol.io/docs/learn/architecture). This is the recommended starting point for an AI application using Hekate.

![The host checks a declaration, offers it to Ollama, approves a proposal, calls the server and checks the answer](diagrams/03-combined.svg)

[PlantUML source](diagrams/03-combined.puml) · [Hekate withReviewed](https://github.com/black-belt-badger/hekate/blob/956ed3181445225a1c7a3b2398b4ba83a505a3e4/packages/hekate-client/src/Hekate/Client.hs#L103-L129)

The CLI knows the issuer and count. It reviews the matching declaration, offers one function and checks the proposal against the original choice. A changed offer stops the run. A second listing rechecks the offer. Only the server reads EDGAR. Ordinary Ollama chat has no setting for a provider-managed MCP connection.

## 4. On-demand discovery

![The model requests a host search, then asks to use one of the returned functions](diagrams/04-on-demand.svg)

[PlantUML source](diagrams/04-on-demand.puml) · [Optional experiment](https://github.com/black-belt-badger/hekate/issues/48)

For a known filing question, offer one filing tool. For a broader assistant, first offer `find_tools`. If the model requests EDGAR, search the approved catalogue and include only the selected schemas on the next turn. Keep Alpaca and Finnhub out of the prompt. A search result still needs authorization before use.

A few very long schemas can consume more context than many short ones. Measure request bytes, [context](https://docs.ollama.com/context-length), selection accuracy, latency and cost. [OpenAI tool search](https://developers.openai.com/api/docs/guides/tools-tool-search) can defer loading descriptions on supported models. Client-side search can also keep the full catalogue out of the initial HTTP request.

## 5. Managed MCP over HTTPS

![OpenAI lists the tools at an HTTPS server, seeks approval, then calls the server](diagrams/05-managed.svg)

[PlantUML source](diagrams/05-managed.puml) · [Responses MCP tools](https://developers.openai.com/api/docs/guides/tools-connectors-mcp)

With `--connect https`, the CLI specifies a reviewed `server_url`. OpenAI runs the MCP client. The model chooses a tool, the CLI checks the proposed action and the provider sends the approved request. Use a reachable, authenticated Streamable HTTP service. A local stdio process needs an adapter or the tunnel below. No particular hosting vendor is required.

This capability depends on the API. [OpenAI Responses](https://developers.openai.com/api/docs/guides/migrate-to-responses), [Anthropic Messages](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) and [Gemini Interactions](https://aistudio.google.com/docs/function-calling#mcp) each document managed MCP. Their connection options and approval mechanisms differ. Only OpenAI is planned for this route.

## 6. OpenAI function calls

![OpenAI proposes a function call and the CLI chooses the configured local execution path](diagrams/06-responses.svg)

[PlantUML source](diagrams/06-responses.puml) · [Responses function calling](https://developers.openai.com/api/docs/guides/function-calling)

The simplest way to add OpenAI is to keep execution in the CLI. Receive a `function_call`, execute the authorized local function or Hekate request and return `function_call_output` with the same `call_id`. Preserve the required conversation context. The provider needs no route to the machine. The question, tool definition, arguments and returned facts still cross the provider boundary.

## 7. Managed MCP through a private tunnel

![The local tunnel client polls OpenAI, relays approved work to Hekate and posts the result back](diagrams/07-tunnel.svg)

[PlantUML source](diagrams/07-tunnel.puml) · [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels)

With `--connect tunnel`, a separate local client opens outbound HTTPS to OpenAI. It polls for work, relays requests to a private stdio or HTTP server and returns replies. The CLI supplies `tunnel_id`. This route needs organization permissions, a running tunnel client and a compatible server. It needs no public inbound listener. The provider still sees the tool data.

For both managed routes, review `mcp_list_tools`, match `mcp_approval_request` to `mcp_approval_response` and verify the resulting `mcp_call` against the server's own record. Record the actual protocol version. A provider run cannot demonstrate coverage of our local Hekate client.

## How can we tell it worked?

Follow one run from proposal or user choice through approval, execution, source observation, return and checked facts. Use distinct identifiers for the provider call and JSON-RPC exchange. A missing reply after dispatch leaves the outcome uncertain. Do not retry automatically. Record cleanup separately.

Keep the question fixed and change the accession and document link in a labelled synthetic fixture. The verified answer must follow the changed evidence. A guessed or stale answer fails. Publish only bounded, redacted observations.

**Could the model write JSON-RPC?** In a paper example the model might suggest `latest_filing(cik)` and Hekate would choose the request ID. Alternatively the model might propose `tools/call` with its own ID of 7. That ID might already belong to a pending request. The host still has to check the declaration and consent, allocate the real ID and handle the reply. [This design note](https://github.com/black-belt-badger/hekate/issues/49) stays on paper.

## Render the diagrams

From the repository root, with Docker and the pinned [PlantUML](https://plantuml.com/sequence-diagram) image already available, run the following command to regenerate the seven SVGs.

```sh
image=plantuml/plantuml@sha256:88e00271ee81ad30adef459fe640977f30a66d8049239465580c986247753ed5
for file in diagrams/*.puml; do
  docker run --rm -i --platform linux/amd64 --network none "$image" -charset UTF-8 -failfast2 -nometadata -tsvg -pipe < "$file" > "${file%.puml}.svg"
done
```

Review the diagrams alongside their sources. The messages illustrate intended behavior and are not captured transcripts.
