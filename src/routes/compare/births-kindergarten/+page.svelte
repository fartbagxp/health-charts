<script>
  import { format } from 'd3-format';
  import { Plot, Line, AxisX, AxisY, RuleX, RuleY, GridY, Dot, Text } from 'svelteplot';
  import { resolve } from '$app/paths';
  import { loadSeries, indexToCommonBase, ANNUAL_BUCKET } from '#lib/fetchData.js';
  import { SERIES_CONFIG } from '#lib/config.js';

  // A child starting kindergarten in fall Y was mostly born between Sept Y-6
  // and Aug Y-5, so calendar-year births in Y-5 are the closest single-year
  // match. Births are shifted forward by LAG so each point sits on the fall
  // its cohort reaches kindergarten.
  const LAG = 5;
  // Base on the 2008 births peak (IFS's starting point), i.e. the fall 2013
  // kindergarten class.
  const BASE_FALL = 2013;

  // Validated pair (dataviz validate_palette.js): passes lightness, chroma,
  // CVD and contrast on both the light (#ffffff) and dark (#1e1e27) cards.
  // Births use a darker step than the site's #f4a261, which is under 3:1 on white.
  const KINDER_COLOR = '#1a6faf';
  const BIRTHS_COLOR = '#d9692b';

  let series = $state([]); // [{ key, label, unit, format, color, rows: [{ year, date, value, index, pct }] }]
  let loading = $state(true);
  let loadError = $state(null);

  $effect(() => {
    (async () => {
      try {
        const birthsConfig = SERIES_CONFIG['births-annual'];
        const kinderConfig = SERIES_CONFIG['kindergarten-enrollment'];
        const [birthRows, kinderRows] = await Promise.all([loadSeries(birthsConfig), loadSeries(kinderConfig)]);

        const shiftedBirths = birthRows.map(r => ({
          ...r,
          date: new Date(r.date.getFullYear() + LAG, 0, 1)
        }));

        series = indexToCommonBase(
          [
            {
              key: 'kinder',
              label: 'Kindergarten enrollment',
              unit: kinderConfig.unit,
              format: kinderConfig.format,
              color: KINDER_COLOR,
              valueKey: kinderConfig.valueKey,
              rows: kinderRows
            },
            {
              key: 'births',
              label: `Births ${LAG} years earlier`,
              unit: birthsConfig.unit,
              format: birthsConfig.format,
              color: BIRTHS_COLOR,
              valueKey: birthsConfig.valueKey,
              rows: shiftedBirths
            }
          ],
          ANNUAL_BUCKET,
          BASE_FALL
        ).map(s => ({ ...s, rows: s.rows.map(r => ({ ...r, pct: r.index - 100 })) }));
      } catch (e) {
        loadError = e.message ?? 'Failed to load';
      } finally {
        loading = false;
      }
    })();
  });

  const kinder = $derived(series.find(s => s.key === 'kinder'));
  const births = $derived(series.find(s => s.key === 'births'));
  const lastEnrolledFall = $derived(kinder ? kinder.rows[kinder.rows.length - 1].year : null);

  // Births line: solid while the cohort is already in school, dashed for
  // cohorts that haven't reached kindergarten yet (they share the joining point).
  const birthsEnrolled = $derived(births ? births.rows.filter(r => r.year <= lastEnrolledFall) : []);
  const birthsUpcoming = $derived(births ? births.rows.filter(r => r.year >= lastEnrolledFall) : []);

  // svelteplot marks want row objects + accessors; bare Date data in a
  // RuleX/Text breaks the shared x scale (NaN positions, no x axis).
  const schoolMarker = $derived(lastEnrolledFall != null ? [{ date: new Date(lastEnrolledFall, 0, 1), label: 'Not yet in school →' }] : []);

  const endLabels = $derived(series.map(s => ({ ...s.rows[s.rows.length - 1], label: s.key === 'kinder' ? 'Kindergarten' : `Births (${LAG} yrs earlier)` })));

  const allYears = $derived.by(() => {
    const years = new Set();
    for (const s of series) for (const r of s.rows) years.add(r.year);
    return [...years].sort((a, b) => a - b);
  });

  function rowFor(s, year) {
    return s?.rows.find(r => r.year === year) ?? null;
  }

  const fmtChange = (v) => `${v < 0 ? 'down' : 'up'} ${Math.abs(v).toFixed(1)}%`;
  const fmtPct = (v) => `${v > 0 ? '+' : v < 0 ? '−' : ''}${Math.abs(v).toFixed(1)}%`;

  let hoveredYear = $state(null);
  let clientX = $state(0);
  let clientY = $state(0);
  let flipLeft = $state(false);

  const MARGIN_LEFT = 48;
  const MARGIN_RIGHT = 140; // room for the direct end-of-line labels

  function onChartMove(evt) {
    const rect = evt.currentTarget.getBoundingClientRect();
    const mx = evt.clientX - rect.left;
    const innerWidth = rect.width - MARGIN_LEFT - MARGIN_RIGHT;
    const fraction = (mx - MARGIN_LEFT) / innerWidth;

    if (fraction < 0 || fraction > 1 || !allYears.length) { hoveredYear = null; return; }

    const t0 = allYears[0];
    const t1 = allYears[allYears.length - 1];
    const target = t0 + fraction * (t1 - t0);
    hoveredYear = allYears.reduce((best, y) => (Math.abs(y - target) < Math.abs(best - target) ? y : best));
    clientX = evt.clientX;
    clientY = evt.clientY;
    flipLeft = evt.clientX > window.innerWidth * 0.6;
  }

  function onChartLeave() {
    hoveredYear = null;
  }
