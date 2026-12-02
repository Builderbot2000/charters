# Toward better organization

This record covers a working session on December 2, 2026. The session started
from a question about how the project itself is built: by filling the voids
of a fixed mold, or by inducting from a base case. It ended with a plan to
store the project as a typed graph of its primitives, derivations, and
references, with a threshold that decides which work AI can do on its own and
which work needs the author's verification.

## Positions

The session reached the following positions. The author proposed the tree
structure and the porous threshold, and accepted the rest as a plan by asking
for this record:

- **Anchors over a mold.** The project is built by setting anchor points and
  deriving outward from them, not by filling the slots of a predefined mold.
  A void is read as a sign of a missing anchor, not as a slot to fill.
- **The Framework applies to its own construction.** Anchors work as a
  parent's enforced constraints, and each working session works as a
  constituent that finds its best response within them. A mold works as a
  parent that sets its constituents' configuration directly, which needs
  information that nobody has yet.
- **The recursion stops at commitments.** The project doesn't construct an
  epistemology or an ontology. The parts of them that matter go into a short
  list of stated commitments. A higher layer opens only when a disagreement
  can't be settled without it.
- **Grounding is outward, not upward.** No layer can validate itself.
  Worked instances, compared with how existing institutions handle the same
  case, are the only source of meaning beyond internal consistency.
- **The structure is a tree of increasing granularity, with cross-links.**
  The root is the intent and the leaves are worked instances. Links across
  branches are allowed, and a conflict between two nodes goes to their lowest
  common ancestor.
- **The threshold is porous.** Noise belongs to individual nodes, not to
  levels. The threshold is a jagged cut through the tree that moves as anchors
  settle the nodes below them.
- **The project's artifact is a typed property graph.** It has three layers
  over one set of nodes, and it's stored as plain text in the repository.

## Kinds of node

The tree sorts content by the question each node answers and by who has
authority to change it. Depth is granularity:

| Kind | Question it answers | Examples | How often it changes |
|---|---|---|---|
| Intent | Why build this, and what would count as success? | The [engineering intent](formalism-and-scientism.md) | Rarely |
| Commitment | What counts as a valid move? | Axioms, standards of evidence, session rules, the scope boundary | Rarely |
| Anchor | What holds? | Decomposability, the Framework as an operator, formal legitimacy | Occasionally |
| Derivation | What follows from the anchors? | Glossary entries, mechanism specifications | Often |
| Instance | Does it work? | Worked cases, comparisons with existing institutions | Feeds back into every kind |

Prose, structure, and style aren't a kind of node. They're a rendering of any
node, and AI can change them on its own, because style rules decide them. A
rename that changes meaning is a change to a derivation, not to its rendering.

A failed test doesn't say which node is wrong. The cause can be a derivation,
an anchor, a commitment, or the test itself. Deciding which node a failure
implicates is always the author's call.

## The threshold

*Noise* is how much the nodes above a task underdetermine it: how many
outputs fit them and differ in ways that matter. Noise has five dimensions,
and they don't trade off against each other:

| Dimension | A node passes its limit when |
|---|---|
| Determinacy | Two independent derivations of the node disagree on substance. |
| Value content | The node touches the objective, even as a deep leaf. |
| Blast radius | Many descendants depend on the node. |
| Novelty | The node rests on nothing already decided above it. |
| Reversibility | Undoing the node is costly. |

A node is above the cut if any dimension passes its limit. Scores aren't
added up, because low noise in one dimension doesn't make up for high noise
in another. The following tasks are above the cut by definition:

- Changing the intent
- Adding or changing a commitment or an anchor
- Deciding which node a failed test implicates

Below the cut, AI acts where a rule decides. Above it, the author acts where
judgment decides. The author encodes the intent in anchors, and AI decodes
them. When the anchors carry too little of the intent to determine a task, no
amount of AI work recovers what they didn't carry. Only a new anchor does.

The cut is calibrated with evidence instead of being fixed in advance:

1. The author reviews a random sample of the nodes that AI decided on its
   own.
2. Where the review finds errors, the cut moves down in that subtree, so the
   author decides more there. Where reviews come back clean, the cut moves up.
3. As anchors settle the nodes below them, the cut moves deeper. A subtree
   where the cut doesn't move is missing an anchor.

The procedure is adaptive management, which the Framework already prescribes
for charters, applied to the Framework's own construction.

