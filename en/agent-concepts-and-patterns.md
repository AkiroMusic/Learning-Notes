# Agents: Concepts, Principles, and Construction Patterns

### **I. Core Definition and Derivation of an Agent**

* **Underlying limitation of LLMs**: They only have logical reasoning and question-answering capabilities; they cannot perceive the external environment (cannot actively read unknown information) or change the external environment (cannot directly operate external systems).
* **Breakthrough logic**: Connect tools (Tools) to the LLM; a tool is essentially an executable function (e.g., reading/writing files, running terminal commands), serving as the LLM's "senses and limbs".
* **Core definition of an Agent**: $\text{Agent} = \text{LLM (brain)} + \text{Tools (senses and limbs)} + \text{Main program (control flow)}$, that is, an intelligent program capable of autonomously perceiving and changing the external environment and completing tasks through a fully automated process.

---

### **II. The ReAct Pattern (Reasoning and Acting)**

#### **1. Core Concepts and the Operating Loop**
* **Core definition**: An operating mode that combines thinking and acting; currently the most mainstream Agent construction paradigm.
* **Four core primitives**:
  * **Thought**: Decompose the task, analyze the current state, and decide the next action and whether a tool call is needed.
  * **Action**: Issue a tool call request (specifying the tool name and parameters).
  * **Observation**: Obtain the result returned after tool execution.
  * **Final Answer**: When the task is complete and no further tool calls are needed, output the final conclusion (a common convention in engineering frameworks; the termination action in the original ReAct paper is `finish[answer]`).
* **State transition logic**:
  $$\text{User input} \rightarrow \text{Thought} \rightarrow \begin{cases} \text{Tool needed} \rightarrow \text{Action} \rightarrow \text{Observation} \rightarrow \text{back to the Thought loop} \\ \text{No tool needed} \rightarrow \text{Final Answer (process ends)} \end{cases}$$

#### **2. Underlying Implementation Principle: System Prompt**
* **Driving mechanism**: The original ReAct was implemented with few-shot prompting and did not require model fine-tuning; the paper also fine-tuned small models on ReAct trajectories and achieved better results. Engineering implementations fall into two main categories: (1) **text protocol**: the system prompt constrains the `Thought` / `Action` / `Observation` format, and the host parses the text (XML tags are one such implementation); (2) **native function calling**: the platform passes in the tool schema and the model returns structured calls directly, with no text parsing required.
* **Five core modules of the system prompt**:
  1. **Responsibility description**: Instruct the model to decompose the task and strictly follow the `Thought` $\rightarrow$ `Action` $\rightarrow$ `Observation` loop until it reaches a `Final Answer`.
  2. **Few-shot examples**: Provide standard examples of multi-turn interaction tag output.
  3. **List of available tools**: Declare tool function names, functional descriptions, and parameter signatures.
  4. **Notes**: Define format constraints and boundary rules.
  5. **Environment information**: Dynamically inject context such as the current operating system, working directory, and file list.

#### **3. Code Architecture and Timing Logic**
* **Key takeaway**: The LLM itself cannot execute tools; it only outputs a structured "call request"; what actually executes function calls is the **Agent main program**.
* **Three system elements**: the Agent main program (chaining the control flow), the LLM (reasoning and decision-making), and the tool library (underlying functions).
* **Core `while` loop logic of the main program (the `run` function)**:
  1. **Initialize context**: Render dynamic placeholders (tool list, environment information) through a template, and concatenate them into the initial `messages` list (system prompt + user task).
  2. **Request the model**: Pass `messages` to the LLM, obtain the response, and extract and print the `Thought`.
  3. **Termination check**: Detect whether the response contains `Final Answer`; if so, return the result directly and break out of the loop.
  4. **Action parsing and safety interception**: If not terminated, parse the function name and parameters in `Action`; if a high-risk operation is involved (e.g., running a terminal command), suspend and request manual user confirmation.
  5. **Tool execution and state append**: Call the corresponding local function, wrap the returned result as an `Observation`, append it to the `messages` history list, and enter the next `while` loop.

---

### **III. The Plan-and-Execute Pattern (Plan First, Then Execute)**

#### **1. Core Concepts and Component Architecture**
* **Core definition**: An architectural pattern that first generates a global to-do list, then executes it step by step, and after each step dynamically revises the plan based on the latest feedback (highly flexible, supports an Agent nesting another Agent).
* **Four core components**:
  * **Agent main program**: Responsible for global state transitions, history maintenance, and module communication scheduling.
  * **Plan model**: Receives the user's initial task and generates an initial multi-step execution plan.
  * **Executor Agent**: Responsible for independently completing a single step in the plan (internally it is usually a ReAct Agent equipped with specific tools; the main framework does not care about its internal implementation).
  * **Replan model**: Combines historical execution results to dynamically update the remaining plan or directly output the final answer (may be the same model as the Plan model).

#### **2. Runtime Sequence and Dynamic Revision Logic**
1. **Initial planning (Plan)**: The user submits a task $\rightarrow$ the main program forwards it to the Plan model $\rightarrow$ an initial list of steps is generated.
2. **Single-step execution (Execute)**: The main program extracts the **first step** of the current plan $\rightarrow$ hands it to the Executor Agent to run independently $\rightarrow$ the single-step result is returned, and the main program appends it to the **historical execution record**.
3. **Dynamic replanning (Replan)**: The main program sends **the user's original question + the current execution plan + the historical execution record** together to the Replan model.
4. **Plan revision mechanism**:
   * Remove completed steps.
   * Use the prerequisite results already obtained to rewrite subsequent vague steps into precise instructions.
5. **Branch decision and loop termination**:
   * **Not finished**: The Replan model returns a **new execution plan** $\rightarrow$ the main program continues to extract the first step of the new plan, repeating the "single-step execution $\rightarrow$ dynamic replanning" loop.
   * **Finished**: When all steps have been executed and the information is sufficient to answer the original question, the Replan model no longer returns a plan and directly returns the **final answer** $\rightarrow$ the main program forwards it to the user, and the process terminates.
