---
title: "Announcing Health Hacks"
description: "Four days to build something for better health on AWS. Free and online for university students in India, 7 to 10 January, with $10,000 in AWS credits."
datePublished: 2026-12-31
author: aayush-sharma
tags: ["hackathon", "wemakedevs", "aws"]
---

[A study of 2,840 adults in India](https://www.frontiersin.org/articles/10.3389/fphar.2023.1183818/full) with long-term health conditions found that only about half were keeping up with their medicines. Some had never started treatment and others had stopped partway. The researchers also pointed out that their survey couldn't show whether people took each dose as prescribed, so the real gap may be wider.

Families have the same blind spot. If your grandmother takes six tablets a day, a phone call tells you how she's doing, but it's a poor way to find out whether she took the one after lunch. You could build something for that in four days, with her schedule, a reminder at the right time and a message to the family when a dose is missed.

Health Hacks is the fourth stop of the Bharat Builds Tour, in collaboration with [AWS Builder Center](https://bit.ly/abc-login). It runs online from 7 to 10 January 2027, and it's free for university students across India. You need to [verify your student status](https://bit.ly/abc-verify) to take part. The ten best teams win $1,000 each in AWS credits, and up to ten students can go straight to an interview at Amazon without the screening round.

<Callout type="tip" title="Registration is open">
**[Check in for Health Hacks](https://www.wemakedevs.org/aws/health)**
</Callout>

![Health Hacks, the fourth Bharat Builds event from WeMakeDevs and AWS Builder Center. Online across India, 7 to 10 January 2027.](images/announcing-health-hacks/health-hacks-banner.webp)

## Who can join

You can enter if you're a university student in India and you're 18 or older. Any year and any branch is fine, and you don't need a medical background or any AWS experience. Build alone or in a team of up to four, including friends from other colleges.

If you signed up for an earlier Bharat Builds hackathon, that registration still counts. You only need to check in for this one.

## Pick one person and one problem

The theme is health and wellbeing, which covers food, fitness, sleep, mental wellbeing, medicines and getting to a doctor. That's a lot of room, so start with somebody you can call. Ask them what they did the last time they were unwell, and listen for the step where they had to wait, guess or phone someone. Build for that step.

![Pick a health problem to solve. Food, fitness, sleep, mental wellbeing, medicines, or getting to a doctor.](images/announcing-health-hacks/theme.webp)

Two rules apply to every project. Use sample data and never a real person's medical records. And don't present what you build as a replacement for a doctor.

## Three ideas you could finish by Sunday

### A medicine reminder the family can see

Start with one person and three tablets. Send a reminder at each time, let her mark it as taken with one tap, and message a family member if she doesn't. The hard part is that lunch isn't at the same time every day, and too many reminders will teach her to ignore them. Your demo can show one missed tablet and the message that follows.

![A first version of the medicine reminder in four steps. EventBridge starts the reminder, Lambda and SNS send her a message, the app checks DynamoDB for her tap, and the family gets a message if the tablet was missed.](images/announcing-health-hacks/medicine-reminder.webp)

### A clinic queue you don't have to stand in

Give each patient a token on their phone and show how many people are ahead. One doctor and one queue is enough for a first version. Waiting times are hard to estimate, because one consultation takes two minutes and the next takes twenty. Try showing a range, and test it with a made-up morning of thirty patients. API Gateway, Lambda and DynamoDB will get you a long way.

### What the hostel mess is feeding you

Take one week's menu and work out roughly what a student is eating, then point out where the protein is low and what the canteen sells that could help. Portions depend on who is serving that day, so tell people how rough the numbers are. You already have the test data on the mess noticeboard. Textract can read the menu from a photo, or you can type in the first week by hand.

There are [more ideas on the Health Hacks page](https://www.wemakedevs.org/aws/health#ideas), including a blood donor finder and a health diary you can talk to in Hinglish.

## What earlier winners got right

The Vayu Project won the Air track at Environmental Hacks. Harsh Kumar built it alone, and it takes public air-quality data for one place and tells you whether to walk or stay in. WristHeat won the Heat and Water track by reading a person's own smartwatch data and turning their heat strain into green, amber or red.

![Students working on their laptops at the Environmental Hacks Build Day in Delhi.](images/announcing-health-hacks/environmental-hacks-build-day.webp)

*Teams at the Environmental Hacks Build Day in Delhi.*

Both give one person one clear answer, and that's a good size for four days. Spend ten minutes in the [Environmental Hacks projects](https://www.wemakedevs.org/aws/env/projects) and the [First Commit projects](https://www.wemakedevs.org/aws/first-commit/projects) before you settle on yours.

## If you've never used AWS

Your project has to use AWS, and there are two ways to do that. You can deploy on AWS services such as Lambda, DynamoDB or Amplify. Or you can build on your own laptop with AWS open-source tools such as Strands Agents, SAM CLI or LocalStack, which don't need an AWS account. Judges score both with the same care.

A new AWS account comes with up to $200 in free credits, which is enough to build and deploy a hackathon project. If you run out, you can [request more from us](https://www.wemakedevs.org/forms/health-hacks-credits-request).

Before Thursday, try to save one record and read it back. That could be one tablet, one token or one meal. Once that works, you've done the piece that all three ideas above are built on. [AWS Builder Center](https://bit.ly/abc-login) has free workshops and eight-hour sandboxes for practice, and they're all linked on the [Resources page](https://www.wemakedevs.org/aws/health/resources).

## How the Amazon interviews work

The judges can put forward up to ten students from top projects to Amazon's University Talent Acquisition Team. Your project stands in for the screening round, and you go to an interview for a six-month internship or a full-time role.

This is open to final-year students graduating in 2027 and pre-final-year students graduating in 2028. If you want to be considered, [get your student status verified](https://bit.ly/abc-verify) before the hackathon starts on 7 January. It's an interview and not a job offer, and ten is the maximum, so fewer students may go forward.

Prizes and interviews are decided separately. You can be picked for an interview without winning a prize, and winning a prize doesn't guarantee an interview. Read the [full terms](https://www.wemakedevs.org/aws/rules#terms).

If you're in first or second year, you can still win the credits, and everyone who submits a project gets a certificate. You'll also have a finished project to show when your turn for interviews comes.

## What you can win

![Health Hacks prizes. Up to 10 students get a fast-track interview at Amazon, the top 10 teams get $1,000 each in AWS credits, everyone who submits gets a certificate, and the Firedrill side track has $1,000 in cash.](images/announcing-health-hacks/prizes.webp)

Firedrill sends AI users through your app and shows you where they get stuck. To enter the optional side track, fix what they find and add your Firedrill run to your submission. The top team also gets a call with the Firedrill team. Skipping it doesn't change your main score.

## Your four days

- **Thursday, 7 January:** The clock starts at 8 am IST. Write one sentence about who you're building for, create the repo and get one small thing running before you sleep.
- **Friday, 8 January:** Build the main path from start to finish, even if it looks plain. For the clinic queue, that means one patient takes a token and sees it move.
- **Saturday, 9 January:** Hand your phone to somebody who hasn't heard the idea and don't explain anything. Fix the first place they stop, then start on the video.
- **Sunday, 10 January:** Submit by midnight IST at the end of the day. Aim for the afternoon, so a slow upload doesn't cost you four days of work.

You can learn, plan and practise as much as you like before Thursday, but the project itself has to start after the clock does.

## Your video carries the project

You'll submit a public repo, a short writeup and a YouTube demo under three minutes. There's no live demo, and if the video doesn't show a feature, it doesn't count.

Spend the first twenty seconds on the person and their problem. Use the next two minutes to show the app working, and point out where AWS fits while it's on screen. Set the video to public or unlisted, then open the link in a signed-out browser to check that it plays.

## Do these before Thursday

1. [Register and check in for Health Hacks](https://www.wemakedevs.org/aws/health). Each teammate needs their own account.
2. [Verify your student status](https://bit.ly/abc-verify) on AWS Builder Center. It's free and mandatory. The form takes about two minutes, but keep your student ID, fee receipt or enrolment letter ready in case you're asked for proof.
3. Find your team, or join the [WeMakeDevs Discord](https://discord.gg/wemakedevs) and look in the team-forming channels.
4. Call the person you want to build for and ask about the last time they were unwell.

Verification can be finished after you submit if you're only going for the prizes. For the Amazon interview, get it done before the 7th.

Send this to the friend you'd want on your team, and we'll see you on Thursday morning.

<Callout type="tip" title="Registration is open">
**[Check in for Health Hacks](https://www.wemakedevs.org/aws/health)**
</Callout>
