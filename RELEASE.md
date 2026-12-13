# modbus-trace-explorer Releases

## v0.8.7

**Date:** 2026-12-13
**Previous release:** v0.8.6

No feature is added or changed.

### Changed

- Built on go-modbus-capture v0.3.0 (was v0.2.2) and go-modbus-trace v0.9.14 (was v0.9.13) (go-modbus-capture RELEASE.md, v0.3.0; go-modbus-trace RELEASE.md, v0.9.14). go-modbus-capture v0.3.0 puts a memory budget on the operations that hold a whole capture (`capture.ReadAll`, `edit.Merge`, `edit.Split`, `mbcsv.WriteWide`); the explorer calls none of them, it reads and writes captures through the streaming readers and writers, so no capture is refused, and v0.3.0 writes the same bytes. go-modbus-trace v0.9.14 only moves to go-modbus-capture v0.3.0. Opening, analysing and exporting a trace are unchanged.
- The test corpus and the engine fixture are regenerated with `make golden`: they record the libraries that wrote them (`export.library`, `export.capture_library`). Nothing else in them changes, apart from the header checksum of the binary traces, which covers those tags.

---

## v0.8.6

**Date:** 2026-12-13
**Previous release:** v0.8.5

No feature is added or changed.

### Changed

- Built on go-modbus-trace v0.9.13 (was v0.9.12) (go-modbus-trace RELEASE.md, v0.9.13). v0.9.13 changes no library code: it is a release of go-modbus-trace's own CLI. Opening, analysing and exporting a trace are unchanged.
- The test corpus and the engine fixture are regenerated with `make golden`: they record the library that wrote them (`export.library`). Nothing else in them changes, apart from the header checksum of the binary traces, which covers that tag.

---

## v0.8.5

**Date:** 2026-12-13
**Previous release:** v0.8.4

No feature is added or changed.

### Changed

- Built on go-modbus-trace v0.9.12 (was v0.9.7) (go-modbus-trace RELEASE.md, v0.9.8..v0.9.12). v0.9.8 fixes the containment of a panic in a callback of a pass: a panic in the import progress callback is counted as an internal error of the file instead of reaching the engine, a panic in the event sink at a connection's opening no longer loses that connection's later transactions, and every pass closes its file however it ends. v0.9.9..v0.9.12 change no library code. Opening, analysing and exporting a trace are unchanged.
- The test corpus and the engine fixture are regenerated with `make golden`: they record the library that wrote them (`export.library`). Nothing else in them changes, apart from the header checksum of the binary traces, which covers that tag.

---

## v0.8.4

**Date:** 2026-12-03
**Previous release:** v0.8.3

No feature is added or changed.

### Changed

- Built on go-modbus-trace v0.9.7 (was v0.9.6) (go-modbus-trace RELEASE.md, v0.9.7). v0.9.7 changes no library code: its fix (GHSA-r5wr-f5hx-3jwg, terminal escape sequences from pcapng section strings in `mbtracectl info`) is in go-modbus-trace's own CLI. The explorer does not show those section strings, so it was not affected; opening, analysing and exporting a trace are unchanged.
- The test corpus and the engine fixture are regenerated with `make golden`: they record the library that wrote them (`export.library`). Nothing else in them changes, apart from the header checksum of the binary traces, which covers that tag.

---

## v0.8.3

**Date:** 2026-11-30
**Previous release:** v0.8.2

No feature is added or changed.

### Changed

- Built on go-modbus-trace v0.9.6 (was v0.9.3) (go-modbus-trace RELEASE.md, v0.9.4..v0.9.6). The three releases change no library code: they move go-modbus-trace's own tests to newer go-modbus versions and its release workflow to otfabric/.github v3.9.0. Opening, analysing and exporting a trace are unchanged, and the explorer does not depend on go-modbus.
- The test corpus and the engine fixture are regenerated with `make golden`: they record the library that wrote them (`export.library`). Nothing else in them changes, apart from the header checksum of the binary traces, which covers that tag.

---

## v0.8.2

**Date:** 2026-11-16
**Previous release:** v0.8.1

