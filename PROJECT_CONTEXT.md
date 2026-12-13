# Aviation Weather plugin: shared project context

Last reviewed: 2026-12-13. Maintain this concise record of durable decisions and current state; verify release and working-tree state against Git when starting work.

## Release baseline

- Published release: [v1.2.1](https://github.com/e2jk/omarchy-aviation-metar-plugin/releases/tag/v1.2.1), version-bump commit `aa3b897`: Qt 6.12 / Omarchy 4.5–4.6+ compatibility fix, flagged by the marketplace's static compatibility check. The previous feature release was v1.2.0 (`0ef9d12`).
- Both releases passed 233 tests with 100% line, branch, and function coverage for `Model.js`.
- This repository is `e2jk/omarchy-aviation-metar-plugin`, default branch `master`, plugin id `metar-taf`. It is published on the Omarchy plugin marketplace.

## Architecture and behavior

- `BarWidget.qml` handles bar letters and interaction; `Panel.qml` owns fetching and popup state; `Model.js` holds dependency-free parsing, formatting, decoding, and validation helpers.
- The bar uses V/M/I/L flight-category letters. Its tooltip shows each configured airport's full raw METAR, without an added airport-code prefix. Keep stale/missing-data indicators explicit.
- The popup defaults to raw reports. METAR explanations come from the API, not our former handwritten METAR narrative decoder. `decodeStyle` can put the explanation first; the alternate view appears on hover. The provider's redundant raw-report `Text:` line is omitted from the displayed/copied explanation.
- TAF is displayed raw, retaining provider-supplied line breaks and indentation, without an extra TAF heading. Its hover uses our local TAF decoder because the API has no decoded TAF format.
- Clicking either report copies that airport's raw METAR, decoded METAR, formatted raw TAF, and decoded TAF together. Missing products/explanations get explicit unavailable messages.
- Separate responses can straddle an observation update or TAF amendment. Only pair decoded/formatted text with its matching JSON report: exact raw METAR equality, or raw TAF equality after whitespace normalization.
- Freshness uses the observation's own time, independently of fetch success. Preserve offline retries, suspend/wake refresh, and rejection of superseded results.
- Parse visibility from raw reports to avoid the API JSON field's lossy statute-mile buckets. Wind stays in knots and cloud heights in feet; the unit setting controls the structured temperature, visibility, and altimeter stats. API-decoded prose retains the provider's units.
- The obsolete `showStationNameInTooltip` setting was removed in v1.2.0.
- Qt 6.12 adds its own `Color` type that shadows the shell's palette singleton. QML must `import qs.Commons as Commons` and write `Commons.Color.*`, never bare `Color`; the bare form evaluates to undefined at runtime. Bare `Style` is still fine. The marketplace's static check flags any bare `Color.` reference.
- `barWidget.defaultSection` is `centerEnd` (beside the clock). Omarchy ≥ 4.5 accepts it, and the shell maps a manifest's `center` to the same place anyway.
- `/usr/bin/qmllint` on the dev machine is an old Qt 5 binary that can't parse typed functions. Use `/usr/lib/qt6/bin/qmllint`, as `scripts/run-qmllint.sh` does. `omarchy agent look plugin <dir>` renders the bar widget and reports runtime QML errors. Its Panel `... of null` errors are harness noise, because no `bar` is supplied.

## Verified API constraints

Official schema: <https://aviationweather.gov/data/schema/openapi.yaml>. These details were checked against the schema and live responses during v1.2.0 development; recheck if the API changes.

Every request batches all configured airports in one comma-separated `ids` parameter. With TAF enabled, a refresh makes four requests:

| Endpoint | Format | Purpose |
|----------|--------|---------|
| `/api/data/metar` | `json` | Raw METAR, category, structured popup fields |
| `/api/data/metar` | `decoded` | Provider's METAR explanation, including the raw observation for matching |
| `/api/data/taf` | `json` | Forecast periods needed by the local TAF decoder |
| `/api/data/taf` | `raw` | Provider-formatted raw TAF with real newlines |

Disabling TAF skips both TAF requests. Do not collapse these requests at the expense of readability or decoded TAF hover:

- `taf?format=decoded` returned HTTP 400, `Invalid value for format`.
- `metar?format=json&taf=true` adds only `rawTaf`, not the TAF forecast-period fields used by our decoder.
- `metar?format=decoded&taf=true` returned decoded METARs without TAFs.
- JSON's `rawTAF` is a single line; the raw-text TAF endpoint preserves change-group newlines. An earlier assertion that all raw TAF responses were single-line was incorrect.

## Local development and upstream shell work

On the development machine used for v1.2.0, `~/.config/omarchy/plugins/metar-taf` links to this checkout and the running shell uses `~/devel/omarchy/shell`. Verify these paths before assuming another environment has the same setup. Local airport overrides belong in `shell.json`, not the shipped defaults.

The shell's shared bar tooltip lost its bottom border for a multiline METAR tooltip at 125% scale. This is an Omarchy issue, not a border drawn by this plugin:

- Existing issue: <https://github.com/omacom/omarchy/issues/10084>.
- Tested upstream approach: <https://github.com/omacom/omarchy/pull/13483>. Reserve `2 * Style.spacing.hairline` around the popup and anchor the border surface inside that margin. Merely sizing the background to the window did not fix this reproduction.
- Local Omarchy checkout includes `cb10e1222` (Ethernet toggle), followed by `2e8314c74` (tooltip border fix). These are separate from this plugin's Git history.
- Successful verification was reported at <https://github.com/omacom/omarchy/pull/13483#issuecomment-6800134774>. Check upstream status before duplicating that work.

Plugin reload commands have previously failed to refresh cached QML/JS reliably. Full shell restarts loaded the changes. Use supported restart commands and never defeat their lock-screen safeguards.
