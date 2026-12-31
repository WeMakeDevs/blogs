---
title: "Announcing Checkmate: The AI Security Hackathon"
description: "Build an automated check that stops a bad pull request before it's merged. Online and free, 28 to 31 January, with $10,000 in cash or a team trip to Barcelona."
datePublished: 2026-12-31
author: aayush-sharma
tags: ["hackathon", "technical", "wemakedevs"]
---

There are so many security threats around right now that it's hard to keep up, even if following them is your job. Attackers go after the packages we install, the accounts we publish from and the AI tools we've started to trust with our code. You don't have to work in security to be affected. Installing one bad update is enough.

It happened this August with keyv, a small library that apps use to store and look up data. It gets around 150 million downloads a week, and one morning a new version went live on npm with malware inside. The malware ran as soon as the package was installed, and [Snyk's write-up](https://snyk.io/blog/inside-keyv-npm-compromise-preinstall-malware-trusted-provenance-ide-hooks/) lists GitHub and npm tokens, cloud credentials and private keys among its targets. It used what it stole to poison other packages. By that evening, [StepSecurity had counted 444 of them](https://www.stepsecurity.io/blog/chaindrop-npm-worm).

The release looked genuine. The project's own pipeline had built it, and it carried the signed record that shows where a package was built. Its age was the clue. The bad versions were being installed within minutes or hours of going live, and StepSecurity now recommends waiting three to seven days before you adopt a new release.

A small script on your pull requests can apply that rule for the whole team. It reads your lockfile, which records the exact version of every package you use, looks up when each new version was published, and fails if one is too recent. It won't protect a laptop that has already installed the package, but it can keep that version out of `main`. Building something like that is the brief for Checkmate, our AI security hackathon with [Chainguard](https://console.chainguard.dev/signup?utm_source=wemakedevs&utm_medium=event&utm_campaign=fy27-gl-csd-wemakedevsjan2027&utm_content=checks).

Checkmate runs online from 28 to 31 January 2027. It's free and open to developers anywhere in the world, on your own or in a team of up to four. There's $10,000 in cash across the top three places, and the winning team can take a fully paid trip to Barcelona instead of its share. More than 1,800 people have registered already.

<Callout type="tip" title="Registration is open">
**[Apply for Checkmate](https://www.wemakedevs.org/hackathons/checkmate)**
</Callout>

![Checkmate, the AI Security Hackathon, online from 28 to 31 January 2027. First prize is a fully paid team trip to Barcelona. Other prizes are an iPhone 18 Pro, a PS5 with GTA 6, an Apple iPad, $1,000 in cash, swag and a call with Chainguard. The top three teams can choose $10,000 in cash instead.](images/announcing-checkmate/checkmate-banner.webp)

## What is a Check?

You probably have something close to one already. When you open a pull request, a linter looks at the style and your tests look at the behaviour. If either fails, you fix the code before it's merged.

Those tools don't know the rules that only your team knows, such as "never remove a test to make the build pass" or "ask before adding a new package". Rules like these usually live in a reviewer's head, and they get missed when the reviewer is busy.

A Check is one of those rules written as code. In its simplest form it's a short script that looks at the pull request and answers one question with a pass or a fail. The name comes from Chainguard Checks, the product from our hackathon partner Chainguard that runs these scripts for you. You don't need a security background to write one. If you can write a shell script, you can write a Check.

### Where it runs

You keep your Checks in a `.chainguard` folder in your repo, next to the code they protect. On every pull request, Chainguard Checks runs them in a fresh microVM, which is a small, isolated virtual machine. It has no network access unless you allow a host, so a script can't quietly send your code somewhere else. You can also start it from your terminal before you open the pull request, and so can your coding agent.

### A small example

In Python, `breakpoint()` pauses the program so you can debug it. It's useful on your laptop, and a problem if it reaches production. This Check from our quick start fails when somebody leaves one behind.

```yaml
version: 1
environment:
  packages: [git]
checks:
  no-debug-lines:
    script: |
      if git grep -n "breakpoint()" -- "*.py"; then
        echo "Someone left a debug line in. Take it out before you merge."
        exit 1
      fi
```

The script searches every Python file for that line. If it finds one, it prints a message and exits with 1, which marks the Check as failed. If it finds nothing, the Check passes.

To try it, save the file as `.chainguard/no-debug.yaml`, add a `breakpoint()` to a Python file on a branch and open a pull request. The Check fails and prints the file and line. Take the line out, push again and it passes. We call that pull request your best save, and every team submits one.

![A best save. On the first push, lint and tests pass but the test-guard Check fails because an agent deleted a failing test. On the second push, all three pass.](images/announcing-checkmate/best-save.webp)

*Another example, for teams that use coding agents. This Check fails when a test disappears.*

The [Resources page](https://www.wemakedevs.org/hackathons/checkmate/resources) has the full setup, from installing `chainctl` to making your Check a required status on `main`.

## Start with a review comment you're tired of writing

If you review code at work, your best idea may already be in your own comment history. Look for something you've had to point out on several pull requests, or an incident where the fix was "we should have caught this in review". Write the rule down in one sentence, then write one change that should fail it and one that should pass. If you can do both, you have a project.

These are a few places to begin.

| What goes wrong | What your Check could do | Track |
| --- | --- | --- |
| A package version published this morning gets added | Fail anything newer than a limit your team sets | Secure Your Project with Checks |
| An agent deletes or skips a failing test | Compare the branch with `main` and name the missing test | Keep Your Agent in Check |
| An agent adds a package that doesn't exist | Look up every new dependency before the merge | Keep Your Agent in Check |
| Someone edits the login code without adding a test | Fail and list the files that need one | Secure Your Project with Checks |
| An API change breaks the apps that call it | Compare the schema with `main` and point to the field | Build Your Own Check |

Your entry has to be a public repo on github.com. If the idea comes from work, rebuild the problem in a small sample project with made-up data, and check what your employer allows before you publish.

## Three tracks, one scorecard

Each project enters one track, and all three compete for the same prizes. Pick the one closest to the problem you want to solve.

![The three Checkmate tracks. Track 1, Build Your Own Check. Track 2, Keep Your Agent in Check. Track 3, Secure Your Project with Checks.](images/announcing-checkmate/tracks.webp)

**Build Your Own Check** is the main track, for any problem you keep running into. If your idea doesn't fit the other two, it belongs here.

**Keep Your Agent in Check** covers mistakes made by coding agents, such as a deleted test. It also covers agents that use Checks to fix their own work.

**Secure Your Project with Checks** is for stopping a security problem before it's merged, such as a risky new package.

### How projects are scored

Whichever track you choose, your project is scored out of 100 on the same five things. Being useful to others counts the most, so solve a problem that other teams have too.

![Checkmate scorecard, out of 100. Useful to others 30, easy to reuse 20, well built 20, original idea 20, clear demo 10.](images/announcing-checkmate/scorecard.webp)

Half the points depend on other people being able to use what you made. Before picking the winners, we copy the highest-scoring Checks into a repo they've never run in, and a Check that doesn't work there loses points. Do the same test yourself on Saturday. Copy the folder into a second repo, write down everything you had to change, and put that in your README.

It also needs to stay quiet when there's nothing to find. A Check that fails on a clean repo is one that people will switch off.

## What you can win

Each winning team chooses between its prize and the cash. The Barcelona trip includes a seat at our Cloud Native Hackathon on 15 March 2027.

![Checkmate prizes. First place, a fully paid trip to KubeCon Barcelona for your team or $5,000. Second place, an iPhone 18 Pro for each team member or $3,000. Third place, a PS5 GTA 6 bundle for each team member or $2,000.](images/announcing-checkmate/prizes.webp)

The winning teams also get a private call with Chainguard's team to walk through what they built and talk about their careers. The top 20 teams get swag, and the best blog post about a Checkmate project wins an iPad. The most useful Checks go into a public catalogue with credit to the people who built them, so your work stays findable after the weekend.

There's an optional side track with Firedrill, which sends AI users through your app and shows you where they get stuck. It has $1,000 in cash prizes, and the top team gets a call with the Firedrill team. Skipping it doesn't affect your main score.

*The Cloud Native Hackathon is a WeMakeDevs event and is not affiliated with the KubeCon conference.*

## Fitting it around a full-time job

The hackathon opens on a Thursday, so two of the four days are working days for a lot of you. The rules let you try Checks and start on your idea before it begins. You can also bring an existing project, as long as you make significant changes during the hackathon and say what they are, because we only judge the new work.

| When (IST) | What to do |
| --- | --- |
| This week | Sign up, connect a repo and get one Check passing |
| Thursday, 14 January, 11:30 pm | Join the live workshop with Erika Heidi from Chainguard, who adds security scans and CI tests to a GitHub repo |
| Monday, 25 January, 9:30 pm | Bring your questions to the livestream with Erika and Kunal |
| Thursday, 28 January and Friday, 29 January | Build your Check in the evenings and give it a real problem to catch |
| Saturday, 30 January | Copy it into a different repo and fix what breaks |
| Sunday, 31 January | Finish the README, record the demo and submit by 11:59 pm |

The [schedule page](https://www.wemakedevs.org/hackathons/checkmate/schedule) shows every session in your own time zone.

## What you'll submit

- A public GitHub repo with at least one Check in its `.chainguard` folder
- A README that explains how to add it to another project
- An open source licence, such as MIT or Apache 2.0
- Your best save, as a link to one pull request that fails and then passes
- A demo video of three minutes or less
- A few lines of feedback on Checks

You can write the code yourself or use a coding agent, but you have to understand it and be able to explain it. What you build stays yours. Read the [full rules](https://www.wemakedevs.org/hackathons/checkmate/rules) before you start.

## How to join

1. [Sign up for Chainguard Checks](https://console.chainguard.dev/signup?utm_source=wemakedevs&utm_medium=event&utm_campaign=fy27-gl-csd-wemakedevsjan2027&utm_content=checks). The Starter plan is free and doesn't need a credit card. Use your company email if you have one.
2. Create an organisation, open Settings and copy your Organization UID.
3. [Apply on the Checkmate page](https://www.wemakedevs.org/hackathons/checkmate) and paste the ID into the form.

Everyone on your team does this individually, and you add your teammates when you submit. If you get stuck, ask in the [WeMakeDevs Discord](https://discord.gg/wemakedevs). The Chainguard team will be there during the hackathon too.

Then send this to the colleague who leaves the same review comments you do. You may have found your team.

<Callout type="tip" title="Registration is open">
**[Apply for Checkmate](https://www.wemakedevs.org/hackathons/checkmate)**
</Callout>
