---
name: capability-boundaries
description: "Use when you build, change, slim or review a feature of an application. Says how to find the feature's capability boundary, state its contract, write its README, prove it with its own tests, compose it bottom up, slim it without regressing a feature, and tell when it's done."
---

# Capability boundaries

Build, change and slim every feature as a capability boundary: one box with one substantive responsibility, a contract at its interface, a README, and tests of its own that prove the contract. Boxes are pieces that each work on their own, so you can rely on each boundary doing what it promises without reading its inside. Callers rely on what a box promises and never on its inside, so whatever the promise doesn't need can be deleted.

Aim for a core that works properly and simply, with as few moving parts as possible, and features built on top of it. Box and slim the feature your task names, and report any other feature that needs the same work.

Decide what is reversible and in scope yourself, from the code and the product's recorded decisions. When a wrong guess would be costly to undo, ask one clear question.

## Find the box

1. Name the feature by what a person or an agent does with it: its commands or endpoints, or the operation another part of the system needs.
2. Read the imports of its files with the `module-graph-gravity` skill. Files that import each other, and that other code reaches through a few points, are one box. A file that many features import is a lower box. A file that two features reach into belongs to one of them.
3. Reshape the box that already owns the concern before you create another.
4. Put the box in one place. It is a package when it can be tested without the application's routes, authorization and startup. Otherwise it is one folder inside the application.

Draw a boundary by moving code to its owner and deleting what crossed the line, never by adding a layer. If the change needs a new registry, dependency-injection layer, pass-through service, wrapper or copied lifecycle code, the boundary is in the wrong place. A box earns its place only by hiding external-boundary complexity, enforcing an invariant, centralizing repeated policy, or removing substantial repeated branching.

## State the contract first

Write the contract before the inside: inputs, outputs, preconditions, invariants and failure modes. For a box, three things come with it:

- Every failure is a declared error: a typed error in a package's signatures, or a declared error code at an API boundary. An outbound failure that is not a declared error stays an error, never "missing" or an empty result.
- A feature's phases are one explicit status with its allowed transitions, written through one place that refuses any transition it doesn't list. Phases that only columns, flags and timers imply are implicit state machines, and a state that no code names can't be tested.
- The contract names the outbound calls the box makes.

A package's exports are its whole interface.

## Write the README

When you box a feature, give the box a README at its root. It says what the box owns, what it doesn't own and who does, each entrypoint with its preconditions, result and failures, the invariants the box keeps, the outbound systems it needs, and the command that runs its tests with what each test file proves. It states only what a test has exercised.

## Prove it with the box's own tests

Tests reach the box only through its interface, so you can rewrite or delete the inside without touching them. They prove four things:

1. Internal behavior: postconditions, invariants and state transitions.
2. The inbound contract: the caller's authority, and a declared error for each refusal.
3. The outbound contract, against real databases and emulators of the external systems, including a system that refuses or can't be reached.
4. Behavior while an operation is in progress: a second call, a cancel, a retry after a partial failure, two writers at once, access revoked midway.

Each test sets up its own world and runs alone, and each is seen to fail against a deliberate mutation of the rule it protects. The tests run without the rest of the application: an API feature's test builds the app from only the routes it needs. If a test must set up features the box doesn't own, fix the boundary, not the test. A test across two boxes belongs only where their composition is the contract.

## Compose bottom up

- Finish and prove the lowest box first. The box above relies on that proof, and doesn't test the lower box again or guard against it.
- Dependencies point one way. A package doesn't import an application, and a feature folder doesn't import route modules.
- Callers use only the interface. Nothing imports a file the box doesn't export, and nothing writes a table the box owns. When a caller needs more, or has to know the inside to use the box correctly, change the contract.

## Slim a box

Prefer agentic, flexible code over code that handles one specific case after another, and never regress a feature someone decided on. So slimming deletes machinery and keeps every feature:

1. List what a person or an agent can do with the box today, from its commands, its recorded decisions and its observable behavior. Start the list from what non-developers see.
2. Make the box's tests prove the list before you delete anything.
3. Delete what the list doesn't need: fallbacks, compatibility branches, second paths to the same result, retries of what a workflow engine already retries, wrappers, options that nothing sets, and tests of the inside.
4. Where code handles one specific case after another, an agent covers the goal and a wrong choice is reversible, delete the cases. Authority, money, secrets and anything that can't be undone stay in code.
5. If a removal would drop or narrow a listed feature, don't make it. Report it with what it would save.

Count frontend and backend apart, never added together; the backend is the main metric. Measure with the same script and the same roots before and after, so totals stay comparable, and report the box's own line count beside the total.

## Tell when it's done

- A maintainer who reads only the README and the interface can say what the box promises, and can diagnose a failure in it without reconstructing the whole application or its history.
- One command runs the box's own test files without the rest of the application, and every promise in the README has a test.
- No code outside reaches past the interface.
- Every listed feature still works. For what a person sees, you checked it in the running local app.
- Every part that remains has a job: you can name the listed feature or the invariant that breaks without it.

Verify before claiming. Check the real result of each line above, and if you couldn't check one, say so. Report what you changed, what you deleted, what the tests proved, and the backend and frontend counts before and after.
