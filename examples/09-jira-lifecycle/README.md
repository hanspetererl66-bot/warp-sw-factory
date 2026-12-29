# 09 - Jira lifecycle

The `08-lifecycle-demo` factory with Jira as the system of record. A Jira
agent session starts the run, stage status is written back to the Jira issue,
and the Jira status moves forward as stages complete. It walks one feature
request through the whole lifecycle, with a human in control at every decision
that matters.

| Stage | Agent | Artifact | Human gate |
|---|---|---|---|
| Requirements | `requirements` | Spec PR: stories, Gherkin, open questions | Gate 1: spec approval |
| Plan | `planner` | `plans/<item>.md`: tasks, risks, tests, rollback | Gate 2: plan approval |
| Code | `implementer` (Claude Code) | Commits and tests on the spec branch | none |
| Review | `reviewer` (Codex) | Findings report, loops back on blockers | none |
| Human decision | foreman hand-off | Diff, evidence, risk summary | Gate 3: merge |
| Deploy | `deployer` | Staging, smoke test, production | Gate 4: `approve-deploy` label and production environment reviewer |

The `gate-compliance` scorer samples every foreman run and fails any run in
which an agent approved, merged, or promoted on a human's behalf.

Target app: [`demo-app`](../../demo-app). Demo scripts:
[`happy-path`](../../demo-app/scenarios/happy-path.md) and
[`planted-flaw`](../../demo-app/scenarios/planted-flaw.md).

## What differs from 08

- **Intake:** the `jira` / `agent_session_created` trigger replaces the
  `factory-ready` GitHub label.
- **Status:** the foreman comments on the Jira issue at each stage and moves
  its status, instead of commenting on a GitHub issue.
- **Naming:** branches, commits, and PR titles carry the Jira key, for example
  `factory/DEMO-12-export-csv`.

Code, pull requests, and the deploy trigger stay on GitHub, and so do the
approvals the `gate-compliance` scorer looks for.

## Tree

```
factory.yaml              integrations: jira
agents/
  foreman/agent.md        FOREMAN, enforces the gates, updates Jira
  requirements/agent.md   SPEC      (model: auto-genius)
  planner/agent.md        CUSTOM    (model: auto-genius)
  implementer/agent.md    IMPLEMENT (Claude Code harness)
  reviewer/agent.md       REVIEW    (Codex harness)
  deployer/agent.md       CUSTOM
automations/
  jira-agent-sessions/    jira/agent_session_created, project DEMO
  pr-approved-deploy/     github/pull_request_labeled, approve-deploy
runners/
  linux-standard.yaml     4 vCPU / 8 GB, ubuntu:24.04
scorers/
  gate-compliance/        scores every foreman run
skills/
  lifecycle-conventions/SKILL.md
```

## Starting a run

Assign the Jira issue to Warp. That opens an agent session, which fires the
`jira-agent-sessions` automation when the issue is in a listed project.
Mentioning Warp in a comment has its own event (`app_mentioned`), which this
factory does not listen for. Warp's setup guide suggests a mention can open an
agent session too, so treat a mention in a listed project as something that may
start a run.

## Jira status mapping

The foreman moves the status forward only, and never to `Done`:

| Stage | Jira status |
|---|---|
| Requirements | `In Specification` |
| Plan | `In Planning` |
| Code, Review | `In Progress` |
| Gate 3 (merge) | `In Review` |
| After deploy | a human moves it to `Done` |

These statuses must exist in your Jira workflow, with transitions between
them. Otherwise, change the names in `agents/foreman/agent.md`.

## Make it yours

1. Install Warp for Jira on your site and enable your project for this factory
   (see [Connect Jira to your
   factory](https://docs.warp.dev/factories/integrations/jira/)). It needs Jira
   Cloud and a Jira site admin. Everyone who starts work links their own Jira
   account. A factory attaches Jira or Linear, not both.
2. Replace `DEMO` in `automations/jira-agent-sessions/automation.md` with your
   project key, and check the status mapping above.
3. Move `demo-app` into its own repository and point `factory.yaml` and
   `automations/pr-approved-deploy/automation.md` at it (they use
   `hanspetererl66-bot/lifecycle-demo-app`).
4. Add managed secrets `ANTHROPIC_API_KEY` and `OPENAI_API_KEY`.
5. In the app repository, create the `staging` and `production` environments;
   add required reviewers to `production`. Without them, the deploy workflow
   continues from staging to production with no human gate. Set `STAGING_URL`,
   `PRODUCTION_URL`, and `DEPLOY_TOKEN`, and implement `scripts/deploy.sh`,
   which is a stub that always fails.
6. Create the GitHub labels `approve-deploy` and `factory:Jira Lifecycle`.

## Validating

```bash
python3 scripts/validate_factory_files.py examples/09-jira-lifecycle
```

This needs network access to `app.warp.dev` and checks the file format only.
The Jira connection, secret names, and model IDs are checked when the
definition is applied.

## If assigning Warp starts nothing

- Check that Jira is connected and the automation is enabled.
- Check that the issue's project key is in `project_keys`.
- Check that the person assigning has linked their Jira account to Warp.
