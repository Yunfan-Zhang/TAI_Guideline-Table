# How to Ask the AI: A User Perspective Survey for Large Language Model Prompting

[![Paper](https://img.shields.io/badge/Paper-IEEE%20TAI-blue)](#citation)
[![Project](https://img.shields.io/badge/Project-Prompting%20Guide-green)](#overview)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

This repository is the official project page for the paper:

**How to Ask the AI: A User Perspective Survey for Large Language Model Prompting**

This project provides a user-centered prompting guide for Large Language Models (LLMs). Instead of focusing only on model-level mechanisms or prompt tuning techniques, this repository is designed as a practical and continuously updated resource for ordinary users, educators, developers, researchers, and AI-for-Science practitioners who want to write clearer, more effective, and more task-adaptive prompts.

## Overview

Large Language Models such as ChatGPT, Gemini, Claude, DeepSeek, Qwen, and Grok allow users to complete diverse tasks through natural-language prompts. However, effective prompting is not always intuitive. Users often face three common difficulties:

1. LLMs are powerful but difficult to control.
2. It is unclear how much context, detail, or constraint should be included in a prompt.
3. Each new task often feels like starting from scratch because reusable prompting templates are missing.

This repository addresses these issues by organizing prompting strategies from a user perspective. It provides:

* A taxonomy of common prompting strategies.
* A task-oriented prompting decision guide.
* Reusable prompting templates for daily and professional tasks.
* Demonstration cases showing how different prompts affect LLM outputs.
* Evaluation examples based on LLM-as-judge and human-as-judge settings.
* Continuously updated examples and practical recommendations.

## Key Features

### 1. User-Centered Prompting Taxonomy

We organize prompting strategies into several categories according to their mechanisms and usage patterns:

| Category                           | Representative Methods                                            | Main Idea                                                              |
| ---------------------------------- | ----------------------------------------------------------------- | ---------------------------------------------------------------------- |
| Direct Prompting                   | Zero-shot, Few-shot, Instruction, Persona                         | Provide task descriptions, examples, or role constraints directly.     |
| Reasoning-based Prompting          | Chain-of-Thought, Tree-of-Thought, Least-to-Most, Prompt Chaining | Encourage step-by-step reasoning or decompose complex tasks.           |
| Retrieval/Tool-Augmented Prompting | RAG, ReAct                                                        | Use external knowledge or tools to improve factuality and reliability. |
| Ensemble-based Prompting           | Context Calibration, Multi-template Voting                        | Aggregate multiple responses or prompt variants for stability.         |
| Self-Improve Prompting             | Self-Consistency, Self-Refine                                     | Generate, review, and refine outputs iteratively.                      |
| Agent-based Prompting              | AutoGPT, BabyAGI, LangChain Agents                                | Combine planning, tool use, and memory for multi-step actions.         |
| Learnable Prompts                  | Prompt Tuning, Prefix Tuning, Visual Prompt Tuning                | Optimize trainable prompt vectors for task adaptation.                 |
| Automated Construction             | AutoPrompt, Generated Knowledge Prompting                         | Automatically search or generate prompt templates.                     |

### 2. Task-Oriented Prompting Guide

Prompting strategies are further mapped to two major task groups:

#### Organizational Tasks

These tasks focus on information organization, factual delivery, and productivity.

* General conversation
* Knowledge question answering
* Translation
* Summarization
* Text rewriting and correction

Recommended strategies include zero-shot prompting, few-shot prompting, persona prompting, retrieval-augmented prompting, context calibration, and self-refine prompting.

#### Innovative Tasks

These tasks focus on reasoning, creativity, generation, and open-ended problem solving.

* Reasoning and logical analysis
* Mathematical or causal problem solving
* Story writing
* Report drafting
* Image generation prompts
* Code generation and debugging

Recommended strategies include chain-of-thought prompting, tree-of-thought prompting, least-to-most prompting, self-consistency, instruction prompting, and self-refine prompting.

## Repository Structure

```text
.
├── README.md
├── paper/
│   ├── paper.pdf
│   └── bibtex.txt
├── taxonomy/
│   ├── prompting_taxonomy.md
│   ├── task_strategy_mapping.md
│   └── limitations.md
├── templates/
│   ├── organizational_tasks/
│   │   ├── general_conversation.md
│   │   ├── knowledge_qa.md
│   │   └── natural_language_assistance.md
│   └── innovative_tasks/
│       ├── reasoning_and_logical_analysis.md
│       ├── content_generation.md
│       └── code_assistance.md
├── demonstrations/
│   ├── image_generation/
│   ├── coding_challenge/
│   ├── daily_planning/
│   ├── storytelling/
│   └── email_drafting/
├── evaluation/
│   ├── llm_as_judge/
│   ├── human_as_judge/
│   └── rating_indicators.md
├── figures/
│   └── README.md
└── LICENSE
```

## Prompting Templates

This repository provides reusable prompt templates for different task scenarios.

### General Template

```text
Task:
[Clearly describe what you want the LLM to do.]

Context:
[Provide background information, constraints, target audience, or input material.]

Output Requirements:
[Specify format, length, tone, language, style, or structure.]

Evaluation Criteria:
[Explain what a good answer should satisfy.]

Additional Constraints:
[Add factuality, citation, privacy, or safety requirements if needed.]
```

### Example: Knowledge Q&A

```text
You are a careful research assistant.

Question:
[Insert your question here.]

Requirements:
1. Provide a concise answer first.
2. Explain the reasoning or evidence behind the answer.
3. If the information may be outdated, state the uncertainty.
4. If external sources are used, cite them clearly.
```

### Example: Reasoning and Logical Analysis

```text
Solve the following problem step by step.

Problem:
[Insert the problem here.]

Instructions:
1. Identify the key variables and assumptions.
2. Break the problem into smaller sub-problems.
3. Solve each sub-problem in order.
4. Check whether the final answer is consistent with the original question.
5. Provide the final answer clearly.
```

### Example: Content Generation

```text
Write a [type of content] about [topic].

Target audience:
[Specify the audience.]

Style:
[Formal / friendly / academic / persuasive / humorous / concise.]

Requirements:
1. Include [key point 1].
2. Include [key point 2].
3. Avoid [undesired content or style].
4. Keep the output within [length requirement].
```

### Example: Code Assistance

```text
You are an experienced software engineer.

Task:
[Describe the coding task.]

Requirements:
1. Use [programming language].
2. Provide runnable code.
3. Add comments for important steps.
4. Consider edge cases.
5. After writing the code, briefly explain the implementation logic.
```

## Evaluation Design

The paper evaluates prompting strategies from a user-oriented perspective. Five indicators are considered:

| Indicator        | Meaning                                                       |
| ---------------- | ------------------------------------------------------------- |
| Task Performance | Whether the output solves the target task effectively.        |
| Factuality       | Whether the output is accurate, reliable, and grounded.       |
| Compliance       | Whether the output follows user instructions and constraints. |
| Ease of Use      | Whether the prompt is simple and convenient for users.        |
| Time Cost        | The effort and latency experienced by users during prompting. |

The evaluation includes LLM-as-judge scoring and human-as-judge comparisons. The goal is not to claim a universally best prompting strategy, but to show that different strategies have different strengths under different tasks.

## Demonstration Cases

This repository includes representative prompting demonstrations from the paper:

### Image Generation

Comparison of zero-shot, few-shot, and least-to-most prompting for generating a futuristic city image.

### Coding Challenge

Comparison of different prompting strategies for code generation tasks, including a code-generated Christmas tree and algorithmic coding examples.

### Daily Planning

Prompting examples for generating structured daily schedules under different constraints.

### Story-Telling

Prompting examples for creative writing, narrative control, and style refinement.

### Email Drafting

Prompting examples for producing professional, polite, and task-specific emails.

## Practical Recommendations

Based on the survey, we recommend the following rules of thumb:

* Use **direct prompting** for simple, low-risk, and quick tasks.
* Use **few-shot prompting** when a specific format or style is needed.
* Use **persona prompting** when a professional role or domain-specific perspective is helpful.
* Use **chain-of-thought or least-to-most prompting** for reasoning-intensive tasks.
* Use **RAG or tool-augmented prompting** for factual, recent, or domain-specific questions.
* Use **self-refine prompting** when the output needs polishing, rewriting, or quality improvement.
* Use **ensemble-style prompting** when stability and robustness are more important than speed.
* Avoid uploading sensitive private information to cloud-based LLMs unless proper anonymization or local deployment is used.

## Updates

This repository is intended to be a living project. Future updates may include:

* More task-specific prompting templates.
* New examples for emerging LLMs.
* Updated model comparisons.
* Additional human-AI interaction cases.
* Prompting guides for education, research, coding, scientific writing, and AI for Science.
* Multilingual prompting examples.

## Citation

If you find this repository useful, please cite our paper:

```bibtex
@article{zhang2026howtoask,
  title   = {How to Ask the AI: A User Perspective Survey for Large Language Model Prompting},
  author  = {Zhang, Yiqun and Zhang, Yunfan and Zhao, Mingjie and Feng, Sen and Cheung, Yiu-ming},
  journal = {IEEE Transactions on Artificial Intelligence},
  year    = {2026},
  note    = {Accepted}
}
```

## License

This repository is released under the MIT License. Please refer to the `LICENSE` file for more details.

## Contact

For questions, suggestions, or contributions, please open an issue or contact the authors.

Corresponding author:
Yiu-ming Cheung
Department of Computer Science, Hong Kong Baptist University
