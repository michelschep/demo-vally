# Your first Vally skill evaluation

This example tests a GitHub Copilot skill with [Vally](https://microsoft.github.io/vally/). It checks both that `issue-priority` is activated and that an LLM judge considers the answer to be high priority.

## Prerequisites

- Node.js 22.15.0 or later and npm.
- A GitHub account with an active Copilot subscription.
- Network access and access to a model for the LLM judge.

Install the Vally and Copilot CLIs if needed:

```powershell
npm install -g @microsoft/vally-cli
npm install -g @github/copilot
```

Start `copilot`, use `/login` if needed, and exit. See [runtime setup](https://microsoft.github.io/vally/get-started/runtime-setup/) for authentication alternatives.

## Run the evaluation

Clone this repository and open its directory:

```powershell
git clone https://github.com/michelschep/demo-vally.git
Set-Location demo-vally
```

Open `presentation\index.html` in a browser for the accompanying presentation. Use the arrow keys to navigate.

In the same PowerShell session, allow Vally to reuse your Copilot CLI login:

```powershell
$env:EVALUATE_USE_HOST_COPILOT_HOME = '1'
```

This makes your persisted Copilot settings available to the run. For macOS, Linux, and token authentication, see the [runtime setup guide](https://microsoft.github.io/vally/get-started/runtime-setup/).

Validate and run:

```powershell
vally lint --eval-spec evals\issue-priority\eval.yaml --strict
vally eval --eval-spec evals\issue-priority\eval.yaml --require-pass --verbose
```

Inspect the individual grader results, their evidence, and the final verdict. Vally writes results to `vally-results\`; this directory is ignored by Git because it can contain prompts and agent responses.

## What is being tested?

- [`skills/issue-priority/SKILL.md`](skills/issue-priority/SKILL.md) contains the triage instructions.
- [`evals/issue-priority-activation/eval.yaml`](evals/issue-priority-activation/eval.yaml) checks skill activation on its own.
- [`evals/issue-priority/eval.yaml`](evals/issue-priority/eval.yaml) defines the prompt, rubric, and graders.
- `skill-invocation` checks the recorded activation. The prompt explicitly names the skill, so this is not a test of automatic skill selection.
- `prompt` uses a separate LLM judge to assess whether the answer assigns high priority. It checks meaning rather than an exact phrase; it does not check the impact explanation.

Both graders must pass. The judge requires authentication and model access, can incur cost, and its verdict can vary. A passing run is not proof that every future run will pass.

For more checks, see the [Vally grader catalog](https://microsoft.github.io/vally/reference/graders/).
