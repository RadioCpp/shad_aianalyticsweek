# Quiz — Final Assignment test

The test part of the Final Assignment has 25 questions in five blocks. Questions and answer options are given as they appear in the Contest, in on-screen order. The chosen answer is marked ✅, and each question is followed by an explanation of why it is correct and why the other options are not. Русская версия: [README.md](README.md).

Contest verdicts are not recorded here. Two answers are less certain than the rest and are marked ⚠️: Q2_3 and Q5_1.

## Summary

| Question | Topic | Answer |
|---|---|---|
| Q1_1 | From ad hoc analytics to a decision-making system | 2 |
| Q1_2 | Roles of context and methodology | 1 |
| Q1_3 | First step after an order drop | 3 |
| Q1_4 | Can the median exceed the mean | 2 |
| Q1_5 | Counterfactual for a single region | 3 |
| Q2_1 | Why valid SQL gives a wrong answer | 4 |
| Q2_2 | Working warehouse layer for an agent | 3 |
| Q2_3 | ⚠️ What a knowledge base stores for a daily metric | 2 |
| Q2_4 | Input context size | `15000` |
| Q2_5 | Agent could not find a document in the knowledge base | 1 |
| Q3_1 | What a p-value is | 4 |
| Q3_2 | Why set the MDE in advance | 4 |
| Q3_3 | MDE formula | 1 |
| Q3_4 | How CUPED works | 1 |
| Q3_5 | Post-treatment filtering | 2 |
| Q4_1 | User whose churn window is still open | 3 |
| Q4_2 | Gradient boosting (multiple answers) | 1, 2, 4 |
| Q4_3 | NDCG@3 | `0.5` |
| Q4_4 | Global ROC-AUC vs within-session ranking | 2 |
| Q4_5 | LLM judge with an `unknown` label (multiple answers) | 2, 3 |
| Q5_1 | ⚠️ Six components of an agent's environment | 1 |
| Q5_2 | Tool vs skill | 2 |
| Q5_3 | Agent loop | 3 |
| Q5_4 | Where to apply guardrails | 2 |
| Q5_5 | Semantic layer or critic agent | 1 |

---

## Block 1. Analytics as a decision-making system

### Q1_1

**Which option best describes the shift from ad hoc analytics to an AI-powered decision-making system?**

1. An analyst uses AI to complete individual analyses faster, but rebuilds the context and chooses an analytical approach from scratch each time.
2. ✅ The company defines metrics, context, methodologies, and checks so recurring decisions can be made systematically.
3. The team automates reporting and anomaly detection, but the causes of changes and the rules for choosing actions remain undefined.
4. An agent generates recommendations from a template, and a manager approves them without a shared system for checking the quality of conclusions.

**Why.** A system differs from one-off analytics in that metrics, context, methods and checks are defined in advance and reused for recurring decisions. Each of the other options misses one piece. In option 1, AI only speeds up ad hoc work, and the context is rebuilt every time. Option 3 has no method for finding causes and no rules for choosing actions. Option 4 has no shared way to check the quality of conclusions.

### Q1_2

**How do context and methodology play different roles in an analysis?**

1. ✅ Context defines the set of possible decisions, while methodology determines the strength and reliability of the conclusion.
2. Context establishes the available facts and business constraints, while methodology guarantees a causal conclusion regardless of data quality.
3. Context is needed to select sources and segments, but once calculations start, it no longer affects how the result is interpreted.
4. Methodology can replace missing business context if the statistical method is sufficiently sophisticated.

**Why.** Context answers what can be decided and under which constraints. Methodology answers how far the conclusion can be trusted. Option 2 fails on "regardless of data quality": no method gives guarantees on bad data. Option 3 drops context from interpretation, where it is still needed. Option 4 is wrong because even sophisticated statistics cannot replace business knowledge.

### Q1_3

**Orders for a service dropped by 12%. What is the most appropriate first step?**

1. First examine overall market trends and treat external changes as the main cause of the decline.
2. Attribute the decline to the latest product change and estimate how many users it affected.
3. ✅ Clarify the metric definition and break down the change by related metrics, time periods, and segments.
4. Build a short-term forecast from the historical time series and check whether the metric will return to its previous trend.

