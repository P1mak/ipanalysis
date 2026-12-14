<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>DC Endpoint &amp; IP Lookup — MAIN DC, MP MINI DC &amp; CG MINI DC</title>
  <style>
    /* ==========================================================================
       1. DESIGN TOKENS & THEME VARIABLES (SELF-CONTAINED, ZERO EXTERNAL CDNs)
       ========================================================================== */
    :root {
      --bg-canvas: #090e1a;
      --bg-surface: #111827;
      --bg-surface-alt: #162033;
      --bg-input: #0b1220;
      --bg-hover: #1e293b;
      --border-subtle: #1f2d44;
      --border-strong: #334155;
      --text-primary: #f1f5f9;
      --text-secondary: #94a3b8;
      --text-muted: #64748b;

      --accent-sky: #38bdf8;
      --accent-sky-bg: rgba(56, 189, 248, 0.14);
      --accent-sky-border: rgba(56, 189, 248, 0.35);

      --accent-emerald: #34d399;
      --accent-emerald-bg: rgba(52, 211, 153, 0.14);
      --accent-emerald-border: rgba(52, 211, 153, 0.35);

      --accent-amber: #fbbf24;
      --accent-amber-bg: rgba(251, 191, 36, 0.14);
      --accent-amber-border: rgba(251, 191, 36, 0.35);

      --accent-pink: #f472b6;
      --accent-pink-bg: rgba(244, 114, 182, 0.14);
      --accent-pink-border: rgba(244, 114, 182, 0.35);

      --accent-rose: #fb7185;
      --accent-rose-bg: rgba(251, 113, 133, 0.14);
      --accent-rose-border: rgba(251, 113, 133, 0.35);

      --shadow-card: 0 10px 28px -8px rgba(0, 0, 0, 0.45);
      --radius-sm: 6px;
      --radius-md: 10px;
      --radius-lg: 14px;
      --font-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, Helvetica, Arial, sans-serif;
      --font-mono: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", monospace;
    }

    html.light {
      --bg-canvas: #f1f5f9;
      --bg-surface: #ffffff;
      --bg-surface-alt: #f8fafc;
      --bg-input: #f8fafc;
      --bg-hover: #f1f5f9;
      --border-subtle: #e2e8f0;
      --border-strong: #cbd5e1;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --text-muted: #64748b;

      --accent-sky: #0284c7;
      --accent-sky-bg: rgba(2, 132, 199, 0.1);
      --accent-sky-border: rgba(2, 132, 199, 0.3);

      --accent-emerald: #059669;
      --accent-emerald-bg: rgba(5, 150, 105, 0.1);
      --accent-emerald-border: rgba(5, 150, 105, 0.3);

      --accent-amber: #d97706;
      --accent-amber-bg: rgba(217, 119, 6, 0.1);
      --accent-amber-border: rgba(217, 119, 6, 0.3);

      --accent-pink: #db2777;
      --accent-pink-bg: rgba(219, 39, 119, 0.1);
      --accent-pink-border: rgba(219, 39, 119, 0.3);

      --accent-rose: #e11d48;
      --accent-rose-bg: rgba(225, 29, 72, 0.1);
      --accent-rose-border: rgba(225, 29, 72, 0.3);

      --shadow-card: 0 6px 20px -6px rgba(15, 23, 42, 0.08);
    }

    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: var(--font-sans);
      background-color: var(--bg-canvas);
      color: var(--text-primary);
      line-height: 1.5;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      -webkit-font-smoothing: antialiased;
    }

    .mono {
      font-family: var(--font-mono);
    }

    .hidden {
      display: none !important;
    }

    .container {
      width: 100%;
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 1rem;
    }

    /* ==========================================================================
       2. HEADER & KPI STATS BAR
       ========================================================================== */
    .app-header {
      background-color: var(--bg-surface);
      border-bottom: 1px solid var(--border-subtle);
      padding: 1rem 0;
      position: sticky;
      top: 0;
      z-index: 30;
      backdrop-filter: blur(8px);
    }

    .header-top {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      margin-bottom: 0.85rem;
    }

    .brand-group {
      display: flex;
      align-items: center;
      gap: 0.75rem;
    }

    .brand-icon {
      width: 40px;
      height: 40px;
      border-radius: var(--radius-md);
      background: linear-gradient(135deg, #0284c7, #10b981);
      display: flex;
      align-items: center;
      justify-content: center;
      color: #ffffff;
      flex-shrink: 0;
      box-shadow: 0 4px 12px rgba(2, 132, 199, 0.35);
    }

    .brand-title {
      font-size: 1.2rem;
      font-weight: 700;
      letter-spacing: -0.015em;
      color: var(--text-primary);
    }

    .brand-subtitle {
      font-size: 0.8rem;
      color: var(--text-secondary);
    }

    .header-actions {
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.4rem;
      padding: 0.5rem 0.85rem;
      font-size: 0.82rem;
      font-weight: 600;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border-strong);
      background-color: var(--bg-surface-alt);
      color: var(--text-primary);
      cursor: pointer;
      transition: all 0.15s ease;
      min-height: 36px;
    }

    .btn:hover {
      background-color: var(--bg-hover);
      border-color: var(--accent-sky);
    }

    .btn-primary {
      background: linear-gradient(135deg, #0284c7, #0ea5e9);
      border-color: #0284c7;
      color: #ffffff;
    }

    .btn-primary:hover {
      filter: brightness(1.08);
      border-color: #38bdf8;
    }

    .btn-emerald {
      background: linear-gradient(135deg, #059669, #10b981);
      border-color: #059669;
      color: #ffffff;
    }

    .btn-emerald:hover {
      filter: brightness(1.08);
    }

    .btn-danger-ghost {
      background: transparent;
      border-color: var(--accent-rose-border);
      color: var(--accent-rose);
      padding: 0.25rem 0.5rem;
      min-height: 28px;
      font-size: 0.75rem;
    }

    .btn-danger-ghost:hover {
      background: var(--accent-rose-bg);
    }

    .stats-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 0.5rem;
      align-items: center;
    }

    .stat-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      padding: 0.3rem 0.65rem;
      border-radius: 999px;
      font-size: 0.76rem;
      font-weight: 600;
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
    }

    .stat-pill .stat-val {
      color: var(--text-primary);
      font-family: var(--font-mono);
      font-weight: 700;
    }

    .stat-pill.sky { border-color: var(--accent-sky-border); background: var(--accent-sky-bg); }
    .stat-pill.emerald { border-color: var(--accent-emerald-border); background: var(--accent-emerald-bg); }
    .stat-pill.amber { border-color: var(--accent-amber-border); background: var(--accent-amber-bg); }
    .stat-pill.pink { border-color: var(--accent-pink-border); background: var(--accent-pink-bg); }

    .dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      display: inline-block;
    }
    .dot-sky { background-color: var(--accent-sky); }
    .dot-emerald { background-color: var(--accent-emerald); }
    .dot-amber { background-color: var(--accent-amber); }
    .dot-pink { background-color: var(--accent-pink); }

    /* ==========================================================================
       3. MAIN WORKSPACE & CARDS
       ========================================================================== */
    .main-content {
      flex: 1;
      padding: 1.25rem 0 2.5rem;
      display: flex;
      flex-direction: column;
      gap: 1rem;
    }

    .card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-lg);
      padding: 1.1rem;
      box-shadow: var(--shadow-card);
    }

    /* Search Panel */
    .search-header-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.75rem;
      margin-bottom: 0.75rem;
    }

    .direction-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      font-size: 0.78rem;
      font-weight: 600;
      padding: 0.25rem 0.65rem;
      border-radius: 999px;
      background-color: var(--accent-sky-bg);
      border: 1px solid var(--accent-sky-border);
      color: var(--accent-sky);
    }

    .segmented-group {
      display: inline-flex;
      flex-wrap: wrap;
      background-color: var(--bg-input);
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
      padding: 3px;
      gap: 2px;
    }

    .seg-btn {
      border: none;
      background: transparent;
      color: var(--text-secondary);
      font-size: 0.78rem;
      font-weight: 600;
      padding: 0.38rem 0.7rem;
      border-radius: var(--radius-sm);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .seg-btn:hover {
      color: var(--text-primary);
    }

    .seg-btn.active {
      background-color: var(--bg-surface);
      color: var(--accent-sky);
      box-shadow: 0 1px 4px rgba(0, 0, 0, 0.2);
    }

    .search-input-wrap {
      position: relative;
      display: flex;
      align-items: center;
      margin-bottom: 0.75rem;
    }

    .search-icon {
      position: absolute;
      left: 0.9rem;
      color: var(--text-muted);
      pointer-events: none;
      display: flex;
    }

    .search-input {
      width: 100%;
      padding: 0.8rem 5.5rem 0.8rem 2.65rem;
      font-size: 0.98rem;
      font-family: var(--font-mono);
      background-color: var(--bg-input);
      border: 1.5px solid var(--border-strong);
      border-radius: var(--radius-md);
      color: var(--text-primary);
      outline: none;
      transition: border-color 0.15s ease, box-shadow 0.15s ease;
    }

    .search-input:focus {
      border-color: var(--accent-sky);
      box-shadow: 0 0 0 3px var(--accent-sky-bg);
    }

    .search-right-controls {
      position: absolute;
      right: 0.65rem;
      display: flex;
      align-items: center;
      gap: 0.4rem;
    }

    .kbd-hint {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      padding: 0.15rem 0.45rem;
      border-radius: 4px;
      border: 1px solid var(--border-strong);
      background-color: var(--bg-surface);
      color: var(--text-muted);
    }

    .clear-btn {
      border: none;
      background: var(--bg-hover);
      color: var(--text-secondary);
      border-radius: 4px;
      padding: 0.2rem 0.5rem;
      font-size: 0.75rem;
      font-weight: 600;
      cursor: pointer;
    }

    .clear-btn:hover {
      color: var(--text-primary);
    }

    .quick-chips-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.4rem;
    }

    .quick-label {
      font-size: 0.76rem;
      font-weight: 600;
      color: var(--text-muted);
      margin-right: 0.2rem;
    }

    .chip-btn {
      font-family: var(--font-mono);
      font-size: 0.75rem;
      padding: 0.26rem 0.6rem;
      border-radius: 999px;
      border: 1px solid var(--border-strong);
      background-color: var(--bg-surface-alt);
      color: var(--text-secondary);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .chip-btn:hover {
      border-color: var(--accent-sky);
      color: var(--accent-sky);
      background-color: var(--accent-sky-bg);
    }

    /* ==========================================================================
       4. COLLAPSIBLE ADD NEW IP / ENDPOINT SECTION
       ========================================================================== */
    .add-section-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      cursor: pointer;
      user-select: none;
    }

    .add-section-title {
      display: flex;
      align-items: center;
      gap: 0.55rem;
      font-size: 0.95rem;
      font-weight: 700;
    }

    .add-form-body {
      margin-top: 1rem;
      padding-top: 1rem;
      border-top: 1px solid var(--border-subtle);
    }

    .add-dual-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.1rem;
      align-items: stretch;
    }

    @media (max-width: 900px) {
      .add-dual-grid {
        grid-template-columns: 1fr;
      }
    }

    .add-subpanel {
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-md);
      padding: 0.95rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .subpanel-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
      margin-bottom: 0.8rem;
      padding-bottom: 0.55rem;
      border-bottom: 1px solid var(--border-subtle);
    }

    .subpanel-title {
      font-size: 0.86rem;
      font-weight: 700;
      color: var(--text-primary);
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
    }

    .form-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
      gap: 0.75rem;
      margin-bottom: 0.8rem;
    }

    .form-field {
      display: flex;
      flex-direction: column;
      gap: 0.32rem;
    }

    .form-field.span-2 {
      grid-column: span 2;
    }

    @media (max-width: 640px) {
      .form-field.span-2 {
        grid-column: span 1;
      }
    }

    .form-label {
      font-size: 0.75rem;
      font-weight: 600;
      color: var(--text-secondary);
    }

    .form-control {
      width: 100%;
      padding: 0.5rem 0.7rem;
      font-size: 0.83rem;
      font-family: var(--font-mono);
      background-color: var(--bg-input);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-sm);
      color: var(--text-primary);
      outline: none;
    }

    .form-control.sans {
      font-family: var(--font-sans);
    }

    .form-control:focus {
      border-color: var(--accent-emerald);
      box-shadow: 0 0 0 2px var(--accent-emerald-bg);
    }

    .form-footer-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.65rem;
      margin-top: auto;
    }

    .form-error {
      font-size: 0.78rem;
      color: var(--accent-rose);
      font-weight: 600;
    }

    .saved-custom-bar {
      margin-top: 0.95rem;
      padding-top: 0.85rem;
      border-top: 1px dashed var(--border-strong);
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.45rem;
    }

    .custom-chip-item {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      padding: 0.25rem 0.55rem;
      border-radius: 999px;
      background-color: var(--accent-pink-bg);
      border: 1px solid var(--accent-pink-border);
      font-size: 0.75rem;
      font-family: var(--font-mono);
      color: var(--text-primary);
    }

    .custom-chip-del {
      border: none;
      background: transparent;
      color: var(--accent-rose);
      font-weight: 700;
      cursor: pointer;
      padding: 0 2px;
      font-size: 0.85rem;
    }

    .custom-chip-del:hover {
      opacity: 0.75;
    }

    /* Bulk Multi-File Upload Styles */
    .dropzone {
      border: 2px dashed var(--border-strong);
      border-radius: var(--radius-md);
      background-color: var(--bg-input);
      padding: 1rem 0.85rem;
      text-align: center;
      cursor: pointer;
      transition: all 0.16s ease;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 0.35rem;
    }

    .dropzone:hover,
    .dropzone.dragover {
      border-color: var(--accent-emerald);
      background-color: var(--accent-emerald-bg);
    }

    .dropzone-title {
      font-size: 0.85rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .dropzone-sub {
      font-size: 0.74rem;
      color: var(--text-secondary);
    }

    .checkbox-label {
      display: inline-flex;
      align-items: center;
      gap: 0.4rem;
      font-size: 0.77rem;
      font-weight: 600;
      color: var(--text-secondary);
      cursor: pointer;
      user-select: none;
    }

    .checkbox-label input[type="checkbox"] {
      width: 14px;
      height: 14px;
      accent-color: var(--accent-emerald);
      cursor: pointer;
    }

    .template-link-btn {
      background: transparent;
      border: none;
      color: var(--accent-sky);
      font-size: 0.74rem;
      font-weight: 600;
      text-decoration: underline;
      cursor: pointer;
      padding: 0.1rem 0.25rem;
    }

    .template-link-btn:hover {
      filter: brightness(1.15);
    }

    .uploaded-files-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.4rem;
      margin-top: 0.65rem;
    }

    .file-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      padding: 0.2rem 0.5rem;
      border-radius: 999px;
      background-color: var(--accent-sky-bg);
      border: 1px solid var(--accent-sky-border);
      font-size: 0.72rem;
      font-family: var(--font-mono);
      color: var(--text-primary);
    }

    .preview-box {
      margin-top: 0.65rem;
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-sm);
      background-color: var(--bg-surface);
      overflow: hidden;
    }

    .preview-header {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.45rem;
      padding: 0.5rem 0.7rem;
      border-bottom: 1px solid var(--border-subtle);
      background-color: var(--bg-input);
    }

    .preview-scroll {
      max-height: 165px;
      overflow-y: auto;
      overflow-x: auto;
    }

    .preview-scroll table th,
    .preview-scroll table td {
      padding: 0.4rem 0.6rem;
      font-size: 0.74rem;
    }

    /* ==========================================================================
       5. FILTERS & VIEW SWITCHER TOOLBAR
       ========================================================================== */
    .toolbar-card {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.85rem;
      padding: 0.85rem 1.1rem;
    }

    .filter-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 0.6rem;
    }

    .select-control {
      padding: 0.42rem 0.7rem;
      font-size: 0.8rem;
      font-weight: 600;
      background-color: var(--bg-input);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-sm);
      color: var(--text-primary);
      cursor: pointer;
    }

    /* ==========================================================================
       6. DATA TABLE & REVERSE IP INDEX CARDS
       ========================================================================== */
    .results-meta-bar {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
      margin-bottom: 0.75rem;
      font-size: 0.82rem;
      color: var(--text-secondary);
    }

    .table-wrapper {
      width: 100%;
      overflow-x: auto;
      border: 1px solid var(--border-subtle);
      border-radius: var(--radius-md);
    }

    table {
      width: 100%;
      border-collapse: collapse;
      text-align: left;
      font-size: 0.84rem;
    }

    thead {
      background-color: var(--bg-surface-alt);
      border-bottom: 1px solid var(--border-strong);
    }

    th {
      padding: 0.75rem 0.9rem;
      font-size: 0.74rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--text-secondary);
      white-space: nowrap;
    }

    td {
      padding: 0.75rem 0.9rem;
      border-bottom: 1px solid var(--border-subtle);
      vertical-align: top;
    }

    tbody tr:last-child td {
      border-bottom: none;
    }

    tbody tr:hover {
      background-color: var(--bg-hover);
    }

    tbody tr.highlight-row {
      background-color: var(--accent-emerald-bg);
    }

    .node-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      font-family: var(--font-mono);
      font-weight: 700;
      font-size: 0.84rem;
      color: var(--text-primary);
      background: var(--bg-surface-alt);
      border: 1px solid var(--border-strong);
      padding: 0.25rem 0.55rem;
      border-radius: var(--radius-sm);
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .node-pill:hover {
      border-color: var(--accent-sky);
      color: var(--accent-sky);
    }

    .range-match-note {
      display: block;
      margin-top: 0.3rem;
      font-size: 0.72rem;
      font-weight: 600;
      color: var(--accent-amber);
    }

    .dc-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      padding: 0.22rem 0.55rem;
      border-radius: 999px;
      font-size: 0.72rem;
      font-weight: 700;
      white-space: nowrap;
    }

    .dc-badge.main {
      background-color: var(--accent-sky-bg);
      border: 1px solid var(--accent-sky-border);
      color: var(--accent-sky);
    }

    .dc-badge.mini {
      background-color: var(--accent-emerald-bg);
      border: 1px solid var(--accent-emerald-border);
      color: var(--accent-emerald);
    }

    .dc-badge.cg-mini {
      background-color: var(--accent-amber-bg);
      border: 1px solid var(--accent-amber-border);
      color: var(--accent-amber);
    }

    .dc-badge.custom {
      background-color: var(--accent-pink-bg);
      border: 1px solid var(--accent-pink-border);
      color: var(--accent-pink);
    }

    .ns-tag {
      font-family: var(--font-mono);
      font-size: 0.78rem;
      padding: 0.2rem 0.5rem;
      border-radius: 4px;
      background-color: var(--bg-input);
      border: 1px solid var(--border-subtle);
      color: var(--text-secondary);
      display: inline-block;
    }

    .ip-list {
      display: flex;
      flex-wrap: wrap;
      gap: 0.4rem;
      align-items: center;
    }

    .ip-pill {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      font-family: var(--font-mono);
      font-size: 0.8rem;
      font-weight: 600;
      padding: 0.24rem 0.55rem;
      border-radius: var(--radius-sm);
      background-color: var(--accent-sky-bg);
      border: 1px solid var(--accent-sky-border);
      color: var(--accent-sky);
      cursor: pointer;
      transition: transform 0.1s ease, filter 0.15s ease;
    }

    .ip-pill:hover {
      filter: brightness(1.15);
      transform: translateY(-1px);
    }

    .ip-pill.matched {
      background-color: var(--accent-amber-bg);
      border-color: var(--accent-amber);
      color: var(--accent-amber);
    }

    .extra-note-pill {
      font-family: var(--font-mono);
      font-size: 0.72rem;
      font-weight: 600;
      padding: 0.2rem 0.5rem;
      border-radius: var(--radius-sm);
      background-color: var(--accent-amber-bg);
      border: 1px dashed var(--accent-amber-border);
      color: var(--accent-amber);
    }

    .no-ip-badge {
      display: inline-flex;
      align-items: center;
      gap: 0.35rem;
      font-family: var(--font-mono);
      font-size: 0.75rem;
      padding: 0.22rem 0.55rem;
      border-radius: var(--radius-sm);
      background-color: var(--accent-rose-bg);
      border: 1px solid var(--accent-rose-border);
      color: var(--accent-rose);
    }

    .obs-text {
      font-size: 0.8rem;
      color: var(--text-secondary);
      max-width: 280px;
    }

    /* Reverse IP Index Grid */
    .reverse-grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(320px, 1fr));
      gap: 0.9rem;
    }

    .ip-card {
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-md);
      padding: 0.9rem;
      display: flex;
      flex-direction: column;
      gap: 0.65rem;
    }

    .ip-card-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
      padding-bottom: 0.55rem;
      border-bottom: 1px solid var(--border-subtle);
    }

    .ip-card-bindings {
      display: flex;
      flex-direction: column;
      gap: 0.45rem;
    }

    .binding-item {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.4rem;
      padding: 0.45rem 0.6rem;
      border-radius: var(--radius-sm);
      background-color: var(--bg-surface);
      border: 1px solid var(--border-subtle);
      font-size: 0.8rem;
    }

    .empty-state {
      text-align: center;
      padding: 2.5rem 1rem;
      color: var(--text-secondary);
    }

    /* Toast Notification */
    .toast {
      position: fixed;
      bottom: 1.25rem;
      right: 1.25rem;
      z-index: 60;
      display: flex;
      align-items: center;
      gap: 0.65rem;
      padding: 0.7rem 1rem;
      border-radius: var(--radius-md);
      background-color: var(--bg-surface);
      border: 1px solid var(--accent-emerald);
      color: var(--text-primary);
      font-size: 0.84rem;
      font-weight: 600;
      box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
      transform: translateY(120%);
      opacity: 0;
      transition: all 0.22s ease;
    }

    .toast.show {
      transform: translateY(0);
      opacity: 1;
    }

    /* Footer */
    .app-footer {
      background-color: var(--bg-surface);
      border-top: 1px solid var(--border-subtle);
      padding: 0.9rem 0;
      font-size: 0.76rem;
      color: var(--text-muted);
    }

    .footer-inner {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 0.5rem;
    }

    .footer-code {
      font-family: var(--font-mono);
      color: var(--text-secondary);
    }
  </style>
