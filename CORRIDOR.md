# Where the winning states change

Choose a spot on the map. That fixes three measurements. Prepare two independent copies of the same pure state, choose one of the three measurements uniformly at random and use it on both copies. Count a match if the two answers agree.

**The wall is the lowest expected match rate at that spot.** Switching states changes the odds. Switching spots changes the measurements and can move the wall itself.

![Sector map and enlarged strip with six minimizing states at each point](assets/corridor.png)

The numbers count how many states reach the wall. “Lowest” and “Highest” refer to the continuous family. The orange stroke is widened for visibility. The right panel enlarges the angular scale. The isolated triple lies off the map.

## The full family

On the 15° spoke, move the pin outward from just beyond the center. Six states give the lowest match rate until a second group of six catches up at radius about 0.6844. All twelve tie there. Move a little farther and only the second six win. Each state counts once even if its overall phase changes.

Every spoke strictly between 0° and 30° has one such crossing before the curved edge. As the spoke turns toward 30°, the crossing moves inward toward radius 0.6713. No interior spoke reaches that limiting radius. On the 30° mirror itself, the two groups already tie at every positive radius short of the tip.

The edges have their own counts. On the 0° spoke, six states win before the crossing, eighteen at it and twelve beyond it. Twelve tie on the curved edge, twenty-four at the 30° tip and thirty-six at the center. These counts describe the continuous family of measurement triples in complex dimension six. The isolated triple lies off this map.

The author’s [v1.6 preprint](https://doi.org/10.5281/zenodo.24829337) gives the mathematical argument for the full-family result. Its computational certificates are private, so readers cannot replay the full map from the public files. The preprint has not been peer reviewed.

## The earlier strip result

At every point of the marked strip, exactly **six distinct pure states** tie for the lowest match rate. Their directions can change with the measurements. States differing only by an overall phase count once. The six labels agree across every shared cell boundary.

In [Manvir Jaswal’s coordinates for the measurement triples, §§9.1–9.2](https://manvirjaswal.github.io/papers/mub-triplets/jaswal-mub6-triplets.pdf), write `α = r exp(iθ)`. The strip includes its edges and satisfies both conditions.

- `17/40 ≤ r ≤ 1/2` (0.425 to 0.5)
- `|θ − arctan(5/12)| ≤ 1/26000` radians (about 22.619865° ± 0.002204°)

The strip lies entirely before the crossing on each of its spokes.

## Evidence and availability

Noah Erlwein reports a private Lean 4 verification covering all 128 cells and 127 joins. The theorem uses `propext`, `Classical.choice` and `Quot.sound`. It is outside the Atlas’s scored two-axiom category. The proof files are private, so this result cannot yet be independently replayed from the public repository.

[Theorems 3.1 and 3.2 of v1.6](https://doi.org/10.5281/zenodo.24829337) give the two extremes of the continuous family and its center value. The [v1.5.1 record](https://doi.org/10.5281/zenodo.24805044) is public, but its reader files are restricted. Those earlier checks do not cover the strip or the full map.

Text and figure by Noah Erlwein, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