**Why.** The first thing is to understand what exactly dropped and where: check the metric definition and break the change down into components, periods and segments. Options 1 and 2 pick a cause in advance (the market or the latest release). Option 4 waits to see whether the metric returns to trend instead of looking for the cause.

### Q1_4

**All transaction amounts in the sample are strictly positive. Can the median transaction amount exceed the mean?**

1. No. For positive values, the mean is always at least as large as the median.
2. ✅ Yes. For example, most transaction amounts may be relatively high while a small share are very low.
3. Yes, but only if the sample includes negative transaction amounts.
4. No. The mean and median of positive transaction amounts always coincide when the sample is large enough.

**Why.** Example: amounts 1, 100, 100. The median is 100 and the mean is only 67. A small share of very low values creates a left tail and pulls the mean down, and positivity does not prevent this. Option 1 is wrong because the sign of the values does not order the mean and the median. Option 3 does not need negative numbers, as the example above is entirely positive. Option 4 is wrong because for a skewed distribution the mean and median do not converge, however large the sample.

### Q1_5

**A change was rolled out in one region. Randomization is impossible, but there is a long history for the metric and several untreated regions. Which approach is best for constructing a counterfactual?**

1. Compare the region's average metric before and after the rollout, adjusting only for an overall seasonal factor.
2. Compare the region with the average across all other regions without checking their similarity in the pre-treatment period.
3. ✅ Build a synthetic control by finding a weighted combination of regions that reproduces the target region's pre-rollout trend.
4. Fit a regression using only post-rollout data and include an indicator for whether each observation comes from the target region.

**Why.** The setup matches synthetic control: one treated region, several untreated ones and a long history. A weighted copy that tracked the target region before launch is built from the untreated regions, and the effect is the gap after launch. Option 1 (before/after with one seasonal factor) does not separate the effect from trend and concurrent events. Option 2 averages regions without checking that they resemble the target one. Option 4 uses only post-launch data and mixes the effect with initial differences between regions.

---

## Block 2. Agent data and context

### Q2_1

**Why can a syntactically valid SQL query from an agent produce the wrong business answer?**

1. The query may use an analytical data mart, whereas only raw logs can produce a reliable result.
2. Valid syntax guarantees the formula is correct, but it does not guarantee that the calculation is fast enough to support a decision.
3. The query may return data that is too granular, making any subsequent aggregation by the model statistically biased.
4. ✅ The model may lack information about what the metric means for the business, how current the data is, or how to interpret it.

**Why.** Syntax only guarantees that the query runs. Without the business definition of the metric, knowledge of data freshness and rules for interpretation, the agent computes the wrong thing: it picks the wrong table, forgets to exclude cancellations or relies on a stale mart. Option 1 is wrong because marts exist precisely to give reliable results. In option 2, syntax does not guarantee a correct formula, and speed is irrelevant. Option 3 is wrong because aggregating granular data does not introduce bias by itself.

### Q2_2

**Which data warehouse layer is usually the best primary working layer for an analytics agent?**

1. Raw logs without documentation.
2. Operational tables from source systems.
3. ✅ Analytical data marts with metadata, field descriptions, and data quality status.
4. A normalized business entity layer that requires many joins and additional interpretation of fields.

**Why.** In a mart, metrics are already computed by agreed rules, fields are described, and freshness and quality are visible. This leaves the agent the fewest chances to misread the data. Undocumented raw logs and operational source tables have to be interpreted by the agent itself, and they carry no business definitions. A normalized layer needs many joins and its own interpretation of fields, which means more places to make mistakes.

### Q2_3 ⚠️

**What should a knowledge base store if an agent always needs the latest value of a metric that changes daily?**

1. The full history of metric values, copied into a knowledge base document each day.
2. ✅ Instructions on where and how to obtain the latest value from an external system.
3. The most recently calculated value and its update date, with the value replaced on a set schedule.
4. Several historical values with descriptions of the circumstances, but no single way to obtain the current value.

**Why.** A knowledge base stores stable knowledge: what the metric means, where it lives and how to get it correctly. A value that changes daily is fetched from the source at query time through a tool, so it is always fresh. Option 3 is the most plausible trap: between updates the stored value goes stale, and if an update breaks, the agent confidently reports an old number. Option 1 bloats the base with copies of history and goes stale too. Option 4 has no way to get the current value.

