# fd-coordinate-skill

The `fd-coordinate` agent skill.

The coordination skill of the [fd skills](#the-fd-skills). It tells the main thread of an agent session how to stay a clean
coordinator and delegate plan, build and review to workers in fresh, isolated contexts. It tells an agent how to

- hold the goal, a definition-of-done checklist and the user's decisions in durable notes, and report status in the
  checklist's terms;
- keep the main thread's context clean: delegate reading, sweeps, implementation and verification, receive conclusions
  rather than file dumps, and do small known-target checks itself;
- never duplicate delegated work, wait for completion notifications, and never predict a worker's result;
- batch the user's decisions into one ask with a recommendation each, and apply obvious defaults while saying so;
- run workers in their own worktrees and branches with explicit ownership areas, no pushing, and read-only reviews;
- keep plan, build and review as separate workers so the reviewer reads the code and the plan, not the builder's
  conclusions, fanning out in parallel by area and pipelining review into verification;
- write the brief that is the worker's only context, and choose a cheaper model for routine work and the strongest for
  design, pilots and integration;
- integrate at one point, freeze branches while CI settles, tag only green commits, re-verify worker claims, and
  roll a process out from a pilot through a skill to small batches.

[`SKILL.md`](SKILL.md) is the skill. [`references/brief-template.md`](references/brief-template.md) is the worker brief
template.

## The fd skills

Four skills that work as one: plan, build, review, and the coordination that delegates them.

- [fd-plan](https://github.com/flying-dice/fd-plan-skill): what to build: product requirements, user stories, acceptance criteria, designs and decisions in a linked requirements vault.
- [fd-build](https://github.com/flying-dice/fd-build-skill): how to build it: the coding standard, per-language rules, testing and coverage, performance, and UIs with atomic design, Storybook, Karate v2 UI specs and `data-testid`s.
- [fd-review](https://github.com/flying-dice/fd-review-skill): whether it is ready: one checklist for the author and the reviewer of a pull or merge request, reporting only high-value findings.
- [fd-coordinate](https://github.com/flying-dice/fd-coordinate-skill) (this skill): how to run it: the main thread coordinates and delegates plan, build and review to workers in fresh, isolated contexts.

Stories and acceptance criteria written with fd-plan are what fd-build turns into `.feature` files before the code,
and what fd-review checks a change against. fd-coordinate is how the main thread hands each of those to a worker.
To install all four in a project:

```sh
mkdir -p .claude/skills
for s in plan build review coordinate; do
  git submodule add https://github.com/flying-dice/fd-$s-skill.git .agents/skills/fd-$s
  ln -s ../../.agents/skills/fd-$s .claude/skills/fd-$s
done
git add .gitmodules .agents/skills .claude/skills
git commit -m "Add the fd-plan, fd-build, fd-review and fd-coordinate skills"
```

## Install it in a project

The repository is one skill. Add it as a submodule in the shared skills folder, beside any other skills, and
link it for Claude Code, which reads `.claude/skills`:

```sh
git submodule add https://github.com/flying-dice/fd-coordinate-skill.git .agents/skills/fd-coordinate
mkdir -p .claude/skills
ln -s ../../.agents/skills/fd-coordinate .claude/skills/fd-coordinate
git add .gitmodules .agents/skills/fd-coordinate .claude/skills/fd-coordinate
git commit -m "Add the fd-coordinate skill"
```

Agents that read `.agents/skills` (Codex and others) find it there; Claude Code finds it through the link.
Both read the same files.

Anyone cloning the project gets the skill with

```sh
git clone --recurse-submodules <project repository>
# or, in an existing clone
git submodule update --init .agents/skills/fd-coordinate
```

## Update it

A project pins one commit of the skill. To move it to the latest:

```sh
git submodule update --remote .agents/skills/fd-coordinate
git add .agents/skills/fd-coordinate
git commit -m "Update the fd-coordinate skill"
```

To pick up a pin someone else committed, run `git pull` and then `git submodule update`.

## Remove it

```sh
git rm .agents/skills/fd-coordinate .claude/skills/fd-coordinate
rm -rf .git/modules/.agents/skills/fd-coordinate
git commit -m "Remove the fd-coordinate skill"
```

## Change the skill

Edit it here, not inside a project's submodule, and push to `main`; projects pick it up when they update. Keep it
to what has been used: every rule must have come from coordinating real work, with its reason stated.

## Licence

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
