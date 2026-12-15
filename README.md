# Where should the scanner send the next parcel?

A driver reaches a stop with two packages. One is at the front of a shelf. The other is buried in another lane. Could the loading scanner have kept them together?

**Test a change to the scanner’s shelf assignments before asking loaders to sort by hand.** In a replay of 831 historical delivery routes, grouping same-stop parcels before the first scan reduced simulated retrieval obstructions by **18.2%**, from 82.44 to 67.46 per 100 shelved packages. Both layouts used the same space, the same incoming sequence and the same placement rule. Each new box went at the front of its assigned lane. [Four-page report](parcel-loading-report.pdf) · [Executed Python notebook](parcel_loading.ipynb) · [Route-level results](results/same_stop_routes.csv)

![Before and after the scanner exchanges the lane assignments for P4 and P6. The two parcels for destination D1 end up beside each other at the front of lane B.](figures/scanner-example.png)

In the example, P4 and P7 go to the same address. Exchanging the lane recommendations for P4 and P6 puts both pieces for that stop in lane B. The loader follows the scanner in either case. The two-lane exercise drops from nine shelf visits to eight. [Try the nine scans](results/two_lane_scan_cards.csv)

## What changed at delivery?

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

## Evidence and limits

- **Data and split.** The labeled Amazon challenge release has 6,112 routes. The study learned from 3,545 routes through August 8, 2018 and tuned on 200 of 1,336 routes from August 9–14. The 400-route primary sample and 831-route follow-up partition the August 15–26 pool. They share dates and stations. The follow-up idea came after the first result and was specified before scoring the other routes. Both experiments use 2,000 paired resamples of whole dates. Twelve dates offer limited evidence about a different region or peak season. [Cohort accounting](results/cohort.csv)
- **Space and coverage.** The model uses single-file lanes 45 cm wide, 45 cm high and 110 cm deep. It can add lanes as required. The primary test needed a median of 59 lanes per route. Of 93,943 manifest entries, 92,542 fit the analysis. There were 1,269 oversized pieces, 128 entries with ambiguous destinations and four invalid sizes. The follow-up included 190,058 of 192,828 entries. Both comparisons hold shelf capacity constant within a route. Actual vehicle geometry, weight and handling restrictions need local checks. [Rack audit](results/rack_coverage.csv)
- **Time and errors.** Scan order and shelf access are modeled. Walking, scanning latency, wrong picks and handling times were unobserved. The notebook includes an editable labor calculator with illustrative inputs. A timed test should measure loading plus retrieval and track wrong first handoffs separately. [Practice scan sequence](results/scan_exercise.csv) · [Blank drill sheet](results/drill_template.csv)

## Run it from the beginning

The single notebook contains the downloads, checksum checks, data exclusions, model training, full 18-setting grid, policy selection, replay, optimization, SQL cross-checks, charts and PDF export. It reads three source files totaling 464 MB into a local, ignored cache. The published notebook includes executed outputs.

In a Python 3.10 or 3.11 environment, run the following from the repository root. The second command executes the notebook in memory and rebuilds the CSVs, figures and PDF. To inspect or change individual steps, open the notebook in Jupyter and select **Run All**.

```sh
python -m pip install -r requirements.txt
python -c "import nbformat, nbclient; nbclient.NotebookClient(nbformat.read('parcel_loading.ipynb', 4), timeout=480, kernel_name='python3').execute()"
```

The workflow compares every rebuilt CSV with its published counterpart and verifies that the charts and report regenerate. [Reproduction check](https://github.com/S3R3Bii/parcel-load-planner/actions/workflows/replay.yml)

## Source and attribution

AI tools assisted with the study design, Python implementation, checks and report drafting. The notebook preserves the model settings, calculations and executed outputs for inspection.

Daniel Merchán, Jatin Arora, Julian Pachon, Karthik Konduri, Matthias Winkenbach, Steven Parks and Joseph Noszek, *2021 Amazon Last Mile Routing Research Challenge: Data Set*, Transportation Science (2022). Accessed December 15, 2026. Original material © Amazon.com, Inc. or its affiliates, licensed under CC BY-NC 4.0. The layouts, derived tables and independent noncommercial simulation adapt the public release. The repository contains no employer records. [AWS data registry](https://registry.opendata.aws/amazon-last-mile-challenges/) · [Paper](https://doi.org/10.1287/trsc.2022.1173) · [License terms](https://creativecommons.org/licenses/by-nc/4.0/)
