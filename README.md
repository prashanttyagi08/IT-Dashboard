<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>Indian IT Sector — Financial Analysis Dashboard</title>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;500;600;700;800;900&family=IBM+Plex+Mono:wght@400;500;600;700&display=swap" rel="stylesheet"/>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<style>
:root{
  --bg:#050C1A; --s1:#0B1425; --s2:#111E35; --bd:#1C2E4A;
  --tx:#E4EAF5; --st:#7B93B5; --acc:#3ABEFF;
  --techm:#3ABEFF; --infosys:#36D98C; --hcl:#F5A623; --wipro:#F46AB4; --mindtree:#A98BF7;
}
*{box-sizing:border-box;margin:0;padding:0;}
body{background:var(--bg);color:var(--tx);font-family:'Syne',system-ui,sans-serif;font-size:15px;min-height:100vh;}
::-webkit-scrollbar{width:5px;height:5px;}
::-webkit-scrollbar-track{background:var(--s1);}
::-webkit-scrollbar-thumb{background:var(--bd);border-radius:3px;}

/* HEADER */
#header{background:var(--s1);border-bottom:1px solid var(--bd);padding:14px 28px;position:sticky;top:0;z-index:200;display:flex;align-items:center;justify-content:space-between;gap:20px;}
.hdr-left .hdr-sub{font-size:10px;color:var(--st);font-family:'IBM Plex Mono',monospace;letter-spacing:.14em;text-transform:uppercase;margin-bottom:5px;}
.hdr-left .hdr-title{font-size:20px;font-weight:800;letter-spacing:-.02em;}
.hdr-left .hdr-cos{font-size:12px;color:var(--st);margin-top:3px;}
.hdr-right{display:flex;gap:5px;flex-wrap:wrap;justify-content:flex-end;max-width:360px;}
.member-badge{background:var(--s2);border:1px solid var(--bd);border-radius:4px;padding:3px 9px;font-size:10px;color:var(--st);font-family:'IBM Plex Mono',monospace;white-space:nowrap;}

/* TABS */
#tabbar{display:flex;gap:2px;padding:0 28px;background:var(--s1);border-bottom:1px solid var(--bd);overflow-x:auto;position:sticky;top:76px;z-index:199;}
.tab-btn{padding:13px 16px;background:transparent;border:none;border-bottom:3px solid transparent;color:var(--st);font-weight:500;font-size:13.5px;cursor:pointer;white-space:nowrap;transition:all .15s;font-family:'Syne',sans-serif;letter-spacing:-.01em;}
.tab-btn.active{color:var(--tx);font-weight:700;border-bottom-color:var(--acc);}
.tab-btn:hover:not(.active){color:var(--tx);}

/* CONTENT */
#content{padding:26px 28px;}
.tab-pane{display:none;animation:fadein .25s ease;}
.tab-pane.active{display:block;}
@keyframes fadein{from{opacity:0;transform:translateY(6px);}to{opacity:1;transform:none;}}

/* SECTION HEADER */
.sec-label{font-size:11px;color:var(--st);font-family:'IBM Plex Mono',monospace;letter-spacing:.14em;text-transform:uppercase;margin-bottom:6px;}
.sec-title{font-size:26px;font-weight:800;letter-spacing:-.025em;line-height:1.15;margin-bottom:22px;}

/* CARD */
.card{background:var(--s1);border:1px solid var(--bd);border-radius:12px;padding:18px;}
.card-title{font-size:15px;font-weight:700;margin-bottom:14px;letter-spacing:-.01em;}

/* GRIDS */
.g5{display:grid;grid-template-columns:repeat(5,1fr);gap:14px;margin-bottom:18px;}
.g2{display:grid;grid-template-columns:1fr 1fr;gap:16px;margin-bottom:16px;}
.g32{display:grid;grid-template-columns:3fr 2fr;gap:16px;margin-bottom:16px;}
.g3{display:grid;grid-template-columns:1fr 1fr 1fr;gap:14px;margin-bottom:16px;}
.mb16{margin-bottom:16px;}

/* KPI CARDS */
.kpi-card{background:var(--s1);border:1px solid var(--bd);border-radius:12px;padding:16px;border-top:3px solid;}
.kpi-name{font-size:13px;font-weight:800;margin-bottom:8px;}
.kpi-rev{font-size:24px;font-weight:900;font-family:'IBM Plex Mono',monospace;margin-bottom:10px;}
.kpi-grid{display:grid;grid-template-columns:1fr 1fr;gap:6px;margin-bottom:10px;}
.kpi-cell{background:var(--s2);border-radius:6px;padding:6px 8px;}
.kpi-cell-lbl{font-size:10px;color:var(--st);}
.kpi-cell-val{font-size:12px;font-weight:700;font-family:'IBM Plex Mono',monospace;}
.kpi-tag{display:inline-block;font-size:10px;font-weight:700;padding:3px 9px;border-radius:4px;letter-spacing:.05em;}

