# Hattrick

***PILOT***

**Understand what can break before you merge.**

Ask a question or request a review in a GitHub pull request. Hattrick researches the code and replies with:

- Prioritized findings linked to relevant code.
- Perfectly simplified code review breakdown with a detailed report you can open when needed
- Help correct code from Codex, Claude, or another coding agent when it gets stuck on a problem.
- Why each issue matters, with supporting examples to help you grow your skills.
- Supporting sources you can inspect to understand the recommendation.

[See a real PR review](https://www.hattrickai.io/examples#github-review-examples) · [Install Hattrick](https://www.hattrickai.io/action/account)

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

1. Open your [account page](https://www.hattrickai.io/action/account), sign in, and install the Hattrick GitHub App on your chosen repositories.
2. Leave a PR comment with a question:

```text
/hattrick Could this change lose a queued job during shutdown?
```

Or request a review:

```text
/hattrick review
```

You can also comment on selected changed lines. Hattrick reads the PR code and replies in GitHub. No source-code copy-paste or workflow setup is needed.

## Credits

Credits cost **$1 each**, with a **three-credit minimum purchase**. Usage depends on the research required; a review can use multiple credits. **Purchased credits never expire.**

Choose your response language in your account settings, or add `[language: Español]` after `/hattrick` in your comment.

**SOURCE TRANSLATION COMING SOON**

Need help? [magic@hattrickai.io](mailto:magic@hattrickai.io)

[Website](https://www.hattrickai.io/) · [Privacy](https://www.hattrickai.io/privacy) · [Terms](https://www.hattrickai.io/terms)

The public integration is [MIT licensed](LICENSE). The hosted research service is proprietary.
