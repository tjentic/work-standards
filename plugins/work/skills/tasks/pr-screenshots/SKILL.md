---
name: pr-screenshots
description: Use when a pull request changes the user interface, to capture real screenshots of the running app, clear fresh-checkout setup gaps without touching shared state, and make the images show inline in the pull request.
---

# Screenshots on a UI pull request

Produce the visual evidence a reviewer needs for a pull request that changes the user interface. `dev:pull-requests` says the description carries screenshots; this task covers how to capture them.

1. **Capture the real thing.** Log in with real credentials against a running instance, not a mock or an isolated component render, and open each route and state the pull request changed. Show the change rendering: the populated state when data exists, otherwise the empty state labelled as empty. Use the project's own run skill when it has one. Why: a mock proves the component, not the screen the user gets. Source: [TJ Agents `work:pr-screenshots`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/pr-screenshots/SKILL.md).
2. **Treat setup gaps as setup, not as feature bugs.** A fresh checkout often lacks what CI and long-lived environments have: environment-scoped configuration that exists for tests but not for plain local runs, such as redirect addresses or allowed origins; machine-level secrets that live outside the checkout; and named local resources, such as a database volume, a fixed port or a lock file, that collide between concurrent checkouts. Fix the gap rather than fake the screenshot, and record a repeatable gap as debt. Why: a faked screenshot hides a real setup problem. Source: [TJ Agents `work:pr-screenshots`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/pr-screenshots/SKILL.md).
3. **Leave other checkouts alone.** Never reset another checkout's shared state to unblock your own run. Give your run an isolated copy. Why: another session may be using that state. Source: [TJ Agents `work:pr-screenshots`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/pr-screenshots/SKILL.md).
4. **Attach, don't link.** Each image must show inline in the pull request. If the reviewer has to open a link to see the picture, it is linked, not attached. Why: a link out is a step reviewers skip. Source: [TJ Agents `work:pr-screenshots`](https://github.com/tj-agents/work/blob/4a05cc53dd081d25c48f3e787b899f2979da65c4/.agents/work/utility/pr-screenshots/SKILL.md).

```text
Pull request 214 changes /orders (list and empty state).
Capture: orders-list.png after logging in with data; orders-empty.png with an empty account, labelled empty.
Setup gap: the local run lacks the login redirect address. Add it to the local configuration; do not fake the shot.
```

## Check

Check that each changed route and state has a real screenshot from a logged-in running app, and that the images show inline.
