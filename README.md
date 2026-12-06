# Traffic-aware routing in London

Comparing **BFS, DFS, Greedy Best-First and A\*** on a drivable London road network from OpenStreetMap, weighted with real traffic from the **TomTom Flow Segment Data API**.

The project answers one question: *how much do the choice of algorithm, the objective (distance or time), and the traffic situation change the route that is found, and what does each search cost?*

---

## 1. How to run it

Run the notebooks in this order. Each one reads files made by the one before it.

| # | Notebook | What it does | Main output |
|---|---|---|---|
| 1 | `map_loading` | Shows the map, lets you place/move the origin (double-click) and the destination, loads the road graph | `osm/london_graph_notraffic.pkl`, `osm/london_nodes.json` |
| 2 | `traffic` | Asks TomTom about the roads, matches the answers to edges, computes speeds and travel times | `osm/london_graph_traffic.pkl`, `outputs/tomtom_raw.jsonl`, `outputs/traffic_report.json` |
| 3 | `search_algs` | Runs the four algorithms in 18 situations and saves the results | `outputs/results/` |
| 4 | `route_map` | Shows the traffic and the four routes as selectable map layers | (interactive map) |

**Setup**

- Python 3.13 with: `osmnx`, `pyrosm`, `networkx`, `numpy`, `pandas`, `requests`, `python-dotenv`, `ipyleaflet`, `ipywidgets`.
- A free TomTom API key. Put it in `API/.env` as `TOMTOM_API_KEY=your_key_here`. **This file is never committed** (it is in `.gitignore`).
- The OpenStreetMap extract `greater-london-*.osm.pbf` in `osm/`.
- Use VS Code or JupyterLab for the notebooks that show maps.

**Not committed** (see `.gitignore`): `API/.env`, the large `.pbf` file, and the raw TomTom answers (`outputs/tomtom_raw.jsonl`), because TomTom's terms limit storing and sharing its data.

---

## 2. Part A: the map

- The road network is read from the local OpenStreetMap extract with `pyrosm`, limited to a bounding box of about 2 km around the midpoint of the origin and destination, and converted to a **directed multigraph** (one-way streets are respected; two roads between the same two nodes stay separate, identified by `(u, v, key)`).
- Every edge has its length in **meters**.
- The **destination** is a university vehicle entrance; the **origin** is a public place. Both are shown on the map and snapped to the nearest road node. The origin can be changed by **double-clicking** the map.
- The markers must be less than 4 km apart, so that they stay inside the loaded area.

Graph size: **3028 nodes, 6417 directed edges.**

> Note: the destination marker was 48 m from its nearest road node (the entrance is not itself on a drivable road), the origin 15 m. Routes start and end at those nodes.

---

## 3. Part B: traffic data

### What the API gives and how it is used

TomTom does not know our edges. For a point, it returns the road piece *nearest to that point* as a short line with speeds. So for every edge we:

1. take the **midpoint** of the edge (straight line between its two nodes),
2. **ask** TomTom about that point (big roads first, zoom level 18),
3. **save every raw answer** to `outputs/tomtom_raw.jsonl` (this is the snapshot used by every algorithm),
4. **match** each answer to our edges: an edge uses an answer if its midpoint is within **30 m** of TomTom's line **and** its direction is within **50°** of the line's direction (the line is drawn in the direction of travel). One answer can cover several edges.

Travel time of an edge: `t = 3.6 · length (m) / speed (km/h)` seconds.

### Rules for problem cases

| Status | When | Speed used |
|---|---|---|
| `ok` | matched, confidence ≥ 0.5, speed > 0 | measured speed |
| `no_data` | no answer matched the edge | OSM speed limit (mph converted), or 30 km/h if none |
| `low_confidence` | confidence < 0.5 | free-flow speed |
| `zero_speed` | measured speed is 0 | 2 km/h (keeps the time finite) |
| `closed` | `roadClosure` is true and confidence ≥ 0.5 | free-flow speed; the edge is **removed** in the traffic scenarios |

**Missing data is not treated as "no congestion"**: such edges keep their own label (`no_data`) and are drawn separately on the map. Ratio `r = current speed / free-flow speed`; map colors: **red** for r < 0.5, **yellow** for 0.5 ≤ r < 0.8, no overlay for r ≥ 0.8.

### Collection record  *(numbers from `outputs/traffic_report.json`; update them if you collect again)*

| | |
|---|---|
| Collection window (UTC) | 2026-11-21 17:54 to 18:37 (about 43 minutes) |
| Questions asked / answers saved | 3122 |
| Edges with TomTom data (coverage) | 2922 of 6417 (**45.5 %**) |
| Edges by status | ok 2847, closed 70, zero_speed 5, no_data 3495 |
| Vmax (fastest speed used in the graph) | 48.3 km/h |

### Limits of the data (please read)

- **Coverage is under 50 %.** Only the larger roads were asked about (3000 questions, big roads first); the rest use their speed limit.
- **Two-way roads:** a direction check showed that for a point on a two-way road TomTom returns **one direction only** (about half of the answers ran opposite to the edge asked about; on one-way roads only about 3 % did). So on many two-way roads only one of the two directions has data. <!-- TODO: if you improve this with a side offset, describe it here and update the numbers. -->
- The data is **one snapshot** of one moment. Traffic at another time would give different routes.
- Edge midpoints use the straight line between nodes, so curved roads can be a few meters off; the 30 m tolerance covers this.

