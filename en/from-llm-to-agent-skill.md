# From LLM to Agent Skill

### **I. Core Evolution Skeleton**

```mermaid
graph LR
    A[LLM Large Language Model] -->|Smallest processing unit| B[Token]
    B -->|Sum of a single input| C[Context]
    C -->|Capacity limit and retrieval optimization| D[Context Window / RAG]
    C -->|Instruction and rule constraints| E[Prompt]
    E -->|Overcoming limits of environment perception| F[Tool - External Tool]
    F -->|Standardized access protocol (optional)| G[MCP - Model Context Protocol]
    F -->|Multi-step autonomous planning and execution| H[Agent]
    H -->|Specification documents loaded on demand| I[Agent Skill]
```

---

### **II. Foundations: Models and Data Representation**

#### **1. LLM (Large Language Model)**
* **Core definition**: A probabilistic-prediction mathematical function trained on the Transformer architecture (matrix operations under the hood).
* **Reasoning logic**: Receive the current text sequence $\rightarrow$ compute and predict the next high-probability token $\rightarrow$ append the newly generated token to the end of the original input sequence $\rightarrow$ repeat autoregressive prediction $\rightarrow$ until the end-of-sequence identifier (EOS) is generated or termination conditions such as `max_tokens` or stop sequences are reached.
* **Key takeaway**: An LLM is essentially a token-by-token "word-chaining" machine; autoregressive token-by-token generation makes streaming output possible (whether streaming is actually used depends on the implementation); the model itself only processes numbers and does not directly understand human natural language.

#### **2. Token and Tokenizer**
* **Core definition**:
  * **Token**: The smallest text processing unit that an LLM receives as input and produces as output.
  * **Token ID**: A numeric ID uniquely bound to each token.
  * **Tokenizer**: An intermediate translation component responsible for bidirectional conversion between human text and model numbers (usually trained with the BPE algorithm).
* **Reasoning logic**:
  * **Encoding**: Input text $\rightarrow$ **split** into the smallest fragments (tokens) $\rightarrow$ **map** to a sequence of numbers (a list of token IDs) $\rightarrow$ fed into the model for computation.
  * **Decoding**: The model outputs one token ID at a time $\rightarrow$ directly **map** it back to the text token (no splitting is needed for a single-step output).
