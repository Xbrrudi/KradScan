# Diagnostic reports, PDF and printing

Development status 0.1.23. Native PDF generation is being tested locally with WebView2. Passing a PDF test does not establish successful physical printing.

Under **Diagnostic report**, select the vehicle and desired sections: vehicle and source, faults and status, current measurements, freeze frames, history, actuator events, recording comparison and notes. To include a comparison, first load two recordings and create the comparison. The current diagnostic or playback session supplies the remaining current diagnostic data. Check that the selected vehicle matches the actual ECU identifier.

**Save PDF** creates a local PDF. **Report preview** opens a separate report window with PDF saving and print preview. Printing requires the user's printer selection or confirmation. Reports are never printed or sent automatically.

Reports use A4, repeating table headings, version details and page numbers. They identify language, source and creation time. Playback and simulation remain labelled accordingly. Descriptions and status displays are translated; ECU identifiers, fault codes and raw data remain unchanged. A fault code does not establish component failure. A protocol acknowledgment does not establish mechanical reset.

Created reports are stored in local history, including their PDF file when generated. Vehicle details and notes may be private. Review reports before sharing. Reporting and printing work without internet access when the application and its WebView2 runtime are fully installed locally.

The history section also includes the selected vehicle's aggregated fault history across its entire stored period. The date filter limits the event list, rather than this explicitly labelled overall summary. Unknown timestamps in older recordings remain empty. The current fault list comes from the open diagnostic session.

An included recording comparison contains separate fault, freeze-frame and actuator events for A and B alongside charts and statistics. History date boundaries represent local calendar days.

![SDS Doctor 0.1.23](images/en-reports.png)

Actual running application using synthetic SIMULATION data; no vehicle test.

To report stored vehicle data, close the loaded diagnostic session and select the vehicle. Without an open session the report uses its registered identity and freeze frames from filtered history. Actuator events use the same period and complete selected event list up to the documented 10000-event limit. Stored observations are not presented as new ECU responses.
