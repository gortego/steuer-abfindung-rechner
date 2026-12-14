# German tax and net-income comparison tool

A self-contained, single-file HTML calculator for comparing the annual tax,
social-insurance and private-insurance burden of two parents in Germany under:

- **Einzelveranlagung** — individual assessment using the *Grundtabelle*
- **Zusammenveranlagung** — joint assessment using the *Splittingtabelle*

The user interface and all results are in German, apart from the small
`by gortego` credit at the bottom of the page. The browser title and page
heading are `Abfindung, Steuerlast & Netto`. The favicon is an inline teal
rounded square with a white euro sign, so no external icon file or request is
needed. This document is in English.

## Scope and limitations

A visible German notice at the top of the page states that the page is **not
tax advice** (`KEINE Steuerberatung`) and is only a simplified comparison
estimate. The model is intended for couples where the partners are in ordinary
social-insurance employment or have a Minijob (no self-employment), or where a
partner is explicitly marked as voluntarily insured in statutory health
insurance with a separate contribution base. The checkbox
**Zusammenveranlagung ist möglich** enables joint assessment; when it is unticked
the app hides Partner #2, contributes zero for that partner, calculates only
individual assessment and removes visible Partner #2, `P2`,
`Zusammenveranlagung`, `Splitting` and `Haushalt` wording from outputs. The
notice also names exclusions: company pensions and
capital income as an automatically detected KV/PV contribution base,
wage-replacement benefits outside the modelled grouped § 32b benefits, and cases
where the Kindergeld/Kinderfreibetrag Günstigerprüfung would change once the
Abfindung is included. When joint assessment is enabled, both assessment modes
are calculated and the better one is used, so the notice is essential for
interpreting the results.

## Files

| File | Purpose |
| --- | --- |
| `config.ini` | Single source of truth for defaults, limits, tax parameters, states, colours, chart geometry and notes. |
| `index.html` | The complete application. Open it in a browser; no server or runtime dependency is required. It contains the embedded config and tax tables. |
| `tabelle/*.pdf` | Fourteen source tax tables in 1,000 EUR steps for 2021–2027 (Grundtabelle and Splittingtabelle for each year). Needed only for the build/verification steps, not at runtime. |
| `tools/generate_config.py` | Build-time helper that embeds `config.ini` as `const CONFIG` into `index.html`. |
| `tools/generate_tables.py` | Build-time helper that extracts all PDF tables from `tabelle/` and generates the two clearly labelled 2028 projection tables into `index.html`. |
| `tools/verify_calculation.py` | Build-time helper that verifies the embedded tables against the PDFs in `tabelle/` and checks both projections. |
| `REQUIREMENTS.md` | Complete, human-readable list of all product requirements. |
| `AGENTS.md` | Agent/skills file: working rules, build commands and verification checklist. |

## Usage

1. Open `index.html` in any modern browser.
2. Select the tax year — `2025` and `2026` (final values), `2027` (draft
   government proposal) or `2028` (prognosis, not official values) — then enter
   both gross annual salaries (or drag the sliders underneath them), the number
   of children and the federal state. Historical tables from 2021–2024 are not
   selectable; they appear only in the timeline chart. Number
   fields accept negative annual income down to `-1,000,000 EUR`; the sliders
   remain at `0`–`150,000 EUR`. Untick **Zusammenveranlagung ist möglich** when
   joint assessment is not available; this hides all Partner #2 inputs and
   chart sliders, hides the 3D surface and joint/compare outputs, reduces the
   heatmap to the Partner #2 = 0 row, and removes visible joint-mode wording.
   The result tables then contain only **Position** and **Partner #1**, with
   Kindergeld and the full net shown in that column. Saved hidden values are
   preserved.
3. Choose one insurance mode per partner with the radio buttons: **GKV –
   pflichtversichert (Arbeitnehmer)**, **GKV – freiwillig versichert** or **PKV
   – privat versichert**. For voluntary GKV, expand **Erweiterte Annahmen**: the
   annual KV/PV contribution base has an **Auto** checkbox to its right. With
   Auto on (the default), the base always follows that partner's current gross
   salary plus any active Minijob gross, capped at the KV/PV contribution
   ceiling, and the field is read-only. In every chart sweep the Auto base is
   derived from each sampled salary, so dragging the current gross marker moves
   only the marker and does not rebuild the curves, break-even or worst case.
   Untick Auto to enter your own value from
   the Bescheid instead. For PKV, enter the monthly private premiums, employer
   subsidy and children covered. There is no automatic detection of voluntary
   GKV. If a partner has a Minijob, choose **Kein Minijob**, **Pauschal
   versteuert** or **Individuell versteuert** in the Minijob row and enter the
   annual gross amount. For the pauschal option, the **Befreiung von der
   Rentenversicherung** checkbox removes the separate employee pension
   contribution. A Midijob has no separate input: enter its wage in the
   gross-salary field; the Übergangsbereich is derived automatically from the
   monthly gross (see **Midijobs (Übergangsbereich)** below).
4. Tick the church-tax checkboxes where applicable.
5. Enter an optional one-off **Abfindung** for either parent (0 = none).
6. Optional: in **Erweiterte Annahmen** change the GKV supplementary rate or
   state whether all children are under 25.
7. Optional: use **Steueroptimierung im Abfindungsjahr** to enter real,
   documented expenses and income for each partner: donations, rental losses
   and profits, business losses, interest income and grouped tax-free wage
   replacement payments. Each field explains how its maximum is calculated and
   shows the concrete Höchstbetrag inline; the callout below the fields lists
   the applied amounts and formulas as bullet points. Donations, rental losses,
   rental profits, business losses and interest are never split 50/50.
8. Acronyms such as PKV, GKV, KV, PV, RV, EStG and zvE are underlined with
   dotted lines; hover or focus them to see their German meaning.
9. All results update automatically as soon as any input changes; there is no
   separate calculate button.
10. Optional: click **speichern** to store the current inputs, optimization
   amounts and the selected dark/light design as new defaults in this browser.
   They are loaded on the next run. This uses local browser storage only;
   `config.ini` and the single HTML file are not modified. The ☀️/🌙 button in
   the header switches between the funky dark and light designs immediately;
   light is the built-in default. The button shows the design it switches to,
   and a toggle also updates the saved theme so it survives a reload. Clearing
   site data restores the built-in light default.
11. Optional: click **PDF herunterladen** in the header, immediately left of the
    light/dark toggle. The app writes a complete German A4 landscape report as
    real PDF text and vector graphics and downloads it directly as
    `Abfindung-Steuerlast-Netto-<year>-<date>.pdf`; no print dialog opens. Text,
    table content and chart labels are selectable, and plots keep their exact
    SVG colours as vector paths. The report contains every current input
    (including hidden conditional fields), all hints and comments, all result
    panels, expanded calculation details and every SVG chart. The embedded
    generator needs no runtime library or network request. The original details
    state and window title are restored after the download. Manual browser
    printing still uses the light print stylesheet.

The built-in defaults are tax year 2026, gross salaries of `50,000 EUR` for
both partners, one child, federal state NW, **GKV – freiwillig versichert** for
both partners with Auto bases following their salaries, no church tax, joint
assessment enabled, Partner #1 Abfindung
`100,000 EUR` and Partner #2 Abfindung `0 EUR`. Both partners start with
**Kein Minijob**, `0 EUR` Minijob gross and no pension exemption. All
optimization amounts and voluntary-GKV contribution bases default to `0 EUR`,
the **Auto** option for both voluntary-GKV bases is on, and the built-in theme
is light. Saved browser
values override these defaults; old saved PKV checkboxes migrate as
`true` → PKV and `false` → GKV pflichtversichert, and the former household
donation/rental-loss/business-loss values are split evenly between the two new
per-partner fields when no per-partner value was saved. Click **speichern**
again or clear this site's data to apply the built-in values.

