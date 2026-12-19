+++
title = 'The Giving Pledge'
seo_title = 'The Giving Pledge - Drona Academy'
description = "The Giving Pledge: our promise to give away ₹7,59,727 to meaningful causes, and a live record of how much has been given so far."
date = 2026-11-30T00:00:00+00:00
draft = false
+++

We have pledged to give away **₹7,59,727** to meaningful causes. This page keeps us honest: every donation made towards the pledge is recorded below, and the chart shows how much has been given and how much is still left to give.

If you would like to contact us, reach out at <a href="mailto:dropofinspiration@protonmail.com">dropofinspiration@protonmail.com</a>.

<style>
.gp-viz {
  --surface-1: var(--bs-body-bg, #fcfcfb);
  --text-primary: var(--bs-body-color, #0b0b0b);
  --text-secondary: #52514e;
  --remaining: #d9d8d3;
  --series-1: #2a78d6; --series-2: #eb6834; --series-3: #1baf7a; --series-4: #eda100;
  --series-5: #e87ba4; --series-6: #008300; --series-7: #4a3aa7; --series-8: #e34948;
  max-width: 720px; margin: 24px 0; color: var(--text-primary);
}
@media (prefers-color-scheme: dark) {
  .gp-viz {
    --text-secondary: #c3c2b7;
    --remaining: #3a3a37;
    --series-1: #3987e5; --series-2: #d95926; --series-3: #199e70; --series-4: #c98500;
    --series-5: #d55181; --series-6: #008300; --series-7: #9085e9; --series-8: #e66767;
  }
}
.gp-wrap { display: flex; flex-wrap: wrap; align-items: center; gap: 32px; }
.gp-chart { position: relative; width: 260px; height: 260px; flex: 0 0 260px; }
.gp-chart svg { width: 100%; height: 100%; transform: rotate(-90deg); }
.gp-chart circle { fill: none; stroke-width: 34; cursor: pointer; }
.gp-chart circle.gp-hit { stroke: transparent; stroke-width: 54; }
.gp-centre { position: absolute; inset: 0; display: flex; flex-direction: column; align-items: center; justify-content: center; pointer-events: none; text-align: center; }
.gp-centre .gp-pct { font-size: 2rem; font-weight: 700; line-height: 1.1; }
.gp-centre .gp-sub { font-size: 0.85rem; color: var(--text-secondary); }
.gp-stats { flex: 1 1 260px; }
.gp-stat { margin-bottom: 16px; }
.gp-stat .gp-label { font-size: 0.9rem; color: var(--text-secondary); }
.gp-stat .gp-value { font-size: 1.6rem; font-weight: 700; }
.gp-legend { list-style: none; padding: 0; margin: 16px 0 0; font-size: 0.95rem; }
.gp-legend li { display: flex; align-items: center; gap: 8px; margin-bottom: 6px; }
.gp-swatch { width: 12px; height: 12px; border-radius: 3px; flex-shrink: 0; }
.gp-tip { position: absolute; pointer-events: none; background: var(--surface-1); color: var(--text-primary); border: 1px solid var(--bs-border-color, #ccc); border-radius: 6px; padding: 6px 10px; font-size: 0.85rem; white-space: nowrap; box-shadow: 0 2px 8px rgba(0,0,0,0.15); display: none; z-index: 2; }
.gp-table { width: 100%; border-collapse: collapse; margin-top: 24px; font-size: 0.95rem; }
.gp-table th, .gp-table td { text-align: left; padding: 8px; border-bottom: 1px solid var(--bs-border-color, #ddd); }
.gp-table td.gp-num, .gp-table th.gp-num { text-align: right; font-variant-numeric: tabular-nums; }
</style>

<div class="gp-viz" id="gp-viz">
  <div class="gp-wrap">
    <div class="gp-chart">
      <svg viewBox="0 0 200 200" role="img" aria-labelledby="gp-desc"><title id="gp-desc">Giving Pledge progress</title></svg>
      <div class="gp-centre"><span class="gp-pct"></span><span class="gp-sub">given</span></div>
      <div class="gp-tip"></div>
    </div>
    <div class="gp-stats">
      <div class="gp-stat"><div class="gp-label">Pledged</div><div class="gp-value" data-gp="pledge"></div></div>
      <div class="gp-stat"><div class="gp-label">Given so far</div><div class="gp-value" data-gp="given"></div></div>
      <div class="gp-stat"><div class="gp-label">Left to give</div><div class="gp-value" data-gp="remaining"></div></div>
    </div>
  </div>
  <ul class="gp-legend"></ul>
  <table class="gp-table">
    <thead><tr><th>Month</th><th>Cause</th><th class="gp-num">Amount</th></tr></thead>
    <tbody></tbody>
  </table>
</div>

<script>
(function () {
  // Add new donations here. `amount` is in rupees.
  var PLEDGE = 759727;
  var DONATIONS = [
    { month: "November 2026", cause: "Red Brigade Lucknow", url: "https://redbrigade-lucknow.org/", amount: 12000 },
    { month: "December 2026", cause: "Haq Foundation", url: "https://haqfoundation.co/", amount: 2520 },
    { month: "December 2026", cause: "SOVO Foundation", url: "https://pages.razorpay.com/build-girls-toilets", amount: 5000 },
    { month: "December 2026", cause: "Shelter Trust", url: "https://milaap.org/fundraisers/help-shelter-trust-dm-1", amount: 2300 }
  ];

  var root = document.getElementById("gp-viz");
  var inr = function (n) { return "₹" + Math.round(n).toLocaleString("en-IN"); };
  var pct = function (n) { return (n / PLEDGE * 100).toFixed(1) + "%"; };

  // One colour per cause, in fixed order. Past 8 causes, the rest fold into "Other causes".
  var causes = [];
  DONATIONS.forEach(function (d) {
    var c = causes.find(function (x) { return x.name === d.cause; });
    if (!c) { c = { name: d.cause, total: 0 }; causes.push(c); }
    c.total += d.amount;
  });
  if (causes.length > 8) {
    var other = causes.splice(7).reduce(function (s, c) { return s + c.total; }, 0);
    causes.push({ name: "Other causes", total: other });
  }
  causes.forEach(function (c, i) { c.color = "var(--series-" + (i + 1) + ")"; });

  var given = DONATIONS.reduce(function (s, d) { return s + d.amount; }, 0);
  var remaining = Math.max(PLEDGE - given, 0);
  var slices = causes.concat(remaining > 0 ? [{ name: "Left to give", total: remaining, color: "var(--remaining)" }] : []);

  root.querySelector(".gp-pct").textContent = pct(given);
  root.querySelector('[data-gp="pledge"]').textContent = inr(PLEDGE);
  root.querySelector('[data-gp="given"]').textContent = inr(given);
  root.querySelector('[data-gp="remaining"]').textContent = inr(remaining);

  var svg = root.querySelector("svg");
  var tip = root.querySelector(".gp-tip");
  var chart = root.querySelector(".gp-chart");
  var NS = "http://www.w3.org/2000/svg";
  var R = 80, C = 2 * Math.PI * R, GAP = slices.length > 1 ? 2 : 0;
  var offset = 0;
  slices.forEach(function (s) {
    var len = s.total / PLEDGE * C;
    var draw = Math.max(len - GAP, 1.5);
    [false, true].forEach(function (hit) {
      var el = document.createElementNS(NS, "circle");
      el.setAttribute("cx", 100); el.setAttribute("cy", 100); el.setAttribute("r", R);
      el.setAttribute("stroke-dasharray", draw + " " + (C - draw));
      el.setAttribute("stroke-dashoffset", -offset);
      if (hit) el.setAttribute("class", "gp-hit"); else el.style.stroke = s.color;
      el.addEventListener("mousemove", function (e) {
        var box = chart.getBoundingClientRect();
        tip.innerHTML = "<strong>" + s.name + "</strong><br>" + inr(s.total) + " · " + pct(s.total);
        tip.style.left = (e.clientX - box.left + 12) + "px";
        tip.style.top = (e.clientY - box.top + 12) + "px";
        tip.style.display = "block";
      });
      el.addEventListener("mouseleave", function () { tip.style.display = "none"; });
      svg.appendChild(el);
    });
    offset += len;
  });

  var legend = root.querySelector(".gp-legend");
  slices.forEach(function (s) {
    var li = document.createElement("li");
    li.innerHTML = '<span class="gp-swatch" style="background:' + s.color + '"></span>' + s.name + " - " + inr(s.total) + " (" + pct(s.total) + ")";
    legend.appendChild(li);
  });

  var tbody = root.querySelector("tbody");
  DONATIONS.forEach(function (d) {
    var tr = document.createElement("tr");
    tr.innerHTML = "<td>" + d.month + '</td><td><a href="' + d.url + '">' + d.cause + '</a></td><td class="gp-num">' + inr(d.amount) + "</td>";
    tbody.appendChild(tr);
  });
})();
</script>
