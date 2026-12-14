# Decision: Named layers, the dependency rule and flat layers

**Status:** Proposed  
**Version:** 0.1.0  
**Created:** 2026-12-12  
**Last Updated:** 2026-12-12  
**Owner:** Rand Lee  
**Decision Date:** Not yet decided  
**Derived from:** Hexide ADR-HEX-0002 version 0.1.0 (`docs/adrs/ADR-HEX-0002.md` at commit 23d8b21), ported 12 Dec 2026  

---

## ADR-HXN-0002: Named layers, the dependency rule and flat layers

**Status:** Proposed  

### Related Documents

**Architecture Decisions:**

- ADR-HXN-0001

### Context

A Rust workspace was planned with a dependency table in which components of one layer depended on each other: a logging component depended on a configuration component and on a storage component in the same layer. The table had been approved, so reviewers accepted those edges. The sprint graph, one sprint per component, then came out as a chain, and work that could have run side by side was planned in series. One of the edges had no symbol behind it at all, and another existed only for a later change. A .NET solution of many assemblies is exposed to the same failure.

**Problem Statement:**

Dependencies between assemblies of the same layer couple assemblies that should be replaceable and serialize work that should be parallel, and an approved table hides them.

### Decision

1. A project names its layers and places each assembly in exactly one layer. The unit of a layer is the assembly (project).
2. An assembly depends only on assemblies in lower layers.
3. An assembly does not depend on another assembly in its own layer.
4. When an assembly needs a capability that an assembly in its own layer provides, the capability is a port in a lower layer. The providing assembly implements the port. The composition root injects it.
5. Each edge in a project's dependency table names a symbol the depending assembly uses today.
6. An edge with no such symbol is removed from the table and from the project file (the `ProjectReference` or `PackageReference`) *(proposed)*.
7. A tool checks the dependency table on every change. Prose does not enforce it. This tool is not yet built: the boundary check is tracked in [hexnet issue 1](https://github.com/randlee/hexnet/issues/1).
8. Behaviour shared by assemblies of one layer moves to a lower layer. A difference between them stays in the higher layer.
9. A plan reports the width and the critical path of its sprint graph. A width of one across a layer of several assemblies is reported as a finding.

**Key Principles:**

- A layer is flat: its assemblies are peers with no edges among them.
- An edge exists because code uses it now, not because code may use it later.

### Rationale

Flat layers make every assembly of a layer replaceable without touching its peers, which is the purpose of ports and adapters. They also make the sprint graph wide: assemblies of one layer can be built at the same time. Requiring a symbol per edge keeps anticipated dependencies out of the build, where they cost compile time and block parallel work for no present benefit. A mechanical check is needed because an approved table was read as permission and nobody re-examined its edges.

### Consequences

**Positive:**

- Assemblies of one layer are developed and reviewed in parallel.
- A peer assembly is replaced or removed without changes to its siblings.
- The dependency graph can be read from the sprint graph, and a chain in it is visible at a glance.

**Negative:**

- A contract between two peers needs a port and its types in a lower layer, which can add a layer of contracts.
- The composition root carries the wiring that sibling dependencies used to hide.
- Until the boundary check exists ([issue 1](https://github.com/randlee/hexnet/issues/1)), decision 7 is not met and the table is enforced by review only.

### Alternatives Considered

#### Alternative 1: Allow listed sibling edges

**Description:**

Permit dependencies inside a layer when each one is listed in the dependency table and checked by a tool.

**Pros:**

- No extra ports; the table stays short.

**Cons:**

- The layer stops being a set of peers, sprints serialize along the listed edges, and each listed edge is accepted because it is listed.

**Why Rejected:**

This was the state that produced the serial plan and the unused edges.

#### Alternative 2: One assembly per layer

**Description:**

Merge the assemblies of a layer so there are no siblings.

**Pros:**

- No sibling edges are possible.

**Cons:**

- Every consumer links every technology in the layer, and the assembly cannot be built by more than one sprint at a time.

**Why Rejected:**

Each assembly links only what it uses, and parallel work is a goal.

### Implementation

A project states its layer table and its dependency table in its own record and references this record by id and version. Its boundary check fails the build on an edge that is not in the table and on an edge between assemblies of one layer. The boundary check is not yet built ([hexnet issue 1](https://github.com/randlee/hexnet/issues/1)); a hexnet analyzer is planned for it.
