# GitHub Actions Lecture Notes

Structured notes from course transcripts shared for GitHub Actions certification preparation.

## Workflow events

**Concept:** Workflow events are triggers that start a GitHub Actions workflow.

**Key idea:** A workflow can listen for one or more events. GitHub Actions runs the workflow when a matching event occurs.

### Repository events

Repository activity can trigger workflows. Common examples include:

- `push` when commits or tags are pushed.
- `issues` when an issue is created, edited, closed, or otherwise updated.
- `pull_request` when a pull request is opened, closed, or synchronized.
- `pull_request_review`, `fork`, `release`, deployment, and project-related events.

Events can be filtered by configuration such as branches or activity types.

```yaml
on:
  push:
    branches: [main]
  pull_request:
    types: [opened, synchronize]
```

> This workflow runs for pushes to `main` and when a pull request is opened or synchronized. The values in `types` are activity types: specific variations of an event.

### Manual and programmatic triggers

```yaml
on:
  workflow_dispatch:
```

> `workflow_dispatch` enables a manual run from the **Run workflow** button in the repository's **Actions** tab. It can also be triggered through GitHub's supported workflow-dispatch API.

Reusable workflows can be called from another workflow with `workflow_call`.

```yaml
on:
  workflow_call:
```

> A reusable workflow uses `workflow_call` to declare that another workflow may invoke it.

### Scheduled triggers

```yaml
on:
  schedule:
    - cron: "0 9 * * 1-5"
```

> `schedule` runs a workflow automatically according to a POSIX cron expression. This example runs at 09:00 UTC every weekday.

### Multiple triggers

```yaml
on: [push, pull_request]
```

> List syntax enables more than one trigger for the same workflow. The workflow runs when either event occurs.

### Documentation

GitHub provides a comprehensive list of supported events and their activity types. Consult it instead of attempting to memorize every event:

- [Events that trigger workflows](https://docs.github.com/en/actions/writing-workflows/choosing-when-your-workflow-runs/events-that-trigger-workflows)

**Key takeaway:** Select workflow events based on the repository activity that should start automation. Use filters and activity types to narrow when a workflow runs, and use manual, reusable, or scheduled triggers when repository activity is not the right trigger.

---

## Workflow runners

**Concept:** A runner is a virtual machine or server that executes the jobs in a GitHub Actions workflow.

### GitHub-hosted runners

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
```

> `runs-on` selects the runner environment. GitHub-hosted runners provide managed Ubuntu, Windows, and macOS environments. GitHub provisions the machine, applies infrastructure maintenance, and disposes of the standard runner after the job finishes.

> Runner sizes and available resources can change. Check GitHub's current documentation when exact CPU, memory, storage, or platform specifications matter.

### Job isolation

> A GitHub-hosted runner is scoped to a job. All steps within one job execute on the same runner, but separate jobs receive separate runner instances by default.

> A dependency created with `needs` controls job order; it does not make the dependent job reuse the previous job's filesystem or installed software. Each job should prepare the environment it requires.

### Self-hosted runners

> A self-hosted runner is infrastructure managed by you or your organization. It can run on a machine or environment you control and can be registered at the repository, organization, or enterprise level.

> Self-hosted runners provide more control over the operating system, installed tools, hardware, and network. That control also makes you responsible for patching, security updates, maintenance, and runner isolation.

```yaml
jobs:
  test:
    runs-on: [self-hosted, linux]
```

> Labels in `runs-on` select a self-hosted runner with matching labels. Unlike a fresh GitHub-hosted runner, a self-hosted runner may retain state or data between jobs, so workflows should not depend on accidental leftovers.

### Resource awareness and security

> A workflow can pass locally but fail on a hosted runner because the runner has different resource limits. Account for CPU, memory, storage, operating-system differences, and installed tools when diagnosing CI failures.

> Use self-hosted runners cautiously with public repositories. Untrusted workflow changes or pull requests can create security risks for the infrastructure and secrets accessible to a self-hosted runner. GitHub-hosted runners are generally safer for public-repository workloads because the execution environment is managed and isolated by GitHub.

**Key takeaway:** Choose a runner with `runs-on`. GitHub-hosted runners are managed and typically start clean for each job; self-hosted runners offer control but require you to manage their state and security.

**Reference:** [GitHub-hosted runners](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners) and [self-hosted runners](https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners)
