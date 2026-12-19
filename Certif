<!DOCTYPE html>
<html lang="en" dir="ltr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Sample Certificate Record (Demo)</title><!-- ✏️ EDIT: tab title -->
<meta name="claude:search" content="A demo record page with a light blue and white card layout. Collapsible cards show general details, exporter, consignee, transportation and goods tables. All data is made up. Similar to a document or shipment lookup page.">
<style>
:root{
  --ink:#082f49; --ink-soft:#0e4f74; --bg:#f1f5f9; --bg2:#eef6fb; --card:#ffffff; --line:#e2e8f0;
  --muted:#64748b; --accent:#0ea5e9; --accent-soft:#e0f2fe; --head1:#f8fafc; --head2:#f1f5f9;
  --th:#f8fafc; --td:#1e293b; --zebra:#fafcfe; --faint:#94a3b8; --btn-hover:#0284c7;
  --sample-bg:#fef3c7; --sample-ink:#92400e;
  --radius:14px;
  --shadow-sm:0 1px 2px rgba(8,47,73,.06),0 1px 3px rgba(8,47,73,.08);
  --shadow-md:0 4px 12px rgba(8,47,73,.08),0 2px 4px rgba(8,47,73,.06);
  color-scheme:light;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;font-family:"Inter","Segoe UI",system-ui,-apple-system,sans-serif;
  background:linear-gradient(180deg,var(--bg2) 0%,var(--bg) 100%);background-color:var(--bg);
  color:var(--ink);line-height:1.55;min-height:100%;padding:24px 16px 64px}
.layout{max-width:1120px;margin:0 auto}
.page-title{text-align:center;margin:8px 0 28px}
.eyebrow{display:inline-flex;align-items:center;gap:8px;font-size:12px;letter-spacing:.14em;text-transform:uppercase;
  color:var(--accent);background:var(--accent-soft);padding:6px 14px;border-radius:999px;font-weight:600}
.page-title h1{font-size:clamp(22px,4vw,32px);margin:14px 0 6px;color:var(--ink)}
.subtitle{color:var(--muted);font-size:14px;font-family:ui-monospace,"SF Mono",Menlo,monospace}
.sample-badge{display:inline-flex;align-items:center;gap:6px;margin-top:12px;font-size:13px;font-weight:600;
  color:var(--sample-ink);background:var(--sample-bg);padding:6px 14px;border-radius:999px}
.verified{display:inline-flex;align-items:center;gap:6px;margin-top:12px;font-size:13px;font-weight:600;
  color:#15803d;background:#dcfce7;padding:6px 14px;border-radius:999px}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--radius);box-shadow:var(--shadow-sm);
  margin-bottom:18px;overflow:hidden;transition:box-shadow .2s ease}
.card:hover{box-shadow:var(--shadow-md)}
.card-header{display:flex;align-items:center;justify-content:space-between;padding:16px 22px;
  background:linear-gradient(180deg,var(--head1),var(--head2));border-bottom:1px solid var(--line);
  cursor:pointer;user-select:none}
.card-header h2{margin:0;font-size:16px;font-weight:600;color:var(--ink);display:flex;align-items:center;gap:10px}
.card-header h2::before{content:"";width:4px;height:18px;background:var(--accent);border-radius:2px}
.chevron{transition:transform .25s ease;color:var(--ink-soft);font-size:13px}
.card.collapsed .chevron{transform:rotate(-90deg)}
.card.collapsed .card-body{display:none}
.card-header:focus-visible,.btn:focus-visible{outline:3px solid var(--accent);outline-offset:-3px}
.card-body{padding:18px 22px 22px}
.info-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:14px 28px}
.info-row{display:flex;flex-direction:column;gap:4px;padding:10px 0;border-bottom:1px dashed var(--line)}
.key{font-size:12px;font-weight:600;letter-spacing:.04em;text-transform:uppercase;color:var(--muted)}
.value{font-size:14.5px;color:var(--ink);word-break:break-word}
.value.mono{font-family:ui-monospace,"SF Mono",Menlo,monospace;font-size:13px}
.value.empty{color:var(--faint);font-style:italic}
.table-wrap{overflow-x:auto;border-radius:10px;border:1px solid var(--line);margin-top:6px}
table.data-table{width:100%;border-collapse:collapse;font-size:13.5px;min-width:720px}
.data-table thead th{background:var(--th);color:var(--ink);font-weight:600;font-size:12px;text-transform:uppercase;
  letter-spacing:.04em;padding:12px 14px;text-align:left;border-bottom:2px solid var(--line);white-space:nowrap}
