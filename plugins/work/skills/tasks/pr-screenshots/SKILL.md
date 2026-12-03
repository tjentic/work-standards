---
name: pr-screenshots
description: Use when a pull request changes the user interface, to capture real screenshots of the running app, clear fresh-checkout setup gaps without touching shared state.
---

# Screenshots on a UI pull request

Capture the visual evidence a reviewer needs for a pull request that changes the user interface. `dev:pull-requests` says the description carries screenshots; attaching the images is TJentic's tool.

1. **Capture the real thing.** Log in with real credentials against a running instance and open each route and state the pull request changed. Show the populated state when data exists, otherwise the empty state labelled as empty. Use the project's own run skill when it has one.
2. **Fix setup gaps.** A fresh checkout often lacks what CI and long-lived environments have: environment-scoped configuration such as redirect addresses or allowed origins, machine-level secrets outside the checkout, and named local resources such as a database volume, fixed port or lock file that collide between checkouts. Fix the gap, and record a repeatable one as debt.
3. **Isolate your run.** Give your run an isolated copy of any shared state.

```text
Pull request 214 changes /orders (list and empty state).
Capture: orders-list.png after logging in with data; orders-empty.png with an empty account, labelled empty.
Setup gap: the local run lacks the login redirect address. Add it to the local configuration and capture the shot from the running app.
```

## Check

Check that each changed route and state has a real screenshot from a logged-in running app.
