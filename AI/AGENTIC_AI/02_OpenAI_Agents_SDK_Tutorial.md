# OpenAI Agents SDK – Text Tutorial  
## AI Engineer Agentic Track: The Complete Agent & MCP Course

This tutorial teaches the **OpenAI Agents SDK** section (Days 1–5): async Python, Agent/Runner/Trace, tools, handoffs, multi-model integration, guardrails, and deep research. All code below is self-contained; use your own `.env` for API keys.

---

## Table of Contents

1. [Async Python: Foundation for the SDK](#1-async-python-foundation-for-the-sdk)
2. [OpenAI Agents SDK: Agent, Runner, Trace](#2-openai-agents-sdk-agent-runner-trace)
3. [Creating, Tracing, and Running Agents](#3-creating-tracing-and-running-agents)
4. [Vibe Coding Tips for LLM-Assisted Development](#4-vibe-coding-tips-for-llm-assisted-development)
5. [Tools with the SDK: `@function_tool`](#5-tools-with-the-sdk-function_tool)
6. [Concurrent LLM Calls with Asyncio](#6-concurrent-llm-calls-with-asyncio)
7. [Agents as Tools: Hierarchical Systems](#7-agents-as-tools-hierarchical-systems)
8. [Handoffs vs Agents-as-Tools](#8-handoffs-vs-agents-as-tools)
9. [Sales Automation: From Function Calls to Autonomy](#9-sales-automation-from-function-calls-to-autonomy)
10. [Multi-Model Integration (Gemini, DeepSeek, Groq)](#10-multi-model-integration-gemini-deepseek-groq)
11. [Structured Outputs with Pydantic](#11-structured-outputs-with-pydantic)
12. [Guardrails: Input Guardrails](#12-guardrails-input-guardrails)
13. [Web Search Tool and Search Agent](#13-web-search-tool-and-search-agent)
14. [Planner Agent with Structured Outputs](#14-planner-agent-with-structured-outputs)
15. [End-to-End Research Pipeline with Async](#15-end-to-end-research-pipeline-with-async)
16. [Deep Research: Parallel Searches with Asyncio](#16-deep-research-parallel-searches-with-asyncio)
17. [Modular Research System with Gradio UI](#17-modular-research-system-with-gradio-ui)
18. [Deploying with Gradio and Hugging Face Spaces](#18-deploying-with-gradio-and-hugging-face-spaces)
19. [Summary Checklist](#19-summary-checklist)

---

## 1. Async Python: Foundation for the SDK

The OpenAI Agents SDK uses **async** for running agents. You need to be comfortable with:

- **`async def`** and **`await`**: async functions must be awaited; calling them without `await` returns a coroutine and does not run the code.
- **`asyncio.gather`**: Run multiple async operations in parallel instead of one-by-one.
- **Running async from sync**: Use `asyncio.run(my_async_function())` in a script, or in Jupyter you can use top-level `await` if your environment supports it.

**Minimal async pattern:**

```python
import asyncio

async def do_work():
    print("Starting")
    await asyncio.sleep(1)  # Simulate I/O
    print("Done")

# Sequential (slow):
async def sequential():
    await do_work()
    await do_work()
    await do_work()

# Parallel (fast):
async def parallel():
    await asyncio.gather(do_work(), do_work(), do_work())

# From a normal script:
asyncio.run(parallel())
```

**Why it matters:** `Runner.run(agent, input)` is async. Running several agents in parallel uses `asyncio.gather(Runner.run(...), Runner.run(...), ...)` so multiple LLM calls don’t block each other.

---

## 2. OpenAI Agents SDK: Agent, Runner, Trace

Three core concepts:

| Concept | Role |
|--------|------|
| **Agent** | Has `name`, `instructions`, `model`, and optionally `tools`, `handoffs`, `output_type`. You create it once and reuse it. |
| **Runner** | Runs an agent: `Runner.run(agent, input)` is async and returns a result with `final_output` (and optionally `final_output_as(YourModel)` for structured output). |
| **trace** | Context manager that sends a trace to OpenAI so you can inspect the run at [platform.openai.com/traces](https://platform.openai.com/traces). |

**Install:** Use the same environment as the course; the package is typically `openai-agents` or similar (check course setup). Load env and create a client as needed.

```python
from dotenv import load_dotenv
from agents import Agent, Runner, trace

load_dotenv(override=True)
```

---

## 3. Creating, Tracing, and Running Agents

**Create an agent:** Pass at least name, instructions, and model (string or a model object for non-OpenAI backends).

```python
agent = Agent(
    name="Jokester",
    instructions="You are a joke teller",
    model="gpt-4o-mini"
)
```

**Run and trace:** Use `trace("...")` and `await Runner.run(agent, prompt)`. In a notebook with top-level `await`:

```python
with trace("Telling a joke"):
    result = await Runner.run(agent, "Tell a joke about Autonomous AI Agents")
    print(result.final_output)
```

In a script, wrap in an async function and use `asyncio.run()`:

```python
async def main():
    with trace("Telling a joke"):
        result = await Runner.run(agent, "Tell a joke about Autonomous AI Agents")
        print(result.final_output)

asyncio.run(main())
```

**Streaming:** For token-by-token output you can use `Runner.run_streamed` and iterate over `stream_events()` (e.g. filter for `ResponseTextDeltaEvent` and print `event.data.delta`).

---

## 4. Vibe Coding Tips for LLM-Assisted Development

- **Describe intent clearly** in instructions and prompts so the LLM can generate or refactor code correctly.
- **Iterate in small steps**: get one agent working, then add tools/handoffs.
- **Use the trace**: Inspect [platform.openai.com/traces](https://platform.openai.com/traces) to see tool calls, handoffs, and model reasoning.
- **Keep tools focused**: One clear responsibility per tool; good docstrings become tool descriptions.
- **Test with simple inputs** before complex workflows (e.g. “write a cold email” before full sales pipeline).

---

## 5. Tools with the SDK: `@function_tool`

You no longer write JSON tool definitions or a big `handle_tool_calls` if/elif. Decorate a function with **`@function_tool`**; the SDK turns it into a tool (name, description, parameters) from the function signature and docstring.

**Example – send email (e.g. with SendGrid):**

```python
from agents import Agent, Runner, trace, function_tool
from typing import Dict
import os
# Optional: import sendgrid and Mail, Email, To, Content

@function_tool
def send_email(body: str) -> Dict[str, str]:
    """Send out an email with the given body to all sales prospects"""
    # sg = sendgrid.SendGridAPIClient(api_key=os.environ.get("SENDGRID_API_KEY"))
    # from_email = Email("you@example.com")
    # to_email = To("recipient@example.com")
    # content = Content("text/plain", body)
    # mail = Mail(from_email, to_email, "Sales email", content).get()
    # sg.client.mail.send.post(request_body=mail)
    return {"status": "success"}
```

**Attach tools to an agent:**

```python
agent = Agent(
    name="Sales Agent",
    instructions="You write cold emails. When ready, use send_email to send the best one.",
    tools=[send_email],
    model="gpt-4o-mini"
)
result = await Runner.run(agent, "Write and send a cold sales email")
```

---

## 6. Concurrent LLM Calls with Asyncio

Run **multiple agents in parallel** with `asyncio.gather` so they don’t wait on each other.

**Example – three different “sales” agents, then pick the best:**

```python
import asyncio
from agents import Agent, Runner, trace

instructions1 = "You are a professional sales agent. You write serious, formal cold emails."
instructions2 = "You are a witty sales agent. You write engaging, humorous cold emails."
instructions3 = "You are a busy sales agent. You write very concise cold emails."

sales_agent1 = Agent(name="Professional", instructions=instructions1, model="gpt-4o-mini")
sales_agent2 = Agent(name="Engaging", instructions=instructions2, model="gpt-4o-mini")
sales_agent3 = Agent(name="Busy", instructions=instructions3, model="gpt-4o-mini")

message = "Write a cold sales email"

with trace("Parallel cold emails"):
    results = await asyncio.gather(
        Runner.run(sales_agent1, message),
        Runner.run(sales_agent2, message),
        Runner.run(sales_agent3, message),
    )

outputs = [r.final_output for r in results]
for o in outputs:
    print(o, "\n")
```

---

## 7. Agents as Tools: Hierarchical Systems

An **agent can be used as a tool** by another agent. Call **`agent.as_tool(tool_name="...", tool_description="...")`** to get a tool that, when invoked, runs that agent and returns its `final_output`.

**Example – sales manager that uses three specialist agents as tools:**

```python
description = "Write a cold sales email"
tool1 = sales_agent1.as_tool(tool_name="sales_agent1", tool_description=description)
tool2 = sales_agent2.as_tool(tool_name="sales_agent2", tool_description=description)
tool3 = sales_agent3.as_tool(tool_name="sales_agent3", tool_description=description)

tools = [tool1, tool2, tool3]

sales_manager_instructions = """
You are a Sales Manager. Your goal is to find the single best cold sales email.
1. Use all three sales_agent tools to generate three different drafts.
2. Review and choose the single best email.
3. Use the send_email tool to send only that best email.
You must use the sales agent tools to generate drafts — do not write them yourself.
You must send exactly ONE email.
"""

sales_manager = Agent(
    name="Sales Manager",
    instructions=sales_manager_instructions,
    tools=tools + [send_email],  # include the real send_email tool
    model="gpt-4o-mini"
)

with trace("Sales manager"):
    result = await Runner.run(sales_manager, "Send a cold sales email addressed to Dear CEO")
```

---

## 8. Handoffs vs Agents-as-Tools

**Agents as tools:** The parent agent **calls** a child agent as a tool; when the child finishes, **control returns** to the parent with the child’s output.

**Handoffs:** The current agent **delegates** to another agent and **passes control** to it; the handoff agent runs with the given input and may complete the task (e.g. format and send email) without returning to the first agent.

**When to use which:**

- **Tools:** Parent needs to compare or use multiple outputs (e.g. three drafts, pick one).
- **Handoffs:** Linear flow (e.g. “once you have the winning email, hand off to Email Manager to format and send”).

**Handoff setup:** Create an agent that can do the follow-up task and give it a `handoff_description`. Pass it in `handoffs=[...]` to the parent agent.

```python
subject_writer = Agent(
    name="Email subject writer",
    instructions="You write a subject line for a cold sales email.",
    model="gpt-4o-mini"
)
subject_tool = subject_writer.as_tool(tool_name="subject_writer", tool_description="Write a subject for a cold sales email")

html_converter = Agent(
    name="HTML converter",
    instructions="You convert a text email body to clean HTML.",
    model="gpt-4o-mini"
)
html_tool = html_converter.as_tool(tool_name="html_converter", tool_description="Convert text email body to HTML")

@function_tool
def send_html_email(subject: str, html_body: str) -> Dict[str, str]:
    """Send an email with the given subject and HTML body."""
    # ... SendGrid or similar ...
    return {"status": "success"}

email_tools = [subject_tool, html_tool, send_html_email]

emailer_agent = Agent(
    name="Email Manager",
    instructions="You receive an email body. Use subject_writer, then html_converter, then send_html_email to send it.",
    tools=email_tools,
    model="gpt-4o-mini",
    handoff_description="Convert an email to HTML and send it"
)

# Sales manager now has tools (draft agents) and one handoff (emailer)
tools = [tool1, tool2, tool3]
handoffs = [emailer_agent]

sales_manager = Agent(
    name="Sales Manager",
    instructions="... Use sales_agent tools to get drafts, pick the best one, then hand off ONLY that email to the Email Manager.",
    tools=tools,
    handoffs=handoffs,
    model="gpt-4o-mini"
)
```

---

## 9. Sales Automation: From Function Calls to Autonomy

End-to-end flow:

1. **Parallel drafts:** Three agents (or three agents-as-tools) produce three emails.
2. **Selection:** Either a separate “picker” agent or the manager agent chooses the best.
3. **Sending:** Either the manager calls `send_email` (tool) or hands off to an Email Manager agent (handoff).

The manager’s instructions should state: use the draft tools, choose one, then send exactly one email (via tool or handoff). No references to external repos; implement `send_email` with your own SendGrid/Resend/etc. and verified sender.

---

## 10. Multi-Model Integration (Gemini, DeepSeek, Groq)

You can run **OpenAI Agents SDK** with non-OpenAI models by using **`OpenAIChatCompletionsModel`** and an **`AsyncOpenAI`** client pointed at the provider’s base URL.

**Example – DeepSeek, Gemini, Groq as agent models:**

```python
from openai import AsyncOpenAI
from agents import Agent, OpenAIChatCompletionsModel
import os

load_dotenv(override=True)

GEMINI_BASE_URL = "https://generativelanguage.googleapis.com/v1beta/openai/"
DEEPSEEK_BASE_URL = "https://api.deepseek.com/v1"
GROQ_BASE_URL = "https://api.groq.com/openai/v1"

google_api_key = os.getenv("GOOGLE_API_KEY")
deepseek_api_key = os.getenv("DEEPSEEK_API_KEY")
groq_api_key = os.getenv("GROQ_API_KEY")

deepseek_client = AsyncOpenAI(base_url=DEEPSEEK_BASE_URL, api_key=deepseek_api_key)
gemini_client = AsyncOpenAI(base_url=GEMINI_BASE_URL, api_key=google_api_key)
groq_client = AsyncOpenAI(base_url=GROQ_BASE_URL, api_key=groq_api_key)

deepseek_model = OpenAIChatCompletionsModel(model="deepseek-chat", openai_client=deepseek_client)
gemini_model = OpenAIChatCompletionsModel(model="gemini-2.0-flash", openai_client=gemini_client)
llama_model = OpenAIChatCompletionsModel(model="llama-3.3-70b-versatile", openai_client=groq_client)

# Use as agent model
sales_agent_deepseek = Agent(name="DeepSeek Sales", instructions="...", model=deepseek_model)
sales_agent_gemini = Agent(name="Gemini Sales", instructions="...", model=gemini_model)
```

---

## 11. Structured Outputs with Pydantic

For **reliable parsing** (e.g. a plan, a report schema), give the agent an **`output_type`** that is a Pydantic model. The SDK will request the model to produce JSON that fits that schema.

```python
from pydantic import BaseModel, Field

class WebSearchItem(BaseModel):
    reason: str = Field(description="Why this search is important for the query.")
    query: str = Field(description="The search term to use.")

class WebSearchPlan(BaseModel):
    searches: list[WebSearchItem] = Field(description="List of web searches to perform.")

planner_agent = Agent(
    name="PlannerAgent",
    instructions="Given a query, output a set of web search terms to best answer it. Output 5 terms.",
    model="gpt-4o-mini",
    output_type=WebSearchPlan,
)

result = await Runner.run(planner_agent, "Latest AI agent frameworks in 2025")
plan = result.final_output  # or result.final_output_as(WebSearchPlan)
# plan.searches is list[WebSearchItem] with .reason and .query
```

---

## 12. Guardrails: Input Guardrails

**Input guardrails** run **before** the agent processes the message. You can block or modify the request (e.g. block if a personal name is detected).

**Pattern:** Define a small “guardrail” agent that returns a structured answer (e.g. “is this allowed?”). Wrap the check in a function decorated with **`@input_guardrail`** that returns **`GuardrailFunctionOutput(tripwire_triggered=..., output_info=...)`**. If `tripwire_triggered` is True, the main agent may be blocked or the input modified (behavior depends on SDK version).

```python
from agents import input_guardrail, GuardrailFunctionOutput
from pydantic import BaseModel

class NameCheckOutput(BaseModel):
    is_name_in_message: bool
    name: str

guardrail_agent = Agent(
    name="Name check",
    instructions="Check if the user message includes a personal name (e.g. a specific person to address).",
    output_type=NameCheckOutput,
    model="gpt-4o-mini"
)

@input_guardrail
async def guardrail_against_name(ctx, agent, message):
    result = await Runner.run(guardrail_agent, message, context=ctx.context)
    is_name = result.final_output.is_name_in_message
    return GuardrailFunctionOutput(
        output_info={"found_name": result.final_output},
        tripwire_triggered=is_name
    )

careful_sales_manager = Agent(
    name="Sales Manager",
    instructions="...",
    tools=tools,
    handoffs=[emailer_agent],
    model="gpt-4o-mini",
    input_guardrails=[guardrail_against_name]
)
```

Use this for safety (e.g. no personal names in automated emails) or policy (e.g. topic restrictions).

---

## 13. Web Search Tool and Search Agent

The SDK can provide a **hosted WebSearchTool** (OpenAI’s; check pricing). You attach it to an agent so it can search the web and summarize.

```python
from agents import Agent, WebSearchTool, Runner, ModelSettings

INSTRUCTIONS = (
    "You are a research assistant. Given a search term, search the web and produce a concise "
    "summary (2–3 paragraphs, under 300 words). Capture the main points for someone else to synthesize."
)

search_agent = Agent(
    name="Search agent",
    instructions=INSTRUCTIONS,
    tools=[WebSearchTool(search_context_size="low")],
    model="gpt-4o-mini",
    model_settings=ModelSettings(tool_choice="required"),
)

result = await Runner.run(search_agent, "Latest AI Agent frameworks in 2025")
print(result.final_output)
```

**Note:** WebSearchTool is a paid OpenAI feature; cost per call can apply. You can later replace it with a free or cheaper search API and a custom `@function_tool`.

---

## 14. Planner Agent with Structured Outputs

A **planner agent** takes a research query and outputs a **structured plan** (e.g. list of searches). Use **Pydantic** for the plan so you can run searches in code.

```python
HOW_MANY_SEARCHES = 5

class WebSearchItem(BaseModel):
    reason: str = Field(description="Why this search is important.")
    query: str = Field(description="Search term.")

class WebSearchPlan(BaseModel):
    searches: list[WebSearchItem] = Field(description="Web searches to perform.")

planner_agent = Agent(
    name="PlannerAgent",
    instructions=f"Given a query, output exactly {HOW_MANY_SEARCHES} web search terms to best answer it.",
    model="gpt-4o-mini",
    output_type=WebSearchPlan,
)

result = await Runner.run(planner_agent, "Query: Latest AI Agent frameworks in 2025")
plan = result.final_output
for item in plan.searches:
    print(item.query, "—", item.reason)
```

---

## 15. End-to-End Research Pipeline with Async

Pipeline: **plan → search (parallel) → write report → send email.**

**Plan:** Planner agent returns a `WebSearchPlan`.  
**Search:** For each `WebSearchItem`, run the search agent; run all searches in parallel with `asyncio.gather`.  
**Write:** Writer agent takes query + list of search summaries and returns a report (e.g. Pydantic with `short_summary`, `markdown_report`, `follow_up_questions`).  
**Send:** Email agent (with a send tool) sends the report.

```python
async def plan_searches(query: str):
    result = await Runner.run(planner_agent, f"Query: {query}")
    return result.final_output

async def perform_searches(search_plan: WebSearchPlan):
    tasks = [Runner.run(search_agent, f"Search: {item.query}\nReason: {item.reason}") for item in search_plan.searches]
    results = await asyncio.gather(*tasks)
    return [r.final_output for r in results]

async def write_report(query: str, search_results: list[str]):
    input_text = f"Query: {query}\n\nSearch results:\n" + "\n\n".join(search_results)
    result = await Runner.run(writer_agent, input_text)
    return result.final_output

async def send_report(report):  # report has .markdown_report, etc.
    await Runner.run(email_agent, report.markdown_report)

# Full pipeline
query = "Latest AI Agent frameworks in 2025"
with trace("Research"):
    plan = await plan_searches(query)
    search_results = await perform_searches(plan)
    report = await write_report(query, search_results)
    await send_report(report)
```

---

## 16. Deep Research: Parallel Searches with Asyncio

Same as above: planner returns a list of searches; you run **all search-agent calls in parallel** with `asyncio.gather` (or `asyncio.create_task` + `as_completed` for incremental progress). That gives you a list of summaries to pass to the writer agent.

```python
async def search(item: WebSearchItem):
    input_text = f"Search term: {item.query}\nReason: {item.reason}"
    result = await Runner.run(search_agent, input_text)
    return result.final_output

async def perform_searches(search_plan: WebSearchPlan):
    tasks = [asyncio.create_task(search(item)) for item in search_plan.searches]
    results = await asyncio.gather(*tasks)
    return results
```

---

## 17. Modular Research System with Gradio UI

You can wrap the research pipeline in a **Gradio** app: user enters a query, you run the async pipeline and stream status updates by **yielding** strings (e.g. “Planning…”, “Searching…”, “Writing report…”, “Email sent”, then the report).

**Pattern:** An async generator that yields progress and finally the report; Gradio’s `fn` can be that async generator with `inputs`/`outputs` so the UI updates as you yield.

```python
import gradio as gr
from dotenv import load_dotenv
from agents import trace, gen_trace_id

load_dotenv(override=True)

async def run_research(query: str):
    """Run the full pipeline and yield status + final report."""
    trace_id = gen_trace_id()
    with trace("Research trace", trace_id=trace_id):
        yield f"View trace: https://platform.openai.com/traces/trace?trace_id={trace_id}"
        plan = await plan_searches(query)
        yield "Searches planned, searching..."
        search_results = await perform_searches(plan)
        yield "Searches complete, writing report..."
        report = await write_report(query, search_results)
        yield "Sending email..."
        await send_report(report)
        yield "Email sent."
        yield report.markdown_report

with gr.Blocks() as ui:
    gr.Markdown("# Deep Research")
    query_textbox = gr.Textbox(label="What topic would you like to research?")
    run_btn = gr.Button("Run", variant="primary")
    report_md = gr.Markdown(label="Report")
    run_btn.click(fn=run_research, inputs=query_textbox, outputs=report_md)
    query_textbox.submit(fn=run_research, inputs=query_textbox, outputs=report_md)

ui.launch(inbrowser=True)
```

Use a **ResearchManager** class that encapsulates `plan_searches`, `perform_searches`, `write_report`, `send_report` and yields from an `async def run(self, query)` if you want a cleaner separation.

---

## 18. Deploying with Gradio and Hugging Face Spaces

1. Create a Hugging Face account and a token with **Write**.
2. Install: `uv tool install 'huggingface_hub[cli]'`, then `hf auth login --token YOUR_TOKEN`.
3. From the folder containing your Gradio app script: `uv run gradio deploy`.
4. Follow prompts: Space name, script path, hardware (e.g. `cpu-basic`), add **secrets** (e.g. `OPENAI_API_KEY`, `SENDGRID_API_KEY`, `GOOGLE_API_KEY` as needed).
5. Manage secrets later in the Space’s **Settings → Variables and Secrets**.

Ensure your app uses `os.environ` or `load_dotenv()` so secrets are read from the environment on Hugging Face.

