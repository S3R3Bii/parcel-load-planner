<a id="which-trucks-should-each-delivery-station-run"></a>
# Sizing a delivery fleet with contractor backup

**Get bids for whole routes and leftover parcels before leasing trucks.** Across 1,231 historical routes, a mixed fleet of 237 vehicles cost $241,471 in simulation, **8.4% less** than letting each station choose one vehicle type. The plan still needed contractors for 220 whole routes and 1,060 parcels from 244 routes that station drivers covered.

| August 15–26, 2018 | Mixed fleet | One type per station |
|---|---:|---:|
| Modeled cost | $241,471 | $263,513 |
| Contracted routes | 220 | 320 |
| Overflow parcels | 1,060 | 1,348 |

*Costs include idle trucks and outside service across the same 87 station-days. Overflow excludes whole-route parcels. [Daily costs](results/fleet_cost_pairs.csv)*

The mix across 17 stations included one Transit, 127 short step vans and 109 long step vans. Its modeled advantage was $17.91 per route (95% interval $16.50 to $19.70). Resampling twelve dates holds prices and vehicles fixed. Complete shifts are unknown. The model assumes carriers always have room.

[Eight-page operations report](parcel-loading-report.pdf) · [Station allocations](results/fleet_by_station.csv) · [Executed notebook](parcel_loading.ipynb) · [Study plans](PROTOCOL.md)

<a id="what-to-check-at-each-station"></a>
## Where to verify capacity first

At DLA9 in Los Angeles, eleven 14-foot and seven 20-foot step vans still leave 65 of 264 routes to a carrier. DLA7 has the largest allocation, 43 vehicles, but only three test days. DLA3’s Transit sat idle on all three days. Try renting before reserving a dedicated van.

![Proposed vehicles and contractor routes for each station. DLA7 has the largest fleet, while DLA9 sends the most whole routes outside.](figures/fleet-by-station.png)

*Read the route counts alongside days observed. Only four stations appear on all twelve test dates. Missing days have unknown demand.*

<a id="how-sensitive-is-the-fleet-to-local-conditions"></a>
<a id="did-the-mixed-fleet-earn-its-keep"></a>
### What could change the mix?

Each station used its share of 4,881 earlier routes to choose the least costly fleet through August 14. The alternative followed the same process with one vehicle type per station. Counts stayed fixed during testing. Each truck could run one route per day.

Raising the assumed whole-route price from $310 to $465 shifted the mix from 237 to 281 vehicles. The number of contracted routes fell to 112. Collect full peak-week logs, local bids and access restrictions before using these counts for purchasing.

<details>
<summary>Fleet prices, station coverage and seven planning scenarios</summary>

![Approximate metro locations with 110 proposed vehicles in Los Angeles, 46 in Chicago, 39 in Boston, 32 in Seattle and 10 in Austin.](figures/fleet-map.png)

*Station counts reflect sampled demand. Metro positions are rounded. [Metro totals](results/fleet_metros.csv) · [Dispatch ledger](results/fleet_dispatch_days.csv)*

| Assumed USD costs | Transit | 14-foot step van | 20-foot step van |
|---|---:|---:|---:|
| Held per observed station-day | 30 | 42 | 58 |
| Dispatched per route | 65 | 85 | 110 |
| Added on compact routes | 0 | 20 | 65 |

The mixed-integer model selects whole vehicles subject to the station’s busiest earlier day. Daily matching assigns routes to available trucks or a carrier. A truck stays at its assigned station. Overflow on an internal route costs $20 plus $6 per leftover entry. Across both kinds of outside service, carriers handle 54,052 of 286,771 manifest entries in the base case. The notebook checks the costs in SQL and compares 165 alternative allocations, including every feasible mix at DSE2.

Compact routes fall in the closest quarter of earlier routes by median distance to the fifth-nearest stop, about 170 m or less. Masked coordinates say little about parking, bridge clearance or turning space. Removing the access charges sends 189 routes outside. Barring long trucks on compact routes sends 272 outside. Doubling modeled parcel weight from 3 to 6 kg gives 223. The higher backup price and tighter fleet cap were added after inspecting the base case.

