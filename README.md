<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Tunnel Face RMR AI Calculator (Bieniawski 1989 / IS 13365)</title>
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
    .container { max-width: 940px; margin: 0 auto; }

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
      transition: border-color 0.2s, background 0.2s;
    }
    .upload-zone.dragover {
      border-color: var(--primary);
      background: var(--primary-light);
    }

    .picker-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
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
      font-size: 0.84rem;
      color: var(--text);
    }

    #imagePreview {
      max-width: 100%;
      max-height: 290px;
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
    .stat .v { font
