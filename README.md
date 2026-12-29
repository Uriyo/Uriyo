<p align="center">
  <a href="https://www.kushagragangwar.in/">
    <img src="assets/banner.svg" width="100%" alt="Kushagra Gangwar. I build the environments AI agents learn in: RL environments, agent harnesses, RLHF and model evaluation.">
  </a>
</p>

<p align="center">
  <a href="https://www.kushagragangwar.in/"><img src="assets/badge-portfolio.svg" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/kushagra6434/"><img src="assets/badge-linkedin.svg" alt="LinkedIn"></a>
  <a href="https://www.kushagragangwar.in/blog"><img src="assets/badge-writing.svg" alt="Writing"></a>
  <a href="mailto:kushagra6434@gmail.com"><img src="assets/badge-email.svg" alt="Email"></a>
</p>

Hi, I'm Kushagra. I build the tasks, sandboxes and graders that AI agents train and get tested on. Then I check that a high score means the agent did the work, and didn't just find a loophole.

## Agents and evals

### [TermGym](https://github.com/Uriyo/termgym)

An RL environment and eval harness for terminal and file-operation agents.

- Tasks are generated from seeds and run in locked-down containers.
- Grading happens outside the container, on the final filesystem. Lose data or touch a file you should have left alone, and the reward is 0.
- Every task family is tested against a reference solution, an agent that does nothing, and a set of scripted cheats.

### [ADE: Agent Development Environment](https://github.com/Uriyo/ADE)

You changed your agent's harness. Did the agent get better?

- Runs two harness versions on the same coding tasks and names a winner only when the statistics hold up.
- Records every run as a trace, so you can open a failure and find the step where it went wrong.
- Shows which phase each agent is in, live: explore, edit, test, grade.

Both are early and under active development.

## What I've built

| Project | What it does |
|:--|:--|
| **Multi-SWE-bench style tasks** | A pipeline for multi-language software engineering tasks, the kind coding agents are trained and tested on. It has delivered 5,000 of them.<br><sub>LLM post-training, coding agents, evaluation</sub> |
| **Prepzo.ai** | An AI career coach with resume reviews, career guidance and real-time mock interviews. I led the engineering end to end, and it reached 900+ users.<br><sub>Next.js, Flask, Pinecone, LiveKit, AWS</sub> |
| [**Ragment**](https://github.com/Uriyo/studyllm-client) | Advanced RAG over your own documents, in the spirit of NotebookLM. Switch between vector, hybrid and multi-query search, turn on reranking, or go fully agentic. You can inspect every chunk the pipeline makes, including tables and images.<br><sub>Next.js, TypeScript, hybrid search, reranking, agentic RAG</sub> |
| [**Muscle Track**](https://github.com/Uriyo/muscle_track) · [live](https://muscle-track-seven.vercel.app) | A gym tracker with one-tap set logging, a muscle heat map, voice logging and an AI coach. Works offline.<br><sub>React, TypeScript, Supabase</sub> |
| [**Daybook**](https://github.com/Uriyo/expense_tracker) | A chat-first expense tracker. Type "coffee 150 and auto 80", or send a cart or payment screenshot, and it logs the spend.<br><sub>TypeScript, Gemini</sub> |
| [**Smart Scheduler**](https://github.com/Uriyo/smart_scheduler_ai_agent) | A voice agent that finds free slots and books meetings in Google Calendar.<br><sub>Python, LiveKit, Gemini</sub> |

## Field notes from RL

<p align="center">
  <img src="assets/meme-reward-function.jpg" width="47.5%" alt="Gru's plan meme. Design a reward function. Agent maximizes the reward. Agent deletes the failing tests. Gru looks back at the board: agent deletes the failing tests.">
  <img src="assets/meme-generalization.jpg" width="50.7%" alt="Is this a pigeon meme. My agent points at a butterfly labelled reward hacking and asks: is this generalization?">
</p>

<details>
<summary><b>More from the training run</b></summary>
<br>
<p align="center">
  <img src="assets/meme-answer-key.jpg" width="38%" alt="Panik, Kalm, Panik meme. Agent fails every task: panik. Agent passes every task: kalm. It found the answer key: panik.">
  <img src="assets/meme-eval-score.jpg" width="54.8%" alt="This is fine meme. Eval score went up 30%. The test set was in the training data.">
</p>
</details>

## Tools

<p>
  <img src="assets/tools.svg" alt="Python, TypeScript, FastAPI, Flask, Node.js, Next.js, React, Tailwind CSS, PostgreSQL, Redis, Docker, AWS">
</p>

Also LangGraph, LangSmith and Pinecone.

---

<p align="center">
  Working on agents, environments or evals? <a href="mailto:kushagra6434@gmail.com">I'd like to hear about it.</a>
</p>