![Outside service accounts for 9.9% of entries under costlier backup and 24.3% under a tighter fleet cap.](figures/outside-service.png)

*Shares count all parcels on outsourced routes and individual overflow parcels. Each scenario selects its own fleet. [Assumptions](results/fleet_assumptions.csv) · [Results](results/fleet_stress.csv) · [All vehicle choices](results/fleet_scenarios.csv) · [Extension plan](https://github.com/S3R3Bii/parcel-load-planner/commit/8348b73c88bceeff335148f39a9c8390513ceb16)*

</details>

<a id="what-fits-inside-a-truck"></a>
## Why a route can fit by volume and still need a carrier

A box measuring 60 × 60 × 10 cm and one measuring 25 × 144 × 10 cm each occupy 36 liters. Only the second fits upright on a 50 cm deep shelf with enough length. On 3,942 routes the known volume was within the 14-foot body’s listed capacity, yet the loading rule left at least one valid parcel out.

<details>
<summary>Vehicle dimensions, complete loads and missing data</summary>

![The three proposed racks carry 59.5%, 94.1% and 99.8% of all manifest entries respectively at 3 kg per piece.](figures/vehicle-fit.png)

*Carrying nearly every parcel can still leave many routes incomplete. The table requires every entry on the route to fit.*

| Body | Shelf depth | Assumed payload | Complete routes at 3 kg per piece |
|---|---:|---:|---:|
| Long high-roof Transit | 50 cm | 1,250 kg | 0 of 6,112 |
| 14-foot step van | 56 cm | 1,800 kg | 1,794 of 6,112 |
| 20-foot step van | 65 cm | 2,500 kg | 5,010 of 6,112 |

The notebook checks 1,457,175 manifest entries, allowing two upright orientations without stacking. It reserves an aisle and wheel-box clearance and checks rear entry, tier height, lane width, cumulative depth and weight. Conflicting destinations, invalid sizes and unplaced boxes require outside handling. A different layout could fit some rejected pieces.

The archive lists [three nominal capacities](results/recorded_vehicle_capacity.csv) without vehicle identities or parcel weights. Body dimensions draw on [Ford’s Transit specifications, pp. 4–6](https://www.fromtheroad.ford.com/content/dam/fordmediasite/us/en/library/2025/specs/2025%20Ford%20Transit%20Technical%20Specifications.pdf), [Upfit Supply’s 148-inch measurements](https://upfitsupply.com/blogs/measurement-guides/ford-transit-148-wb-interior-cargo-measurements) and [Morgan Olson’s MT45/55 sheet, pp. 1–2](https://morganolson.com/wp-content/uploads/2023/01/Morgan-Olson-FCCC-MT45-55-chassisBODYspec_ML002_23A.pdf). Racks, net payloads, 150 kg per shelf, step-van rear clearances and Transit usable width are assumptions. Verify installed shelves, weights, restraints, axle limits and access locally.

[Dimensions](results/vehicle_specifications.csv) · [Fit summary](results/vehicle_fit_summary.csv) · [All 36,672 packing trials](results/vehicle_fit.csv)

</details>

<a id="does-the-scanner-change-still-help"></a>
<a id="the-original-loading-experiment"></a>
## What should the scanner tell the loader?

Keep placing each box at the front. Change the recommended shelf before loading begins so parcels for the same stop can travel together. An obstruction counts one box moved aside and put back during retrieval.

| Rack and sample | Original | Grouped | Drop |
|---|---:|---:|---:|
| Expandable, 831 routes | 82.44 | 67.46 | 18.2% |
| 20-foot van, 674 complete loads | 17.63 | 16.59 | 5.9% |

*Simulated delivery obstructions per 100 shelved parcels. The 674 complete loads are a subset of the 831 follow-up routes. Compare within rows because both shelf depth and eligible routes changed.*

On the fixed rack, 518 routes improved, 124 tied and 32 got worse. The average reduction was 1.03 obstructions per 100 pieces (95% interval 0.96 to 1.13). [Fixed-rack summary](results/vehicle_handling_summary.csv) · [Paired routes](results/vehicle_handling.csv)

![Swapping the recommended lanes for P4 and P6 puts P4 and P7 together at the front of lane B for destination D1.](figures/scanner-example.png)

*In this example the driver visits eight lanes across stops instead of nine. [Try the nine scans](results/two_lane_scan_cards.csv).*

**Test the scanner on a two-lane bench.** Alternate which layout operators try first. Time loading and retrieval together, and record wrong first handoffs. Recorded stop sequences reveal which boxes block others. They contain no handling times, scan delays, walking distances or error counts, so fewer obstructions cannot establish minutes saved. [Blank drill sheet](results/drill_template.csv)

<a id="what-changed-at-delivery-on-the-expandable-rack"></a>
<details>
<summary>How the scanner comparison controls for route and shelf space</summary>

The scanner starts with a size-based layout. Before the first scan it exchanges two lane assignments only when both parcels fit and the swap reduces the number of distinct lanes visited across stops. Both layouts use the same pieces, number of lanes, pieces per lane and simulated scan order. The assignment rule cannot see the actual delivery sequence.

| Expandable rack, per 100 shelved pieces | Before | After | Mean paired reduction (95% interval) |
|---|---:|---:|---:|
| Lane visits | 98.66 | 83.18 | 15.48 (14.95–16.31) |
| Obstructions | 82.44 | 67.46 | 14.99 (14.43–15.83) |

A driver retrieving several pieces from one lane at a stop makes one visit. Visits and obstructions overlap, so the study counts them separately. The rule explicitly favors fewer visits. Obstructions declined on 830 of 831 routes.

![Each point represents a route. All 831 used fewer lane visits. The orange diamond marks the only route with more obstructions.](figures/same-stop-outcomes.png)

*On the exception, visits fell from 194 to 174 but obstructions rose from 145 to 146. Means give routes equal weight. Paired differences use unrounded rates.*

[Follow-up plan](https://github.com/S3R3Bii/parcel-load-planner/commit/ad8ed08d6c13f4c6f2749b9a81bca3823f8960f5) · [Summary](results/same_stop_summary.csv) · [Route results](results/same_stop_routes.csv) · [Original four-page report](https://github.com/S3R3Bii/parcel-load-planner/blob/6c865c1920165b278a8ed708e0095d76f0834c95/parcel-loading-report.pdf)

</details>

<a id="why-change-the-assignment-instead-of-sorting-during-loading"></a>
<a id="what-the-model-learned"></a>
<a id="limits-of-the-original-loading-tests"></a>
<details>
<summary>Why sorting during loading lost on the first 400 routes</summary>

The first experiment held each parcel’s lane fixed. Sorting by alphabetical zone label avoided 3.79 delivery obstructions but added 77.89 loading obstructions per 100 shelved packages. It wins on average only when a loading obstruction costs less than 4.9% of a delivery obstruction. A dispatcher with a reliable stop plan has more information. [Cost crossover](figures/cost-sensitivity.png)

At half the delivery cost, front-loading beat zone sorting on 350 of 400 routes. Sorting recovered its extra effort at some point on 63 routes and lost that lead on 13. Among the 50 routes that kept the gain, the median break-even point was stop 77. [Break-even by route](results/break_even.csv) · [Cost and rack sensitivity](results/sensitivity.csv)

| Per 100 shelved pieces | Loading | Delivery | Delivery + 0.5 × loading |
|---|---:|---:|---:|
| Place at front | 0.00 | 82.07 | 82.07 |
| Sort by zone | 77.89 | 78.28 | 117.23 |
| Tuned model | 0.00 | 82.07 | 82.07 |
| Active insertion, later diagnostic | 30.26 | 79.37 | 94.49 |
| Geography alone, later diagnostic | 47.70 | 82.23 | 106.08 |
| Reference using actual future stop order | 82.62 | 0.00 | 41.31 |

*The last row requires information hidden from the tested rules. [Handling figure](figures/handling-tradeoff.png) · [Unrounded estimates](results/primary_policies.csv)*

The model estimates stop order from prior station and zone visits plus a geographic tour. At each scan it weighs expected conflicts against the effort of inserting behind other boxes. Six of 18 settings tied front-loading because their insertion penalty ruled out any benefit from going deeper. The simpler rule won the tie.

A later diagnostic used the best validation setting with a penalty below one. It gave geography the weight of two prior routes, with temperature 0.22 and insertion penalty 0.5. Adding history to geography lowered mean absolute stop-position error from 0.324 to 0.274 on a zero-to-one scale. Better ranking still did not cover the extra handling. [Tuning](results/validation_grid.csv) · [Ranking check](results/rank_diagnostic.csv) · [Original plan](https://github.com/S3R3Bii/parcel-load-planner/commit/e79ccc061b6bcaa3c1869c4e716c5e356dfdc1dc)

The training release contains 6,112 labeled routes. The original model used 3,545 routes through August 8 and tuned on 200 of 1,336 routes from August 9–14. Stable route hashes separated the first 400 tests from the remaining 831 routes. The follow-up plan came after the first result and before scoring those 831. Both trials share dates and stations. Fleet testing reused the same August 15–26 pool. Each interval uses 2,000 paired resamples of whole dates. A later season would provide a stronger check.

Expandable lanes measure 45 × 45 × 110 cm. The first test required a median of 59 lanes and shelved 92,542 of 93,943 entries. It excluded 1,269 oversized pieces, 128 ambiguous entries and four invalid sizes. The follow-up shelved 190,058 of 192,828 entries. The notebook includes a labor calculator with hypothetical inputs.

[Cohorts](results/cohort.csv) · [Rack audit](results/rack_coverage.csv) · [Practice scan sequence](results/scan_exercise.csv)

</details>

## Source and attribution

AI tools assisted with the study design, Python implementation, checks and report drafting. The notebook preserves the model settings, calculations and executed outputs for inspection.

Daniel Merchán, Jatin Arora, Julian Pachon, Karthik Konduri, Matthias Winkenbach, Steven Parks and Joseph Noszek, *2021 Amazon Last Mile Routing Research Challenge: Data Set*, Transportation Science (2022). Accessed December 15, 2026. Original material © Amazon.com, Inc. or its affiliates, licensed under CC BY-NC 4.0. The layouts, derived tables and independent noncommercial simulation adapt the public release. The repository contains no employer records. [AWS data registry](https://registry.opendata.aws/amazon-last-mile-challenges/) · [Paper](https://doi.org/10.1287/trsc.2022.1173) · [License terms](https://creativecommons.org/licenses/by-nc/4.0/)

<a id="run-it-from-the-beginning"></a>
## Check the work

From the repository root, use Python 3.10 or 3.11. This command reads the saved daily costs without downloading the data. Expect 1,231 routes and totals of $241,471 and $263,513.

```sh
python -c "import csv; rows=list(csv.DictReader(open('results/fleet_cost_pairs.csv'))); print([sum(int(r[k]) for r in rows) for k in ('routes','total','total_single')])"
```

<details>
<summary>Replay the full notebook and regenerate the PDF</summary>

Use an environment with its own Python kernel and internet access. The notebook verifies three Amazon files totaling 464 MB and the [2018 Census state boundaries](https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.2018.html). Sections 1–12 run the loading tests, 13–17 cover vehicles and dispatch, and 18 exports the PDF.

```sh
python -m pip install -r requirements.txt
python -c "import nbformat, nbclient; nbclient.NotebookClient(nbformat.read('parcel_loading.ipynb', 4), timeout=480, kernel_name='python3').execute()"
```

The replay regenerates the CSVs, figures and PDF in place. It executes the notebook in memory. The [reproduction workflow](https://github.com/S3R3Bii/parcel-load-planner/actions/workflows/replay.yml) also compares each CSV against its saved counterpart. The ignored download cache can be cleared after execution.

</details>
