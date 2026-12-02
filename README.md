<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>AI Tunnel Face RMR Calculator</title>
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

    /* API & Camera Section styling */
    .setup-box {
      background: #fff7ed;
      border: 1px dashed var(--warn);
      padding: 12px;
      border-radius: 8px;
      margin-bottom: 16px;
    }

    .preview-container {
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      background: #f1f5f9;
      border: 2px dashed var(--border);
      border-radius: 10px;
      padding: 18px;
      margin-bottom: 16px;
      text-align: center;
    }
    #imagePreview {
      max-width: 100%;
      max-height: 280px;
      border-radius: 6px;
      display: none;
      box-shadow: 0 4px 6px -1px rgba(0,0,0,0.1);
    }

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
    .stat .v { font-size: 1.25rem; font-weight: 800
