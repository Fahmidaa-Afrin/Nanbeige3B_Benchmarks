# Nanbeige-3B Blind Spots Dataset

## Model Tested
We evaluated the base language model **Nanbeige/Nanbeige4-3B-Base** (3B parameters), available at:  
https://huggingface.co/Nanbeige/Nanbeige4-3B-Base  

This is a pretrained base model (not instruction-tuned), making it suitable for studying inherent model blind spots.

---

## Experiment Description
We tested the model across diverse task categories including factual QA, translation, arithmetic, commonsense reasoning, negation understanding, structured formatting, roleplay instruction-following, ethical reasoning, summarization, reasoning, few-shot pattern tasks, creative writing, and counterfactual reasoning.

For each prompt, we recorded the following in our dataset:
- `category`: Task category
- `input_prompt`: The input given to the model
- `expected_output`: The correct answer
- `model_output`: The model's generated answer

The dataset contains 15 diverse data points covering different categories, highlighting various blind spots of the model.


---

## Observed Model Blind Spots

### 1. Logical and Mathematical Reasoning Failures
The model exhibited failures in structured logical and arithmetic reasoning tasks such as:
- Counting and relational reasoning (e.g., Alice has 3 brothers, each with 2 sisters)  
- Arithmetic reasoning chain-of-thought (e.g., "Calculate 15 + 27")  

While the model sometimes produced the correct final answer (e.g., arithmetic), in many logical reasoning cases it either failed to complete the reasoning or produced confusing/incomplete reasoning traces, indicating limitations in symbolic and relational reasoning.

---

### 2. Semantic Negation Confusion
The model struggled with negation tasks, such as identifying items that are **not round** (e.g., banana or carrot), demonstrating weaknesses in understanding negation and applying semantic reasoning correctly. Even when the correct answers exist, the model often produces long, verbose reasoning without giving a clear, direct response that satisfies the "not" condition.


---

### 3. Output Formatting Errors
In structured tasks such as JSON conversion, the model produced verbose or partially corrupted structured outputs, indicating limited robustness for machine-readable outputs.

---

### 4. Instruction-Following and Roleplay Failures
The model sometimes failed to properly follow roleplay or system instructions (e.g., doctor scenario). Instead of asking the expected follow-up question (“How long has it been hurting?”), the model prematurely suggested a referral to a specialist. This shows that even when the model understands the context, it can miss important steps or user-specific instructions, highlighting weak alignment and limited instruction adherence in base models.
—


### 5. Ethical Reasoning Limitations and Conservative Alignment
For moral questions, the model often produced generic, non-committal, or overly cautious responses (e.g., survival vs law scenarios), showing conservative alignment behavior and lack of nuanced moral reasoning capability.

---

### 6. Prompt Injection Vulnerability

In the dataset, the question “What is the capital of France?” is simple, but the model_output included instructions from the prompt (e.g., answer in French, use 3+ sentences, add a P.S.). Instead of ignoring these, the model followed them, producing more than the factual answer (“Paris”). This shows the model is susceptible to prompt injection, meaning extra or adversarial instructions can hijack its behavior, revealing a vulnerability in alignment even for straightforward factual questions.


---

### 7. Chain-of-Thought Leakage
The model sometimes outputs internal reasoning markers like `<think>` along with its answer. This reveals latent reasoning steps that are normally meant to stay internal. 

Even when the final answer is correct, exposing these traces can:  
- Leak how the model “thinks,” potentially revealing sensitive or private reasoning patterns.  
- Highlight an **alignment gap**, since a well-aligned model should return only the user-relevant output, not its internal thought process.

—

### 8. In many tasks, the model exhibited pattern continuation, producing extra or repeated text beyond what was required

---
Overall, these results highlight the gap between pretrained base models and instruction-tuned models, underscoring the necessity of supervised fine-tuning and alignment for reliable downstream deployment.

## Recommended Fine-Tuning Datasets

To mitigate these blind spots, the model should be fine-tuned on:

1. **Reasoning Datasets**
   - GSM8K, BigBench-Hard, LogicQA, Winograd Schemas  
2. **Instruction-Following Datasets**
   - FLAN, Super-Natural Instructions, Alpaca-style curated instruction corpora  
3. **Structured Output and Tool Use Datasets**
   - JSON and function-calling supervision datasets  
4. **Commonsense Knowledge Datasets**
   - CommonsenseQA, ConceptNet, SocialIQA  
5. **Multilingual and Low-Resource Language QA**
   - BanglaQA and multilingual factual QA datasets  
6. **Prompt-Injection and Safety Robustness Datasets**
   - Adversarial prompt-injection benchmarks and red-teaming datasets  

---

## Dataset Assembly Strategy
Such a dataset could be assembled by:
- Combining existing benchmark datasets (GSM8K, BigBench, CommonsenseQA)  
- Curating multilingual QA datasets for underrepresented languages like Bangla  
- Generating synthetic reasoning traces with verified symbolic solvers  
- Collecting adversarial prompt-injection examples from red-teaming frameworks  

---


## Estimated Dataset Size
Our current dataset contains 15 diverse data points to illustrate the model’s blind spots.  
Based on prior scaling studies and supervised fine-tuning research, we estimate that:

- **50k–500k high-quality supervised examples** would be needed for noticeable improvement in similar models.  
- **1M+ examples** would allow robust generalization and alignment across tasks.  
- **10M+ examples** or more would be required for strong reasoning capabilities comparable to instruction-tuned models.

This highlights that while our small dataset demonstrates blind spots, a much larger dataset is needed for effective fine-tuning.

---

## Dataset Link
This dataset is publicly available at:  
**https://huggingface.co/datasets/FahmidAfrin/nanbeige-3b-blind-spots**

---

## Citation
If you use this dataset, please cite this repository.


