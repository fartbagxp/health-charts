<script>
  import { format } from 'd3-format';
  import { Plot, Line, Dot, AxisX, AxisY, RuleX, RuleY, GridY, Text } from 'svelteplot';
  import InfoTip from '#lib/InfoTip.svelte';
  import { loadSeries, loadSubSeries, parseDate, formatISODate, multiTipDate, priorYearRows } from '#lib/fetchData.js';

  let { data } = $props();
  const config = $derived(data.config);
  const isMulti = $derived(!!config.subSeries);
  const fmt = $derived(format(config.format));

  let rows = $state([]);
  let subData = $state([]);
  let loading = $state(true);
  let loadError = $state(null);

  $effect(() => {
    const cfg = config;
    rows = [];
    subData = [];
    loading = true;
    loadError = null;

    (async () => {
      try {
        if (cfg.subSeries) {
          subData = await loadSubSeries(cfg);
        } else {
          rows = await loadSeries(cfg);
        }
      } catch (e) {
        loadError = e.message ?? 'Failed to load';
      } finally {
        loading = false;
      }
    })();
  });

  const normRows = $derived(rows.map(d => ({ date: d.date, value: +d[config.valueKey] })));

  // svelteplot's auto domain doesn't reliably span every Line in a
  // multi-series plot (peaks get clipped), so take the max across all
  // sub-series explicitly.
  const multiYDomain = $derived.by(() => {
    if (config.yDomain) return config.yDomain;
    const vals = subData.flatMap(s => s.rows.map(d => +d[config.valueKey])).filter(v => !isNaN(v));
    return [0, vals.length ? Math.max(...vals) : 1];
  });

  // Vertical reference lines + labels for series with an `annotations`
  // config (e.g. measles-annual's vaccine/elimination dates). Dates are
  // parsed with the series' own dateFormat so they land on the right x
  // position.
  const annotationRows = $derived(
    (config.annotations ?? []).map(a => ({ date: parseDate(a.date, config.dateFormat), label: a.label }))
  );
  const values = $derived(rows.map(d => +d[config.valueKey]));

  // Point estimates with confidence intervals (see ChartPanel's ciRows).
  const ciRows = $derived(
    config.ci ? rows.filter(d => d[config.ci[0]] !== '' && d[config.ci[1]] !== '') : []
  );
  const singleY = $derived(
    config.yScale === 'log' ? { type: 'log', domain: [yMinLog, Math.max(...values, 1)] }
    : config.ci && config.yDomain ? { domain: config.yDomain }
    : undefined
  );
  function tipDate(d) {
    if (config.labelKey && d[config.labelKey]) return d[config.labelKey];
    return d.date.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
  }

  // Log scale can't include 0, so the floor is the smallest positive value
  // in the series (rounded down to a friendly power-of-ten-ish step).
  const yMinLog = $derived.by(() => {
    const positive = values.filter(v => v > 0);
    const min = positive.length ? Math.min(...positive) : 1;
    return Math.max(1, Math.pow(10, Math.floor(Math.log10(min))));
  });

  const latestVal = $derived(isMulti
    ? fmt(+(subData[0]?.rows?.at(-1)?.[config.valueKey] ?? 0))
    : values.length ? fmt(values[values.length - 1]) : '—');
  const peakVal = $derived(isMulti
    ? fmt(Math.max(...subData.flatMap(s => s.rows.map(d => +d[config.valueKey]))))
    : values.length ? fmt(Math.max(...values)) : '—');
  const avgVal = $derived(isMulti
    ? (() => {
        const firstRows = subData[0]?.rows ?? [];
        const v = firstRows.map(d => +d[config.valueKey]);
        return v.length ? fmt(Math.round(v.reduce((a, b) => a + b, 0) / v.length)) : '—';
      })()
    : values.length ? fmt(Math.round(values.reduce((a, b) => a + b, 0) / values.length)) : '—');

  let hoveredDatum = $state(null);
  let multiDatum = $state(null);
  // Same point in the calendar for previous years (see priorYearRows).
  // Single series: hoveredDatum's matches. Multi: the union of years any
  // sub-series has, which become tooltip columns.
  let priors = $state([]);
  let priorYears = $state([]);
  let clientX = $state(0);
  let clientY = $state(0);
  let flipLeft = $state(false);

  const MARGIN_LEFT = 40;
  const MARGIN_RIGHT = 40;

  function onChartMove(evt) {
    const rect = evt.currentTarget.getBoundingClientRect();
    const mx = evt.clientX - rect.left;
    const innerWidth = rect.width - MARGIN_LEFT - MARGIN_RIGHT;
    const fraction = (mx - MARGIN_LEFT) / innerWidth;

    if (fraction < 0 || fraction > 1 || !rows.length) { hoveredDatum = null; return; }

    const t0 = rows[0].date.getTime();
    const t1 = rows[rows.length - 1].date.getTime();
    const targetTime = t0 + fraction * (t1 - t0);
    hoveredDatum = rows.reduce((best, d) =>
      Math.abs(d.date.getTime() - targetTime) < Math.abs(best.date.getTime() - targetTime) ? d : best
    );
    priors = priorYearRows(rows, hoveredDatum, config.valueKey);
    clientX = evt.clientX;
    clientY = evt.clientY;
    flipLeft = evt.clientX > window.innerWidth * 0.6;
  }

  function onChartMoveMulti(evt) {
    const rect = evt.currentTarget.getBoundingClientRect();
    const mx = evt.clientX - rect.left;
    const innerWidth = rect.width - MARGIN_LEFT - MARGIN_RIGHT;
    const fraction = (mx - MARGIN_LEFT) / innerWidth;

    const firstRows = subData[0]?.rows ?? [];
    if (fraction < 0 || fraction > 1 || !firstRows.length) { hoveredDatum = null; multiDatum = null; return; }

    const t0 = firstRows[0].ts;
    const t1 = firstRows[firstRows.length - 1].ts;
    const targetTime = t0 + fraction * (t1 - t0);
    const closest = firstRows.reduce((best, d) =>
      Math.abs(d.ts - targetTime) < Math.abs(best.ts - targetTime) ? d : best
    );
    hoveredDatum = closest;
    multiDatum = subData.map(sub => {
      const datum = sub.rows.find(d => d.ts === closest.ts) ?? closest;
      return {
        key: sub.key,
        label: sub.label,
        color: sub.color,
        datum,
        priors: priorYearRows(sub.rows, datum, config.valueKey)
      };
    });
    priorYears = [...new Set(multiDatum.flatMap(s => s.priors.map(p => p.yearsAgo)))].sort((a, b) => a - b);
    clientX = evt.clientX;
    clientY = evt.clientY;
    flipLeft = evt.clientX > window.innerWidth * 0.6;
  }

  function downloadCSV() {
    if (isMulti) {
      const firstRows = subData[0]?.rows ?? [];
      const headers = ['Date', ...subData.map(s => s.label)];
      const lines = [
        headers.join(','),
        ...firstRows.map(d => {
          const vals = subData.map(sub => {
            const match = sub.rows.find(r => r.ts === d.ts);
            return match ? match[config.valueKey] : '';
          });
          return [formatISODate(new Date(d.ts)), ...vals].join(',');
        })
      ];
      const blob = new Blob([lines.join('\n')], { type: 'text/csv' });
      const url = URL.createObjectURL(blob);
      const a = Object.assign(document.createElement('a'), { href: url, download: `${config.id}-data.csv` });
      a.click();
      URL.revokeObjectURL(url);
    } else {
      const extra = [config.labelKey, ...(config.ci ?? [])].filter(Boolean);
      const lines = [
        ['Date', config.valueKey, ...extra].join(','),
        ...rows.map(d => [formatISODate(d.date), d[config.valueKey], ...extra.map(k => d[k])].join(','))
      ];
      const blob = new Blob([lines.join('\n')], { type: 'text/csv' });
      const url = URL.createObjectURL(blob);
      const a = Object.assign(document.createElement('a'), { href: url, download: `${config.id}-data.csv` });
      a.click();
      URL.revokeObjectURL(url);
    }
  }
