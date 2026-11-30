# 0001. Agent tool calling instead of a single prompt

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

The service answers an incident question with evidence it does not hold at request time:
metrics, logs, the runbook, deployment history and provider health. A single prompt forces
the caller, or a fixed collector inside the service, to gather all of it first and paste it
in — every question pays for every source and the model cannot narrow what it reads. The
rejected shapes were that static pipeline and a third-party agent framework.

## Decision

Expose the evidence sources as function tools and let the model choose. `tools_schema`
(`app/main.py` 191–266) declares five tools with typed JSON argument schemas:
`search_sre_manual`, `query_prometheus_metrics`, `query_loki_logs`, `query_git_history`,
`query_aws_health`. `/ask` sends the system prompt and question with that schema,
`tool_choice="auto"` and `temperature=0.1`, to `llama-3.3-70b-versatile` via Groq
(319–326). When the reply carries `tool_calls`, `execute_tool` dispatches on the function
name (176–189), each result is appended as a `role: "tool"` message with its
`tool_call_id`, and a second completion without `tools` writes the answer (347–352).
Unknown names return `"Tool {name} not found."` instead of raising; the response reports
a `tool_used` flag.

Only `search_sre_manual` reaches real infrastructure (pgvector over asyncpg). The other
four return constant JSON, so this record covers the interface and the dispatch, not
backend fidelity.

## Consequences

### Positive

- Evidence is pulled on demand: a metrics question pays for neither a log query nor a
  vector search, and the model can react to how the incident is worded.
- Each tool declares a schema, so the model must emit JSON matching required fields, and
  dispatch is a five-branch match that fails soft rather than throwing.
- Results stay structured (`status`, `data`, `values`) instead of being paraphrased by the
  server before the model sees them.
- Swapping a simulated backend for a real client is local to one function; schema,
  dispatch and the `/ask` flow are unchanged.
- `tool_used` makes "did it consult anything" visible in the response body.

### Negative

- At least two sequential Groq completions per tool-using request, and returned calls run
  serially in one `for` loop (332–344), so three calls are three sequential executions.
- Cost accounting is partial: the FinOps block (357–361) reads `usage` only from the
  second completion, so the first call's tokens are invisible to it.
- Routing is not deterministic at `temperature=0.1`. The tests sidestep it by calling
  tool functions directly (`app/tests/test_agent.py` 41–59), never exercising dispatch.
- Exactly one tool round: after results are appended there is no further call with
  `tools`, so the model cannot follow a result with a second query. `README.md` 111–115
  describes a chained sequence the code does not perform.
- Tool functions are synchronous and called from the async handler, so a blocking HTTP
  client in a real backend would stall the event loop; only the Groq calls are offloaded.

## Alternatives considered

1. **Single prompt with pasted context.** The caller supplies metrics and logs, or the
   service fetches everything per request; irrelevant context competes with the question.
2. **Fixed evidence pipeline.** Always query all sources, one completion, no tools.
   Simpler and testable end to end, but the model cannot ask for more afterwards.
3. **Agent framework (LangChain/LlamaIndex).** Replaces a five-branch `if/elif` and one
   schema list with a dependency plus its message and callback abstractions.

## References

- `app/main.py`
- `app/tests/test_agent.py`
- `README.md`
- `docs/sre_runbook_oom.md`