## Graph structure

The graph has three layers over one set of nodes. Each layer has its own
structural rule:

| Layer | Edges | Rule | Purpose |
|---|---|---|---|
| Containment | `refines`, from child to parent | Tree: one parent for each node | Granularity, and the lowest common ancestor for escalation |
| Support | `premise`, to an inference node, then `conclusion` | Acyclic | Induction from the anchors. Every claim traces back to commitments. |
| Dialectic | `attacks`, `tests`, `cites`, `supersedes` | Cycles allowed | Conflicts, test results, outside sources, and history |

The support layer stores each inference step as a node of its own, which
makes it a directed hypergraph stored as a bipartite graph. A conclusion often
depends on several premises together, and an edge from each premise to the
conclusion loses that. The inference node keeps it, and records how the step
was made and who checked it. The Argument Interchange Format (AIF) uses the
same structure.

Conflicts form cycles, and support must not, so conflicts have a layer of
their own. A conflict goes to the lowest common ancestor of its two nodes in
the containment tree. If that ancestor is above the cut, the author decides.

The session considered and rejected these alternatives:

- **A plain directed acyclic graph** can't represent conflicts, or premises
  that only work together.
- **RDF and OWL** assume an open world, where a missing fact is unknown
  instead of false. That works against checking for claims without support.
  The graph can still be exported to RDF later.
- **Native hypergraph tools** are immature. The bipartite encoding is
  equivalent and easy to store.

The closest precedent is the blueprint dependency graph from Lean
formalization projects, such as Terence Tao's project on the polynomial
Freiman–Ruzsa conjecture. Each definition and lemma is a node, edges record
which results use which, and each node is colored by how far it has been
verified.

## Nodes and storage

The node types are intent, commitment, anchor, derivation, definition, design
choice, open problem, instance, reference, and session record. Every node
carries these attributes:

- Status: proposed, derived, decided, or tested
- Who decided it: AI or the author
- The session record it comes from
- Its score on each dimension of noise

The cut is a query over these attributes.

The glossary is already partway to this format. Each term file, such as
[decomposability.mdoc](../site/content/terms/decomposability.mdoc), is a node
with frontmatter, but its edges have no types. The `section` field is a coarse
form of containment. The `seeAlso` field and the inline links mix support,
use of a definition, and plain association.

The plan extends that format instead of adopting a graph database. The graph
stays in git, readable as text, and checkable by machine, which fits the
commitment to formal structure over interpretation.

## Plan

The work proceeds in the following order:

1. **Draft the schema.** Define the node types, edge types, and attributes
   as typed frontmatter fields: `refines`, `inferences` with their premises
   and type of inference, `attacks`, `cites`, `status`, and `decided_by`.
2. **Convert a pilot.** Convert decomposability, escalation, and arbitration,
   so that the author can judge the format before it applies to all 86 terms.
3. **Add a validator.** Before each commit, check that each node has exactly
   one parent, that the support layer has no cycles, that every derivation
   reaches an anchor, and that every anchor and commitment is decided by the
   author.
4. **Render the graph.** Have the site build assemble the graph and draw a
   dependency view, colored by status and by the cut.
5. **Map the repository onto the tree.** Place the existing decisions as
   nodes, mark the cross-links, estimate where the cut falls today, and list
   the subtrees without an anchor.
6. **Sort the untyped links.** Classify each `seeAlso` entry and inline link
   as support, use of a definition, or association. This work is below the
   cut, so AI does most of it. Each entry that AI can't classify without
   ambiguity goes to the author.
7. **Build the first test.** Work one instance, and compare it with how an
   existing institution handles the same case, to see which anchors carry
   weight.

## Open questions

The plan leaves the following questions for the author:

- **The limits for each dimension of noise.** The plan names the dimensions,
  but not where each limit starts. The first calibration round sets them.
- **The list of commitments.** The candidates include formal structure over
  semantics and opinion, information limited to what an organization can
  afford, an objective that comes from outside the Framework, and Framework
  mechanisms, not AI, as the authors of the code of ethics. The author hasn't
  confirmed the list.
- **Where research records sit.** Records such as this one could become
  session-record nodes in the graph, or stay as prose that the graph cites.
- **Open problems as nodes.** The backlog in [open-problems.md](open-problems.md)
  could move into the graph as open-problem nodes. That move would change the
  rule that the backlog is the only place where open problems are kept.
