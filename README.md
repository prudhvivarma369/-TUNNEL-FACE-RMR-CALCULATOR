<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tunnel Face RMR AI Calculator (Bieniawski 1989)</title>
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
    body { margin: 0; background: var(--bg); color: var(--text); padding: 14px; }
    .container { max-width: 920px; margin: 0 auto; }

    header {
      background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 100%);
      color: #fff;
      padding: 18px 20px;
      border-radius: 10px;
      margin-bottom: 14px;
      border-bottom: 4px solid #ea580c;
    }
    header h1 { margin: 0 0 4px 0; font-size: 1.3rem; letter-spacing: 0.3px; }
    header p { margin: 0; font-size: 0.85rem; opacity: 0.9; }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px;
      margin-bottom: 14px;
      box-shadow: 0 1px 3px rgba(0,0,0,0.05);
    }
    .card h2 {
      margin: 0 0 12px 0;
      font-size: 1.02rem;
      color: var(--primary);
      border-bottom: 1px solid var(--border);
      padding-bottom: 6px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 6px;
    }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 12px; }

    label { display: block; font-size: 0.8rem; font-weight: 600; color: var(--muted); margin-bottom: 4px; }
    input, select {
      width: 100%;
      padding: 9px 10px;
      border: 1px solid var(--border);
      border-radius: 6px;
      font-size: 0.92rem;
      background: #fff;
      color: var(--text);
    }
    input:focus, select:focus { outline: 2px solid #93c5fd; border-color: var(--primary); }

    .setup-box {
      background: #fff7ed;
      border: 1px solid #fdba74;
      padding: 12px 14px;
      border-radius: 8px;
      margin-bottom: 14px;
    }
    .key-row { display: flex; gap: 8px; align-items: center; }

    .preview-container {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      background: #f1f5f9;
      border: 2px dashed #94a3b8;
      border-radius: 10px;
      padding: 16px;
      text-align: center;
    }
    #imagePreview {
      max-width: 100%;
      max-height: 280px;
      border-radius: 8px;
      display: none;
      box-shadow: 0 4px 8px rgba(0,0,0,0.12);
    }

    .badge {
      background: var(--primary-light);
      color: var(--primary);
      padding: 3px 10px;
      border-radius: 999px;
      font-size: 0.8rem;
      font-weight: 700;
    }

    .summary-box {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
      gap: 10px;
      background: var(--primary-light);
      border: 1px solid #bfdbfe;
      border-radius: 10px;
      padding: 14px;
      margin-bottom: 14px;
    }
    .stat { background: #fff; padding: 10px 12px; border-radius: 8px; border: 1px solid #dbeafe; }
    .stat .k { font-size: 0.72rem; color: var(--muted); font-weight: 700; text-transform: uppercase; }
    .stat .v { font-size: 1.25rem; font-weight: 800; color: var(--primary); margin-top: 2px; }
    .stat .sub { font-size: 0.76rem; color: var(--muted); margin-top: 2px; }

    .status-banner {
      border-radius: 8px;
      padding: 11px 14px;
      margin-top: 12px;
      font-size: 0.86rem;
      display: none;
      line-height: 1.4;
    }
    .status-info { background: #eff6ff; border: 1px solid #bfdbfe; color: #1e40af; }
    .status-ok { background: #f0fdf4; border: 1px solid #bbf7d0; color: #166534; }
    .status-err { background: #fef2f2; border: 1px solid #fecaca; color: #991b1b; }

    .actions { display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 16px; }
    button {
      border: none;
      border-radius: 7px;
      padding: 10px 16px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
    }
    button:disabled { opacity: 0.55; cursor: not-allowed; }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-secondary { background: #0f766e; color: #fff; }
    .btn-ai { background: #ea580c; color: #fff; }
    .btn-outline { background: #fff; color: var(--text); border: 1px solid var(--border); }
    .btn-danger { background: #fee2e2; color: var(--danger); }

    table { width: 100%; border-collapse: collapse; font-size: 0.82rem; }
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
    <h1>Tunnel Face RMR AI Calculator</h1>
    <p>Bieniawski (1989) / IS 13365 (Part 1) Automated Face Mapping &amp; Classification</p>
  </header>

  <!-- API Key Setup -->
  <div class="setup-box no-print">
    <label for="apiKey">Gemini API Key (Saved locally on your device for AI photo analysis)</label>
    <div class="key-row">
      <input type="password" id="apiKey" placeholder="Paste Gemini API Key (AIzaSy...)" oninput="saveApiKey()" />
      <button type="button" class="btn-outline" style="white-space:nowrap; padding:9px 12px;" onclick="toggleKeyVisibility()">Show</button>
    </div>
  </div>

  <!-- Camera / Photo AI Scanner -->
  <div class="card no-print">
    <h2>1. Capture / Upload Tunnel Face Photo</h2>
    <div class="preview-container">
      <div id="uploadPrompt" style="color:var(--muted); font-size:0.9rem;">
        Take a clear photo of the excavated tunnel face or upload an existing site photo
      </div>
      <img id="imagePreview" alt="Tunnel Face Preview" />
      <div style="display:flex; flex-wrap:wrap; justify-content:center; gap:10px;">
        <input type="file" id="imageInput" accept="image/*" capture="environment" style="display:none;" onchange="handleImageUpload(event)" />
        <button type="button" class="btn-outline" onclick="document.getElementById('imageInput').click()">Take Photo / Choose Image</button>
        <button type="button" class="btn-ai" id="analyzeBtn" onclick="analyzeTunnelFace()" disabled>Analyze Face &amp; Compute RMR</button>
      </div>
    </div>
    <div id="aiFeedback" class="status-banner"></div>
  </div>

  <!-- Project & Face Metadata -->
  <div class="card">
    <h2>2. Project &amp; Chainage Details</h2>
    <div class="grid-3">
      <div>
        <label>Project / Section</label>
        <input type="text" id="project" placeholder="e.g., KK Doubling (SLPM–BGHU)" />
      </div>
      <div>
        <label>Tunnel No. / Heading</label>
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
        <input type="text" id="rockType" placeholder="e.g., Khondalite / Charnockite" />
      </div>
      <div>
        <label>Engineer / Geologist</label>
        <input type="text" id="engineer" placeholder="Name &amp; Designation" />
      </div>
    </div>
  </div>

  <!-- Basic RMR Parameters -->
  <div class="card">
    <h2>3. Basic RMR Parameters <span class="badge" id="basicBadge">Basic RMR: 57</span></h2>
    <div class="grid-2">
      <div>
        <label>A1. UCS / Point Load Strength (Verify manually)</label>
        <select id="ucs" onchange="calculateRMR()">
          <option value="15">&gt; 250 MPa (Is50 &gt; 10 MPa) — [15]</option>
          <option value="12">100 – 250 MPa (Is50 4 – 10 MPa) — [12]</option>
          <option value="7" selected>50 – 100 MPa (Is50 2 – 4 MPa) — [7]</option>
          <option value="4">25 – 50 MPa (Is50 1 – 2 MPa) — [4]</option>
          <option value="2">5 – 25 MPa (Low strength) — [2]</option>
          <option value="1">1 – 5 MPa (Very low strength) — [1]</option>
          <option value="0">&lt; 1 MPa (Extremely weak) — [0]</option>
        </select>
      </div>

      <div>
        <label>A2. Drill Core Quality / Volumetric RQD (%)</label>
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
        <label>A5. Groundwater Conditions (per 10 m length)</label>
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
    <h2>4. Condition of Discontinuities (A4) <span class="badge" id="condBadge">Condition: 22 / 30</span></h2>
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
          <option value="2">Hard filling &gt; 5 mm / Soft &lt; 5 mm — [2]</option>
          <option value="0">Soft filling &gt; 5 mm — [0]</option>
        </select>
      </div>

      <div>
        <label>Weathering</label>
        <select id="weathering" onchange="calculateRMR()">
          <option value="6">Unweathered — [6]</option>
          <option value="5"
