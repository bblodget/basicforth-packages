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

## Using it

From a BasicForth prompt, in BasicForth v0.20.0 or newer:

    require pkg.fs
    add-source brandon https://github.com/bblodget/basicforth-packages
    packages
    pkg-install greeting

`add-source` asks before it trusts this list. `pkg-install` clones the package
at the commit pinned here, checks the clone is at that commit, and shows what
it will link before it links anything. `help add-source` in BasicForth has the
details, and `remove-source brandon` takes this list off again.

## Status

Early. Two packages, both written as worked examples rather than because anyone
needed them.

## Licence

GNU General Public License, version 2 only ([LICENSE](LICENSE)), the same as
BasicForth. Each package carries its own licence in its own repository.
