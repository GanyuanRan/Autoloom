# Approvals and governance explained

English | [中文](approvals-and-governance.zh-CN.md)

Autoloom sometimes stops and waits for your decision. An orange dot beside a Session on the left means it is waiting for you.

| What you see | What it is asking | If you are unsure |
| --- | --- | --- |
| **Waiting for approval** | May I do one thing beyond the current permission? | Choose **Reject**, then ask why it is needed |
| **A question with options** | Which one do you want? | Pick the one marked **Recommended**, or write your own answer |
| **Governance change review** | Should the project's official goals and rules change? | Choose **Give feedback**, or go **Back to conversation** first |
| **Enable Full access?** | Should most limits be lifted? | Choose **Cancel** |

## Waiting for approval: allow this once?

![The approval dialog](../website/public/media/tutorials/en/approval.png)

This appears when it needs to go beyond the current permission, most often to change files outside the project. The dialog shows the reason and the exact command.

Two checks are enough:

1. **Why:** does the reason fit the task you gave it?
2. **Where:** are the folders in the command the ones you expect?

- If both fit, choose **Allow once**. It covers this one operation only, and you will be asked again next time.
- If not, or if you do not understand it, choose **Reject**. It learns that you did not agree, and you can ask "Why is this needed? Is there a way that stays inside the project folder?"

Take extra care when a command deletes or overwrites files, or touches a folder you do not recognize.

> "This one operation needs Full access permission" in the dialog means that this one operation runs without the file limits. It does not switch the whole Session to Full access.

## A question: which one do you want?

![A question with options](../website/public/media/tutorials/en/question.png)

Some choices are yours to make, so it offers options. You can:

- pick an option and choose **Submit**;
- write your own answer in **Type your answer** if none fits;
- choose **Skip this question** to leave it unanswered;
- click × at the top right to dismiss the questions.

**Recommended** marks its suggestion. You do not have to pick it.

## Governance change review: changing the project's official rules

![The governance change review dialog](../website/public/media/tutorials/en/governance-review.png)

A project baseline is a file that states what the project should achieve, what counts as success, and what is out of scope. Autoloom later uses it to judge whether a change drifts, so every baseline change needs your approval.

The identifiers and digests at the top let the system verify the content. You can skip them. Focus on the text below:

- Are the goals and success criteria what you want?
- Does the out-of-scope list include anything you do want?
- Does it contain anything you never agreed to?

Then choose:

- **Approve change:** writes it to the project and the task continues.
- **Give feedback:** say what to change. It revises the text and asks again.
- **Chat about it:** discuss first without deciding.
- **Back to conversation:** only closes the dialog. It does not count as an answer, and you can reopen it later.

**Autoloom works without a baseline.** You can skip it at first. When you want one, open **Project home** under the project on the left and choose **Create a baseline with the Agent**.

![The baseline explanation in Project home](../website/public/media/tutorials/en/project-home.png)

## Choose a permission

Change the current Session's permission at the bottom left of the message box:

![The permission menu](../website/public/media/tutorials/en/permission-menu.png)

| Permission | What it can do | When to use it |
| --- | --- | --- |
| **Read Only** | Read files; ask before changing any | Learning about a project, reviewing code |
| **Workspace Write** (default) | Change files in this project; ask before changing files elsewhere | Everyday work |
| **Full access** | Change files on your computer without asking each time | Only when you fully trust the task and have a backup |

If there are too many dialogs, do not switch to Full access right away. Keeping the task inside the project folder usually reduces them. For the exact rules, see [Permissions and sandbox](permissions-and-sandbox.md).

## What "governance" means

In short, Autoloom checks whether a change is needed before making it and keeps a record afterwards, so you can look back. Most checks run on their own and need nothing from you.

**Governance record** in the conversation means that a step was recorded. There are three tabs above the conversation:

- **Chat:** all you need day to day.
- **Trajectory:** what it read, what it ran, and what came back, in order.
- **Governance:** which checks were made and whether the task result was recorded.

![The Governance tab](../website/public/media/tutorials/en/governance-tab.png)

**"Recorded" does not mean "verified correct".** It only means that the process can be traced. You still need to check the result, as shown in [Your first task in 10 minutes](first-task.md#step-5-check-the-result).
