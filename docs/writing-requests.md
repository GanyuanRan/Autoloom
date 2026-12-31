# How to ask

English | [中文](writing-requests.zh-CN.md)

There is no special syntax to learn. Explain the work the way you would to a colleague.

## Say three things

1. **What happens now and what you want instead.** For example, "Clicking Save does nothing. It should say Saved."
2. **What must not change.** For example, "Do not change the database structure." Skip this if there is nothing.
3. **How to tell it is done.** For example, "Run the tests and tell me the result."

Compare:

| Too vague | Better |
| --- | --- |
| Login is broken, fix it. | With a wrong password the page keeps loading. It should say "Wrong password". Find the cause, fix it, and run the login tests. |
| Make the home page better. | The home page takes about 5 seconds to open. Find out what is slow and tell me the cause and your suggestion. Do not change anything yet. |
| Add an export feature. | Add an Export button to the order list that saves the current filtered results as CSV, with the same columns as the page. |

It is fine if you do not know which file to change or which technology to use. Describe the result you want.

## Examples you can copy

Replace the parts in [brackets] with your own.

### Understand a project

```text
Give me a tour of this project: what it does, the main files, and how to run it. Read only, no changes.
```

```text
How does [login] work? Start from the user clicking the button, explain it in order, and point to the files. Read only, no changes.
```

### Fix a problem

```text
[Nothing happens after I click Save]. It should [say Saved].
To reproduce: [open Settings, change the nickname, click Save].
Find the cause before fixing it, add a test that stops it from coming back, run the tests, and tell me the result.
```

If there is an error message, paste the original text. It helps more than a description. Remove passwords and keys first.

### Add a feature

```text
Add [filtering by date] to [the order list].
Requirements: [users can pick a start and end date; show everything when none is chosen].
Keep the existing style and conventions and add no new dependencies. Run the checks when you finish and tell me how to try it.
```

### See a plan first

For a larger change, or when you have not decided yet:

```text
I want [users to be able to log in with a phone number]. Do not change any code yet.
Look at the current implementation and give me a plan: what would change, what the risks are, and what you recommend. Start only after I confirm.
```

### Review code

```text
Review my recent changes. Report only problems that would really break something, most serious first, and say when each one happens. Do not change anything yet.
```

### Write documentation

```text
Update the README from the current code: how to install it, how to run it, and common problems. Only write what you confirmed in the code, and list anything you are unsure about as questions for me.
```

## Habits that help

- **One thing at a time.** Finish one task, then start a new Session for the next.
- **Let it ask.** Add "Ask me first if anything is unclear."
- **Correct it early.** Say "This is wrong, it should be ..." There is no need to start over.
- **Use pictures.** For interface problems, drag a screenshot into the message box. The model you chose must support images.
- **Ask what is missing.** For example, "Tell me plainly what you did not verify."

## What to avoid

- Do not put passwords, API keys, or customers' private data in the conversation. It is sent to the model provider you chose.
- Do not ask for wide changes in a project that has no backup.

Next: [Approvals and governance explained](approvals-and-governance.md).
