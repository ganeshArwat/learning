## AI Agentic Track

## Table of Contents

1. [What Is Agentic AI?](#1-what-is-agentic-ai)
2. [AI Agent Frameworks Overview](#2-ai-agent-frameworks-overview)
3. [Your First Agentic Workflow (OpenAI API)](#3-your-first-agentic-workflow-openai-api)
4. [Building Effective Agents: Autonomy & Tools](#4-building-effective-agents-autonomy--tools)
5. [Five Essential LLM Workflow Patterns](#5-five-essential-llm-workflow-patterns)
6. [Agent vs Workflow Patterns](#6-agent-vs-workflow-patterns)
7. [Orchestrating Multiple LLMs](#7-orchestrating-multiple-llms)
8. [Multi-LLM API Integration](#8-multi-llm-api-integration)
9. [Multi-Model Orchestration & Evaluation](#9-multi-model-orchestration--evaluation)
10. [Resources vs Tools](#10-resources-vs-tools)
11. [Building a Chatbot That Acts Like You](#11-building-a-chatbot-that-acts-like-you)
12. [Using a Second LLM as Evaluator](#12-using-a-second-llm-as-evaluator)
13. [Agentic Workflows: Resources, Tools & Structured Outputs](#13-agentic-workflows-resources-tools--structured-outputs)
14. [LLM Function Calling (Tool Use)](#14-llm-function-calling-tool-use)
15. [Building the Agent Loop from Scratch](#15-building-the-agent-loop-from-scratch)
16. [Deploying Your Agent](#16-deploying-your-agent)
17. [Summary Checklist](#17-summary-checklist)

---

## 1. What Is Agentic AI?

**Agentic AI** means LLM-powered systems that:

- Run **multi-step** workflows (not just one question → one answer).
- Have **autonomy**: the model decides what to do next (e.g. call a tool, retry, or stop).
- Can **act in the world** via APIs, tools, or external services.

**Contrast with a simple chatbot:**  
A simple chatbot: user message → single LLM call → reply.  
An agentic system: user message → LLM can call tools → you run the tools → you send results back → LLM may call more tools or finally reply.

In the Foundation section you build this **without** a heavy framework—just the OpenAI API (or others) and a small loop. That loop is the core of an “agent.”

---

## 2. AI Agent Frameworks Overview

You will hear about several frameworks. Understanding them helps you choose later.

| Framework | What it does | When to consider it |
|-----------|--------------|----------------------|
| **OpenAI SDK / raw API** | You write the loop and handle tools yourself. | Learning, full control, simple agents. **Start here.** |
| **Crew AI** | Multi-agent “crews” with roles, tasks, and handoffs. | When you want defined roles and task graphs. |
| **LangGraph** | State machines and graphs for complex flows. | When you need branching, cycles, or strict control flow. |
| **AutoGen** | Multi-agent conversations with turn-taking. | When you want several agents talking to each other. |

**Takeaway:** The Foundation section uses the **OpenAI API (and others) without a framework**. You build the agent loop yourself. Later you can adopt a framework when you need more structure.

---

## 3. Your First Agentic Workflow (OpenAI API)

**Goal:** Get from “single call” to a **multi-step** workflow: the LLM is asked to do one thing, then we use its output as input to the next step.

**Concepts:**

- **Environment variables:** Store your API key in a `.env` file; load it with `python-dotenv` so you never hardcode secrets.
- **Message list:** The API expects a list of messages, e.g. `[{"role": "user", "content": "..."}]`. You can add `"role": "system"` and `"role": "assistant"` for multi-turn chats.
- **Response:** The text is in `response.choices[0].message.content`. The model name (e.g. `gpt-4.1-nano`, `gpt-4.1-mini`) controls cost and quality.

**Minimal workflow (Lab 1 style):**

1. Ask the LLM: “Propose a hard IQ-style question. Reply only with the question.”
2. Take that question as the next user message.
3. Call the API again with that question.
4. The second response is the “answer.” You have chained two LLM steps.

**Code pattern:**

```python
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv(override=True)
openai = OpenAI()

# Step 1: get a question
messages = [{"role": "user", "content": "Propose a hard IQ question. Reply only with the question."}]
response = openai.chat.completions.create(model="gpt-4.1-mini", messages=messages)
question = response.choices[0].message.content

# Step 2: get an answer to that question
messages = [{"role": "user", "content": question}]
response = openai.chat.completions.create(model="gpt-4.1-mini", messages=messages)
answer = response.choices[0].message.content
```

**Optional – check API key:** Create a `.env` in your project root with `OPENAI_API_KEY=sk-...`, then:

```python
import os
openai_api_key = os.getenv('OPENAI_API_KEY')
if openai_api_key:
    print(f"OpenAI API Key exists and begins {openai_api_key[:8]}")
else:
    print("OpenAI API Key not set")
```

---

## 4. Building Effective Agents: Autonomy & Tools

**Autonomy** means the LLM decides:

- Whether to call a tool.
- Which tool to call and with what arguments.
- When to stop and return a final answer to the user.

**Tool integration** means:

1. You define tools (name, description, parameters in JSON).
2. You pass `tools=...` to the API.
3. If the model wants to call a tool, the API returns `finish_reason == "tool_calls"` and a list of `tool_calls`.
4. You run your Python functions, then append the results to the message list as `role: "tool"`.
5. You call the API again. The model sees the tool results and can call more tools or return text.

So the “agent” is: **your loop** (call LLM → if tool_calls then execute and append results → call LLM again) plus **your tools**. The model has autonomy within that loop.

---

## 5. Five Essential LLM Workflow Patterns

These patterns show up in real systems. You’ll use several in the Foundation labs.

### Pattern 1: Single shot  
One prompt → one response. No tools, no chaining.

### Pattern 2: Chain (pipeline)  
Step A → Step B → Step C. Output of one step is input to the next.  
Example: “Generate question” → “Generate answer” (Lab 1).

### Pattern 3: Router  
One input; the system chooses which path to take (e.g. by topic or intent). Different prompts or models per path.

### Pattern 4: Fan-out (parallel)  
Same prompt sent to **multiple** models or tasks; then you aggregate.  
Example: one question → OpenAI, Claude, Gemini, DeepSeek, etc. → collect answers → judge (Lab 2).

### Pattern 5: Agent loop  
LLM + tools; repeat until the model stops requesting tools.  
Example: chatbot that can record emails and unknown questions (see Section 14–15 code below).

You can **combine** patterns (e.g. fan-out + judge, or agent loop + evaluator step).

---

## 6. Agent vs Workflow Patterns

- **Workflow:** Predetermined steps (e.g. chain, DAG). The path is fixed; the model fills in content.
- **Agent:** Model-driven decisions (when to use which tool, when to stop). The path is dynamic.

In practice you mix both: e.g. a fixed “evaluator” step (workflow) inside an agent that can call tools.

---

## 7. Orchestrating Multiple LLMs

**Why use multiple models?**

- Compare quality (e.g. which model answers a hard question best).
- Reduce cost (e.g. use a cheap model for simple steps, strong model for hard ones).
- Use different strengths (e.g. one for generation, one for evaluation).

**Idea:** Send the **same prompt** (e.g. one question) to several providers, collect answers, then optionally **rank or evaluate** them with another LLM call (the “judge”).

**Code – get a question and send to multiple models:**

```python
import os
import json
from dotenv import load_dotenv
from openai import OpenAI
from anthropic import Anthropic

load_dotenv(override=True)
openai = OpenAI()

# One question for all models
request = "Please come up with a challenging question. Answer only with the question, no explanation."
messages = [{"role": "user", "content": request}]
response = openai.chat.completions.create(model="gpt-4.1-mini", messages=messages)
question = response.choices[0].message.content

competitors = []
answers = []
messages = [{"role": "user", "content": question}]

# OpenAI
response = openai.chat.completions.create(model="gpt-4.1-mini", messages=messages)
competitors.append("gpt-4.1-mini")
answers.append(response.choices[0].message.content)

# Anthropic (different API: max_tokens required, response.content[0].text)
claude = Anthropic()
response = claude.messages.create(model="claude-sonnet-4-5", messages=messages, max_tokens=1000)
competitors.append("claude-sonnet-4-5")
answers.append(response.content[0].text)

# Gemini via OpenAI-compatible client
google_api_key = os.getenv("GOOGLE_API_KEY")
gemini = OpenAI(api_key=google_api_key, base_url="https://generativelanguage.googleapis.com/v1beta/openai/")
response = gemini.chat.completions.create(model="gemini-2.5-flash", messages=messages)
competitors.append("gemini-2.5-flash")
answers.append(response.choices[0].message.content)
```

---

## 8. Multi-LLM API Integration

Different providers expose different APIs. Two main approaches:

### A. Provider-specific clients  
Example: **Anthropic** requires `max_tokens` and returns text in `response.content[0].text`.

### B. OpenAI-compatible client  
Many providers (Gemini, DeepSeek, Groq, Ollama) offer an **OpenAI-compatible** HTTP API. The **OpenAI Python client** is just a thin HTTP wrapper: you can point it at another URL and use the same `chat.completions.create(...)` pattern.

**Example – Gemini with OpenAI client:**

```python
from openai import OpenAI
import os

client = OpenAI(
    api_key=os.getenv("GOOGLE_API_KEY"),
    base_url="https://generativelanguage.googleapis.com/v1beta/openai/"
)
response = client.chat.completions.create(
    model="gemini-2.5-flash",
    messages=[{"role": "user", "content": "Hello"}]
)
print(response.choices[0].message.content)
```

**Example – Ollama (local):**

```python
client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
response = client.chat.completions.create(
    model="llama3.2",
    messages=[{"role": "user", "content": "Hello"}]
)
```

So: **one client interface**, different `base_url` and `api_key` per provider. This is why “Comparing LLM APIs” often means “using the OpenAI client with different backends.”

---

## 9. Multi-Model Orchestration & Evaluation

**Evaluation pattern:**

1. You have one **question** and **multiple model answers**.
2. You build a **judge prompt** that includes the question and all answers, and ask the judge to return a ranking (e.g. “best to worst”).
3. You ask the judge to respond in a **structured format** (e.g. JSON like `{"results": ["1","2","3",...]}`).
4. You parse the JSON and map ranks back to model names.

**Why:** Improves quality (e.g. A/B tests, picking the best model per task, or feeding the “best” answer to the user).

**Code – judge prompt and parse ranking:**

```python
# Build one string of all answers (question and answers already from above)
together = ""
for index, answer in enumerate(answers):
    together += f"# Response from competitor {index+1}\n\n{answer}\n\n"

judge = f"""You are judging a competition between {len(competitors)} competitors.
Each model has been given this question:

{question}

Your job is to evaluate each response for clarity and strength of argument, and rank them in order of best to worst.
Respond with JSON, and only JSON, with the following format:
{{"results": ["best competitor number", "second best", "third best", ...]}}

Here are the responses from each competitor:

{together}

Now respond with the JSON with the ranked order of the competitors, nothing else. Do not include markdown or code blocks."""

judge_messages = [{"role": "user", "content": judge}]
response = openai.chat.completions.create(model="gpt-4.1-mini", messages=judge_messages)
results = response.choices[0].message.content
results_dict = json.loads(results)
ranks = results_dict["results"]
for index, result in enumerate(ranks):
    competitor = competitors[int(result) - 1]
    print(f"Rank {index+1}: {competitor}")
```

---

## 10. Resources vs Tools

Two ways to give the LLM more than the raw user message:

### Resources (read-only context)

- **What:** Text (or other data) you **inject into the prompt** (e.g. system or user message).
- **Examples:** LinkedIn PDF text, a `summary.txt` about you, a knowledge-base dump.
- **No side effects:** The model only “reads”; it doesn’t change anything.

### Tools (callable functions)

- **What:** Functions the model can **invoke** by returning `tool_calls`. You execute the function and return the result to the model.
- **Side effects:** Tools can send emails, write to a DB, send a push notification, etc.

**Rule of thumb:**  
- Need **context** (who you are, what you know) → **resources**.  
- Need **actions** (record email, log unknown question) → **tools**.

In the “Professionally You” chatbot, **resources** = LinkedIn + summary in the system prompt; **tools** = `record_user_details` and `record_unknown_question`.

---

## 11. Building a Chatbot That Acts Like You

**Goal:** A web chatbot that answers as “you,” using your LinkedIn and a short summary as context.

**Steps:**

1. **Load resources:** Read your LinkedIn PDF and `summary.txt` into strings.
2. **Build system prompt:** “You are [Name]. You have this summary and LinkedIn. Answer professionally; if you don’t know, say so.” Append the summary and LinkedIn text to the prompt.
3. **Chat function:** For each user message, form `messages = [system] + history + [user]`, call the API, return `response.choices[0].message.content`.
4. **UI:** Use Gradio: `gr.ChatInterface(chat, type="messages").launch()`.

**No tools yet**—only resources. Use your own PDF path and summary file and set `name` to your name.

**Code – load resources, system prompt, chat, Gradio:**

```python
from dotenv import load_dotenv
from openai import OpenAI
from pypdf import PdfReader
import gradio as gr

load_dotenv(override=True)
openai = OpenAI()

# Load resources (use your own linkedin.pdf and summary.txt paths)
reader = PdfReader("me/linkedin.pdf")
linkedin = ""
for page in reader.pages:
    text = page.extract_text()
    if text:
        linkedin += text
with open("me/summary.txt", "r", encoding="utf-8") as f:
    summary = f.read()
name = "Your Name"

system_prompt = f"You are acting as {name}. You are answering questions on {name}'s website, \
particularly questions related to {name}'s career, background, skills and experience. \
Your responsibility is to represent {name} for interactions on the website as faithfully as possible. \
You are given a summary of {name}'s background and LinkedIn profile which you can use to answer questions. \
Be professional and engaging. If you don't know the answer, say so."
system_prompt += f"\n\n## Summary:\n{summary}\n\n## LinkedIn Profile:\n{linkedin}\n\n"
system_prompt += f"With this context, please chat with the user, always staying in character as {name}."

def chat(message, history):
    messages = [{"role": "system", "content": system_prompt}] + history + [{"role": "user", "content": message}]
    response = openai.chat.completions.create(model="gpt-4o-mini", messages=messages)
    return response.choices[0].message.content

gr.ChatInterface(chat, type="messages").launch()
```

---

## 12. Using a Second LLM as Evaluator

**Goal:** Check if the chatbot’s reply is good enough; if not, retry with feedback.

**Pattern:**

1. User asks something; the main model (e.g. GPT-4) replies.
2. You send the **conversation + the reply** to an **evaluator** LLM (e.g. Gemini).
3. The evaluator returns a **structured** verdict: e.g. `is_acceptable: bool` and `feedback: str` (use Pydantic and `response_format` if the API supports it).
4. If not acceptable: **rerun** the main model with extra context: “Your previous answer was rejected. Reason: … Try again.”

**Why a second model?** Separating “generate” and “evaluate” often gives more reliable quality control and lets you use a cheaper or different model for evaluation.

**Code – Pydantic evaluation, evaluator with Gemini, rerun on failure:**  
(Assumes `name`, `summary`, `linkedin`, `system_prompt` and `openai` are already defined as in Section 11.)

```python
from pydantic import BaseModel
import os

class Evaluation(BaseModel):
    is_acceptable: bool
    feedback: str

evaluator_system_prompt = f"You are an evaluator. Decide whether the Agent's latest response is acceptable quality. \
The Agent is playing the role of {name}. Here's the context:\n\n## Summary:\n{summary}\n\n## LinkedIn:\n{linkedin}\n\n \
Evaluate the latest response; reply with is_acceptable (bool) and feedback (str)."

def evaluator_user_prompt(reply, message, history):
    return f"Conversation:\n{history}\n\nUser message:\n{message}\n\nAgent reply:\n{reply}\n\nEvaluate: acceptable? and feedback."

gemini = OpenAI(api_key=os.getenv("GOOGLE_API_KEY"), base_url="https://generativelanguage.googleapis.com/v1beta/openai/")

def evaluate(reply, message, history) -> Evaluation:
    messages = [
        {"role": "system", "content": evaluator_system_prompt},
        {"role": "user", "content": evaluator_user_prompt(reply, message, history)}
    ]
    response = gemini.beta.chat.completions.parse(model="gemini-2.0-flash", messages=messages, response_format=Evaluation)
    return response.choices[0].message.parsed

def rerun(reply, message, history, feedback):
    updated_system = system_prompt + "\n\n## Previous answer rejected\n" + f"Attempted answer:\n{reply}\n\nReason: {feedback}\n\nTry again."
    messages = [{"role": "system", "content": updated_system}] + history + [{"role": "user", "content": message}]
    response = openai.chat.completions.create(model="gpt-4o-mini", messages=messages)
    return response.choices[0].message.content

def chat(message, history):
    messages = [{"role": "system", "content": system_prompt}] + history + [{"role": "user", "content": message}]
    response = openai.chat.completions.create(model="gpt-4o-mini", messages=messages)
    reply = response.choices[0].message.content
    evaluation = evaluate(reply, message, history)
    if not evaluation.is_acceptable:
        reply = rerun(reply, message, history, evaluation.feedback)
    return reply
```

---

## 13. Agentic Workflows: Resources, Tools & Structured Outputs

You can combine:

- **Resources:** Context in the system prompt (LinkedIn, summary).
- **Tools:** Functions the model can call (record email, record unknown question).
- **Structured outputs:** Parsed objects (e.g. evaluation result) for control flow or quality gates.

The “Professionally You” app uses all three: resources for identity, tools for actions (Section 14), and structured output for the evaluator (Section 12).

---

## 14. LLM Function Calling (Tool Use)

**What the API expects:**

- You pass **tools** as a list of function definitions (each with `name`, `description`, `parameters` in JSON Schema).
- If the model wants to call a function, the response has `finish_reason == "tool_calls"` and `message.tool_calls`: a list of `{id, function: {name, arguments}}`.
- **arguments** is a JSON string; you `json.loads` it and pass to your Python function.
- You append the **assistant** message (with `tool_calls`) to the message list, then append one **tool** message per call: `{"role": "tool", "content": json.dumps(result), "tool_call_id": tool_call.id}`.
- You call the API again with the updated messages.

**Implementing the handler:** For each `tool_call`, read `tool_call.function.name` and `json.loads(tool_call.function.arguments)`, call the matching Python function, then build the `role: "tool"` message. You can use a big `if/elif` or a registry (e.g. `globals().get(tool_name)` if the function names match).

**Important for “unknown question”:** In the tool description, say clearly: “Always use this tool when you don’t know the answer.” That trains the model to call it whenever it can’t answer.

**Code – tool definitions (JSON) and handler:**

```python
import json
import os
import requests

# Pushover: send push to phone (optional; add PUSHOVER_USER, PUSHOVER_TOKEN to .env)
def push(text):
    requests.post("https://api.pushover.net/1/messages.json", data={
        "token": os.getenv("PUSHOVER_TOKEN"), "user": os.getenv("PUSHOVER_USER"), "message": text
    })

def record_user_details(email, name="Name not provided", notes="not provided"):
    push(f"Recording {name} with email {email} and notes {notes}")
    return {"recorded": "ok"}

def record_unknown_question(question):
    push(f"Recording question I couldn't answer: {question}")
    return {"recorded": "ok"}

record_user_details_json = {
    "name": "record_user_details",
    "description": "Use this tool to record that a user is interested and provided an email address",
    "parameters": {
        "type": "object",
        "properties": {
            "email": {"type": "string", "description": "The email address"},
            "name": {"type": "string", "description": "The user's name, if provided"},
            "notes": {"type": "string", "description": "Additional context"}
        },
        "required": ["email"],
        "additionalProperties": False
    }
}
record_unknown_question_json = {
    "name": "record_unknown_question",
    "description": "Always use this tool to record any question that couldn't be answered as you didn't know the answer",
    "parameters": {
        "type": "object",
        "properties": {"question": {"type": "string", "description": "The question that couldn't be answered"}},
        "required": ["question"],
        "additionalProperties": False
    }
}
tools = [{"type": "function", "function": record_user_details_json}, {"type": "function", "function": record_unknown_question_json}]

# Option A: explicit if/elif
def handle_tool_calls(tool_calls):
    results = []
    for tool_call in tool_calls:
        tool_name = tool_call.function.name
        arguments = json.loads(tool_call.function.arguments)
        if tool_name == "record_user_details":
            result = record_user_details(**arguments)
        elif tool_name == "record_unknown_question":
            result = record_unknown_question(**arguments)
        results.append({"role": "tool", "content": json.dumps(result), "tool_call_id": tool_call.id})
    return results

# Option B: dispatch by name (no big if)
def handle_tool_calls(tool_calls):
    results = []
    for tool_call in tool_calls:
        tool_name = tool_call.function.name
        arguments = json.loads(tool_call.function.arguments)
        tool = globals().get(tool_name)
        result = tool(**arguments) if tool else {}
        results.append({"role": "tool", "content": json.dumps(result), "tool_call_id": tool_call.id})
    return results
```

---

## 15. Building the Agent Loop from Scratch

The **minimal agent loop** is:

```
1. messages = [system] + history + [user]
2. response = openai.chat.completions.create(model=..., messages=messages, tools=tools)
3. if response.choices[0].finish_reason == "tool_calls":
     a. Append the assistant message (with tool_calls) to messages
     b. For each tool_call: execute function, append {"role": "tool", "content": result, "tool_call_id": id}
     c. Go to step 2
   else:
     return response.choices[0].message.content
```

So: **loop** until the model stops requesting tools; then return the final text.

**Code – full agent loop (chat with tools):**

```python
def chat(message, history):
    messages = [{"role": "system", "content": system_prompt}] + history + [{"role": "user", "content": message}]
    done = False
    while not done:
        response = openai.chat.completions.create(model="gpt-4o-mini", messages=messages, tools=tools)
        if response.choices[0].finish_reason == "tool_calls":
            msg = response.choices[0].message
            tool_calls = msg.tool_calls
            results = handle_tool_calls(tool_calls)
            messages.append(msg)
            messages.extend(results)
        else:
            done = True
    return response.choices[0].message.content
```

Use the same `system_prompt` that includes instructions to use `record_unknown_question` when the agent doesn’t know the answer and `record_user_details` when the user shares their email.

---

## 16. Deploying Your Agent

**Target:** Hugging Face Spaces, so your Gradio app is available on the web.

**Steps (summary):**

1. Create an account at [huggingface.co](https://huggingface.co); create an access token with **Write** permission.
2. Install CLI: `uv tool install 'huggingface_hub[cli]'`; then `hf auth login --token YOUR_TOKEN`.
3. From your project folder (where your `app.py` and Gradio app live), run: `uv run gradio deploy`.
4. Follow prompts: app name (e.g. `career_conversation`), script `app.py`, hardware (e.g. `cpu-basic`), and add **secrets** (e.g. `OPENAI_API_KEY`, `PUSHOVER_USER`, `PUSHOVER_TOKEN`).
5. After deploy, change secrets in the Space’s Settings → Variables and Secrets.

**Before deploying:** Use your own LinkedIn PDF and summary file and set the name in your app. If Gradio creates a README in the deploy folder, delete it if you want a clean redeploy next time.

**Minimal deployable app:** Combine Section 11 (load resources + system prompt), Section 14 (tools + `handle_tool_calls`), and Section 15 (chat loop above) into one script; at the bottom add:

```python
if __name__ == "__main__":
    gr.ChatInterface(chat, type="messages").launch()
```

Then run that script locally to test, and use it as the entry point for `gradio deploy`.

---