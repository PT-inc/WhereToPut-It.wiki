Welcome to the WhereToPut-It wiki!

Warehouse Placement Optimization — Outline
1. Problem Setup
We want to estimate the optimal location for one new Amazon warehouse that minimizes total average delivery time across the United States.

2. Demand Representation
Discretization:
Divide the U.S. into a grid (or hexagonal/voxel-based) set of demand regions:
S = {s₁, s₂, …, sₙ}
Region Attributes:
Each demand region sᵢ has:
• A centroid (latitude, longitude) — the geometric center of the region.
• A weight wᵢ — representing estimated Amazon demand from that region.

2b. Determining Demand Weights
Initially, set weights wᵢ proportional to regional population.
This provides a simple baseline that can later be refined with more detailed data (e.g., socioeconomic variables, online shopping intensity, or income levels).

3. Existing Warehouse Network
Define a set E containing all existing warehouse locations:
E = {(lat₁, long₁), (lat₂, long₂), …}

4. Baseline Delivery Time
For each demand region sᵢ, assign it to its nearest existing warehouse using:
Tᵢ(current) = minₑ∈E [t(e, sᵢ)]
where t(a, b) is a custom function estimating driving time between two points on the road network.
The total weighted delivery time under the current network is:
F(baseline) = Σ wᵢ × Tᵢ(current)

5. Adding a New Warehouse
Introduce a new candidate warehouse at location x.
Reassign each demand region to the closer of its current warehouse or the new one:
Tᵢ(x) = min[Tᵢ(current), t(x, sᵢ)]
The updated total delivery time becomes:
F(x) = Σ wᵢ × Tᵢ(x)

6. Objective Function
Define the optimization objective as minimizing total delivery time (or equivalently maximizing total time saved):
Maximize:
G(x) = Σ wᵢ × max(0, Tᵢ(current) - t(x, sᵢ))
Here, G(x) represents the total weighted reduction in delivery time obtained by adding a facility at x.

7. Optimization Method
Treat F(x) as a black-box function — expensive to evaluate because each call requires network travel-time computations.
Use Bayesian Optimization to efficiently explore possible warehouse locations x and find the one that minimizes F(x) (or maximizes G(x)).


