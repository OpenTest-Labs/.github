# OpenTest

OpenTest helps teams define, run and trace optical module tests across lab and production benches. Engineers publish a recipe, technicians prepare the bench, and operators test each module against the limits for its current operation.

[![OpenTest architecture showing how Studio and Test Control supply a recipe to Runner Web, how Delivery supplies packages, and where measurements and factory reports go](./assets/opentest-platform.png)](https://raw.githubusercontent.com/OpenTest-Labs/.github/master/profile/assets/opentest-platform.png)

[Full-size diagram](https://raw.githubusercontent.com/OpenTest-Labs/.github/master/profile/assets/opentest-platform.png) · [Editable SVG](https://github.com/OpenTest-Labs/.github/blob/master/profile/assets/opentest-platform.svg)

## How a test runs

Consider a module that needs a bias current check at two operations. Both can use the same measurement code. If the first operation allows up to **2.00 mA** and the second allows **1.80 mA**, a reading of **1.90 mA** passes the first check and fails the second.

1. **Define the test.** A developer builds a versioned test package using the Test SDK. Delivery publishes the package. In Studio, an engineer selects the cases, reviews parameters and limits, then publishes a recipe revision and binds it to each work order operation.
2. **Prepare the bench.** A technician checks station identity, the active software version and the instruments assigned to each cell. Station Agent installs software and supervises the Runner process. Instrument Host manages device connections and access.
3. **Test the module.** In Runner Web, the operator selects a cell and scans the serial number. They check the part, variant, operation and revision before starting. Configured cells can also accept automated input. Test Control checks admission. Runner executes the cases and determines the verdict for each unit.
4. **Trace the result.** Runner sends a summary to Test Control and detailed measurements to Results. The run ID connects the readings to the configuration used at test time.

## Inside OpenTest

These screens show separate demonstrations with simulated data. Select an image to inspect the details.

### Check a limit before publication

[![Studio recipe editor in Chinese showing operation OP1, two cases and the selected trim current limits](./assets/studio-recipe.png)](https://raw.githubusercontent.com/OpenTest-Labs/.github/master/profile/assets/studio-recipe.png)

In Studio, the engineer has selected the second case in OP1. The trim current limits are **0 to 1.75 mA**, inclusive, for lane L1. This draft still needs validation. Engineers can also import an Excel workbook and review its contents before publication.

### Read the verdict at the bench

[![Runner Web in Chinese showing cell TC-01 ready for a scan and the previous unit's measurements](./assets/runner-measurements.png)](https://raw.githubusercontent.com/OpenTest-Labs/.github/master/profile/assets/runner-measurements.png)

The previous unit passed. Its bias current measured **12.25 mA** within a **0–20 mA** range. Runner also recorded **1.5 mW** of output power. That row has no specified limits, so it carries no individual verdict.

### Investigate a gap in a sweep

[![Runner Web history showing a power sweep with six valid samples and three gaps](./assets/runner-history.png)](https://raw.githubusercontent.com/OpenTest-Labs/.github/master/profile/assets/runner-history.png)

The operator can select a lane and move the cursor through the recorded sweep. Three invalid samples appear as gaps. This preview is local to the bench. Use the run record to check which data reached Results.

## Who uses it

| Role | What to hand over |
| --- | --- |
| Case developer | Use the Test SDK to build a package and publish it through Delivery with its inputs and units. |
| Test engineer | In Studio, bind the published revision to the operation and share the work order details. |
| Technician | Check the cell in Studio and verify equipment access in Instrument Host before handing over the bench. |
| Operator | Record the serial number, verdict and run ID from Runner Web for quality review. |
| Quality engineer | Find the run in Studio and export measurements and limits from Results to Excel. |
| Integration engineer | Match factory receipts to the reports sent under the integration profile configured in Studio. |

## Engineering roadmap

Our next goal is to let an engineer explain and reproduce a measurement away from the bench. We plan to start with receiver sensitivity. An engineer should be able to find a compatible instrument and fitting method, see which bit error rate (BER) samples were excluded and why, then repeat the calculation offline without changing the original result.

![OpenTest capability roadmap, with discovery, tracing and offline replay highlighted](https://raw.githubusercontent.com/OpenTest-Labs/.github/master/assets/materials/capability-heatmap/en/v1/OpenTest-Heatmap.png)

Once engineers can reproduce a result, we plan to explore combining capabilities across test procedures and comparing proposed optimizations in controlled experiments. The [roadmap and revision history](https://github.com/OpenTest-Labs/.github/blob/master/publications/README.md) explain the ratings and scope.

The [instrument capability heatmap](https://github.com/OpenTest-Labs/.github/blob/master/publications/README.md#instrument-capabilities) follows the device layer from driver discovery to offline replay, starting with optical power measurement.

## Results and factory integration

**Completed** describes execution. **Passed** describes the unit. Delivery status tells you which systems received the record. Whether the unit may move on depends on site rules and the required factory responses.

Where configured, the manufacturing execution system (MES) checks eligibility and receives production reports. Statistical process control (SPC) can receive measurements and participate in release decisions. Check both responses when the site requires them.

If a connection drops, follow the original run in local history. Redelivery preserves its run ID. A retest creates another run for the same serial number. Daily counts track test attempts. Check whether the totals cover the current cell or all visible cells on the bench.

[OpenTest Labs](https://github.com/OpenTest-Labs) · [Brand assets](https://github.com/OpenTest-Labs/.github/tree/master/assets/brand) · [Report a security concern](https://github.com/OpenTest-Labs/.github/blob/master/SECURITY.md)
