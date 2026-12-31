# Your first task in 10 minutes

English | [中文](first-task.zh-CN.md)

This tutorial walks through one complete task: connect a model, choose a project, let the Agent get to know it, fix something small, and check the result. The screenshots use a sample to-do list project called `todo-demo`. Use your own project if you prefer.

Before you start, you need:

- Autoloom [installed](getting-started.md).
- An API key for a model, or an account with a supported model subscription. The client is free; the provider charges for model usage.
- A project that is **backed up or under Git**.

**Get started in three steps** below the message box on the home page shows where you are. It matches the first three steps here. Choose **Skip** if you do not need it. To find the tutorials again later, choose **Help** next to **Settings** at the bottom left.

## Step 1: Connect a model

This window appears the first time you open Autoloom. If you have a DeepSeek API key, paste it, choose **Save and continue**, pick a default model, and choose **Save and start**.

![API key window on first launch](../website/public/media/tutorials/en/connect-model.png)

**No API key?** Sign up on your model provider's website and create one. For DeepSeek, use the [DeepSeek platform](https://platform.deepseek.com/api_keys). Treat an API key like a password: do not share it or put it in a conversation.

To use another model, choose **Configure later**, then open **Settings → AI services** at the bottom left:

- **With an API key:** choose **Add provider**, select your provider, enter the key, and save.
- **With a subscription:** scroll down to **Model subscriptions** and sign in to your account.

![The AI services page in Settings](../website/public/media/tutorials/en/ai-services.png)

Finally, check that **Default model** at the top of the page is set. You cannot start a task without one.

## Step 2: Choose a project

Back on the home page, click **Choose workspace** above the message box, choose **Local folder…**, and select your project folder. A workspace is simply the folder Autoloom works in.

The message box becomes available and the project appears on the left:

![Home page after choosing a project](../website/public/media/tutorials/en/ready.png)

**Workspace Write** at the bottom left of the message box is the current permission. Autoloom can change files in this project and asks before changing files anywhere else. Keep the default for now.

## Step 3: Let it get to know the project

Make the first task read-only. Click the **Tour this project** example below the message box. It fills in the text below; check it and press Enter to send. You can also paste it yourself:

```text
Give me a tour of this project: what it does, the main files, and how to run it. Read only, no changes.
```

![The message box after clicking an example](../website/public/media/tutorials/en/example-filled.png)

It reads files first, then explains. Each `Read` row shows a file it opened. Click a row to expand it:

![The first answer](../website/public/media/tutorials/en/first-answer.png)

Check the answer against what you know about the project. If something is wrong, just say so.

## Step 4: Fix something small

Choose **New Session** at the top left and ask for one small, specific change. Pick something you can judge yourself, such as:

```text
With an empty list the completion rate shows NaN%. It should show 0%. Fix it, add a test, run the tests, and tell me the result.
```

This says three things: what is wrong now, what should happen instead, and how to confirm the fix. For more examples, see [How to ask](writing-requests.md).

If **Waiting for approval** or a question appears at the bottom while it works, it needs a decision from you. [Approvals and governance explained](approvals-and-governance.md) covers how to choose.

## Step 5: Check the result

When the task is done, it explains the cause, the change, and how it checked the fix:

![The explanation after the task](../website/public/media/tutorials/en/result.png)

Do not rely on the explanation alone. Take a minute to confirm three things:

1. **Which files changed.** Click an `Edit` row in the conversation to see the exact change. Green lines were added, red lines were removed.
2. **The checks really ran.** Click a `Pwsh` row to see the command's real output and confirm that the tests passed.
3. **It works for you.** Repeat the original steps and see whether the problem is gone.

![An expanded Edit row](../website/public/media/tutorials/en/edit-detail.png)

If the project uses Git, you can also choose **Expand right sidebar** at the top right and open the **Changes** tab to see every change together. The list updates when a task ends, when you open the tab again, and when you switch back to the Autoloom window. It is empty when the changes were already committed automatically.

## If you are not happy with it

- **The result is wrong:** say what is wrong in the same Session and it will keep working on it.
- **It is heading the wrong way:** click the stop button at the right of the message box, then explain again.
- **You want to undo it:** say "Undo the changes from this task and keep everything else", or restore the files with Git.

Done? Continue with [How to ask](writing-requests.md).