/* TABLE */
table{width:100%;border-collapse:collapse;}
th{padding:8px 10px;text-align:left;font-size:11px;color:var(--st);font-weight:600;letter-spacing:.06em;border-bottom:1px solid var(--bd);}
td{padding:10px 10px;border-bottom:1px solid #1C2E4A28;}

/* INSIGHT ROW */
.insight-row{display:flex;gap:12px;padding:12px;background:var(--s2);border-radius:8px;align-items:center;margin-bottom:8px;}
.insight-icon{font-size:22px;flex-shrink:0;}
.insight-lbl{font-size:11px;color:var(--st);margin-bottom:1px;}
.insight-val{font-size:15px;font-weight:700;}
.insight-sub{font-size:11px;color:var(--st);}

/* GROWTH BARS */
.growth-bar-wrap{background:var(--s2);border-radius:8px;padding:14px;border-left:3px solid;}
.growth-co{font-size:13px;font-weight:700;margin-bottom:8px;}
.growth-nums{display:flex;justify-content:space-between;align-items:center;margin-bottom:8px;}
.growth-num{font-size:14px;font-weight:700;font-family:'IBM Plex Mono',monospace;}
.growth-arrow{font-size:16px;color:var(--st);}
.growth-pct{text-align:center;font-size:15px;font-weight:800;font-family:'IBM Plex Mono',monospace;padding:5px 8px;border-radius:6px;}

/* HEATMAP */
.hm-row{margin-bottom:14px;}
.hm-label{font-size:11px;color:var(--st);margin-bottom:5px;}
.hm-cells{display:grid;grid-template-columns:repeat(5,1fr);gap:5px;}
.hm-cell{border-radius:6px;padding:8px 4px;text-align:center;}
.hm-val{font-size:14px;font-weight:800;font-family:'IBM Plex Mono',monospace;}
.hm-co{font-size:10px;color:var(--st);}

/* RISK CARDS */
.risk-card{background:var(--s1);border:1px solid var(--bd);border-radius:12px;padding:16px;border-top:3px solid;text-align:center;}
.risk-co{font-size:13px;font-weight:800;margin-bottom:10px;}
.risk-big{font-size:32px;font-weight:900;font-family:'IBM Plex Mono',monospace;}
.risk-sub{font-size:11px;color:var(--st);margin-bottom:10px;}
.risk-badge{display:inline-block;padding:4px 10px;border-radius:4px;font-size:11px;font-weight:700;}

/* RAR BARS */
.rar-row{background:var(--s2);border-radius:8px;padding:10px 14px;margin-bottom:8px;}
.rar-top{display:flex;justify-content:space-between;margin-bottom:5px;}
.rar-track{height:5px;background:var(--bd);border-radius:3px;}
.rar-fill{height:5px;border-radius:3px;transition:width .5s;}

/* TVM */
.tvm-ctrl{background:var(--s1);border:1px solid var(--bd);border-radius:12px;padding:18px;}
.tvm-ctrl-lbl{font-size:12px;color:var(--st);margin-bottom:8px;font-family:'IBM Plex Mono',monospace;letter-spacing:.1em;}
.tvm-big{font-size:30px;font-weight:900;font-family:'IBM Plex Mono',monospace;margin-bottom:14px;}
input[type=range]{-webkit-appearance:none;width:100%;height:4px;border-radius:2px;background:var(--bd);outline:none;cursor:pointer;}
input[type=range]::-webkit-slider-thumb{-webkit-appearance:none;width:16px;height:16px;border-radius:50%;background:var(--acc);cursor:pointer;}
.range-labels{display:flex;justify-content:space-between;font-size:11px;color:var(--st);margin-top:5px;}
.sc-btn{width:100%;padding:10px 12px;border-radius:8px;border:1px solid var(--bd);background:var(--s2);color:var(--st);font-weight:500;cursor:pointer;text-align:left;font-size:13px;font-family:'Syne',sans-serif;margin-bottom:8px;transition:all .15s;}
.sc-btn.active-bull{border-color:#36D98C;background:#36D98C1A;color:#36D98C;font-weight:700;}
.sc-btn.active-base{border-color:var(--acc);background:#3ABEFF1A;color:var(--acc);font-weight:700;}
.sc-btn.active-bear{border-color:#F46AB4;background:#F46AB41A;color:#F46AB4;font-weight:700;}
.sc-btn-sub{font-size:11px;color:var(--st);margin-top:2px;}
.tvm-fv-row{background:var(--s2);border-radius:8px;padding:10px 14px;margin-bottom:8px;}
.tvm-fv-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:5px;}
.tvm-fv-co{font-size:13px;font-weight:700;}
.tvm-fv-rate{font-size:11px;color:var(--st);}
.tvm-fv-amt{font-size:19px;font-weight:800;font-family:'IBM Plex Mono',monospace;margin-bottom:5px;}

/* VALUATION */
.val-sum{background:var(--s2);border-radius:10px;padding:14px;border-top:3px solid;}
.val-co{font-size:13px;font-weight:700;margin-bottom:12px;}
.val-row{display:flex;justify-content:space-between;padding:5px 0;border-bottom:1px solid #1C2E4A33;}
.val-lbl{font-size:12px;color:var(--st);}
.val-val{font-size:13px;font-weight:700;font-family:'IBM Plex Mono',monospace;}
.val-growth{margin-top:10px;text-align:center;}
.val-growth-num{font-size:18px;font-weight:800;font-family:'IBM Plex Mono',monospace;}
.val-growth-lbl{font-size:10px;color:var(--st);}

/* SCORECARD */
.score-wrap{display:grid;grid-template-columns:repeat(5,1fr);gap:14px;}
.score-card{background:var(--s2);border-radius:12px;padding:18px;border-top:3px solid;text-align:center;}
.score-co{font-size:14px;font-weight:800;margin-bottom:10px;}
.score-big{font-size:46px;font-weight:900;font-family:'IBM Plex Mono',monospace;line-height:1;margin-bottom:4px;}
.score-denom{font-size:12px;color:var(--st);margin-bottom:12px;}
.score-rec{display:inline-block;padding:6px 20px;border-radius:6px;font-size:17px;font-weight:900;font-family:'IBM Plex Mono',monospace;letter-spacing:.06em;margin-bottom:10px;}
.score-tag{display:inline-block;font-size:10px;font-weight:700;padding:4px 10px;border-radius:4px;margin-bottom:8px;}
.score-cagr{font-size:12px;color:var(--st);}
.score-cagr span{color:var(--tx);font-family:'IBM Plex Mono',monospace;font-weight:800;}

/* FORECAST SCENARIO BTNS */
.fc-btns{display:flex;gap:10px;margin-bottom:20px;align-items:center;flex-wrap:wrap;}
.fc-btn{padding:10px 22px;border-radius:8px;border:1px solid var(--bd);background:var(--s1);color:var(--st);font-weight:500;font-size:14px;cursor:pointer;font-family:'Syne',sans-serif;transition:all .15s;}
.fc-btn:hover{color:var(--tx);}
.fc-btn.fb{border-color:#36D98C;background:#36D98C1A;color:#36D98C;font-weight:700;}
.fc-btn.fbase{border-color:var(--acc);background:#3ABEFF1A;color:var(--acc);font-weight:700;}
.fc-btn.fbear{border-color:#F46AB4;background:#F46AB41A;color:#F46AB4;font-weight:700;}

/* CAPITAL */
.cap-detail{background:var(--s2);border-radius:8px;padding:12px;border-left:3px solid #F5A623;font-size:13px;margin-top:12px;color:var(--tx);line-height:1.5;}

/* CHART CANVAS WRAPPERS */
.chart-wrap{position:relative;height:260px;width:100%;}
.chart-wrap-sm{position:relative;height:200px;width:100%;}
.chart-wrap-lg{position:relative;height:290px;width:100%;}

/* UTILITY */
.mono{font-family:'IBM Plex Mono',monospace;}
.muted{color:var(--st);}
.accent{color:var(--acc);}
.flex-sb{display:flex;justify-content:space-between;align-items:center;}
.tag-buy{background:#36D98C1A;border:1px solid #36D98C55;color:#36D98C;}
.tag-hold{background:#F5A6231A;border:1px solid #F5A62355;color:#F5A623;}

@media(max-width:900px){
  .g5{grid-template-columns:repeat(3,1fr);}
  .g3{grid-template-columns:1fr 1fr;}
  .g32{grid-template-columns:1fr;}
  .score-wrap{grid-template-columns:repeat(3,1fr);}
}
</style>
</head>
<body>

<!-- HEADER -->
<div id="header">
  <div class="hdr-left">
    <div class="hdr-sub">Xavier Institute of Management &amp; Entrepreneurship · PGDM Batch 09 · Corporate Finance · Team 1</div>
    <div class="hdr-title">Indian IT Sector — Financial Analysis Dashboard</div>
    <div class="hdr-cos">Tech Mahindra · Infosys · HCL Technologies · Wipro · Mindtree</div>
  </div>
  <div class="hdr-right">
    <div class="member-badge">C09/002 Aashwin</div>
    <div class="member-badge">C09/029 Arun</div>
    <div class="member-badge">C09/057 Jagan</div>
    <div class="member-badge">C09/089 Prashant</div>
    <div class="member-badge">C09/120 Shylaja</div>
  </div>
</div>

<!-- TAB BAR -->
<div id="tabbar">
  <button class="tab-btn active" data-tab="overview">🏆 Overview</button>
  <button class="tab-btn" data-tab="revenue">📈 Revenue &amp; Growth</button>
  <button class="tab-btn" data-tab="profit">💰 Profitability</button>
  <button class="tab-btn" data-tab="risk">⚖️ Risk &amp; Return</button>
  <button class="tab-btn" data-tab="tvm">⏳ TVM Simulator</button>
  <button class="tab-btn" data-tab="valuation">📊 Valuation</button>
  <button class="tab-btn" data-tab="capital">💸 Capital &amp; WACC</button>
  <button class="tab-btn" data-tab="forecast">🔮 Forecast</button>
</div>

<!-- CONTENT -->
<div id="content">

<!-- ───────────────── TAB 0 OVERVIEW ───────────────── -->
<div class="tab-pane active" id="pane-overview">
  <div class="sec-label">Executive Overview</div>
  <div class="sec-title">Company Performance Snapshot — FY2026E</div>

  <div class="g5">
    <div class="kpi-card" style="border-top-color:var(--techm)">
      <div class="kpi-name" style="color:var(--techm)">Tech Mahindra</div>
      <div class="kpi-rev">₹2,250B</div>
      <div class="kpi-grid">
        <div class="kpi-cell"><div class="kpi-cell-lbl">ROE</div><div class="kpi-cell-val" style="color:var(--tx)">38.2%</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">EPS</div><div class="kpi-cell-val" style="color:var(--tx)">₹135.8</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Beta</div><div class="kpi-cell-val" style="color:var(--tx)">0.78</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Revenue</div><div class="kpi-cell-val" style="color:#36D98C">▲ Growing</div></div>
      </div>
      <div class="kpi-tag" style="background:#3ABEFF1E;border:1px solid #3ABEFF44;color:var(--techm)">Best Performer</div>
    </div>
    <div class="kpi-card" style="border-top-color:var(--infosys)">
      <div class="kpi-name" style="color:var(--infosys)">Infosys</div>
      <div class="kpi-rev">₹1,864B</div>
      <div class="kpi-grid">
        <div class="kpi-cell"><div class="kpi-cell-lbl">ROE</div><div class="kpi-cell-val" style="color:var(--tx)">28.9%</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">EPS</div><div class="kpi-cell-val" style="color:var(--tx)">₹85.2</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Beta</div><div class="kpi-cell-val" style="color:var(--tx)">0.71</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Revenue</div><div class="kpi-cell-val" style="color:#36D98C">▲ Growing</div></div>
      </div>
      <div class="kpi-tag" style="background:#36D98C1E;border:1px solid #36D98C44;color:var(--infosys)">Safest Pick</div>
    </div>
    <div class="kpi-card" style="border-top-color:var(--hcl)">
      <div class="kpi-name" style="color:var(--hcl)">HCL Tech</div>
      <div class="kpi-rev">₹1,422B</div>
      <div class="kpi-grid">
        <div class="kpi-cell"><div class="kpi-cell-lbl">ROE</div><div class="kpi-cell-val" style="color:var(--tx)">23.5%</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">EPS</div><div class="kpi-cell-val" style="color:var(--tx)">₹73.8</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Beta</div><div class="kpi-cell-val" style="color:var(--tx)">0.89</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Revenue</div><div class="kpi-cell-val" style="color:#36D98C">▲ Growing</div></div>
      </div>
      <div class="kpi-tag" style="background:#F5A6231E;border:1px solid #F5A62344;color:var(--hcl)">Strong Growth</div>
    </div>
    <div class="kpi-card" style="border-top-color:var(--wipro)">
      <div class="kpi-name" style="color:var(--wipro)">Wipro</div>
      <div class="kpi-rev">₹958B</div>
      <div class="kpi-grid">
        <div class="kpi-cell"><div class="kpi-cell-lbl">ROE</div><div class="kpi-cell-val" style="color:var(--tx)">17.1%</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">EPS</div><div class="kpi-cell-val" style="color:var(--tx)">₹14.5</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Beta</div><div class="kpi-cell-val" style="color:var(--tx)">0.98</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Revenue</div><div class="kpi-cell-val" style="color:#F5A623">▲ Moderate</div></div>
      </div>
      <div class="kpi-tag" style="background:#F46AB41E;border:1px solid #F46AB444;color:var(--wipro)">Stable</div>
    </div>
    <div class="kpi-card" style="border-top-color:var(--mindtree)">
      <div class="kpi-name" style="color:var(--mindtree)">Mindtree</div>
      <div class="kpi-rev">₹188B</div>
      <div class="kpi-grid">
        <div class="kpi-cell"><div class="kpi-cell-lbl">ROE</div><div class="kpi-cell-val" style="color:var(--tx)">32.4%</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">EPS</div><div class="kpi-cell-val" style="color:var(--tx)">₹168.2</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Beta</div><div class="kpi-cell-val" style="color:var(--tx)">1.08</div></div>
        <div class="kpi-cell"><div class="kpi-cell-lbl">Revenue</div><div class="kpi-cell-val" style="color:#36D98C">▲ Fastest</div></div>
      </div>
      <div class="kpi-tag" style="background:#A98BF71E;border:1px solid #A98BF744;color:var(--mindtree)">Highest Growth</div>
    </div>
  </div>

  <div class="g32">
    <div class="card">
      <div class="card-title">Overall Performance Rankings</div>
      <table>
        <thead><tr>
          <th>#</th><th>Company</th><th>Growth</th><th>Profitability</th><th>Risk Level</th><th>Score</th>
        </tr></thead>
        <tbody>
          <tr><td style="font-size:20px;font-weight:800;color:var(--st);opacity:.6;font-family:'IBM Plex Mono',monospace">1</td><td style="font-size:15px;font-weight:700;color:var(--techm)">Tech Mahindra</td><td style="letter-spacing:2px;font-size:14px">▲▲▲▲▲</td><td style="letter-spacing:2px;font-size:14px">▲▲▲▲▲</td><td>🟢 Low</td><td style="font-size:22px;font-weight:900;color:var(--techm);font-family:'IBM Plex Mono',monospace">9.2</td></tr>
          <tr><td style="font-size:20px;font-weight:800;color:var(--st);opacity:.6;font-family:'IBM Plex Mono',monospace">2</td><td style="font-size:15px;font-weight:700;color:var(--infosys)">Infosys</td><td style="letter-spacing:2px;font-size:14px">▲▲▲▲</td><td style="letter-spacing:2px;font-size:14px">▲▲▲▲▲</td><td>🟢 Low</td><td style="font-size:22px;font-weight:900;color:var(--infosys);font-family:'IBM Plex Mono',monospace">8.8</td></tr>
          <tr><td style="font-size:20px;font-weight:800;color:var(--st);opacity:.6;font-family:'IBM Plex Mono',monospace">3</td><td style="font-size:15px;font-weight:700;color:var(--mindtree)">Mindtree</td><td style="letter-spacing:2px;font-size:14px">▲▲▲▲▲</td><td style="letter-spacing:2px;font-size:14px">▲▲▲▲</td><td>🟡 Mod</td><td style="font-size:22px;font-weight:900;color:var(--mindtree);font-family:'IBM Plex Mono',monospace">8.1</td></tr>
          <tr><td style="font-size:20px;font-weight:800;color:var(--st);opacity:.6;font-family:'IBM Plex Mono',monospace">4</td><td style="font-size:15px;font-weight:700;color:var(--hcl)">HCL Tech</td><td style="letter-spacing:2px;font-size:14px">▲▲▲▲</td><td style="letter-spacing:2px;font-size:14px">▲▲▲▲</td><td>🟡 Mod</td><td style="font-size:22px;font-weight:900;color:var(--hcl);font-family:'IBM Plex Mono',monospace">7.5</td></tr>
          <tr><td style="font-size:20px;font-weight:800;color:var(--st);opacity:.6;font-family:'IBM Plex Mono',monospace">5</td><td style="font-size:15px;font-weight:700;color:var(--wipro)">Wipro</td><td style="letter-spacing:2px;font-size:14px">▲▲▲</td><td style="letter-spacing:2px;font-size:14px">▲▲▲</td><td>🟡 Mod</td><td style="font-size:22px;font-weight:900;color:var(--wipro);font-family:'IBM Plex Mono',monospace">6.2</td></tr>
        </tbody>
      </table>
    </div>
    <div class="card">
      <div class="card-title">Key Investment Insights</div>
      <div class="insight-row" style="border-left:3px solid var(--techm)"><div class="insight-icon">🏆</div><div><div class="insight-lbl">Best Overall Performer</div><div class="insight-val" style="color:var(--techm)">Tech Mahindra</div><div class="insight-sub">ROE 38.2% · CAGR 14.8% · Strong Cash Flow</div></div></div>
      <div class="insight-row" style="border-left:3px solid var(--infosys)"><div class="insight-icon">🛡️</div><div><div class="insight-lbl">Safest Investment</div><div class="insight-val" style="color:var(--infosys)">Infosys</div><div class="insight-sub">Beta 0.71 · Negligible Debt · Stable Dividends</div></div></div>
      <div class="insight-row" style="border-left:3px solid var(--mindtree)"><div class="insight-icon">🚀</div><div><div class="insight-lbl">Highest Growth Potential</div><div class="insight-val" style="color:var(--mindtree)">Mindtree</div><div class="insight-sub">Revenue CAGR 16.1% · EPS ₹168 · Low D/E</div></div></div>
      <div class="insight-row" style="border-left:3px solid var(--techm)"><div class="insight-icon">⚖️</div><div><div class="insight-lbl">Best Risk-Return Ratio</div><div class="insight-val" style="color:var(--techm)">Tech Mahindra</div><div class="insight-sub">ROA 24.6% with low Beta 0.78</div></div></div>
      <div class="insight-row" style="border-left:3px solid var(--infosys)"><div class="insight-icon">📊</div><div><div class="insight-lbl">Conservative Long-Term Choice</div><div class="insight-val" style="color:var(--infosys)">Infosys + TechM</div><div class="insight-sub">Long-term wealth creation picks</div></div></div>
    </div>
  </div>
</div>

<!-- ───────────────── TAB 1 REVENUE ───────────────── -->
<div class="tab-pane" id="pane-revenue">
  <div class="sec-label">Revenue &amp; Growth Analysis</div>
  <div class="sec-title">Revenue Trends &amp; Year-over-Year Growth 2018–2026</div>
  <div class="g5" id="cagr-cards"></div>
  <div class="g2">
    <div class="card"><div class="card-title">Revenue Trends — ₹ Billion (2018–2026)</div><div class="chart-wrap"><canvas id="chart-rev-line"></canvas></div></div>
    <div class="card"><div class="card-title">Year-over-Year Growth Rate (%)</div><div class="chart-wrap"><canvas id="chart-yoy"></canvas></div></div>
  </div>
  <div class="card mb16">
    <div class="card-title">Revenue: FY2018 → FY2026E — Total Growth</div>
    <div class="g5" id="growth-bars"></div>
  </div>
</div>

<!-- ───────────────── TAB 2 PROFITABILITY ───────────────── -->
<div class="tab-pane" id="pane-profit">
  <div class="sec-label">Profitability Analysis</div>
  <div class="sec-title">ROE · ROA · Net Margins · Multi-Metric Radar</div>
  <div class="g3">
    <div class="card"><div class="card-title">Return on Equity (ROE %)</div><div class="chart-wrap-sm"><canvas id="chart-roe"></canvas></div></div>
    <div class="card"><div class="card-title">Return on Assets (ROA %)</div><div class="chart-wrap-sm"><canvas id="chart-roa"></canvas></div></div>
    <div class="card"><div class="card-title">Net Profit Margin (%)</div><div class="chart-wrap-sm"><canvas id="chart-margin"></canvas></div></div>
  </div>
  <div class="g2">
    <div class="card"><div class="card-title">Multi-Metric Profitability Radar</div><div class="chart-wrap-lg"><canvas id="chart-radar"></canvas></div></div>
    <div class="card">
      <div class="card-title">Profitability Heatmap — Score Matrix</div>
      <div id="heatmap"></div>
      <div style="margin-top:16px;">
        <div class="card-title">Key Insights</div>
        <div style="padding:8px 12px;background:var(--s2);border-radius:6px;border-left:3px solid var(--techm);font-size:13px;margin-bottom:8px;">Tech Mahindra leads all profitability metrics — ROE 38.2%, Margin 21.2%</div>
        <div style="padding:8px 12px;background:var(--s2);border-radius:6px;border-left:3px solid var(--infosys);font-size:13px;margin-bottom:8px;">Infosys is the most consistent performer across ROE, ROA, and margins</div>
        <div style="padding:8px 12px;background:var(--s2);border-radius:6px;border-left:3px solid var(--mindtree);font-size:13px;">Mindtree shows the highest ROE potential at 32.4% despite smaller scale</div>
      </div>
    </div>
  </div>
</div>

<!-- ───────────────── TAB 3 RISK ───────────────── -->
<div class="tab-pane" id="pane-risk">
  <div class="sec-label">Risk &amp; Return Analysis</div>
  <div class="sec-title">Beta · Average Return · Risk Classification</div>
  <div class="g5" id="risk-cards"></div>
  <div class="g32">
    <div class="card">
      <div class="card-title">Beta vs Average Return — Risk/Return Scatter</div>
      <div class="chart-wrap-lg"><canvas id="chart-scatter"></canvas></div>
      <div style="text-align:center;font-size:12px;color:var(--st);margin-top:8px;">Best quadrant: Top-left — High Return + Low Beta</div>
    </div>
    <div class="card">
      <div class="card-title">Risk-Adjusted Return (Return ÷ Beta)</div>
      <div id="rar-bars"></div>
      <div style="padding:12px;background:#3ABEFF0F;border-radius:8px;border:1px solid #3ABEFF22;font-size:13px;margin-top:12px;">
        <b style="color:var(--acc)">Insight:</b> Tech Mahindra and Infosys offer the best risk-adjusted returns — high reward with controlled market exposure.
      </div>
    </div>
  </div>
</div>

<!-- ───────────────── TAB 4 TVM ───────────────── -->
<div class="tab-pane" id="pane-tvm">
  <div class="sec-label">Time Value of Money Simulation</div>
  <div class="sec-title">Future Value Calculator — Interactive Investment Planner</div>
  <div class="g3" style="margin-bottom:20px;">
    <div class="tvm-ctrl">
      <div class="tvm-ctrl-lbl">INVESTMENT AMOUNT</div>
      <div class="tvm-big accent" id="tvm-amt-display">₹1,00,000</div>
      <input type="range" id="tvm-amt" min="10000" max="1000000" step="5000" value="100000"/>
      <div class="range-labels"><span>₹10K</span><span>₹10 Lakh</span></div>
    </div>
    <div class="tvm-ctrl">
      <div class="tvm-ctrl-lbl">INVESTMENT HORIZON</div>
      <div class="tvm-big" style="color:#36D98C" id="tvm-yr-display">10 Years</div>
      <input type="range" id="tvm-yr" min="1" max="25" step="1" value="10"/>
      <div class="range-labels"><span>1 Year</span><span>25 Years</span></div>
    </div>
    <div class="tvm-ctrl">
      <div class="tvm-ctrl-lbl">MARKET SCENARIO</div>
      <button class="sc-btn" id="sc-bull" onclick="setScenario('bull')"><div>🚀 Bull Case</div><div class="sc-btn-sub">Higher-than-average returns</div></button>
      <button class="sc-btn active-base" id="sc-base" onclick="setScenario('base')"><div>📊 Base Case</div><div class="sc-btn-sub">Based on historical CAGR</div></button>
      <button class="sc-btn" id="sc-bear" onclick="setScenario('bear')"><div>📉 Bear Case</div><div class="sc-btn-sub">Pessimistic market outlook</div></button>
    </div>
  </div>
  <div class="g32">
    <div class="card"><div class="card-title" id="tvm-chart-title">Investment Growth over 10 Years — Base Case</div><div class="chart-wrap-lg"><canvas id="chart-tvm"></canvas></div></div>
    <div class="card"><div class="card-title" id="tvm-fv-title">Future Value after 10 Yrs</div><div id="tvm-fv-bars"></div></div>
  </div>
</div>

<!-- ───────────────── TAB 5 VALUATION ───────────────── -->
<div class="tab-pane" id="pane-valuation">
  <div class="sec-label">Stock Valuation</div>
  <div class="sec-title">EPS Growth · P/E Ratios · Dividend Yield Analysis</div>
  <div class="g2">
    <div class="card"><div class="card-title">EPS Growth Trend (₹ per Share)</div><div class="chart-wrap"><canvas id="chart-eps"></canvas></div></div>
    <div class="card"><div class="card-title">Price-to-Earnings (P/E) Ratio</div><div class="chart-wrap"><canvas id="chart-pe"></canvas></div></div>
  </div>
  <div class="card mb16">
    <div class="card-title">Valuation Summary — EPS · P/E · Dividend Payout</div>
    <div class="g5" id="val-summary"></div>
  </div>
</div>

<!-- ───────────────── TAB 6 CAPITAL ───────────────── -->
<div class="tab-pane" id="pane-capital">
  <div class="sec-label">Capital Structure &amp; Cost of Capital</div>
  <div class="sec-title">WACC · D/E Ratios · Operating &amp; Financial Leverage</div>
  <div class="g2">
    <div class="card"><div class="card-title">WACC Comparison (%)</div><div class="chart-wrap-sm"><canvas id="chart-wacc"></canvas></div></div>
    <div class="card"><div class="card-title">Debt-to-Equity Ratio (%)</div><div class="chart-wrap-sm"><canvas id="chart-de"></canvas></div></div>
  </div>
  <div class="g2">
    <div class="card"><div class="card-title">Capital Structure — Equity vs Debt (%)</div><div class="chart-wrap-sm"><canvas id="chart-capstr"></canvas></div></div>
    <div class="card">
      <div class="card-title">Operating &amp; Financial Leverage</div>
      <div class="chart-wrap-sm"><canvas id="chart-lev"></canvas></div>
      <div class="cap-detail"><b style="color:#F5A623">Key Insight:</b> High DOL (3.1–3.8) across all companies means profit is sensitive to revenue swings. Very low DFL (≈1.0–1.1) means financial risk is minimal — conservative debt strategy confirmed.</div>
    </div>
  </div>
</div>

<!-- ───────────────── TAB 7 FORECAST ───────────────── -->
<div class="tab-pane" id="pane-forecast">
  <div class="sec-label">Forecasting &amp; Investment Decision Support</div>
  <div class="sec-title">Revenue Projections · Scorecard · Buy / Hold / Sell</div>
  <div class="fc-btns">
    <button class="fc-btn fb" id="fc-bull" onclick="setForecast('bull')">🚀 Bull Case</button>
    <button class="fc-btn fbase" id="fc-base" onclick="setForecast('base')">📊 Base Case</button>
    <button class="fc-btn" id="fc-bear" onclick="setForecast('bear')">📉 Bear Case</button>
    <div style="margin-left:auto;font-size:12px;color:var(--st);font-family:'IBM Plex Mono',monospace;">Projections based on historical CAGR · FY26–FY28</div>
  </div>
  <div class="g2">
    <div class="card"><div class="card-title" id="fc-chart-title">Revenue Forecast FY26–FY28 (₹ Billion) — Base Case</div><div class="chart-wrap"><canvas id="chart-fc"></canvas></div></div>
    <div class="card"><div class="card-title">Overall Performance Radar</div><div class="chart-wrap"><canvas id="chart-radar2"></canvas></div></div>
  </div>
  <div class="card mb16">
    <div class="card-title">Investment Recommendation Scorecard</div>
    <div class="score-wrap">
      <div class="score-card" style="border-top-color:var(--techm)"><div class="score-co" style="color:var(--techm)">Tech Mahindra</div><div class="score-big" style="color:var(--tx)">9.2</div><div class="score-denom">/10 Score</div><div class="score-rec tag-buy">BUY</div><br/><div class="score-tag" style="background:#3ABEFF18;border:1px solid #3ABEFF33;color:var(--techm)">Best Performer</div><div class="score-cagr">CAGR: <span>14.8%</span></div></div>
      <div class="score-card" style="border-top-color:var(--infosys)"><div class="score-co" style="color:var(--infosys)">Infosys</div><div class="score-big" style="color:var(--tx)">8.8</div><div class="score-denom">/10 Score</div><div class="score-rec tag-buy">BUY</div><br/><div class="score-tag" style="background:#36D98C18;border:1px solid #36D98C33;color:var(--infosys)">Safest Pick</div><div class="score-cagr">CAGR: <span>12.9%</span></div></div>
      <div class="score-card" style="border-top-color:var(--mindtree)"><div class="score-co" style="color:var(--mindtree)">Mindtree</div><div class="score-big" style="color:var(--tx)">8.1</div><div class="score-denom">/10 Score</div><div class="score-rec tag-buy">BUY</div><br/><div class="score-tag" style="background:#A98BF718;border:1px solid #A98BF733;color:var(--mindtree)">Highest Growth</div><div class="score-cagr">CAGR: <span>16.1%</span></div></div>
      <div class="score-card" style="border-top-color:var(--hcl)"><div class="score-co" style="color:var(--hcl)">HCL Tech</div><div class="score-big" style="color:var(--tx)">7.5</div><div class="score-denom">/10 Score</div><div class="score-rec tag-hold">HOLD</div><br/><div class="score-tag" style="background:#F5A62318;border:1px solid #F5A62333;color:var(--hcl)">Moderate Risk</div><div class="score-cagr">CAGR: <span>11.3%</span></div></div>
      <div class="score-card" style="border-top-color:var(--wipro)"><div class="score-co" style="color:var(--wipro)">Wipro</div><div class="score-big" style="color:var(--tx)">6.2</div><div class="score-denom">/10 Score</div><div class="score-rec tag-hold">HOLD</div><br/><div class="score-tag" style="background:#F46AB418;border:1px solid #F46AB433;color:var(--wipro)">Wait &amp; Watch</div><div class="score-cagr">CAGR: <span>7.3%</span></div></div>
    </div>
  </div>
</div>

</div><!-- /content -->

<script>
// ═══════════════ DATA ═══════════════
const CO = [
  {id:'techm',   name:'Tech Mahindra', k:'TechM',    c:'#3ABEFF'},
  {id:'infosys', name:'Infosys',       k:'Infosys',  c:'#36D98C'},
  {id:'hcl',     name:'HCL Tech',      k:'HCL',      c:'#F5A623'},
  {id:'wipro',   name:'Wipro',         k:'Wipro',    c:'#F46AB4'},
  {id:'mindtree',name:'Mindtree',      k:'Mindtree', c:'#A98BF7'},
];
const YRS = [2018,2019,2020,2021,2022,2023,2024,2025,2026];
const RV = {
  techm:    [739,856,891,935,1095,1320,1540,1820,2250],
  infosys:  [705,826,908,1004,1216,1462,1541,1680,1864],
  hcl:      [604,705,758,786,891,1034,1110,1265,1422],
  wipro:    [545,586,610,619,792,905,896,921,958],
  mindtree: [57,67,76,84,113,139,147,163,188],
};
const EP = {
  techm:    [42.1,48.3,51.2,55.8,68.9,82.1,95.4,115.2,135.8],
  infosys:  [38.6,42.8,49.4,55.3,63.1,71.5,75.3,79.0,85.2],
  hcl:      [17.6,24.3,35.1,44.8,54.2,63.9,68.4,71.8,73.8],
  wipro:    [6.3,7.1,7.9,8.2,10.3,11.9,12.5,13.5,14.5],
  mindtree: [52.3,64.1,71.2,82.4,98.6,115.2,128.4,147.8,168.2],
};
const PROF = [
  {company:'TechM',    roe:38.2, roa:24.6, margin:21.2, c:'#3ABEFF'},
  {company:'Infosys',  roe:28.9, roa:20.8, margin:17.6, c:'#36D98C'},
  {company:'HCL',      roe:23.5, roa:16.2, margin:15.1, c:'#F5A623'},
  {company:'Wipro',    roe:17.1, roa:12.3, margin:12.5, c:'#F46AB4'},
  {company:'Mindtree', roe:32.4, roa:19.7, margin:16.8, c:'#A98BF7'},
];
const RISK = [
  {company:'TechM',    beta:0.78, ret:24.6, c:'#3ABEFF'},
  {company:'Infosys',  beta:0.71, ret:20.8, c:'#36D98C'},
  {company:'HCL',      beta:0.89, ret:16.2, c:'#F5A623'},
  {company:'Wipro',    beta:0.98, ret:12.3, c:'#F46AB4'},
  {company:'Mindtree', beta:1.08, ret:19.7, c:'#A98BF7'},
];
const CAP = [
  {company:'TechM',    wacc:10.2, de:5,  equity:95, debt:5,  c:'#3ABEFF'},
  {company:'Infosys',  wacc:9.8,  de:3,  equity:97, debt:3,  c:'#36D98C'},
  {company:'HCL',      wacc:10.5, de:8,  equity:92, debt:8,  c:'#F5A623'},
  {company:'Wipro',    wacc:11.2, de:18, equity:82, debt:18, c:'#F46AB4'},
  {company:'Mindtree', wacc:9.1,  de:2,  equity:98, debt:2,  c:'#A98BF7'},
];
const LEV = [
  {company:'TechM',    dol:3.2, dfl:1.05, c:'#3ABEFF'},
  {company:'Infosys',  dol:3.5, dfl:1.02, c:'#36D98C'},
  {company:'HCL',      dol:3.1, dfl:1.08, c:'#F5A623'},
  {company:'Wipro',    dol:2.4, dfl:1.12, c:'#F46AB4'},
  {company:'Mindtree', dol:3.8, dfl:1.03, c:'#A98BF7'},
];
const RADAR_DATA = {
  labels:['Growth','Profitability','Safety','Cash Flow','Valuation','Efficiency'],
  techm:    [88,91,86,93,87,92],
  infosys:  [75,83,93,88,85,86],
  hcl:      [74,72,74,79,79,76],
  wipro:    [54,58,70,65,62,62],
  mindtree: [95,83,72,78,91,85],
};
const RATES = {
  base:{techm:14.8,infosys:12.9,hcl:11.3,wipro:7.3,mindtree:16.1},
  bull:{techm:19.0,infosys:17.0,hcl:15.0,wipro:11.0,mindtree:22.0},
  bear:{techm:9.5, infosys:8.2, hcl:7.0, wipro:4.0, mindtree:10.0},
};
const FC = {
  base:[
    {year:'FY26', TechM:2250, Infosys:1864, HCL:1422, Wipro:958,  Mindtree:188},
    {year:'FY27', TechM:2573, Infosys:2094, HCL:1583, Wipro:1024, Mindtree:219},
    {year:'FY28', TechM:2943, Infosys:2351, HCL:1762, Wipro:1092, Mindtree:254},
  ],
  bull:[
    {year:'FY26', TechM:2400, Infosys:1960, HCL:1510, Wipro:995,  Mindtree:220},
    {year:'FY27', TechM:2928, Infosys:2274, HCL:1762, Wipro:1095, Mindtree:268},
    {year:'FY28', TechM:3571, Infosys:2638, HCL:2055, Wipro:1205, Mindtree:326},
  ],
  bear:[
    {year:'FY26', TechM:2100, Infosys:1760, HCL:1330, Wipro:920,  Mindtree:172},
    {year:'FY27', TechM:2184, Infosys:1831, HCL:1370, Wipro:939,  Mindtree:179},
    {year:'FY28', TechM:2271, Infosys:1904, HCL:1411, Wipro:957,  Mindtree:186},
  ],
};
const PE_DATA = [
  {company:'TechM', pe:22.5, div:12.8, c:'#3ABEFF'},
  {company:'Infosys',pe:24.1,div:14.2, c:'#36D98C'},
  {company:'HCL',   pe:19.8, div:10.5, c:'#F5A623'},
  {company:'Wipro',  pe:21.3, div:80.0, c:'#F46AB4'},
  {company:'Mindtree',pe:31.2,div:8.5, c:'#A98BF7'},
];

// ═══════════════ CHART DEFAULTS ═══════════════
Chart.defaults.color = '#7B93B5';
Chart.defaults.borderColor = '#1C2E4A';
Chart.defaults.font.family = "'IBM Plex Mono', monospace";
Chart.defaults.plugins.legend.labels.boxWidth = 12;
Chart.defaults.plugins.legend.labels.padding = 14;

const charts = {};
function makeChart(id, config){
  if(charts[id]) charts[id].destroy();
  const ctx = document.getElementById(id);
  if(!ctx) return;
  charts[id] = new Chart(ctx, config);
  return charts[id];
}

function rgba(hex, a){
  const r=parseInt(hex.slice(1,3),16), g=parseInt(hex.slice(3,5),16), b=parseInt(hex.slice(5,7),16);
  return `rgba(${r},${g},${b},${a})`;
}

const gridCfg = { color:'#1C2E4A', lineWidth:1 };
const ttCfg = {
  backgroundColor:'#111E35', borderColor:'#1C2E4A', borderWidth:1,
  titleColor:'#7B93B5', bodyColor:'#E4EAF5', padding:10,
  titleFont:{family:"'IBM Plex Mono',monospace", size:12},
  bodyFont:{family:"'IBM Plex Mono',monospace", size:12},
};
const axisX = { ticks:{color:'#7B93B5',font:{size:12}}, grid:gridCfg };
const axisY = { ticks:{color:'#7B93B5',font:{size:11}}, grid:gridCfg };

// ═══════════════ HELPERS ═══════════════
function fmtINR(v){
  if(v>=10000000) return `₹${(v/10000000).toFixed(2)} Cr`;
  if(v>=100000) return `₹${(v/100000).toFixed(2)} L`;
  return `₹${v.toLocaleString('en-IN')}`;
}
function cagr(arr){ return ((Math.pow(arr[8]/arr[0], 1/8) - 1)*100).toFixed(1); }

// ═══════════════ RENDER HELPERS ═══════════════
function renderCAGRCards(){
  const el = document.getElementById('cagr-cards');
  el.innerHTML = CO.map(c => `
    <div class="card" style="text-align:center;padding:16px 8px">
      <div style="font-size:30px;font-weight:900;font-family:'IBM Plex Mono',monospace;">${cagr(RV[c.id])}%</div>
      <div style="font-size:11px;color:var(--st);margin-bottom:4px;">8-Year CAGR</div>
      <div style="font-size:13px;font-weight:700;color:${c.c}">${c.name}</div>
    </div>
  `).join('');
}

function renderGrowthBars(){
  const el = document.getElementById('growth-bars');
  el.innerHTML = CO.map((c,i) => {
    const d=RV[c.id], pct=((d[8]-d[0])/d[0]*100).toFixed(0);
    return `<div class="growth-bar-wrap" style="border-left-color:${c.c}">
      <div class="growth-co" style="color:${c.c}">${c.name}</div>
      <div class="growth-nums">
        <div><div style="font-size:10px;color:var(--st)">FY2018</div><div class="growth-num">₹${d[0]}B</div></div>
        <div class="growth-arrow">→</div>
        <div><div style="font-size:10px;color:var(--st)">FY2026E</div><div class="growth-num">₹${d[8]}B</div></div>
      </div>
      <div class="growth-pct" style="background:${rgba(c.c,0.13)};color:${c.c}">+${pct}%</div>
    </div>`;
  }).join('');
}

function renderHeatmap(){
  const rows = [
    {metric:'ROE', vals:[38.2,28.9,23.5,17.1,32.4], max:40},
    {metric:'ROA', vals:[24.6,20.8,16.2,12.3,19.7], max:26},
    {metric:'Margin', vals:[21.2,17.6,15.1,12.5,16.8], max:25},
  ];
  const el = document.getElementById('heatmap');
  el.innerHTML = rows.map(row => `
    <div class="hm-row">
      <div class="hm-label">${row.metric}</div>
      <div class="hm-cells">
        ${CO.map((c,i) => {
          const alpha = Math.round((row.vals[i]/row.max)*80+20).toString(16).padStart(2,'0');
          return `<div class="hm-cell" style="background:${c.c}${alpha}">
            <div class="hm-val">${row.vals[i]}%</div>
            <div class="hm-co">${c.k}</div>
          </div>`;
        }).join('')}
      </div>
    </div>
  `).join('');
}

function renderRiskCards(){
  const el = document.getElementById('risk-cards');
  el.innerHTML = RISK.map(d => `
    <div class="risk-card" style="border-top-color:${d.c}">
      <div class="risk-co" style="color:${d.c}">${d.company}</div>
      <div class="risk-big">${d.beta}</div>
      <div class="risk-sub">Beta (Market Risk)</div>
      <div style="font-size:22px;font-weight:800;font-family:'IBM Plex Mono',monospace;margin-bottom:4px;">${d.ret}%</div>
      <div class="risk-sub" style="margin-bottom:10px;">Avg Annual Return</div>
      <div class="risk-badge" style="background:${d.beta<0.85?'#36D98C22':'#F5A62322'};border:1px solid ${d.beta<0.85?'#36D98C55':'#F5A62355'};color:${d.beta<0.85?'#36D98C':'#F5A623'}">${d.beta<0.85?'🟢 LOW RISK':'🟡 MODERATE'}</div>
    </div>
  `).join('');
}

function renderRARBars(){
  const sorted = [...RISK].sort((a,b)=>(b.ret/b.beta)-(a.ret/a.beta));
  const max = 35;
  const el = document.getElementById('rar-bars');
  el.innerHTML = sorted.map(d => {
    const rar = (d.ret/d.beta).toFixed(1);
    return `<div class="rar-row">
      <div class="rar-top">
        <span style="font-size:14px;font-weight:700;color:${d.c}">${d.company}</span>
        <span style="font-size:16px;font-weight:800;font-family:'IBM Plex Mono',monospace;">${rar}</span>
      </div>
      <div class="rar-track"><div class="rar-fill" style="width:${(rar/max)*100}%;background:${d.c}"></div></div>
    </div>`;
  }).join('');
}

function renderValSummary(){
  const el = document.getElementById('val-summary');
  el.innerHTML = CO.map((c,i) => {
    const eps=EP[c.id][8], pe=PE_DATA[i].pe, div=PE_DATA[i].div;
    const epsGrowth = ((EP[c.id][8]/EP[c.id][0]-1)*100).toFixed(0);
    return `<div class="val-sum" style="border-top-color:${c.c}">
      <div class="val-co" style="color:${c.c}">${c.name}</div>
      ${[['FY26E EPS',`₹${eps}`],['P/E Ratio',`${pe}x`],['Div Payout',`${div}%`],['Intrinsic ≈',`₹${Math.round((eps*pe)/100)*100}`]].map(([l,v])=>`
        <div class="val-row"><span class="val-lbl">${l}</span><span class="val-val">${v}</span></div>
      `).join('')}
      <div class="val-growth"><div class="val-growth-lbl">EPS Growth (8Y)</div><div class="val-growth-num" style="color:${c.c}">+${epsGrowth}%</div></div>
    </div>`;
  }).join('');
}

// ═══════════════ CHART BUILDERS ═══════════════
function buildRevLine(){
  const ds = CO.map(c=>({
    label:c.k, data:RV[c.id], borderColor:c.c, backgroundColor:'transparent',
    borderWidth:2.5, pointRadius:0, tension:0.3,
  }));
  makeChart('chart-rev-line',{type:'line',data:{labels:YRS,datasets:ds},options:{
    responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{labels:{color:'#7B93B5'}}},
    scales:{x:{...axisX},y:{...axisY}},
  }});
}

function buildYoY(){
  const yoyYrs = YRS.slice(1);
  const ds = CO.map(c=>({
    label:c.k, data:yoyYrs.map((_,i)=>+((RV[c.id][i+1]-RV[c.id][i])/RV[c.id][i]*100).toFixed(1)),
    backgroundColor:rgba(c.c,0.82), borderRadius:3,
  }));
  makeChart('chart-yoy',{type:'bar',data:{labels:yoyYrs,datasets:ds},options:{
    responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{labels:{color:'#7B93B5'}}},
    scales:{x:{...axisX},y:{...axisY}},
  }});
}

function buildProfBar(id, key, max){
  makeChart(id,{type:'bar',data:{
    labels:PROF.map(d=>d.company),
    datasets:[{label:key.toUpperCase(), data:PROF.map(d=>d[key]),
      backgroundColor:PROF.map(d=>rgba(d.c,0.85)), borderRadius:4}],
  },options:{
    indexAxis:'y',responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{display:false}},
    scales:{x:{...axisX,max},y:{...axisY,ticks:{color:'#E4EAF5',font:{size:12}}}},
  }});
}

function buildRadar(id){
  const ds = CO.map(c=>({
    label:c.k, data:RADAR_DATA[c.id], borderColor:c.c,
    backgroundColor:rgba(c.c,0.1), pointBackgroundColor:c.c, borderWidth:2,
  }));
  makeChart(id,{type:'radar',data:{labels:RADAR_DATA.labels,datasets:ds},options:{
    responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{labels:{color:'#7B93B5'}}},
    scales:{r:{grid:{color:'#1C2E4A'},ticks:{display:false},pointLabels:{color:'#7B93B5',font:{size:12}},min:0,max:100}},
  }});
}

function buildScatter(){
  const ds = RISK.map(d=>({
    label:d.company, data:[{x:d.beta,y:d.ret}],
    backgroundColor:rgba(d.c,0.85), pointRadius:10, pointHoverRadius:13,
  }));
  makeChart('chart-scatter',{type:'scatter',data:{datasets:ds},options:{
    responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg, callbacks:{label:ctx=>`${ctx.dataset.label} — Beta: ${ctx.parsed.x}, Return: ${ctx.parsed.y}%`}},legend:{labels:{color:'#7B93B5'}}},
    scales:{
      x:{...axisX,min:0.6,max:1.2,title:{display:true,text:'Beta → (Higher = More Risk)',color:'#7B93B5',font:{size:12}}},
      y:{...axisY,min:8,max:30,title:{display:true,text:'Avg Return %',color:'#7B93B5',font:{size:12}}},
    },
  }});
}

function buildEPS(){
  const ds = CO.map(c=>({
    label:c.k, data:EP[c.id], borderColor:c.c, backgroundColor:'transparent',
    borderWidth:2.5, pointRadius:0, tension:0.3,
  }));
  makeChart('chart-eps',{type:'line',data:{labels:YRS,datasets:ds},options:{
    responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{labels:{color:'#7B93B5'}}},
    scales:{x:{...axisX},y:{...axisY}},
  }});
}

function buildPE(){
  makeChart('chart-pe',{type:'bar',data:{
    labels:PE_DATA.map(d=>d.company),
    datasets:[{label:'P/E Ratio',data:PE_DATA.map(d=>d.pe),backgroundColor:PE_DATA.map(d=>rgba(d.c,0.85)),borderRadius:5}],
  },options:{
    responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{display:false}},
    scales:{x:{...axisX,ticks:{color:'#E4EAF5',font:{size:12}}},y:{...axisY,max:40}},
  }});
}

function buildWACC(){
  makeChart('chart-wacc',{type:'bar',data:{
    labels:CAP.map(d=>d.company),
    datasets:[{label:'WACC %',data:CAP.map(d=>d.wacc),backgroundColor:CAP.map(d=>rgba(d.c,0.85)),borderRadius:4}],
  },options:{
    indexAxis:'y',responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{display:false}},
    scales:{x:{...axisX,max:14},y:{...axisY,ticks:{color:'#E4EAF5',font:{size:12}}}},
  }});
}

function buildDE(){
  makeChart('chart-de',{type:'bar',data:{
    labels:CAP.map(d=>d.company),
    datasets:[{label:'D/E %',data:CAP.map(d=>d.de),backgroundColor:CAP.map(d=>rgba(d.c,0.85)),borderRadius:4}],
  },options:{
    indexAxis:'y',responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{display:false}},
    scales:{x:{...axisX,max:25},y:{...axisY,ticks:{color:'#E4EAF5',font:{size:12}}}},
  }});
}

