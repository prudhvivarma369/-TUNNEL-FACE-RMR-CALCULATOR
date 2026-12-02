# -TUNNEL-FACE-RMR-CALCULATOR
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tunnel Face RMR Calculator (Bieniawski 1989)</title>
  <style>
    :root {
      --primary: #1e3a8a;
      --primary-light: #eff6ff;
      --border: #cbd5e1;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --success: #15803d;
      --warn: #b45309;
      --danger: #b91c1c;
    }

    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding: 16px; }
    .container { max-width: 920px; margin: 0 auto; }

    header {
      background: var(--primary);
      color: #fff;
      padding: 18px 20px;
      border-radius: 10px;
      margin-bottom: 16px;
    }
    header h1 { margin: 0 0 4px 0; font-size: 1.35rem; }
    header p { margin: 0; font-size: 0.88rem; opacity: 0.9; }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px 18px;
      margin-bottom: 16px;
      box-shadow: 0 1px 2px rgba(0,0,0,0.04);
    }
    .card h2 {
      margin: 0 0 12px 0;
      font-size: 1.05rem;
      color: var(--primary);
      border-bottom: 1px solid var(--border);
      padding-bottom: 6px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; }

    label { display: block; font-size: 0.82rem; font-weight: 600; color: var(--muted); margin-bottom: 4px; }
    input, select, textarea {
      width: 100%;
      padding: 9px 10px;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 0.92rem;
      background: #fff;
    }
    input:focus, select:focus, textarea:focus { outline: 2px solid #93c5fd; border-color: var(--primary); }

    .badge {
      background: var(--primary-light);
      color: var(--primary);
      padding: 3px 9px;
      border-radius: 999px;
      font-size: 0.82rem;
      font-weight: 700;
    }

    .summary-box {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 12px;
      background: var(--primary-light);
      border: 1px solid #bfdbfe;
      border-radius: 10px;
      padding: 14px;
      margin-bottom: 16px;
    }
    .stat { background: #fff; padding: 10px 12px; border-radius: 8px; border: 1px solid #dbeafe; }
    .stat .k { font-size: 0.75rem; color: var(--muted); font-weight: 600; text-transform: uppercase; }
    .stat .v { font-size: 1.25rem; font-weight: 800; color: var(--primary); margin-top: 2px; }
    .stat .sub { font-size: 0.78rem; color: var(--muted); margin-top: 2px; }

    .actions { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 18px; }
    button {
      border: none;
      border-radius: 7px;
      padding: 10px 16px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
    }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-secondary { background: #0f766e; color: #fff; }
    .btn-outline { background: #fff; color: var(--text); border: 1px solid var(--border); }
    .btn-danger { background: #fee2e2; color: var(--danger); }

    table { width: 100%; border-collapse: collapse; font-size: 0.84rem; }
    th, td { border: 1px solid var(--border); padding: 8px; text-align: left; }
    th { background: #f1f5f9; }
    .table-wrap { overflow-x: auto; }

    @media print {
      .no-print { display: none !important; }
      body { background: #fff; padding: 0; }
      .card { box-shadow: none; break-inside: avoid; }
    }
  </style>
</head>
<body>
<div class="container">
  <header>
    <h1>Tunnel Face RMR Calculator</h1>
    <p>Bieniawski (1989) / IS 13365 (Part 1) Rock Mass Classification &amp; Face Log</p>
  </header>

  <!-- Project & Face Metadata -->
  <div class="card">
    <h2>1. Project &amp; Face Details</h2>
    <div class="grid-3">
      <div>
        <label>Project / Section</label>
        <input type="text" id="project" placeholder="e.g., Kottavalasa–Koraput Doubling (SLPM–BGHU)" />
      </div>
      <div>
        <label>Tunnel No. / Face ID</label>
        <input type="text" id="tunnelId" placeholder="e.g., T-13 / P1 Heading" />
      </div>
      <div>
        <label>Chainage (Km / m)</label>
        <input type="text" id="chainage" placeholder="e.g., 5+949.066" />
      </div>
      <div>
        <label>Date</label>
        <input type="date" id="logDate" />
      </div>
      <div>
        <label>Lithology / Rock Type</label>
        <input type="text" id="rockType" placeholder="e.g., Khondalite / Charnockite / Quartzite" />
      </div>
      <div>
        <label>Logged By (Engineer / Geologist)</label>
        <input type="text" id="engineer" placeholder="Name &amp; Designation" />
      </div>
    </div>
  </div>

  <!-- 5 Basic Parameters -->
  <div class="card">
    <h2>2. Basic RMR Parameters <span class="badge" id="basicBadge">Basic RMR: 0</span></h2>
    <div class="grid-2">
      <div>
        <label>A1. Uniaxial Compressive Strength (UCS) / Point Load</label>
        <select id="ucs" onchange="calculateRMR()">
          <option value="15">&gt; 250 MPa (Point Load &gt; 10 MPa) — [15]</option>
          <option value="12">100 – 250 MPa (Point Load 4 – 10 MPa) — [12]</option>
          <option value="7" selected>50 – 100 MPa (Point Load 2 – 4 MPa) — [7]</option>
          <option value="4">25 – 50 MPa (Point Load 1 – 2 MPa) — [4]</option>
          <option value="2">5 – 25 MPa (Low strength) — [2]</option>
          <option value="1">1 – 5 MPa (Very low strength) — [1]</option>
          <option value="0">&lt; 1 MPa (Extremely weak) — [0]</option>
        </select>
      </div>

      <div>
        <label>A2. Drill Core Quality (RQD %)</label>
        <select id="rqd" onchange="calculateRMR()">
          <option value="20">90% – 100% — [20]</option>
          <option value="17">75% – 90% — [17]</option>
          <option value="13" selected>50% – 75% — [13]</option>
          <option value="8">25% – 50% — [8]</option>
          <option value="3">&lt; 25% — [3]</option>
        </select>
      </div>

      <div>
        <label>A3. Spacing of Discontinuities</label>
        <select id="spacing" onchange="calculateRMR()">
          <option value="20">&gt; 2 m — [20]</option>
          <option value="15">0.6 – 2 m — [15]</option>
          <option value="10" selected>200 – 600 mm — [10]</option>
          <option value="8">60 – 200 mm — [8]</option>
          <option value="5">&lt; 60 mm — [5]</option>
        </select>
      </div>

      <div>
        <label>A5. Groundwater Conditions (per 10 m tunnel length)</label>
        <select id="groundwater" onchange="calculateRMR()">
          <option value="15">Completely dry (0 L/min) — [15]</option>
          <option value="10" selected>Damp (&lt; 10 L/min) — [10]</option>
          <option value="7">Wet (10 – 25 L/min) — [7]</option>
          <option value="4">Dripping (25 – 125 L/min) — [4]</option>
          <option value="0">Flowing (&gt; 125 L/min) — [0]</option>
        </select>
      </div>
    </div>
  </div>

  <!-- A4 Condition of Discontinuities -->
  <div class="card">
    <h2>3. Condition of Discontinuities (A4 Sub-Parameters) <span class="badge" id="condBadge">Condition: 0 / 30</span></h2>
    <div class="grid-3">
      <div>
        <label>Persistence (Length)</label>
        <select id="persistence" onchange="calculateRMR()">
          <option value="6">&lt; 1 m — [6]</option>
          <option value="4" selected>1 – 3 m — [4]</option>
          <option value="2">3 – 10 m — [2]</option>
          <option value="1">10 – 20 m — [1]</option>
          <option value="0">&gt; 20 m — [0]</option>
        </select>
      </div>

      <div>
        <label>Aperture (Separation)</label>
        <select id="aperture" onchange="calculateRMR()">
          <option value="6">None (Tight) — [6]</option>
          <option value="5">&lt; 0.1 mm — [5]</option>
          <option value="4" selected>0.1 – 1.0 mm — [4]</option>
          <option value="1">1 – 5 mm — [1]</option>
          <option value="0">&gt; 5 mm — [0]</option>
        </select>
      </div>

      <div>
        <label>Roughness</label>
        <select id="roughness" onchange="calculateRMR()">
          <option value="6">Very rough — [6]</option>
          <option value="5" selected>Rough — [5]</option>
          <option value="3">Slightly rough — [3]</option>
          <option value="1">Smooth — [1]</option>
          <option value="0">Slickensided — [0]</option>
        </select>
      </div>

      <div>
        <label>Infilling (Gouge)</label>
        <select id="infilling" onchange="calculateRMR()">
          <option value="6">None — [6]</option>
          <option value="4" selected>Hard filling &lt; 5 mm — [4]</option>
          <option value="2">Hard filling &gt; 5 mm — [2]</option>
          <option value="2">Soft filling &lt; 5 mm — [2]</option>
          <option value="0">Soft filling &gt; 5 mm — [0]</option>
        </select>
      </div>

      <div>
        <label>Weathering</label>
        <select id="weathering" onchange="calculateRMR()">
          <option value="6">Unweathered — [6]</option>
          <option value="5" selected>Slightly weathered — [5]</option>
          <option value="3">Moderately weathered — [3]</option>
          <option value="1">Highly weathered — [1]</option>
          <option value="0">Decomposed — [0]</option>
        </select>
      </div>
    </div>
  </div>

  <!-- A6 Orientation Adjustment -->
  <div class="card">
    <h2>4. Discontinuity Orientation Adjustment (Tunnels) <span class="badge" id="orientBadge">Adjustment: -5</span></h2>
    <div class="grid-2">
      <div>
        <label>Strike &amp; Dip Orientation Relative to Tunnel Drive</label>
        <select id="orientation" onchange="calculateRMR()">
          <option value="0">Very Favourable (Strike ⟂ to axis, drive with dip 45°–90°) — [0]</option>
          <option value="-2">Favourable (Strike ⟂ to axis, drive with dip 20°–45°) — [-2]</option>
          <option value="-5" selected>Fair (Strike ⟂ against dip 45°–90°, or Strike ∥ dip 20°–45°) — [-5]</option>
          <option value="-10">Unfavourable (Strike ⟂ against dip &lt; 20°, or Dip 0°–20° any strike) — [-10]</option>
          <option value="-12">Very Unfavourable (Strike ∥ to tunnel axis, dip 45°–90°) — [-12]</option>
        </select>
      </div>
      <div>
        <label>Joint Set Remarks / Face Observations</label>
        <input type="text" id="remarks" placeholder="e.g., J1: 210°/65°, J2: 115°/40°, overbreak at crown" />
      </div>
    </div>
  </div>

  <!-- Live Output Dashboard -->
  <div class="summary-box">
    <div class="stat">
      <div class="k">Basic RMR</div>
      <div class="v" id="outBasic">57</div>
      <div class="sub">Sum of A1–A5</div>
    </div>
    <div class="stat">
      <div class="k">Final Adjusted RMR</div>
      <div class="v" id="outFinal">52</div>
      <div class="sub">Basic RMR + Orientation</div>
    </div>
    <div class="stat">
      <div class="k">Rock Mass Class</div>
      <div class="v" id="outClass">Class III</div>
      <div class="sub" id="outDesc">Fair Rock (41–60)</div>
    </div>
    <div class="stat">
      <div class="k">Geotechnical Est.</div>
      <div class="v" id="outParams">c: 200–300 kPa</div>
      <div class="sub" id="outFriction">φ: 25°–35° | Stand-up: ~1 wk (5m)</div>
    </div>
  </div>

  <!-- Action Buttons -->
  <div class="actions no-print">
    <button class="btn-primary" onclick="saveRecord()">+ Save Face Log to Device</button>
    <button class="btn-secondary" onclick="exportCSV()">Export All Logs (CSV / Excel)</button>
    <button class="btn-outline" onclick="window.print()">Print / Save PDF Face Log</button>
  </div>

  <!-- Saved Logs Table -->
  <div class="card no-print">
    <h2>
      <span>Saved Face Logs (Stored Offline on Device)</span>
      <button class="btn-danger" style="padding:4px 10px; font-size:0.78rem;" onclick="clearRecords()">Clear All</button>
    </h2>
    <div class="table-wrap">
      <table id="logTable">
        <thead>
          <tr>
            <th>Date</th>
            <th>Tunnel</th>
            <th>Chainage</th>
            <th>Rock Type</th>
            <th>Basic</th>
            <th>Adj.</th>
            <th>Final RMR</th>
            <th>Class</th>
            <th>Remarks</th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>
    </div>
  </div>
</div>

<script>
  document.getElementById("logDate").valueAsDate = new Date();

  function getVal(id) {
    return parseInt(document.getElementById(id).value, 10) || 0;
  }

  function classifyRMR(rmr) {
    if (rmr >= 81) return { cls: "Class I", desc: "Very Good Rock (81–100)", c: "> 400 kPa", phi: "> 45°", stand: "20 yrs for 15 m span" };
    if (rmr >= 61) return { cls: "Class II", desc: "Good Rock (61–80)", c: "300–400 kPa", phi: "35°–45°", stand: "1 yr for 10 m span" };
    if (rmr >= 41) return { cls: "Class III", desc: "Fair Rock (41–60)", c: "200–300 kPa", phi: "25°–35°", stand: "1 wk for 5 m span" };
    if (rmr >= 21) return { cls: "Class IV", desc: "Poor Rock (21–40)", c: "100–200 kPa", phi: "15°–25°", stand: "10 hrs for 2.5 m span" };
    return { cls: "Class V", desc: "Very Poor Rock (< 21)", c: "< 100 kPa", phi: "< 15°", stand: "30 min for 1 m span" };
  }

  function calculateRMR() {
    const ucs = getVal("ucs");
    const rqd = getVal("rqd");
    const spacing = getVal("spacing");
    const gw = getVal("groundwater");

    const cond = getVal("persistence") + getVal("aperture") + getVal("roughness") + getVal("infilling") + getVal("weathering");
    const basic = ucs + rqd + spacing + cond + gw;
    const orient = getVal("orientation");
    const finalRMR = Math.max(0, basic + orient);

    const info = classifyRMR(finalRMR);

    document.getElementById("condBadge").textContent = `Condition: ${cond} / 30`;
    document.getElementById("basicBadge").textContent = `Basic RMR: ${basic}`;
    document.getElementById("orientBadge").textContent = `Adjustment: ${orient}`;

    document.getElementById("outBasic").textContent = basic;
    document.getElementById("outFinal").textContent = finalRMR;
    document.getElementById("outClass").textContent = info.cls;
    document.getElementById("outDesc").textContent = info.desc;
    document.getElementById("outParams").textContent = `c: ${info.c}`;
    document.getElementById("outFriction").textContent = `φ: ${info.phi} | ${info.stand}`;

    return { ucs, rqd, spacing, cond, gw, basic, orient, finalRMR, cls: info.cls };
  }

  function saveRecord() {
    const res = calculateRMR();
    const record = {
      project: document.getElementById("project").value || "-",
      tunnel: document.getElementById("tunnelId").value || "-",
      chainage: document.getElementById("chainage").value || "-",
      date: document.getElementById("logDate").value || "-",
      rock: document.getElementById("rockType").value || "-",
      engineer: document.getElementById("engineer").value || "-",
      ...res,
      remarks: document.getElementById("remarks").value || ""
    };

    const logs = JSON.parse(localStorage.getItem("rmr_face_logs") || "[]");
    logs.unshift(record);
    localStorage.setItem("rmr_face_logs", JSON.stringify(logs));
    renderTable();
  }

  function renderTable() {
    const logs = JSON.parse(localStorage.getItem("rmr_face_logs") || "[]");
    const tbody = document.querySelector("#logTable tbody");
    tbody.innerHTML = logs.map(r => `
      <tr>
        <td>${r.date}</td>
        <td>${r.tunnel}</td>
        <td><strong>${r.chainage}</strong></td>
        <td>${r.rock}</td>
        <td>${r.basic}</td>
        <td>${r.orient}</td>
        <td><strong>${r.finalRMR}</strong></td>
        <td>${r.cls}</td>
        <td>${r.remarks}</td>
      </tr>
    `).join("");
  }

  function exportCSV() {
    const logs = JSON.parse(localStorage.getItem("rmr_face_logs") || "[]");
    if (!logs.length) {
      alert("No saved face logs yet. Click 'Save Face Log to Device' first.");
      return;
    }
    const headers = ["Date","Project","Tunnel","Chainage","RockType","UCS","RQD","Spacing","Condition","Groundwater","BasicRMR","OrientationAdj","FinalRMR","RockClass","Engineer","Remarks"];
    const rows = logs.map(r => [
      r.date, r.project, r.tunnel, r.chainage, r.rock, r.ucs, r.rqd, r.spacing, r.cond, r.gw, r.basic, r.orient, r.finalRMR, r.cls, r.engineer, r.remarks
    ].map(v => `"${String(v).replace(/"/g, '""')}"`).join(","));

    const csv = [headers.join(","), ...rows].join("\n");
    const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
    const url = URL.createObjectURL(blob);
    const a = document.createElement("a");
    a.href = url;
    a.download = `Tunnel_RMR_Logs_${new Date().toISOString().slice(0,10)}.csv`;
    a.click();
  }

  function clearRecords() {
    if (confirm("Delete all saved RMR face logs from this device?")) {
      localStorage.removeItem("rmr_face_logs");
      renderTable();
    }
  }

  calculateRMR();
  renderTable();
</script>
</body>
</html>