.data-table tbody td{padding:12px 14px;border-bottom:1px solid var(--line);color:var(--td);vertical-align:top}
.data-table tbody tr:last-child td{border-bottom:none}
.data-table tbody tr:nth-child(even){background:var(--zebra)}
.data-table tbody tr:hover{background:var(--accent-soft)}
.data-table td.num{font-variant-numeric:tabular-nums;text-align:right}
.empty-cell{color:var(--faint)}
.actions{display:flex;flex-wrap:wrap;gap:10px;justify-content:flex-end;margin-top:26px;padding-top:20px;border-top:1px solid var(--line)}
.btn{display:inline-flex;align-items:center;gap:8px;padding:10px 20px;border-radius:10px;border:1px solid var(--accent);
  background:var(--accent);color:#fff;font-size:14px;font-weight:600;cursor:pointer;font-family:inherit;
  transition:transform .12s ease,background .2s ease}
.btn:hover{background:var(--btn-hover)}
.btn:active{transform:translateY(1px)}
@media print{
  @page{size:A4 landscape;margin:10mm}
  body{background:#fff;padding:0;font-size:10pt}
  .no-print{display:none!important}
  .card{box-shadow:none;border:1px solid #b8c2cc;page-break-inside:avoid;margin-bottom:8px}
  .card.collapsed .card-body{display:block!important}
  .chevron{display:none}
  table.data-table{min-width:0!important;table-layout:fixed;font-size:8pt}
  .data-table thead th{white-space:normal;padding:5px 4px}
}
</style>
</head>
<body>
<div class="layout">

  <header class="page-title">
    <span class="eyebrow">Certificate Record</span>
    <h1>Certificate of Origin — Sample</h1><!-- ✏️ EDIT: heading -->
    <div class="subtitle">Ref: SAMPLE-000123</div><!-- ✏️ EDIT: reference number -->
    <div class="verified"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" width="14" height="14" aria-hidden="true"><path d="M20 6L9 17l-5-5"/></svg> Sample Certificate (demo data)</div><!-- ✏️ EDIT: green badge text -->
  </header>

  <section class="card" data-collapsible>
    <div class="card-header" role="button" tabindex="0" aria-expanded="true"><h2>General</h2><span class="chevron">▾</span></div>
    <div class="card-body">
    <div class="info-grid">
      <div class="info-row"><span class="key">CO Type</span><span class="value">Sample type A</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Issue Date</span><span class="value mono">2026/01/01</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Reference Number</span><span class="value mono">SAMPLE-000123</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">QR-Code</span><span class="value mono">SAMPLE-QR-0000-PLACEHOLDER</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Certifying Organization</span><span class="value">Example Chamber of Commerce (fictional)</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Authority Branch</span><span class="value">Example Chamber, Main Branch</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Authenticator Name and Position</span><span class="value">Jane Example — Sample Officer</span></div><!-- ✏️ EDIT -->
    </div>
    </div>
  </section>

  <section class="card" data-collapsible>
    <div class="card-header" role="button" tabindex="0" aria-expanded="true"><h2>Exporter</h2><span class="chevron">▾</span></div>
    <div class="card-body">
    <div class="info-grid">
      <div class="info-row"><span class="key">ID</span><span class="value mono">0000000001</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Company Name</span><span class="value">Sample Export Co., Ltd.</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Name</span><span class="value">Sample Export Co., Ltd.</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Tel</span><span class="value mono">Email: info@example.com</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Address</span><span class="value">1 Example Street, Sample City</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">On behalf of</span><span class="value empty">No information found.</span></div><!-- ✏️ EDIT -->
    </div>
    </div>
  </section>

  <section class="card" data-collapsible>
    <div class="card-header" role="button" tabindex="0" aria-expanded="true"><h2>Consignee</h2><span class="chevron">▾</span></div>
    <div class="card-body">
    <div class="info-grid">
      <div class="info-row"><span class="key">Destination Country</span><span class="value">Sampleland</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Consignee Name</span><span class="value">Demo Import Logistics Ltd.</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Consignee Address</span><span class="value">Unit 5, Demo Building, Test Road, Example Town</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Telephone</span><span class="value mono">Mr. Sample +00 000 000 0000</span></div><!-- ✏️ EDIT -->
      <div class="info-row"><span class="key">Notify to</span><span class="value mono">E-mail: notify@example.com</span></div><!-- ✏️ EDIT -->
    </div>
    </div>
  </section>

  <section class="card" data-collapsible>
    <div class="card-header" role="button" tabindex="0" aria-expanded="true"><h2>Transportation</h2><span class="chevron">▾</span></div>
    <div class="card-body">
    <div class="info-grid">
      <div class="info-row"><span class="key">Export Type</span><span class="value">On Ground</span></div><!-- ✏️ EDIT -->
    </div>
      <div class="table-wrap"><table class="data-table">
        <thead><tr><th>Row</th><th>Goods Delivery Border</th><th>Transit Type Title</th><th>Vehicle Specification</th><th>Bill Of Lading Serial</th><th>Transit Description</th></tr></thead>
        <tbody>
          <tr><td>1</td><td class="empty-cell">—</td><td>On Ground</td><td>TRUCK-000-SAMPLE</td><td class="empty-cell">—</td><td class="empty-cell">—</td></tr><!-- ✏️ EDIT: copy this row to add more -->
        </tbody>
      </table></div>
    </div>
  </section>

  <section class="card" data-collapsible>
    <div class="card-header" role="button" tabindex="0" aria-expanded="true"><h2>Goods</h2><span class="chevron">▾</span></div>
    <div class="card-body">
      <div class="table-wrap"><table class="data-table">
        <thead><tr><th>Row</th><th>HS Code</th><th>Title</th><th>Amount</th><th>Unit Type</th><th>2nd Amount</th><th>2nd Unit</th><th>Origin Criterion</th><th>Gross Weight</th><th>Net Weight</th><th>Weight Unit</th><th>Invoice No</th><th>Invoice Date</th></tr></thead>
        <tbody>
          <tr><td>1</td><td>000000</td><td>Sample goods</td><td class="num">1,000</td><td>Carton</td><td class="empty-cell">—</td><td></td><td>P</td><td class="num">10,000</td><td class="num">9,000</td><td>Kg</td><td>INV-SAMPLE-1</td><td>2026-01-01</td></tr><!-- ✏️ EDIT: copy this row to add more -->
        </tbody>
      </table></div>
    </div>
  </section>

  <section class="card" data-collapsible>
    <div class="card-header" role="button" tabindex="0" aria-expanded="true"><h2>For Official Use</h2><span class="chevron">▾</span></div>
    <div class="card-body">
    <div class="info-grid">
      <div class="info-row"><span class="key">CO Description</span><span class="value empty">No information found.</span></div><!-- ✏️ EDIT -->
    </div>
    </div>
  </section>

  <div class="actions no-print">
    <button class="btn" id="printBtn" type="button">Print</button><!-- ✏️ EDIT: print button (works when you open the file in your browser) -->
  </div>
</div>
<script>
(function(){
  var cards=document.querySelectorAll('[data-collapsible]');
  function setState(card,collapsed){
    card.classList.toggle('collapsed',collapsed);
    card.querySelector('.card-header').setAttribute('aria-expanded',String(!collapsed));
  }
  cards.forEach(function(card){
    var h=card.querySelector('.card-header');
    function flip(){setState(card,!card.classList.contains('collapsed'))}
    h.addEventListener('click',flip);
    h.addEventListener('keydown',function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();flip()}});
  });
  document.getElementById('printBtn').addEventListener('click',function(){window.print()});
})();
</script>
</body>
</html>