---

## 4. Part C: algorithms and experiments

### The four algorithms (written by hand; libraries are used only for the graph and data structures)

All four share one pattern: take a node out of the frontier, skip it if it was already expanded, expand it, test the goal **when the node is removed from the frontier**, and add its unexpanded children. Only the frontier differs.

| Algorithm | Frontier | Picks next |
|---|---|---|
| BFS | queue | oldest entry (ignores costs) |
| DFS | stack | newest entry (ignores costs) |
| Greedy | heap | smallest `h(n)` |
| A\* | heap | smallest `g(n) + h(n)` |

- **Cycle handling:** an `explored` set. **Deterministic tie-breaking:** children are visited in order of (node id, edge key); among equal priorities the most recently added entry wins.
- **Routes** are rebuilt from a `parent` dictionary and stored as lists of edges `(u, v, key)`, so routing and drawing use the same edges.

### Objectives and heuristics

| Objective | Edge cost `g` | Heuristic `h(n)` |
|---|---|---|
| distance | road length (m) | straight-line (great-circle) distance to the goal |
| time | travel time (s) | `3.6 · d(n, goal) / Vmax` (d in meters, Vmax in km/h) |

**Why they are admissible** (never larger than the true remaining cost):
- *Distance:* no road between two points is shorter than the straight line between them.
- *Time:* no road in the graph is traversed faster than `Vmax`, the fastest speed used anywhere in the graph (free-flow, measured, and fallback speeds). So the time to cover the straight-line distance at `Vmax` can never be more than the real travel time.

Traffic enters through the **edge costs only**, never through `h`; that is why `h` stays admissible in every scenario. *(The optional last cell of `search_algs` checks this on the data: worst `h − true cost` and the mean `h / true cost`.)*

### Experiment design

- **1 destination, 3 origins.** Origin 1 is the start chosen on the map; the other two are picked automatically, 0.8 to 1.8 km (straight line) from the destination and as far from each other as possible.
- **3 scenarios:** `free` (free-flow speeds, everything open), `traffic` (measured speeds, confirmed closures removed), `traffic_closure` (like `traffic`, plus **one directed edge closed**: the longest edge in the middle third of the best traffic route of that origin, the same for all algorithms).
- **2 objectives:** distance and time. → 18 situations × 4 algorithms.
- **Measured:** route length, route travel time, median search runtime over **5 runs**, node expansions (nodes expanded, goal included), and maximum frontier size (largest number of *different* nodes waiting at once). Only the search call is timed; API calls, preprocessing and drawing are excluded.
- The same traffic snapshot is used for every algorithm.

### Results  *(fill in from `outputs/results/summary_by_scenario.csv`)*

<!-- TODO: paste the summary table (averages over the 3 origins) for the distance objective and for the time objective. -->

| Objective | Scenario | Algorithm | Length (m) | Time (s) | Runtime (ms) | Expansions | Max frontier |
|---|---|---|---|---|---|---|---|
| | | | | | | | |

The four routes for any origin, scenario and objective can be switched on and off as layers in `route_map`.

---

## 5. Discussion  *(complete with your own numbers)*

**BFS and costs.** BFS finds the route with the **fewest roads**, because it treats every road as the same cost. A road count says nothing about meters or seconds, so a route with few but long or slow roads can beat many short fast ones. <!-- TODO: give an example from your results: BFS length/time versus A*. -->

**DFS and neighbor order.** DFS follows the first unexpanded child as deep as it can before trying another, so which route it returns depends only on the **order in which neighbors are visited** (here sorted by node id). A different order gives a different, usually very long, route. <!-- TODO: cite DFS length versus A*. -->

**Greedy and suboptimality.** Greedy looks only at `h` (how close the goal looks), never at the cost already paid. It usually expands few nodes, but it can walk into a long or slow road that looks promising and return a route worse than A\*. <!-- TODO: cite a case. -->

**A\*.** With an admissible (and here consistent) heuristic, A\* returns the cheapest route for the chosen objective in every scenario. <!-- TODO: confirm with your table. -->

**Effect of traffic on the search.** Traffic changes edge costs but not `h`, so under heavy traffic the guess `h` is further from the true time, and A\* and Greedy have to expand more nodes. <!-- TODO: compare expansions of A* between `free` and `traffic` (time objective). -->

**Effect of the closed road.** <!-- TODO: compare route and cost between `traffic` and `traffic_closure`. -->

---

## 6. Honest limitations

- Traffic coverage is partial (see section 3), and two-way roads often have data in only one direction.
- One snapshot, one moment of traffic.
- Edge midpoints are straight lines between nodes.
- Fallback speeds for edges without data are a simple rule (OSM limit or 30 km/h).
- The study area is small (about 4 km × 4 km), so differences between algorithms are those of a city centre, not of a whole city.
- The destination is snapped to the nearest road node (48 m away).