function buildCapStr(){
  makeChart('chart-capstr',{type:'bar',data:{
    labels:CAP.map(d=>d.company),
    datasets:[
      {label:'Equity %',data:CAP.map(d=>d.equity),backgroundColor:rgba('#36D98C',0.82),stack:'a',borderRadius:0},
      {label:'Debt %',data:CAP.map(d=>d.debt),backgroundColor:rgba('#F46AB4',0.82),stack:'a',borderRadius:4},
    ],
  },options:{
    indexAxis:'y',responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{labels:{color:'#7B93B5'}}},
    scales:{x:{...axisX,max:100},y:{...axisY,ticks:{color:'#E4EAF5',font:{size:12}}}},
  }});
}

function buildLev(){
  makeChart('chart-lev',{type:'bar',data:{
    labels:LEV.map(d=>d.company),
    datasets:[
      {label:'DOL (Op. Leverage)',data:LEV.map(d=>d.dol),backgroundColor:rgba('#3ABEFF',0.82),borderRadius:3},
      {label:'DFL (Fin. Leverage)',data:LEV.map(d=>d.dfl),backgroundColor:rgba('#F5A623',0.82),borderRadius:3},
    ],
  },options:{
    indexAxis:'y',responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{labels:{color:'#7B93B5'}}},
    scales:{x:{...axisX,max:5},y:{...axisY,ticks:{color:'#E4EAF5',font:{size:12}}}},
  }});
}

