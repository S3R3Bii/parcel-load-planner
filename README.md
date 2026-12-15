# Which trucks should each delivery station run?

**Get a quote for overflow service before committing to a fleet.** On 1,231 historical Amazon routes, a mix of three vehicle types cost **8.4% less in simulation** than allowing each station to pick just one type. The mixed plan still needed contractors for **220 whole routes** and **1,060 additional parcels**. Raising the assumed whole-route price from $310 to $465 changed the plan from 237 to 281 vehicles. These are candidate counts for the sampled workload. Actual station inventories, complete shifts, carrier prices and package weights are unknown.

[Eight-page operations report](parcel-loading-report.pdf) · [Executed Python notebook](parcel_loading.ipynb) · [17 station recommendations](results/fleet_by_station.csv) · [Study plans](PROTOCOL.md)

![The proposed fleet for recorded demand has 110 units in Los Angeles, 46 in Chicago, 39 in Boston, 32 in Seattle and 10 in Austin. The map uses rounded metro locations.](figures/fleet-map.png)

## What to check at each station

**Start with DLA9 in Los Angeles.** The model places eleven 14-foot and seven 20-foot step vans there. That still leaves 65 of 264 routes to a contractor over twelve observed days. DLA7 has the largest allocation, 32 short and 11 long step vans, but just three later days to test it. DLA3 gets the only Transit in the base plan. It sat idle on all three later days. Try renting or sharing one before reserving a dedicated vehicle. [Dispatch ledger](results/fleet_dispatch_days.csv) · [Metro totals](results/fleet_metros.csv)

![Vehicle counts by station in five metros, with observed days and whole routes sent outside the fleet. The table linked above includes costs and parcel overflow.](figures/fleet-by-station.png)

### Did the mixed fleet earn its keep?

Each station used routes through August 14, 2018 to choose how many vehicles to hold. That is 4,881 routes in total. For comparison, each station picked its cheapest single vehicle type and count on the same earlier dates. Both plans kept their counts fixed for August 15–26. The dispatcher could assign each vehicle once per day. Every route required a vehicle or a contractor, and an internal route with leftover boxes incurred a separate fee.

| Across 87 observed station-days | Mixed fleet | One type per station |
|---|---:|---:|
| Modeled cost, including idle vehicles and outside service | $241,471 | $263,513 |
| Whole routes contracted out | 220 | 320 |
| Routes evaluated | 1,231 | 1,231 |