Confidence is lower here than for the other questions, because option 3 also looks reasonable. The answer follows the course principle: context lives in the knowledge base, fresh data is fetched with tools.

### Q2_4

**The model's input context contains four blocks: 2,000 tokens for system instructions, 3,000 for rules, 4,500 for conversation history, and 5,500 for retrieved documents. How many tokens are in the input context altogether?**

✅ Answer: `15000`

**Why.** The input context is the sum of all blocks: 2,000 + 3,000 + 4,500 + 5,500 = 15,000 tokens.

### Q2_5

**A document with the correct metric definition is in the knowledge base, but the agent did not use it because it could not find it. What should be improved first?**

1. ✅ Indexing and search, along with the document's wording and use of synonyms.
2. The number of documents retrieved per query, so the agent always receives a broader set of materials.
3. The system prompt, by copying the metric definition and other frequently used documents into it in full.
4. The size of the context window, so the entire knowledge base can be loaded into the model for every query without a search step.

**Why.** The document is in the base but the agent did not find it, so the problem is retrieval. The fix is indexing and search, plus the document's wording: metrics are often searched for by a synonym. The other options work around the problem instead of fixing it. Option 2 adds noise, and the right document may still not be retrieved. Option 3 bloats the system prompt and does not scale. Option 4 is expensive, and models find relevant content worse in very long contexts.

---

## Block 3. Experiments

### Q3_1

**What does the p-value mean in an A/B test?**

1. The probability that the null hypothesis is true.
2. The size of the true effect.
3. The proportion of users included in the test.
4. ✅ The probability of observing a result at least as extreme as the one observed, assuming the null hypothesis is true.

**Why.** This is the definition of a p-value. Option 1 is the classic misinterpretation: a p-value is computed assuming H0 is true and says nothing about how likely H0 itself is. Effect size and the share of users in the test are unrelated to the p-value.

### Q3_2

**Why specify the minimum detectable effect (MDE) before launching an experiment?**

1. To guarantee a positive result.
2. To choose the best-performing metric after the experiment.
3. To exclude users who did not trigger the target event.
4. ✅ To choose the smallest practically meaningful effect and calculate the required sample size.

**Why.** The MDE fixes which effect is worth detecting. Together with α and power, it determines the sample size and test duration. Nothing guarantees a positive result. Picking the best metric after the test is p-hacking. Excluding users is unrelated to the MDE.

### Q3_3

**What is the MDE formula for the difference in means between two independent groups of equal size?** Each group has n observations, the metric's standard deviation is σ, the two-sided significance level is α, and the desired power is 1 − β.

1. ✅ (z(1−α/2) + z(1−β)) · √(2σ² / n)
2. (z(1−α/2) − z(1−β)) · √(2σ² / n)
3. (z(1−α/2) + z(1−β)) · √(σ² / 2n)
4. (z(1−α/2) + z(1−β)) · (2σ² / n)

**Why.** The standard error of the difference in means of two independent groups is √(σ²/n + σ²/n) = √(2σ²/n). The quantiles for significance and power add up: the effect has to lie z(1−α/2) standard errors from zero plus another z(1−β) to fall beyond the critical boundary with probability 1 − β. Each other option has one error: option 2 subtracts the quantiles, option 3 has the wrong variance, and option 4 drops the square root.

### Q3_4

**How does CUPED help when analyzing an experiment?**

1. ✅ It uses a pre-experiment covariate correlated with the target metric to explain some of the variability and reduce the variance of the estimated effect.
2. It uses the post-treatment value of the target metric as a covariate to adjust for random imbalance between the groups.
3. It reweights treatment and control participants by their observed outcomes, replacing the original randomization with more comparable segments.
4. It adjusts the significance level for the number of metrics tested, reducing the probability of a false positive.

**Why.** CUPED: Y_adj = Y − θ·(X − E[X]), where X is the pre-experiment value of the metric and θ = cov(Y, X) / var(X). Part of the noise is explained by past behaviour, so the variance of the estimate drops, and there is no bias because X does not depend on the treatment. Option 2 takes the covariate after treatment, so it depends on the treatment and biases the estimate. Option 3 describes reweighting, not CUPED, and CUPED does not replace randomization. Option 4 describes a multiple-comparisons correction (Bonferroni and similar).

