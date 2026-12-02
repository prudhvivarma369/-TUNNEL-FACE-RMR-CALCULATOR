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

    /* Native accessible file inputs styled as buttons for APK/WebView compatibility */
    .file-input-hidden {
      position: absolute;
      width: 1px;
      height: 1px;
      padding: 0;
      margin: -1px;
      overflow: hidden;
      clip: rect(0, 0, 0, 0);
      border: 0;
    }
    .btn-label {
      display: inline-block;
      border-radius: 7px;
      padding: 10px 16px;
      font-size: 0.9rem;
      font-weight: 600;
      cursor: pointer;
      background: #fff;
      color: var(--text);
      border: 1px solid var(--border);
      user-select: none;
    }
    .btn-label:active { background: #e2e8f0; }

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
    <label class="field-label" for="apiKey">Gemini API Key (Saved locally on your device for AI photo analysis)</label>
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
        Select a photo from your gallery/files or capture directly with your camera
      </div>
      <img id="imagePreview" alt="Tunnel Face Preview" />
      <div id="fileInfo" style="font-size:0.78rem; color:var(--muted); display:none;"></div>

      <div style="display:flex; flex-wrap:wrap; justify-content:center; gap:10px; position:relative;">
        <!-- Option A: Direct Camera Capture -->
        <input type="file" id="cameraInput" class="file-input-hidden" accept="image/*" capture="environment" onchange="handleImageUpload(event)" />
        <label for="cameraInput" class="btn-label">Take Camera Photo</label>

        <!-- Option B: Gallery / File Picker (no capture attribute so gallery always opens) -->
        <input type="file" id="galleryInput" class="file-input-hidden" accept="image/jpeg,image/png,image/webp,image/*" onchange="handleImageUpload(event)" />
        <label for="galleryInput" class="btn-label">Upload from Gallery / Files</label>

        <!-- Run AI Analysis -->
        <button type="button" class="btn-ai" id="analyzeBtn" onclick="analyzeTunnelFace()" disabled>Analyze Face &amp; Compute RMR</button>
      </div>
    </div>
    <div id="aiFeedback" class="status-banner"></div>
  </div>

  <!-- Project & Face Metadata -->
  <div class="card">
    <h2>2. Project &amp; Chainage Details</h2>
    <div class="grid-
