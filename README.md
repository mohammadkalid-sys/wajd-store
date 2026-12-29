<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<html>
<head>
	<meta http-equiv="content-type" content="text/html; charset=windows-1252"/>
	<title></title>
	<meta name="generator" content="Trio Office 6.2.8.2 (Windows)"/>
	<meta name="created" content="00:00:00"/>
	<meta name="changed" content="2026-12-30T00:08:23.993000000"/>
	<style type="text/css">
		@page { size: 21cm 29.7cm; margin: 2cm }
		p { margin-bottom: 0.25cm; line-height: 115%; background: transparent }
		pre { background: transparent }
		pre.western { font-family: "Courier New", monospace; font-size: 10pt }
		pre.cjk { font-family: "NSimSun", monospace; font-size: 10pt }
		pre.ctl { font-family: "Courier New", monospace; font-size: 10pt }
		a:link { color: #000080; so-language: zxx; text-decoration: underline }
		a:visited { color: #800000; so-language: zxx; text-decoration: underline }
	</style>
</head>
<body lang="zh-CN" link="#000080" vlink="#800000" dir="ltr"><pre class="ctl"><span lang="en-US">&lt;!DOCTYPE html&gt;<br/>
&lt;html lang=&quot;ar&quot; dir=&quot;rtl&quot;&gt;<br/>
&lt;head&gt;<br/>
  &lt;meta charset=&quot;UTF-8&quot; /&gt;<br/>
  &lt;meta name=&quot;viewport&quot; content=&quot;width=device-width, initial-scale=1.0&quot; /&gt;<br/>
  &lt;title&gt;</span><span lang="ar-SA">&#1608;&#1614;&#1580;&#1583; &mdash; </span><span lang="en-US">WAJD | </span><span lang="ar-SA">&#1605;&#1578;&#1580;&#1585;&#1603; &#1575;&#1604;&#1573;&#1604;&#1603;&#1578;&#1585;&#1608;&#1606;&#1610; &#1575;&#1604;&#1588;&#1575;&#1605;&#1604;</span><span lang="en-US">&lt;/title&gt;<br/>
  &lt;style&gt;<br/>
    :root {<br/>
      --bg: #f6f2ea;<br/>
      --surface: #fffdf9;<br/>
      --surface-2: #efe9dd;<br/>
      --text: #221d17;<br/>
      --muted: #6c6257;<br/>
      --gold: #b89246;<br/>
      --gold-dark: #8e6c2b;<br/>
      --border: #dfd5c3;<br/>
      --ok: #1f6f4a;<br/>
      --warn: #9a5b13;<br/>
    }<br/>
    * { box-sizing: border-box; }<br/>
    body {<br/>
      margin: 0;<br/>
      font-family: system-ui, -apple-system, &quot;Segoe UI&quot;, Tahoma, Arial, sans-serif;<br/>
      background: var(--bg);<br/>
      color: var(--text);<br/>
      line-height: 1.6;<br/>
    }<br/>
    header {<br/>
      position: sticky;<br/>
      top: 0;<br/>
      z-index: 20;<br/>
      background: rgba(255, 253, 249, 0.95);<br/>
      backdrop-filter: blur(8px);<br/>
      border-bottom: 1px solid var(--border);<br/>
    }<br/>
    .wrap { max-width: 1160px; margin: 0 auto; padding: 0 16px; }<br/>
    .nav {<br/>
      display: flex;<br/>
      flex-wrap: wrap;<br/>
      align-items: center;<br/>
      justify-content: space-between;<br/>
      gap: 12px;<br/>
      padding: 12px 0;<br/>
    }<br/>
    .brand { display: flex; flex-direction: column; }<br/>
    .brand strong { font-size: 1.45rem; color: var(--gold-dark); letter-spacing: 0.5px; }<br/>
    .brand span { font-size: 0.78rem; color: var(--muted); }<br/>
    .nav-actions { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }<br/>
    button, input, select, textarea {<br/>
      font: inherit;<br/>
      border-radius: 10px;<br/>
      border: 1px solid var(--border);<br/>
      padding: 8px 12px;<br/>
      background: var(--surface);<br/>
      color: var(--text);<br/>
    }<br/>
    button { cursor: pointer; transition: 0.15s ease; }<br/>
    .btn-gold {<br/>
      background: linear-gradient(135deg, var(--gold), var(--gold-dark));<br/>
      color: #fff;<br/>
      border: none;<br/>
      font-weight: 600;<br/>
    }<br/>
    .btn-soft { background: var(--surface-2); }<br/>
    .cats-bar {<br/>
      display: flex;<br/>
      gap: 8px;<br/>
      overflow-x: auto;<br/>
      padding: 10px 0;<br/>
      border-top: 1px solid var(--border);<br/>
    }<br/>
    .cat-pill {<br/>
      white-space: nowrap;<br/>
      padding: 6px 14px;<br/>
      border-radius: 999px;<br/>
      background: var(--surface);<br/>
      border: 1px solid var(--border);<br/>
      font-size: 0.92rem;<br/>
    }<br/>
    .cat-pill.active {<br/>
      background: var(--gold-dark);<br/>
      color: #fff;<br/>
      border-color: var(--gold-dark);<br/>
    }<br/>
    .hero {<br/>
      margin: 20px 0;<br/>
      padding: 32px 24px;<br/>
      border-radius: 18px;<br/>
      background: linear-gradient(135deg, #fffdf9 0%, #efe6d4 100%);<br/>
      border: 1px solid var(--border);<br/>
      display: grid;<br/>
      gap: 12px;<br/>
    }<br/>
    .hero h1 { margin: 0; font-size: clamp(1.5rem, 3vw, 2.2rem); }<br/>
    .trust-grid {<br/>
      display: grid;<br/>
      grid-template-columns: repeat(auto-fit, minmax(190px, 1fr));<br/>
      gap: 12px;<br/>
      margin: 16px 0 28px;<br/>
    }<br/>
    .trust-card {<br/>
      background: var(--surface);<br/>
      border: 1px solid var(--border);<br/>
      border-radius: 14px;<br/>
      padding: 14px;<br/>
      text-align: center;<br/>
      font-weight: 600;<br/>
    }<br/>
    h2 { margin: 26px 0 12px; font-size: 1.35rem; }<br/>
    .grid {<br/>
      display: grid;<br/>
      grid-template-columns: repeat(auto-fill, minmax(235px, 1fr));<br/>
      gap: 16px;<br/>
    }<br/>
    .card {<br/>
      background: var(--surface);<br/>
      border: 1px solid var(--border);<br/>
      border-radius: 16px;<br/>
      padding: 14px;<br/>
      display: flex;<br/>
      flex-direction: column;<br/>
      gap: 8px;<br/>
    }<br/>
    .badge {<br/>
      align-self: flex-start;<br/>
      background: #f6e7c6;<br/>
      color: var(--gold-dark);<br/>
      font-size: 0.78rem;<br/>
      font-weight: 700;<br/>
      padding: 2px 9px;<br/>
      border-radius: 999px;<br/>
    }<br/>
    .price { font-weight: 700; font-size: 1.05rem; color: var(--gold-dark); }<br/>
    .muted { color: var(--muted); font-size: 0.9rem; }<br/>
    .panel {<br/>
      background: var(--surface);<br/>
      border: 1px solid var(--border);<br/>
      border-radius: 16px;<br/>
      padding: 20px;<br/>
      margin: 24px 0;<br/>
    }<br/>
    table { width: 100%; border-collapse: collapse; font-size: 0.92rem; }<br/>
    th, td { border-bottom: 1px solid var(--border); padding: 8px; text-align: right; }<br/>
    .modal-backdrop {<br/>
      position: fixed;<br/>
      inset: 0;<br/>
      background: rgba(34, 29, 23, 0.55);<br/>
      display: none;<br/>
      align-items: center;<br/>
      justify-content: center;<br/>
      padding: 16px;<br/>
      z-index: 50;<br/>
    }<br/>
    .modal-backdrop.open { display: flex; }<br/>
    .modal {<br/>
      width: 100%;<br/>
      max-width: 460px;<br/>
      background: var(--surface);<br/>
      border-radius: 16px;<br/>
      padding: 20px;<br/>
      border: 1px solid var(--border);<br/>
      display: grid;<br/>
      gap: 10px;<br/>
    }<br/>
    footer {<br/>
      margin-top: 40px;<br/>
      padding: 24px 0;<br/>
      border-top: 1px solid var(--border);<br/>
      text-align: center;<br/>
      color: var(--muted);<br/>
      font-size: 0.9rem;<br/>
    }<br/>
    .hidden { display: none; }<br/>
  &lt;/style&gt;<br/>
&lt;/head&gt;<br/>
&lt;body&gt;<br/>
  &lt;header&gt;<br/>
    &lt;div class=&quot;wrap&quot;&gt;<br/>
      &lt;div class=&quot;nav&quot;&gt;<br/>
        &lt;div class=&quot;brand&quot;&gt;<br/>
          &lt;strong&gt;</span><span lang="ar-SA">&#1608;&#1614;&#1580;&#1583; &mdash; </span><span lang="en-US">WAJD&lt;/strong&gt;<br/>
          &lt;span&gt;</span><span lang="ar-SA">&#1605;&#1578;&#1580;&#1585;&#1603; &#1575;&#1604;&#1573;&#1604;&#1603;&#1578;&#1585;&#1608;&#1606;&#1610; &#1575;&#1604;&#1588;&#1575;&#1605;&#1604;</span><span lang="en-US">&lt;/span&gt;<br/>
        &lt;/div&gt;<br/>
        &lt;input id=&quot;searchInput&quot; type=&quot;search&quot; placeholder=&quot;</span><span lang="ar-SA">&#1575;&#1576;&#1581;&#1579; &#1593;&#1606; &#1605;&#1606;&#1578;&#1580;</span><span lang="en-US">...&quot; style=&quot;min-width: 210px;&quot; /&gt;<br/>
        &lt;div class=&quot;nav-actions&quot;&gt;<br/>
          &lt;button class=&quot;btn-soft&quot; id=&quot;btnAuth&quot;&gt;</span><span lang="ar-SA">&#1578;&#1587;&#1580;&#1610;&#1604; </span><span lang="en-US">/ </span><span lang="ar-SA">&#1581;&#1587;&#1575;&#1576;</span><span lang="en-US">&lt;/button&gt;<br/>
          &lt;button class=&quot;btn-soft&quot; id=&quot;btnCart&quot;&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1587;&#1604;&#1577; </span><span lang="en-US">(&lt;span id=&quot;cartCount&quot;&gt;0&lt;/span&gt;)&lt;/button&gt;<br/>
          &lt;button class=&quot;btn-gold&quot; id=&quot;btnAdminToggle&quot;&gt;</span><span lang="ar-SA">&#1604;&#1608;&#1581;&#1577; &#1575;&#1604;&#1578;&#1581;&#1603;&#1605;</span><span lang="en-US">&lt;/button&gt;<br/>
        &lt;/div&gt;<br/>
      &lt;/div&gt;<br/>
      &lt;div class=&quot;cats-bar&quot; id=&quot;catsBar&quot;&gt;&lt;/div&gt;<br/>
    &lt;/div&gt;<br/>
  &lt;/header&gt;<br/>
<br/>
  &lt;main class=&quot;wrap&quot;&gt;<br/>
    &lt;section id=&quot;storeView&quot;&gt;<br/>
      &lt;div class=&quot;hero&quot;&gt;<br/>
        &lt;span class=&quot;badge&quot;&gt;</span><span lang="ar-SA">&#1578;&#1588;&#1603;&#1610;&#1604;&#1577; &#1608;&#1614;&#1580;&#1583; &#1575;&#1604;&#1605;&#1582;&#1578;&#1575;&#1585;&#1577;</span><span lang="en-US">&lt;/span&gt;<br/>
        &lt;h1&gt;</span><span lang="ar-SA">&#1575;&#1603;&#1578;&#1588;&#1601; &#1571;&#1581;&#1583;&#1579; &#1575;&#1604;&#1605;&#1606;&#1578;&#1580;&#1575;&#1578; &#1576;&#1593;&#1606;&#1575;&#1610;&#1577; &#1608;&#1580;&#1608;&#1583;&#1577; &#1578;&#1583;&#1608;&#1605;</span><span lang="en-US">&lt;/h1&gt;<br/>
        &lt;p class=&quot;muted&quot;&gt;</span><span lang="ar-SA">&#1578;&#1589;&#1601;&#1581; &#1576;&#1581;&#1585;&#1610;&#1577; &#1580;&#1605;&#1610;&#1593; &#1575;&#1604;&#1571;&#1602;&#1587;&#1575;&#1605;&#1548; &#1608;&#1593;&#1606;&#1583; &#1575;&#1604;&#1573;&#1590;&#1575;&#1601;&#1577; &#1604;&#1604;&#1587;&#1604;&#1577; &#1571;&#1608; &#1573;&#1578;&#1605;&#1575;&#1605; &#1575;&#1604;&#1591;&#1604;&#1576; &#1610;&#1615;&#1606;&#1588;&#1571; &#1605;&#1604;&#1601;&#1603; &#1608;&#1610;&#1589;&#1583;&#1585; &#1585;&#1602;&#1605; &#1591;&#1604;&#1576; &#1601;&#1585;&#1610;&#1583;</span><span lang="en-US">.&lt;/p&gt;<br/>
        &lt;div&gt;<br/>
          &lt;button class=&quot;btn-gold&quot; onclick=&quot;document.getElementById('varietySection').scrollIntoView({behavior:'smooth'})&quot;&gt;</span><span lang="ar-SA">&#1578;&#1587;&#1608;&#1602; &#1575;&#1604;&#1593;&#1585;&#1608;&#1590; &#1575;&#1604;&#1570;&#1606;</span><span lang="en-US">&lt;/button&gt;<br/>
        &lt;/div&gt;<br/>
      &lt;/div&gt;<br/>
<br/>
      &lt;div class=&quot;trust-grid&quot;&gt;<br/>
        &lt;div class=&quot;trust-card&quot;&gt;</span><span lang="ar-SA">&#1578;&#1608;&#1589;&#1610;&#1604; &#1587;&#1585;&#1610;&#1593;</span><span lang="en-US">&lt;/div&gt;<br/>
        &lt;div class=&quot;trust-card&quot;&gt;</span><span lang="ar-SA">&#1583;&#1601;&#1593; &#1570;&#1605;&#1606;</span><span lang="en-US">&lt;/div&gt;<br/>
        &lt;div class=&quot;trust-card&quot;&gt;</span><span lang="ar-SA">&#1573;&#1585;&#1580;&#1575;&#1593; &#1587;&#1607;&#1604;</span><span lang="en-US">&lt;/div&gt;<br/>
        &lt;div class=&quot;trust-card&quot;&gt;</span><span lang="ar-SA">&#1583;&#1593;&#1605; </span><span lang="en-US">24/7&lt;/div&gt;<br/>
      &lt;/div&gt;<br/>
<br/>
      &lt;div id=&quot;varietySection&quot;&gt;<br/>
        &lt;h2&gt;</span><span lang="ar-SA">&#1605;&#1578;&#1606;&#1608;&#1593;&#1575;&#1578; </span><span lang="en-US">(</span><span lang="ar-SA">&#1593;&#1585;&#1608;&#1590; &#1608;&#1578;&#1582;&#1601;&#1610;&#1590;&#1575;&#1578;</span><span lang="en-US">)&lt;/h2&gt;<br/>
        &lt;div class=&quot;grid&quot; id=&quot;varietyGrid&quot;&gt;&lt;/div&gt;<br/>
      &lt;/div&gt;<br/>
<br/>
      &lt;h2&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1605;&#1606;&#1578;&#1580;&#1575;&#1578;</span><span lang="en-US">&lt;/h2&gt;<br/>
      &lt;div class=&quot;grid&quot; id=&quot;productsGrid&quot;&gt;&lt;/div&gt;<br/>
    &lt;/section&gt;<br/>
<br/>
    &lt;section id=&quot;adminView&quot; class=&quot;panel hidden&quot;&gt;<br/>
      &lt;div style=&quot;display:flex; flex-wrap:wrap; justify-content:space-between; gap:10px; align-items:center;&quot;&gt;<br/>
        &lt;h2 style=&quot;margin:0;&quot;&gt;</span><span lang="ar-SA">&#1604;&#1608;&#1581;&#1577; &#1578;&#1581;&#1603;&#1605; &#1608;&#1614;&#1580;&#1583;</span><span lang="en-US">&lt;/h2&gt;<br/>
        &lt;div style=&quot;display:flex; gap:8px; flex-wrap:wrap;&quot;&gt;<br/>
          &lt;button class=&quot;btn-soft&quot; id=&quot;btnExportCsv&quot;&gt;</span><span lang="ar-SA">&#1578;&#1589;&#1583;&#1610;&#1585; &#1575;&#1604;&#1593;&#1605;&#1604;&#1575;&#1569; </span><span lang="en-US">CSV&lt;/button&gt;<br/>
          &lt;button class=&quot;btn-gold&quot; id=&quot;btnAiSummary&quot;&gt;</span><span lang="ar-SA">&#1605;&#1587;&#1575;&#1593;&#1583; &#1608;&#1614;&#1580;&#1583; &#1575;&#1604;&#1584;&#1603;&#1610; </span><span lang="en-US">(</span><span lang="ar-SA">&#1578;&#1602;&#1585;&#1610;&#1585; &#1605;&#1593;&#1575;&#1610;&#1606;&#1577;</span><span lang="en-US">)&lt;/button&gt;<br/>
          &lt;button class=&quot;btn-soft&quot; id=&quot;btnBackStore&quot;&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1593;&#1608;&#1583;&#1577; &#1604;&#1604;&#1605;&#1578;&#1580;&#1585;</span><span lang="en-US">&lt;/button&gt;<br/>
        &lt;/div&gt;<br/>
      &lt;/div&gt;<br/>
      &lt;div id=&quot;aiReportBox&quot; class=&quot;panel hidden&quot; style=&quot;background:var(--surface-2);&quot;&gt;&lt;/div&gt;<br/>
<br/>
      &lt;h3&gt;</span><span lang="ar-SA">&#1573;&#1590;&#1575;&#1601;&#1577; &#1605;&#1606;&#1578;&#1580; &#1580;&#1583;&#1610;&#1583;</span><span lang="en-US">&lt;/h3&gt;<br/>
      &lt;form id=&quot;addProductForm&quot; style=&quot;display:grid; grid-template-columns:repeat(auto-fit,minmax(170px,1fr)); gap:10px;&quot;&gt;<br/>
        &lt;input name=&quot;title&quot; placeholder=&quot;</span><span lang="ar-SA">&#1575;&#1587;&#1605; &#1575;&#1604;&#1605;&#1606;&#1578;&#1580;</span><span lang="en-US">&quot; required /&gt;<br/>
        &lt;select name=&quot;category&quot;&gt;<br/>
          &lt;option value=&quot;</span><span lang="ar-SA">&#1575;&#1604;&#1571;&#1591;&#1601;&#1575;&#1604;</span><span lang="en-US">&quot;&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1571;&#1591;&#1601;&#1575;&#1604;</span><span lang="en-US">&lt;/option&gt;<br/>
          &lt;option value=&quot;</span><span lang="ar-SA">&#1575;&#1604;&#1605;&#1606;&#1586;&#1604;</span><span lang="en-US">&quot;&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1605;&#1606;&#1586;&#1604;</span><span lang="en-US">&lt;/option&gt;<br/>
          &lt;option value=&quot;</span><span lang="ar-SA">&#1575;&#1604;&#1573;&#1604;&#1603;&#1578;&#1585;&#1608;&#1606;&#1610;&#1575;&#1578;</span><span lang="en-US">&quot;&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1573;&#1604;&#1603;&#1578;&#1585;&#1608;&#1606;&#1610;&#1575;&#1578;</span><span lang="en-US">&lt;/option&gt;<br/>
          &lt;option value=&quot;</span><span lang="ar-SA">&#1571;&#1586;&#1610;&#1575;&#1569; &#1606;&#1587;&#1575;&#1574;&#1610;&#1577;</span><span lang="en-US">&quot;&gt;</span><span lang="ar-SA">&#1571;&#1586;&#1610;&#1575;&#1569; &#1606;&#1587;&#1575;&#1574;&#1610;&#1577;</span><span lang="en-US">&lt;/option&gt;<br/>
          &lt;option value=&quot;</span><span lang="ar-SA">&#1605;&#1604;&#1575;&#1576;&#1587; &#1585;&#1580;&#1575;&#1604;&#1610;&#1577;</span><span lang="en-US">&quot;&gt;</span><span lang="ar-SA">&#1605;&#1604;&#1575;&#1576;&#1587; &#1585;&#1580;&#1575;&#1604;&#1610;&#1577;</span><span lang="en-US">&lt;/option&gt;<br/>
        &lt;/select&gt;<br/>
        &lt;input name=&quot;price&quot; type=&quot;number&quot; step=&quot;0.01&quot; placeholder=&quot;</span><span lang="ar-SA">&#1575;&#1604;&#1587;&#1593;&#1585; </span><span lang="en-US">(</span><span lang="ar-SA">&#1585;</span><span lang="en-US">.</span><span lang="ar-SA">&#1587;</span><span lang="en-US">)&quot; required /&gt;<br/>
        &lt;input name=&quot;discount&quot; type=&quot;number&quot; min=&quot;0&quot; max=&quot;90&quot; placeholder=&quot;</span><span lang="ar-SA">&#1582;&#1589;&#1605; &#1605;&#1578;&#1606;&#1608;&#1593;&#1575;&#1578; </span><span lang="en-US">%&quot; value=&quot;0&quot; /&gt;<br/>
        &lt;button class=&quot;btn-gold&quot; type=&quot;submit&quot;&gt;</span><span lang="ar-SA">&#1573;&#1590;&#1575;&#1601;&#1577;</span><span lang="en-US">&lt;/button&gt;<br/>
      &lt;/form&gt;<br/>
<br/>
      &lt;h3&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1591;&#1604;&#1576;&#1575;&#1578;</span><span lang="en-US">&lt;/h3&gt;<br/>
      &lt;div style=&quot;overflow-x:auto;&quot;&gt;<br/>
        &lt;table&gt;<br/>
          &lt;thead&gt;<br/>
            &lt;tr&gt;<br/>
              &lt;th&gt;</span><span lang="ar-SA">&#1585;&#1602;&#1605; &#1575;&#1604;&#1591;&#1604;&#1576;</span><span lang="en-US">&lt;/th&gt;<br/>
              &lt;th&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1593;&#1605;&#1610;&#1604;</span><span lang="en-US">&lt;/th&gt;<br/>
              &lt;th&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1573;&#1580;&#1605;&#1575;&#1604;&#1610;</span><span lang="en-US">&lt;/th&gt;<br/>
              &lt;th&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1581;&#1575;&#1604;&#1577;</span><span lang="en-US">&lt;/th&gt;<br/>
              &lt;th&gt;</span><span lang="ar-SA">&#1573;&#1580;&#1585;&#1575;&#1569;</span><span lang="en-US">&lt;/th&gt;<br/>
            &lt;/tr&gt;<br/>
          &lt;/thead&gt;<br/>
          &lt;tbody id=&quot;ordersBody&quot;&gt;&lt;/tbody&gt;<br/>
        &lt;/table&gt;<br/>
      &lt;/div&gt;<br/>
<br/>
      &lt;h3&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1593;&#1605;&#1604;&#1575;&#1569;</span><span lang="en-US">&lt;/h3&gt;<br/>
      &lt;div style=&quot;overflow-x:auto;&quot;&gt;<br/>
        &lt;table&gt;<br/>
          &lt;thead&gt;<br/>
            &lt;tr&gt;<br/>
              &lt;th&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1575;&#1587;&#1605;</span><span lang="en-US">&lt;/th&gt;<br/>
              &lt;th&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1580;&#1608;&#1575;&#1604;</span><span lang="en-US">&lt;/th&gt;<br/>
              &lt;th&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1576;&#1585;&#1610;&#1583;</span><span lang="en-US">&lt;/th&gt;<br/>
            &lt;/tr&gt;<br/>
          &lt;/thead&gt;<br/>
          &lt;tbody id=&quot;customersBody&quot;&gt;&lt;/tbody&gt;<br/>
        &lt;/table&gt;<br/>
      &lt;/div&gt;<br/>
    &lt;/section&gt;<br/>
  &lt;/main&gt;<br/>
<br/>
  &lt;footer&gt;<br/>
    </span><span lang="ar-SA">&#1608;&#1614;&#1580;&#1583; &mdash; </span><span lang="en-US">WAJD | </span><span lang="ar-SA">&#1580;&#1605;&#1610;&#1593; &#1575;&#1604;&#1581;&#1602;&#1608;&#1602; &#1605;&#1581;&#1601;&#1608;&#1592;&#1577; &mdash; &#1606;&#1587;&#1582;&#1577; </span><span lang="en-US">GitHub Pages (</span><span lang="ar-SA">&#1578;&#1582;&#1586;&#1610;&#1606; &#1605;&#1581;&#1604;&#1610; &#1605;&#1576;&#1583;&#1574;&#1610; &#1602;&#1575;&#1576;&#1604; &#1604;&#1604;&#1585;&#1576;&#1591; &#1604;&#1575;&#1581;&#1602;&#1611;&#1575;</span><span lang="en-US">)<br/>
  &lt;/footer&gt;<br/>
<br/>
  &lt;!-- </span><span lang="ar-SA">&#1606;&#1575;&#1601;&#1584;&#1577; &#1575;&#1604;&#1578;&#1587;&#1580;&#1610;&#1604; </span><span lang="en-US">--&gt;<br/>
  &lt;div class=&quot;modal-backdrop&quot; id=&quot;authModal&quot;&gt;<br/>
    &lt;div class=&quot;modal&quot;&gt;<br/>
      &lt;h3 style=&quot;margin:0;&quot;&gt;</span><span lang="ar-SA">&#1578;&#1587;&#1580;&#1610;&#1604; &#1581;&#1587;&#1575;&#1576; &#1593;&#1605;&#1610;&#1604; &#1601;&#1610; &#1608;&#1614;&#1580;&#1583;</span><span lang="en-US">&lt;/h3&gt;<br/>
      &lt;form id=&quot;authForm&quot; style=&quot;display:grid; gap:10px;&quot;&gt;<br/>
        &lt;input name=&quot;name&quot; placeholder=&quot;</span><span lang="ar-SA">&#1575;&#1604;&#1575;&#1587;&#1605; &#1575;&#1604;&#1603;&#1575;&#1605;&#1604;</span><span lang="en-US">&quot; required /&gt;<br/>
        &lt;input name=&quot;phone&quot; placeholder=&quot;</span><span lang="ar-SA">&#1585;&#1602;&#1605; &#1575;&#1604;&#1580;&#1608;&#1575;&#1604;</span><span lang="en-US">&quot; required /&gt;<br/>
        &lt;input name=&quot;email&quot; type=&quot;email&quot; placeholder=&quot;</span><span lang="ar-SA">&#1575;&#1604;&#1576;&#1585;&#1610;&#1583; &#1575;&#1604;&#1573;&#1604;&#1603;&#1578;&#1585;&#1608;&#1606;&#1610;</span><span lang="en-US">&quot; required /&gt;<br/>
        &lt;button class=&quot;btn-gold&quot; type=&quot;submit&quot;&gt;</span><span lang="ar-SA">&#1581;&#1601;&#1592; &#1608;&#1575;&#1604;&#1605;&#1578;&#1575;&#1576;&#1593;&#1577;</span><span lang="en-US">&lt;/button&gt;<br/>
        &lt;button type=&quot;button&quot; class=&quot;btn-soft&quot; onclick=&quot;closeModal('authModal')&quot;&gt;</span><span lang="ar-SA">&#1573;&#1594;&#1604;&#1575;&#1602;</span><span lang="en-US">&lt;/button&gt;<br/>
      &lt;/form&gt;<br/>
    &lt;/div&gt;<br/>
  &lt;/div&gt;<br/>
<br/>
  &lt;!-- </span><span lang="ar-SA">&#1606;&#1575;&#1601;&#1584;&#1577; &#1575;&#1604;&#1587;&#1604;&#1577; </span><span lang="en-US">--&gt;<br/>
  &lt;div class=&quot;modal-backdrop&quot; id=&quot;cartModal&quot;&gt;<br/>
    &lt;div class=&quot;modal&quot;&gt;<br/>
      &lt;h3 style=&quot;margin:0;&quot;&gt;</span><span lang="ar-SA">&#1587;&#1604;&#1577; &#1575;&#1604;&#1578;&#1587;&#1608;&#1602;</span><span lang="en-US">&lt;/h3&gt;<br/>
      &lt;div id=&quot;cartItems&quot;&gt;&lt;/div&gt;<br/>
      &lt;div id=&quot;cartTotal&quot; style=&quot;font-weight:700;&quot;&gt;&lt;/div&gt;<br/>
      &lt;button class=&quot;btn-gold&quot; id=&quot;btnCheckout&quot;&gt;</span><span lang="ar-SA">&#1573;&#1578;&#1605;&#1575;&#1605; &#1575;&#1604;&#1591;&#1604;&#1576; &#1608;&#1573;&#1589;&#1583;&#1575;&#1585; &#1585;&#1602;&#1605; &#1591;&#1604;&#1576;</span><span lang="en-US">&lt;/button&gt;<br/>
      &lt;button type=&quot;button&quot; class=&quot;btn-soft&quot; onclick=&quot;closeModal('cartModal')&quot;&gt;</span><span lang="ar-SA">&#1573;&#1594;&#1604;&#1575;&#1602;</span><span lang="en-US">&lt;/button&gt;<br/>
    &lt;/div&gt;<br/>
  &lt;/div&gt;<br/>
<br/>
  &lt;script&gt;<br/>
    const CATEGORIES = [&quot;</span><span lang="ar-SA">&#1575;&#1604;&#1603;&#1604;</span><span lang="en-US">&quot;, &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1571;&#1591;&#1601;&#1575;&#1604;</span><span lang="en-US">&quot;, &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1605;&#1606;&#1586;&#1604;</span><span lang="en-US">&quot;, &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1573;&#1604;&#1603;&#1578;&#1585;&#1608;&#1606;&#1610;&#1575;&#1578;</span><span lang="en-US">&quot;, &quot;</span><span lang="ar-SA">&#1571;&#1586;&#1610;&#1575;&#1569; &#1606;&#1587;&#1575;&#1574;&#1610;&#1577;</span><span lang="en-US">&quot;, &quot;</span><span lang="ar-SA">&#1605;&#1604;&#1575;&#1576;&#1587;</span>
 <span lang="ar-SA">&#1585;&#1580;&#1575;&#1604;&#1610;&#1577;</span><span lang="en-US">&quot;];<br/>
    const STORAGE_KEY = &quot;wajd_store_v1&quot;;<br/>
<br/>
    const defaultState = {<br/>
      activeCategory: &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1603;&#1604;</span><span lang="en-US">&quot;,<br/>
      search: &quot;&quot;,<br/>
      currentUser: null,<br/>
      customers: [],<br/>
      cart: [],<br/>
      orders: [],<br/>
      products: [<br/>
        { id: 1, title: &quot;</span><span lang="ar-SA">&#1591;&#1602;&#1605; &#1571;&#1591;&#1601;&#1575;&#1604; &#1602;&#1591;&#1606;&#1610; &#1606;&#1575;&#1593;&#1605;</span><span lang="en-US">&quot;, category: &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1571;&#1591;&#1601;&#1575;&#1604;</span><span lang="en-US">&quot;, price: 129, discount: 20 },<br/>
        { id: 2, title: &quot;</span><span lang="ar-SA">&#1605;&#1576;&#1582;&#1585;&#1577; &#1608;&#1605;&#1606;&#1592;&#1605; &#1605;&#1606;&#1586;&#1604; &#1593;&#1589;&#1585;&#1610;</span><span lang="en-US">&quot;, category: &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1605;&#1606;&#1586;&#1604;</span><span lang="en-US">&quot;, price: 185, discount: 15 },<br/>
        { id: 3, title: &quot;</span><span lang="ar-SA">&#1587;&#1605;&#1575;&#1593;&#1577; &#1604;&#1575;&#1587;&#1604;&#1603;&#1610;&#1577; &#1576;&#1593;&#1586;&#1604; &#1590;&#1608;&#1590;&#1575;&#1569;</span><span lang="en-US">&quot;, category: &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1573;&#1604;&#1603;&#1578;&#1585;&#1608;&#1606;&#1610;&#1575;&#1578;</span><span lang="en-US">&quot;, price: 340, discount: 0 },<br/>
        { id: 4, title: &quot;</span><span lang="ar-SA">&#1593;&#1576;&#1575;&#1610;&#1577; &#1587;&#1575;&#1578;&#1575;&#1606; &#1607;&#1575;&#1583;&#1574;&#1577;</span><span lang="en-US">&quot;, category: &quot;</span><span lang="ar-SA">&#1571;&#1586;&#1610;&#1575;&#1569; &#1606;&#1587;&#1575;&#1574;&#1610;&#1577;</span><span lang="en-US">&quot;, price: 420, discount: 25 },<br/>
        { id: 5, title: &quot;</span><span lang="ar-SA">&#1602;&#1605;&#1610;&#1589; &#1585;&#1580;&#1575;&#1604;&#1610; &#1603;&#1578;&#1575;&#1606; &#1601;&#1575;&#1582;&#1585;</span><span lang="en-US">&quot;, category: &quot;</span><span lang="ar-SA">&#1605;&#1604;&#1575;&#1576;&#1587; &#1585;&#1580;&#1575;&#1604;&#1610;&#1577;</span><span lang="en-US">&quot;, price: 195, discount: 0 }<br/>
      ]<br/>
    };<br/>
<br/>
    let state = loadState();<br/>
    let pendingProductId = null;<br/>
<br/>
    function loadState() {<br/>
      try {<br/>
        const raw = localStorage.getItem(STORAGE_KEY);<br/>
        return raw ? { ...defaultState, ...JSON.parse(raw) } : structuredClone(defaultState);<br/>
      } catch {<br/>
        return structuredClone(defaultState);<br/>
      }<br/>
    }<br/>
    function saveState() {<br/>
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));<br/>
    }<br/>
    function openModal(id) { document.getElementById(id).classList.add(&quot;open&quot;); }<br/>
    function closeModal(id) { document.getElementById(id).classList.remove(&quot;open&quot;); }<br/>
<br/>
    function finalPrice(p) {<br/>
      return p.discount &gt; 0 ? +(p.price * (1 - p.discount / 100)).toFixed(2) : p.price;<br/>
    }<br/>
<br/>
    function renderCats() {<br/>
      const bar = document.getElementById(&quot;catsBar&quot;);<br/>
      bar.innerHTML = &quot;&quot;;<br/>
      CATEGORIES.forEach(cat =&gt; {<br/>
        const b = document.createElement(&quot;button&quot;);<br/>
        b.className = &quot;cat-pill&quot; + (state.activeCategory === cat ? &quot; active&quot; : &quot;&quot;);<br/>
        b.textContent = cat;<br/>
        b.onclick = () =&gt; { state.activeCategory = cat; saveState(); renderAll(); };<br/>
        bar.appendChild(b);<br/>
      });<br/>
    }<br/>
<br/>
    function productCardHtml(p) {<br/>
      const fp = finalPrice(p);<br/>
      return `<br/>
        &lt;div class=&quot;card&quot;&gt;<br/>
          ${p.discount &gt; 0 ? &lt;span class=&quot;badge&quot;&gt;</span><span lang="ar-SA">&#1582;&#1589;&#1605; </span><span lang="en-US">${p.discount}%&lt;/span&gt; : &lt;span class=&quot;badge&quot;&gt;${p.category}&lt;/span&gt;}<br/>
          &lt;strong&gt;${p.title}&lt;/strong&gt;<br/>
          &lt;span class=&quot;muted&quot;&gt;${p.category}&lt;/span&gt;<br/>
          &lt;div class=&quot;price&quot;&gt;${fp} </span><span lang="ar-SA">&#1585;</span><span lang="en-US">.</span><span lang="ar-SA">&#1587; </span><span lang="en-US">${p.discount &gt; 0 ? &lt;span class=&quot;muted&quot; style=&quot;text-decoration:line-through;font-weight:400;&quot;&gt;${p.price}&lt;/span&gt; : &quot;&quot;}&lt;/div&gt;<br/>
          &lt;button class=&quot;btn-gold&quot; onclick=&quot;addToCart(${p.id})&quot;&gt;</span><span lang="ar-SA">&#1571;&#1590;&#1601; &#1573;&#1604;&#1609; &#1575;&#1604;&#1587;&#1604;&#1577;</span><span lang="en-US">&lt;/button&gt;<br/>
        &lt;/div&gt;<br/>
      `;<br/>
    }<br/>
<br/>
    function renderProducts() {<br/>
      const q = state.search.trim().toLowerCase();<br/>
      const filtered = state.products.filter(p =&gt; {<br/>
        const catOk = state.activeCategory === &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1603;&#1604;</span><span lang="en-US">&quot; || p.category === state.activeCategory;<br/>
        const qOk = !q || p.title.toLowerCase().includes(q) || p.category.toLowerCase().includes(q);<br/>
        return catOk &amp;&amp; qOk;<br/>
      });<br/>
      const variety = filtered.filter(p =&gt; p.discount &gt; 0);<br/>
      document.getElementById(&quot;varietyGrid&quot;).innerHTML =<br/>
        variety.length ? variety.map(productCardHtml).join(&quot;&quot;) : &lt;p class=&quot;muted&quot;&gt;</span><span lang="ar-SA">&#1604;&#1575; &#1578;&#1608;&#1580;&#1583; &#1593;&#1585;&#1608;&#1590; &#1605;&#1591;&#1575;&#1576;&#1602;&#1577; &#1581;&#1575;&#1604;&#1610;&#1611;&#1575;</span><span lang="en-US">.&lt;/p&gt;;<br/>
      document.getElementById(&quot;productsGrid&quot;).innerHTML =<br/>
        filtered.length ? filtered.map(productCardHtml).join(&quot;&quot;) : &lt;p class=&quot;muted&quot;&gt;</span><span lang="ar-SA">&#1604;&#1575; &#1578;&#1608;&#1580;&#1583; &#1605;&#1606;&#1578;&#1580;&#1575;&#1578; &#1605;&#1591;&#1575;&#1576;&#1602;&#1577;</span><span lang="en-US">.&lt;/p&gt;;<br/>
    }<br/>
<br/>
    function addToCart(productId) {<br/>
      if (!state.currentUser) {<br/>
        pendingProductId = productId;<br/>
        openModal(&quot;authModal&quot;);<br/>
        return;<br/>
      }<br/>
      const item = state.cart.find(c =&gt; c.productId === productId);<br/>
      if (item) item.qty += 1;<br/>
      else state.cart.push({ productId, qty: 1 });<br/>
      saveState();<br/>
      updateCartBadge();<br/>
      openModal(&quot;cartModal&quot;);<br/>
      renderCart();<br/>
    }<br/>
<br/>
    function updateCartBadge() {<br/>
      const totalQty = state.cart.reduce((s, c) =&gt; s + c.qty, 0);<br/>
      document.getElementById(&quot;cartCount&quot;).textContent = totalQty;<br/>
    }<br/>
<br/>
    function renderCart() {<br/>
      const box = document.getElementById(&quot;cartItems&quot;);<br/>
      if (!state.cart.length) {<br/>
        box.innerHTML = &lt;p class=&quot;muted&quot;&gt;</span><span lang="ar-SA">&#1575;&#1604;&#1587;&#1604;&#1577; &#1601;&#1575;&#1585;&#1594;&#1577;</span><span lang="en-US">.&lt;/p&gt;;<br/>
        document.getElementById(&quot;cartTotal&quot;).textContent = &quot;&quot;;<br/>
        return;<br/>
      }<br/>
      let total = 0;<br/>
      box.innerHTML = state.cart.map(c =&gt; {<br/>
        const p = state.products.find(x =&gt; x.id === c.productId);<br/>
        if (!p) return &quot;&quot;;<br/>
        const sub = finalPrice(p) * c.qty;<br/>
        total += sub;<br/>
        return `&lt;div style=&quot;display:flex;justify-content:space-between;padding:6px 0;border-bottom:1px solid var(--border);&quot;&gt;<br/>
          &lt;span&gt;${p.title} &times; ${c.qty}&lt;/span&gt;<br/>
          &lt;strong&gt;${sub.toFixed(2)} </span><span lang="ar-SA">&#1585;</span><span lang="en-US">.</span><span lang="ar-SA">&#1587;</span><span lang="en-US">&lt;/strong&gt;<br/>
        &lt;/div&gt;`;<br/>
      }).join(&quot;&quot;);<br/>
      document.getElementById(&quot;cartTotal&quot;).textContent = </span><span lang="ar-SA">&#1575;&#1604;&#1573;&#1580;&#1605;&#1575;&#1604;&#1610;</span><span lang="en-US">: ${total.toFixed(2)} </span><span lang="ar-SA">&#1585;</span><span lang="en-US">.</span><span lang="ar-SA">&#1587;</span><span lang="en-US">;<br/>
    }<br/>
<br/>
    function renderAdmin() {<br/>
      document.getElementById(&quot;ordersBody&quot;).innerHTML = state.orders.map(o =&gt; `<br/>
        &lt;tr&gt;<br/>
          &lt;td&gt;${o.orderNumber}&lt;/td&gt;<br/>
          &lt;td&gt;${o.customerName}&lt;/td&gt;<br/>
          &lt;td&gt;${o.total.toFixed(2)} </span><span lang="ar-SA">&#1585;</span><span lang="en-US">.</span><span lang="ar-SA">&#1587;</span><span lang="en-US">&lt;/td&gt;<br/>
          &lt;td&gt;${o.status === &quot;confirmed&quot; ? &quot;</span><span lang="ar-SA">&#1605;&#1572;&#1603;&#1583;</span><span lang="en-US">&quot; : &quot;</span><span lang="ar-SA">&#1576;&#1575;&#1606;&#1578;&#1592;&#1575;&#1585; &#1575;&#1604;&#1578;&#1571;&#1603;&#1610;&#1583;</span><span lang="en-US">&quot;}&lt;/td&gt;<br/>
          &lt;td&gt;${o.status !== &quot;confirmed&quot; ? &lt;button class=&quot;btn-soft&quot; onclick=&quot;confirmOrder('${o.orderNumber}')&quot;&gt;</span><span lang="ar-SA">&#1578;&#1571;&#1603;&#1610;&#1583; &#1575;&#1604;&#1583;&#1601;&#1593;</span><span lang="en-US">&lt;/button&gt; : &quot;&mdash;&quot;}&lt;/td&gt;<br/>
        &lt;/tr&gt;<br/>
      ).join(&quot;&quot;) || `&lt;tr&gt;&lt;td colspan=&quot;5&quot; class=&quot;muted&quot;&gt;</span><span lang="ar-SA">&#1604;&#1575; &#1578;&#1608;&#1580;&#1583; &#1591;&#1604;&#1576;&#1575;&#1578; &#1576;&#1593;&#1583;</span><span lang="en-US">.&lt;/td&gt;&lt;/tr&gt;;<br/>
<br/>
      document.getElementById(&quot;customersBody&quot;).innerHTML = state.customers.map(c =&gt; `<br/>
        &lt;tr&gt;&lt;td&gt;${c.name}&lt;/td&gt;&lt;td&gt;${c.phone}&lt;/td&gt;&lt;td&gt;${c.email}&lt;/td&gt;&lt;/tr&gt;<br/>
      ).join(&quot;&quot;) || `&lt;tr&gt;&lt;td colspan=&quot;3&quot; class=&quot;muted&quot;&gt;</span><span lang="ar-SA">&#1604;&#1575; &#1610;&#1608;&#1580;&#1583; &#1593;&#1605;&#1604;&#1575;&#1569; &#1605;&#1587;&#1580;&#1604;&#1608;&#1606; &#1576;&#1593;&#1583;</span><span lang="en-US">.&lt;/td&gt;&lt;/tr&gt;;<br/>
    }<br/>
<br/>
    function confirmOrder(orderNumber) {<br/>
      const order = state.orders.find(o =&gt; o.orderNumber === orderNumber);<br/>
      if (!order) return;<br/>
      order.status = &quot;confirmed&quot;;<br/>
      saveState();<br/>
      renderAdmin();<br/>
    }<br/>
<br/>
    document.getElementById(&quot;authForm&quot;).onsubmit = (e) =&gt; {<br/>
      e.preventDefault();<br/>
      const fd = new FormData(e.target);<br/>
      const user = {<br/>
        name: fd.get(&quot;name&quot;).toString().trim(),<br/>
        phone: fd.get(&quot;phone&quot;).toString().trim(),<br/>
        email: fd.get(&quot;email&quot;).toString().trim()<br/>
      };<br/>
      state.currentUser = user;<br/>
      if (!state.customers.some(c =&gt; c.email === user.email)) {<br/>
        state.customers.push(user);<br/>
      }<br/>
      saveState();<br/>
      closeModal(&quot;authModal&quot;);<br/>
      if (pendingProductId) {<br/>
        const id = pendingProductId;<br/>
        pendingProductId = null;<br/>
        addToCart(id);<br/>
      }<br/>
    };<br/>
<br/>
    document.getElementById(&quot;btnCheckout&quot;).onclick = () =&gt; {<br/>
      if (!state.currentUser || !state.cart.length) return;<br/>
      const total = state.cart.reduce((s, c) =&gt; {<br/>
        const p = state.products.find(x =&gt; x.id === c.productId);<br/>
        return s + (p ? finalPrice(p) * c.qty : 0);<br/>
      }, 0);<br/>
      const orderNumber = &quot;WJD-&quot; + Math.floor(1000 + Math.random() * 9000);<br/>
      state.orders.unshift({<br/>
        orderNumber,<br/>
        customerName: state.currentUser.name,<br/>
        total,<br/>
        status: &quot;pending_confirmation&quot;,<br/>
        createdAt: new Date().toISOString()<br/>
      });<br/>
      state.cart = [];<br/>
      saveState();<br/>
      updateCartBadge();<br/>
      renderCart();<br/>
      closeModal(&quot;cartModal&quot;);<br/>
      alert(</span><span lang="ar-SA">&#1578;&#1605; &#1573;&#1606;&#1588;&#1575;&#1569; &#1591;&#1604;&#1576;&#1603; &#1576;&#1606;&#1580;&#1575;&#1581;</span><span lang="en-US">! </span><span lang="ar-SA">&#1585;&#1602;&#1605; &#1575;&#1604;&#1591;&#1604;&#1576;</span><span lang="en-US">: ${orderNumber});<br/>
    };<br/>
<br/>
    document.getElementById(&quot;addProductForm&quot;).onsubmit = (e) =&gt; {<br/>
      e.preventDefault();<br/>
      const fd = new FormData(e.target);<br/>
      state.products.unshift({<br/>
        id: Date.now(),<br/>
        title: fd.get(&quot;title&quot;).toString().trim(),<br/>
        category: fd.get(&quot;category&quot;).toString(),<br/>
        price: Number(fd.get(&quot;price&quot;)),<br/>
        discount: Number(fd.get(&quot;discount&quot;) || 0)<br/>
      });<br/>
      saveState();<br/>
      e.target.reset();<br/>
      renderProducts();<br/>
    };<br/>
<br/>
    document.getElementById(&quot;btnExportCsv&quot;).onclick = () =&gt; {<br/>
      const headers = [&quot;</span><span lang="ar-SA">&#1575;&#1604;&#1575;&#1587;&#1605;</span><span lang="en-US">&quot;, &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1580;&#1608;&#1575;&#1604;</span><span lang="en-US">&quot;, &quot;</span><span lang="ar-SA">&#1575;&#1604;&#1576;&#1585;&#1610;&#1583; &#1575;&#1604;&#1573;&#1604;&#1603;&#1578;&#1585;&#1608;&#1606;&#1610;</span><span lang="en-US">&quot;];<br/>
      const rows = state.customers.map(c =&gt; [c.name, c.phone, c.email]);<br/>
      const csv = &quot;\uFEFF&quot; + [headers, ...rows].map(r =&gt; r.map(v =&gt; &quot;${String(v).replace(/&quot;/g, '&quot;&quot;')}&quot;).join(&quot;,&quot;)).join(&quot;\n&quot;);<br/>
      const blob = new Blob([csv], { type: &quot;text/csv;charset=utf-8;&quot; });<br/>
      const url = URL.createObjectURL(blob);<br/>
      const a = document.createElement(&quot;a&quot;);<br/>
      a.href = url;<br/>
      a.download = &quot;wajd-customers.csv&quot;;<br/>
      a.click();<br/>
      URL.revokeObjectURL(url);<br/>
    };<br/>
<br/>
    document.getElementById(&quot;btnAiSummary&quot;).onclick = () =&gt; {<br/>
      const confirmed = state.orders.filter(o =&gt; o.status === &quot;confirmed&quot;);<br/>
      const revenue = confirmed.reduce((s, o) =&gt; s + o.total, 0);<br/>
      const box = document.getElementById(&quot;aiReportBox&quot;);<br/>
      box.classList.remove(&quot;hidden&quot;);<br/>
      box.innerHTML = `<br/>
        &lt;strong&gt;</span><span lang="ar-SA">&#1605;&#1604;&#1582;&#1589; &#1605;&#1593;&#1575;&#1610;&#1606;&#1577; </span><span lang="en-US">(</span><span lang="ar-SA">&#1605;&#1581;&#1604;&#1610;</span><span lang="en-US">):&lt;/strong&gt;<br/>
        &lt;p class=&quot;muted&quot;&gt;</span><span lang="ar-SA">&#1593;&#1583;&#1583; &#1575;&#1604;&#1593;&#1605;&#1604;&#1575;&#1569;</span><span lang="en-US">: ${state.customers.length} | </span><span lang="ar-SA">&#1573;&#1580;&#1605;&#1575;&#1604;&#1610; &#1575;&#1604;&#1591;&#1604;&#1576;&#1575;&#1578;</span><span lang="en-US">: ${state.orders.length} | </span><span lang="ar-SA">&#1575;&#1604;&#1605;&#1576;&#1610;&#1593;&#1575;&#1578; &#1575;&#1604;&#1605;&#1572;&#1603;&#1583;&#1577;</span><span lang="en-US">: ${revenue.toFixed(2)} </span><span lang="ar-SA">&#1585;</span><span lang="en-US">.</span><span lang="ar-SA">&#1587;</span><span lang="en-US">&lt;/p&gt;<br/>
        &lt;p class=&quot;muted&quot;&gt;</span><span lang="ar-SA">&#1578;&#1608;&#1589;&#1610;&#1577;</span><span lang="en-US">: </span><span lang="ar-SA">&#1585;&#1603;&#1617;&#1586; &#1578;&#1585;&#1608;&#1610;&#1580; </span><span lang="en-US">&laquo;</span><span lang="ar-SA">&#1605;&#1578;&#1606;&#1608;&#1593;&#1575;&#1578;</span><span lang="en-US">&raquo; </span><span lang="ar-SA">&#1593;&#1604;&#1609; &#1575;&#1604;&#1605;&#1606;&#1578;&#1580;&#1575;&#1578; &#1584;&#1575;&#1578; &#1575;&#1604;&#1582;&#1589;&#1605; &#1575;&#1604;&#1571;&#1593;&#1604;&#1609; &#1604;&#1585;&#1601;&#1593; &#1605;&#1593;&#1583;&#1604; &#1575;&#1604;&#1578;&#1581;&#1608;&#1610;&#1604;</span><span lang="en-US">.&lt;/p&gt;<br/>
      `;<br/>
    };<br/>
<br/>
    document.getElementById(&quot;btnAuth&quot;).onclick = () =&gt; openModal(&quot;authModal&quot;);<br/>
    document.getElementById(&quot;btnCart&quot;).onclick = () =&gt; { renderCart(); openModal(&quot;cartModal&quot;); };<br/>
    document.getElementById(&quot;btnAdminToggle&quot;).onclick = () =&gt; {<br/>
      document.getElementById(&quot;storeView&quot;).classList.add(&quot;hidden&quot;);<br/>
      document.getElementById(&quot;adminView&quot;).classList.remove(&quot;hidden&quot;);<br/>
      renderAdmin();<br/>
    };<br/>
    document.getElementById(&quot;btnBackStore&quot;).onclick = () =&gt; {<br/>
      document.getElementById(&quot;adminView&quot;).classList.add(&quot;hidden&quot;);<br/>
      document.getElementById(&quot;storeView&quot;).classList.remove(&quot;hidden&quot;);<br/>
    };<br/>
    document.getElementById(&quot;searchInput&quot;).oninput = (e) =&gt; {<br/>
      state.search = e.target.value;<br/>
      renderProducts();<br/>
    };<br/>
<br/>
    function renderAll() {<br/>
      renderCats();<br/>
      renderProducts();<br/>
      updateCartBadge();<br/>
    }<br/>
    renderAll();<br/>
  &lt;/script&gt;<br/>
&lt;/body&gt;<br/>
&lt;/html&gt;</span></pre>
</body>
</html>