No feature is added or changed.

### Changed

- Built on go-modbus-trace v0.9.3 (was v0.9.2) (go-modbus-trace RELEASE.md, v0.9.3).
- The test corpus and the engine fixture are regenerated with `make golden`: they record the library that wrote them (`export.library`). Nothing else in them changes, apart from the header checksum of the binary traces, which covers that tag.

---

## v0.8.1

**Date:** 2026-11-16
**Previous release:** v0.8.0

No feature is added or changed.

### Changed

- Built on go-modbus-trace v0.9.2 (was v0.9.1) (go-modbus-trace RELEASE.md, v0.9.2).
- The test corpus and the engine fixture are regenerated with `make golden`: they record the library that wrote them (`export.library`), which is now go-modbus-trace v0.9.2. Nothing else in them changes, apart from the header checksum of the binary traces, which covers that tag.

---

## v0.8.0

**Date:** 2026-11-15
**Previous release:** v0.7.0

Fixes in the analysis cache, the live timeline, the time arithmetic of traces and captures, and the logs; a limits table in SECURITY.md and a clear refusal at the limits of the index. The index format changes, so every trace is analysed again the first time it is opened.

### Breaking

- **Each trace is analysed again the first time it is opened** (index format version 3: a frame reference's time is stored apart from the bit that says it is there). The cache entries of v0.7.0 are not read; they stay until eviction or "Clear cache" removes them. To keep using them, stay on v0.7.0.
- **A trace with more than 65,535 client addresses, or more than 65,535 servers and units, is refused with the error code `limit`** and a message that names the limit, and no index is kept. Before, such a trace was refused with the code `internal` and "cannot write the analysis cache", and the limit was 65,534. A caller that matched `internal` for this case matches `limit`.
- **A capture sample whose time lies after 2262-04-11 23:47:16.854775807 UTC is left out**, counted in the capture's facts (`out_of_range`) and named in the import's warning; that is the last time the timeline holds. There is no way back: such a time cannot be shown.

### Fixed

- The decompressed copy of an open gzip trace stays in the cache while the trace is open: "Clear cache" and eviction no longer remove it, also when it is larger than the cache's cap, so the detail's bytes and the exports keep working. It is removed when the trace is closed.
- A frame's time in the detail and the exports reads back as recorded, however far it lies from its row's time.
- The interval and latency histograms count every interval: the last bucket ends at the largest duration.
- The live timeline: a snapshot that a query or an address history still reads is released when its last reader is done, so the import goes on and its Cancel takes effect at once (on Windows the end of the import still waits for them).
- Opening a trace that is already open cancels its running scan or analysis and waits for it, as closing it does, so the two never write the same index (the window closes a trace before it opens another).
- The data paths of a gzip trace are set under the trace's lock while queries read them.
- Warnings in the log name no file paths; the paths are logged at debug level.

### Changed

- The cached filter results hold at most 64 MiB together, as `docs/ARCHITECTURE.md` says (the most recent is kept whatever its size); an older filter is scanned again when it is asked for again.
- SECURITY.md lists the limits of a trace, a capture and the cache, and what happens at each. The overview schema and the TypeScript types carry the capture's `out_of_range`, and the service's error codes include `limit`.
- Tests: the cancel paths are held at a fixed point by a test gate instead of a sleep; `FuzzOpen` checks invariants of the index (row counts, both orders, totals by status, time splits, frame references); `FuzzParseFilter` checks that filter text round-trips; `make fuzz` takes `FUZZ`; TESTING.md has the lifecycle contract matrix.

---

## v0.7.0

**Date:** 2026-11-14
**Previous release:** v0.6.4

Moves to go-modbus-trace v0.9.0 (was v0.8.5) and go-modbus-capture v0.2.2 (was v0.2.1). Some analysis results change; the application's own functions do not.

### Changed

- Built on go-modbus-trace v0.9.0 (go-modbus-trace RELEASE.md, v0.9.0, and v0.8.6 and v0.8.7 before it). For the application this means:
  - A response after a gap in the request direction that pairs with a request waiting from before the gap is marked uncertain (`gap_adjacent`), where it was shown as answered.
  - A read whose address range ends beyond 65535 is shown as an invalid PDU.
  - An analysis keeps at most 64 MiB of state for requests that wait for a response; past it the oldest are decided unanswered earlier. At most 65,536 interfaces and 65,536 sections of one file are read, and at most 1,000,000 flows are listed. The summary counts what a limit left out.
  - The time to analyse a trace with many IP fragments or out-of-order segments grows with their bytes, not with the square of their number.
- Built on go-modbus-capture v0.2.2 (go-modbus-capture RELEASE.md, v0.2.2). An exported MBCAP capture names these versions in its header, and a data block of an exported file ends after 65,536 samples at the latest.

---

## v0.6.4

**Date:** 2026-11-14
**Previous release:** v0.6.3

No change to the application.

### Changed

- Built on go-modbus-trace v0.8.5 (was v0.8.1) and go-modbus-capture v0.2.1 (was v0.1.0). An exported MBCAP capture names these versions in its header.
- The test corpus (`testdata/corpus/`) and the engine fixture of the frontend tests are regenerated with `make golden`: only those two versions in the export headers differ.
- CI: otfabric/engineering policy 1.6, the shared actions v3.8.0, and one pull request workflow with a single required check.

---

## v0.6.3

**Date:** 2026-11-10
**Previous release:** v0.6.2

### Fixed

- **Traces captured on the sending host keep all their Modbus traffic** (go-modbus-trace v0.8.1). With TCP segmentation offload, a capture taken on the host that sends (a SCADA or HMI client recording its own traffic) holds IPv4 packets whose total length is 0; they were dropped as `bad_header`, so the timeline showed gaps, unanswered requests or orphan responses that were not on the wire. They are now read at their captured length, as Wireshark does, and the capture facts list them under *offload* (not a problem).

### Changed

- The scan and overview schemas and the trace summary carry `tso_segments`. MBCAP exports record go-modbus-trace v0.8.1.

### Dependencies

go-modbus-trace v0.8.1 (was v0.5.1; its other changes since v0.5.1 concern `mbtracectl` only).

---

## v0.6.2

**Date:** 2026-11-06
**Previous release:** v0.6.1

### Fixed

- Detail pane: it names the row it shows (`row 946 · TID 26287`) and dims the previous row until the new one arrives, so a slow detail no longer passes for the selected row.
- Detail pane: a tab the new row does not have, such as Request after selecting a connection event, left the pane empty. It shows Summary instead.
- Detail pane: a byte selection in Raw carried over to the next row. It is dropped.
- Conversations: the view opened on the first connection while the pane showed a row of another one. It opens on the connection of the selected row, and picking another connection clears the selection.
- Filter bar: the row count kept the timeline's last count when the filter changed on another view, such as "27 rows" after Reset on Addresses. It now counts on every view.

---

## v0.6.1

**Date:** 2026-11-05
**Previous release:** v0.6.0

### Changed

- Built on go-modbus-trace v0.5.1 and go-modbus-capture v0.1.0: MBCAP exports record the go-modbus-trace version actually linked in, instead of `go-modbus-trace 0.1.0` for every version. No other change.

---

## v0.6.0

**Date:** 2026-11-05
**Previous release:** v0.5.1

### Changed

- Go 1.26 or later is required to build from source (was 1.25). `go fix` modernised the code.
- Built on go-modbus-trace v0.5.0 (Go 1.26 floor; no change in trace handling).

---

## v0.5.1

**Date:** 2026-10-31
**Previous release:** v0.5.0

### Changed

- Policy 1.2: build output in `bin/` and `release/`, a per-package coverage floor, and more tests and CI. No change in behaviour.

---

## v0.5.0

**Date:** 2026-10-30
**Previous release:** v0.4.0

### Summary

Patterns states the request rate, Addresses can show coverage as pies, and a button shows or hides the detail pane. Retransmitted requests now appear in the timeline, and invalid responses are stated as such.

### Added

- Patterns: the request rate of the selected pattern, per second and per minute.
- Timeline and Conversations: a button at the right edge shows or hides the detail pane, which until now only `D` and the View menu could do.
- Addresses: a bars/pie switch for coverage; the pies show the share of requests per address block.

### Fixed

- Addresses: "Show values" read the bytes of invalid responses as register values. It now leaves those rows out; they stay in the timeline under `flag:invalid_pdu`.
- Timeline: a read whose response breaks a rule or does not fit its request said "4 words", the count asked for. It now says `Invalid PDU`, and the Summary tab states the sizes.
- Quality: "Retransmissions" led to an empty timeline. A whole message sent again now marks its transaction (go-modbus-trace v0.4.0), unless the copy arrives after the transaction is complete; those are only counted. "Show in timeline" is offered only when rows carry the condition.

### Dependencies

- go-modbus-trace v0.3.0 → v0.4.0.

---

## v0.4.0

**Date:** 2026-10-30
**Previous release:** v0.3.1

### Dependencies

- `go-modbus-trace` v0.1.1 → v0.2.0.

---

## v0.3.1

**Date:** 2026-10-29
**Previous release:** v0.3.0

## Summary

Dependency update for serial Modbus devices: go-serial v0.1.8 fixes two POSIX serial I/O bugs. No command or flag changes.

### Dependencies

- go-modbus-trace v0.1.0 → v0.1.1 (go-modbus v1.7.2, go-serial v0.1.8).

### Fixes (from go-serial v0.1.8)

- `Write` no longer loses data when the serial port's output buffer is
  full. It used to return a short count with a nil error (or `n == -1`
  with `EAGAIN`); it now blocks until every byte is written.
- `Read` works when the port's file descriptor is 1024 or higher. It used
  to return a spurious `io.EOF` at once.

### Other

- Security contact is security@otfabric.io.

---

## v0.3.0

**Date:** 2026-10-18
**Previous release:** v0.2.0

## Summary

A README that shows what the Explorer is for, with a two-minute demo and screenshots made from the application itself, and go-modbus-trace at its release v0.1.0.

## Changes

### Added

- **A README about what the Explorer is for**, with a two-minute demo video and screenshots: finding what goes wrong between a Modbus client and its devices, and exporting real traffic to replay as a simulated device.
- **A demo trace** in the test corpus, `realistic/site-diagnosis.pcapng`: a site with the usual problems (slow meters behind an RTU gateway, an offline unit, duplicate polling, a 4x-offset register, a refused write, a connection reset).
- `make demo-server` and `docs/media/record-demo.mjs`, which make the screenshots and the video from the application itself.

### Changed

- go-modbus-trace is required as its release v0.1.0 instead of a pseudo-version of the same commit: the code is unchanged, but the version recorded in the cache and in exports is now `v0.1.0`, so traces opened before are analysed again once.

---

## v0.2.0

**Date:** 2026-10-18
**Previous release:** v0.1.0

## Summary

Opening `.mbcap` captures with the views (R24), the timeline while the analysis runs, a test corpus, and smaller improvements.

## Changes

### Added

- **Open MBCAP captures** (R24): `.mbcap`, `.mbcap.jsonl` and `.mbcap.csv` open read-only, by themselves, without a Flows step. The samples are the timeline (the target as the device, the stream as the connection), each decoded in the detail pane; Devices, Conversations (streams), Patterns, Addresses with the value history of an address, and Quality with the capture's own facts (producer, tick, start, provenance, change-only, a missing end or a cut file) work as for a trace. Captures have no exports and no frame numbers. On macOS, `.mbcap` files open with the application.
- **The status bar shows running exports and address histories** with their progress and a Cancel button, the cache's size, and the time zone offset of local time. An export can continue in the background ("Continue in the background" in the Export dialog); the status bar says when it finishes.
- **The detail pane can be resized**: drag its left edge, or focus the edge and use the arrow keys (Shift for larger steps, Home and End for the limits); double-click restores the default. The width is remembered.
- **The timeline appears while the analysis runs**: the rows analysed so far can be scrolled, filtered, sorted and opened in the detail pane, and the views show them, with a banner giving the progress and Cancel; the timeline grows in place and is complete at the end. Exports wait for the end. The analysis stays above R21's 50 MB/s (66 MB/s at a million transactions).
- **A test corpus** in `testdata/corpus`: realistic traces and captures (a plant, a ring buffer, a gateway, every function code; also for screenshots and demos), hard but valid input, and broken files, each with how the application must take it, checked by the engine tests, a fuzz test and the built application in CI.

### Fixed

- **A rare crash when a trace was closed, or a capture imported again, while the window was still reading it** (for example opening another file during a page fetch): the index was unmapped under the query. Found by running the test corpus through the built application in CI.

### Changed

- **A capture damaged after its first samples, and a gzip trace that ends early, open with what could be read** and a warning, as a cut trace already did; before, both were refused.
- CI uploads the frontend's test coverage to Codecov as well (flag `frontend`), next to the Go coverage (flag `unittests`).

---

## v0.1.0

**Date:** 2026-10-16
**Previous release:** none (first release)

## Summary

The first release of the Modbus Trace Explorer: open a pcap or pcapng trace, confirm its Modbus/TCP flows, and read the traffic as a timeline in Modbus terms, with views per device, connection, poll pattern, address and capture quality, a detail view down to the bytes and the packets, and exports to MBCAP (for `modbusctl server replay`), CSV, JSON Lines and pcapng. Read-only and offline: it never captures, never talks to a device and opens no network connection.

## Changes

### Added

- **Opening** (R1–R3): File → Open, Open Recent, drop on the window, "Open With", the command line; pcap, pcapng and gzip; several files as one trace in the order of their first packets. A scan proposes the Modbus flows and server ports (Flows step); the analysis goes into a columnar index in the cache directory, reused when the trace is opened again. A gzip trace's decompressed copy lives only while the trace is open.
- **Timeline** (R5–R7): request and response as one row, connection events, gaps and resyncs; local, UTC or relative time; time or latency order; filters as chips, a text grammar (`unit:1 fc:3 status:exception addr:holding/4096-4160 from:+15m`) and filter controls; go to time or frame; next or previous row of a connection. The detail pane: the transaction in words, the fields with their byte ranges, the hex dump (select bytes, copy as hex or as a C or Python byte string), the packets with Wireshark filters, notes and the MBCAP decision.
- **Views** (R8–R12): Devices (exact latency quantiles), Conversations, Patterns (interval, jitter, changed answers, static/slow/noisy), Addresses (coverage of what was read and written, the value history of one address with writes marked), Quality (every library counter with its meaning) and the capture facts.
- **Exports** (R13–R16): MBCAP (binary, JSON Lines, CSV) with a live preview of what is written and why the rest is not, the library's report, and the replay commands; the timeline as CSV or JSON Lines; a pcapng sub-trace of chosen connections. Every export runs through the library, can be cancelled, and is written atomically.
- **Settings** (R20): time display, extra server ports, 1-based address labels, the cache's size limit and "Clear cache", "Clear recent files". Help → About with "Copy diagnostics" (no paths, no addresses).
- **Native menu** (File, Edit, View, Help) and the window size kept between runs.
- JSON Schemas for every Service DTO in `docs/schema/`, checked against the engine's output and against the mock the UI is tested with.

### Measured

At 1,000,000 transactions on an Apple M1: import at about 80 MB/s end to end, the index about a third of the trace, timeline pages under 1 ms and new filters in milliseconds, the views in 0.1–55 ms. An address history reads about 12,500 points a second.

### Built with

go-modbus-trace (pseudo-version of 2026-10-15), go-modbus-capture v0.0.2, Wails v3.0.0-beta.29.

### Not in this release

- Code signing, notarization, installers and Linux packages: the builds are unsigned archives (see the README for Gatekeeper and SmartScreen).
- Opening `.mbcap` files for inspection (R24): planned for v0.2.
- The WebView checks on Windows and Linux were run by CI's smoke test, not by hand.

---
