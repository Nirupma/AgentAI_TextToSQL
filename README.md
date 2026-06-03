# Text-to-SQL AI Agent using LangGraph

- Takes natural language question
- Converts it into SQL
- Runs SQL on MySQL
- Converts result into human answer

**High-level pipeline**

User Question
      ↓
Get Schema
      ↓
Generate SQL
      ↓
Validate SQL (security layer)
      ↓
Execute SQL
      ↓
Generate Final Answer
      ↓
Response to user

**Single-agent, multi-step LangGraph workflow (state machine agent)**
- One LLM (ChatOpenAI)
- One shared state (AgentState)
- One linear pipeline
- No independent reasoning agents

**LangGraph:**

✔ Step-by-step control
✔ State management
✔ Branching / loops (future upgrade)
✔ Debuggable AI pipeline
✔ Production-grade agent design

**AgentState**
Shared dictionary that travels through every node in the graph.

Each node:
- reads from it
- writes to it

Without state:
Each node would need parameters passed manually.

With LangGraph, all nodes read and update a common state object.

State
 ├─ question
 ├─ schema
 ├─ sql_query
 ├─ query_result
 ├─ final_answer
 └─ error

are called:
      TypedDict fields (or keys)

They define the expected keys of a dictionary.

state: AgentState = {
    "question": "How many students?"
}

state["question"]
TypedDict fields (dictionary keys with type annotations)