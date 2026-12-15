# The missing AI-DLC v2 manifesto

### 10 principles to stop reviewing everything agents produce

*In 2025, AWS published AI-DLC, a software development method built around AI, followed by aidlc-workflows, a framework that runs it inside coding agents. In July 2026, version 2 of that framework did far more than evolve the workflows: it partly rewrites the method. Yet this new method is documented nowhere. This manifesto sets out to write it down.*

AI-DLC ([AI-Driven Development Lifecycle](https://www.media.thiga.co/ai-dlc-cycle-developpement-logiciel-ia)) was born in July 2025 from a paper by Raja SP at AWS, which proposed rethinking software development around AI through ten principles. The human no longer steers the AI prompt by prompt: the AI proposes a plan and carries it out, while the human decides and approves at every step.

To bring this method to life inside coding agents, AWS released an open-source framework the same year, aidlc-workflows, which now runs in Claude Code, Kiro and Codex CLI. A year later, the framework moved to v2, with deeply reworked mechanics that partly rewrite the method, without AWS publishing this new version of the method.

What is missing, then, is a text that states what these new mechanics aim to guarantee, and that is what this manifesto attempts to write: the method principles that v2 makes it possible to apply, as we read them in its public documentation and in articles by AWS architects. This reading is ours, not AWS's. For those who want the details, the last sections show how the framework puts each of these principles into practice.

## The AI-DLC v2 cycle in five phases

The cycle now has five phases ([source](https://awslabs.github.io/aidlc-workflows/guide/04-phases-and-stages/)). Apart from initialization, which runs on its own, almost every stage ends with an approval gate, where a human must sign off before the work moves on.

- **0. Initialization: frame and prepare.** The cycle starts by assessing the ground, because a greenfield project is not handled like an existing system.
- **1. Ideation: explore and qualify.** This is the big addition in v2, and probably the phase that will speak most to Product teams. The intent is tested against the market and feasibility, then scoped and staffed, until the initiative is approved.
- **2. Inception: specify and design.** On an existing system, the code must be understood first. Requirements, user stories and domain design then lead to a breakdown into units and a delivery plan.
- **3. Construction: build and validate.** Each unit is designed, coded and tested in slices small enough to stay reviewable.
- **4. Operation: deploy, operate and improve.** The solution goes to production and stays under observation, and what it reveals there feeds the next cycle.

![The AI-DLC v2 cycle in five phases: 0. Initialization, 1. Ideation, 2. Inception, 3. Construction, 4. Operation](https://github.com/thiga-co/aidlc-v2/blob/main/ai-dlc-v2-en.png?raw=true)

## What we value with AI-DLC v2

Agents now produce faster [than a team can review](https://www.media.thiga.co/relire-code-genere-ia). Yet in v1, the human still reviewed every output, even obvious ones, and repeated the same instructions in every session: they had become the bottleneck of the cycle. v2 refocuses the human on what calls for judgment, and we draw six preferences from it, phrased in the style of the Agile Manifesto.

- **Human judgment** over reviewing every output
- **Verification by tools** over the agent's word
- **A sequence set by the method** over one left to the model
- **Corrections that become rules** over repeated instructions
- **The right depth for each intent** over the full path by default
- **Autonomy earned through evidence** over autonomy granted on trust

## The ten principles of AI-DLC v2

1. **Nothing leaves a stage without being verified.** Each stage checks what it produces, whether a spec, a design or code, and remembers what it was corrected on. Because the checks run during production, an error is fixed in the stage that created it, before it spreads to the next ones.
2. **The method decides what comes next; the model does the work.** Moving from one stage to the next, up to handing back to the human, must never depend on a probabilistic draw. The same state always leads to the same next step, which makes every cycle replayable and auditable.
3. **The human leaves the short loop to hold the long one.** As long as the checks reject a result, the AI fixes it and tries again, and it only comes back to the human if it fails to converge within the set limits. The human no longer has to approve obvious outputs: they keep the approvals, the design choices and the priorities, in other words [the decisions that commit the product](https://www.media.thiga.co/dark-factory-piloter-ia).
4. **Only a human approves.** A gate opens only on a message actually sent by a person, and neither the agent nor the tool hosting it can approve on their behalf. Lifting a blocking check takes the same action, and it stays on record.
5. **An agent never declares itself done.** Its output goes through deterministic checks and can be reviewed by other agents, so its "done" only counts once verified. When several units move forward in parallel, each one is re-verified before being integrated, and any failure sends the work back to a human.
6. **A corrected error must not come back.** When the human corrects the AI mid-stage, the correction is offered as a rule at the next gate, instead of having to be repeated every session. Once accepted, it applies from the following stage onward and can extend to the whole team; the human remains the sole judge of what the method retains.
7. **Depth is set by the intent.** A bug fix does not go through the same stages as a new feature, any more than a proof of concept follows the path of an enterprise system. The scope is derived from the intent, and the team can compose it by hand or redraw it along the way when needs change.
8. **Autonomy grows at the pace of the checks.** [AI is left to work on its own](https://www.media.thiga.co/echelle-dan-shapiro) only where the verifications are reliable. Once granted, autonomy makes it possible to build several units in parallel, each in a fresh context, without ever skipping a verification to save time.
9. **Every decision must be explainable after the fact.** For each approval and each correction, the method records who made it and on what basis. The question "who approved this?" therefore always has an answer, one that can be challenged or turned into a rule, and the same trail is used to resume an interrupted cycle where it left off.
10. **The method outlives the tools.** Stages and team rules are written in readable files, versioned with the project, and you can switch coding agents without calling anything into question: a real safety net when these tools turn over this fast.

## What we learn from how AI-DLC Workflows operationalizes AI-DLC v2

AWS's open-source framework provides the tooling for the method. What the AI-DLC v2 framework (v2.3 and v2.11) brings to the method:

- **A deterministic orchestrator.** It reads the workflow state and a compiled stage graph, then issues a single directive, and the model only executes the requested stage (principle 2).
- **Stages written in Markdown.** Each stage is a file that carries its instructions, its sensors and its lessons, so adding one requires no change to the engine (principles 1 and 10).
- **Predefined scopes.** In v2.3, nine scopes range from 7 stages for a bug fix to 32 for a feature; v2.11 has eleven profiles, including a Classic profile that reproduces the v1 flow (principle 7).
- **Fourteen agents.** Eleven domain agents, two reviewers and an adaptive composer replace dozens of specialized agents (2025 principle 8).
- **Layered memory.** Approved corrections join the project memory and can be promoted to team level, and the layer closest to the work wins (principle 6).
- **An audit trail and a state file.** They are used to resume an interrupted run or to replay it in read-only mode (principle 9).
- **An arbiter for parallelism.** When autonomy is granted, units run in parallel, and a deterministic arbiter, which never writes code, re-verifies them before merging them one by one (principles 5 and 8).
- **A shared core across several harnesses.** The same core is generated natively for Claude Code, Kiro, Codex CLI and other coding agents (principle 10).

## What AI-DLC v2 does with AI-DLC v1

It remains to see what v2 does with the ten principles of 2025. It keeps seven of them unchanged and hardens one, the fourth; the tenth gets its tooling, and the ninth, which called for few stages, runs up against a cycle that has many more.

| 2025 principle | What v2 does with it | Where this manifesto covers it |
| --- | --- | --- |
| 1. Reimagine rather than retrofit | Kept: the [development lifecycle](https://www.media.thiga.co/cycle-developpement-ia) remains organized around AI, in phases and approval gates | The five-phase cycle |
| 2. Reverse the conversation direction | Kept: each stage asks its questions, then waits for approval | Principle 4 |
| 3. Integrate design techniques into the core | Kept: DDD, BDD and TDD remain stages of the cycle | This table |
| 4. Align with AI capability | Hardened: the flow no longer depends on the model, and autonomy follows the maturity of the checks | Principles 2, 3 and 8 |
| 5. Cater to building complex systems | Kept: existing code is understood before any construction, and units follow the order of their dependencies | The five-phase cycle |
| 6. Retain what enhances human-AI symbiosis | Kept: each stage keeps its approval gate | Principles 3 and 4 |
| 7. Facilitate transition through familiarity | Kept: the 2025 vocabulary and rituals, including mob elaboration and mob construction, stay in place | This table |
| 8. Streamline responsibilities | Kept: a small team relies on generalist agents rather than a multitude of specialists | This table |
| 9. Minimize stages, maximize flow | In tension: the full cycle has many more stages than in 2025, so it is up to the team to run only some of them | Watch-outs |
| 10. No hard-wired workflows | Tooled: the scope is derived from the intent and can be recomposed along the way | Principle 7 |

The five v1 limitations identified by AWS each have their answer in v2 and their principle in this manifesto ([source](https://builder.aws.com/content/3HQgsojfwGT7m4UTYZHV2jMPcDU/ai-dlc-workflow-v1v2)).

| v1 limitation | v2 answer | Principles |
| --- | --- | --- |
| The human checks every output, even obvious ones | Deterministic sensors, reviewer agents, a self-correcting inner loop | 1, 3, 5 |
| The same instructions are given again in every session | Learning loop: the approved correction becomes a project rule | 6 |
| The scope is frozen once the run starts | Declarative scopes, custom composition, mid-run reconfiguration | 7 |
| Parallel units are still verified and integrated by hand | Parallel construction following the dependency graph, an arbiter that re-verifies before merging | 5, 8 |
| The model chooses the next stage and produces the work | A deterministic engine that routes, a model that produces | 2 |

## Watch-outs in how AI-DLC Workflows implements AI-DLC v2

With its default settings, the framework does not fully honor the method's principles, and three settings need to be decided before the first run.

- **The number of stages.** The full map has 33 stages in v2.11, far from the 2025 principle that called for few stages and continuous flow ([source](https://felipefontoura.com/articles/what-is-ai-dlc/)). The profile should therefore be chosen deliberately, because running the whole map simply because it exists makes the cycle heavier without verifying anything more.
- **Advisory sensors.** By default, they flag without blocking, and the linters or type checkers they wrap still have to be installed ([source](https://zenn.dev/aws_japan/articles/aidlc-workflows-v2-harness-engineering)). As long as none is set to blocking, verification by tools relies on the team's attention, a paradox for a method designed to lighten that load.
- **Relaxed guardrails.** Since v2.11, most profiles lower four of the engine's five guardrails, including the new plan approval and the review freeze, while logging every deviation ([source](https://felipefontoura.com/articles/what-is-ai-dlc/)). Outside the enterprise profile, the main agent works alone until its collaborators are enabled, and only human presence at the gates and unit ownership remain untouchable.

---

Thiga supports Product and Tech organizations adapting their development lifecycle to AI, from choosing the method to the checks that secure agents' work. [Discover our AI PDLC approach](https://www.thiga.co/fr/transformation-organisation-ia-pom-ai)

## Sources

- Raja SP, [AI-Driven Development Lifecycle (AI-DLC) Method Definition](https://prod.d13rzhkk8cj2z0.amplifyapp.com/), AWS, July 2025
- AWS DevOps Blog, [AI-Driven Development Life Cycle: Reimagining Software Engineering](https://aws.amazon.com/blogs/devops/ai-driven-development-life-cycle)
- awslabs, [aidlc-workflows](https://github.com/awslabs/aidlc-workflows) (repository, v2 branch and AI-DLC Workflows 2.0 specification)
- AWS Builder Center, [AI-DLC v2 Core Concepts](https://builder.aws.com/content/3GnQs6zaYp4mAx9FWBulDkhWnBo/ai-dlc-v2-core-concepts) (v2.3)
- AWS Builder Center, AWS Japan, [AI-DLC Workflow V1からV2へ](https://builder.aws.com/content/3HQgsojfwGT7m4UTYZHV2jMPcDU/ai-dlc-workflow-v1v2) (from V1 to V2, in Japanese)
- Zenn, AWS Japan, [AI-DLC Workflows v2 and harness engineering](https://zenn.dev/aws_japan/articles/aidlc-workflows-v2-harness-engineering) (in Japanese)
- Felipe Fontoura, [What Is AI-DLC?](https://felipefontoura.com/articles/what-is-ai-dlc/) (the ten principles against v2.11)
- Fabio Oliveira, [AI-DLC v2, Part 1: What Actually Changes](https://fbdo.github.io/posts/ai-dlc-v2-part-1-what-changes.html)
- Classmethod, [v2 preview of June 18, 2026](https://dev.classmethod.jp/en/articles/aidlc-workflows-v2-install-kiro-claude-codex/) and [general availability](https://dev.classmethod.jp/articles/aidlc-workflows-v2-ga-kiro-cli/)

---

Olivier Bergeret - Thiga - 2026
