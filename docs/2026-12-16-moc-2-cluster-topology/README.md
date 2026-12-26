---
title: MOC 2.0 cluster topology
---

## Current state

What runs today, by site and environment.

![Current cluster topology](current.svg)

Feedback from further colleagues is still open.
Corrections are welcome as a comment on the pull request or as an issue.

## Planned state

Coming.
Decisions that change the target state get their own ADR, linked from here.

![Planned cluster topology](planned.svg)

## How the diagrams are made

The `.d2` files are the source, the SVGs are rendered with
[D2](https://d2lang.com) and its TALA layout engine.
The shared styles live in `_shared/classes.d2`.
To render all diagrams in this folder:

```sh
make
```

`current.d2` is checked against the clusters with read-only `oc` queries.
Corrections are welcome as a pull request or as a comment.

## See also

- [MOC 2.0 glossary](../2026-12-04-moc-2-glossary/)