</script>

<svelte:head><title>{config.title} · Health Charts</title></svelte:head>

<div class="series-main">
  <div class="series-header">
    <div>
      <h1>{config.title}{#if config.info}<InfoTip text={config.info} label="What is {config.title}?" />{/if}</h1>
      <p class="series-desc">{config.description}</p>
      <div class="meta-pills">
        <span class="meta-pill">{config.frequency}</span>
        <span class="meta-pill"><a href="{config.sourceUrl}" target="_blank" rel="noopener">Source: {config.source}</a></span>
        <span class="meta-pill">{config.category}</span>
      </div>
    </div>
    <button class="btn-download" onclick={downloadCSV} disabled={loading || !!loadError}>↓ Download CSV</button>
  </div>

  {#if loadError}
    <div class="chart-error-msg">Failed to load data: {loadError}</div>
  {:else if loading}
    <div class="chart-loading-placeholder" aria-busy="true"></div>
  {:else if isMulti}
    <div class="chart-legend">
      {#each subData as sub}
        <span class="legend-item">
          <span class="legend-swatch" style="background:{sub.color}"></span>
          {sub.label}
        </span>
      {/each}
    </div>

    <div
      role="figure"
      class="chart-wrap"
      style="position:relative"
      onpointermove={onChartMoveMulti}
      onpointerleave={() => { hoveredDatum = null; multiDatum = null; }}
    >
      <Plot height={420} marginLeft={MARGIN_LEFT} marginRight={MARGIN_RIGHT} x={{ type: 'time' }} y={{ domain: multiYDomain, nice: true }} style="width:100%">
        <RuleY y={multiYDomain[0]} />
        <GridY strokeOpacity={0.2} />
        <AxisX tickSpacing={90} tickFormat={(d) => d instanceof Date ? d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : String(d)} />
        <AxisY />
        {#each subData as sub}
          <Line data={sub.rows} x="date" y={config.valueKey} stroke={sub.color} strokeWidth={2} />
        {/each}
        {#if hoveredDatum && multiDatum}
          {#each multiDatum as sub}
            <Dot data={sub.priors} x="date" y="value" r={3.5} fill="var(--white)" stroke={sub.color} strokeWidth={1.5} />
            <Dot data={[sub.datum]} x="date" y={config.valueKey} r={4} fill={sub.color} stroke="var(--white)" strokeWidth={1} />
          {/each}
        {/if}
        {#snippet overlay()}
          {#if hoveredDatum && multiDatum}
            <div class="tip-box" style="position:fixed; {flipLeft ? `right:${window.innerWidth - clientX + 14}px` : `left:${clientX + 14}px`}; top:{clientY}px; transform:translateY(-50%); pointer-events:none; grid-template-columns: auto auto repeat({1 + priorYears.length}, auto)">
              <div class="tip-date">{multiTipDate(hoveredDatum.ts, config.dateFormat)}</div>
              {#if priorYears.length}
                <div class="tip-row">
                  <span></span><span></span>
                  <span class="tip-year">{new Date(hoveredDatum.ts).getFullYear()}</span>
                  {#each priorYears as k}
                    <span class="tip-year">{new Date(hoveredDatum.ts).getFullYear() - k}</span>
                  {/each}
                </div>
              {/if}
              {#each multiDatum as sub}
                <div class="tip-row">
                  <span class="tip-swatch" style="background:{sub.color}"></span>
                  <span class="tip-label">{sub.label}</span>
                  <span class="tip-val">{fmt(+sub.datum[config.valueKey])}{#if !priorYears.length} <span style="font-size:0.72rem;opacity:0.7">{config.unit}</span>{/if}</span>
                  {#each priorYears as k}
                    {const p = $derived(sub.priors.find(p => p.yearsAgo === k))}
                    <span class="tip-val tip-prior-val">{p ? fmt(p.value) : '—'}</span>
                  {/each}
                </div>
              {/each}
            </div>
          {/if}
        {/snippet}
      </Plot>
    </div>
  {:else}
    <div
      role="figure"
      class="chart-wrap"
      style="position:relative"
      onpointermove={onChartMove}
      onpointerleave={() => { hoveredDatum = null; }}
    >
      <Plot height={420} marginLeft={MARGIN_LEFT} marginRight={MARGIN_RIGHT} x={{ type: 'time' }} y={singleY} style="width:100%">
        {#if config.yScale !== 'log'}
          <RuleY y={0} />
        {/if}
        <GridY strokeOpacity={0.2} />
        <AxisX tickSpacing={90} tickFormat={(d) => d instanceof Date ? d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : String(d)} />
        <AxisY />
        {#if annotationRows.length}
          <RuleX data={annotationRows} x={(d) => d.date} stroke="var(--fg-muted)" strokeOpacity={0.5} strokeDasharray="3,3" />
          <Text
            data={annotationRows}
            x={(d) => d.date}
            text={(d) => d.label}
            frameAnchor="top"
            dy={6}
            dx={4}
            fontSize={11}
            fill="var(--fg-muted)"
            textAnchor="start"
          />
        {/if}
        {#if config.ci}
          <RuleX data={ciRows} x="date" y1={config.ci[0]} y2={config.ci[1]} stroke={config.color ?? 'black'} strokeOpacity={0.5} strokeWidth={2.5} />
          <Dot data={normRows} x="date" y="value" r={4} fill={config.color ?? 'black'} />
        {:else}
          <Line data={normRows} x="date" y="value" stroke={config.color ?? 'black'} strokeWidth={2} />
        {/if}
        {#if hoveredDatum}
          <Dot data={priors} x="date" y="value" r={3.5} fill="var(--white)" stroke={config.color ?? 'black'} strokeWidth={1.5} />
          <Dot data={[hoveredDatum]} x="date" y={config.valueKey} r={4} fill={config.color ?? 'black'} stroke="var(--white)" strokeWidth={1} />
        {/if}
        {#snippet overlay()}
          {#if hoveredDatum}
            <div class="tip-box" style="position:fixed; {flipLeft ? `right:${window.innerWidth - clientX + 14}px` : `left:${clientX + 14}px`}; top:{clientY}px; transform:translateY(-50%); pointer-events:none">
              <div class="tip-label">{config.title}</div>
              <div class="tip-date">{tipDate(hoveredDatum)}</div>
              <div class="tip-val">{fmt(+hoveredDatum[config.valueKey])} <span style="font-size:0.72rem;opacity:0.7">{config.unit}</span></div>
              {#if config.ci && hoveredDatum[config.ci[0]] !== ''}
                <div class="tip-date">95% CI {hoveredDatum[config.ci[0]]} to {hoveredDatum[config.ci[1]]}{hoveredDatum.preliminary === 'True' ? ' · preliminary' : ''}</div>
              {/if}
              {#each priors as p}
                <div class="tip-row">
                  <span class="tip-swatch tip-swatch-hollow" style="border-color:{config.color ?? 'black'}"></span>
                  <span class="tip-prior-date">{p.date.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })}</span>
                  <span class="tip-val tip-prior-val">{fmt(p.value)}</span>
                </div>
              {/each}
            </div>
          {/if}
        {/snippet}
      </Plot>
    </div>
  {/if}

  <p class="chart-source">Source: <a href="{config.sourceUrl}" target="_blank" rel="noopener">{config.source}</a></p>

  <div class="metrics-grid">
    <div class="metric-card">
      <h3>Latest Value</h3>
      <p class="metric-value">{latestVal}</p>
      <p class="metric-unit">{config.unit}</p>
    </div>
    <div class="metric-card">
      <h3>Peak Value</h3>
      <p class="metric-value">{peakVal}</p>
      <p class="metric-unit">{config.unit}</p>
    </div>
    <div class="metric-card">
      <h3>Period Average</h3>
      <p class="metric-value">{avgVal}</p>
      <p class="metric-unit">{config.unit}</p>
    </div>
  </div>
</div>

<style>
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
</style>
