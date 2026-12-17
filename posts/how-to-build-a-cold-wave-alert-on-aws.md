---
title: "Build a cold-wave alert that expires on time"
description: "Turn an IMD bulletin into a district alert in English and Hindi. Deploy the replay on AWS Lambda with Terraform, then test the exact moment the warning expires."
datePublished: 2026-12-17
author: kunal-kushwaha
tags: ["hackathon", "wemakedevs", "aws"]
---

A school bus coordinator gets a cold-wave warning in the parents’ group before the first pickup. The screenshot says **cold wave**, but the district name is out of frame. The only time she can see is when somebody forwarded it. Before she can tell parents anything useful, she has to find the original bulletin and check whether it covers their district this morning.

That’s the part a small web app can handle. Give the warning a link that opens to the district, the exact time it expires, and what the India Meteorological Department (IMD) advises. If someone opens the link after the warning ends, the page says so and sends them to the current district warnings. The same information is available in English and Hindi, so the person forwarding it doesn’t have to translate it in the group chat.

This is a project you could build at [Winter Hacks](https://www.wemakedevs.org/aws/winter), the online Bharat Builds hackathon with AWS Builder Center from **17 to 20 December 2026**. If you’re joining, [register for Bharat Builds](https://www.wemakedevs.org/aws) and [check in for Winter Hacks](https://www.wemakedevs.org/aws/winter). [AWS Builder Center student verification](https://bit.ly/abc-verify) is required and can be completed before or after you submit.

## What the alert shows

Open the [cold-wave alert demo](https://winter-hacks-cold-wave-alert.melodichornbill6.chatgpt.site/) and pick **New**. The card is for Churu, Rajasthan, and the first thing to check is **Valid until**. That’s the time the warning ends. **IMD bulletin issued** tells you when the source was published, and **Replay time** is the clock the app uses to decide what to show.

![The Churu replay served by AWS Lambda in Mumbai shows the new warning, district, expiry, issue time, and official IMD link.](images/how-to-build-a-cold-wave-alert-on-aws/aws-new-warning.jpg)

*The app running on Lambda in Mumbai. You can read the district and deadline before opening the bulletin.*

Now switch to **Simulated update**, then **Expired**. Try the same sequence in **हिन्दी**. The wording changes, and the district and deadline stay the same. This walkthrough replays a saved IMD Jaipur bulletin using a fixed clock. The linked demo runs in your browser after teardown. For decisions today, open the [current IMD district warnings](https://mausam.imd.gov.in/responsive/districtWiseWarningGIS.php).

## Architecture and prerequisites

Bundle one district bulletin with the Python handler. When a request arrives, Lambda picks the bulletin edition for that time and returns the card or the JSON behind it.

![Request flow from the browser through a local signing process, the function URL, and the Lambda handler in Mumbai. The handler uses a bundled IMD bulletin, and Lambda assumes the execution role.](images/how-to-build-a-cold-wave-alert-on-aws/aws-architecture.jpg)

*The browser talks to the local preview. The preview signs the request, and Lambda returns the card or its data.*

| AWS resource | What it does in this project |
| --- | --- |
| Lambda function | Reads the bundled bulletin and serves the HTML card at `/` and JSON at `/alert` |
| Lambda function URL | Accepts signed HTTPS requests from the preview process |
| IAM execution role | Lets the Lambda service start the function. Reading a file in the code bundle needs no additional AWS permissions |

Get the [example source](https://winter-hacks-cold-wave-alert.melodichornbill6.chatgpt.site/winter-cold-wave-example.zip), [Python 3.12](https://www.python.org/downloads/), [Terraform 1.8 or newer](https://developer.hashicorp.com/terraform/install), `curl` and an [authenticated AWS CLI v2 profile](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-authentication.html). You can do the first four steps locally. Before deploying, check the request and compute allowances on your account in [AWS Free Tier usage](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/using-free-tier-api.html).

## 1. Start with the district row

In the [IMD Jaipur bulletin](https://mausam.imd.gov.in/jaipur/mcdata/state.pdf#page=7), the West Rajasthan table lists a cold wave for Churu on **14, 15, 16 and 17 December**. That PDF is a rolling file, so it may show a newer issue when you open it. The walkthrough ships with the values transcribed from the 14 December issue. IMD’s [dated national release](https://mausam.imd.gov.in/Forecast/marquee_data/Press%20Release%2014-12-2026.pdf#page=2) also describes possible cold-wave conditions in isolated pockets of West Rajasthan in that period. Use the district table to decide which district to put on the card.

IMD’s published daily forecast convention runs from **8:30 am IST on the named day to 8:30 am the next day**. The final day in this row is 17 December, so this card’s window ends at **8:30 am IST on 18 December**. The bulletin was published at 1 pm on the 14th, after the first day’s forecast window started. The app stores those as separate times and won’t show the bulletin before it was issued. [IMD forecast validity convention](https://mausam.imd.gov.in/bhopal/mcdata/umsbhp.pdf)

```json
{
  "district": "rj-churu",
  "issuedAt": "2026-12-14T13:00:00+05:30",
  "startsAt": "2026-12-14T08:30:00+05:30",
  "endsAt": "2026-12-18T08:30:00+05:30"
}
```

For a first build, transcribe one row by hand and ask a teammate to check it against the source. A district ID keeps your app from mixing up places with similar names. Save the source issue time with each row, and keep the date and time zone in the data. When you add a second district, its rows should be just as easy to trace back.

## 2. Run the example locally

From the extracted example folder, start the local server. It calls the same Python handler that Lambda will run.

```bash
python3.12 local.py
```

Open `http://127.0.0.1:8765/?district=rj-churu&lang=en&replay=new`. The page serves the alert card. Add `/alert` before the query string to get the same data as JSON.

```bash
curl -fsS 'http://127.0.0.1:8765/alert?district=rj-churu&lang=hi&replay=updated' |
  python3.12 -m json.tool --no-ensure-ascii
```

Look for `"status": "updated"`, `"revision": 2`, and the original `endsAt`. The three replay choices advance the clock. They leave the district and source bulletin in place. The app links to [IMD cold-wave guidance](https://mausam.imd.gov.in/responsive/coldwave_guidance.php) and paraphrases two of IMD’s general tips about staying indoors where possible and dressing in warm layers. Keep that guidance in a field of its own. A change to the warning’s dates shouldn’t quietly rewrite the advice.

## 3. Update the wording without moving the deadline

The replay’s second edition makes “isolated pockets” easier to spot. Its publish time belongs to the app’s simulated revision. The original IMD issue time and the deadline stay put. This is a useful test of the difference between editing your own summary and receiving a new bulletin.

![The simulated update served by Lambda labels the wording change in Hindi and keeps the same expiry.](images/how-to-build-a-cold-wave-alert-on-aws/aws-updated-hindi.jpg)

*The Hindi card marks the wording change and still shows 18 December at 8:30 am IST.*

Keep the district ID, timestamps and source URL outside the translations. Translate the labels and the short explanation. Ask the person checking the Hindi card to read back the district and the expiry before they compare the prose. If those details change between languages, fix the data binding before adding another language.

For an app that gets real revisions, keep the same district URL and compare source issue timestamps before replacing a record. A repeated copy of yesterday’s bulletin should leave a newer one in place. The `replay` parameter here pins a clock for the exercise. A link shared outside a replay would identify the district and language and let the server pick the current verified record.

## 4. Get the boundary right at 8:30 am

Set the clock to **18 December at 8:30 am IST**, the exact end of the window. The `>=` is the part to pay attention to.

```python
ends = datetime.fromisoformat(bulletin["endsAt"])
if clock >= ends:
    return ("expired", None)
```

A second before that boundary, the latest edition can still appear. At that boundary, the app takes the old wording off the card and points to current IMD warnings. There may be another warning by then. An expired card tells you about this issue only.

![The AWS-served Churu replay marks the warning expired at 8:30 am IST and links to current IMD district warnings.](images/how-to-build-a-cold-wave-alert-on-aws/aws-expired-warning.jpg)

*At the exact cutoff, the warning text gives way to a link to current district warnings.*

| Replay time, IST | What the reader should get |
| --- | --- |
| 14 December, 1:10 pm | **New warning** for Churu, with the issue time and expiry |
| 15 December, 1:10 pm | **Updated card**, with a simulated wording change and the same expiry |
| 18 December, 8:30 am | **Warning expired** and a link to current IMD district warnings |

Try a fourth request with an unknown district, such as `district=rj-jaipur`. The example returns a 404 because it has no verified Jaipur record. That case is easy to miss. A missing record is different from an IMD report of no warning.

## 5. Deploy with Terraform

From the same folder, package the handler and the bulletin. Terraform uploads that bundle directly to Lambda. Read the plan before applying it. For a fresh deployment, expect three resources to add in `ap-south-1`, the Mumbai region.

```bash
python3.12 build_package.py
terraform -chdir=infra init
terraform -chdir=infra plan -out=replay.tfplan
```

```bash
terraform -chdir=infra apply replay.tfplan
```

![Terraform terminal recording showing three resources planned and added in the demo AWS account.](images/how-to-build-a-cold-wave-alert-on-aws/terraform-apply-terminal.jpg)

*The apply creates the IAM role first, then the function that needs it, then the URL that points to the function.*

In the AWS Console, switch to **Asia Pacific (Mumbai)** and open **Lambda → Functions → your function → Configuration → General configuration**. Look for **128 MB** and a **5-second** timeout. Those are the `memory_size` and `timeout` values from `infra/main.tf`.

![AWS Lambda Console with winter-cold-wave-tf-20261217 open to General configuration, showing 128 MB and five seconds.](images/how-to-build-a-cold-wave-alert-on-aws/aws-console-lambda.jpg)

*General configuration shows the memory and timeout set in Terraform.*

Under **Configuration → Permissions**, read the execution role name. Open that role in IAM, then check **Trust relationships**. `lambda.amazonaws.com` can assume this role. The handler reads its own bundled file, so the role needs no attached permission policy for this demo.

![Lambda Console Permissions tab showing the execution role and its empty permissions list.](images/how-to-build-a-cold-wave-alert-on-aws/aws-console-execution-role.jpg)

*Use the role name in the Permissions tab to find the same role in IAM.*

![IAM Console Trust relationships tab showing the Lambda service principal and sts:AssumeRole.](images/how-to-build-a-cold-wave-alert-on-aws/aws-console-iam-trust.jpg)

*The trusted entity is Lambda. `sts:AssumeRole` is what lets the service use the role.*

## 6. Open the deployed app

In **Configuration → Function URL**, check the authentication type. `AWS_IAM` keeps this temporary endpoint behind signed requests. The function's execution role is the identity Lambda runs as. Your AWS CLI identity is the one that calls the URL, and it needs `lambda:InvokeFunctionUrl` and `lambda:InvokeFunction`. [AWS function URL authentication](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html)

![AWS Lambda Console Function URL tab showing AWS IAM authentication and buffered invocation mode.](images/how-to-build-a-cold-wave-alert-on-aws/aws-console-function-url.jpg)

*Auth type is the field to check before copying the URL. The preview process signs the request with your current AWS CLI session.*

```bash
replay_url="$(terraform -chdir=infra output -raw function_url)"
python3.12 aws_preview.py "$replay_url"
```

Open `http://127.0.0.1:8766/` and repeat the three replay states. Keep the browser handy for one quick comparison. In another terminal request `/alert` through the same preview and compare `endsAt` with **Valid until** on the card. That checks the deadline that Lambda actually returned.

```bash
curl -fsS 'http://127.0.0.1:8766/alert?district=rj-churu&lang=en&replay=new' |
  python3.12 -m json.tool --no-ensure-ascii
```

## 7. Tear down and check AWS

Take the app and AWS Console screenshots, then stop the preview with Ctrl+C. Keep the function and role names for the last check, and run `terraform destroy` from the same project. Review the plan before confirming the three deletions. [Terraform destroy reference](https://developer.hashicorp.com/terraform/cli/commands/destroy)

```bash
function_name="$(terraform -chdir=infra output -raw function_name)"
role_name="$(terraform -chdir=infra output -raw execution_role_name)"
terraform -chdir=infra destroy
terraform -chdir=infra state list
```

`state list` should print nothing. You can check the same names directly in AWS with three read-only commands. Replace the region if you deployed elsewhere.

```bash
aws lambda get-function --region ap-south-1 --function-name "$function_name"
aws lambda get-function-url-config --region ap-south-1 --function-name "$function_name"
aws iam get-role --role-name "$role_name"
```

![Terminal recording showing Terraform deleting the function URL, Lambda function and IAM role, followed by an empty state listing.](images/how-to-build-a-cold-wave-alert-on-aws/terraform-destroy-terminal.jpg)

*Terraform destroyed all three resources. AWS returned `ResourceNotFoundException` for the function and URL and `NoSuchEntity` for the role.*

## What to show in your Winter Hacks demo

Start with a district or group you know. Hand your phone to someone and ask them four things. Which district is this for? When does it end? What does IMD advise? Where would you check for the latest warning? If they have to open the PDF to answer the first two, move those fields up the page. In your submission video, show the same link when the warning is new and when someone opens it too late. That second screen is the part a forwarded screenshot can’t give you.

The event is online and free for eligible students at Indian universities. Build on your own or bring up to three teammates. [Check in for Winter Hacks](https://www.wemakedevs.org/aws/winter) and [verify your student status on AWS Builder Center](https://bit.ly/abc-verify).
