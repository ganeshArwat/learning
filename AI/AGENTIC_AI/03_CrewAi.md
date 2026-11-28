## Part 1
### What is CrewAI?


### Core concepts

#### Agent: an autonomous unit, with an LLM, a
role, a goal, a backstory, memory, tools

#### Task: a specific assignment to be carried out,
with a description, expected output, agent

#### Crew: a team of Agents and Tasks; either:
Sequential: run tasks in order they are defined
Hierarchical: use a Manager LLM to assign

Lightweight, but somewhat more opinionated
than OpenAI Agents SDK - more terminology,
marginally more prescriptive

.. and with an ability to get much more
prescriptive


---

### YAML Configuration

- Agents and Tasks can be created by code, setting the backstory, description, expected output, etc

- Or you can define each in a YAML file that's provided when you create the code:

```yaml
researcher:
    role: >
        Senior Financial Researcher
    goal: >
        Research companies, news and potential
    backstory: >
        You're a seasoned financial researcher with a talent for finding the most relevant information.
    llm: openai/gpt-4o-mini

agent = Agent (config=self.agents_config ['researcher' ])
```


---

### crew.py

- It all comes together with a Crew definition:

```python
@CrewBase
class MyCrew():

    @agent
    def my_agent(self) -> Agent:
        return Agent(
            config=self.agents_config['my_agent'])

    @task
    def my_task(self) -> Task:
        return Task(
            config=self.tasks_config['my_task'])

    @crew
    def crew(self) -> Crew:
        return Crew(
            agents=self.agents,
            tasks=self.tasks,
            process=Process. sequential
        )
```

---
### LLMs

- CrewAI uses the super-simple LiteLLM under the hood to
interface with almost any LLM; set keys in .env file.

```python
llm = LLM (model="openai/gpt-4o-mini")
llm = LLM(model="anthropic/claude-3-5-sonnet-latest")
llm = LLM(model="gemini/gemini-2-0-flash")
llm = LLM(model="groq/llama-3.3-70b-versatile")
llm = LLM(model="ollama/llama3.2",
  base_url="http://localhost:11434"
)
llm = LLM(
  model="openrouter/deepseek/deepseek-r1",
  base_url="https://openrouter.ai/api/v1",
  api_key=OPENROUTER_API_KEY
)
```

---


-  CrewAI projects are UV projects

- CrewAI is already installed: uv tool install crewai

- Create a new project with:
```bash
crewai create crew my_crew
```

This creates an entire directory structure:
```
my_crew
    src
    my_crew
        config
            agents.yaml
            tasks.yaml
        crew.py
        main.py
```
Run with

```bash
crewai run
```

--- 
 Crew AI Tutorial: Setting Up a Debate Project with GPT-4o min
 (Reference: C:\Users\DELL\Documents\Ganesh\Learning\AI\agents-main\3_crew\debate)

1. Create a new project:
```bash
crewai create crew debate
```

2. Edit the `config/agents.yaml` file to define your agents:
```yaml
debater:
    role: >
        A compelling debater
    goal: >
        Present a clear argument either in favor of or against the motion. The motion is: {motion}
    backstory: >
        You're an experienced debator with a knack for giving concise but convincing arguments.The motion is: {motion}
    model: openai/gpt-4o-mini

judge:
    role: >
        Decide the winner of the debate based on the arguments presented
    goal: >
        Given arguments for and against this motion: {motion}, decide which side is more convincing,
        based purely on the arguments presented.
    backstory: >
        You are a fair judge with a reputation for weighing up arguments without factoring in
        your own views, and making a decision based purely on the merits of the argument.
        The motion is: {motion}
    model: openai/gpt-4o-mini
```

3. Edit the `config/tasks.yaml` file to define your tasks:
```yaml
propose:
  description: >
    You are proposing the motion: {motion}.
    Come up with a clear argument in favor of the motion.
    Be very convincing.
  expected_output: >
    Your clear argument in favor of the motion, in a concise manner.
  agent: debater
  output_file: output/propose.md

oppose:
  description: >
    You are in opposition to the motion: {motion}.
    Come up with a clear argument against the motion.
    Be very convincing.
  expected_output: >
    Your clear argument against the motion, in a concise manner.
  agent: debater
  output_file: output/oppose.md
decide:
  description: >
    Review the arguments presented by the debaters and decide which side is more convincing.
  expected_output: >
    Your decision on which side is more convincing, and why.
  agent: judge
  output_file: output/decide.md
```

4. Edit the `crew.py` file to define your crew:

```python

```

5. Edit the `main.py` file to define your main function:

```python

```

6. Run the project:


----

## Part 2

Research Tools (serper)
 (Reference: C:\Users\DELL\Documents\Ganesh\Learning\AI\agents-main\3_crew\financial_researcher)

- Context
- Tools in CrewAI

---

## Part 3

(Reference: C:\Users\DELL\Documents\Ganesh\Learning\AI\agents-main\3_crew\stock_picker)

- Structured Outputs
- Custom Tools
- Heirarchical Processes


---

## Part 4

(Reference: C:\Users\DELL\Documents\Ganesh\Learning\AI\agents-main\3_crew\stock_picker)

### Memory - more prescriptive

#### Short-Term Memory

- Temporarily stores recent interactions and outcomes using RAG, enabling agents to access relevant information during the current executions

#### Long-Term Memory

- Preserves valuable insights and learnings, building knowledge over time

#### Entity Memory

- Information about people, places and concepts encountered during tasks, facilitating deeper understanding and relationship mapping. Uses RAG for storing entity information

#### Contextual Memory

- Maintains the context of interactions by combining all the above

#### User Memory

- Stores user-specific information and preferences, enhancing personalization and user experience (this is up to us to manage and include in prompts)


### Giving Coding skills to an agent

(Reference: C:\Users\DELL\Documents\Ganesh\Learning\AI\agents-main\3_crew\coder)



---

## Part 5
(Reference: C:\Users\DELL\Documents\Ganesh\Learning\AI\agents-main\3_crew\engineering_team)

### Engineering Team

- Engineering Lead
- Backend Engineer
- Frontend Engineer
- Test Engineer

