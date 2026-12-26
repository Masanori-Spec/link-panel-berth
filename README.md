# LinkPanelBerth 1.0

[配布ZIPをダウンロード](./LinkPanelBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Vector N-up proof sheets with working local PDF navigation.**

Arrange pages of a simple trusted PDF into smaller panels on larger sheets while retaining links between them. A link to an entire original page becomes a link that fits its panel; a link to a rectangle or explicit point follows the transformed position. The original PDF stays unchanged.

## Try the synthetic examples

Python 3.10+ and pypdf 6.21.4. No service, API, account or network at runtime. Install the listed free dependency from a trusted package source if needed.

    python -m pip install -r requirements.txt
    python link_panel_berth.py inspect examples/case00/source.pdf
    python link_panel_berth.py build examples/case00/source.pdf examples/case00/plan.json my-proof

Open my-proof/panels.pdf in your PDF viewer. The three small colored rectangles on each panel are local link regions. Case06 also has selectable text. The artwork is original synthetic geometry. Output folder must be new. report.json records source/output SHA-256, each panel matrix, annotation and target. An unsupported input results in HOLD and a report, without a candidate PDF.

## Layout plan

The inspect command prints CropBox, rotation, annotation count and a two_up_template (half-scale, 12 pt gutters). Copy just the template value into a new JSON file and adjust if needed. Source SHA-256 binds the plan to the exact source. Build performs compatibility checks.

    {
      "source_sha256": "<SHA-256 from inspect>",
      "sheets": [
        {
          "size": [420, 300],
          "panels": [
            {"page": 2, "origin": [12, 12], "scale": 0.5},
            {"page": 1, "origin": [212, 12], "scale": 0.5}
          ]
        }
      ]
    }

Units are PDF points (1/72 inch), origin is lower-left in output sheet; page is 1-based. Original clockwise Rotate is applied before uniform scale. Each source page must appear exactly once; reorder/group pages freely. Interior panel overlap and out-of-sheet placements are held. Touching boundaries are allowed, but clicking exactly on shared boundaries may behave differently by viewer. Panel size uses rotated CropBox. Template is null if sheet size would exceed limit.

## Scope

- 1–256 pages/sheets, source ≤128 MiB. Geometry inputs finite, at most three decimals, absolute value ≤100,000; dimensions ≤14,400 pt, scale 0.01–100. PDF writer number serialization checked against rational result to 0.000001 per number; not a rendering precision guarantee.
- UserUnit=1, CropBox within MediaBox, Rotate a multiple of 90°. Original decoded content and resources in a Form XObject clipped to CropBox. Page-level transparency groups and unsupported page/catalog attributes held.
- Invisible rectangular Link annotations or convex counterclockwise QuadPoints within Rect. Rect inside CropBox, no overlapping interiors. Zero border, no appearance, flags 0 or 4, supported highlight modes. Direct Dest or simple GoTo action referencing a page in same document. Both representations retained; new annotation object IDs/page references created.
- Fit → FitR for full destination panel; FitR → transformed rectangle; XYZ explicit in-crop point and positive zoom → transformed point and original zoom / destination scale. This preserves intended content magnification in the PDF model; actual viewer scrolling, zoom limits and fit policies differ. Null coordinates, zero/null zoom, FitH/FitV/FitB and other modes held.
- Named destinations, outlines, external actions/URI, widgets, visible annotations, tags, layers, forms, encryption, catalog actions and unusual attributes held. Document info, metadata, and viewing preferences are not copied; unsupported keys held. Annotation color is not copied (visible borders excluded).
- New navigation-oriented derivative, not a full-fidelity PDF editor, accessibility transformer, sanitizer or redactor. Clipped content/resources can still be recovered or extracted. Do not use to remove confidential material. Trusted local PDFs only; malicious PDF parsing is not guaranteed safe. No external link following.
- GUI clicks, Acrobat/Preview/browser viewers, complex real PDFs, color management, tagged PDF and PDF/A certification not tested. Verify in your actual viewer. Poppler API exposes rectangular link mapping, not QuadPoints hit-testing; QuadPoints coordinates verified structurally.

## Verification

Install optional test dependencies and existing Poppler CLI and GLib library, then use new output folders.

    python -m pip install -r requirements-test.txt
    python -B tests/test_oracle.py --output oracle-check
    python -B tests/native_poppler.py --output native-check
    python -B tests/compare_baseline.py --output baseline-check

- Independent raw-PDF generator, complex-coordinate oracle and MuPDF raw object inspection: 240 cases, 960 source pages, 2,880 local links, 11,904 transformed QuadPoints vertices, 32 holds. Form stream bytes, BBox, drawing matrices and destination page references checked.
- Poppler GLib 25.03.0 resolves all 144 routes in 12 actual PDFs, including link rectangles, FitR rectangles and XYZ point/zoom. MuPDF high-level mapping resolves all 144 pages/regions/points but reports zero rather than supplied positive zoom on all 48 XYZ links. Raw PDF destination values and Poppler values are correct; this is a consumer-interface difference, not a GUI claim.
- Composed 24 output sheets compared with independently rendered original panels at matching scales: MuPDF 1.26.6 matches all 1,065,192 RGB pixels; Poppler CLI 26.05.0 differs at 5,202 pixels by at most 2/255 per channel. Six cases also checked live text. Limited synthetic tests, not general visual identity.
- Existing pypdf 6.21.4 merge_transformed_page with the same placement matrices on six PDFs: all 72 copied local destinations refer to objects outside output page tree; Poppler GLib exposes 72 mappings but zero valid output-sheet targets. This is the measured baseline, not a claim about all PDF tools.
- verification/ contains machine-readable results; examples/ contains two complete source/plan/candidate/report sets and native previews.

## Primary references and distinction

- [ISO 32000-2 interactive-feature errata](https://pdf-issues.pdfa.org/32000-2-2020/clause12.html)
- [pypdf cropping/transformations and N-up example](https://github.com/py-pdf/pypdf/blob/main/docs/user/cropping-and-transforming.md)
- [pypdf internal link issue #3290](https://github.com/py-pdf/pypdf/issues/3290): local behavior independently reproduced above.
- [PyMuPDF show_pdf_page](https://pymupdf.readthedocs.io/en/latest/classes/page/inserting.html): vector page placement without copying links, widgets or annotations.
- [Poppler GLib action/destination API](https://poppler.freedesktop.org/api/glib/PopplerAction.html) and [page link mapping](https://poppler.freedesktop.org/api/glib/poppler-Poppler-Page.html).

N-up layout and annotation transformations already exist. LinkPanelBerth builds an explicit placement map and rebuilds the destination as well as clickable location. No novelty, patent, comparative completeness or commercial-demand claim.

MIT. See LICENSE and README.ja.md.
