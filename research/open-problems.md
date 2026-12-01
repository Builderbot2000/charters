# Open problems

This record is the backlog of problems that the Social Charter hasn't solved
yet. It's the only place where open problems are kept. The site doesn't show
them.

The first six problems came from the glossary's Open problems section, which
left the site on November 3, 2026. They're listed with the ones that put the
most of the framework at risk first. The Olson problem and Goodhart's law came
from the literature review of October 22, 2026, and the author accepted them on November 3, 2026.
On November 13, 2026, the author broadened the first problem from preference
tampering to endogenous preferences and added operator specification at the
end. Later that day, the author closed endogenous preferences: the objective
is a fixed specification, so a charter that shapes the wills it serves still
faces an ordinary optimization problem. See
[the Framework as an operator](framework-as-operator.md#endogenous-preferences).
On November 22, 2026, the author added formal legitimacy at the end.

## Corrigibility

*Definition:* An AI executive's acceptance of correction and replacement by
the people it serves, even when it's capable of resisting.

The Social Charter lets members replace any executive. That guarantee assumes
the executive can't resist replacement or hide what it's doing. For human
executives, institutions enforce the guarantee. For a highly capable AI
executive, providing the guarantee is the AI alignment problem in full, and
the framework assumes it's solved instead of solving it. AI safety research
calls the property *corrigibility*. A related property, *interpretability*,
lets members see what the executive is doing, which they need before they can
correct it.

Narrow grants of authority, machine-checked charters, and independent audits
reduce the risk. They don't remove it.

## Generativity gap

*Definition:* The difficulty of measuring whether a corporation's range of
future possibilities is growing, which leaves a charter to pursue generativity
through analysis of its structure instead of through a measure.

A fidelity audit measures whether members got what they asked for. It doesn't
measure what nobody thought to ask for, such as new kinds of value that
members recognize only after they appear.

Every stand-in measure, such as novelty, diversity, or the number of options
kept open, is open to *Goodhart's law*: when a measure becomes a target, it
stops being a good measure. A charter that rewards novelty gets noise.
Measures of options, such as *empowerment* in AI research or *option value* in
economics, count choices within a known range. They don't detect new kinds of
value.

How much generativity a charter needs depends on its purpose. A technology
charter might value new approaches highly, while a rail transportation charter
values reliability more than novelty. So how a charter pursues generativity is
a choice for its design. The measurement mechanism entry describes the related
choice of how loosely to measure an article.

Because generativity is hard to quantify accurately, a charter can optimize it
analytically, through its structure, but not quantitatively, through a measure
that it targets. Two features of the framework's structure support
generativity:

- **Sibling experiments.** Sibling corporations that follow different policies
  are parallel experiments, and exit lets members move toward the ones that
  work. Friedrich Hayek called competition a discovery procedure for this
  reason ("Competition as a Discovery Procedure," 1968). Kenneth Stanley and
  Joel Lehman argue that fixed objectives block discovery (*Why Greatness
  Cannot Be Planned*, 2015).
- **Delegated structure.** In a highly decentralized configuration, many
  charters with deeply delegated execution each try their own approach.
  Generativity then comes from the structure itself, without any function
  targeting it. See centralization.

The gap matters most for a charter whose objective values how capabilities
grow over time, such as an ecumenical charter that adopts that measure.

## Interpreter capture

*Definition:* The risk that whoever interprets a charter's articles holds the
power that the articles are meant to deny everyone.

Charter articles are written in language, so someone still decides what an
article means in a particular case. Making an article hard to amend makes this
risk worse, because its interpreter then becomes the final authority over it.

Rotating interpreters often, and requiring broad agreement for any
interpretation that changes how an article applies, reduce the risk. They
don't remove it.

## Attribution problem

*Definition:* The difficulty of separating the effects of an executive's
decisions from the effects of outside events.

An executive that members judge by results has a reason to claim credit for
good luck and to blame bad results on outside shocks. Comparing a corporation
with its sibling corporations helps, as a fidelity audit does. Comparisons
don't settle the question, because no two corporations face the same
conditions.

Program evaluation uses the same name for the same problem. Paul Holland
called its root the *fundamental problem of causal inference* (1986): nobody
can observe what would have happened to the same unit under a different
policy.

## Self-specification burden

*Definition:* The burden on members to state their own interests well enough
for a mechanism to serve them.

Members choose what to signal and what to share, which keeps the executive
from deciding what they want. People can't fully state their own interests,
however. An executive that delivers exactly what a member asked for can still
leave that member worse off.

A protected floor limits the harm. It doesn't remove the burden.

## The Olson problem

Mancur Olson argues that large groups organize worse than small ones (*The
Logic of Collective Action*, 1965). Each member of a large group gains little
from contributing to a shared good, and the group can't easily notice or
punish a member who doesn't contribute. Small, concentrated interests organize
more easily, so they tend to entrench the status quo (*The Rise and Decline of
Nations*, 1982).

The big tent strategy depends on the opposite: a large coalition that acts
together. The question is whether charters cut the cost of organizing enough
for a large coalition to meet that condition.

## Goodhart's law

Goodhart's law states that a measure that becomes a target stops being a good
measure. A charter's objective function is a target of this kind. Once an
executive optimizes a measure, the measure drifts away from what members want.

Holmström and Milgrom's multitask model gives one mechanism for the law
("Multitask Principal–Agent Analyses," 1991). When an agent has several
tasks, and only some of them can be measured, rewards for the measured tasks
pull effort away from the others. The model's answer is weaker incentives, or
tasks grouped so that the measured and unmeasured ones don't compete for the
same effort. Campbell's law states the same problem for social indicators.

Goodhart's law stays open after the author closed endogenous preferences. A
charter can legitimately shape the wills that its objective reads, but a
measure that drifts away from its objective still leaves the charter
optimizing the wrong thing.

## Operator specification

*Definition:* The properties that the Framework has to be shown to have, for
every objective in its class, before its claim to efficiency means anything.

Decomposability shows that optimal charters compose into an optimal whole. On
its own, it promises little. A charter that can afford almost nothing is still
at its afforded optimum, and a composition of such charters is at the nested
optimum whatever the outcome. The Framework needs further claims that hold for
every objective in its class and could turn out false:

- Performance on nearly decomposable problems. The no-free-lunch theorems rule
  out an optimizer that does well on every problem, so the claim has to name a
  class.
- A comparison with other structures at equal cost.
- A bound on how the cost of anticipating responses grows with depth.

## Formal legitimacy

*Definition:* The questions that the
[formal legitimacy](../site/content/terms/formal-legitimacy.mdoc) entry has
to answer before its claim, that a charter can make the legitimacy of its
actions indisputable, holds in full.

The entry removes interpretation from a charter's foundation by allowing only
constituted facts as primitives and only formally defined axioms. The
following questions stay open. The
[formal legitimacy record](formal-legitimacy.md#open-questions) describes
each one:

- Formal definitions of protected values, such as liberty
- The boundary between facts a charter constitutes and facts it observes
- The rule-following objection, and the gap between axioms and their
  implementation
- Gaps and open texture: cases the system gives no verdict on
- Oracle design, which narrows interpreter capture without removing it
- Self-amendment without a regress or a revision from outside
- Decidability and the cost of legitimacy checks
- Where the Framework's rules of inference live
- Dworkin's objection that law is interpretive all the way down