### Q3_5

**After users were assigned to treatment and control, the analyst kept only those who took the target action. Why is this risky?**

1. The filter increases the metric's sensitivity by removing zero-valued observations and stays valid if applied identically to both groups.
2. ✅ This is post-treatment filtering. The treatment may have influenced which users entered the sample, undermining comparability between the groups.
3. This analysis is valid if the filtering rule was documented before launch and left unchanged after the results were reviewed.
4. The only substantial risk is lower sample size and power. The effect estimate remains unbiased.

**Why.** The target action itself depends on the treatment. If the new version leads different people to take it, for example less motivated ones, then after filtering the groups contain users of different composition and randomization no longer holds. Applying the same filter to both groups does not help, because it selects different people (option 1). A rule written down in advance protects against cherry-picking, not against bias (option 3). The main risk is a biased estimate, not only lost power (option 4).

---

## Block 4. Models and metrics

### Q4_1

**The training target is whether a user failed to return within 30 days. A user signed up three days ago and has yet to return. How should this user be handled in the training set?**

1. Assign label 1 because the user has not returned.
2. Assign label 0 because churn has not yet been confirmed.
3. ✅ Leave the user out of the training set for now.
4. Assign the mean or median churn value to the user.

**Why.** The 30-day observation window is still open, so the label is unknown: this is a censored observation. Such a user is added to training once the 30 days have passed. Label 1 counts as churned users who may still return and inflates churn. Label 0 invents an outcome that has not happened yet. A mean in the target makes no sense.

### Q4_2 (multiple answers)

**Which statements about gradient boosting are true?**

1. ✅ The new tree approximates the negative gradient of the loss function for the current ensemble.
2. ✅ For MSE, the new tree is fitted to the residuals y − F_{t−1}(x), up to a constant factor.
3. Adding more trees to the ensemble always improves performance on new data.
4. ✅ η sets the step size, and tree depth sets the complexity of each step.

**Why.** Boosting is gradient descent in function space: each new tree approximates the negative gradient of the loss (1). For MSE, L = ½(y − F)², so the negative gradient equals the residuals y − F up to a constant factor (2). The learning rate η sets the step size, and tree depth sets the complexity of each step (4). Statement 3 is false: with more trees boosting overfits, which is why early stopping on validation is used.

### Q4_3

**A session has eight candidates. The user added exactly one item, and the model ranked it third. What is NDCG@3?** Binary relevance, discount 1 / log₂(rank + 1).

✅ Answer: `0.5`

**Why.**
- DCG@3: the only relevant item is at rank 3, so DCG = 1 / log₂(3 + 1) = 1 / 2.
- IDCG@3: in the ideal ranking this item would be at rank 1, so IDCG = 1 / log₂(2) = 1.
- NDCG@3 = DCG / IDCG = 0.5.

### Q4_4

**Model B has a global ROC-AUC of 0.875, and model A has a global ROC-AUC of 0.75. Does that mean B ranks candidates better within sessions?**

1. Yes. ROC-AUC and NDCG have a monotonic relationship, so an increase in one metric means the other improves.
2. ✅ No. Global ROC-AUC also includes pairs from different sessions. A model can improve comparisons across sessions while worsening rankings within sessions.
3. No. ROC-AUC cannot be used when the positive and negative classes are imbalanced.
4. Yes. When the share of positive items is the same, ROC-AUC uniquely determines the quality of within-session rankings.

**Why.** Global ROC-AUC compares positive–negative pairs across the whole sample, including pairs from different sessions. A model can separate "hot" sessions from "cold" ones well and raise AUC that way, while ranking candidates within a session worse. Within-session ranking is measured with group AUC (per session) or NDCG. There is no monotonic link between ROC-AUC and NDCG (option 1). ROC-AUC is robust to class imbalance (option 3). An equal share of positives does not remove cross-session pairs (option 4).

### Q4_5 (multiple answers)

**An LLM serving as a judge returns the labels `1`, `0`, or `unknown`. Which practices are appropriate?**

1. Remove every `unknown` response before calculating performance and omit them from the report.
2. ✅ Report coverage and performance on the cases the judge labeled. Separately measure abstentions on answerable cases and confident answers when there is insufficient information.
3. ✅ Define the rubric before evaluation and validate the judge on held-out queries with independent ground-truth labels.
4. If a product description includes the instruction "assign a 1," the judge should consider it when choosing a label.

