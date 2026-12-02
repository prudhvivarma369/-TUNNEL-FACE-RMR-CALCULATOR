<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tunnel Face RMR AI &amp; Calculation Sheet (Bieniawski 1989)</title>
  <style>
    :root {
      --primary: #1e3a8a;
      --primary-light: #eff6ff;
      --accent: #ea580c;
      --border: #cbd5e1;
      --bg: #f8fafc;
      --card: #ffffff;
      --text: #0f172a;
      --muted: #475569;
      --success: #15803d;
      --danger: #b91c1c;
    }

    * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); padding: 14px; }
    .container { max-width: 960px; margin: 0 auto; }

    header {
      background: linear-gradient(135deg, #0f172a 0%, #1e3a8a 100%);
      color: #fff;
      padding: 18px 20px;
      border-radius: 10px;
      margin-bottom: 14px;
      border-bottom: 4px solid var(--accent);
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

    label.field-label { display: block; font-size: 0.8rem; font-weight: 600; color: var(--muted); margin-bottom: 4px; }
    input[type="text"], input[type="password"], input[type="date"], select {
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

    .upload-zone {
      background: #f1f5f9;
      border: 2px dashed #94a3b8;
      border-radius: 10px;
      padding: 16px;
      text-align: center;
    }
    .picker-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 10px;
      margin: 12px 0;
      text-align: left;
    }
    .picker-box {
      background: #fff;
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 10px;
    }
    .picker-box span {
      display: block;
      font-size: 0.78rem;
      font-weight: 700;
      color: var(--primary);
      margin-bottom: 6px;
    }
    input[type="file"] {
      width: 100%;
      font-size: 0.85rem;
      color: var(--text);
    }

    #imagePreview {
      max-width: 100%;
      max-height: 280px;
      border-radius: 8px;
      display: none;
      margin: 10px auto;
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

    .support-box {
      background: #f8fafc;
      border-left: 4px solid var(--accent);
      border-top: 1px solid var(--border);
      border-right: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
      border-radius: 8px;
      padding: 12px 14px;
      margin-bottom: 14px;
      font-size: 0.86rem;
    }
    .support-box strong { color: var(--primary); }

    .status-banner {
      border-radius: 8px;
      padding: 11px 14px;
      margin-top: 12px;
      font-size: 0.86rem;
      display: none;
      line-height: 1.4;
      text-align: left;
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
    button:disabled { opacity: 0.5; cursor: not-allowed; }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-secondary { background: #0f766e; color: #fff; }
    .btn-ai { background: var(--accent); color: #fff; font-size: 0.95rem; }
    .btn-outline { background: #fff; color: var(--text); border: 1px solid var(--border); }
    .btn-danger { background: #fee2e2; color: var(--danger); }

    table { width: 100%; border-collapse: collapse; font-size: 0.84rem; }
    th, td { border: 1px solid var(--border); padding: 8px 10px; text-align: left; }
    th { background: #f1f5f9; color: var(--primary); }
    .score-cell { font-weight: 700; text-align: center; width: 75px; background: #f8fafc; }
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
    <h1>Tunnel Face RMR AI &amp; Calculation Sheet</h1>
    <p>Bieniawski (1989) / IS 13365 (Part 1) — Photo Auto-Mapping + Live Calculation Sheet</p>
  </header>

  <!-- Step 1: Gemini API Key -->
  <div class="setup-box no-print">
    <label class="field-label" for="apiKey">Gemini API Key (Optional — only needed for AI Photo Auto-Fill; manual sheet below always works offline)</label>
    <div class="key-row">
      <input type="password" id="apiKey" placeholder="Paste Gemini API Key (AIzaSy...)" oninput="saveApiKey()" />
      <button type="button" class="btn-outline" style="white-space:nowrap; padding:9px 12px;" onclick="toggleKeyVisibility()">Show</button>
    </div>
  </div>

  <!-- Step 2: Photo Upload & AI Scan -->
  <div class="card no-print">
    <h2>1. Upload / Capture Tunnel Face Photo (Auto-Fills Sheet Below)</h2>
    <div class="upload-zone">
      <div style="font-size:0.88rem; color:var(--muted);">
        Select a photo from your device or camera to auto-populate the RMR Calculation Sheet below
      </div>

      <div class="picker-grid">
        <div class="picker-box">
          <span>Option A: Camera Capture (Mobile)</span>
          <input type="file" id="cameraInput" accept="image/*" capture="environment" onchange="handleImageUpload(event)" />
        </div>
        <div class="picker-box">
          <span>Option B: Choose File / Gallery (Web &amp; Mobile)</span>
          <input type="file" id="galleryInput" accept="image/*" onchange="handleImageUpload(event)" />
        </div>
      </div>

      <img id="imagePreview" alt="Tunnel Face Preview" />
      <div id="fileInfo" style="font-size:0.8rem; color:var(--muted); margin-bottom:10px; display:none;"></div>

      <div style="display:flex; flex-wrap:wrap; justify-content:center; gap:10px;">
        <button type="button" class="btn-ai" id="analyzeBtn" onclick="analyzeTunnelFace()" disabled>
          Analyze Photo &amp; Auto-Fill Sheet
        </button>
        <button type="button" class="btn-outline" id="clearPhotoBtn" onclick="clearPhoto()" style="display:none;">
          Remove Photo
        </button>
      </div>
    </div>
    <div id="aiFeedback" class="status-banner"></div>
  </div>

  <!-- Step 3: Project & Chainage Metadata -->
  <div class="card">
    <h2>2. Project &amp; Face Metadata</h2>
    <div class="grid-3">
      <div>
        <label class="field-label">Project / Section</label>
        <input type="text" id="project" value="Kottavalasa–Koraput Doubling (SLPM–BGHU)" />
      </div>
      <div>
        <label class="field-label">Tunnel No. / Heading</label>
        <input type="text" id="tunnelId" placeholder="e.g., T-13 / P1 Heading" />
      </div>
      <div>
        <label class="field-label">Chainage (Km / m)</label>
        <input type="text" id="chainage" placeholder="e.g., 5+949.066" />
      </div>
      <div>
        <label class="field-label">Date</label>
        <input type="date" id="logDate" />
      </div>
      <div>
        <label class="field-label">Lithology / Rock Type</label>
        <input type="text" id="rockType" placeholder="e.g., Khondalite / Charnockite" />
      </div>
      <div>
        <label class="field-label">Engineer / Geologist</label>
        <input type="text" id="engineer" placeholder="Name &amp; Designation" />
      </div>
    </div>
  </div>

  <!-- Step 4: Full RMR Calculation Sheet -->
  <div class="card">
    <h2>3. RMR Calculation Sheet (Bieniawski 1989) <span class="badge" id="basicBadge">Basic RMR: 57</span></h2>
    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th style="width:26%;">Parameter</th>
            <th>Field Observation / Input Selection</th>
            <th style="width:85px; text-align:center;">Rating</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><strong>A1. Strength of Intact Rock</strong><br><span style="font-size:0.76rem; color:var(--muted);">UCS or Point Load Is(
