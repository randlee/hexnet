# Cross-repo responsibilities

Status: Proposed. Ported from Hexide `docs/guidelines/cross-repo.md` at commit 23d8b21 on 12 Dec 2026.

Hexnet is hexagonal architecture (ports and adapters) with onion-style layering, plus four rules: flat layers, data over code, errors as values, one source of truth. It is the .NET sister of [Hexide](https://github.com/randlee/hexide).

The defaults (see the [README](../../README.md)) govern assemblies within one repository. This guideline applies the same rules where the boundary is a repository: the dependency rule, one source of truth, and a small public surface.

## 1. Every fact lives in one repository

A shared fact is a type, an error id, a constant, a table definition, a guideline, a skill or an agent. It has one owning repository, and every other repository uses it at a version: as a NuGet package dependency, through an installed copy that records its source and sha256, or by reference.
- A copy carries its source and version, and is never edited in place. A change goes to the owner, and the consumers upgrade.
- When a repository uses a document owned by another, the document lands at the same path in the consumer. The packager pulls it from the owner when the package is built, so installing needs no access to the owner.

## 2. Dependencies between repositories point one way

- A shared repository never knows its consumers. A consumer registers itself when it is installed, and the shared code discovers it. Example from Hexide: `atm-bd install <plug-in>` finds the plug-ins that registered; atm-bd names none of them.
- No cycles between repositories. If two repositories each need the other, the shared piece moves below both.
- Code is never copied from another repository without an architecture review first.

## 3. Mechanism and policy are split

- A shared assembly supplies the vocabulary: types, error ids, the fix lookup, and readers of data. Each consumer decides the policy: when to refuse, and in what order.
- A shared record states what the vocabulary means. It doesn't require every consumer to apply a policy; that MUST belongs in the consumer's own records.
- Before you add a shared mechanism, check that more than one consumer needs it (default 17, see the [README](../../README.md)). If only one does, it stays inside that consumer.

## 4. Changes that cross a repository

1. **The owning repository makes the change.** A consumer that needs one opens a PR to the owner, or asks the owner's lead. The owner's merge rules apply.
2. **Names** (assembly, executable, package, namespace, error id, CLI flag, config key, user-visible path) go to the owner with what the change breaks and whether the NuGet package id is free. A name you'd like and a name you can't have are separate questions.
3. **Releases:** one version bump per release, not one per PR. Changes landing together share one entry.
4. **Upgrades:** the consumer moves to a new package version in its own PR. One package upgrade upgrades the plug-ins registered under it.
5. **Code facts** are read from the integration trunk, never from an older branch.

## 5. Records across repositories

- A record exists for a public contract that someone outside the repository relies on. Internal code needs no record to justify it.
- A requirement that cites another repository's record cites it by id and version; it doesn't restate it.
- A record is written to pass from the start, by the record-authoring agent working to the same guidelines the judge uses. A failing record is fixed once, by the author, or dropped. It doesn't block code.

## 6. Who decides

| Question | Who decides |
|---|---|
| Inside one assembly, settled by the owner's words, a locked anchor, a merged record or an earlier ruling | The lead, who reports it |
| A public item used across assemblies or repositories; a conflict between records; a change to a locked anchor or a merged MUST; a question no source answers | The architect, who reports it to the owner |
| A name; scope; anything that can't be undone | The owner |

## 7. Pitfalls already seen

These were seen in Hexide's repositories and apply here unchanged.

- A guard was added for something the dependency already prevents: a parent-chain cycle check, when the issue tracker refuses cycle edges on write.
- A size limit was met by moving code into a shared assembly. The counted file stayed small and the code grew to about 500 lines. (The budget rules are in [code-growth.md](code-growth.md).)
- Code was renamed to a name already held on a package registry, without checking.
- A draft design was sent to the teams before the owner approved it, and became work.
- Code facts were cited from a branch that wasn't the trunk.
