# Six ways to reach the wall

Choose a spot on the map. That fixes three measurements. Prepare two independent copies of the same pure state, choose one of the three measurements uniformly at random and use it on both copies. Count a match if the two answers agree.

**The wall is the lowest expected match rate at that spot.** Switching states changes the odds. Switching spots changes the measurements and can move the wall itself.

![Sector map and enlarged strip with six minimizing states at each point](assets/corridor.png)

The numbers count how many states reach the wall. “Lowest” and “Highest” refer to the continuous family. The orange stroke is widened for visibility. The right panel enlarges the angular scale. The isolated triple lies off the map.

## The new result

At every point of the marked strip, exactly **six distinct pure states** tie for the lowest match rate. Their directions can change with the measurements. States differing only by an overall phase count once. The six labels agree across every shared cell boundary.

In [Manvir Jaswal’s coordinates for the measurement triples, §§9.1–9.2](https://manvirjaswal.github.io/papers/mub-triplets/jaswal-mub6-triplets.pdf), write `α = r exp(iθ)`. The strip includes its edges and satisfies both conditions.

- `17/40 ≤ r ≤ 1/2` (0.425 to 0.5)
- `|θ − arctan(5/12)| ≤ 1/26000` radians (about 22.619865° ± 0.002204°)

The result gives the number of winners across this whole strip. The first change of winners across the full 30° sector remains open.

## Evidence and availability

Noah Erlwein reports a private Lean 4 verification covering all 128 cells and 127 joins. The theorem uses `propext`, `Classical.choice` and `Quot.sound`. It is outside the Atlas’s scored two-axiom category. The proof files are private, so this result cannot yet be independently replayed from the public repository.

The [published v1.5 paper and verification kit](https://doi.org/10.5281/zenodo.24700607) cover the center and the family extremes. They predate the strip result.

Text and figure by Noah Erlwein, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
