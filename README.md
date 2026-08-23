# basicforth-packages

A package source for [BasicForth](https://github.com/bblodget/BasicForth) — a
manifest of packages, each living in its own repo. Nothing is stored here but
the list.

`packages` is that list: one `Key: value` stanza per package, read as data and
never executed. Deciding whether to install something must not run its code.

## Two things to know

**Every entry is pinned to a full commit SHA.** That is the one guarantee this
model actually enforces. A curator reads a specific tree and records the commit
that names it; git verifies the commit on checkout, so the tree you get is the
tree that was read. A tag would not do — the package author can move it.

**Adding a source is a decision to trust it.** Packages listed here run with
your permissions, and this list can change after you have added it. Moving to a
newer commit is a deliberate act, never something that happens to you.

## Status

Early. Two packages, both written as worked examples rather than because anyone
needed them. The tool that reads this file does not exist yet — see
`docs/Package_Install.md` in the BasicForth repo for the design.
