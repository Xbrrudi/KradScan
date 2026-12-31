# Compare two recordings

Development status 0.1.23; acceptance testing is in progress.

Under **Compare recordings**, load files A and B. SDS, diagnostic CSV and diagnostic ZIP files are read locally. Select up to six shared measurements with compatible units and choose **Update comparison**. Blue represents A; orange represents B. ECU identifiers remain visible. Similar curves do not establish vehicle-specific calibration.

Timestamped recordings use seconds from their first measurement. Older files without timestamps explicitly use record numbers. Time and record axes cannot be combined into an assumed common time axis. Missing timing is never estimated. A manual offset or a shared recorded event aligns B relative to A.

Choose a range using the from/until fields. The mouse wheel zooms; Shift+wheel pans. Click a chart to place the cursor. Minima, maxima and means describe the selected range. Cursor values are nearby actual recorded samples; gaps are not interpolated. Differences are B minus A. Percentages are unavailable when the reference is zero or data is missing. Different sample rates are not reconciled by inventing samples.

Faults and freeze frames are shown separately for both sources. **Export comparison** saves JSON. Select a vehicle to save the comparison to its history or include it in a diagnostic report. Exports may contain private information; review them before sharing.

![SDS Doctor 0.1.23](images/en-comparison.png)

Actual running application using synthetic SIMULATION data; no vehicle test.

![SDS Doctor comparison](images/en-comparison-chart.png)

Charts in the actual running application; two synthetic SIMULATION recordings.
