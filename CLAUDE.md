# CLAUDE.md — zindello-cluster/zmeventnotificationNg

## Our fork (zindello-cluster)

This repository is zindello-cluster's fork of
[ZoneMinder/zmeventnotificationNg](https://github.com/ZoneMinder/zmeventnotificationNg)
(GPL-2.0-or-later). It's kept only while a change we need isn't upstream: the alert rules, so a
push goes to a phone only when its user has that camera, and a type found in the event, switched
on. It's in cluster-docs' `spec/layout.md` (the `zmeventnotificationNg` row; O431, K89), and
[`ALERT-RULES.md`](ALERT-RULES.md) describes our commits, our build, how a new upstream release
comes in, and how the fork is retired.

- **Our work goes on `alert-rules`,** the default branch: an upstream release, plus our commits
  and our build. `master` is upstream's and is only ever synced from upstream.
- **In our own style, under cluster-docs' spec and rules.** Read
  [`zindello-cluster/cluster-docs`](https://github.com/zindello-cluster/cluster-docs) before doing
  anything here: its `CLAUDE.md`, the spec (`spec/design.md`), the binding layout
  (`spec/layout.md`), the rules (`spec/rules.md`) and their exceptions (`spec/exceptions.md`). An
  agent prepares a pull request into `alert-rules`; merging is the owner's, apart from the merges
  they name for a session. Commits and pull requests follow cluster-docs' style, not upstream's
  workflow below.
- **Nothing goes upstream.** Nothing of this fork is merged back into
  ZoneMinder/zmeventnotificationNg or offered to it: no pull request or issue there is proposed,
  prepared or filed (cluster-docs O720).

Upstream's guide, `AGENTS.md`, follows unchanged. On this branch `CLAUDE.md` is this file, which
includes it, rather than upstream's one line pointing at it.

---

@AGENTS.md