// ══ TVM ══
let tvmAmt=100000, tvmYrs=10, tvmScenario='base';

function buildTVM(){
  const r = RATES[tvmScenario];
  const ids = ['techm','infosys','hcl','wipro','mindtree'];
  const rArr = [r.techm,r.infosys,r.hcl,r.wipro,r.mindtree];
  const labels = Array.from({length:tvmYrs+1},(_,i)=>`Y${i}`);
  const ds = CO.map((c,i)=>({
    label:c.k, borderColor:c.c, backgroundColor:'transparent',
    data:labels.map((_,yr)=>Math.round(tvmAmt*Math.pow(1+rArr[i]/100,yr))),
    borderWidth:2.5, pointRadius:0, tension:0.3,
  }));
  makeChart('chart-tvm',{type:'line',data:{labels,datasets:ds},options:{
    responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg,callbacks:{label:ctx=>`${ctx.dataset.label}: ${fmtINR(ctx.parsed.y)}`}},legend:{labels:{color:'#7B93B5'}}},
    scales:{
      x:{...axisX},
      y:{...axisY,ticks:{callback:v=>v>=10000000?`${(v/10000000).toFixed(1)}Cr`:v>=100000?`${(v/100000).toFixed(0)}L`:`${(v/1000).toFixed(0)}K`,color:'#7B93B5',font:{size:11}}},
    },
  }});
  // FV bars
  const fvData = CO.map((c,i)=>({...c,rate:rArr[i],fv:Math.round(tvmAmt*Math.pow(1+rArr[i]/100,tvmYrs))}))
    .sort((a,b)=>b.fv-a.fv);
  const maxFV = fvData[0].fv;
  const el = document.getElementById('tvm-fv-bars');
  el.innerHTML = fvData.map(d=>`
    <div class="tvm-fv-row">
      <div class="tvm-fv-top">
        <span class="tvm-fv-co" style="color:${d.c}">${d.k}</span>
        <span class="tvm-fv-rate">@${d.rate}%</span>
      </div>
      <div class="tvm-fv-amt">${fmtINR(d.fv)}</div>
      <div class="rar-track"><div class="rar-fill" style="width:${(d.fv/maxFV)*100}%;background:${d.c}"></div></div>
    </div>
  `).join('');
  // Update titles
  document.getElementById('tvm-chart-title').textContent = `Investment Growth over ${tvmYrs} Years — ${tvmScenario.charAt(0).toUpperCase()+tvmScenario.slice(1)} Case`;
  document.getElementById('tvm-fv-title').textContent = `Future Value after ${tvmYrs} Yrs`;
}

