# Hattrick

<a href="https://www.hattrickai.io/"><img src="https://www.hattrickai.io/magic-hat.png" alt="Hattrick hat logo" width="160"></a>

***PILOT***

**Understand what can break before you merge.**

Ask a question or request a review in a GitHub pull request. Hattrick researches the code and replies with:

- Prioritized findings linked to relevant code.
- Perfectly simplified code review breakdown with a detailed report you can open when needed
- Help correct code from Codex, Claude, or another coding agent when it gets stuck on a problem.
- Why each issue matters, with supporting examples to help you grow your skills.
- Supporting sources you can inspect to understand the recommendation.

[Install Hattrick on GitHub](https://github.com/apps/hattrick-action/installations/new) · [See a real PR review](https://www.hattrickai.io/examples#github-review-examples)

## PR example

A webhook-worker review identified bypassed retry schedules and an expired worker completing a reclaimed job.

<details>
<summary>See the question and Hattrick's reply in GitHub</summary>

**The question**

![A GitHub PR comment asking Hattrick to review webhook retries and concurrent workers.](https://www.hattrickai.io/examples/github-review/review-question.png)

**Hattrick's reply**

![Hattrick's GitHub reply with prioritized findings, code-line references, and a retry-scheduling fix.](https://www.hattrickai.io/examples/github-review/review-findings.png)

[See the code examples and supporting sources](https://www.hattrickai.io/examples#github-review-examples).

</details>

## Get started

1. [Install Hattrick on GitHub](https://github.com/apps/hattrick-action/installations/new) and select the repositories you want reviewed.
2. GitHub sends you back to Hattrick. Sign in on that page, then choose **Connect GitHub installation**. Your selected repositories will appear under **Repositories** in your account.
3. Open a pull request in one of those repositories and leave a comment with your question.

```text
/hattrick Could this change lose a queued job during shutdown?
```

Or request a review of the changes.

```text
/hattrick review
```

You can also comment on selected changed lines. Hattrick reads the PR code and replies in GitHub. No source-code copy-paste or workflow setup is needed.

## Credits

The free trial gives you **4 credits a day for 7 days**. Unused trial credits do not roll over.

Each completed review costs **at least 1 credit**. Larger reviews can use more. Purchased credits cost **$1 each**, with a **$3 minimum purchase**, and never expire.

Choose your response language in your account settings, or add `[language: Español]` after `/hattrick` in your comment.

**SOURCE TRANSLATION COMING SOON**

Need help? [magic@hattrickai.io](mailto:magic@hattrickai.io)

[Website](https://www.hattrickai.io/) · [Privacy](https://www.hattrickai.io/privacy) · [Terms](https://www.hattrickai.io/terms)

The public integration is [MIT licensed](LICENSE). The hosted research service is proprietary.