The **$17.91 lower modeled cost per route** has a 95% interval of $16.50–$19.70 when resampling the twelve dates together across stations. It holds prices and fleet counts fixed. Only four stations appear on all twelve dates. Missing days have unknown demand. This test reuses the period from the earlier loading study, so a later season would be a useful independent check. [Paired daily costs](results/fleet_cost_pairs.csv) · [All vehicle choices](results/fleet_scenarios.csv) · [Extension plan recorded before scoring](https://github.com/S3R3Bii/parcel-load-planner/commit/8348b73c88bceeff335148f39a9c8390513ceb16)

## What fits inside a truck?

A 60 × 60 × 10 cm box and a 25 × 144 × 10 cm box both take up 36 liters. The square box is too deep for a 50 cm shelf. Turn the longer box along the wall and it fits. The notebook tests that example, then checks 1,457,175 manifest entries across 6,112 routes. It reserves an aisle, clears wheel boxes and checks rear entry, both upright orientations, tier height, lane width, cumulative depth and weight limits. The packing rule produces a layout for the boxes it accepts. Another arrangement might fit some that it rejects.

![Top views of the three proposed racks. The Transit, short step van and long step van hold 59.5%, 94.1% and 99.8% of all entries respectively at 3 kg per piece.](figures/vehicle-fit.png)

| Proposed build | Assumed clear shelf depth | Assumed net payload | Complete routes at 3 kg per piece |
|---|---:|---:|---:|
| Transit long, high roof | 50 cm | 1,250 kg | 0 of 6,112 |
| 14-foot step van | 56 cm | 1,800 kg | 1,794 of 6,112 |
| 20-foot step van | 65 cm | 2,500 kg | 5,010 of 6,112 |

**A complete route requires every entry.** A single missing dimension, conflicting destination or unpacked piece triggers outside handling. On 3,942 routes, the known parcel volume fit within the 14-foot body's catalog capacity but the shelf layout left at least one valid box out. The Transit result applies to this rack, these manifest sizes and the no-stacking rule. Smaller routes or different shelving deserve their own test. [Fit summary](results/vehicle_fit_summary.csv) · [All 36,672 packing trials](results/vehicle_fit.csv)

**What is measured?** The archive records [three nominal vehicle capacities](results/recorded_vehicle_capacity.csv) but gives no make or model. The body examples use [Ford’s Transit specifications, pp. 4–6](https://www.fromtheroad.ford.com/content/dam/fordmediasite/us/en/library/2025/specs/2025%20Ford%20Transit%20Technical%20Specifications.pdf), [Upfit Supply’s 148-inch measurements](https://upfitsupply.com/blogs/measurement-guides/ford-transit-148-wb-interior-cargo-measurements) and [Morgan Olson’s MT45/55 body sheet, pp. 1–2](https://morganolson.com/wp-content/uploads/2023/01/Morgan-Olson-FCCC-MT45-55-chassisBODYspec_ML002_23A.pdf). The rack designs, net weights, 150 kg shelf limit, step-van rear clearances and Transit usable width are assumptions. Check the actual installation, weights, securing equipment, axle limits and access before loading. [Dimension and assumption register](results/vehicle_specifications.csv)

### Does the scanner change still help?

**Yes, by a smaller amount in the fixed truck.** Of the original 831 follow-up routes, 674 fit entirely inside the proposed 20-foot body. Reassigning same-stop packages reduced simulated obstructions from 17.63 to 16.59 per 100 pieces, a **5.9%** reduction. The paired difference was 1.03 per 100 (95% interval 0.96–1.13). Of those routes, 518 improved, 124 tied and 32 got worse. The older **18.2%** figure below came from deeper lanes that could be added as needed. Shallower lanes leave fewer parcels behind one another. The set of complete routes also changed. [Fixed-rack comparison](results/vehicle_handling_summary.csv) · [Paired routes](results/vehicle_handling.csv)

## How sensitive is the fleet to local conditions?

The base plan holds one Transit, 127 short step vans and 109 long ones. A vehicle costs $30, $42 or $58 per observed station-day, respectively, plus $65, $85 or $110 when dispatched. A contractor charges $310 per whole route or $20 plus $6 per leftover entry on an internal route. These illustrative prices assume the contractor can always serve the work. Counting both forms of outside service, **54,052 of 286,771 entries** depend on that assumption.

**City access.** Stops close together can make a large truck harder to park. The tightest quarter of earlier routes had a median distance of about 170 m or less to the fifth-nearest stop. The model adds $20 for a short step van and $65 for a long one on such routes. Masked coordinates tell us about spacing. A local dispatcher still needs to confirm curb space, street restrictions, turning room and travel time.

![Share of entries requiring outside service across seven fleet scenarios, from 9.9% at higher contractor prices to 24.3% under a tighter vehicle cap.](figures/outside-service.png)

Replanning without access charges puts 189 routes outside. Barring long trucks on compact routes raises that to 272. Doubling assumed parcel weight from 3 to 6 kg sends 223 routes outside. The largest change in contractor dependence comes from the price of backup service. **Collect complete peak-week manifests, actual weights, vehicle measurements and local bids before making a purchase decision.** [Scenario inputs](results/fleet_assumptions.csv) · [Scenario results](results/fleet_stress.csv)

## The original loading experiment

A driver reaches a stop with two packages. One is at the front of a shelf. The other is buried in another lane. Could the loading scanner have kept them together?

**Test a change to the scanner’s shelf assignments before asking loaders to sort by hand.** In the original expandable rack, grouping same-stop parcels before the first scan reduced simulated retrieval obstructions by **18.2%** on 831 routes, from 82.44 to 67.46 per 100 shelved packages. Both layouts used the same space, incoming sequence and placement rule within each route. Each new box went at the front of its assigned lane. [Original four-page report](https://github.com/S3R3Bii/parcel-load-planner/blob/6c865c1920165b278a8ed708e0095d76f0834c95/parcel-loading-report.pdf) · [Route-level results](results/same_stop_routes.csv)

![Before and after the scanner exchanges the lane assignments for P4 and P6. The two parcels for destination D1 end up beside each other at the front of lane B.](figures/scanner-example.png)

In the example, P4 and P7 go to the same address. Exchanging the lane recommendations for P4 and P6 puts both pieces for that stop in lane B. The loader follows the scanner in either case. The two-lane exercise drops from nine shelf visits to eight. [Try the nine scans](results/two_lane_scan_cards.csv)

### What changed at delivery on the expandable rack?

A **lane visit** means going to one shelf lane for one or more pieces at a stop. An **obstruction** means temporarily removing another box and putting it back. The measures overlap, so the analysis reports them separately. All figures below are simulated using recorded delivery sequences. Averages give each route the same weight.

| Per 100 shelved packages | Original assignment | Same-stop assignment | Mean reduction (95% interval) |
|---|---:|---:|---:|
| Lane visits | 98.66 | 83.18 | 15.48 (14.95–16.31) |
| Delivery obstructions | 82.44 | 67.46 | 14.99 (14.43–15.83) |

The scanner starts with a size-based packing plan and exchanges two assignments only if both boxes fit and the driver will need fewer lane visits. This rule directly favors fewer visits. **The driver’s eventual stop sequence is hidden from the optimizer**, so the effect on obstructions is a separate test. Obstructions fell on 830 routes. On the one exception, lane visits dropped from 194 to 174 and obstructions rose from 145 to 146. [Follow-up results](results/same_stop_summary.csv) · [Follow-up plan](https://github.com/S3R3Bii/parcel-load-planner/commit/ad8ed08d6c13f4c6f2749b9a81bca3823f8960f5)

![Each point is a route. All 831 needed fewer lane visits. The orange diamond marks the one route with an extra obstruction.](figures/same-stop-outcomes.png)

## Why change the assignment instead of sorting during loading?

The first experiment tested whether it pays to move boxes already on a shelf to make later retrieval easier. It held each parcel’s lane fixed. On 400 test routes, sorting by zone saved **3.79** obstructions at delivery but added **77.89** during loading per 100 shelved packages. That strategy wins on average only if moving a box at the depot costs less than **4.9%** of moving one at delivery. This comparison uses zone labels in alphabetical order. A dispatcher with a reliable stop plan has more information. [See the crossover](figures/cost-sensitivity.png)

When a loading obstruction costs half as much as a delivery obstruction, front-loading beat zone sorting on **350 of 400 routes**. Zone sorting earned back its extra effort at some point on 63 routes, but later stops erased the gain on 13 of them. On the 50 routes where the gain lasted, the median break-even point was stop 77. [Break-even by route](results/break_even.csv) · [Cost and rack sensitivity](results/sensitivity.csv)

| Policy in the 400-route test | Loading obstructions | Delivery obstructions | Delivery + 0.5 × loading |
|---|---:|---:|---:|
| Place at front | 0.00 | 82.07 | **82.07** |
| Sort by zone | 77.89 | 78.28 | 117.23 |
| Tuned model | 0.00 | 82.07 | **82.07** |
| Best model allowed to rearrange boxes¹ | 30.26 | 79.37 | 94.49 |
| Geography alone at the same settings¹ | 47.70 | 82.23 | 106.08 |
| Reference with advance knowledge of actual stops | 82.62 | 0.00 | 41.31 |

Values are per 100 shelved packages. The last row shows how much perfect stop information could change the decision. ¹ These two diagnostic rows use the best validation settings with an insertion penalty below one. We added this check after the primary test. [Handling figure](figures/handling-tradeoff.png) · [Unrounded estimates](results/primary_policies.csv)

### What the model learned

The model estimates when a stop will occur by combining a station’s historical zone order with a geographic tour from the depot. At each scan, it scores every position in the lane using expected conflicts and the immediate cost of inserting behind other boxes. The best learned setting tied front-loading because its insertion penalty made every deeper position at least as expensive. Six settings produced that behavior. The simpler rule won the tie. [Tuning table](results/validation_grid.csv)

The best setting that actively moved boxes used two prior routes of geographic weight, a temperature of 0.22 and an insertion penalty of 0.5. Adding history reduced the average absolute stop-position error from 0.324 to 0.274 on a zero-to-one route scale. The improvement was too small to cover the extra loading work at the planning rate. That prompted the separate test of changing lane assignments **before** any boxes moved. [Ranking diagnostic](results/rank_diagnostic.csv) · [Original plan](https://github.com/S3R3Bii/parcel-load-planner/commit/e79ccc061b6bcaa3c1869c4e716c5e356dfdc1dc)

## Limits of the original loading tests

- **Data and split.** The labeled Amazon challenge release has 6,112 routes. The study learned from 3,545 routes through August 8, 2018 and tuned on 200 of 1,336 routes from August 9–14. The 400-route primary sample and 831-route follow-up partition the August 15–26 pool. They share dates and stations. The follow-up idea came after the first result and was specified before scoring the other routes. Both experiments use 2,000 paired resamples of whole dates. Twelve dates offer limited evidence about a different region or peak season. [Cohort accounting](results/cohort.csv)
- **Space and coverage.** The model uses single-file lanes 45 cm wide, 45 cm high and 110 cm deep. It can add lanes as required. The primary test needed a median of 59 lanes per route. Of 93,943 manifest entries, 92,542 fit the analysis. There were 1,269 oversized pieces, 128 entries with ambiguous destinations and four invalid sizes. The follow-up included 190,058 of 192,828 entries. Both comparisons hold shelf capacity constant within a route. Actual vehicle geometry, weight and handling restrictions need local checks. [Rack audit](results/rack_coverage.csv)
- **Time and errors.** Scan order and shelf access are modeled. Walking, scanning latency, wrong picks and handling times were unobserved. The notebook includes an editable labor calculator with illustrative inputs. A timed test should measure loading plus retrieval and track wrong first handoffs separately. [Practice scan sequence](results/scan_exercise.csv) · [Blank drill sheet](results/drill_template.csv)

## Run it from the beginning

The executed notebook contains all calculations and figures. Sections 1–12 cover the original loading experiment, 18-setting tuning grid and field exercise. Sections 13–17 add the packing checks, mixed-integer fleet optimization, daily matching, seven planning scenarios and independent SQL checks. Section 18 writes the PDF. The notebook checks hashes for three Amazon files totaling 464 MB and the [2018 Census state boundaries](https://www.census.gov/geographies/mapping-files/time-series/geo/carto-boundary-file.2018.html). The ignored local cache can be cleared after execution.

In a Python 3.10 or 3.11 environment, run the following from the repository root. The second command executes the notebook in memory and rebuilds the CSVs, figures and PDF. To inspect or change individual steps, open the notebook in Jupyter and select **Run All**.

```sh
python -m pip install -r requirements.txt
python -c "import nbformat, nbclient; nbclient.NotebookClient(nbformat.read('parcel_loading.ipynb', 4), timeout=480, kernel_name='python3').execute()"
```

The workflow compares every rebuilt CSV with its published counterpart and verifies that the charts and report regenerate. [Reproduction check](https://github.com/S3R3Bii/parcel-load-planner/actions/workflows/replay.yml)

## Source and attribution

AI tools assisted with the study design, Python implementation, checks and report drafting. The notebook preserves the model settings, calculations and executed outputs for inspection.

Daniel Merchán, Jatin Arora, Julian Pachon, Karthik Konduri, Matthias Winkenbach, Steven Parks and Joseph Noszek, *2021 Amazon Last Mile Routing Research Challenge: Data Set*, Transportation Science (2022). Accessed December 15, 2026. Original material © Amazon.com, Inc. or its affiliates, licensed under CC BY-NC 4.0. The layouts, derived tables and independent noncommercial simulation adapt the public release. The repository contains no employer records. [AWS data registry](https://registry.opendata.aws/amazon-last-mile-challenges/) · [Paper](https://doi.org/10.1287/trsc.2022.1173) · [License terms](https://creativecommons.org/licenses/by-nc/4.0/)