function setScenario(sc){
  tvmScenario=sc;
  ['bull','base','bear'].forEach(s=>{
    const btn=document.getElementById(`sc-${s}`);
    btn.className='sc-btn'+(s===sc?` active-${s}`:'');
  });
  buildTVM();
}

document.getElementById('tvm-amt').addEventListener('input',function(){
  tvmAmt=+this.value;
  document.getElementById('tvm-amt-display').textContent=fmtINR(tvmAmt);
  buildTVM();
});
document.getElementById('tvm-yr').addEventListener('input',function(){
  tvmYrs=+this.value;
  document.getElementById('tvm-yr-display').textContent=`${tvmYrs} Years`;
  buildTVM();
});

// ══ FORECAST ══
let fcScenario='base';
function buildFC(){
  const data = FC[fcScenario];
  const keys=['TechM','Infosys','HCL','Wipro','Mindtree'];
  const ds = CO.map((c,i)=>({
    label:c.k, data:data.map(d=>d[keys[i]]),
    backgroundColor:rgba(c.c,0.82), borderRadius:4,
  }));
  makeChart('chart-fc',{type:'bar',data:{labels:data.map(d=>d.year),datasets:ds},options:{
    responsive:true,maintainAspectRatio:false,
    plugins:{tooltip:{...ttCfg},legend:{labels:{color:'#7B93B5'}}},
    scales:{x:{...axisX},y:{...axisY}},
  }});
  const labels = {'bull':'Bull','base':'Base','bear':'Bear'};
  document.getElementById('fc-chart-title').textContent=`Revenue Forecast FY26–FY28 (₹ Billion) — ${labels[fcScenario]} Case`;
}
function setForecast(sc){
  fcScenario=sc;
  document.getElementById('fc-bull').className='fc-btn'+(sc==='bull'?' fb':'');
  document.getElementById('fc-base').className='fc-btn'+(sc==='base'?' fbase':'');
  document.getElementById('fc-bear').className='fc-btn'+(sc==='bear'?' fbear':'');
  buildFC();
}

