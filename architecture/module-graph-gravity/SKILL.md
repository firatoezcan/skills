---
name: module-graph-gravity
description: "Use with capability-boundaries when you decide where code belongs: splitting code into packages or feature folders, finding a feature's box, reviewing a change that adds imports across areas, or hunting concerns that leak out of their owner. Reads the import graph to find code that belongs together (gravity), the seams that connect it, and the edges that leak."
---

# Module graph gravity

Code that belongs together pulls on itself: its files import each other far more than anything outside imports them. Read the module graph to find those clusters, the few seams where the rest of the system reaches them, and the concerns that leak out of their owner. Then put each cluster in one place and fix the leaks.

This skill finds where the lines are. `capability-boundaries` says what a box on one side of a line must promise and prove. Use them together: gravity draws the box, capability boundaries make it hold.

## Read the graph

1. Produce the import graph from the code, not from memory. Use the language's own tooling or a maintained graph tool (for TypeScript, for example dependency-cruiser or madge; or list each file's import statements with a grammar-aware parser). Never parse imports with a hand-written regex.
2. Group the graph by the directory or package each file lives in today, and also look at it ungrouped. The current folders are a hypothesis, not the answer.
3. For each file, note what it imports and what imports it. For each group, count the edges inside it and the edges that cross its edge.

## Find the gravity

- **A cluster** is a set of files with many edges among themselves and few edges to the outside. It is one feature or one lower layer. Name it by what a person or another part of the system does with it.
- **A seam** is one of the few points where outside code enters a cluster. Good clusters are reached through a small number of seams: an entry module, a route, a command handler. Those seams become the box's interface.
- **A lower layer** is a file or group that many clusters import and that imports none of them. It goes below the clusters, as a shared package or core module.
- **A cross-cutting concern** is something every feature legitimately uses (a data layer, a logger, the router). It lives in one place below the features and features import it; it never imports a feature.

## Find the leaks

- **Reaching in:** code outside a cluster imports a file that isn't one of its seams. Either that file is really a seam (make it part of the interface) or the caller needs a contract the cluster doesn't offer yet (add it, then route the caller through it).
- **Split ownership:** two clusters both reach deep into the same file. It belongs to one of them; move it there and give the other a seam.
- **Upward edges:** a lower layer imports a feature, or a feature imports the application's routes or startup. Dependencies must point one way, down.
- **Cycles:** two groups import each other. Find the concern that sits on both sides and move it to its one owner, or below both.
- **Shared tables or state:** outside code writes data a cluster owns. Writes go through the owner's interface.

## Act on it

1. Move code to the cluster it gravitates to and delete what crossed the line. Don't add a layer, registry, wrapper or pass-through to hide a bad edge.
2. Put each cluster in one place: a package when it can be built and tested without the application around it, otherwise one feature folder. Frontend code follows the same rule: feature folders separated by gravity, connected through the routes, with cross-cutting concerns below them.
3. Make the seams the interface and state their contract (see `capability-boundaries`).
4. Lock the direction in once it is clean: an import-cycle rule and a dependency-direction rule in the linter or a graph tool's check, so the graph can't drift back.
5. Re-read the graph after the change. Report the edges that crossed each boundary before and after, the cycles removed, and any leak you found but left, with its reason.

Do the whole list the graph shows, not only the easiest part. A half-split leaves both the old and the new shape to maintain.
