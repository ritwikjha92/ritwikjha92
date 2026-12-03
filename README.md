# Ritwik Jha

**AI Evaluation & Benchmark Engineering · Python Software Engineering**

I build reproducible evaluations for AI coding agents: benchmark tasks with explicit specifications, hidden tests, reference solutions, quality checks, and analysis tools for agent behaviour and evaluator reliability.

My work focuses on making evaluation results more **verifiable, reproducible, and useful for engineering decisions**—rather than relying on a single pass/fail score.

## Focus areas

- **AI evaluation:** coding-agent benchmarks, task design, verifier quality, trajectory auditing, LLM-as-a-judge calibration
- **Python engineering:** reusable packages, command-line tools, input validation, automated testing, maintainable project structure
- **Quality & reliability:** pytest, deterministic tests, CI workflows, Docker-based environments, statistical evaluation
- **Engineering workflow:** Git, GitHub, Linux, code review, documentation

## Selected projects

| Project | What it demonstrates |
| --- | --- |
| [agentic-bench-tasks](https://github.com/ritwikjha92/agentic-bench-tasks) | Three original Terminal-Bench-style tasks with written specifications, Docker environments, oracle solutions, hidden pytest verifiers, and shortcut baselines. The repository checks oracle/shortcut behaviour in CI; its documented baseline results are not frontier-model scores. |
| [taskcheck](https://github.com/ritwikjha92/taskcheck) | A dependency-free static quality gate for benchmark tasks, covering layout, solution/verifier leakage, weak tests, flaky patterns, instruction hints, and spec coverage. |
| [trajaudit](https://github.com/ritwikjha92/trajaudit) | A Python CLI that flags suspicious coding-agent trajectory events such as test tampering, reference access, hard-coded outputs, destructive commands, and unsupported success claims. |
| [evalstats](https://github.com/ritwikjha92/evalstats) | Statistical utilities for pass@k, pass-hat-k reliability, bootstrap confidence intervals, paired comparisons, McNemar testing, Wilson intervals, and difficulty bands. |
| [judgecal](https://github.com/ritwikjha92/judgecal) | Offline LLM-judge calibration against human pairwise labels, including agreement, Cohen's kappa, confidence intervals, position bias, and length bias. |

## How the projects fit together

`agentic-bench-tasks` supplies benchmark tasks. `taskcheck` statically reviews task quality, while `trajaudit` inspects agent trajectories. `evalstats` analyses task-level outcomes and `judgecal` evaluates the reliability and bias of model-based judges.

The repositories are separate, reusable Python tools rather than one monolithic application. Example datasets are synthetic and are labelled as such; no real-model performance claims are implied.

## Technologies

**Languages & data:** Python, SQL, JSON, JSONL  
**Testing & quality:** pytest, test design, static analysis, deterministic testing  
**Build & delivery:** Docker, Git, GitHub Actions, Linux, CLI tooling  
**AI evaluation:** coding-agent benchmarks, rubric design, trajectory analysis, LLM-as-a-judge evaluation, red-team testing

## Connect

[LinkedIn](https://www.linkedin.com/in/ritwik-jha-6a4742452/) · [GitHub repositories](https://github.com/ritwikjha92?tab=repositories)

---

*I’m interested in AI evaluation, benchmark engineering, Python software engineering, and backend-focused opportunities.*
