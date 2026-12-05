---
name: pr-screenshots
description: Use when a pull request changes the user interface, to capture real screenshots of the running app, clear fresh-checkout setup gaps without touching shared state.
---

# Screenshots on a UI pull request

Capture the screenshots `dev:pull-requests` asks for on a user interface change. Where the harness provides a tool that attaches them, use it; otherwise give the user the screenshot files with a caption for each, and say they are not yet attached.

1. **Capture the real thing.** Log in with real credentials to a running instance, with the project's run skill when it has one, and capture each changed route and state: populated when data exists, otherwise empty and labelled so.
2. **Fix setup gaps** a fresh checkout has and CI and long-lived environments don't: environment-scoped configuration such as redirect addresses or allowed origins, machine-level secrets outside the checkout, and local resources that collide between checkouts, such as a database volume, fixed port or lock file. Record a repeatable gap as debt.
3. **Isolate your run** with its own copy of any shared state.

## Check

Check that each changed route and state has a real screenshot from a logged-in running app.
