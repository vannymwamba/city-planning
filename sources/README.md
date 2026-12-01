# Sources

| Folder | Document | Where from | Retrieved | Notes |
|---|---|---|---|---|
| `cincinnati-1925/` | Official City Plan of Cincinnati (1925), 145 pp. | user's copy (`~/Downloads/1925 Official City Plan of Cincinnati.pdf`) | 2026-12-01 | Scan; OCR with Apple Vision. `full-text.txt` has errors. PDF not copied here. |
| `denmark-2023/` | Vejdirektoratet, *Færdselsarealer for alle: Universelt design og tilgængelighed* (July 2023), 92 pp., Danish | https://albertslund.dk/media/4n5lhfp5/vejdirektoratet_2023c_faerdselsarealer-for-alle-universelt-design-og-tilgaengelighed_haandbog.pdf (a municipal mirror; verify against Vejdirektoratet's own site) | 2026-12-01 | Text layer present. |
| `singapore-ud3-2024/` | *Urban Design Guidebook: A Connected & Inclusive City* (2024), 71 pp. | https://isomer-user-content.by.gov.sg/467/34a087bb-a7bc-4128-9fd1-adc65b9c8081/UD-Guidebook-3_Connected-and-Inclusive-City_2024.pdf | 2026-12-01 | Guidebook, not the BCA code. |
| `singapore-bca-code-2025/` | BCA *Code on Accessibility in the Built Environment 2025*, 116 pp. | https://file.go.gov.sg/bca-coa2025.pdf (BCA's shortlink go.gov.sg/bca-coa2025, from BCA's Code page) | 2026-12-01 | Building code; street footpaths are deferred to LTA guidelines. |
| `ada-access-board/` | US Access Board, *ADA Accessibility Standards* (HTML text; 402, 403, 405, 406, 705 read in full) | https://www.access-board.gov/ada/ | 2026-12-01 | Public-domain US government text, converted from HTML. Not the DOJ or DOT adopted standards (they can differ). Cite by section number. |
| `prowag-access-board/` | US Access Board, *Public Right-of-Way Accessibility Guidelines* (PROWAG), chapters R1 to R4 | https://www.access-board.gov/prowag/ (`complete.html`) | 2026-12-01 | `landing-page-status.txt` holds the rulemaking timeline (final rule Aug 8, 2023; DOT adopted for transit stops Dec 18, 2024). R302 to R307, R403, R404, R406 read in full. Cite by section number. |

Not yet obtained: Vienna MA 28 *Barrierefreies Bauen im öffentlichen Raum* and *Grundsatzbeschluss Fußverkehr* (both returned HTTP 500 twice); LTA Active Mobility Design Guide.

PDFs are git-ignored (large); the extracted `full-text.txt` files are tracked. Each PDF-derived `full-text.txt` has `===== PDF PAGE NNN =====` markers (0-indexed). The two US files come from web pages and have no page markers; search them for the section number (for example `R302.4.1` or `403.3`).
