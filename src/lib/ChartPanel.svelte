<script>
  import { format } from 'd3-format';
  import { Plot, Line, Dot, AxisX, AxisY, RuleX, RuleY, GridY } from 'svelteplot';
  import InfoTip from '#lib/InfoTip.svelte';
  import { loadSeries, loadSubSeries, parseDate, multiTipDate, priorYearRows } from '#lib/fetchData.js';

  let { config } = $props();

  let rows = $state([]);
  let subData = $state([]);
  let loading = $state(false);
  let loaded = $state(false);
  let error = $state(null);
  let sectionEl = $state(null);

  const EMPTY_HOVER = { datum: null, multiDatum: null, priors: [], priorYears: [], clientX: 0, clientY: 0, flipLeft: false };
  let hovered = $state({ ...EMPTY_HOVER });

  const MARGIN_LEFT = 48;
  const MARGIN_RIGHT = 40;

  async function loadData() {
    if (loaded || loading) return;
    loading = true;
    try {
      if (config.subSeries) {
        subData = await loadSubSeries(config);
      } else {
        rows = await loadSeries(config);
      }
      loaded = true;
    } catch (e) {
      error = e.message ?? 'Failed to load';
    } finally {
      loading = false;
    }
  }

  $effect(() => {
    if (!sectionEl) return;
    const observer = new IntersectionObserver(
      (entries) => { if (entries[0].isIntersecting) loadData(); },
      { rootMargin: '300px' }
    );
    observer.observe(sectionEl);
    return () => observer.disconnect();
  });

  function yMax() {
    if (config.yDomain) return config.yDomain[1];
    const max = Math.max(...rows.map(d => +d[config.valueKey]));
    if (!max || max <= 0) return 1;
    if (max <= 5) return Math.ceil(max) + 1;
    if (max <= 100) return Math.ceil(max / 10) * 10 + 10;
    if (max <= 1000) return Math.ceil(max / 100) * 100;
    return Math.ceil(max / 10000) * 10000;
  }

  // Log scale can't include 0, so the floor is the smallest positive value
  // in the series (rounded down to a friendly power-of-ten-ish step) rather
  // than 0.
  function yMin() {
    if (config.yDomain) return config.yDomain[0];
    if (config.yScale !== 'log') return 0;
    const positive = rows.map(d => +d[config.valueKey]).filter(v => v > 0);
    const min = positive.length ? Math.min(...positive) : 1;
    return Math.max(1, Math.pow(10, Math.floor(Math.log10(min))));
  }

  function yDomainMulti() {
    if (config.yDomain) return config.yDomain;
    const allValues = subData.flatMap(sub => sub.rows.map(d => +d[config.valueKey])).filter(v => !isNaN(v));
    const max = allValues.length ? Math.max(...allValues) : 0;
    let top = 1;
    if (max <= 5) top = Math.ceil(max) + 1;
    else if (max <= 100) top = Math.ceil(max / 10) * 10 + 10;
    else if (max <= 1000) top = Math.ceil(max / 100) * 100;
    else top = Math.ceil(max / 10000) * 10000;
    return [0, top];
  }

  function yTickFormat(d) {
    if (d === 0) return '0';
    if (d >= 1e9) return `${+(d / 1e9).toPrecision(3)}B`;
    if (d >= 1e6) return `${+(d / 1e6).toPrecision(3)}M`;
    if (d >= 1000) return `${+(d / 1000).toPrecision(3)}k`;
    return String(d);
  }

  function latestValue() {
    if (config.subSeries) {
      const firstSub = subData[0];
      if (!firstSub?.rows?.length) return '—';
      return format(config.format)(+firstSub.rows[firstSub.rows.length - 1][config.valueKey]);
    }
    if (!rows.length) return '—';
    return format(config.format)(+rows[rows.length - 1][config.valueKey]);
  }

  function onChartMove(evt) {
    const rect = evt.currentTarget.getBoundingClientRect();
    const mouseX = evt.clientX - rect.left;
    const innerWidth = rect.width - MARGIN_LEFT - MARGIN_RIGHT;
    const fraction = (mouseX - MARGIN_LEFT) / innerWidth;

    if (fraction < 0 || fraction > 1 || !rows.length) {
      hovered = { ...EMPTY_HOVER };
      return;
    }

    const t0 = rows[0].date.getTime();
    const t1 = rows[rows.length - 1].date.getTime();
    const targetTime = t0 + fraction * (t1 - t0);
    const datum = rows.reduce((best, d) =>
      Math.abs(d.date.getTime() - targetTime) < Math.abs(best.date.getTime() - targetTime) ? d : best
    );
    const priors = priorYearRows(rows, datum, config.valueKey);
    hovered = { ...EMPTY_HOVER, datum, priors, clientX: evt.clientX, clientY: evt.clientY, flipLeft: evt.clientX > window.innerWidth * 0.6 };
  }

  function onChartMoveMulti(evt) {
    const rect = evt.currentTarget.getBoundingClientRect();
    const mouseX = evt.clientX - rect.left;
    const innerWidth = rect.width - MARGIN_LEFT - MARGIN_RIGHT;
    const fraction = (mouseX - MARGIN_LEFT) / innerWidth;

    const firstRows = subData[0]?.rows ?? [];
    if (fraction < 0 || fraction > 1 || !firstRows.length) {
      hovered = { ...EMPTY_HOVER };
      return;
    }

    const t0 = firstRows[0].ts;
    const t1 = firstRows[firstRows.length - 1].ts;
    const targetTime = t0 + fraction * (t1 - t0);
    const closest = firstRows.reduce((best, d) =>
      Math.abs(d.ts - targetTime) < Math.abs(best.ts - targetTime) ? d : best
    );
    const multiDatum = subData.map(sub => {
      const datum = sub.rows.find(d => d.ts === closest.ts) ?? closest;
      return {
        key: sub.key,
        label: sub.label,
        color: sub.color,
        datum,
        priors: priorYearRows(sub.rows, datum, config.valueKey)
      };
    });
    // Tooltip columns: one per prior year that any region has data for.
    const priorYears = [...new Set(multiDatum.flatMap(s => s.priors.map(p => p.yearsAgo)))].sort((a, b) => a - b);
    hovered = { ...EMPTY_HOVER, datum: closest, multiDatum, priorYears, clientX: evt.clientX, clientY: evt.clientY, flipLeft: evt.clientX > window.innerWidth * 0.6 };
  }

  function onChartLeave() {
    hovered = { ...EMPTY_HOVER };
  }

  // Vertical reference lines for series with an `annotations` config (e.g.
  // measles-annual's vaccine/elimination dates). Dates are parsed with the
  // same dateFormat as the series itself so they land on the right x
  // position. No text label here — this card is compact; the full label
  // renders on the series detail page instead.
  const annotationDates = $derived(
    (config.annotations ?? []).map(a => parseDate(a.date, config.dateFormat))
  );

  // Series with a `ci: [lowKey, highKey]` config (e.g. flu-ve) are separate
  // point estimates, drawn as dots with confidence-interval whiskers.
  const ciRows = $derived(
    config.ci ? rows.filter(d => d[config.ci[0]] !== '' && d[config.ci[1]] !== '') : []
  );

  // Tooltip heading: the row's own label (e.g. season "2024-25") when the
  // config names one, else the date.
  function tipDate(d) {
    if (config.labelKey && d[config.labelKey]) return d[config.labelKey];
    return d.date.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' });
  }
