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

From a shell, with BasicForth v0.22.0 or newer installed:

    chip add-source brandon https://github.com/bblodget/basicforth-packages
    chip packages
    chip install greeting

`chip add-source` asks before it trusts this list. `chip install` clones the
package at the commit pinned here, checks the clone is at that commit, and
shows what it will link before it links anything. `chip remove-source brandon`
takes this list off again, and `chip help` lists every command.

When a pin here moves, nothing installed moves with it. `chip refresh` fetches
this list again, `chip upgrade greeting` moves the installed package to the
commit now pinned, and `chip rollback greeting` goes back to the one before.

The same words work from a BasicForth prompt:

    require pkg.fs
    add-source brandon https://github.com/bblodget/basicforth-packages
    packages
    pkg-install greeting
    refresh
    upgrade greeting

There, `help add-source` has the details. Sources arrived in v0.20.0, and
`refresh`, `upgrade` and `rollback` in v0.21.0.

## Status

Early. Two packages, both written as worked examples rather than because anyone
needed them.

## Licence

GNU General Public License, version 2 only ([LICENSE](LICENSE)), the same as
BasicForth. Each package carries its own licence in its own repository.
