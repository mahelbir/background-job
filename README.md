# Background Job

[![npm version](https://img.shields.io/npm/v/background-job.svg)](https://www.npmjs.com/package/background-job)
[![license](https://img.shields.io/github/license/mahelbir/background-job.svg)](https://github.com/mahelbir/background-job/blob/HEAD/LICENSE)

Managed background jobs with controlled execution loops and per-job enabling, disabling, suspension, and cooldown for
long-running workers.

## Installation

```bash
npm i background-job
```

The package ships both ESM and CommonJS builds:

```javascript
// ES Module
import {BackgroundJob, BackgroundJobRunner} from "background-job";

// CommonJS
const {BackgroundJob, BackgroundJobRunner} = require("background-job");
```

## Usage

Subclass `BackgroundJob` for the work and `BackgroundJobRunner` to enumerate which jobs run.

### Fixed worker pool

Identical workers that each loop with a delay. Config sets the pool size, and a worker backs off when there is nothing
to do:

```javascript
import {BackgroundJob, BackgroundJobRunner} from "background-job";

class QueueWorker extends BackgroundJob {
    async execute() {
        const item = await pullNextItem();
        if (!item) {
            return this.disable(); // stop and cool down; a later poll re-enables it
        }
        await processItem(item);
    }
}

class QueueRunner extends BackgroundJobRunner {
    async getExecutableJobs() {
        const workers = config.get("queue.workers", 3);
        return this.constructor.iteratingJobList(workers, QueueWorker, {delayMs: 1000});
    }
}

await new QueueRunner("queue").executeJobs(); // runs forever, polling for executable jobs
```

### One job per entity

When the work is dynamic, such as one job per row from a data source, return `BackgroundJobDefinition` objects directly.
`initParams` carries per-job context into `init()`, and the lifecycle hooks set up and tear down resources:

```javascript
import {BackgroundJob, BackgroundJobRunner} from "background-job";

class AccountJob extends BackgroundJob {
    init(account) {
        this.account = account;          // the definition's initParams
        this.api = createApiClient(account);
    }

    async execute() {
        await this.api.sync(this.account);
    }

    destroy() {
        this.api.close();                // called once when the job stops
    }
}

class AccountRunner extends BackgroundJobRunner {
    async getExecutableJobs() {
        const accounts = await loadActiveAccounts(); // dynamic, e.g. from a DB
        return accounts.map((account) => ({
            id: account.id,
            jobClass: AccountJob,
            initParams: account,
            delayMs: 2500,
        }));
    }
}

await new AccountRunner("account").executeJobs();
```

`getExecutableJobs()` decides which jobs are active on every poll. A returned id keeps its job running. If a later poll
leaves the id out, the runner disables the job and calls its `destroy()` once the loop ends.

## How it works

`executeJobs()` runs a polling loop every `pollIntervalMs`. On each tick it calls `getExecutableJobs()`, lifts any
expired suspensions, and starts every enabled job that is not already running. Each started job is jittered to avoid a
thundering herd, then loops its own `execute()` with the configured delay until it is disabled.

## API

### `BackgroundJob`

Base class for an individual job. You subclass it and override the hooks; the runner creates the instances.

| Member                              | Description                                                                                     |
|-------------------------------------|-------------------------------------------------------------------------------------------------|
| `async execute()`                   | **Abstract.** The job's work; must be overridden or it throws. Called repeatedly while enabled. |
| `init(params)`                      | Optional setup hook, called once before the loop starts.                                        |
| `destroy()`                         | Optional teardown hook, called once after the loop ends.                                        |
| `isEnabled()`                       | Returns whether this job is still enabled in the runner.                                        |
| `disable(suspendDurationMs = 5000)` | Disables the job and suspends it for a cooldown; pass `0` to disable without suspending.        |
| `runner` / `id` / `name`            | The owning runner, this job's id, and its derived name (`"<base> #<id>"`).                      |

### `BackgroundJobRunner`

Orchestrator that owns enabled/running/suspended state per job id.

| Member                                              | Description                                                                                                   |
|-----------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| `new BackgroundJobRunner(name = "BackgroundJob")`   | `name` is the base name jobs derive from; `" Runner"` is appended for the runner's own name.                  |
| `async getExecutableJobs()`                         | **Abstract.** Return the `BackgroundJobDefinition[]` that should be running; must be overridden or it throws. |
| `async executeJobs(pollIntervalMs = 1000)`          | Starts the main loop. Runs indefinitely.                                                                      |
| `isJobEnabled(id)` / `isJobRunning(id)`             | `boolean` state checks by id.                                                                                 |
| `disableJob(id)`                                    | Disables a job by id (stops its loop on the next iteration).                                                  |
| `suspendJob(id, durationMs)`                        | Suspends a job by id for `durationMs`, preventing re-enable until it elapses.                                 |
| `static iteratingJobList(count, jobClass, options)` | Builds `count` identical definitions with sequential 1-based index ids.                                       |

### `BackgroundJobDefinition`

`getExecutableJobs()` returns one of these per job:

| Field          | Type                   | Description                                                                                                                                                          |
|----------------|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `id`           | `string \| number`     | Unique job identifier.                                                                                                                                               |
| `jobClass`     | `typeof BackgroundJob` | The `BackgroundJob` subclass to instantiate.                                                                                                                         |
| `initParams`   | `*`                    | Optional. Passed to the job's `init()`.                                                                                                                              |
| `delayMs`      | `number`               | Optional, default `0`. Delay between executions in ms.                                                                                                               |
| `isFixedDelay` | `boolean`              | Optional, default `true`. When `true`, the job waits the full delay after each run (fixed-delay); when `false`, execute time counts toward the delay (fixed-rate).   |

## Support

If this project helps you, please consider giving it a [Star ⭐️](https://github.com/mahelbir/background-job) on GitHub.
This will encourage us to continue developing and maintaining this project.