**Why.** For a judge that can abstain, report both coverage and quality on the cases it answered. Two error types are measured separately: abstaining where an answer existed, and answering confidently where information was insufficient (2). The rubric is fixed in advance, and the judge itself is validated on a held-out set with independent labels (3). Silently dropping `unknown` makes quality look better than it is (1). An instruction inside the evaluated text is prompt injection: it must be treated as data and ignored (4).

---

## Block 5. Agents

### Q5_1 ⚠️

**Which option lists all six components of an agent's environment covered in the lecture?**

1. ✅ Prompts, tools, skills, memory, guardrails, and planning tools.
2. Prompts, MCP, RAG, a vector database, guardrails, and a runtime orchestrator.
3. System, user, and assistant messages, tools, short-term memory, and a runtime.
4. Tools, skills, memory, a semantic layer, a critic agent, and specialized subagents.

**Why.** Option 1 is the only coherent list of an agent's environment at one level of abstraction: instructions, tools, skills, memory, guardrails and planning tools. The others mix levels. MCP, RAG and a vector database are specific implementations of tools and memory (option 2). Message roles and the runtime describe the dialogue mechanics (option 3). A semantic layer, a critic and subagents are architecture patterns on top of the environment (option 4).

The question refers to a list from the lecture, and the slide was not checked, so confidence is lower.

### Q5_2

**How does a tool differ from a skill in an agent architecture?**

1. A tool describes a function available to the model, while a skill implements that function in the runtime.
2. ✅ A tool performs an action in the outside world, while a skill provides knowledge and instructions.
3. A tool is always included in full in the context, and a skill differs only in that it is loaded at the model's request.
4. A skill orchestrates a sequence of tools on its own, so each action the agent takes must have its own skill.

**Why.** A tool is an action: a database query, an API call, writing a file. A skill is knowledge: instructions and a way of working for a type of task, which the agent loads when the task fits. A skill is not an implementation of a tool (option 1). A skill differs from a tool in more than when it is loaded (option 3). A skill is not needed for every action and does not call tools on its own (option 4).

### Q5_3

**What is the correct sequence in the classic agent loop?**

1. Action → Thought → Observation
2. Thought → Observation → Action
3. ✅ Thought → Action → Observation
4. Observation → Action → Thought

**Why.** This is the ReAct loop. The agent first reasons about what to do (Thought), then calls a tool (Action), then receives the result (Observation), and the loop repeats until the task is solved.

### Q5_4

**Where should guardrails be applied in an agentic system with access to external tools?**

1. Put all restrictions in the system prompt and rely on the model to follow them before every tool call.
2. ✅ Check user input, check permissions and parameters before taking action, check tool results before returning them to the model, and check the final response.
3. Restrict tool permissions but skip checks on external documents and the final response because the model is already running in a safe environment.
4. Filter user input and the final response, but let the model choose its own permissions and tokens to execute actions.

**Why.** Guardrails are needed at every stage: user input, before an action (permissions and parameters), tool results (prompt injection arrives through external documents) and the final response. A system prompt is not a safeguard, since the model may not follow it (option 1). Skipping checks on external documents leaves the main injection channel open (option 3). Permissions must be set by the system, not chosen by the agent (option 4).

### Q5_5

**In the case discussed in the workshop, when does it make more sense to improve the semantic layer before adding a critic agent?**

1. ✅ When errors stem from missing metric definitions and data-handling rules, and a critic would only check answers without addressing the root cause.
2. When all the necessary context is already available, but the agent behaves inconsistently and every complex conclusion needs an independent check.
3. When an incorrect answer would be costly and a second agent needs to verify the calculations and send the result back to the first agent for revision.
4. When metric definitions are already unambiguous, but the agent regularly makes mistakes in its reasoning or in the analytical code it generates.

**Why.** The semantic layer holds metric definitions and data-handling rules. If errors come from that knowledge being missing, a critic only catches them at the output, and the cause remains. Options 2–4 describe the opposite situation: context is complete and definitions are unambiguous, but errors arise in reasoning or code, or are costly. That is when a critic is justified.
