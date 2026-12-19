<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Sample Certificate Record Page (Demo)</title> <!-- ✏️ EDIT: page title -->
<meta name="claude:search" content="A demo page that shows how a trade certificate record could be laid out: collapsible sections for general details, exporter, consignee, transport and goods. All names and numbers are made up. Looks like a clean document viewer with a green accent. Similar to a shipment or document lookup page.">
<style>
:root{
  --bg:#f3f5f2; --surface:#ffffff; --ink:#1d2a24; --muted:#5d6b64; --line:#d5ddd8;
  --accent:#1f6b4f; --accent-ink:#ffffff; --note-bg:#fff4d6; --note-ink:#5a4300; --note-line:#e8c766;
  box-sizing:border-box;
  padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){
    --bg:#121815; --surface:#1a221e; --ink:#e6ede9; --muted:#93a39a; --line:#2c3832;
    --accent:#5fc59a; --accent-ink:#0b1a13; --note-bg:#3a2f0c; --note-ink:#f3dc98; --note-line:#6b5718;
  }
}
:root[data-theme="dark"]{
  --bg:#121815; --surface:#1a221e; --ink:#e6ede9; --muted:#93a39a; --line:#2c3832;
  --accent:#5fc59a; --accent-ink:#0b1a13; --note-bg:#3a2f0c; --note-ink:#f3dc98; --note-line:#6b5718;
}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 "Segoe UI",Tahoma,Vazirmatn,system-ui,sans-serif}
.note{background:var(--note-bg);color:var(--note-ink);border-bottom:1px solid var(--note-line);padding:10px 16px;text-align:center;font-size:14px}
.note b{font-weight:700}
main{max-width:860px;margin:0 auto;padding:24px 16px 48px}
header{padding:8px 0 20px}
header p{margin:0 0 4px;color:var(--muted);font-size:14px}
h1{margin:0 0 10px;font-size:clamp(1.5rem,4.5vw,2.1rem);line-height:1.2;letter-spacing:-.01em}
.ref{display:inline-flex;gap:8px;align-items:center;padding:6px 12px;border:1px solid var(--line);border-radius:6px;background:var(--surface);font-variant-numeric:tabular-nums}
.badge{display:inline-block;margin-inline-start:8px;padding:6px 12px;border-radius:6px;background:var(--accent);color:var(--accent-ink);font-weight:600;font-size:14px}
details{background:var(--surface);border:1px solid var(--line);border-radius:6px;margin:0 0 12px}
summary{cursor:pointer;list-style:none;display:flex;justify-content:space-between;align-items:center;padding:14px 16px;font-weight:600;font-size:1.05rem}
summary::-webkit-details-marker{display:none}
summary::after{content:"▾";color:var(--muted);transition:transform .2s}
details:not([open]) summary::after{transform:rotate(-90deg)}
summary:focus-visible,button:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
dl{margin:0;padding:0 16px 8px}
.row{display:grid;grid-template-columns:minmax(120px,220px) 1fr;gap:12px;padding:10px 0;border-top:1px solid var(--line)}
dt{color:var(--muted);font-size:.92rem}
dd{margin:0;overflow-wrap:anywhere}
.scroll{overflow-x:auto;padding:0 16px 16px}
table{border-collapse:collapse;width:100%;min-width:640px;font-size:.92rem}
th,td{border:1px solid var(--line);padding:8px 10px;text-align:start;white-space:nowrap}
th{background:var(--bg);color:var(--muted);font-weight:600}
.actions{display:flex;gap:10px;margin-top:20px}
button{font:inherit;padding:10px 18px;border-radius:6px;border:1px solid var(--accent);background:var(--accent);color:var(--accent-ink);cursor:pointer}
button.alt{background:transparent;color:var(--accent)}
@media (max-width:560px){.row{grid-template-columns:1fr;gap:2px}}
@media print{.note,.actions{display:none}body{background:#fff}}
</style>
</head>
<body>
<main>
  <header>
    <p>Certificate record (sample)</p>
    <h1>Certificate of Origin — Sample Layout</h1> <!-- ✏️ EDIT: heading -->
    <span class="ref">Ref: <strong>SAMPLE-000123</strong></span><span class="badge">Sample data</span> <!-- ✏️ EDIT: reference number and "Sample data" badge -->
  </header>

  <details open>
    <summary>General</summary>
    <dl>
      <div class="row"><dt>Certificate type</dt><dd>Sample type A</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Issue date</dt><dd>2026-01-01</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Reference number</dt><dd>SAMPLE-000123</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Issuing organization</dt><dd>Example Chamber of Commerce (fictional)</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Signed by</dt><dd>Jane Example, Sample Officer</dd><!-- ✏️ EDIT --></div>
    </dl>
  </details>

  <details open>
    <summary>Exporter</summary>
    <dl>
      <div class="row"><dt>Company ID</dt><dd>0000000001</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Company name</dt><dd>Sample Export Co., Ltd.</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Contact</dt><dd>info@example.com</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Address</dt><dd>1 Example Street, Sample City</dd><!-- ✏️ EDIT --></div>
    </dl>
  </details>

  <details open>
    <summary>Consignee</summary>
    <dl>
      <div class="row"><dt>Destination country</dt><dd>Sampleland</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Consignee name</dt><dd>Demo Import Logistics Ltd.</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Address</dt><dd>Unit 5, Demo Building, Test Road, Example Town</dd><!-- ✏️ EDIT --></div>
      <div class="row"><dt>Telephone</dt><dd>+00 000 000 0000</dd><!-- ✏️ EDIT --></div>
    </dl>
  </details>

  <details open>
    <summary>Transportation</summary>
    <dl>
      <div class="row"><dt>Transport type</dt><dd>Road</dd><!-- ✏️ EDIT --></div>
    </dl>
    <div class="scroll">
      <table>
        <thead><tr><th>Row</th><th>Border</th><th>Transit type</th><th>Vehicle</th><th>Bill of lading</th><th>Notes</th></tr></thead>
        <tbody><tr><td>1</td><td>—</td><td>Road</td><td>TRUCK-000-SAMPLE</td><td>—</td><td>—</td></tr></tbody> <!-- ✏️ EDIT: sample row, copy this row to add more -->
      </table>
    </div>
  </details>

  <details open>
    <summary>Goods</summary>
    <div class="scroll">
      <table>
        <thead><tr><th>Row</th><th>HS code</th><th>Title</th><th>Amount</th><th>Unit</th><th>Gross weight</th><th>Net weight</th><th>Invoice no.</th><th>Invoice date</th></tr></thead>
        <tbody><tr><td>1</td><td>000000</td><td>Sample goods</td><td>1,000</td><td>Carton</td><td>10,000 kg</td><td>9,000 kg</td><td>INV-SAMPLE-1</td><td>2026-01-01</td></tr></tbody> <!-- ✏️ EDIT: sample row, copy this row to add more -->
      </table>
    </div>
  </details>

  <details>
    <summary>Notes</summary>
    <dl><div class="row"><dt>Description</dt><dd>No information.</dd><!-- ✏️ EDIT --></div></dl>
  </details>

  <div class="actions">
    <button id="toggle" type="button">Collapse all</button>
  </div>
</main>
<script>
(function(){
  var all=document.querySelectorAll('details');
  var open=true;
  document.getElementById('toggle').addEventListener('click',function(e){
    open=!open;
    all.forEach(function(d){d.open=open});
    e.target.textContent=open?'Collapse all':'Expand all';
  });
})();
</script>
</body>
</html>
