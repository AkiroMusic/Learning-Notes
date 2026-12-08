# Agent Skills: From Usage to Internals

### **I. Conceptual Evolution and Core Definition**

* **Evolution path**: Introduced by Anthropic (originally to improve Claude's performance on specific tasks) $\rightarrow$ quickly followed by industry tools (VS Code, Codex, Cursor, etc.) $\rightarrow$ officially released as an open standard (supporting cross-platform, cross-product reuse) $\rightarrow$ evolved into a general design pattern in the AI Agent field.
* **Core definition**: A standardized "instruction document" and capability extension pack that an LLM consults on demand.
* **Core value**: Codify the handling rules and output specifications for specific tasks, eliminating the cost of repeatedly entering long prompts in every conversation.

---

### **II. Basic File Structure (`SKILL.md`)**

Each Agent Skill corresponds to an independent folder (the folder name is the skill name, e.g., stored under the `~/.claude/skills/` directory), and it must contain the core definition file `SKILL.md`, which consists of two parts:

* **Metadata layer**
  * **Format**: A block at the head of the file wrapped by `---` (YAML Frontmatter).
  * **Core attributes**: `name` (the open standard requires it to match the folder name; it may be omitted in Claude Code, in which case the directory name is used by default), `description` (explains to the LLM what the skill does and where it applies). **Field names are case-sensitive**; the lowercase `name` / `description` must be used.
* **Instruction layer**
  * **Format**: The remaining body of `SKILL.md`.
  * **Core content**: Detailed rules, steps, and output formats that the LLM must follow when performing the task.

---

### **III. Basic Operating Mechanism: On-Demand Loading**

* **Collaborating roles**: the user, the host client (e.g., Claude Code), and the underlying LLM (e.g., Claude).
* **Reasoning and execution chain**:
  1. **Directory sync**: The user enters a request $\rightarrow$ the client sends "the user request + the metadata of all skills (only `name` and `description`)" to the LLM.
  2. **Intent routing**: The LLM searches the lightweight directory and determines that the request matches a certain skill $\rightarrow$ requests the client to invoke that skill.
  3. **Instruction injection**: The client reads the full body of the matched skill's `SKILL.md` $\rightarrow$ sends "the user request + the complete `SKILL.md` content" together to the LLM.
  4. **Standardized output**: The LLM strictly follows the instruction layer requirements to generate and return a response.
* **Key takeaway**: Metadata is always visible, while specific instructions are read only after a match. Through the **on-demand loading** mechanism, irrelevant instructions are prevented from occupying context, greatly saving tokens.

---

### **IV. Advanced Components: Reference and Script**

* **Reasoning logic (pain point)**: If all the bulky background knowledge or regulations are written into `SKILL.md`, the main file becomes extremely bloated; when executing routine sub-tasks that do not need such auxiliary knowledge, this causes serious context token waste. Therefore, external resource files are introduced to enable finer-grained conditional triggering.

| Dimension              | Reference                                                                                       | Script                                                                                                                       |
| :--------------------- | :---------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- |
| **Core definition**    | External static documents storing specialized knowledge and specification details (e.g., `.md` files) | External code files that perform concrete automated operations (e.g., `.py` scripts)                                        |
| **Trigger mechanism**  | Trigger conditions are declared in `SKILL.md`; when the LLM judges that the conditions are met, the client reads the file content | Trigger conditions and invocation methods are declared in `SKILL.md`; when the LLM judges that the conditions are met, the client runs the code directly |
| **Interaction mode**   | **Read-only, never run**: the file content is fully loaded into the model context for reference | **Normally run-only, never read**: the client only executes the script and retrieves the result; the source code does not enter the context; if the script fails or the instructions are unclear, the source may be read for troubleshooting |
| **Token consumption**  | **Consumes tokens** (zero when not triggered; once triggered, occupies context according to document size) | **Almost zero token consumption** (no matter how complex the code, the source never enters the model context)               |

* **Script writing pitfall-avoidance takeaway**: The execution commands and parameter specifications of the script must be clearly stated in `SKILL.md`; if unclear instructions cause the script to fail, the client is forced to read the source code to troubleshoot, thereby consuming extra context tokens.

---

### **V. Underlying Architecture: Progressive Disclosure Mechanism**

Agent Skill achieves extreme optimization of context token consumption through a three-layer progressive architecture:

```mermaid
flowchart TD
    A["Layer 1: Metadata Layer"] -->|"intent match hit"| B["Layer 2: Instruction Layer"]
    B -->|"specific sub-condition met"| C["Layer 3: Resources Layer"]
    C --> D["Reference: read into context on demand"]
    C --> E["Script: executed in the external environment on demand"]
```

* **Layer 1: Metadata layer**
  * **Content**: The `name` and `description` of all skills.
  * **Loading mechanism**: **Always loaded**. As the LLM's global lightweight directory, it participates in intent matching before every conversation.
* **Layer 2: Instruction layer**
  * **Content**: The body of `SKILL.md` excluding the metadata.
  * **Loading mechanism**: **Loaded on demand**. The instruction body of a skill is loaded only when the LLM determines that the user request matches that skill.
* **Layer 3: Resources layer**
  * **Content**: Includes `Reference`, `Script`, and `Assets` (static assets; the definition overlaps with the Reference section).
  * **Loading mechanism**: **On-demand within on-demand (condition-triggered)**. Only when, while executing the layer-2 instructions, the model determines that the task touches a specific sub-condition does it read the corresponding Reference or execute the corresponding Script.

---

### **VI. Technology Selection: Differences and Synergy Between Agent Skills and MCP**

* **Official core distinction**: `MCP connects Claude to external services. Skills extend what Claude knows, including how to use those services effectively.` (Claude Code Docs, "MCP vs Skill")
  * **MCP (Model Context Protocol)**: Responsible for **connecting to external systems and supplying data** (obtaining external system state and data).
  * **Agent Skill**: Responsible for **defining knowledge and workflow specifications** (guiding the LLM on how to process, organize, and output data).
* **Functional overlap and boundary reasoning**:
  * **Overlap**: Agent Skill can implement data connection logic through built-in `Script`, and in a host environment with network and credentials it can replace part of MCP's connection work (Skills in the Claude API run in a network-less sandbox and cannot directly connect to external systems).
  * **Essential difference**: MCP is an open protocol connecting AI applications with external systems, and its server implementation (MCP Server) is an independently running program/service; Agent Skill is a folder centered on `SKILL.md` (optionally with scripts and resources), loaded on demand by the Agent.
  * **Capability difference**: There is no fixed ranking between the two in terms of security and stability; it depends on the sandbox, permission model, authentication method, and implementation quality. MCP is more mature in authentication, permission control, and structured tool interfaces; the advantage of Skills is being lightweight, readable, and easy to iterate. Selection should be based on the permission model, network requirements, and operational capability, rather than a simple ranking of strengths.
* **Key selection takeaway**: Being able to implement something does not mean it is suitable to implement it that way. For interaction with complex external systems and data exchange requiring high security and stability, choose **MCP**; for business rule constraints, workflow orchestration, and lightweight automation operations, choose **Agent Skill**; in complex business scenarios, combine **MCP (supplying data) with Agent Skills (using data)**.