* **Key takeaway**: Tokens do not map one-to-one to "characters" or "words" in natural language; the splitting rules are pre-trained by the tokenizer (e.g., BPE) on a corpus and fixed before model training; a rough conversion is $1\text{ Token} \approx 0.75\text{ English word} \approx 1 \sim 1.5\text{ Chinese characters}$ (the exact ratio varies with the model's tokenizer).

---

### **III. Memory and Control: Context and Prompts**

#### **1. Context**
* **Core definition**: The total amount of information an LLM receives when handling a task in a single pass (acting as the model's "temporary memory").
* **Reasoning logic**: As a pure mathematical function, an LLM is a stateless system with no memory across turns $\rightarrow$ every time the application sends a request, it must repackage and send the complete conversation history, the current input, and related configuration $\rightarrow$ the model reads the fully concatenated information to achieve coherent conversation.
* **Key takeaway**: The internal composition of Context contains five elements: system prompt, user prompt, complete conversation history, the list of available tools, and the tokens the model is currently appending one by one.

#### **2. Context Window and RAG (Retrieval-Augmented Generation)**
* **Core definition**:
  * **Context Window**: The maximum number of tokens a model's single Context can hold.
  * **RAG**: An on-demand fragment retrieval and context injection technique for very large external knowledge bases.
* **Reasoning logic**: External documents are too large $\rightarrow$ stuffing everything into Context would exceed the Context Window capacity or cause extremely high compute cost and latency $\rightarrow$ use a retrieval mechanism to first extract the few slices from the knowledge base that best match the question $\rightarrow$ concatenate only the relevant fragments into Context and send them to the model.
* **Key takeaway**: The Context Window determines the information boundary of a single pass, while RAG achieves low-cost knowledge extension through "retrieve first, concatenate later" without blowing up the window.

#### **3. Prompt**
* **Core definition**: The specific question, task instruction, or behavioral constraint issued to an LLM.
* **Classification and comparison**:

| Dimension                | User Prompt                                    | System Prompt                                              |
| :----------------------- | :--------------------------------------------- | :--------------------------------------------------------- |
| **Configured by**        | End user (typed in real time in the chat box)  | Developer (preset in the backend, invisible to users)      |
| **Core responsibility**  | States the specific task or question at hand   | Defines the model's persona, behavioral boundaries, and working rules |
| **Effect**               | Determines what the model "does" right now     | Determines "who" the model is and "by what rules it works" |

* **Key takeaway**: The clarity, specificity, and explicitness of a Prompt directly determine the quality of the model's output; the System Prompt and User Prompt work together to ensure the model fulfills specific needs within the established rule framework.

---

### **IV. Capability Extension: External Tools and Standard Protocols**

#### **1. Tool (Tool / Function Calling)**
* **Core definition**: An external function (Function) that an LLM calls indirectly to perceive real-time information or affect the external environment.
* **Reasoning logic**:
  1. **Capability gap**: LLMs are limited by the training corpus cutoff and a pure text generation mechanism, and cannot directly obtain real-time data or operate external systems.
  2. **Collaborative architecture**: Introduce a **platform (host program code)** as the hub for information transfer and execution, connecting the user, the LLM, and external tools.
  3. **Complete interaction chain**: The user's question goes to the platform $\rightarrow$ the platform sends [user question + list of available tools] to the model $\rightarrow$ the model analyzes the need and **outputs a structured call instruction text** (including tool name and parameters) $\rightarrow$ the platform parses the instruction and **actually executes the underlying function** $\rightarrow$ the tool returns data to the platform $\rightarrow$ the platform passes the result back to the model $\rightarrow$ the model summarizes it in natural language and returns it to the user.
* **Key takeaway**: **An LLM never executes tools itself**; the model's only capability is outputting text; the model is only responsible for "choosing tools (generating parameter instructions)" and "summarizing results", while the actual tool invocation is performed entirely by **platform code**.

#### **2. MCP (Model Context Protocol)**
* **Core definition**: An open protocol connecting AI applications (Host/Client) with external systems (data sources, tools, workflows); its server (MCP Server) can expose primitives such as tools, resources, and prompts.
* **Reasoning logic**: Different model vendors and platforms each define proprietary tool definition formats and integration specifications $\rightarrow$ developers must write multiple sets of adapter code for the same tool across platforms $\rightarrow$ the MCP protocol is introduced to unify tool description and communication standards.
* **Key takeaway**: MCP is the universal standard interface of the AI tool ecosystem (analogous to a Type-C port), enabling "develop once, reuse on all platforms" and fully decoupling tool development from the underlying platform.

---

### **V. Autonomous Evolution: Agents and Skill Consolidation**

#### **1. Agent**
* **Core definition**: A program system with autonomous planning capability that can call multiple tools in a loop and keep operating until it ultimately solves a complex user task.
* **Reasoning logic**: For complex goals with multiple steps and conditional branches, a single tool call cannot finish the job $\rightarrow$ the system starts a loop: the model thinks about the current state $\rightarrow$ decides the next action and requests a tool call $\rightarrow$ the platform executes it and feeds back the environment result $\rightarrow$ the model reasons again and plans the next step based on the new result $\rightarrow$ the loop repeats until all sub-goals are achieved, then outputs the final conclusion (typical construction paradigms include ReAct and Plan-and-Execute).
* **Key takeaway**: An ordinary LLM is passive "question-and-answer" generation, whereas the essence of an Agent is a closed-loop system of **"multi-step autonomous reasoning and planning + tool-chain loop execution"**.

#### **2. Agent Skill**
* **Core definition**: Standard operating instructions organized as a folder (centered on `SKILL.md`, optionally with `scripts/`, `references/`, and `assets/`); it can be stored in a personal or project directory or a plugin, or uploaded via API / claude.ai or provided by an MCP Server, for an Agent to load on demand.
* **Reasoning logic**:
  1. **Frequent pain point**: Specific tasks often depend on complex private judgment rules, fixed execution steps, and strict output formats; retyping long rules in the User Prompt on every question makes interaction extremely cumbersome; hardcoding them all into the global System Prompt would severely crowd and waste the Context Window.
  2. **Document structure split**: Divide the instruction document into two layers: the upper part is the **metadata layer** (at minimum containing `name` for the skill name and `description` for the skill description; field names are case-sensitive; it acts as the cover index); the lower part is the **instruction layer** (containing core goals, execution steps, judgment rules, output format, and few-shot examples).
  3. **Storage convention**: Create a new folder under the skills directory (e.g., `~/.claude/skills`); the folder name is usually identical to `name` (the open standard requires them to match; Claude Code is more lenient and defaults to the directory name when `name` is omitted); the core file inside must be named **`SKILL.md`**.
  4. **Progressive Disclosure mechanism**: On startup, the Agent only scans and loads the **metadata layer** (name and description) of all `SKILL.md` files; only when the user's current question is judged relevant to a certain skill does it dynamically read that skill's complete **instruction layer**, inject it into Context, and execute accordingly.
* **Key takeaway**: Agent Skill solidifies temporary, scattered complex Prompts into reusable standardized process specifications, and through the progressive disclosure mechanism of "metadata preloading + on-demand instruction layer loading", it greatly saves token consumption while achieving automated standard operations.