The KV-Vorauszahlung cap is always `3 ×` the modelled own KV/PV contributions
in the selected tax year. For statutory employees it is based on gross salary
plus any taxable Minijob gross, for voluntary statutory insurance on the entered
contribution base (Auto follows salary plus active Minijob gross), and for PKV
on the private premium limited to the statutory-equivalent amount. The
Steueroptimierung callout lists the clamped amount and the formula behind each
cap as bullet points.

Results are shown as:

- a household summary explicitly labelled as **without the one-off severance**;
  the severance-inclusive net is in the **Abfindung** tab,
- detailed tables for both assessment modes with columns **Partner #1**,
  **Partner #2** and **Beide (Haushalt)** — the last column is the sum of
  both partners; child benefit is shown there only. In single mode these tables
  have only **Partner #1**, and that column includes Kindergeld and the full net.
- a direct comparison table,
- a dedicated **Abfindung** tab with a six-column household matrix
  (individual/joint × without severance / with severance / with severance plus
  Fünftelregelung), expandable per-parent detail tables and its own chart,
- in joint-assessment mode, nine SVG charts in the charts card:
  1. where the gross income goes (salary plus Minijob gross, social
     contributions, taxes, net pay, child benefit), with dashed reference lines
     at the gross-income levels for comparison,
  2. a heatmap of the best absolute household net across both salaries, with a
     crosshair at the current inputs, four linked gross/Abfindung sliders placed
     between the compact net curve and the map, hatching to show which assessment
     mode wins, and a readout of all four annual net figures
     (individual/joint × with/without Fünftelregelung); the tooltip and crosshair
     label show the Nettoquote (net divided by salaries, Minijob-Bruttos and
     Abfindungen) and the separate baseline-relative quote, while purple
     dashed/red dotted lines mark break-even and worst case,
  3. the same absolute net as a 3D surface over both salaries, with the best
     combination and the current input marked, break-even and worst-case ridges
     drawn across both salaries, and its own four linked sliders for both gross
     salaries and both Abfindungen,
  4. a 2D view of household net versus the salary of Partner #1 in the
     Abfindung year, with independent gross sliders for both partners, four
     net curves (Einzel/Zusammen × mit/ohne Fünftelregelung, all with the
     Partner #1 salary), two dashed "Abfindung only" baselines and a red band
     (up to the break-even) where working *reduces* net income. Solid curves
     use the Fünftelregelung, dash-dot curves do not. A purple dashed line
     marks the break-even, a red dotted line (plus a horizontal red dashed
     net-level line) the worst case, and black dashed guides follow the two
     best current points to the Y axis. A bracket shows the net difference from
     the worst case to the break-even; its `Differenz` / `Worst case →
     Break-even` label sits in the right margin and is connected to the bracket
     by a dashed arrow. Break-even and worst-case salary labels
     sit above the plot; `Einzelveranlagung ohne Gehalt`,
     `Zusammenveranlagung ohne Gehalt` and `Worst case Netto` sit in the right
     margin with short leader lines, so the
     labels do not cover the curves. In single mode only the individual baseline
     is shown.
     Break-even, worst case and gap are on separate lines in the callout; the
     highlighted key takeaway compares current net with "ohne Gehalt" (red below
     break-even, green above),
  5. a compact **Absolutes Netto** curve with a taller `Bestes Netto/Jahr` Y axis
     (150 px plot height), break-even and worst-case labels above the plot,
     `Ohne Gehalt` and `Worst case Netto` labels in the right margin, a red/green
     label for the current comparison with "ohne Gehalt", and four linked sliders
     for both gross salaries and both Abfindungen,
  6. individual vs. joint assessment,
  7. household net income as the gross salary of Partner #1 varies,
  8. approximate marginal tax rates for the Grund- and Splittingtabelle, with
     dashed lines at the start after the Grundfreibetrag, the zone changes
     (~24 %, 42 %) and the top rate (45 % for 2025 and 2026, 47 % for the 2027 draft and 2028 prognosis),
     non-overlapping `G`/`S` rate labels on the Y axis, short zvE labels in
     three staggered rows below the X axis, and `Aktuell ...` markers with dark
     dashed guides for both tariffs,
  9. severance impact on household net income and total tax burden.

A separate card immediately before **Hinweise, Steuersätze und
Bemessungsgrenzen** contains two more SVGs: the Grundtabelle timeline and a
difference plot of tax relief relative to 2021. Both show the historical
Grundtabellen 2021–2027 and a dashed, clearly labelled `2028 Prognose` curve.
They are rendered in both joint and single mode and use the active colour
palette. The page therefore contains eleven SVGs in joint mode and nine in
single mode.

With joint assessment disabled, only individual results are shown: the
comparison chart, the 3D surface and all Partner #2 sliders are hidden, the
heatmap collapses to one row without a depth axis, and the AbfWork and
progression charts contain only individual-assessment curves. Even with all
details expanded, no visible text mentions Partner #2, `P2`,
`Zusammenveranlagung`, `Splitting` or `Haushalt`; the detailed tables use only
**Partner #1**, the composition chart's extra bar is labelled
`inkl. Kindergeld`, and the worked quote example is
`50,000 / (50,000 + 200,000)`. Hidden values return when joint assessment is
re-enabled.

The current optimum Partner #1 salary for the selected Partner #2 salary, and
the optimum Partner #2 salary for the selected Partner #1 salary, are shown as
compact German readouts under every gross slider (input card, both chart slider
rows and the Abfindungsjahr row). The corresponding optimum curves remain
implemented behind `CONFIG.general.show_optimum_curves`, which is currently
false, so they are hidden from both charts and both legends.

Only the compact **Absolutes Netto** curve and the detailed salary curve
(**Haushaltsnetto bei unterschiedlichem Gehalt von Partner #1** in joint mode,
**Netto bei unterschiedlichem Gehalt von Partner #1** in single mode) support
axis-limit zoom. Drag a rectangle inside one of those plots to set new X/Y
limits and redraw the chart at the same pixel size; `↺ Zoom
aufheben` restores the configured limits. The SVG viewBox is never scaled, line
widths stay unchanged, and the heatmap, 3D surface, bar charts, progression and
marginal-rate chart have no drag zoom. State is per chart in memory, survives
recalculation and theme changes, and is not saved to local storage.

Everything is rendered from local data. The page loads no scripts, fonts or
styles from the internet.

## Inputs

| Input | Notes |
| --- | --- |
| Tax year | `2025` and `2026` (final values), `2027` (draft government proposal) or `2028` (non-official prognosis). Historical years 2021–2024 are not selectable; they remain in the timeline only. |
| Gross annual salary | One number field with `1,000` spinner steps plus a linked slider (`0`–`150,000` EUR, step `1,000`) per parent. Number fields accept negative annual income down to `-1,000,000 EUR` and large positive values; only the slider clamps to its fixed range. Moving a slider updates the field and recalculates immediately. |
| Joint assessment | Checkbox `Zusammenveranlagung ist möglich`, on by default. Unticking hides Partner #2 and all joint-mode outputs, removes visible joint-mode wording, leaves only the Partner #1 results column, and preserves hidden values for when it is ticked again. |
| Insurance type | One radio choice per parent: `gkv`, `gkv_freiwillig` or `pkv`. |
| PKV monthly KV premium | Private health premium for the employee. |
| PKV monthly PV premium | Private care-insurance premium for the employee. |
| PKV child premium | Monthly premium per child in that private policy (KV + PV combined). |
| PKV children | Number of children in that policy; must not exceed total children. |
| PKV employer subsidy | Monthly employer contribution towards private premiums; capped at the GKV employer share. |
| Number of children | Used for child allowance, child benefit and pension/care contributions. |
| Federal state | Determines the church-tax rate (8% in BY/BW, 9% elsewhere) and the Saxony-specific GKV care-insurance split. |
| Church tax | Per-parent checkbox. |
| Abfindung | One-off gross severance per parent with `1,000` spinner steps; default `100,000` EUR for Partner #1 and `0` for Partner #2. Drives the **Abfindung** report. |
| Minijob mode | `Kein Minijob` (default), `Pauschal versteuert` or `Individuell versteuert` per parent. Selecting a mode reveals the annual gross field; the pension-exemption checkbox appears only for the pauschal option. |
| Minijob gross | Annual Minijob gross per parent, capped at `6,672 EUR` for 2025, `7,236 EUR` for 2026, `7,596 EUR` in the 2027 draft and `7,752 EUR` in the 2028 prognosis. Included in net income and in the Nettoquote denominator. |
| Minijob RV exemption | Per-parent checkbox. For a pauschal Minijob it removes the employee pension contribution; the employer lump sum remains. |
| KV-Zusatzbeitrag | GKV supplementary rate; default 2.9%. |
| Children under 25 | Only then do additional children reduce the GKV care-insurance contribution. |
| Weiterbildung / other Werbungskosten | Annual deductible expenses per parent; uncapped in this model. |
| KV prepayments | Annual health/care-insurance prepayments per parent, capped at three times the current-year statutory contributions (or the modelled PKV deductible). |
| Extra RV contributions | Annual pension contributions per parent beyond the employee contribution, capped at `29,344 EUR` individual / `58,688 EUR` joint in 2025, `30,826 EUR` / `61,652 EUR` in 2026, `32,308 EUR` / `64,616 EUR` in 2027 and `32,954 EUR` / `65,908 EUR` in the 2028 prognosis, reduced by twice the modelled employee RV. |
| Tax-free wage replacement benefits | One grouped annual field per parent under `Steuerfreie Lohnersatzleistungen` (§ 32b EStG), including ALG1 (Arbeitslosengeld I); added tax-free to net and applied through the Progressionsvorbehalt. ALG1 has no separate input field because it shares the § 32b treatment. |
| Donations | Annual donations and membership fees per parent, capped jointly or individually at `20 %` of the Gesamtbetrag der Einkünfte before Sonderausgaben. |
| Rental losses / rental profits | Separate uncapped annual fields per parent; losses reduce zvE and profits increase zvE. |
| Business losses | Annual business losses per parent, capped at `10,000 EUR` for individual assessment or `20,000 EUR` for joint assessment. |
| Interest | Annual interest income per parent, taxed outside zvE and KV/PV at `25 %` Abgeltungsteuer after a `1,000 EUR` Sparer-Pauschbetrag per partner; no Günstigerprüfung is modelled. |

All optimization fields are annual EUR amounts with `100` spinner steps and a
common `0`–`10,000,000 EUR` range. Values above a field's current Höchstbetrag
are clamped automatically before calculation or **speichern**. The German
section explains the statutory anchors in its collapsed details and shows the
applied amounts and limits live; it does not display a separate advisory callout.

The initial scenario is: tax year **2026**, Partner #1 **50,000 EUR**, Partner #2
**50,000 EUR**, federal state **Nordrhein-Westfalen**, **1** child, no church
tax, and an Abfindung of **100,000 EUR** for Partner #1.
These values apply until **speichern** stores a different set locally.

## Calculation rules

### Social contributions

Employee-side contributions are calculated with the annual contribution
ceilings (`BBG`) for the selected year:

- Pension insurance (RV): 18.6%, split equally between employee and employer.
- Unemployment insurance (AV): 2.6%, split equally.
- Health insurance (KV): 14.6% plus the selected supplementary rate, split equally.
- Care insurance (PV): 3.6% total. Employee share is 1.8% (2.3% in Saxony),
  childless employees pay a 0.6% surcharge, and from the second child onwards
  the employee share is reduced by 0.25% per child, capped at 1.0%.

Contributions above the respective ceilings are not charged. Negative gross
income produces no social contributions because the contribution bases are
clamped to zero. The *Jahresarbeitsentgeltgrenze* is shown in the notes, but the
tool continues to calculate statutory health-insurance contributions above it;
private insurance is not modelled.

### Minijobs

Each partner can have one Minijob in addition to ordinary employment. The annual
Minijob gross is capped at `6,672 EUR` in 2025, `7,236 EUR` in 2026,
`7,596 EUR` in the 2027 draft and `7,752 EUR` in the 2028 prognosis
(`556`/`603`/`633`/`646 EUR` per month); the number field uses `1 EUR` steps and
input clamping applies the same cap on calculation and save.

- **Pauschal versteuert:** the gross stays outside progressive `zvE` and outside
  the regular social-contribution bases. Employee pension insurance is
  `3.6 %` unless the per-partner exemption is checked. Employer pension
  insurance is `15 %` on at least `2,100 EUR/year` (`175 EUR/month`), which is
  shown as information only. For GKV partners, employer health insurance is
  `13 %` in 2025 and 2026 / `17.5 %` in the 2027 draft and 2028 prognosis and
  employer care insurance is `0 %` in all selected years. For PKV partners, no
  employer KV/PV contribution is shown. The employer-paid Pauschsteuer is
  `2 %` in 2025 and 2026 / `5 %` in the 2027 draft and 2028 prognosis and is
  also information only.
  Neither employer contributions nor Pauschsteuer reduce employee net pay.
- **Individuell versteuert:** the gross is added to taxable gross and to the RV,
  AV, KV and PV bases, so regular employee contributions apply. There is no
  Pauschsteuer and no separate Minijob employer lump-sum display. The pension
  exemption checkbox removes only the separate employee pension contribution of
  a pauschal Minijob; it does not change the regular pension base of an
  individual Minijob.

Minijob gross is included in the detailed per-partner tables, net income, the
Nettoquote denominator and the voluntary-GKV Auto contribution base (capped at
the KV/PV ceiling). It is also part of both sweep cache keys, so changing a
Minijob mode, gross amount or exemption rebuilds the charts. Kindergeld remains
in the Nettoquote numerator only.

### Midijobs (Übergangsbereich)

A Midijob is regular, social-insurance-liable employment with a monthly gross
above the Minijob threshold and at most `2,000 EUR` (`603.01–2,000 EUR` in
2026). It is fully taxable: the whole wage enters `zvE`, splitting and the
ordinary Lohnsteuer, with no Pauschsteuer and no tax-free part.

Only the employee social-insurance contribution is special. Under § 20 Abs. 2a
SGB IV it is calculated on a reduced assessment base that rises from the Minijob
threshold to `2,000 EUR`; the employer pays the difference. Above `2,000 EUR`
the normal split applies.

The calculator models the Übergangsbereich automatically. The Midijob wage is
entered in the ordinary gross field; the reduced assessment base is derived from
the monthly gross (`annual gross ÷ 12`), so no separate wage field is required.
Inside `603.01–2,000 EUR` per month the employee RV/AV/KV/PV contributions are
calculated from `BE_AN` rather than from the full wage, the childless care
surcharge is charged on `BE`, and the employer share is shown as the residual of
the total contribution. Voluntary GKV keeps its separately entered contribution
base and is not treated as a Midijob. For PKV partners the reduced base changes
only the RV/AV contributions; the private premiums and the full-wage GKV
comparison caps stay as entered.

### Taxable income (`zvE`)

A simplified taxable income is computed as:

```text
zvE = max(0, gross salary
      − employee pension contribution
      − employee health contribution
      − employee care contribution
      − employee allowance (Arbeitnehmer-Pauschbetrag)
      − special-expenses allowance (Sonderausgaben-Pauschbetrag)
      − optimisation expenses and split losses
      − child allowance, if favourable)
```

The simplified Vorsorgepauschale is the employee pension contribution plus the
employee statutory health and care contributions (or the capped private-insurance
equivalent). Unemployment insurance is **not** part of it. The optimization
section adds the modelled real expenses and losses; other deductions and special
tax rules remain outside this simplified estimate.

### Income tax, solidarity surcharge and church tax

Income tax is **not** calculated from a formula. The fourteen supplied PDF tables
for 2021–2027 and the two generated 2028 projection tables are embedded in
`index.html` as JSON. The years 2025–2028 are selectable calculation years; the
2021–2024 tables support the timeline and verification. Each row contains:

```text
zvE | ESt | SolZu | KiSt 8% | KiSt 9%
```

The app uses linear interpolation between the 1,000 EUR steps. The
Grundfreibetrag (`12,096 EUR` in 2025, `12,348 EUR` in 2026, doubled for the
Splittingtabelle) sits between two rows and is inserted as an exact zero knot,
so no tax is reported below the statutory threshold; without that knot the
12,000 EUR and 13,000 EUR rows would already imply positive tax at the
threshold. With an Abfindung and no other income this makes the § 34 Abs. 1
Satz 3 zero-tax threshold exact (for example `63,006 EUR` in 2026). Above the
last step the slope of the final segment is continued. The user-selected 1,000 EUR accuracy requirement is therefore met
while avoiding visible jumps between table rows.

- Individual assessment: each parent's `zvE` is looked up in the Grundtabelle.
- Joint assessment: the summed `zvE` is looked up in the Splittingtabelle. The
  joint ESt, SolZu and KiSt are allocated to the two parents in proportion to
  their `zvE`. This is a display allocation, not an individual tax assessment;
  a parent's displayed net can therefore be negative while the household net is
  correct.
- Church tax comes directly from the table's 8%/9% column for individual
  assessment. For joint assessment it is calculated from the allocated ESt;
  because the table columns are exactly `ESt × rate`, the household total
  agrees with the table.

A SolZu of `0 €` is not an error: the embedded table already applies the
Freigrenze and the Anstiegsklausel; at high ESt values its rate reaches `5.5 %`
naturally. The detailed tables show the `zvE` and ESt for each parent, and the
comparison table shows the household `zvE` for both assessment modes. A callout
explicitly explains zero SolZu values. Differences between displayed amounts are
rounded to cents from the same cent-rounded values shown in the rows.

### Children

For each child the tool compares:

- the annual child benefit (`Kindergeld`), and
- the tax saving from the child allowance (`Kinderfreibetrag`, half per parent
  and child in individual assessment; full allowance in joint assessment).

The child allowance is applied only while it is more favourable than child
benefit. The detailed tables list the allowance as an amount already included
in `zvE`, and the Kindergeld row names how many of the children actually receive
child benefit. Children also affect the care-insurance rate as described above.

### Optimization inputs in the severance year

The German **Steueroptimierung im Abfindungsjahr** section models genuine cash
outflows and income for each partner separately; no per-partner amount is split
50/50:

- Weiterbildung and other Werbungskosten are added per parent without an
  additional cap in this tool.
- Health-insurance prepayments are limited to three times the modelled
  KV/PV contributions (§ 10 EStG).
- Extra pension contributions are limited to `30,826 EUR` individual /
  `61,652 EUR` joint in 2026, `32,308 EUR` / `64,616 EUR` joint in 2027 and
  `32,954 EUR` / `65,908 EUR` joint in the 2028 prognosis, reduced by twice the
  modelled employee RV; joint inputs are scaled jointly when necessary.
- Donations are limited to `20 %` of the Gesamtbetrag der Einkünfte before
  Sonderausgaben (§ 10b EStG). The cap uses gross pay plus Abfindung, after the
  employee allowance and actual Werbungskosten and after rental/business
  results, but before Vorsorge, KV prepayments, extra RV, tax-free wage
  replacement benefits and interest. It is per partner in individual assessment
  and shared in joint assessment.
- Rental losses and rental profits are uncapped and belong to the entering
  partner. Business losses are capped at `10,000 EUR` for individual assessment
  and `20,000 EUR` for joint assessment.
- Interest is added net of a `1,000 EUR` Sparer-Pauschbetrag per partner and
  taxed with `25 %` Abgeltungsteuer plus Soli and church tax where applicable.
  It stays outside progressive zvE and outside the KV/PV base; no
  Günstigerprüfung is modelled.
- Tax-free wage replacement benefits are one grouped annual field per parent
  under **Steuerfreie Lohnersatzleistungen** (§ 32b EStG): Arbeitslosengeld I
  (ALG1), Kurzarbeitergeld, Insolvenzgeld, Krankengeld, Mutterschaftsgeld,
  Elterngeld and comparable German benefits. They are added tax-free to net and
  raise the tax rate on the remaining income through the Progressionsvorbehalt; unused
  employee allowance reduces the progression amount. In the severance year the
  employee allowance is applied first to the Abfindung, so it reduces the taxable
  Abfindung and the full benefit enters the progression amount (§ 32b Abs. 2
  Satz 1 Nr. 1 EStG; BFH 25.09.2014 III R 61/12). Deductions that the
  no-severance scenario could not use – employee allowance, special-expenses
  allowance and Vorsorgepauschale – are therefore carried into the severance
  year instead of being lost at the zero floor. Benefits outside the
  grouped statutory list are excluded. Income fields carry a green
  `+ Einnahme` badge; expense/loss fields carry a red `− Ausgabe` badge, so the
  meaning does not rely on colour alone.

Every cap is evaluated from the current year, salaries, insurance settings and
assessment mode. Over-cap inputs are replaced by the allowed amount; the live
callout shows the applied amounts and limits. In single mode, hidden Partner #2
values are neither validated nor clamped. These values affect all severance
cases, the tables, the summary, the heatmap and both AbfWork charts; the 3D
surface is hidden in single mode. Older household donation/rental-loss/
business-loss defaults are split evenly on load only when no per-partner value
exists. The separate advisory callout has been removed.

### Net income

```text
net = gross salary
      − employee social contributions
      − optimisation expenses and losses
      − progressive income tax
      − capital income tax on interest
      − solidarity surcharge
      − church tax
      + tax-free wage replacement benefits
      + rental profits and interest
```

Household net income adds the remaining child benefit. In the severance
scenarios, `abfindung` is added to net income as a one-off payment; the
per-month figures shown there are only an even annualisation for orientation.
Negative gross salaries and large expenses can produce negative net values;
none of the charts clamps those values at zero.

### Best-absolute-net heatmap

The second chart samples both salaries on an 18 × 14 grid (all other inputs
fixed). Each cell computes all four cases — individual/joint assessment with
and without the Fünftelregelung — including any Abfindung. The encoded score is
the **best absolute household net**, including Kindergeld:

```text
score         = best(individual net, joint net; with/without Fünftelregelung)
quote         = score / (gross Partner #1 + gross Partner #2 + total Abfindung)
baselineRatio = score / best net at Partner #1 gross = 0
                // same Partner #2 gross and Abfindungen
```

The score and the primary quote both include Kindergeld in the numerator. The
quote is therefore `100 %` only when nothing is deducted and no child benefit is
added; with Kindergeld it can exceed `100 %`. It is undefined when the
denominator (salaries plus Abfindungen) is zero or negative and is shown as `–`.
There is no metric selector any more. The colour scale is labelled
`Bestes Netto/Jahr` and shows EUR, so it can dip below zero and rise again
instead of being capped at `100 %`. This makes the U-shape of
the Abfindung year visible: at low salaries the net falls below the "ohne
Gehalt" baseline, then recovers after the break-even.

The separate `baselineRatio` is shown as **Quote vs. ohne Gehalt**. It is
`100 %` at a Partner #1 salary of zero, falls below `100 %` in the loss zone and
rises above `100 %` once the break-even is passed. It follows the household-net
U-shape but is not the Nettoquote. For decisions about a raise or a severance
payment, the marginal-rate chart remains the right tool. With joint assessment
disabled, the same sweep keeps a single Partner #2 = 0 row, hides the Partner #2
axis and omits the 3D surface.

The winner is encoded by the fill style:

- **Smooth** cells: joint assessment (`Zusammenveranlagung`) gives the higher net.
- **Orange hatched** cells: individual assessment (`Einzelveranlagung`) gives
  the higher net.
- A thin light-red dashed line marks each edge where adjacent cells switch
  between the two winners.
- A purple dashed line traces the break-even (best net with Partner #1 salary
  equals the best net without it) for every Partner #2 salary. A red dotted
  line traces the worst case only where both salaries are positive; negative
  cells still feed break-even and the colour scale. Both come from the same
  sampled row cells and appear in the legend. Neutral dashed guides mark gross
  `0` on both axes.

A readout above the chart always shows the best annual net at the current
salaries, both individual and joint net, and the advantage of the better mode.
Internally it uses the sign convention `joint net − individual net` to decide
which mode to name, but the displayed **advantage is always green**: whether
the winner is `Vorteil Zusammen` or `Vorteil Einzel`, the amount is a benefit
and is not styled as a loss. Joint assessment can reduce net income for some
salary/children/severance combinations; with the default Abfindung and
Fünftelregelung, individual assessment can win. The corresponding **difference in tax burden**
(`joint tax − individual tax`) has the opposite sign.

The four linked sliders sit in one row between the compact **Absolutes Netto**
curve and the flat map: Brutto Partner #1, Brutto Partner #2, Abfindung Partner
#1 and Abfindung Partner #2. Gross sliders are fixed at `0`–`150,000` EUR and
Abfindung sliders at `0`–`500,000` EUR (step `1,000`); all write the number
fields in
**Eingaben**. Because the Abfindung changes the absolute net, moving either
Abfindung slider changes the cell colours and the EUR scale labels immediately.
There is no Fünftelregelung switch: all four cases
(individual/joint × with/without the privileged calculation
`5 × ESt(zvE + A/5) − 4 × ESt(zvE)`) are evaluated and the best net result wins.
The **Bestes Netto/Jahr** readout names the winning mode and Fünftel treatment
and lists all four net amounts.

Every cell tooltip lists Partner #1 and Partner #2 gross, all four net figures,
which mode and Fünftel treatment win, the advantage, the Nettoquote, the separate
quote versus "ohne Gehalt" and the Abfindung. The sliders stay at 0–150,000 EUR
for gross and 0–500,000 EUR for Abfindung, but both chart axes start at
`-100,000 EUR` so negative salaries and net values are visible. They extend
further down for strongly negative typed values and zoom on the positive side
through 250k, 500k, 1M, 2M, 5M and 10M EUR. The positive scale expands only when
a salary passes 90 % of the current maximum and contracts when both salaries
drop below 50 %; tick steps are rounded so the resolution stays readable. A dashed crosshair marks the current
inputs, and the household net (including Kindergeld) together with the current
Nettoquote and baseline comparison is labelled beside the moving point. All
sliders are linked to the input fields and to each other through one delegated
listener; outputs update immediately, recalculation is capped at one animation
frame, and the expensive heatmap/AbfWork sweeps are cached, so dragging remains
smooth while the heatmap updates.

The compact curve also follows the Partner #1 slider. Its moving point label is
coloured red when it says `weniger als ohne Gehalt` and green otherwise, so the
loss zone is readable at a glance.

### 3D best-net surface

Directly below the flat heatmap, the same computed cells are drawn as a pure-SVG
isometric surface. Height and colour both encode the best absolute net in EUR,
so the best combinations form visible peaks. The green marker labels the highest
net in the current grid with both salaries, the amount, the Nettoquote and the
baseline comparison; the white marker shows the current inputs. A violet dashed
cross-section line traces the best net for every Partner #1 salary at the
currently selected Partner #2 salary. The depth edge is drawn as an explicit
axis and labelled `Tiefe: Bruttojahresgehalt Partner #2 →`; neutral dashed
guides mark gross `0` on both gross axes. Two further labelled ridges trace the
break-even (purple dashed, `Break-even`) and the worst case (red dotted,
`Worst case`) only where both salaries are positive. Four dedicated sliders
directly above the surface — Brutto Partner #1, Brutto Partner #2, Abfindung
Partner #1 and Abfindung Partner #2 — write the same main inputs, so both
diagrams and all tables stay in sync. The cell data is computed only once per
recalculation.

### On-page quote explanation

A card at the end of the page repeats the Nettoquote formula in German. With
joint assessment enabled it shows a fixed example with Partner #1 gross
`50,000`, Partner #2 gross `60,000` and Partner #1 Abfindung `200,000`
(Partner #2 Abfindung `0`). With joint assessment disabled it uses only Partner
#1 gross `50,000` and Abfindung `200,000`. The best net is computed with the
current year, children, state and insurance settings; the old supplied
`72.51 %` example has been removed. The card also explains the separate
"Quote vs. ohne Gehalt".

The compact curve is titled **Absolutes Netto**. Both salaries and both
Abfindungen are controlled by the four linked sliders; the curve sweeps Partner
#1 on the X axis while Partner #2 stays at its selected value, and moving the
Partner #2 slider recalculates the whole curve. Its Y axis is labelled
`Bestes Netto/Jahr` in EUR.

### "Lohnt sich Arbeiten im Abfindungsjahr?"

This chart sweeps the gross salary of Partner #1 across the X axis, starting at
`-100,000 EUR` and extending for more negative typed values. It has a second
gross slider for **Partner #2 im Abfindungsjahr**, linked to the main
Partner #2 gross input; that salary stays constant while the curves are sampled.
The dashed "ohne Gehalt" references are still evaluated at gross `0`, and a
neutral dashed guide marks that zero position. An additional slider sets the
Abfindung of Partner #1 for this view. At each
sampled Partner #1 salary it draws four nets: individual and joint assessment,
each **with and without the Fünftelregelung**. Solid curves use the
Fünftelregelung, dash-dot curves do not. Break-even, worst case and the current
markers still use the best of all four variants at each salary.

- **Break-even** (purple dashed line): the last sampled crossing where the best
  "with salary" net again reaches the best net at Partner #1 gross `0`. Below
  it, working reduces household net; the red band is clipped there. The value
  is recalculated from the current inputs, including negative salaries.
- **Worst case** (vertical red dotted line plus a horizontal red dashed line at
  its net level): the sampled gross salary with the lowest best "with salary"
  net, considering only samples where both partners' gross salaries are above
  zero. Negative gross stays in the curves and feeds break-even, but cannot
  become the worst case. No fixed example is assumed; if Partner #2 is not
  positive, the marker and gap are omitted.
- A bracket between the worst-case and break-even levels shows the EUR gap the
  household net must recover.
- The callout puts break-even, worst case and the gap on separate lines. It also
  reports `Netto aus der Abfindung (bei den aktuellen Gehältern)`: the best net
  with the entered Abfindungen minus the best net at the same salaries with both
  Abfindungen set to zero, together with the gross Abfindung and both net
  amounts. With no Abfindung it shows `0 €`. The `bestes Netto mit Abfindung`
  amount is styled as a highlighted key value in this callout and in the
  step-by-step calculation.
- The highlighted key takeaway is `Bei aktuellem Bruttogehalt ... bringt Arbeiten
  ... weniger/mehr Netto als ohne Gehalt.` It is red below the break-even (working
  reduces household net) and green above it. The former EUR `45,000` example and
  the separate "Ohne Gehalt" line have been removed; the `+1,000 EUR` marginal
  readout is no longer shown because a positive marginal gain can coexist with
  a net loss relative to not working.
- A collapsed **Berechnung Schritt für Schritt** section below the callout
  explains every displayed value: inputs, the base scenarios without Abfindung,
  all four current severance cases with tax/Soli/church tax/social contributions,
  additional expenses/losses and tax-free payments, the Abfindung net gain, the
  "ohne Gehalt von Partner #1" reference, the negative-inclusive sweep formulas
  for break-even/worst case/gap and the current comparison.
- Black dashed guides run horizontally from the two current "mit Gehalt"
  points to the Y axis. They move with the Partner #1 salary slider; changing
  the Partner #2 slider moves the current point and recalculates all curves.

### Grenzsteuersatz

The marginal-rate chart uses dashed lines to mark where each tariff changes
zone: the start after the Grundfreibetrag, the change into the second
progression zone (~`24 %`), the entry into the `42 %` zone and the start of the
top rate (`45 %` for 2025 and 2026, `47 %` for the 2027 draft and 2028 prognosis). The X
axis reaches `600,000 EUR` zvE so the top-rate threshold is visible for both the
Grundtarif and the Splittingtarif. The matching rate is written on the Y axis as
`G ...` (Grundtarif) or `S ...` (Splittingtarif), with overlapping labels shifted
apart. The corresponding zvE values are written as short amounts in three
staggered, rotated rows below the X axis, so nearby markers stay readable. Dark
dashed guides and circles labelled `Aktuell ...` mark the current values of both
tariffs; their zvE amounts are bold in the axis labels.

### Grundtabelle timeline

The card before the notes contains two pure-SVG charts. The first shows income
tax under the Grundtabelle with `zvE` from `0` to `300,000 EUR` on the X axis and
ESt from `0` to `140,000 EUR` on the Y axis. The second shows the tax relief
relative to 2021 (`tax 2021 − tax year`) on a `0`–`3,000 EUR` Y axis, so the small
yearly gaps that are compressed in the absolute plot become visible. Both have
vertical Y-axis labels. The solid curves are the historical tables for
2021–2027; the dashed violet curve is `2028 Prognose`, made by shifting the 2027
draft table `250 EUR` to the right in zvE (the Splittingtabelle projection uses
`500 EUR`). That fixed shift continues the recent near-constant annual offset
instead of fanning out with income. The 2028 curve is explicitly labelled as a
prognosis in the chart legend and explanatory note; it is not an official
tariff. Both charts use the active light/dark palette and are redrawn on a theme
change. They contain no joint-assessment wording and stay visible in single
mode.

### Abfindung and Fünftelregelung

Each severance amount is treated as a one-off gross payment in the selected
tax year. No social contributions are charged on it, which models a genuine
severance on loss of employment; wage arrears, unused holiday pay or disguised
salary would be contribution-liable and are outside the model. Two treatments
are shown for both assessment modes:

- **Regular (mit Abfindung):** the full amount is added to `zvE` and the tax
  comes directly from the Grundtabelle (individual) or Splittingtabelle (joint).
- **Fünftelregelung (§ 34 EStG):** with `Z` = taxable income without the
  extraordinary part and `A_ext` = extraordinary severance:

  ```text
  ESt_total = 5 × ESt(Z + A_ext/5) − 4 × ESt(Z)
  ```

  The severance-year `zvE` is rebuilt from the raw values, so deductions that
  the no-severance scenario could not use – above all the employee allowance
  when there is no salary – reduce the Abfindung instead of being lost at the
  zero floor. `A_ext` is the severance after those deductions and `Z` the
  remaining ordinary income. The employee allowance therefore counts as
  deductible against employment income, so the full wage replacement benefit
  enters the Progressionsvorbehalt (§ 32b Abs. 2 Satz 1 Nr. 1 EStG; BFH
  25.09.2014 III R 61/12). For joint assessment, the sum of both severance
  payments is added to the joint `zvE`, and the resulting joint tax is
  allocated by income share.

Because the tax is modified, SolZu is derived from the resulting ESt by an
inverse lookup in the same embedded table, so the Freigrenze and
Anstiegsklausel remain exactly as in the PDF. Church tax is `ESt × 8%/9%` as
usual. The child-allowance decision and social contributions are taken from
the scenario without severance; this is a deliberate simplification.

The report always shows all six combinations and a collapsible
**Voraussetzungen der Fünftelregelung** panel that separates the rules the model
implements from the ones it only documents. The Fünftelregelung is modelled as
the income-tax assessment treatment, not as payroll withholding: since 2025 the
employer withholds the full wage tax (§ 39b EStG), and the advantage only
arrives with the assessment. The displayed net is therefore the annual net after
the assessment, not the amount paid out at termination. Once the statutory
conditions are met, § 34 Abs. 1 EStG applies ex officio; there is no legal
"only if more favourable" test, and the report no longer claims one. The
following conditions are not verified automatically:

- **Zusammenballung:** the severance must flow in one year, and salary,
  severance and ALG1 together must exceed ordinary income (normally the prior
  year). If this fails, the column **ohne Fünftelregelung** applies.
- **Genuine severance** under § 24 No. 1 EStG; wage arrears, holiday pay,
  Christmas pay and bonuses are ordinary wages.
- **One-off payment:** a planned split over two years is harmful; only a minor
  instalment of up to 10 % is harmless (BMF letter of 01.11.2013).
- **No allowance:** the severance allowance was abolished in 2006.
- **§ 34 Abs. 1 Satz 3 EStG:** if the remaining `zvE` is negative, it is set to
  zero and the fifth of the severance is taxed; without other income the
  severance stays tax-free up to roughly 63,000 EUR in 2026.
- **§ 3 No. 28 EStG:** a tax-free half of a severance paid by the employer into
  the pension scheme is not modelled; voluntary additional pension
  contributions can be entered as a special expense.

A callout compares the regular and fifth-based tax for each assessment mode.

## Parameters and sources

### 2025 (final)

- RV/AV ceiling: 96,600 EUR/year
- KV/PV ceiling: 66,150 EUR/year
- Jahresarbeitsentgeltgrenze: 73,800 EUR/year
- Employee allowance: 1,230 EUR
- Child allowance: 9,600 EUR per child
- Child benefit: 255 EUR/month per child
- Grundfreibetrag: 12,096 EUR
- Minijob ceiling: 556 EUR/month / 6,672 EUR/year
- Minijob employee/employer pension: 3.6 % / 15 %, with a 175 EUR/month minimum
  employer-pension basis
- Minijob employer KV/PV: 13 % / 0 %; employer Pauschsteuer: 2 %

### 2026 (final)

- RV/AV ceiling: 101,400 EUR/year
- KV/PV ceiling: 69,750 EUR/year
- Jahresarbeitsentgeltgrenze: 77,400 EUR/year
- Employee allowance: 1,230 EUR
- Child allowance: 9,756 EUR per child
- Child benefit: 259 EUR/month per child
- Minijob ceiling: 603 EUR/month / 7,236 EUR/year
- Minijob employee/employer pension: 3.6 % / 15 %, with a 175 EUR/month minimum
  employer-pension basis
- Minijob employer KV/PV: 13 % / 0 %; employer Pauschsteuer: 2 %

### 2027 (draft)

- RV/AV ceiling: 106,200 EUR/year
- KV/PV ceiling: 76,500 EUR/year
- Jahresarbeitsentgeltgrenze: 84,150 EUR/year
- Employee allowance: 1,430 EUR
- Child allowance: 10,056 EUR per child
- Child benefit: 267 EUR/month per child
- Contribution rates and supplementary rates are assumed unchanged where the
  draft does not specify otherwise.
- Minijob ceiling: 633 EUR/month / 7,596 EUR/year
- Minijob employee/employer pension: 3.6 % / 15 %, with a 175 EUR/month minimum
  employer-pension basis
- Minijob employer KV/PV: 17.5 % / 0 %; employer Pauschsteuer: 5 %

### 2028 (prognosis)

This is a forecast, not an official tariff. The 2027 draft tax table is shifted
right by a fixed `250 EUR` in zvE for the Grundtabelle and `500 EUR` for the
Splittingtabelle; the social and family parameters are carried forward from the
2027 draft and indexed where appropriate. The historical 2021–2027 tables in the
timeline provide the context for that assumption and keep the projected curve
roughly parallel to the recent annual offsets.

- RV/AV ceiling: 108,324 EUR/year
- KV/PV ceiling: 78,030 EUR/year
- Jahresarbeitsentgeltgrenze: 85,833 EUR/year
- Employee allowance: 1,459 EUR
- Child allowance: 10,257 EUR per child
- Child benefit: 272 EUR/month per child
- Contribution rates and supplementary rates are assumed unchanged where the
  draft does not specify otherwise.
- Minijob ceiling: 646 EUR/month / 7,752 EUR/year
- Minijob employee/employer pension: 3.6 % / 15 %, with a 175 EUR/month minimum
  employer-pension basis
- Minijob employer KV/PV: 17.5 % / 0 %; employer Pauschsteuer: 5 %

Sources:

- Supplied 1,000 EUR overview tables in `tabelle/` for 2021–2027
  (`grundtabelle-*-ueberblick-klein.pdf`,
  `splittingtabelle-*-ueberblick-klein.pdf`, finanz-tools.de). These tables are
  embedded for the timeline and verification; only 2025–2028 are calculation
  years.
- 2028 tables: generated from the 2027 draft tables by configured fixed zvE
  shifts (`250 EUR` individual, `500 EUR` joint) in `tools/generate_tables.py`.
  No official 2028 tables are used.
- 2027 draft: Regierungsentwurf EStReformG 2027, cabinet decision
  02.09.2026, status 06.11.2026 (BT-Drs. 21/8235).
  <https://www.bundesfinanzministerium.de/Content/DE/Pressemitteilungen/Finanzpolitik/2026/09/2026-09-02-einkommensteuerreform.html>
- Social-insurance parameters: AOK contribution and calculation values.
  <https://www.aok.de/fk/tools/weitere-inhalte/beitraege-und-rechengroessen-der-sozialversicherung/sv-werte/>

## Configuration

`config.ini` is the single source of truth for configurable values. It defines
the default scenario, number/slider limits, tax parameters, federal states,
colours, chart geometry, note text and the small header build label
(`general.version`). Increment that value before deploying so the online and
local copies can be distinguished; the label is hidden in print and PDF output. The HTML file must not be edited by hand
for these values: after changing the `.ini`, run `tools/generate_config.py` to
embed it between the `CONFIG_START` / `CONFIG_END` markers. The browser never
reads `config.ini`, so `index.html` remains dependency-free at runtime.

The generator checks that the fixed gross slider maximum matches both the
initial Abfindungsjahr chart maximum and the heatmap axis maximum (currently
`150,000 EUR`). Sliders stay at that cap; number fields accept larger and
negative values. `plot_min` sets the negative chart domain (`-100,000 EUR` by
default, extended for strongly negative typed values), while `zoom_steps`
defines the positive chart-only zoom domain up to `number_max`. The configured
default theme is `light`.

## Regenerating and verifying the tables

Python is only needed for development, not for using the HTML file.

```bash
py -3 -m pip install pypdf
py -3 tools/generate_config.py
py -3 tools/generate_tables.py
py -3 tools/verify_calculation.py
```

`generate_config.py` replaces the JSON between the `CONFIG_START` /
`CONFIG_END` markers. `generate_tables.py` replaces the JSON between the
`TABLES_START` and `TABLES_END` markers in `index.html`, reads all fourteen PDFs
from `tabelle/` and creates the two 2028 projection tables from the configured
base year and fixed zvE shifts. `verify_calculation.py` checks that:

- every one of the 1,040 rows in each of the fourteen PDFs is present in
  `index.html` with identical values,
- both 2028 tables match the configured fixed zvE shifts of the 2027 tables,
- the 1,000 EUR steps are consecutive,
- exact table rows, interpolation midpoints and extrapolation beyond the last
  row are reproduced by the Python mirror of the JavaScript `lookup()`,
- the church-tax columns equal `ESt × 8%` / `ESt × 9%`.

Current verification result: all fourteen PDF tables and both projections pass,
with a maximum PDF-vs-HTML difference of `0.00e+00`. A browser-side check of the
actual JavaScript `lookup()` covered 8,316 row and midpoint values with a
maximum floating-point error of `3.6e-15`; 512 tax-scenario combinations and
1,280 `zvE` checks also passed. A dedicated browser check of the severance logic
covered 6,912 assertions across the 2026 and 2027 scenarios, three federal
states, several salary/children/severance combinations and both assessment
modes: the regular
and fifth-based ESt formulas, the SolZu inverse lookup, the income-expense
decomposition and the zero-severance identity with the base scenarios all
passed (maximum floating-point error `2.9e-11`).

The current cache-busted browser check (`?v=181`) rendered eleven SVGs in joint
mode with no console messages and no `NaN`/`Infinity`, and exported a 2025 PDF.
An earlier check after disabling joint assessment rendered nine SVGs, hid the 3D
surface and left no visible `Partner #2`, `P2`, `Zusammenveranlagung`,
`Splitting` or `Haushalt` text; a freshly prepared single-mode PDF also
contained none of those terms. It confirmed that the year selector contains
`2025 (endgültige Werte)`,
`2026 (endgültige Werte)`, `2027 (Regierungsentwurf)` and `2028 (Prognose)`,
and that each timeline plot has eight curves with the 2028 curve dashed and
labelled as a prognosis. The
German timeline note explains the `250 EUR` shift as `106 EUR` ESt difference
divided by the `42 %` marginal rate. A wording pass clarified German labels,
field hints, chart legends, step-by-step notes and the Nettoquote card: visible
text now uses `Partner #1` / `Partner #2` instead of `P1` / `P2`, spells out
`Einzelveranlagung` and `Zusammenveranlagung`, and avoids abbreviations such as
`Tooltip`, `U-Form`, `Maximum =` and `Gehalts-Paar`. ALG1 is now explicit in
the grouped Lohnersatzleistungen label, hints, notes, result rows and PDF, with
an `Arbeitslosengeld I` tooltip; it remains part of that grouped input rather
than a separate field. The header summary is now explicitly labelled
**ohne Abfindung** and points to the **Abfindung** tab for severance-inclusive
values. Both timeline Y labels are
vertical, the palette followed both themes without changing the saved theme, and
the header PDF button sits immediately left of the light/dark toggle. The
`bestes Netto mit Abfindung` amount is highlighted in the AbfWork callout and
both step-by-step lines, with theme-aware colours. The PDF button downloaded a
valid `%PDF-1.4`
file directly in joint and single mode; `window.print()` was stubbed and called
zero times. The vector writer emits Helvetica text objects and no image
XObjects; `€`, umlauts and quotes use WinAnsi bytes, and chart text uses unit
text matrices so labels no longer overlap plots. A PDF.js render check of the
final export confirmed that all chart curves and labels are visible; the earlier
blank plots were caused by reversed PDF path operators, and `pdfSvgPolyline()`
now emits `x y m` / `x y l` with operands before operators. HTML legends are
now written into the PDF as vector swatches and text, including the eight-year
timeline legend with its dashed `2028 Prognose` swatch. Gradient stop parsing
strips hex colour digits first, so dashed swatches such as
`Einzelveranlagung · ohne Fünftel` keep their visible coloured segments.
The light-blue `bestes Netto mit Abfindung` highlight is aligned to its text
baseline and limited to the amount, so it reads as a badge instead of a block
above the line.
An earlier check after clearing
local storage confirmed that
`Zusammenveranlagung ist möglich` is ticked and Partner #2 Abfindung is `0` by
default. It also checked that the break-even and worst-case labels sit above
both net plots, while the `Einzelveranlagung ohne Gehalt`,
`Zusammenveranlagung ohne Gehalt`, `Ohne Gehalt` and `Worst case Netto` labels
sit in the right margin, and that the compact plot is 150 px high. It verified
the three insurance modes, their conditional
fields and mode-specific KV-Vorauszahlung caps, the voluntary KV/PV Auto
checkbox following gross salary and the manual override when it is unticked,
inline concrete Höchstbeträge in the field hints, old checkbox migration, saved
mode persistence, the visible German scope notice in dark and light themes,
the expanded optimization hints and formula callout, hover/focus acronym
explanations, the light default and the persisted theme toggle (including the
theme inside saved defaults), **speichern** persistence for inputs, optimization
amounts and theme, automatic cap clamping and the cap callout, zero guides in
all gross plots, the labelled 3D depth axis, positive-only worst-case markers in
both AbfWork and the heatmap/3D ridges, negative Partner #1 and Partner #2
salaries with negative net values and axis/scale labels, the red/green
compact-curve comparison label, the income/expense badges and field borders,
the absence of the separate advisory callout, the absence of the repeated
optimum-value readouts under the eight gross sliders while the two optimum
curves stay hidden, and
axis-limit drag zoom on only the two named line charts: the SVG viewBox and
stroke widths stay unchanged, the axis labels change, heatmap data is
untouched, the German `↺ Zoom aufheben` button restores the limits, and zoom
state survives recalculation and theme changes without being saved. With joint
assessment disabled and all nine details expanded, no visible text mentioned
Partner #2, `P2`, `Zusammenveranlagung`, `Splitting` or `Haushalt`; every Partner
#2 field and slider, the 3D surface and the joint/compare panels disappeared,
the detailed tables had only `Position` and `Partner #1`, the flat heatmap had
one centred row without a depth axis, and the source note named only
`tabelle/grundtabelle-2026-ueberblick-klein.pdf`. Hidden Partner #2 values
(gross `777,777`, Abfindung `123,456`, donations `4,321`) were preserved while
the mode was off and returned when joint assessment was re-enabled, restoring
all eleven SVGs in the current build.

A final interaction pass at `?v=154` toggled the theme dark/light and back, with
the button label, the theme key and the theme inside saved defaults all following
and ending light. It cycled the year selector through `2026`, `2028` and back to
`2027`, with the `2028 Prognose` badge and no `NaN`/`Infinity`. A real header
button click in single mode downloaded
`Abfindung-Steuerlast-Netto-2027-2026-11-26.pdf` with 20 pages, selectable text
and no image XObjects; details, button label, title and joint mode were restored
afterwards. The saved scenario remained at year `2027`, gross `50,000` /
`80,000`, Abfindung `360,000` and light theme.

A final joint-mode pass at `?v=167` toggled the theme dark and back to light,
leaving the button label, theme key and saved-defaults theme aligned. The header
PDF button downloaded
`Abfindung-Steuerlast-Netto-2026-2026-12-01.pdf` with 29 pages, `582548` bytes,
1,240 WinAnsi `€` bytes and no image XObjects; `window.print()` was stubbed and
called zero
times. Details state, button label and document title were restored, the console
stayed empty, no `NaN`/`Infinity` appeared, all eleven SVGs remained, and the
saved scenario stayed at year `2027`, gross `50,000` / `80,000`, Abfindung
`360,000` and light theme. The export content checked in that pass put the red
shade before the curves, emitted the corrected `x y m` / `x y l` path line and
placed all three blue highlight bands inside their text lines.

A reporting-clarity pass at `?v=167` added explicit German explanations for the
zvE-based display allocation under joint assessment, the already-applied child
allowance versus the remaining Kindergeld recipients, the 5.5 % high-income
SolZu table rate, the scope of the Fünftelregelung, the social-contribution
assumption for genuine severance and the manually selected statutory insurance
above the JAEG. It also corrected the Vorsorgepauschale wording to include care
insurance, made displayed differences use the same cent rounding as the
displayed rows, and added a single-mode Grundtabelle timeline note with its own
render-cache key so no `Splitting` wording survives when joint assessment is off.

The same `?v=135` run also verified Minijob handling. With cleared storage both
partners started with `Kein Minijob`, `0 EUR`, no exemption and hidden detail
blocks. A pauschal Minijob of `6,000 EUR` stayed outside `zvE`, deducted only
`216 EUR` employee RV, and showed `900 EUR` employer RV, `780 EUR` employer KV
and `120 EUR` employer Pauschsteuer as information; checking the exemption
removed exactly the `216 EUR` while leaving the employer figures unchanged. An
individual Minijob of the same gross raised `taxGross` and regular RV and showed
no Pauschsteuer or separate employer lump sum. The exemption checkbox was
hidden outside the pauschal mode, over-cap values clamped to `7,236 EUR` for
2026 and `7,596 EUR` for the 2027 draft, and the Nettoquote denominator, both
sweep caches and the fixed quote-example numerator behaved as documented while
the voluntary-GKV Auto base followed salary plus Minijob gross. Saved defaults
and the theme toggle included the Minijob mode, amount and exemption, and the
gap bracket's dashed arrow and right-margin `Differenz` label kept their
previous positions.

Additional cache-busted checks (`?v=133`–`?v=135`) confirmed that fresh storage
now starts both partners on **GKV – freiwillig versichert** with Auto bases
`50,000 EUR`, while saved scenarios still load unchanged. The German
**PDF herunterladen** button builds a 55-row input snapshot that includes hidden
Minijob/PKV fields and the theme, expands all details blocks, downloads a dated
PDF directly without calling `window.print()` and restores the previous details
and title. With saved voluntary-GKV Auto insurance, moving Partner
#1's gross changed the displayed contribution base but left both sweep cache
keys, cached data and the break-even/worst-case values untouched; moving it back
restored the original inputs. No console messages, `NaN` or `Infinity` appeared,
and the current build renders eleven SVGs in joint mode.

## Disclaimer

This page is a proof of concept for AI coding training and is **not tax advice**.
Any tax-related data, calculation, or result shown by this page must not be
expected to be correct in any way. Do not use this page for tax-related analysis
or decisions; use it only for vibe-coding purposes.

The 2027/2028 values are draft/prognosis-based and may change. The calculator is a
simplified demo model, not a binding calculation. The scope notice described
above is rendered visibly at the top of `index.html` in every theme and in print.
German tax law on who may provide tax advice (including § 5 StBerG) requires
separate legal review before this page is distributed to colleagues or published.
