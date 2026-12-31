# Fault memory

[Wiki](Home.md) · [Deutsch](DE-Fehlerspeicher.md) · [Previous: Live data](EN-Live-data.md) · [Next: Freeze frames](EN-Freeze-frames.md)

## Distinguish the latest response from history

**Fault memory** shows both the latest valid DTC response and the session's earlier reports. **No DTC response** means the fault state has not been confirmed. Only a valid empty response may establish “No faults reported.” ECU identification or live readings do not substitute for a fault query.

A code is shown with its status, category, qualifier and available definition. **Current**, **Past**, **Pending (check profile)** and **Unclassified** follow the existing SDS status rules. H/L is not automatically interpreted as an electrical cause. An unknown code remains unknown, and a report alone does not prove that a component is faulty.

History is grouped by ECU, session segment and code. Selecting a fault displays status variants, first/latest occurrence, counts and linked freeze frames. Filters affect presentation rather than deleting recorded evidence. **Not reported again** does not prove a repair succeeded. Without a current response, history remains historical evidence.

## Reading and freeze frames

A supported live session reads fault memory approximately every two seconds. A separate experimental read variant exists for the exact **C90 ECU 32920-10F1**. It is tried only after valid live data. A missing, rejected or malformed response stops further C90 DTC attempts for that session segment; the application does not claim that memory is empty.

A freeze frame is linked only when ECU, session and explicitly reported fault code match. See [Freeze frames](EN-Freeze-frames.md). Message order alone does not establish the physical cause.

## Experimental C90 clear function

Clearing is restricted to the exactly identified **C90 ECU 32920-10F1** and has not been physically validated on the vehicle. Other profiles receive no generic clear permission. Requirements include:

- An active matching live connection, fresh engine-off/gear-zero readings and a valid current DTC response containing faults.
- No active workshop test, unresolved reset state or existing clear request.
- Explicit user confirmation.
- Successful local archiving of the diagnostic export in the `DTC-Archiv` subfolder of the displayed recording location, plus active live recording before the request.

The fault state and live conditions are checked again before the one-shot attempt. Fault memory is independently read afterwards. **Only an exact positive ACK together with a valid empty follow-up response confirms clearing.** An ACK while faults remain does not establish an empty memory. A timeout or communication loss produces an unconfirmed result, without automatic retry. Previously captured fault history is retained.

Archive the diagnosis first and follow repair/workshop requirements. Do not bypass missing conditions by manipulating profiles, raw data or settings. An archived export is more useful for reporting a problem than repeated clearing.

## Screenshot

![Recorded fault-memory view](images/en-fehler.png)

*Fault view of the running C# application SDS Doctor 0.1.23, English: WebView2 CapturePreview from the production WinForms MainWindow using Fixed WebView2 159.0.4402.78. The source is the synthetic file “SIMULATION - GSX-R750 K9 - APS Fehler.SDS”. Faults and snapshots demonstrate software behaviour, not a new vehicle test.*

---

[Wiki](Home.md) · [Deutsch](DE-Fehlerspeicher.md) · [Previous: Live data](EN-Live-data.md) · [Next: Freeze frames](EN-Freeze-frames.md)

## Development status 0.1.23 (not yet accepted)
Identical faults are grouped across reconnections by ECU, code and description variant. Original session groups, status bytes and freeze-frame associations remain available. Counts represent queries reporting the fault. A fault that is no longer reported remains in history. The new plain-text catalogue improves descriptions; generic Suzuki C-code candidates are not vehicle-specific confirmations. A fault code alone does not prove component failure.

## P0130 and P0135 mappings

DTC correction, 31 December 2026: the unsupported P0135 → C45 candidate mapping was removed. P0135 → C44 and the model-dependent P0130 → C44/C45 candidates are retained. P0135 identifies the oxygen sensor heater circuit, bank 1 sensor 1; P0130 identifies the corresponding sensor circuit. Generic C-code candidates do not replace confirmation for the specific ECU.
