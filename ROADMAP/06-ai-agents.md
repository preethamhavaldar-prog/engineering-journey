# AI Agents Roadmap

An agent is more than a chatbot: it combines a model with tools, context, state and a control loop to pursue a goal. Start with predictable workflows and add autonomy gradually.

## Foundations
- [ ] Call an LLM API safely
- [ ] Understand messages, roles, context windows and token limits
- [ ] Prompt design and structured outputs
- [ ] Tool/function calling
- [ ] State, memory and conversation management
- [ ] Retrieval-augmented generation (RAG)
- [ ] Embeddings and vector search
- [ ] Evaluation, tracing and error handling

## Agent engineering
- [ ] Define a narrow goal and success criteria
- [ ] Design tools with clear input/output schemas
- [ ] Separate planning from execution where useful
- [ ] Add guardrails and permission checks
- [ ] Handle retries, timeouts and tool failures
- [ ] Keep an audit trail of actions
- [ ] Add human approval for consequential actions
- [ ] Measure reliability, latency and cost

## Multi-agent systems — later
- [ ] Decide whether multiple agents are actually necessary
- [ ] Define roles and message contracts
- [ ] Coordinate tasks and shared state
- [ ] Prevent loops, duplicate work and conflicting actions
- [ ] Evaluate the whole workflow, not just each agent

## Project progression
1. A tool-using assistant that performs one safe task.
2. A research assistant that retrieves sources and produces cited notes.
3. A multi-step agent with a bounded workflow and approval points.
4. A multi-agent system only if it demonstrably improves the result.

Reference: [Microsoft AI Agents for Beginners](https://github.com/preethamhavaldar-prog/ai-agents-for-beginners) and [AI Engineering Hub](https://github.com/preethamhavaldar-prog/ai-engineering-hub).

For every agent, document: goal, tools, permissions, data sources, failure modes, evaluation set and cost.