</script>

<section id={config.id} class="chart-panel" bind:this={sectionEl}>
  <div class="panel-header">
    <div class="panel-title-group">
      <span class="panel-badge">{config.category}</span>
      <h2 class="panel-title">{config.title}{#if config.info}<InfoTip text={config.info} label="What is {config.title}?" />{/if}<a class="panel-anchor" href="#{config.id}" aria-label="Link to {config.title}">#</a></h2>
      <span class="panel-meta">{config.frequency} · {config.source}</span>
    </div>
    <div class="panel-stat">
      <span class="panel-stat-label">Latest</span>
      <span class="panel-stat-value">{loaded ? latestValue() : '—'}</span>
      <span class="panel-stat-unit">{config.unit}</span>
    </div>
  </div>

  {#if error}
    <div class="chart-placeholder chart-error">Failed to load data</div>
  {:else if !loaded}
    <div class="chart-placeholder chart-skeleton" aria-busy="true"></div>
  {:else if config.subSeries}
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
      style="position:relative"
      onpointermove={onChartMoveMulti}
      onpointerleave={onChartLeave}
    >
      <Plot
        height={220}
        marginTop={24} marginBottom={36} marginLeft={MARGIN_LEFT} marginRight={MARGIN_RIGHT}
        x={{ type: 'time' }}
        y={{ domain: yDomainMulti() }}
        style="width:100%"
      >
        <RuleY y={yDomainMulti()[0]} />
        <GridY strokeOpacity={0.2} />
        <AxisX tickSpacing={90} tickFormat={(d) => d instanceof Date ? d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : String(d)} />
        <AxisY tickFormat={yTickFormat} />
        {#each subData as sub}
          <Line data={sub.rows} x="date" y={config.valueKey} stroke={sub.color} strokeWidth={2} />
        {/each}
        {#if hovered.multiDatum}
          {#each hovered.multiDatum as sub}
            <Dot data={sub.priors} x="date" y="value" r={3} fill="var(--white)" stroke={sub.color} strokeWidth={1.5} />
            <Dot data={[sub.datum]} x="date" y={config.valueKey} r={3.5} fill={sub.color} stroke="var(--white)" strokeWidth={1} />
          {/each}
        {/if}
        {#snippet overlay()}
          {#if hovered.multiDatum}
            <div class="tip-box" style="position:fixed; {hovered.flipLeft ? `right:${window.innerWidth - hovered.clientX + 14}px` : `left:${hovered.clientX + 14}px`}; top:{hovered.clientY}px; transform:translateY(-50%); pointer-events:none; grid-template-columns: auto auto repeat({1 + hovered.priorYears.length}, auto)">
              <div class="tip-date">{multiTipDate(hovered.datum.ts, config.dateFormat)}</div>
              {#if hovered.priorYears.length}
                <div class="tip-row">
                  <span></span><span></span>
                  <span class="tip-year">{new Date(hovered.datum.ts).getFullYear()}</span>
                  {#each hovered.priorYears as k}
                    <span class="tip-year">{new Date(hovered.datum.ts).getFullYear() - k}</span>
                  {/each}
                </div>
              {/if}
              {#each hovered.multiDatum as sub}
                <div class="tip-row">
                  <span class="tip-swatch" style="background:{sub.color}"></span>
                  <span class="tip-label">{sub.label}</span>
                  <span class="tip-val">{format(config.format)(+sub.datum[config.valueKey])}{#if !hovered.priorYears.length} <span style="font-size:0.72rem;opacity:0.7">{config.unit}</span>{/if}</span>
                  {#each hovered.priorYears as k}
                    {const p = $derived(sub.priors.find(p => p.yearsAgo === k))}
                    <span class="tip-val tip-prior-val">{p ? format(config.format)(p.value) : '—'}</span>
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
      style="position:relative"
      onpointermove={onChartMove}
      onpointerleave={onChartLeave}
    >
      <Plot
        height={220}
        marginTop={24} marginBottom={36} marginLeft={MARGIN_LEFT} marginRight={MARGIN_RIGHT}
        x={{ type: 'time' }}
        y={{ domain: [yMin(), yMax()], type: config.yScale === 'log' ? 'log' : undefined }}
        style="width:100%"
      >
        {#if config.yScale !== 'log'}
          <RuleY y={0} />
        {/if}
        <GridY strokeOpacity={0.2} />
        <AxisX tickSpacing={90} tickFormat={(d) => d instanceof Date ? d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' }) : String(d)} />
        <AxisY tickFormat={yTickFormat} />
        {#if annotationDates.length}
          <RuleX data={annotationDates} x={(d) => d} stroke="var(--fg-muted)" strokeOpacity={0.5} strokeDasharray="3,3" />
        {/if}
        {#if config.ci}
          <RuleX data={ciRows} x="date" y1={config.ci[0]} y2={config.ci[1]} stroke={config.color ?? 'black'} strokeOpacity={0.5} strokeWidth={2} />
          <Dot data={rows} x="date" y={config.valueKey} r={3} fill={config.color ?? 'black'} />
        {:else}
          <Line data={rows} x="date" y={config.valueKey} stroke={config.color ?? 'black'} strokeWidth={2} />
        {/if}
        {#if hovered.datum}
          <Dot data={hovered.priors} x="date" y="value" r={3} fill="var(--white)" stroke={config.color ?? 'black'} strokeWidth={1.5} />
          <Dot data={[hovered.datum]} x="date" y={config.valueKey} r={3.5} fill={config.color ?? 'black'} stroke="var(--white)" strokeWidth={1} />
        {/if}
        {#snippet overlay()}
          {#if hovered.datum}
            <div class="tip-box" style="position:fixed; {hovered.flipLeft ? `right:${window.innerWidth - hovered.clientX + 14}px` : `left:${hovered.clientX + 14}px`}; top:{hovered.clientY}px; transform:translateY(-50%); pointer-events:none">
              <div class="tip-label">{config.title}</div>
              <div class="tip-date">{tipDate(hovered.datum)}</div>
              <div class="tip-val">{format(config.format)(hovered.datum[config.valueKey])} <span style="font-size:0.72rem;opacity:0.7">{config.unit}</span></div>
              {#if config.ci && hovered.datum[config.ci[0]] !== ''}
                <div class="tip-date">95% CI {hovered.datum[config.ci[0]]} to {hovered.datum[config.ci[1]]}{hovered.datum.preliminary === 'True' ? ' · preliminary' : ''}</div>
              {/if}
              {#each hovered.priors as p}
                <div class="tip-row">
                  <span class="tip-swatch tip-swatch-hollow" style="border-color:{config.color ?? 'black'}"></span>
                  <span class="tip-prior-date">{p.date.toLocaleDateString('en-US', { month: 'short', day: 'numeric', year: 'numeric' })}</span>
                  <span class="tip-val tip-prior-val">{format(config.format)(p.value)}</span>
                </div>
              {/each}
            </div>
          {/if}
        {/snippet}
      </Plot>
    </div>
  {/if}

  <div class="panel-source">Source: <a href="{config.sourceUrl}" target="_blank" rel="noopener">{config.source}</a></div>
</section>

<style>
  .chart-placeholder {
    height: 220px;
    border-radius: 4px;
    margin: 8px 0;
  }

  .chart-skeleton {
    background: linear-gradient(90deg, var(--color-bg-alt, #f0f0f0) 25%, var(--color-bg-alt2, #e0e0e0) 50%, var(--color-bg-alt, #f0f0f0) 75%);
    background-size: 200% 100%;
    animation: shimmer 1.5s infinite;
  }

  .chart-error {
    display: flex;
    align-items: center;
    justify-content: center;
    color: var(--color-muted, #888);
    font-size: 0.85rem;
    border: 1px dashed var(--color-border, #ccc);
  }

  @keyframes shimmer {
    0% { background-position: 200% 0; }
    100% { background-position: -200% 0; }
  }
</style>