// ═══════════════ TAB SWITCHING ═══════════════
const built = new Set();

function initTab(name){
  if(built.has(name)) return;
  built.add(name);
  switch(name){
    case 'revenue':
      renderCAGRCards(); renderGrowthBars();
      buildRevLine(); buildYoY(); break;
    case 'profit':
      renderHeatmap();
      buildProfBar('chart-roe','roe',50);
      buildProfBar('chart-roa','roa',30);
      buildProfBar('chart-margin','margin',30);
      buildRadar('chart-radar'); break;
    case 'risk':
      renderRiskCards(); renderRARBars(); buildScatter(); break;
    case 'tvm':
      buildTVM(); break;
    case 'valuation':
      renderValSummary(); buildEPS(); buildPE(); break;
    case 'capital':
      buildWACC(); buildDE(); buildCapStr(); buildLev(); break;
    case 'forecast':
      buildFC(); buildRadar('chart-radar2'); break;
  }
}

document.querySelectorAll('.tab-btn').forEach(btn=>{
  btn.addEventListener('click',()=>{
    document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
    document.querySelectorAll('.tab-pane').forEach(p=>p.classList.remove('active'));
    btn.classList.add('active');
    const name = btn.dataset.tab;
    document.getElementById(`pane-${name}`).classList.add('active');
    initTab(name);
  });
});
</script>
</body>
</html>