</script>

<svelte:head><title>Births vs. Kindergarten Enrollment · Health Charts</title></svelte:head>

<div class="series-main">
  <div class="series-header">
    <div>
      <h1>Births vs. Kindergarten Enrollment</h1>
      <p class="series-desc">
        Percent change in U.S. public-school kindergarten enrollment since fall {BASE_FALL}, against the
        percent change in births {LAG} years earlier (since {BASE_FALL - LAG}, the births peak). Each
        birth year is plotted on the fall that cohort reaches kindergarten, so the dashed stretch shows
        classes already born but not yet in school.
        {#if kinder && births}
          {const k = $derived(rowFor(kinder, lastEnrolledFall))}
          {const b = $derived(births.rows[births.rows.length - 1])}
          Kindergarten enrollment is {fmtChange(k.pct)} as of fall {lastEnrolledFall}, and the cohort
          arriving in fall {b.year} is {fmtChange(b.pct)} from {BASE_FALL - LAG}.
        {/if}
        Enrollment also moves for reasons births don't capture, such as the fall 2020 pandemic dip,
        private-school and homeschool shifts, and migration, so the lines track but don't match. See
        <a href={resolve(`/series/births-annual`)}>annual births</a> and
        <a href={resolve(`/series/kindergarten-enrollment`)}>kindergarten enrollment</a> for the raw counts.
      </p>
      <div class="meta-pills">
        <span class="meta-pill">Annual</span>
        <span class="meta-pill">Source: CDC WONDER (Natality) / NCES Common Core of Data</span>
        <span class="meta-pill">Birth &amp; Mortality</span>
      </div>
    </div>
  </div>

  {#if loadError}
    <div class="chart-error-msg">Failed to load data: {loadError}</div>
  {:else if loading}
    <div class="chart-loading-placeholder" aria-busy="true"></div>
  {:else}
    <div class="chart-legend">
      <span class="legend-item"><span class="legend-swatch" style="background:{KINDER_COLOR}"></span>Kindergarten enrollment (fall of school year)</span>
      <span class="legend-item"><span class="legend-swatch" style="background:{BIRTHS_COLOR}"></span>Births {LAG} years earlier</span>
      <span class="legend-item"><span class="legend-swatch legend-dashed" style="border-color:{BIRTHS_COLOR}"></span>Born, not yet in kindergarten</span>
    </div>

    <div
      role="figure"
      aria-label="Line chart of percent change in kindergarten enrollment and in births five years earlier"
      class="chart-wrap"
      style="position:relative"
      onpointermove={onChartMove}
      onpointerleave={onChartLeave}
    >
      <Plot height={420} marginRight={MARGIN_RIGHT} marginLeft={MARGIN_LEFT} x={{ type: 'time' }} y={{ label: `% change since fall ${BASE_FALL}` }} style="width:100%">
        <RuleY y={0} stroke="var(--fg-muted)" strokeOpacity={0.6} />
        <GridY strokeOpacity={0.2} />
        <AxisX tickSpacing={90} tickFormat={(d) => d instanceof Date ? String(d.getFullYear()) : String(d)} />
        <AxisY tickFormat={(v) => `${v > 0 ? '+' : ''}${v}%`} />
        <RuleX data={schoolMarker} x={(d) => d.date} stroke="var(--fg-muted)" strokeOpacity={0.5} strokeDasharray="3,3" />
        <Text data={schoolMarker} x={(d) => d.date} text={(d) => d.label} frameAnchor="top" dy={6} dx={6} fontSize={11} fill="var(--fg-muted)" textAnchor="start" />
        <Line data={kinder.rows} x="date" y="pct" stroke={KINDER_COLOR} strokeWidth={2} />
        <Line data={birthsEnrolled} x="date" y="pct" stroke={BIRTHS_COLOR} strokeWidth={2} />
        <Line data={birthsUpcoming} x="date" y="pct" stroke={BIRTHS_COLOR} strokeWidth={2} strokeDasharray="5,4" />
        <Text data={endLabels} x={(d) => d.date} y={(d) => d.pct} text={(d) => d.label} dx={8} fontSize={12} fill="var(--fg)" textAnchor="start" />
        {#if hoveredYear != null}
          <RuleX data={[{ date: new Date(hoveredYear, 0, 1) }]} x={(d) => d.date} stroke="var(--fg-muted)" strokeOpacity={0.4} />
          {#each series as s}
            {const r = $derived(rowFor(s, hoveredYear))}
            {#if r}
              <Dot data={[r]} x="date" y="pct" fill={s.color} stroke="var(--bg-card)" strokeWidth={2} r={5} />
            {/if}
          {/each}
        {/if}
        {#snippet overlay()}
          {#if hoveredYear != null}
            {const k = $derived(rowFor(kinder, hoveredYear))}
            {const b = $derived(rowFor(births, hoveredYear))}
            <div class="tip-box" style="position:fixed; {flipLeft ? `right:${window.innerWidth - clientX + 14}px` : `left:${clientX + 14}px`}; top:{clientY}px; transform:translateY(-50%); pointer-events:none">
              <div class="tip-date">Kindergarten class of fall {hoveredYear}</div>
              <div class="tip-row">
                <span class="tip-swatch" style="background:{KINDER_COLOR}"></span>
                <span class="tip-label">Enrolled</span>
                <span class="tip-val">{k ? `${format(kinder.format)(k.value)} (${fmtPct(k.pct)})` : 'Not yet reported'}</span>
              </div>
              <div class="tip-row">
                <span class="tip-swatch" style="background:{BIRTHS_COLOR}"></span>
                <span class="tip-label">Born in {hoveredYear - LAG}</span>
                <span class="tip-val">{b ? `${format(births.format)(b.value)} (${fmtPct(b.pct)})` : 'No data'}</span>
              </div>
            </div>
          {/if}
        {/snippet}
      </Plot>
    </div>

    <details class="table-view">
      <summary>Table view</summary>
      <div class="table-scroll">
        <table>
          <thead>
            <tr>
              <th>Fall</th>
              <th>Kindergarten enrollment</th>
              <th>% change</th>
              <th>Birth year</th>
              <th>Births</th>
              <th>% change</th>
            </tr>
          </thead>
          <tbody>
            {#each allYears as year}
              {const k = $derived(rowFor(kinder, year))}
              {const b = $derived(rowFor(births, year))}
              <tr>
                <td>{year}</td>
                <td>{k ? format(kinder.format)(k.value) : '—'}</td>
                <td>{k ? fmtPct(k.pct) : '—'}</td>
                <td>{year - LAG}</td>
                <td>{b ? format(births.format)(b.value) : '—'}</td>
                <td>{b ? fmtPct(b.pct) : '—'}</td>
              </tr>
            {/each}
          </tbody>
        </table>
      </div>
    </details>
  {/if}

  <p class="chart-source">
    Sources: <a href="https://wonder.cdc.gov/natality.html" target="_blank" rel="noopener">CDC WONDER Natality</a>
    · <a href="https://nces.ed.gov/programs/digest/d25/tables/dt25_203.10.asp" target="_blank" rel="noopener">NCES Digest of Education Statistics, Table 203.10</a>
    (public schools, 50 states + DC; enrollment rounded to thousands). Inspired by
    <a href="https://ifstudies.org/insights?id=4675" target="_blank" rel="noopener">IFS, “Declining births pushing school enrollments down”</a>.
  </p>
</div>

<style>
  .legend-dashed {
    background: none !important;
    border-top: 2px dashed;
    height: 0;
    align-self: center;
  }

  .chart-loading-placeholder {
    height: 420px;
    border-radius: 4px;
    background: linear-gradient(90deg, var(--color-bg-alt, #f0f0f0) 25%, var(--color-bg-alt2, #e0e0e0) 50%, var(--color-bg-alt, #f0f0f0) 75%);
    background-size: 200% 100%;
    animation: shimmer 1.5s infinite;
    margin: 8px 0;
  }

  .chart-error-msg {
    height: 420px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--color-muted, #888);
    font-size: 0.85rem;
    border: 1px dashed var(--color-border, #ccc);
    border-radius: 4px;
  }

  @keyframes shimmer {
    0% { background-position: 200% 0; }
    100% { background-position: -200% 0; }
  }

  .table-view {
    margin: 1.5rem 0;
    font-size: 0.875rem;
  }

  .table-view summary {
    cursor: pointer;
    font-weight: 600;
    color: var(--fg-mid);
    margin-bottom: 0.5rem;
  }

  .table-scroll {
    overflow-x: auto;
  }

  table {
    border-collapse: collapse;
    width: 100%;
    min-width: 480px;
  }

  th, td {
    text-align: right;
    padding: 0.35rem 0.6rem;
    border-bottom: 1px solid var(--border);
    font-variant-numeric: tabular-nums;
    white-space: nowrap;
  }

  th:first-child, td:first-child {
    text-align: left;
  }

  th {
    color: var(--fg-mid);
    font-weight: 600;
    font-size: 0.8rem;
  }
</style>
