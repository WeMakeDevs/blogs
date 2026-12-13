---
title: "How to Build Agents That Pick Up After a Crash"
description: "Build a two-agent workflow with Omega, stop it after the first agent finishes, and use its checkpoint to finish the report."
datePublished: 2026-12-13
author: kunal-kushwaha
tags: ["technical", "hackathon", "ai"]
---

A pull request renames the command developers use to start a service. CI passes because the tests still run. The next person to clone the repo follows the README, gets a missing-script error, and has to ask the team which command actually starts the app. The README was supposed to save them that conversation.

A scheduled check can catch that earlier. Compare the `npm run` commands in the README with the scripts in `package.json` and leave the maintainer a report that shows exactly where the two disagree. In the version I built, one Omega agent writes up the finding and a second reviews it against the original script names. The checker saves the first agent’s work to disk so the review can pick up after a restart.

That restart is part of the brief for [Night Shift](https://www.wemakedevs.org/hackathons/nightshift), our online hackathon with Sonar and Future AGI from **17 to 23 December 2026**. Pick a chore your team does by hand, give it to a team of agents for six hours, and show where they pick up if the process stops. Here’s how to try that with two files and a broken setup command.

## Try the README checker

The **[Night Shift README Checker](https://night-shift-readme-checker.melodichornbill6.chatgpt.site/)** opens with two files from `sample-service`, a small Node.js repo I made for this walkthrough. Its README says to run `npm run demo`. Its `package.json` only defines `demo:local`. Click **Check README** and you’ll see the mismatch below the two editors.

![The live README Checker flags demo as missing. The README on the left uses demo, and package.json on the right defines demo:local.](images/how-to-build-agents-that-pick-up-after-a-crash/checker-missing.jpg)

Change the README on the left to `npm run demo:local` and run it again. The result now says `Missing scripts: none`. You can also paste in both files from your own project. The comparison runs in your browser.

![The live README Checker reports no missing scripts after the README is updated to use demo:local.](images/how-to-build-agents-that-pick-up-after-a-crash/checker-corrected.jpg)

## Where Omega comes in

The two lists in the browser result are the same evidence the local checker passes to Omega. The inspector explains the mismatch. The reviewer gets the original lists and the inspector’s explanation. The report gives the maintainer enough to decide whether to change the README or restore the old script name.

![Diagram showing README and manifest evidence passed to the Omega inspector, saved to disk, and reviewed for the morning report](images/how-to-build-agents-that-pick-up-after-a-crash/workflow.png)

## 1. Run the checker locally

With Node.js 22.18 or later, [get the Node.js example](https://night-shift-readme-checker.melodichornbill6.chatgpt.site/night-shift-node-example.zip) and open the extracted folder in a terminal. This first run checks the included `sample-service` project with scripted model replies.

```bash
npm ci
node shift.mjs start first-pass
cat runs/first-pass.md
```

The output should contain `Missing scripts: demo`. For a clean case, replace `npm run demo` with `npm run demo:local` in `sample-service/README.md` and run `node shift.mjs start clean-pass`. The report should now say `Missing scripts: none`. Restore the old command before the restart drill.

### Register both agents

On my first run, the checker found the missing script and Omega stopped at `inspect`. I’d registered the model and defined both agents, but I’d left the agents out of the runner’s configuration.

![The first saved run shows the input step succeeding and the inspector failing because the runner did not have the agent registered](images/how-to-build-agents-that-pick-up-after-a-crash/first-failure.png)

The provider registry tells Omega where it can send a model request. The `agents` array tells this runner which named agents can execute the workflow’s steps. When the log says `unknown agent`, check the second list first.

```javascript
const runner = new AgentWorkflowRunner({
  runtime: new OmegaRuntime({ providers }),
  agents: [inspectorSpec, reviewerSpec],
  onEvent: saveProgress,
})
```

The starter defines its event callback inline. When Omega emits `workflow.checkpointed`, the program writes a temporary file and renames it over the previous checkpoint. Then it logs which nodes are done and which one comes next. The runner’s resume call follows [Omega’s crash recovery example](https://github.com/future-agi/omega/tree/v1.0.1/examples/cookbook/39-crash-safe-workflow), so you can follow the same pattern with your own steps.

## 2. Set up Tirion and SonarQube

You’ll need **Node.js 22.18 or later**, Git, and a model you can use in Tirion. The starter uses Omega Core `1.0.1`. The commands below use Bash. If you’re on Windows, follow [Tirion’s PowerShell installation steps](https://github.com/tirioncode/tirion#install) before creating the repo.

```bash
curl -fsSL https://raw.githubusercontent.com/tirioncode/tirion/main/install.sh | sh
mkdir my-night-shift
cd my-night-shift
git init -b main
tirion
```

Pick a provider in Tirion and ask it to write a function that compares two lists of script names. Give it `["demo"]` and `["demo:local"]` and ask for the missing names. Before kickoff, keep this work in a practice repo. Start work on your entry after the event opens.

Push the initial commit to a public GitHub repo, then [import the repo into SonarQube Cloud](https://docs.sonarsource.com/sonarqube-cloud/getting-started/github). If automatic analysis is available, use the GitHub integration. Otherwise, follow the project’s CI instructions. Check that SonarQube can see `main` and that the analysis is for the commit you just pushed.

In Tirion’s terminal app, run the command below. In the desktop app, open **Config → Vortex**. Sign in and select the SonarQube project you just imported. If the connection fails, the [WeMakeDevs Discord](https://discord.gg/wemakedevs) has a help channel for Tirion.

```text
/config vortex
```

Once both tools point at the same repo, have Tirion make a small change on a branch and look at what SonarQube reports. Keep the commit and the result handy for your demo. On submission day, judges need the passing gate on `main`.

When you’re ready to adapt the checker with Tirion, give it the two files from your project and describe what each agent should do.

> Read script names from the README and package.json. Have an inspector explain a mismatch and a reviewer check that explanation against the original names. Save progress after each step and write a Markdown report for the maintainer.

## 3. Stop and resume the run

Both agents in this run used Qwen 2.5 3B. [Install Ollama](https://ollama.com/download) and start it, then pull the model and run the drill. If you already have [a model provider set up in Omega](https://docs.futureagi.com/docs/omega/get-started/quickstart#run-it-on-a-real-model), you can set `NIGHT_MODEL` to that model instead.

```bash
ollama pull qwen2.5:3b
export NIGHT_MODEL=ollama:qwen2.5:3b
PAUSE_FOR_DRILL=1 node shift.mjs start recovery-demo
```

Wait for `drill_pause`. The log should say that `inspect` has completed and `review` is next. The program gives you 30 seconds to stop it at that point. Press **Ctrl+C** in the running terminal, then start a new process with the same ID and model setting.

```bash
node shift.mjs resume recovery-demo
cat runs/recovery-demo.jsonl
cat runs/recovery-demo.md
```

![Actual Ollama recovery log with the inspector checkpoint saved before termination, followed by resume at review and a finished report](images/how-to-build-agents-that-pick-up-after-a-crash/restart-trace.png)

In the recorded test, the process was killed with `SIGKILL` during the pause. The next process resumed at `review`, and there was no second inspector step in the log. That’s the evidence worth showing on screen. An exit followed by a second successful run would look much the same from the final Markdown file alone.

A checkpoint saves completed work. A step interrupted before its checkpoint may run again. This example can safely regenerate a note. If your own workflow sends a notification or opens a PR, give that action a stable ID and check for an existing result before retrying it.

With `NIGHT_MODEL` still set, you can point the checker at your own Node.js project. Run this from the starter folder and pass the directory that contains your `README.md` and `package.json`. The checker writes its report back to `runs/my-repo.md` in the starter folder.

```bash
node shift.mjs start my-repo /path/to/your/node-project
cat runs/my-repo.md
```

## 4. Check the morning report

The first local-model report got the general idea but said the `demo` command was “not fully explained in the README.” That’s the wrong half of the problem. The README had told the reader what to type. The manifest had no script by that name.

I tightened the prompt and ran it again. This time the reviewer correctly listed `demo` as missing, then suggested adding a mention of it to the README. It was already there. Look at the first line in the report below. `Missing scripts: demo` comes straight from the file comparison, so a maintainer can trust that finding while they check the suggestion against the two files.

![Rendered excerpt of the actual local-model morning report showing the missing demo script separately from the reviewer’s note](images/how-to-build-agents-that-pick-up-after-a-crash/morning-report.png)

In your own report, link to the check that produced each finding and put repair suggestions in a separate section. If the same finding turns up on every scheduled pass, give it one line with the first and last time you saw it. The maintainer already has enough to read.

## 5. Run it for six hours

Set your runtime model and give the launcher the path to a repo you’re allowed to use. Use a machine that stays awake and a disk that persists after the process exits.

```bash
export NIGHT_MODEL=ollama:qwen2.5:3b
bash overnight.sh /path/to/your/repo
```

The launcher checks the repo every 15 minutes and gives each pass its own run ID. For your entry, let it run unattended for six consecutive hours. Run the restart drill separately. When you come back, the shift summary should give you a start time, an end time, and the IDs of any failed passes.

Open one of the per-pass reports and check what it found. A pass that found zero mismatches should still leave a timestamp and a result. If a model call failed, look up that run ID in the shift log to see which step failed.

If you want the report to cover SonarQube too, put the gate status next to the commit SHA it applies to. If you need a durable queue for a job you’ll run every night, [Omega’s scheduled agent example](https://docs.futureagi.com/docs/omega/cookbook/41-nightly-scheduled-agent) shows how to wire one up.

## 6. Enter Night Shift

![Night Shift hackathon artwork from WeMakeDevs, Sonar and Future AGI](images/how-to-build-agents-that-pick-up-after-a-crash/night-shift-cover.jpg)

If you’re a working professional who graduated in 2026 or earlier, you can [register for Night Shift](https://www.wemakedevs.org/hackathons/nightshift) on your own or in a team of up to four. Everyone on the team registers individually. Hacking starts at **12:01 am IST on Thursday, 17 December**. Build with Tirion and run at least two agents on Omega.

Start the video with the one thing your project does and the file, ticket, or report someone gets at the end. Show Tirion working on the project and the passing SonarQube gate. Then spend the longest part of the video on the stop and restart. Open the log, point out the last completed step, and show the next one running. End with the six-hour timestamps and the morning report you would actually want to open.

Submit a **public repository**, a **passing SonarQube Cloud project link for `main`**, **the log of the unattended six-hour run**, and a **demo of three minutes or less**. Put the run instructions in your README. Include safe portions of the logs and keep your credentials and private checkpoints local. There’s also a separate prize for the best morning report, so put the file or panel on screen long enough for someone to read it.

[Submit your project on the Night Shift page](https://www.wemakedevs.org/hackathons/nightshift) by **11:59 pm IST on Wednesday, 23 December**.
