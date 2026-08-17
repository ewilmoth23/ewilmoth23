## Ethan Wilmoth

Twelve years running technical projects in heavy construction, energy, and surveying. Now building data and analysis software.

Taylorsville, North Carolina. Open to business analysis, program and portfolio management, or technical delivery work, remote or on-site near Hickory.

---

**[Glassbox](https://github.com/ewilmoth23/glassbox)** · real-time intelligence and data fusion · 76,564 lines · 1,088 tests · in production

Fuses forty live feeds (vessel AIS, aircraft ADS-B, satellite orbits, NASA fire and space weather, GDELT, SEC EDGAR, OFAC and EU sanctions, NOAA weather) into Postgres with PostGIS, TimescaleDB and pgvector, then runs thirteen correlation algorithms to derive events like dark ships, loitering, and sanctioned port arrivals.

The part worth reading: I audited all thirteen algorithms instead of trusting them. Receiver downtime turned out to be indistinguishable from a vessel deliberately going dark, putting the dark-ship false-positive rate at 99.6 percent. I withdrew 12.07 million historical false positives, corrected six algorithms, and added cohort suppression so it could not recur. Also broke three unmaintainable modules into proper packages, cutting each by roughly 95 percent with the test suite green at every step.

**[Meridian](https://github.com/ewilmoth23/meridian)** · surveying and geodetic suite · 29,908 lines · 523 tests

Least-squares network adjustment with covariance matrices and error ellipses, datum transforms across NAD27, NAD83 and WGS84 via NADCON5, HARN, GEOID18 and VDatum. Hexagonal architecture with a domain core that performs no I/O; instrument drivers (Leica, Trimble, Sokkia, Nikon), CAD, GIS and point-cloud adapters are all plugins. Property-based tests under Hypothesis cover geometric invariants like traverse closure.

**[RepoLens](https://github.com/ewilmoth23/repolens)** · sandboxed analysis of untrusted repositories · 20,083 lines · 288 tests

The quickest one to evaluate. DNS-pinning HTTPS egress proxy with hooks, credential helpers, LFS smudge and non-HTTPS schemes disabled. Archive extraction guarded against traversal, symlinks, expanded size and compression ratio. Six services on Docker Compose with a dedicated egress service and an isolated worker network. Secret detector with a should-fire and should-not-fire corpus and measured per-rule precision.

**[GroundedPDF](https://github.com/ewilmoth23/grounded-pdf)** · document Q and A with page-level citations · 13,986 lines · 107 tests

Answers cite the page they came from, and unsubstantiated citations get downgraded rather than passed through quietly. Running it against its own corpus surfaced two real bugs, both root-caused and fixed.

---

**Build with** Python · SQL/PostgreSQL · PostGIS · TimescaleDB · TypeScript · Rust · Docker · pytest · GitHub Actions · Cloudflare Workers · Tauri

**Came from** AutoCAD Civil 3D · Trimble Business Center · HYPACK · Global Mapper · Bluebeam · Microsoft Project · LiDAR · GPS · ground penetrating radar · multibeam and single-beam bathymetry

**Before software** Weeks Marine 2014 to 2021, engineering and quality control on multi-million-dollar dredging and marine construction contracts. Sixty-plus people across eight-plus active sites, three years of QC on survey deliverables with full contract compliance and no rework charges. SGC Engineering, Encompass Energy, ESP Associates and Dewberry, 2021 to 2026.

Reach me at ethancolewilmoth@gmail.com
