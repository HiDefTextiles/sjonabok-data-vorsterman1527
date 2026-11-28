# Full-resolution digitisation review

This pass reread 21 source pages and produced 112 candidate grids. The published gallery continues to use the reviewed grids under `patterns/books/`. Candidates can include alternate readings of the same design or a different segmentation of the page.

[Report](report.json) records the original page viewer URL, image dimensions, previous readings, and both methods' measurements and candidate paths. The scans were accessed as full-sized JPEGs using the Internet Archive viewer's `/download/<item>/page/<page>/mode/1up` route. This review contains no page images or overlays.

The fixed-grid reader (`books/woodcut.py`) and the locally adjusted reader (`books/warped.py`) were run at native scan resolution with [Sjónabók revision b4368ee4e7b0](https://github.com/HiDefTextiles/Sjonabok/tree/b4368ee4e7b0c33dd8102c4bd26c2a6f9b82f720). Run either with `python books/READER.py PAGE.jpg OUTPUT` from that checkout. Their uncertainty fractions are reader diagnostics. Review the grid fit, motif boundaries, and ambiguous cells against the source before promoting a candidate.

[Full-resolution reread tracker](https://github.com/HiDefTextiles/Sjonabok/issues/118)
