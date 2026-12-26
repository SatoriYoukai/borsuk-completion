# Two-point tests for constrained completions of constant width

Siyuan Li

Fix a closed Euclidean ball of radius $R$ between $1/2$ and $1$.
Which of its nonempty subsets can one enlarge, inside the same ball,
to a body of constant width one with all diameter midpoints within
distance $h$ of the origin at the centre of the ball?

**Test each pair of points, including equal points.** Each pair must
fit inside some ball of radius $1/2$ whose centre is within distance
$h$ of the origin. The centre may depend on the pair. This condition
is necessary and sufficient in every dimension $d\ge2$ and for every
$h\ge0$.

## The more general problem

The [paper](main.pdf) also allows a bound on the transverse component
of a midpoint that varies with its axial component. Section 1 gives the
precise assumptions on the bound. For each pair, only its two norms
and the distance between the points enter the test. A limiting
constraint can force a whole arc of diameters in every completion.

- Sections 2–5 prove the two-point tests and a quantitative distance
  bound.
- Section 6 treats the ball of midpoints, including the smallest
  possible radius for a compact set.
- Sections 7–8 maximize a lower bound on the distance from the
  origin to points at least one unit from both ends of a diameter.
  Here the input is compact of diameter at most one, with maximum
  norm $R$ strictly above $1/2$ and at most $\sqrt{2/5}$. The example
  shows that a pair at distance less than one can determine the
  optimum even when the input already has diameter one.

These results do not resolve the general four-dimensional Borsuk
problem.

## Reproduction

The [LaTeX source](main.tex) contains all proofs. No external data
or numerical verification is required. To build the paper, run

~~~sh
tectonic main.tex
~~~

## Disclosure

Siyuan Li organized the project and set the research goals and
acceptance criteria. OpenAI Codex with GPT models conducted the
research, developed the proofs, wrote the manuscript and carried
out the internal reviews. There has been no independent human
verification. No priority claim is made.