</head>
<body>
  <!-- ======================================================================
       HEADER & LIVE KPI STATS
       ====================================================================== -->
  <header class="app-header">
    <div class="container">
      <div class="header-top">
        <div class="brand-group">
          <div class="brand-icon" aria-hidden="true">
            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="2" y="3" width="20" height="6" rx="2"></rect>
              <rect x="2" y="15" width="20" height="6" rx="2"></rect>
              <line x1="6" y1="6" x2="6.01" y2="6"></line>
              <line x1="6" y1="18" x2="6.01" y2="18"></line>
            </svg>
          </div>
          <div>
            <h1 class="brand-title">DC Endpoint &amp; IP Lookup</h1>
            <p class="brand-subtitle">Bidirectional Node/Endpoint &harr; IP:Port Reference (MAIN DC, MP MINI DC &amp; CG MINI DC)</p>
          </div>
        </div>

        <div class="header-actions">
          <button type="button" id="btn-export-csv" class="btn" title="Export current filtered results to CSV">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
              <polyline points="7 10 12 15 17 10"></polyline>
              <line x1="12" y1="15" x2="12" y2="3"></line>
            </svg>
            <span>Export CSV</span>
          </button>
          <button type="button" id="btn-theme-toggle" class="btn" title="Toggle Light / Dark Theme">
            <span id="theme-icon">☀️</span>
            <span id="theme-label">Light</span>
          </button>
        </div>
      </div>

      <div class="stats-bar">
        <div class="stat-pill">
          <span>Total Endpoints:</span>
          <span id="stat-total" class="stat-val">60</span>
        </div>
        <div class="stat-pill">
          <span>Active IP Bindings:</span>
          <span id="stat-active-bindings" class="stat-val">0</span>
        </div>
        <div class="stat-pill">
          <span>Unique IPs:</span>
          <span id="stat-unique-ips" class="stat-val">0</span>
        </div>
        <div class="stat-pill sky">
          <span class="dot dot-sky"></span>
          <span>MAIN DC:</span>
          <span id="stat-main-dc" class="stat-val">27</span>
        </div>
        <div class="stat-pill emerald">
          <span class="dot dot-emerald"></span>
          <span>MP MINI DC:</span>
          <span id="stat-mp-mini-dc" class="stat-val">16</span>
        </div>
        <div class="stat-pill amber">
          <span class="dot dot-amber"></span>
          <span>CG MINI DC:</span>
          <span id="stat-cg-mini-dc" class="stat-val">17</span>
        </div>
        <div id="stat-custom-pill" class="stat-pill pink hidden">
          <span class="dot dot-pink"></span>
          <span>CUSTOM:</span>
          <span id="stat-custom-dc" class="stat-val">0</span>
        </div>
      </div>
    </div>
  </header>

  <!-- ======================================================================
       MAIN WORKSPACE
       ====================================================================== -->
  <main class="container main-content">
    <!-- 1. Bidirectional Search Box -->
    <section class="card" aria-label="Bidirectional Endpoint and IP Lookup">
      <div class="search-header-row">
        <div id="direction-indicator" class="direction-badge">
          <span>Mode: Auto-Detect (Node &harr; IP)</span>
        </div>

        <div class="segmented-group" role="group" aria-label="Lookup Direction">
          <button type="button" data-dir="auto" class="seg-btn dir-btn active">Auto-Detect</button>
          <button type="button" data-dir="node-to-ip" class="seg-btn dir-btn">Node &rarr; IP</button>
          <button type="button" data-dir="ip-to-node" class="seg-btn dir-btn">IP &rarr; Node</button>
        </div>
      </div>

      <div class="search-input-wrap">
        <span class="search-icon" aria-hidden="true">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
            <circle cx="11" cy="11" r="8"></circle>
            <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
          </svg>
        </span>
        <input
          type="text"
          id="search-input"
          class="search-input"
          placeholder="Search node name (e.g. scscf, mrf, gjtas-4, confmedia) or IP / port (e.g. 10.244.6.55, :5060)..."
          autocomplete="off"
          spellcheck="false"
        />
        <div class="search-right-controls">
          <button type="button" id="btn-clear-search" class="clear-btn hidden">Clear</button>
          <span class="kbd-hint" title="Press / to focus search">/</span>
        </div>
      </div>

      <div class="quick-chips-row">
        <span class="quick-label">Quick Lookup:</span>
        <button type="button" data-chip="confmedia" class="chip-btn quick-chip">confmedia</button>
        <button type="button" data-chip="10.244.6.55" class="chip-btn quick-chip">10.244.6.55</button>
        <button type="button" data-chip="10.244.6.242" class="chip-btn quick-chip">10.244.6.242</button>
        <button type="button" data-chip="10.125.5.26" class="chip-btn quick-chip">10.125.5.26</button>
        <button type="button" data-chip="ingress-nginx" class="chip-btn quick-chip">ingress-nginx</button>
        <button type="button" data-chip="10.244.10.11" class="chip-btn quick-chip">10.244.10.11</button>
        <button type="button" data-chip="scscf" class="chip-btn quick-chip">scscf</button>
        <button type="button" data-chip="gjtas-4" class="chip-btn quick-chip">gjtas-4</button>
      </div>
    </section>

    <!-- 2. Collapsible Add New IP / Endpoint Section -->
    <section class="card" aria-label="Add New Endpoint or IP">
      <div id="add-section-toggle" class="add-section-header" role="button" tabindex="0" aria-expanded="false">
        <div class="add-section-title">
          <span style="color: var(--accent-emerald);">+</span>
          <span>Add New IP / Endpoint (Manual Entry &amp; Multi-File Upload)</span>
          <span id="custom-count-badge" class="dc-badge custom hidden">0 saved</span>
        </div>
        <span id="add-toggle-label" class="btn" style="min-height: 30px; padding: 0.25rem 0.65rem; font-size: 0.76rem;">Expand Form</span>
      </div>

      <div id="add-form-body" class="add-form-body hidden">
        <div class="add-dual-grid">
          <!-- Left Column: Manual IP / Endpoint Entry -->
          <div class="add-subpanel">
            <div>
              <div class="subpanel-header">
                <span class="subpanel-title">
                  <span style="color: var(--accent-sky);">&#9998;</span>
                  <span>Manual IP / Endpoint Entry</span>
                </span>
                <span style="font-size: 0.72rem; color: var(--text-muted);">Single node / IP record</span>
              </div>

              <form id="add-endpoint-form" novalidate>
                <div class="form-grid">
                  <div class="form-field">
                    <label for="new-node-name" class="form-label">Service / Node Name *</label>
                    <input type="text" id="new-node-name" class="form-control" placeholder="e.g. hss-fe-0 or sbc-core" required />
                  </div>

                  <div class="form-field">
                    <label for="new-dc-select" class="form-label">Datacenter</label>
                    <select id="new-dc-select" class="form-control sans">
                      <option value="MAIN DC">MAIN DC</option>
                      <option value="MP MINI DC">MP MINI DC</option>
                      <option value="CG MINI DC">CG MINI DC</option>
                      <option value="CUSTOM">CUSTOM</option>
                    </select>
                  </div>

                  <div class="form-field span-2">
                    <label for="new-ip-ports" class="form-label">IP Address : Port(s) — comma or space separated (leave blank if none)</label>
                    <input type="text" id="new-ip-ports" class="form-control" placeholder="e.g. 10.244.30.12:5060, 10.244.30.12:6000" />
                  </div>

                  <div class="form-field">
                    <label for="new-namespace" class="form-label">Kubernetes Namespace</label>
                    <input type="text" id="new-namespace" list="namespace-suggestions" class="form-control" placeholder="e.g. cnode, bnode, mrf" />
                    <datalist id="namespace-suggestions"></datalist>
                  </div>

                  <div class="form-field">
                    <label for="new-observation" class="form-label">Observation / Role</label>
                    <input type="text" id="new-observation" class="form-control sans" placeholder="e.g. Pod endpoint, Diameter peer" />
                  </div>
                </div>

                <div class="form-footer-row">
                  <span id="add-form-error" class="form-error"></span>
                  <div style="display: flex; gap: 0.5rem;">
                    <button type="reset" class="btn">Reset</button>
                    <button type="submit" class="btn btn-emerald">+ Add &amp; Index Endpoint</button>
                  </div>
                </div>
              </form>
            </div>
          </div>

          <!-- Right Column: Upload IP Files (Multiple) -->
          <div class="add-subpanel">
            <div>
              <div class="subpanel-header">
                <span class="subpanel-title">
                  <span style="color: var(--accent-emerald);">&#8682;</span>
                  <span>Upload IP Files (Multiple)</span>
                </span>
                <div style="display: flex; align-items: center; gap: 0.35rem;">
                  <button type="button" id="btn-sample-csv" class="template-link-btn">Sample CSV</button>
                  <span style="color: var(--text-muted); font-size: 0.72rem;">&bull;</span>
                  <button type="button" id="btn-sample-kubectl" class="template-link-btn">Sample kubectl TXT</button>
                </div>
              </div>

              <div class="form-grid" style="margin-bottom: 0.65rem;">
                <div class="form-field">
                  <label for="bulk-default-dc" class="form-label">Default Datacenter</label>
                  <select id="bulk-default-dc" class="form-control sans">
                    <option value="MAIN DC">MAIN DC</option>
                    <option value="MP MINI DC">MP MINI DC</option>
                    <option value="CG MINI DC">CG MINI DC</option>
                    <option value="CUSTOM" selected>CUSTOM (or from file)</option>
                  </select>
                </div>

                <div class="form-field">
                  <label for="bulk-default-ns" class="form-label">Default Namespace</label>
                  <input type="text" id="bulk-default-ns" list="namespace-suggestions" class="form-control" value="default" placeholder="e.g. default, cnode" />
                </div>
              </div>

              <div style="margin-bottom: 0.65rem;">
                <label class="checkbox-label">
                  <input type="checkbox" id="bulk-skip-duplicates" checked />
                  <span>Skip duplicates (same Node + DC + IPs)</span>
                </label>
              </div>

              <input type="file" id="bulk-file-input" class="hidden" multiple accept=".csv,.tsv,.json,.txt,.log,.conf,text/plain,application/json,text/csv" />
              <div id="bulk-dropzone" class="dropzone" role="button" tabindex="0" aria-label="Drop multiple IP files here or click to browse">
                <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="var(--accent-emerald)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
                  <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
                  <polyline points="17 8 12 3 7 8"></polyline>
                  <line x1="12" y1="3" x2="12" y2="15"></line>
                </svg>
                <div class="dropzone-title">Drag &amp; drop multiple IP files here, or click to browse</div>
                <div class="dropzone-sub">Supports .csv, .tsv, .json, .txt, .log, .conf &amp; kubectl endpoints output</div>
              </div>

              <div id="bulk-error" class="form-error" style="margin-top: 0.45rem;"></div>

              <!-- Selected File Badges -->
              <div id="uploaded-files-bar" class="uploaded-files-bar hidden">
                <div id="uploaded-files-list" style="display: flex; flex-wrap: wrap; gap: 0.35rem;"></div>
              </div>

              <!-- Parsed Records Preview -->
              <div id="bulk-preview-box" class="preview-box hidden">
                <div class="preview-header">
                  <span id="bulk-preview-summary" style="font-size: 0.75rem; font-weight: 700; color: var(--text-primary);">0 parsed</span>
                  <div style="display: flex; gap: 0.4rem;">
                    <button type="button" id="btn-clear-files" class="btn btn-danger-ghost">Clear</button>
                    <button type="button" id="btn-import-parsed" class="btn btn-emerald" style="min-height: 28px; padding: 0.2rem 0.65rem; font-size: 0.75rem;">Import All Parsed</button>
                  </div>
                </div>
                <div class="preview-scroll">
                  <table>
                    <thead>
                      <tr>
                        <th>Node</th>
                        <th>DC</th>
                        <th>NS</th>
                        <th>IP : Port(s)</th>
                        <th>File</th>
                      </tr>
                    </thead>
                    <tbody id="bulk-preview-tbody"></tbody>
                  </table>
                </div>
              </div>
            </div>
          </div>
        </div>

        <div id="saved-custom-container" class="saved-custom-bar hidden">
          <span class="quick-label">Saved Custom Entries:</span>
          <div id="saved-custom-list" style="display: flex; flex-wrap: wrap; gap: 0.4rem;"></div>
          <button type="button" id="btn-clear-all-custom" class="btn btn-danger-ghost" style="margin-left: auto;">Clear All Custom</button>
        </div>
      </div>
    </section>

    <!-- 3. Filters & Dual View Switcher -->
    <section class="card toolbar-card" aria-label="Filters and View Mode">
      <div class="filter-group">
        <div class="segmented-group" role="group" aria-label="Datacenter Filter">
          <button type="button" data-dc="ALL" class="seg-btn dc-tab active">ALL</button>
          <button type="button" data-dc="MAIN DC" class="seg-btn dc-tab">MAIN DC</button>
          <button type="button" data-dc="MP MINI DC" class="seg-btn dc-tab">MP MINI DC</button>
          <button type="button" data-dc="CG MINI DC" class="seg-btn dc-tab">CG MINI DC</button>
          <button id="dc-tab-custom" type="button" data-dc="CUSTOM" class="seg-btn dc-tab hidden">CUSTOM</button>
        </div>

        <select id="filter-namespace" class="select-control" aria-label="Filter by Namespace">
          <option value="ALL">Namespace: All</option>
        </select>

        <select id="filter-status" class="select-control" aria-label="Filter by IP Status">
          <option value="ALL">Status: All</option>
          <option value="ACTIVE">Active IPs Only</option>
          <option value="EMPTY">No IP / Empty</option>
        </select>
      </div>

      <div class="segmented-group" role="group" aria-label="View Mode">
        <button type="button" data-view="node" class="seg-btn view-btn active">Node / Endpoint View</button>
        <button type="button" data-view="ip" class="seg-btn view-btn">Reverse IP Index (IP &rarr; Nodes)</button>
      </div>
    </section>

    <!-- 4. Results Display Card -->
    <section class="card" aria-label="Lookup Results">
      <div class="results-meta-bar">
        <span id="results-summary">Showing 60 of 60 endpoints</span>
        <span>Click any <strong>Node</strong> or <strong>IP:Port</strong> pill to copy to clipboard</span>
      </div>

      <!-- View A: Node / Endpoint Table -->
      <div id="node-view-container" class="table-wrapper">
        <table>
          <thead>
            <tr>
              <th>Service / Endpoint</th>
              <th>Datacenter</th>
              <th>Namespace</th>
              <th>IP Address : Port(s)</th>
              <th>Observation</th>
              <th style="width: 70px;">Action</th>
            </tr>
          </thead>
          <tbody id="endpoints-tbody"></tbody>
        </table>
      </div>

      <!-- View B: Reverse IP Index -->
      <div id="ip-view-container" class="reverse-grid hidden"></div>

      <!-- Empty State -->
      <div id="empty-state" class="empty-state hidden">
        <p style="font-size: 1rem; font-weight: 700; color: var(--text-primary); margin-bottom: 0.35rem;">No matching endpoints or IPs found</p>
        <p style="font-size: 0.84rem; margin-bottom: 0.85rem;">Try clearing filters or switching lookup direction.</p>
        <button type="button" id="btn-reset-all" class="btn btn-primary">Reset Search &amp; Filters</button>
      </div>
    </section>
  </main>

  <!-- Toast Feedback -->
  <div id="toast" class="toast" role="status" aria-live="polite">
    <span id="toast-message">Copied!</span>
    <button type="button" id="toast-action-btn" class="btn btn-primary hidden" style="min-height: 26px; padding: 0.2rem 0.55rem; font-size: 0.74rem;">Search Now</button>
  </div>

  <!-- Footer -->
  <footer class="app-footer">
    <div class="container footer-inner">
      <span>
        Cluster endpoint addresses compiled from <code class="footer-code">kubectl get endpoints -A</code> output plus user-added entries.
      </span>
      <span class="mono">MAIN DC &bull; MP MINI DC &bull; CG MINI DC &bull; CUSTOM</span>
    </div>
  </footer>

  <script>
    /* ==========================================================================
       1. PRELOADED 60 KUBERNETES ENDPOINT RECORDS (MAIN DC, MP MINI DC, CG MINI DC)
       ========================================================================== */
    const BUILTIN_ENDPOINTS = [
      // MAIN DC (27 records)
      { id: "builtin-1", endpoint: "gjtas", dc: "MAIN DC", namespace: "ntas", endpoints: ["10.244.16.14:5060"], observation: "Service endpoint", isCustom: false },
      { id: "builtin-2", endpoint: "gjtas-0", dc: "MAIN DC", namespace: "ntas", endpoints: ["10.244.16.14:6000"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-3", endpoint: "gjtas-1 to gjtas-7", dc: "MAIN DC", namespace: "ntas", endpoints: [], observation: "No endpoint IP returned ()", isCustom: false, rangePrefix: "gjtas-", rangeStart: 1, rangeEnd: 7 },
      { id: "builtin-4", endpoint: "nginx-gj", dc: "MAIN DC", namespace: "ntas", endpoints: ["10.244.14.12:80"], observation: "Nginx endpoint", isCustom: false },
      { id: "builtin-5", endpoint: "tas", dc: "MAIN DC", namespace: "tas", endpoints: ["10.244.7.36:5060"], observation: "Service endpoint", isCustom: false },
      { id: "builtin-6", endpoint: "tas-0", dc: "MAIN DC", namespace: "tas", endpoints: [], observation: "No endpoint IP returned ()", isCustom: false },
      { id: "builtin-7", endpoint: "tas-1", dc: "MAIN DC", namespace: "tas", endpoints: ["10.244.7.36:6002"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-8", endpoint: "tnginx", dc: "MAIN DC", namespace: "tas", endpoints: ["10.244.7.34:80"], observation: "Nginx endpoint", isCustom: false },
      { id: "builtin-9", endpoint: "scscf", dc: "MAIN DC", namespace: "cnode", endpoints: ["10.244.19.19:5060", "10.244.9.21:5060"], observation: "Service endpoint; output also showed 1 more address", isCustom: false },
      { id: "builtin-10", endpoint: "scscf-0", dc: "MAIN DC", namespace: "cnode", endpoints: ["10.244.19.19:6000"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-11", endpoint: "scscf-1", dc: "MAIN DC", namespace: "cnode", endpoints: ["10.244.9.21:6002"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-12", endpoint: "icscf", dc: "MAIN DC", namespace: "icscf", endpoints: ["10.244.11.5:5060"], observation: "Service endpoint", isCustom: false },
      { id: "builtin-13", endpoint: "icscf-0", dc: "MAIN DC", namespace: "icscf", endpoints: ["10.244.11.5:6000"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-14", endpoint: "icscf-mgcf", dc: "MAIN DC", namespace: "icscf", endpoints: ["10.244.25.21:5060"], observation: "MGCF-related endpoint", isCustom: false },
      { id: "builtin-15", endpoint: "inginx", dc: "MAIN DC", namespace: "icscf", endpoints: ["10.244.11.5"], observation: "Nginx endpoint", isCustom: false },
      { id: "builtin-16", endpoint: "confsig", dc: "MAIN DC", namespace: "confsig", endpoints: ["10.244.15.11:80"], observation: "Service endpoint", isCustom: false },
      { id: "builtin-17", endpoint: "ecscf", dc: "MAIN DC", namespace: "ecscf", endpoints: ["10.244.17.10:5060"], observation: "Service endpoint", isCustom: false },
      { id: "builtin-18", endpoint: "ecscf-0", dc: "MAIN DC", namespace: "ecscf", endpoints: ["10.244.17.10:5060"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-19", endpoint: "enginx", dc: "MAIN DC", namespace: "ecscf", endpoints: ["10.244.14.16:80"], observation: "Nginx endpoint", isCustom: false },
      { id: "builtin-20", endpoint: "liscs", dc: "MAIN DC", namespace: "cnode", endpoints: ["10.244.15.13:7777", "10.244.15.13:9999", "10.244.15.13:8888"], observation: "Multiple service ports", isCustom: false },
      { id: "builtin-21", endpoint: "liscs-ims", dc: "MAIN DC", namespace: "cnode", endpoints: ["10.244.15.13:65000", "10.244.15.13:65002", "10.244.15.13:65001"], observation: "IMS-related ports", isCustom: false },
      { id: "builtin-22", endpoint: "ipsmgw-404057", dc: "MAIN DC", namespace: "ipsmgw", endpoints: ["10.244.24.29:5060"], observation: "Endpoint IP returned", isCustom: false },
      { id: "builtin-23", endpoint: "ipsmgw-404058", dc: "MAIN DC", namespace: "ipsmgw", endpoints: [], observation: "No endpoint IP returned ()", isCustom: false },
      { id: "builtin-24", endpoint: "ipsmgw-404065", dc: "MAIN DC", namespace: "ipsmgw", endpoints: ["10.244.10.11:5060"], observation: "Endpoint IP returned", isCustom: false },
      { id: "builtin-25", endpoint: "ipsmgw-404066", dc: "MAIN DC", namespace: "ipsmgw", endpoints: ["10.244.18.8:5060"], observation: "Endpoint IP returned", isCustom: false },
      { id: "builtin-26", endpoint: "ussd", dc: "MAIN DC", namespace: "ussd", endpoints: ["10.244.13.12:5060"], observation: "Service endpoint", isCustom: false },
      { id: "builtin-27", endpoint: "lisdb", dc: "MAIN DC", namespace: "default", endpoints: ["10.244.24.3:3306"], observation: "Database endpoint", isCustom: false },

      // MP MINI DC (16 records)
      { id: "builtin-28", endpoint: "mrf", dc: "MP MINI DC", namespace: "mrf", endpoints: ["10.244.13.8:5060", "10.244.15.14:5060", "10.244.7.8:5060", "10.244.9.14:5060"], observation: "Service endpoint; 4 pod IPs shown", isCustom: false },
      { id: "builtin-29", endpoint: "mrf-0", dc: "MP MINI DC", namespace: "mrf", endpoints: ["10.244.15.14:5060"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-30", endpoint: "mrf-1", dc: "MP MINI DC", namespace: "mrf", endpoints: ["10.244.13.8:5060"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-31", endpoint: "mrf-2", dc: "MP MINI DC", namespace: "mrf", endpoints: ["10.244.7.8:5060"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-32", endpoint: "mrf-3", dc: "MP MINI DC", namespace: "mrf", endpoints: ["10.244.9.14:5060"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-33", endpoint: "mrf-discovery", dc: "MP MINI DC", namespace: "mrf", endpoints: ["10.244.12.3:80"], observation: "Discovery endpoint", isCustom: false },
      { id: "builtin-34", endpoint: "pcscf-pp-0", dc: "MP MINI DC", namespace: "bnode", endpoints: ["10.244.6.55:5060", "10.244.6.55:40980", "10.244.6.55:6000"], extraNote: "+ 3 more ports", observation: "Output was truncated; full port list not visible", isCustom: false },
      { id: "builtin-35", endpoint: "pcscf-uet", dc: "MP MINI DC", namespace: "bnode", endpoints: ["10.244.6.55:5060", "10.244.6.55:5065"], observation: "Endpoint ports", isCustom: false },
      { id: "builtin-36", endpoint: "pcscf-ueu", dc: "MP MINI DC", namespace: "bnode", endpoints: ["10.244.6.55:5065", "10.244.6.55:5060"], observation: "Endpoint ports", isCustom: false },
      { id: "builtin-37", endpoint: "ibcf-0", dc: "MP MINI DC", namespace: "bnode", endpoints: ["10.244.13.10:6000"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-38", endpoint: "ibcf-pub-0", dc: "MP MINI DC", namespace: "bnode", endpoints: [], observation: "No endpoint IP returned ()", isCustom: false },
      { id: "builtin-39", endpoint: "ibcf-pub-rr", dc: "MP MINI DC", namespace: "bnode", endpoints: ["10.244.13.10:5060"], observation: "Public/round-robin endpoint name", isCustom: false },
      { id: "builtin-40", endpoint: "ibcf-rr", dc: "MP MINI DC", namespace: "bnode", endpoints: ["10.244.13.10:5060"], observation: "Round-robin endpoint name", isCustom: false },
      { id: "builtin-41", endpoint: "ibcfext", dc: "MP MINI DC", namespace: "bnode", endpoints: ["10.125.65.27:80"], observation: "External/HTTP endpoint", isCustom: false },
      { id: "builtin-42", endpoint: "liscs", dc: "MP MINI DC", namespace: "bnode", endpoints: ["10.244.14.22:7777", "10.244.14.22:9999", "10.244.14.22:8888"], observation: "Multiple service ports", isCustom: false },
      { id: "builtin-43", endpoint: "liscs-ims", dc: "MP MINI DC", namespace: "bnode", endpoints: ["10.244.14.22:65000", "10.244.14.22:65002", "10.244.14.22:65001"], observation: "IMS-related ports", isCustom: false },

      // CG MINI DC (17 records)
      { id: "builtin-44", endpoint: "pcscf-pp-0", dc: "CG MINI DC", namespace: "bnode", endpoints: ["10.244.6.242:5060", "10.244.6.242:40980", "10.244.6.242:6000"], extraNote: "+ 3 more ports", observation: "Endpoint output abbreviated; three additional ports not visible", isCustom: false },
      { id: "builtin-45", endpoint: "pcscf-uet", dc: "CG MINI DC", namespace: "bnode", endpoints: ["10.244.6.242:5060", "10.244.6.242:5065"], observation: "Endpoint ports", isCustom: false },
      { id: "builtin-46", endpoint: "pcscf-ueu", dc: "CG MINI DC", namespace: "bnode", endpoints: ["10.244.6.242:5065", "10.244.6.242:5060"], observation: "Endpoint ports", isCustom: false },
      { id: "builtin-47", endpoint: "mrf", dc: "CG MINI DC", namespace: "mrf", endpoints: ["10.244.10.11:5060"], observation: "Service endpoint", isCustom: false },
      { id: "builtin-48", endpoint: "mrf-0", dc: "CG MINI DC", namespace: "mrf", endpoints: ["10.244.10.11:5060"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-49", endpoint: "mrf-discovery", dc: "CG MINI DC", namespace: "mrf", endpoints: ["10.244.8.11:80"], observation: "Discovery endpoint", isCustom: false },
      { id: "builtin-50", endpoint: "ibcf-0", dc: "CG MINI DC", namespace: "bnode", endpoints: ["10.244.8.26:6000"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-51", endpoint: "ibcf-pub-0", dc: "CG MINI DC", namespace: "bnode", endpoints: [], observation: "No endpoint address returned ()", isCustom: false },
      { id: "builtin-52", endpoint: "ibcf-pub-rr", dc: "CG MINI DC", namespace: "bnode", endpoints: ["10.244.8.26:5060"], observation: "Public/round-robin endpoint", isCustom: false },
      { id: "builtin-53", endpoint: "ibcf-rr", dc: "CG MINI DC", namespace: "bnode", endpoints: ["10.244.8.26:5060"], observation: "Round-robin endpoint", isCustom: false },
      { id: "builtin-54", endpoint: "ibcfext", dc: "CG MINI DC", namespace: "bnode", endpoints: ["10.125.5.26:80"], observation: "External / HTTP endpoint", isCustom: false },
      { id: "builtin-55", endpoint: "liscs", dc: "CG MINI DC", namespace: "bnode", endpoints: ["10.244.12.18:7777", "10.244.12.18:9999", "10.244.12.18:8888"], observation: "Multiple service ports", isCustom: false },
      { id: "builtin-56", endpoint: "liscs-ims", dc: "CG MINI DC", namespace: "bnode", endpoints: ["10.244.12.18:65000", "10.244.12.18:65002", "10.244.12.18:65001"], observation: "IMS-related ports", isCustom: false },
      { id: "builtin-57", endpoint: "confmedia", dc: "CG MINI DC", namespace: "confmedia", endpoints: ["10.125.5.26:6789"], observation: "Service endpoint", isCustom: false },
      { id: "builtin-58", endpoint: "confmedia-0", dc: "CG MINI DC", namespace: "confmedia", endpoints: ["10.125.5.26:6789"], observation: "Pod endpoint", isCustom: false },
      { id: "builtin-59", endpoint: "ingress-nginx-controller", dc: "CG MINI DC", namespace: "confmedia", endpoints: ["10.244.13.33:443", "10.244.13.33:80"], observation: "Ingress controller ports", isCustom: false },
      { id: "builtin-60", endpoint: "ingress-nginx-controller-admission", dc: "CG MINI DC", namespace: "confmedia", endpoints: ["10.244.13.33:8443"], observation: "Admission endpoint", isCustom: false }
    ];

    /* ==========================================================================
       2. SANDBOX-SAFE STORAGE ADAPTER (FALLS BACK TO IN-MEMORY STORE IF BLOCKED)
       ========================================================================== */
    const STORAGE_KEY = "dc_endpoint_custom_entries_v3";
    const THEME_KEY = "dc_endpoint_theme_v3";
    const memoryStorage = {};

    function safeStorageGet(key) {
      try {
        return window.localStorage.getItem(key);
      } catch (err) {
        return Object.prototype.hasOwnProperty.call(memoryStorage, key) ? memoryStorage[key] : null;
      }
    }

    function safeStorageSet(key, value) {
      try {
        window.localStorage.setItem(key, value);
      } catch (err) {
        memoryStorage[key] = value;
      }
    }

    /* ==========================================================================
       3. APPLICATION STATE & HELPERS
       ========================================================================== */
    const state = {
      query: "",
      direction: "auto",
      dc: "ALL",
      namespace: "ALL",
      status: "ALL",
      viewMode: "node",
      addExpanded: false,
      highlightedId: null,
      customEntries: [],
      uploadedFiles: [] // [{ id, name, records }]
    };

    function loadCustomEntries() {
      try {
        const raw = safeStorageGet(STORAGE_KEY);
        if (!raw) return [];
        const parsed = JSON.parse(raw);
        if (!Array.isArray(parsed)) return [];
        return parsed.map(item => ({
          ...item,
          dc: item.dc === "MINI DC" ? "MP MINI DC" : (item.dc || "CUSTOM"),
          isCustom: true,
          endpoints: Array.isArray(item.endpoints) ? item.endpoints : []
        }));
      } catch (err) {
        return [];
      }
    }

    function saveCustomEntries(entries) {
      state.customEntries = entries;
      try {
        safeStorageSet(STORAGE_KEY, JSON.stringify(entries));
      } catch (err) {
        // Handled silently
      }
    }

    function getAllEndpoints() {
      return [...state.customEntries, ...BUILTIN_ENDPOINTS];
    }

    function escapeHtml(str) {
      return String(str ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    function copyTextToClipboard(text) {
      try {
        const textarea = document.createElement("textarea");
        textarea.value = text;
        textarea.setAttribute("readonly", "");
        textarea.style.position = "fixed";
        textarea.style.opacity = "0";
        document.body.appendChild(textarea);
        textarea.select();
        document.execCommand("copy");
        document.body.removeChild(textarea);
      } catch (err) {
        // Ignore clipboard errors in restricted frames
      }
    }

    let toastTimer = null;
    function showToast(message, actionLabel = null, onAction = null) {
      const toast = document.getElementById("toast");
      const msgEl = document.getElementById("toast-message");
      const actionBtn = document.getElementById("toast-action-btn");

      msgEl.textContent = message;
      if (actionLabel && typeof onAction === "function") {
        actionBtn.textContent = actionLabel;
        actionBtn.classList.remove("hidden");
        actionBtn.onclick = () => {
          onAction();
          toast.classList.remove("show");
        };
      } else {
        actionBtn.classList.add("hidden");
        actionBtn.onclick = null;
      }

      toast.classList.add("show");
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.remove("show");
      }, 3200);
    }

    /* ==========================================================================
       4. BIDIRECTIONAL SEARCH & SMART RANGE MATCHING ENGINE
       ========================================================================== */
    function detectEffectiveDirection(query, selectedDirection) {
      if (selectedDirection !== "auto") return selectedDirection;
      const q = query.trim();
      if (!q) return "bidirectional";
      const isIpOrPort = /^(\d{1,3}\.[\d.:]*|:\d+|\d{2,5})$/.test(q);
      return isIpOrPort ? "ip-to-node" : "node-to-ip";
    }

    function checkRangeMatch(record, normalizedQuery) {
      if (!record.rangePrefix || typeof record.rangeStart !== "number") return null;
      const regex = new RegExp("^" + record.rangePrefix + "(\\d+)$", "i");
      const match = normalizedQuery.match(regex);
      if (!match) return null;
      const num = parseInt(match[1], 10);
      if (num >= record.rangeStart && num <= record.rangeEnd) {
        return `Matched within range (${record.rangePrefix}${record.rangeStart} .. ${record.rangePrefix}${record.rangeEnd})`;
      }
      return null;
    }

    function getFilteredRecords() {
      const all = getAllEndpoints();
      const q = state.query.trim().toLowerCase();
      const effectiveDir = detectEffectiveDirection(state.query, state.direction);

      return all
        .map(record => {
          // Filter by Datacenter
          if (state.dc !== "ALL" && record.dc !== state.dc) return null;

          // Filter by Namespace
          if (state.namespace !== "ALL" && record.namespace !== state.namespace) return null;

          // Filter by IP Status
          const hasIps = record.endpoints && record.endpoints.length > 0;
          if (state.status === "ACTIVE" && !hasIps) return null;
          if (state.status === "EMPTY" && hasIps) return null;

          // Search Query Matching
          if (!q) {
            return { record, rangeNote: null, matchedIps: [] };
          }

          const rangeNote = checkRangeMatch(record, q);
          const nodeMatch =
            record.endpoint.toLowerCase().includes(q) ||
            record.namespace.toLowerCase().includes(q) ||
            record.dc.toLowerCase().includes(q) ||
            record.observation.toLowerCase().includes(q) ||
            Boolean(rangeNote);

          const matchedIps = (record.endpoints || []).filter(ep => ep.toLowerCase().includes(q));
          const ipMatch = matchedIps.length > 0;

          if (effectiveDir === "node-to-ip") {
            return nodeMatch ? { record, rangeNote, matchedIps } : null;
          }
          if (effectiveDir === "ip-to-node") {
            return ipMatch ? { record, rangeNote: null, matchedIps } : null;
          }
          return nodeMatch || ipMatch ? { record, rangeNote, matchedIps } : null;
        })
        .filter(Boolean);
    }

    /* ==========================================================================
       5. KPI STATS, DYNAMIC NAMESPACES & RENDERING
       ========================================================================== */
    function refreshStatsAndNamespaces() {
      const all = getAllEndpoints();
      document.getElementById("stat-total").textContent = all.length;

      let activeBindings = 0;
      const uniqueIpSet = new Set();
      all.forEach(item => {
        (item.endpoints || []).forEach(ep => {
          activeBindings++;
          const ipOnly = ep.split(":")[0].trim();
          if (ipOnly) uniqueIpSet.add(ipOnly);
        });
      });

      document.getElementById("stat-active-bindings").textContent = activeBindings;
      document.getElementById("stat-unique-ips").textContent = uniqueIpSet.size;
      document.getElementById("stat-main-dc").textContent = all.filter(e => e.dc === "MAIN DC").length;
      document.getElementById("stat-mp-mini-dc").textContent = all.filter(e => e.dc === "MP MINI DC").length;
      document.getElementById("stat-cg-mini-dc").textContent = all.filter(e => e.dc === "CG MINI DC").length;

      const customCount = state.customEntries.length;
      const customStatPill = document.getElementById("stat-custom-pill");
      const customTab = document.getElementById("dc-tab-custom");
      const customCountBadge = document.getElementById("custom-count-badge");

      if (customCount > 0) {
        customStatPill.classList.remove("hidden");
        document.getElementById("stat-custom-dc").textContent = customCount;
        customTab.classList.remove("hidden");
        customCountBadge.classList.remove("hidden");
        customCountBadge.textContent = `${customCount} saved`;
      } else {
        customStatPill.classList.add("hidden");
        customTab.classList.add("hidden");
        customCountBadge.classList.add("hidden");
        if (state.dc === "CUSTOM") {
          state.dc = "ALL";
          updateDcTabUI();
        }
      }

      // Populate Namespace Dropdown & Datalist
      const namespaces = Array.from(new Set(all.map(e => e.namespace).filter(Boolean))).sort();
      const nsSelect = document.getElementById("filter-namespace");
      const currentNs = state.namespace;
      nsSelect.innerHTML = `<option value="ALL">Namespace: All (${namespaces.length})</option>` +
        namespaces.map(ns => `<option value="${escapeHtml(ns)}">Namespace: ${escapeHtml(ns)}</option>`).join("");
      nsSelect.value = namespaces.includes(currentNs) ? currentNs : "ALL";
      state.namespace = nsSelect.value;

      const nsDatalist = document.getElementById("namespace-suggestions");
      nsDatalist.innerHTML = namespaces.map(ns => `<option value="${escapeHtml(ns)}"></option>`).join("");

      renderSavedCustomChips();
    }

    function renderSavedCustomChips() {
      const container = document.getElementById("saved-custom-container");
      const list = document.getElementById("saved-custom-list");
      if (state.customEntries.length === 0) {
        container.classList.add("hidden");
        list.innerHTML = "";
        return;
      }
      container.classList.remove("hidden");
      list.innerHTML = state.customEntries.map(item => `
        <span class="custom-chip-item">
          <span style="cursor:pointer;" onclick="quickSearchValue('${escapeHtml(item.endpoint)}')">${escapeHtml(item.endpoint)}</span>
          <span style="color:var(--text-muted);">(${escapeHtml(item.dc)})</span>
          <button type="button" class="custom-chip-del" title="Delete custom entry" onclick="deleteCustomEntry('${escapeHtml(item.id)}')">&times;</button>
        </span>
      `).join("");
    }

    function renderDcBadge(dc) {
      if (dc === "MAIN DC") {
        return `<span class="dc-badge main"><span class="dot dot-sky"></span>MAIN DC</span>`;
      }
      if (dc === "MP MINI DC") {
        return `<span class="dc-badge mini"><span class="dot dot-emerald"></span>MP MINI DC</span>`;
      }
      if (dc === "CG MINI DC") {
        return `<span class="dc-badge cg-mini"><span class="dot dot-amber"></span>CG MINI DC</span>`;
      }
      return `<span class="dc-badge custom"><span class="dot dot-pink"></span>${escapeHtml(dc)}</span>`;
    }

    function renderDirectionIndicator() {
      const indicator = document.getElementById("direction-indicator");
      const effective = detectEffectiveDirection(state.query, state.direction);
      if (state.direction === "auto") {
        if (!state.query.trim()) {
          indicator.innerHTML = `<span>Mode: Auto-Detect (Node &harr; IP)</span>`;
        } else if (effective === "ip-to-node") {
          indicator.innerHTML = `<span>Auto-Detected: IP / Port &rarr; Node Lookup</span>`;
        } else {
          indicator.innerHTML = `<span>Auto-Detected: Node / Service &rarr; IP Lookup</span>`;
        }
      } else if (state.direction === "node-to-ip") {
        indicator.innerHTML = `<span>Locked Mode: Node / Service &rarr; IP Lookup</span>`;
      } else {
        indicator.innerHTML = `<span>Locked Mode: IP / Port &rarr; Node Lookup</span>`;
      }
    }

    function renderResults() {
      renderDirectionIndicator();
      const matches = getFilteredRecords();
      const totalCount = getAllEndpoints().length;

      const summaryEl = document.getElementById("results-summary");
      const nodeView = document.getElementById("node-view-container");
      const ipView = document.getElementById("ip-view-container");
      const emptyState = document.getElementById("empty-state");

      if (matches.length === 0) {
        nodeView.classList.add("hidden");
        ipView.classList.add("hidden");
        emptyState.classList.remove("hidden");
        summaryEl.textContent = `Showing 0 of ${totalCount} endpoints`;
        return;
      }

      emptyState.classList.add("hidden");

      if (state.viewMode === "node") {
        nodeView.classList.remove("hidden");
        ipView.classList.add("hidden");
        summaryEl.textContent = `Showing ${matches.length} of ${totalCount} endpoints`;

        const tbody = document.getElementById("endpoints-tbody");
        tbody.innerHTML = matches.map(({ record, rangeNote, matchedIps }) => {
          const isHighlighted = state.highlightedId === record.id;
          const ipHtml = (record.endpoints && record.endpoints.length > 0)
            ? `<div class="ip-list">
                ${record.endpoints.map(ep => {
                  const isMatched = matchedIps.includes(ep);
                  return `<button type="button" class="ip-pill ${isMatched ? "matched" : ""}" onclick="handleCopy('${escapeHtml(ep)}')" title="Click to copy ${escapeHtml(ep)}">${escapeHtml(ep)}</button>`;
                }).join("")}
                ${record.extraNote ? `<span class="extra-note-pill">${escapeHtml(record.extraNote)}</span>` : ""}
              </div>`
            : `<span class="no-ip-badge">No endpoint IP returned</span>`;

          const actionHtml = record.isCustom
            ? `<button type="button" class="btn btn-danger-ghost" onclick="deleteCustomEntry('${escapeHtml(record.id)}')">Delete</button>`
            : `<span style="font-size:0.74rem; color:var(--text-muted);">Built-in</span>`;

          return `
            <tr class="${isHighlighted ? "highlight-row" : ""}">
              <td>
                <button type="button" class="node-pill" onclick="handleCopy('${escapeHtml(record.endpoint)}')" title="Click to copy node name">
                  ${escapeHtml(record.endpoint)}
                </button>
                ${rangeNote ? `<span class="range-match-note">${escapeHtml(rangeNote)}</span>` : ""}
              </td>
              <td>${renderDcBadge(record.dc)}</td>
              <td><span class="ns-tag">${escapeHtml(record.namespace)}</span></td>
              <td>${ipHtml}</td>
              <td class="obs-text">${escapeHtml(record.observation)}</td>
              <td>${actionHtml}</td>
            </tr>
          `;
        }).join("");
      } else {
        // Reverse IP Index View (IP -> Nodes)
        nodeView.classList.add("hidden");
        ipView.classList.remove("hidden");

        const ipGroupMap = new Map();
        matches.forEach(({ record }) => {
          (record.endpoints || []).forEach(ep => {
            const baseIp = ep.split(":")[0].trim();
            if (!baseIp) return;
            if (!ipGroupMap.has(baseIp)) {
              ipGroupMap.set(baseIp, []);
            }
            ipGroupMap.get(baseIp).push({ record, fullEndpoint: ep });
          });
        });

        const sortedIps = Array.from(ipGroupMap.keys()).sort((a, b) => a.localeCompare(b, undefined, { numeric: true }));
        summaryEl.textContent = `Showing ${sortedIps.length} unique active IPs across ${matches.length} matching records`;

        if (sortedIps.length === 0) {
          ipView.classList.add("hidden");
          emptyState.classList.remove("hidden");
          return;
        }

        ipView.innerHTML = sortedIps.map(ip => {
          const bindings = ipGroupMap.get(ip);
          return `
            <div class="ip-card">
              <div class="ip-card-header">
                <button type="button" class="ip-pill" style="font-size:0.88rem;" onclick="handleCopy('${escapeHtml(ip)}')" title="Copy IP ${escapeHtml(ip)}">
                  ${escapeHtml(ip)}
                </button>
                <span style="font-size:0.75rem; font-weight:600; color:var(--text-secondary);">
                  ${bindings.length} binding${bindings.length === 1 ? "" : "s"}
                </span>
              </div>
              <div class="ip-card-bindings">
                ${bindings.map(({ record, fullEndpoint }) => `
                  <div class="binding-item">
                    <div style="display:flex; align-items:center; gap:0.4rem; flex-wrap:wrap;">
                      <button type="button" class="node-pill" style="font-size:0.78rem; padding:0.18rem 0.45rem;" onclick="handleCopy('${escapeHtml(record.endpoint)}')">
                        ${escapeHtml(record.endpoint)}
                      </button>
                      <span class="ns-tag" style="font-size:0.72rem;">${escapeHtml(record.namespace)}</span>
                      ${renderDcBadge(record.dc)}
                    </div>
                    <button type="button" class="ip-pill" style="font-size:0.74rem; padding:0.16rem 0.45rem;" onclick="handleCopy('${escapeHtml(fullEndpoint)}')">
                      ${escapeHtml(fullEndpoint)}
                    </button>
                  </div>
                `).join("")}
              </div>
            </div>
          `;
        }).join("");
      }
    }

    /* ==========================================================================
       6. INTERACTIVE ACTIONS & EVENT HANDLERS
       ========================================================================== */
    window.handleCopy = function(text) {
      copyTextToClipboard(text);
      showToast(`Copied "${text}" to clipboard`);
    };

    window.quickSearchValue = function(val) {
      const searchInput = document.getElementById("search-input");
      searchInput.value = val;
      state.query = val;
      document.getElementById("btn-clear-search").classList.toggle("hidden", !val);
      renderResults();
    };

    window.deleteCustomEntry = function(id) {
      const updated = state.customEntries.filter(item => item.id !== id);
      saveCustomEntries(updated);
      refreshStatsAndNamespaces();
      renderResults();
      showToast("Custom endpoint removed");
    };

    function updateDcTabUI() {
      document.querySelectorAll(".dc-tab").forEach(btn => {
        btn.classList.toggle("active", btn.dataset.dc === state.dc);
      });
    }

    function exportFilteredCsv() {
      const matches = getFilteredRecords();
      const headers = ["Service / Endpoint", "Datacenter", "Namespace", "IP Address : Port(s)", "Observation"];
      const rows = matches.map(({ record }) => [
        record.endpoint,
        record.dc,
        record.namespace,
        (record.endpoints && record.endpoints.length > 0) ? record.endpoints.join(" | ") : "No endpoint IP returned",
        record.observation
      ]);

      const csvContent = [headers, ...rows]
        .map(row => row.map(cell => `"${String(cell ?? "").replace(/"/g, '""')}"`).join(","))
        .join("\n");

      const blob = new Blob([csvContent], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const link = document.createElement("a");
      link.href = url;
      link.download = `dc-endpoints-export-${new Date().toISOString().slice(0, 10)}.csv`;
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);
      URL.revokeObjectURL(url);
      showToast(`Exported ${matches.length} records to CSV`);
    }

    function applyTheme(theme) {
      const html = document.documentElement;
      const icon = document.getElementById("theme-icon");
      const label = document.getElementById("theme-label");
      if (theme === "light") {
        html.classList.remove("dark");
        html.classList.add("light");
        icon.textContent = "🌙";
        label.textContent = "Dark";
      } else {
        html.classList.remove("light");
        html.classList.add("dark");
        icon.textContent = "☀️";
        label.textContent = "Light";
      }
      safeStorageSet(THEME_KEY, theme);
    }

    document.addEventListener("DOMContentLoaded", () => {
      // Load persisted theme & custom entries safely
      const savedTheme = safeStorageGet(THEME_KEY) || "dark";
      applyTheme(savedTheme);

      state.customEntries = loadCustomEntries();
      refreshStatsAndNamespaces();
      renderResults();

      // Search Input
      const searchInput = document.getElementById("search-input");
      const clearBtn = document.getElementById("btn-clear-search");

      searchInput.addEventListener("input", e => {
        state.query = e.target.value;
        clearBtn.classList.toggle("hidden", !state.query);
        renderResults();
      });

      clearBtn.addEventListener("click", () => {
        searchInput.value = "";
        state.query = "";
        clearBtn.classList.add("hidden");
        searchInput.focus();
        renderResults();
      });

      // Keyboard "/" Shortcut
      document.addEventListener("keydown", e => {
        if (e.key === "/" && !["INPUT", "TEXTAREA", "SELECT"].includes(document.activeElement.tagName)) {
          e.preventDefault();
          searchInput.focus();
        }
      });

      // Direction Buttons
      document.querySelectorAll(".dir-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          state.direction = btn.dataset.dir;
          document.querySelectorAll(".dir-btn").forEach(b => b.classList.remove("active"));
          btn.classList.add("active");
          renderResults();
        });
      });

      // Quick Lookup Chips
      document.querySelectorAll(".quick-chip").forEach(chip => {
        chip.addEventListener("click", () => {
          quickSearchValue(chip.dataset.chip);
        });
      });

      // Collapsible Add New IP / Endpoint Form
      const addToggle = document.getElementById("add-section-toggle");
      const addBody = document.getElementById("add-form-body");
      const addToggleLabel = document.getElementById("add-toggle-label");

      function toggleAddSection() {
        state.addExpanded = !state.addExpanded;
        addBody.classList.toggle("hidden", !state.addExpanded);
        addToggle.setAttribute("aria-expanded", String(state.addExpanded));
        addToggleLabel.textContent = state.addExpanded ? "Collapse" : "Expand Form";
      }

      addToggle.addEventListener("click", toggleAddSection);
      addToggle.addEventListener("keydown", e => {
        if (e.key === "Enter" || e.key === " ") {
          e.preventDefault();
          toggleAddSection();
        }
      });

      // Clear All Custom Entries Button
      document.getElementById("btn-clear-all-custom").addEventListener("click", () => {
        if (state.customEntries.length === 0) return;
        saveCustomEntries([]);
        state.highlightedId = null;
        refreshStatsAndNamespaces();
        renderResults();
        showToast("Cleared all custom endpoints");
      });

      /* ========================================================================
         7. MULTI-FILE PARSER & BULK UPLOAD HANDLERS
         ======================================================================== */
      function normalizeDcValue(rawDc, fallbackDc) {
        const cleaned = String(rawDc || "").trim().toUpperCase();
        if (cleaned === "MAIN DC" || cleaned === "MAIN") return "MAIN DC";
        if (cleaned === "MP MINI DC" || cleaned === "MINI DC" || cleaned === "MP MINI") return "MP MINI DC";
        if (cleaned === "CG MINI DC" || cleaned === "CG MINI") return "CG MINI DC";
        if (cleaned === "CUSTOM") return "CUSTOM";
        if (fallbackDc) return fallbackDc;
        return cleaned || "CUSTOM";
      }

      function normalizeIpList(rawVal) {
        if (!rawVal) return [];
        if (Array.isArray(rawVal)) {
          return rawVal.map(v => String(v).trim()).filter(v => v && !/^no endpoint/i.test(v) && v !== "<none>" && v !== "()");
        }
        const str = String(rawVal).trim();
        if (!str || /^no endpoint/i.test(str) || str === "<none>" || str === "()") return [];
        return str
          .split(/[\s,|;]+/)
          .map(s => s.trim())
          .filter(s => s && !/^no endpoint/i.test(s) && s !== "<none>" && s !== "()");
      }

      function parseCsvLine(line, delimiter = ",") {
        const result = [];
        let current = "";
        let inQuotes = false;
        for (let i = 0; i < line.length; i++) {
          const ch = line[i];
          if (ch === '"') {
            if (inQuotes && line[i + 1] === '"') {
              current += '"';
              i++;
            } else {
              inQuotes = !inQuotes;
            }
          } else if (ch === delimiter && !inQuotes) {
            result.push(current.trim());
            current = "";
          } else {
            current += ch;
          }
        }
        result.push(current.trim());
        return result;
      }

      function parseUploadedContent(fileName, content, defaultDc, defaultNs) {
        const lowerName = fileName.toLowerCase();
        const trimmed = content.trim();
        if (!trimmed) return [];

        const records = [];

        // 1. JSON Format (Array of objects, wrapper object, or plain key-value dictionary)
        if (lowerName.endsWith(".json") || trimmed.startsWith("[") || trimmed.startsWith("{")) {
          try {
            const parsed = JSON.parse(trimmed);
            if (Array.isArray(parsed)) {
              parsed.forEach(item => {
                if (!item || typeof item !== "object") return;
                const node = String(item.endpoint || item.name || item.node || item.service || "").trim();
                if (!node) return;
                const ips = normalizeIpList(item.endpoints ?? item.ips ?? item.ip ?? item.address);
                const dc = normalizeDcValue(item.dc || item.datacenter, defaultDc);
                const ns = String(item.namespace || item.ns || defaultNs || "default").trim();
                const obs = String(item.observation || item.role || item.note || "").trim() ||
                  (ips.length > 0 ? `Imported from ${fileName}` : "No endpoint IP returned ()");
                records.push({ endpoint: node, dc, namespace: ns, endpoints: ips, observation: obs });
              });
              return records;
            } else if (parsed && typeof parsed === "object") {
              if (Array.isArray(parsed.endpoints)) {
                parsed.endpoints.forEach(item => {
                  if (!item || typeof item !== "object") return;
                  const node = String(item.endpoint || item.name || item.node || item.service || "").trim();
                  if (!node) return;
                  const ips = normalizeIpList(item.endpoints ?? item.ips ?? item.ip ?? item.address);
                  const dc = normalizeDcValue(item.dc || item.datacenter, defaultDc);
                  const ns = String(item.namespace || item.ns || defaultNs || "default").trim();
                  const obs = String(item.observation || item.role || item.note || "").trim() ||
                    (ips.length > 0 ? `Imported from ${fileName}` : "No endpoint IP returned ()");
                  records.push({ endpoint: node, dc, namespace: ns, endpoints: ips, observation: obs });
                });
                return records;
              }
              // Plain key-value dictionary: { "node-a": "10.244.1.2:5060", "node-b": ["10.244.1.3:80"] }
              Object.entries(parsed).forEach(([key, val]) => {
                const node = String(key || "").trim();
                if (!node) return;
                if (val && typeof val === "object" && !Array.isArray(val)) {
                  const ips = normalizeIpList(val.endpoints ?? val.ips ?? val.ip ?? val.address);
                  const dc = normalizeDcValue(val.dc || val.datacenter, defaultDc);
                  const ns = String(val.namespace || val.ns || defaultNs || "default").trim();
                  const obs = String(val.observation || val.role || val.note || "").trim() ||
                    (ips.length > 0 ? `Imported from ${fileName}` : "No endpoint IP returned ()");
                  records.push({ endpoint: node, dc, namespace: ns, endpoints: ips, observation: obs });
                } else {
                  const ips = normalizeIpList(val);
                  records.push({
                    endpoint: node,
                    dc: normalizeDcValue("", defaultDc),
                    namespace: defaultNs || "default",
                    endpoints: ips,
                    observation: ips.length > 0 ? `Imported from ${fileName}` : "No endpoint IP returned ()"
                  });
                }
              });
              return records;
            }
          } catch (err) {
            // Fall through to line-based parsing if not valid JSON
          }
        }

        const lines = trimmed.split(/\r?\n/).map(l => l.trim()).filter(l => l && !l.startsWith("#"));
        if (lines.length === 0) return [];

        // 2. Raw `kubectl get endpoints -A` output detection
        const firstCols = lines[0].split(/\s+/);
        const isKubectlHeader = firstCols.length >= 3 &&
          firstCols[0].toUpperCase() === "NAMESPACE" &&
          firstCols[1].toUpperCase() === "NAME" &&
          firstCols[2].toUpperCase() === "ENDPOINTS";

        const looksLikeKubectlRows = !isKubectlHeader && !lowerName.endsWith(".csv") && !lowerName.endsWith(".tsv") &&
          lines.every(line => {
            const parts = line.split(/\s+/);
            return parts.length >= 3 && (parts[2] === "<none>" || /^\d{1,3}(\.\d{1,3}){3}(:\d+)?(,\d{1,3}(\.\d{1,3}){3}(:\d+)?)*$/.test(parts[2]));
          });

        if (isKubectlHeader || looksLikeKubectlRows) {
          const startIdx = isKubectlHeader ? 1 : 0;
          for (let i = startIdx; i < lines.length; i++) {
            const parts = lines[i].split(/\s+/);
            if (parts.length < 3) continue;
            const ns = parts[0].trim();
            const node = parts[1].trim();
            const epRaw = parts[2].trim();
            const age = parts[3] ? ` (age: ${parts[3]})` : "";
            const ips = normalizeIpList(epRaw);
            const dc = normalizeDcValue("", defaultDc);
            records.push({
              endpoint: node,
              dc,
              namespace: ns || defaultNs || "default",
              endpoints: ips,
              observation: ips.length > 0 ? `Imported kubectl endpoint${age}` : "No endpoint IP returned ()"
            });
          }
          return records;
        }

        // 3. CSV / TSV or Delimited Rows
        const delimiter = lowerName.endsWith(".tsv") || (lines[0].includes("\t") && !lines[0].includes(",")) ? "\t" : ",";
        if (lowerName.endsWith(".csv") || lowerName.endsWith(".tsv") || lines[0].includes(delimiter)) {
          const headerCols = parseCsvLine(lines[0], delimiter).map(c => c.toLowerCase());
          const hasHeader = headerCols.some(c =>
            ["service / endpoint", "endpoint", "node", "name", "service", "ip", "ip address", "ip address : port(s)", "namespace", "datacenter"].includes(c)
          );

          let idxNode = 0, idxDc = -1, idxNs = -1, idxIp = 1, idxObs = -1;
          if (hasHeader) {
            idxNode = headerCols.findIndex(c => c.includes("endpoint") || c.includes("node") || c.includes("service") || c === "name");
            idxDc = headerCols.findIndex(c => c.includes("datacenter") || c === "dc");
            idxNs = headerCols.findIndex(c => c.includes("namespace") || c === "ns");
            idxIp = headerCols.findIndex(c => c.includes("ip") || c.includes("address") || c.includes("port"));
            idxObs = headerCols.findIndex(c => c.includes("observation") || c.includes("role") || c.includes("note"));
            if (idxNode === -1) idxNode = 0;
            if (idxIp === -1) idxIp = 1;
          }

          const startIdx = hasHeader ? 1 : 0;
          for (let i = startIdx; i < lines.length; i++) {
            const cols = parseCsvLine(lines[i], delimiter);
            if (cols.length === 0 || !cols[0]) continue;

            if (hasHeader) {
              const node = (cols[idxNode] || "").trim();
              if (!node) continue;
              const ips = idxIp >= 0 ? normalizeIpList(cols[idxIp]) : [];
              const dc = normalizeDcValue(idxDc >= 0 ? cols[idxDc] : "", defaultDc);
              const ns = (idxNs >= 0 && cols[idxNs] ? cols[idxNs].trim() : "") || defaultNs || "default";
              const obs = (idxObs >= 0 && cols[idxObs] ? cols[idxObs].trim() : "") ||
                (ips.length > 0 ? `Imported from ${fileName}` : "No endpoint IP returned ()");
              records.push({ endpoint: node, dc, namespace: ns, endpoints: ips, observation: obs });
            } else {
              const node = (cols[0] || "").trim();
              if (!node) continue;
              const ips = normalizeIpList(cols[1] || "");
              let dcRaw = "";
              let nsRaw = "";
              const col2 = (cols[2] || "").trim();
              const col3 = (cols[3] || "").trim();
              if (/^(MAIN DC|MP MINI DC|MINI DC|CG MINI DC|CUSTOM)$/i.test(col2)) {
                dcRaw = col2;
                nsRaw = col3;
              } else {
                nsRaw = col2;
                dcRaw = col3;
              }
              const dc = normalizeDcValue(dcRaw, defaultDc);
              const ns = nsRaw || defaultNs || "default";
              const obs = (cols[4] || "").trim() || (ips.length > 0 ? `Imported from ${fileName}` : "No endpoint IP returned ()");
              records.push({ endpoint: node, dc, namespace: ns, endpoints: ips, observation: obs });
            }
          }
          return records;
        }

        // 4. Plain Text IP Mapping Lines (`node-name 10.244.1.10:5060`, `node-name = 10.244.1.10:5060`, or `10.244.1.10:5060 node-name`)
        const ipRegex = /^(\d{1,3}\.){3}\d{1,3}(:\d+)?$/;
        lines.forEach(line => {
          const normalizedLine = line.replace(/\s*=\s*/g, " ");
          const tokens = normalizedLine.split(/\s+/);
          if (tokens.length < 2) return;
          let node = "";
          let ipTokens = [];
          if (ipRegex.test(tokens[0])) {
            ipTokens = [tokens[0]];
            node = tokens[1];
          } else {
            node = tokens[0];
            ipTokens = tokens.slice(1).filter(t => ipRegex.test(t) || t === "<none>");
          }
          if (!node) return;
          const ips = normalizeIpList(ipTokens);
          records.push({
            endpoint: node,
            dc: normalizeDcValue("", defaultDc),
            namespace: defaultNs || "default",
            endpoints: ips,
            observation: ips.length > 0 ? `Imported from ${fileName}` : "No endpoint IP returned ()"
          });
        });

        return records;
      }

      function computePreviewStats() {
        const skipDuplicates = document.getElementById("bulk-skip-duplicates").checked;
        const existingKeys = new Set();
        if (skipDuplicates) {
          getAllEndpoints().forEach(item => {
            const key = `${item.endpoint.toLowerCase()}|${item.dc}|${[...(item.endpoints || [])].sort().join(",")}`;
            existingKeys.add(key);
          });
        }

        const previewRows = [];
        let skippedCount = 0;

        state.uploadedFiles.forEach(fileObj => {
          fileObj.records.forEach(rec => {
            const key = `${rec.endpoint.toLowerCase()}|${rec.dc}|${[...(rec.endpoints || [])].sort().join(",")}`;
            if (skipDuplicates && existingKeys.has(key)) {
              skippedCount++;
              return;
            }
            if (skipDuplicates) existingKeys.add(key);
            previewRows.push({ ...rec, sourceFile: fileObj.name });
          });
        });
        return { previewRows, skippedCount };
      }

      function renderBulkUploadUI() {
        const filesBar = document.getElementById("uploaded-files-bar");
        const filesList = document.getElementById("uploaded-files-list");
        const previewBox = document.getElementById("bulk-preview-box");
        const previewSummary = document.getElementById("bulk-preview-summary");
        const previewTbody = document.getElementById("bulk-preview-tbody");
        const importBtn = document.getElementById("btn-import-parsed");

        if (state.uploadedFiles.length === 0) {
          filesBar.classList.add("hidden");
          previewBox.classList.add("hidden");
          filesList.innerHTML = "";
          previewTbody.innerHTML = "";
          return;
        }

        filesBar.classList.remove("hidden");
        filesList.innerHTML = state.uploadedFiles.map(f => `
          <span class="file-pill">
            <span>${escapeHtml(f.name)}</span>
            <span style="color:var(--accent-emerald); font-weight:700;">(${f.records.length})</span>
            <button type="button" class="custom-chip-del" title="Remove file" onclick="removeUploadedFile('${escapeHtml(f.id)}')">&times;</button>
          </span>
        `).join("");

        const { previewRows, skippedCount } = computePreviewStats();
        previewBox.classList.remove("hidden");
        const skippedText = skippedCount > 0 ? ` (${skippedCount} duplicate${skippedCount === 1 ? "" : "s"} skipped)` : "";
        previewSummary.textContent = `${previewRows.length} ready${skippedText}`;
        importBtn.textContent = `Import All Parsed (${previewRows.length})`;
        importBtn.disabled = previewRows.length === 0;

        if (previewRows.length === 0) {
          previewTbody.innerHTML = `<tr><td colspan="5" style="text-align:center; color:var(--text-muted);">All parsed records already exist or no valid rows were detected.</td></tr>`;
          return;
        }

        previewTbody.innerHTML = previewRows.slice(0, 150).map(row => `
          <tr>
            <td class="mono" style="font-weight:700;">${escapeHtml(row.endpoint)}</td>
            <td>${renderDcBadge(row.dc)}</td>
            <td><span class="ns-tag">${escapeHtml(row.namespace)}</span></td>
            <td class="mono">${row.endpoints.length > 0 ? escapeHtml(row.endpoints.join(", ")) : "<span style='color:var(--accent-rose);'>No IP</span>"}</td>
            <td class="mono" style="color:var(--text-muted);">${escapeHtml(row.sourceFile)}</td>
          </tr>
        `).join("");
      }

      window.removeUploadedFile = function(fileId) {
        state.uploadedFiles = state.uploadedFiles.filter(f => f.id !== fileId);
        renderBulkUploadUI();
      };

      function handleMultipleFiles(fileList) {
        const bulkError = document.getElementById("bulk-error");
        bulkError.textContent = "";
        const files = Array.from(fileList || []);
        if (files.length === 0) return;

        const defaultDc = document.getElementById("bulk-default-dc").value;
        const defaultNs = document.getElementById("bulk-default-ns").value.trim() || "default";

        const readers = files.map(file => new Promise(resolve => {
          const reader = new FileReader();
          reader.onload = ev => {
            const content = String(ev.target?.result || "");
            const parsedRecords = parseUploadedContent(file.name, content, defaultDc, defaultNs);
            resolve({
              id: "file-" + Date.now() + "-" + Math.random().toString(36).slice(2, 7),
              name: file.name,
              records: parsedRecords
            });
          };
          reader.onerror = () => {
            resolve({ id: "file-err-" + Date.now(), name: file.name, records: [] });
          };
          reader.readAsText(file);
        }));

        Promise.all(readers).then(results => {
          const totalFound = results.reduce((sum, r) => sum + r.records.length, 0);
          if (totalFound === 0) {
            bulkError.textContent = "No valid endpoint/IP records detected in selected file(s).";
          }
          state.uploadedFiles = [...state.uploadedFiles, ...results];
          renderBulkUploadUI();
        });
      }

      const bulkFileInput = document.getElementById("bulk-file-input");
      const bulkDropzone = document.getElementById("bulk-dropzone");

      bulkDropzone.addEventListener("click", () => {
        bulkFileInput.value = "";
        bulkFileInput.click();
      });

      bulkDropzone.addEventListener("keydown", e => {
        if (e.key === "Enter" || e.key === " ") {
          e.preventDefault();
          bulkFileInput.value = "";
          bulkFileInput.click();
        }
      });

      bulkDropzone.addEventListener("dragover", e => {
        e.preventDefault();
        bulkDropzone.classList.add("dragover");
      });

      bulkDropzone.addEventListener("dragleave", () => {
        bulkDropzone.classList.remove("dragover");
      });

      bulkDropzone.addEventListener("drop", e => {
        e.preventDefault();
        bulkDropzone.classList.remove("dragover");
        if (e.dataTransfer?.files?.length) {
          handleMultipleFiles(e.dataTransfer.files);
        }
      });

      bulkFileInput.addEventListener("change", e => {
        if (e.target.files?.length) {
          handleMultipleFiles(e.target.files);
        }
      });

      document.getElementById("bulk-skip-duplicates").addEventListener("change", renderBulkUploadUI);

      document.getElementById("btn-clear-files").addEventListener("click", () => {
        state.uploadedFiles = [];
        document.getElementById("bulk-error").textContent = "";
        renderBulkUploadUI();
      });

      document.getElementById("btn-import-parsed").addEventListener("click", () => {
        const { previewRows } = computePreviewStats();
        if (previewRows.length === 0) return;

        const fileCount = state.uploadedFiles.length;
        const now = Date.now();
        const newEntries = previewRows.map((item, idx) => ({
          id: `custom-bulk-${now}-${idx}`,
          endpoint: item.endpoint,
          dc: item.dc,
          namespace: item.namespace,
          endpoints: item.endpoints,
          observation: item.observation,
          isCustom: true
        }));

        saveCustomEntries([...newEntries, ...state.customEntries]);
        state.highlightedId = newEntries[0].id;
        state.uploadedFiles = [];
        renderBulkUploadUI();
        refreshStatsAndNamespaces();
        renderResults();

        showToast(`Imported ${newEntries.length} endpoint${newEntries.length === 1 ? "" : "s"} from ${fileCount} file${fileCount === 1 ? "" : "s"}`);
      });

      function triggerTemplateDownload(filename, content, mimeType) {
        const blob = new Blob([content], { type: mimeType });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = filename;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
      }

      document.getElementById("btn-sample-csv").addEventListener("click", () => {
        const sampleCsv = [
          "Service / Endpoint,Datacenter,Namespace,IP Address : Port(s),Observation",
          "hss-fe-0,MAIN DC,diameter,10.244.31.10:3868 | 10.244.31.10:3869,HSS Diameter front-end pod",
          "sbc-core-0,MP MINI DC,bnode,10.244.32.15:5060,Core SIP border controller",
          "dns-enum-0,CG MINI DC,enum,10.244.33.20:53,ENUM DNS resolver pod"
        ].join("\n");
        triggerTemplateDownload("sample-dc-endpoints.csv", sampleCsv, "text/csv;charset=utf-8;");
      });

      document.getElementById("btn-sample-kubectl").addEventListener("click", () => {
        const sampleKubectl = [
          "NAMESPACE   NAME              ENDPOINTS                             AGE",
          "diameter    dra-router-0      10.244.40.12:3868,10.244.40.13:3868   12d",
          "bnode       pcscf-ext-0       10.244.41.25:5060                     5d",
          "mrf         mrf-transcoder    <none>                                2d"
        ].join("\n");
        triggerTemplateDownload("sample-kubectl-endpoints.txt", sampleKubectl, "text/plain;charset=utf-8;");
      });

      // Add Form Submit
      const addForm = document.getElementById("add-endpoint-form");
      const addError = document.getElementById("add-form-error");

      addForm.addEventListener("submit", e => {
        e.preventDefault();
        addError.textContent = "";

        const nodeName = document.getElementById("new-node-name").value.trim();
        const ipRaw = document.getElementById("new-ip-ports").value.trim();
        const dcVal = document.getElementById("new-dc-select").value;
        const nsVal = document.getElementById("new-namespace").value.trim() || "default";
        const obsVal = document.getElementById("new-observation").value.trim();

        if (!nodeName) {
          addError.textContent = "Please enter a Service / Node Name.";
          return;
        }

        const parsedIps = ipRaw
          ? ipRaw.split(/[\s,]+/).map(s => s.trim()).filter(Boolean)
          : [];

        const newRecord = {
          id: "custom-" + Date.now(),
          endpoint: nodeName,
          dc: dcVal,
          namespace: nsVal,
          endpoints: parsedIps,
          observation: obsVal || (parsedIps.length > 0 ? "User-added custom endpoint" : "No endpoint IP returned ()"),
          isCustom: true
        };

        saveCustomEntries([newRecord, ...state.customEntries]);
        state.highlightedId = newRecord.id;
        addForm.reset();
        refreshStatsAndNamespaces();
        renderResults();

        showToast(`Added "${nodeName}" (${dcVal})`, "Search Now", () => {
          quickSearchValue(nodeName);
        });
      });

      // Datacenter Filter Tabs
      document.querySelectorAll(".dc-tab").forEach(btn => {
        btn.addEventListener("click", () => {
          state.dc = btn.dataset.dc;
          updateDcTabUI();
          renderResults();
        });
      });

      // Namespace & Status Dropdowns
      document.getElementById("filter-namespace").addEventListener("change", e => {
        state.namespace = e.target.value;
        renderResults();
      });

      document.getElementById("filter-status").addEventListener("change", e => {
        state.status = e.target.value;
        renderResults();
      });

      // View Switcher
      document.querySelectorAll(".view-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          state.viewMode = btn.dataset.view;
          document.querySelectorAll(".view-btn").forEach(b => b.classList.remove("active"));
          btn.classList.add("active");
          renderResults();
        });
      });

      // Reset All
      document.getElementById("btn-reset-all").addEventListener("click", () => {
        state.query = "";
        state.direction = "auto";
        state.dc = "ALL";
        state.namespace = "ALL";
        state.status = "ALL";

        searchInput.value = "";
        clearBtn.classList.add("hidden");
        document.querySelectorAll(".dir-btn").forEach(b => b.classList.toggle("active", b.dataset.dir === "auto"));
        updateDcTabUI();
        document.getElementById("filter-namespace").value = "ALL";
        document.getElementById("filter-status").value = "ALL";
        renderResults();
      });

      // CSV Export & Theme Toggle
      document.getElementById("btn-export-csv").addEventListener("click", exportFilteredCsv);
      document.getElementById("btn-theme-toggle").addEventListener("click", () => {
        const nextTheme = document.documentElement.classList.contains("dark") ? "light" : "dark";
        applyTheme(nextTheme);
      });
    });
  </script>
</body>
</html>
