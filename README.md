<p align="center">
  <a href="https://www.kushagragangwar.in/">
    <img src="assets/banner.svg" width="100%" alt="Kushagra Gangwar. I build the environments AI agents learn in: RL environments, agent harnesses, RLHF and model evaluation.">
  </a>
</p>

<p align="center">
  <a href="https://www.kushagragangwar.in/"><img src="https://img.shields.io/badge/Portfolio-fde725?style=for-the-badge" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/kushagra6434/"><img src="https://img.shields.io/badge/LinkedIn-1f6f78?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://www.kushagragangwar.in/blog"><img src="https://img.shields.io/badge/Writing-1f6f78?style=for-the-badge" alt="Writing"></a>
  <a href="mailto:kushagra6434@gmail.com"><img src="https://img.shields.io/badge/Email-1f6f78?style=for-the-badge" alt="Email"></a>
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

## Apps I've built

| Project | What it does | Built with |
|:--|:--|:--|
| [**Muscle Track**](https://github.com/Uriyo/muscle_track) · [live](https://muscle-track-seven.vercel.app) | A gym tracker with one-tap set logging, a muscle heat map, voice logging and an AI coach. Works offline. | React, TypeScript, Supabase |
| [**Daybook**](https://github.com/Uriyo/expense_tracker) | A chat-first expense tracker. Type "coffee 150 and auto 80", or send a cart or payment screenshot, and it logs the spend. | TypeScript, Gemini |
| [**Smart Scheduler**](https://github.com/Uriyo/smart_scheduler_ai_agent) | A voice agent that finds free slots and books meetings in Google Calendar. | Python, LiveKit, Gemini |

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
  <img src="https://skillicons.dev/icons?i=python,ts,fastapi,flask,nodejs,nextjs,react,tailwind,postgres,redis,docker,aws" alt="Python, TypeScript, FastAPI, Flask, Node.js, Next.js, React, Tailwind CSS, PostgreSQL, Redis, Docker, AWS">
</p>

Also LangGraph, LangSmith and Pinecone.

---

<p align="center">
  Working on agents, environments or evals? <a href="mailto:kushagra6434@gmail.com">I'd like to hear about it.</a>
</p>
