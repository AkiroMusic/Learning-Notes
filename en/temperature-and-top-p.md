# Temperature & Top-p

### **I. Core Principle of LLM Text Generation (Autoregressive Prediction)**

* **Core task**: Based on the current input context (user question + sequence of already generated tokens), predict the probability distribution of the next token, then let the decoding strategy (greedy or sampling) pick the specific token and append the newly generated word to the input for the next prediction cycle, until the special end-of-sequence identifier (EOS) is output.
* **Three-step prediction process**:
  1. **Generate scores (Logits)**: Iterate over the vocabulary (tens of thousands to hundreds of thousands of words) and use the neural network to compute a raw, unnormalized score for each candidate word, denoted $z_i$.
  2. **Convert to probabilities (Softmax)**: Selecting the highest-scoring token directly (greedy search) would make the same input produce completely fixed, rigid output. To balance plausibility and diversity, the Softmax function is used to map the raw scores $z_i$ into a probability distribution $P_i$ that sums to $1$:
     $$P_i = \frac{e^{z_i}}{\sum_{j=1}^{K} e^{z_j}}$$
     (where $z_i$ is the raw score of the $i$-th word, $K$ is the total number of words in the vocabulary, and $P_i$ is the predicted probability of the $i$-th word).
  3. **Weighted Sampling**: On a number axis from $0 \sim 100\%$, allocate each word an interval proportional to its probability; a generated random number falling into an interval selects that word, ensuring each candidate word's chance of being chosen strictly equals its probability.

---

### **II. Temperature: Reshaping the Gaps in the Probability Distribution**

* **Core definition**: Commonly seen in LLM chat interfaces and API parameters (e.g., Google AI Studio, OpenAI API), it is a coefficient (denoted $T$) acting on the **Logits scaling stage before Softmax**, used to adjust the probability gaps among candidate words.
* **Mathematical expression**: Before exponentiation, divide all raw scores $z_i$ by the temperature parameter $T$:
  $$P_i = \frac{e^{z_i / T}}{\sum_{j=1}^{K} e^{z_j / T}}$$
* **Derivation logic and key conclusions**:
  * **Default state ($T = 1$)**: Score values are not scaled; standard Softmax directly outputs the original probability distribution.
  * **Low-temperature state ($T < 1$, lower the parameter)**:
    * **Derivation logic**: $z_i / T$ multiplies the linear score differences between candidates $\to$ after the nonlinear natural exponential $e^x$, the gaps are dramatically widened $\to$ the top word's probability soars while the rest are compressed toward $0$.
    * **Key conclusion**: Widens inter-word probability gaps, producing "winner takes all" (a sharpened distribution); model output becomes highly deterministic, conservative, stable, and rigid (physical analogy: freezing at low temperature, molecules locked into a firm, certain structure).
  * **High-temperature state ($T > 1$, raise the parameter)**:
    * **Derivation logic**: $z_i / T$ compresses inter-word score differences by $1/T$ (each Logit moves toward $0$) $\to$ after Softmax the probability distribution flattens.
    * **Key conclusion**: Narrows inter-word probability gaps and weakens the advantage of head words, so long-tail low-probability words gain a notable chance of being selected and output opportunities become more even; model output is more random, diverse, and creative, but too high a value causes incoherence (physical analogy: heating at high temperature, molecules move violently and chaotically).
  * **Limiting behavior**: As $T \to 0$ (and the maximum Logit is unique), the distribution degenerates to one-hot (equivalent to greedy decoding); as $T \to \infty$ it approaches a uniform distribution over the vocabulary. Note that $T = 0$ causes division by zero, so practical implementations usually substitute a very small positive number.

---

### **III. Top-p (Nucleus Sampling): Dynamically Truncating Long-Tail Words**

* **Problem it addresses**: Under weighted sampling, the vast number of context-irrelevant low-probability "long-tail junk words" in the vocabulary still retain a tiny chance of being drawn; if hit, they noticeably degrade generation quality and can even derail subsequent content.
* **Core definition**: Top-p (**nucleus sampling**): $p$ is the **cumulative-probability threshold**; sort candidate words by probability in descending order, keep the smallest candidate set whose cumulative probability first reaches $p$, then re-normalize that set and sample from it.
* **Derivation and execution logic**:
  1. **Sort descending**: Order all candidate words by probability from high to low.
  2. **Accumulate and truncate**: Starting from the top-ranked word, accumulate probabilities downward; when the cumulative value **first reaches** threshold $p$, close the candidate pool immediately and discard all remaining long-tail words. (Note that $p$ is a threshold rather than a cap: the total probability of the retained set may slightly exceed $p$; for example, with probabilities `[0.6, 0.3, 0.1]` and $p = 0.8$, the first two are kept and the total probability is $0.9$.)
  3. **Re-normalization**: Scale up the probabilities of the retained head candidates in their original proportions so the total returns to $100\%$, then perform weighted sampling on the number axis.
* **Key conclusions**:
  * **Lower Top-p**: Tightens the admission threshold, keeping only a very small number of highly deterministic head words, reducing the risk of going off-topic and making output more conservative and stable.
  * **Raise Top-p**: Loosens the admission threshold, admitting more medium- and low-probability candidates for greater inclusiveness, making output more random and diverse.

---

### **IV. Parameter Comparison and Tuning Strategy**

| Comparison dimension | Temperature ($T$)                        | Top-p ($p$)                                  |
| :------------------- | :--------------------------------------- | :------------------------------------------- |
| **Intervention point** | Logits scaling stage before Softmax    | Sampling and filtering stage after probabilities are produced |
| **Core mechanism**   | Scales Logits, changing the **probability gaps** between candidate words | Sets a **cumulative-probability threshold** $p$ to control the truncation range of the candidate pool |
| **Effect of lowering** | Amplifies the head's advantage, winner takes all, output more stable and reproducible | Sharply cuts tail junk words, shrinks the candidate range, output focused and stable |
| **Effect of raising** | Flattens inter-word gaps, equalizes the distribution, output divergent and random | Relaxes the candidate pool, keeps more long-tail words, output rich and diverse |

* **Scenario-based tuning guidelines**:
  * **High parameter values (high $T$ / high $p$)**: Suitable for scenarios requiring divergent thinking and creativity (e.g., fiction writing, brainstorming, creative copywriting).
  * **Low parameter values (low $T$ / low $p$)**: Suitable for scenarios requiring stable, reproducible output (e.g., code generation, math problem solving, structured extraction). Note: reducing sampling randomness does not equal improving factual correctness—factuality still needs external verification; too low a $T$ can also cause repetition and degeneration.
  * **Coordination advice**: Although the two control randomness along different mathematical dimensions, their macro effects point the same way; OpenAI's official documentation generally recommends **adjusting only one of them** and leaving the other at its default. If both are genuinely used together, the standard order is: Logits → divide by $T$ → Softmax → top-p truncation → re-normalization → sampling (different implementations may vary slightly in order).
  * **Note: Top-k**: Keeps a fixed set of the $k$ highest-probability tokens ($k$ is a count, so the candidate set size is constant), playing a role similar to Top-p (whose set size adapts to the distribution); both are executed after temperature scaling and before sampling.
