# RECIPE-IO

**AI slop for all. Small tools, open experiments, and systems thinking.**

Live hub: **https://luhub.github.io/recipe-io/in.html**  
Repository: **https://github.com/luHub/recipe-io**

Recipe-IO started from a simple premise:

> You can't design high-level abstractions if you don't eat first.

It has grown into a collection of lightweight browser tools, practical experiments, and ideas around software engineering, computation, and decision-making.

The common direction is pragmatic: build useful things, reduce unnecessary friction, and keep the distance between an idea and a working experiment short.

---

## Start here

| Entry point | Description |
|---|---|
| [System Hub](https://luhub.github.io/recipe-io/in.html) | Landing page for the tools and experiments |
| [Main Interface](https://luhub.github.io/recipe-io/main.html) | Main visual interface |
| [The Art of Software Engineering](https://luhub.github.io/recipe-io/ase.html) | Software engineering as a creative craft |
| [Entropy Engine](https://luhub.github.io/recipe-io/eef.html) | Decision-oriented framework |
| [Entropy Engine Framework](https://luhub.github.io/recipe-io/eem.html) | Framework and principles |
| [VPL repository](https://github.com/luHub/VPL) | Vector Programming Language research |

## Project areas

### 1. Everyday tools

Small browser-based utilities intended to make recurring work easier.

| Project | Purpose |
|---|---|
| [Multi-List Terminal](https://luhub.github.io/recipe-io/multi-todo-list-v3.html) | Multiple task and grocery lists |
| [Todo Terminal](https://luhub.github.io/recipe-io/todo-terminal.html) | Command-style task management |
| [Planner](https://luhub.github.io/recipe-io/plan.html) | Planning |
| [Redo-IO](https://luhub.github.io/recipe-io/redo-io.html) | Recurring tasks and reset intervals |
| [Track](https://luhub.github.io/recipe-io/track.html) | Counters and recurring goals |
| [Links Terminal](https://luhub.github.io/recipe-io/links-terminal.html) | Terminal-style link management |
| [My URLs](https://luhub.github.io/recipe-io/my-urls.html) | Saved URLs |
| [Visor](https://luhub.github.io/recipe-io/visor.html) | Experimental AR-style navigator |

### 2. Workshop and experiments

| Project | Purpose |
|---|---|
| [The Art of Software Engineering](https://luhub.github.io/recipe-io/ase.html) | Engineering as a creative practice |
| [Mini Web Editor](https://luhub.github.io/recipe-io/coder.html) | Local HTML/CSS/JavaScript experiments |
| [Buzzword Counter](https://luhub.github.io/recipe-io/buzzy.html) | Text analysis for recurring buzzwords |

### 3. Systems and computation

- **Entropy Engine** — a framework for making justified progress while controlling unnecessary complexity, cost, and risk.
- **VPL (Vector Programming Language)** — an experimental representation of computation using vector-oriented concepts and transformations.

These are evolving research directions rather than claims of finished products.

---

## Entropy Engine

The central idea is:

> **Do not maximize order. Maximize justified progress under explicit constraints.**

Information, structure, planning, automation, and verification are means to an end. They do not have inherent value simply because they can be expanded or optimized.

The engine aims to:

1. Define a target, constraints, and acceptance criteria.
2. Observe the relevant state and available evidence.
3. Identify uncertainty that could change the next decision.
4. Select an action whose expected value justifies its cost and risk.
5. Make the smallest adequate change.
6. Verify the result.
7. Stop, iterate, or escalate based on evidence.

It is influenced by systems thinking, information theory, physics, financial engineering, and the Maxwell's demon thought experiment. The framework is pragmatic: uncertainty is not automatically a defect, more order is not automatically progress, and stopping is a valid outcome.

Read the [Entropy Engine](https://luhub.github.io/recipe-io/eef.html) and [Entropy Engine Framework](https://luhub.github.io/recipe-io/eem.html).

---

## Design and development philosophy

The projects generally favour:

- Plain HTML, CSS, and JavaScript.
- No dependencies unless a dependency has a clear justification.
- Single-file applications where practical.
- Mobile-friendly layouts.
- Basic accessibility and keyboard support.
- Local-first behaviour where practical, using browser storage when appropriate.
- Small, understandable components over unnecessary architecture.
- Experiments that can be inspected, modified, and reused.

These are design preferences, not absolute restrictions. A project may use a different approach when its requirements justify it.

### Working with AI tools

AI can help explore, implement, test, and explain ideas. It should not replace judgement or turn activity into an objective.

Useful working constraints:

- State the target and acceptance criteria first.
- Inspect existing behaviour before changing it.
- Preserve working functionality unless a change is required.
- Prefer the smallest adequate implementation.
- Identify assumptions and unverified behaviour.
- Test important paths and report what was actually tested.
- Avoid adding abstractions, dependencies, or process without a concrete reason.

---

## Run locally

Most tools are static browser applications. For a basic page, download or clone the repository and open the relevant `.html` file in a browser.

```bash
git clone https://github.com/luHub/recipe-io.git
cd recipe-io
```

Open `in.html` or another project HTML file.

Some browser features may require a local HTTP server rather than opening a file directly. GitHub Pages provides the published versions at:

**https://luhub.github.io/recipe-io/**

Many tools store data in browser storage. That data is local to the browser and device unless a particular tool explicitly implements another form of sharing or synchronisation. Clearing browser data may remove locally stored application data.

---

## Contributing and experimenting

Ideas, improvements, bug reports, and useful spin-offs are welcome.

1. Fork the repository.
2. Create a branch for your change.
3. Make a focused change.
4. Test the relevant behaviour in a browser, including a narrow/mobile viewport when applicable.
5. Describe what changed and what you tested.
6. Open a pull request.

Example:

```bash
git checkout -b improve-project-hub
```

For new tools, prefer a clear purpose, a small working implementation, and documentation that explains limitations as well as capabilities.

You can also explore the code, adapt it, or use an LLM as a development assistant. Share useful improvements and experiments so others can build on them.

---

## Repository

- GitHub: https://github.com/luHub/recipe-io
- GitHub Pages: https://luhub.github.io/recipe-io/
- License: [GPL-3.0](LICENSE)

**Build what is useful. Keep what works. Remove what doesn't earn its place.**
