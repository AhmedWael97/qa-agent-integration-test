# QA Agent integration test

This repository exists to prove the QA Agent CI integration end to end:
a push or pull request starts a QA Agent batch, waits for the result, saves
JUnit + a Markdown summary, and comments the summary on the pull request.

Workflow: `.github/workflows/qa-agent.yml`
