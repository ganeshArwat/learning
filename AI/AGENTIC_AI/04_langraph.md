
## What is LangGraph?

- What is LangChain?
- Need Learning Curve to use LangChain?
- What is LangGraph?

- LangGraph Ecosystem
    - LangGraph
    - LangGraph Studio
    - LangGraph Platform
    - LangSmith

## Terminology

- Agents Workflows are represented as graphs
- State Represents the current snapshot of the application.
- Node are python functions that represnt agent logic. they receive the current state as input, do something, and return a updated state.
- Edges are python functions that determine which node to execute next based on the State. They can be conditional or fixed.

## Five steps to the first Graph
1. Define the State Class
2. Start the Graph Builder
3. Create a Node
4. Create Edges
5. Compile the Graph

then invoke the graph to get the final state.


## Part 2

### State
- State is the Immutable 
- Each field in your state you can specify a special function called a reducer.
- When You return a new state, LangGraph uses the reducer to combine this fields with existing state.

### Define State

```python

# 1. Define the State Class

class State(BaseModel):
        
    messages: Annotated[list, add_messages]

# 2. Start the Graph Builder
graph_builder = StateGraph(State)

# 3. Create a Node
def our_first_node(old_state: State) -> State:

    reply = f"{random.choice(nouns)} are {random.choice(adjectives)}"
    messages = [{"role": "assistant", "content": reply}]

    new_state = State(messages=messages)

    return new_state

graph_builder.add_node("first_node", our_first_node)


# 4. Create Edges
graph_builder.add_edge(START, "first_node")
graph_builder.add_edge("first_node", END)

# 5. Compile the Graph
graph = graph_builder.compile()


# Invoke the Graph
def chat(user_input: str, history):
    message = {"role": "user", "content": user_input}
    messages = [message]
    state = State(messages=messages)
    result = graph.invoke(state)
    print(result)
    return result["messages"][-1].content


gr.ChatInterface(chat, type="messages").launch()

```

### But why did I show you that?

To make the point that LangGraph is all about python functions - it doesn't need to involve LLMs!!

Now we'll do the 5 steps again, but in 1 shot:

```python
# Step 1: Define the State object
class State(BaseModel):
    messages: Annotated[list, add_messages]

# Step 2: Start the Graph Builder with this State class
graph_builder = StateGraph(State)

# Step 3: Create a Node

llm = ChatOpenAI(model="gpt-4o-mini")

def chatbot_node(old_state: State) -> State:
    response = llm.invoke(old_state.messages)
    new_state = State(messages=[response])
    return new_state

graph_builder.add_node("chatbot", chatbot_node)

# Step 4: Create Edges
graph_builder.add_edge(START, "chatbot")
graph_builder.add_edge("chatbot", END)

# Step 5: Compile the Graph
graph = graph_builder.compile()
display(Image(graph.get_graph().draw_mermaid_png()))

# Invoke the Graph
def chat(user_input: str, history):
    initial_state = State(messages=[{"role": "user", "content": user_input}])
    result = graph.invoke(initial_state)
    print(result)
    return result['messages'][-1].content


gr.ChatInterface(chat, type="messages").launch()
```


## Part 3

- LangSmith
- Tools
- Checkpointing

### Super Steps
- A super step can be considered a single iteration over the graph nodes. Nodes that run in parallel are part of the same super-step, while nodes that run sequentially belong to separate super-steps.

- The Graph describes one super-step; one iteration between agent and tools to achieve an outcome.

- Every user interaction is fresh
graph.invoke(State) call

- The reducer handles state updates during a super-step, but not between them.