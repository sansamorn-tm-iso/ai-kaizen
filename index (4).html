<!doctype html>
<html lang="th">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>AI Kaizen Executive Dashboard 2569 | Thammasorn Group (DOS)</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+Thai:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@500;600;700&display=swap" rel="stylesheet">
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js" defer></script>
  <style>
    :root {
      --bg: #f1f5f9;
      --surface: #ffffff;
      --surface-alt: #f8fafc;
      --border: #e2e8f0;
      --ink: #0f172a;
      --muted: #64748b;
      --brand: #0f4c81;
      --brand-light: #e0eef9;
      --brand-ink: #ffffff;
      --accent: #0d9488;
      --accent-light: #ccfbf1;
      --success: #059669;
      --success-bg: #d1fae5;
      --warning: #d97706;
      --warning-bg: #fef3c7;
      --danger: #dc2626;
      --danger-bg: #fee2e2;
      --radius: 12px;
      --shadow: 0 1px 3px rgba(15, 23, 42, 0.06), 0 1px 2px rgba(15, 23, 42, 0.04);
      --font: "Noto Sans Thai", "Plus Jakarta Sans", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: var(--font);
      color: var(--ink);
      background: var(--bg);
      line-height: 1.5;
      -webkit-font-smoothing: antialiased;
    }

    /* Top Executive Header */
    .topbar {
      background: linear-gradient(135deg, #0b3559 0%, #0f4c81 60%, #115e7c 100%);
      color: #ffffff;
      padding: 20px 24px;
      border-bottom: 1px solid rgba(255, 255, 255, 0.12);
    }
    .topbar-inner {
      max-width: 1280px;
      margin: 0 auto;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
    }
    .brand-block { display: flex; flex-direction: column; gap: 4px; }
    .brand-eyebrow {
      font-size: 12px;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: #93c5fd;
    }
    .brand-title {
      margin: 0;
      font-size: clamp(20px, 2.5vw, 26px);
      font-weight: 700;
      line-height: 1.25;
    }
    .brand-sub {
      margin: 0;
      font-size: 13px;
      color: #cbd5e1;
    }
    .header-meta {
      display: flex;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
    }
    .meta-pill {
      background: rgba(255, 255, 255, 0.12);
      border: 1px solid rgba(255, 255, 255, 0.2);
      padding: 6px 12px;
      border-radius: 999px;
      font-size: 12px;
      font-weight: 500;
      color: #f8fafc;
    }

    /* Main Container */
    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 20px 24px 48px;
      display: flex;
      flex-direction: column;
      gap: 20px;
    }

    /* Filter Bar */
    .filter-bar {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 14px 16px;
      display: flex;
      flex-wrap: wrap;
      align-items: flex-end;
      gap: 12px;
    }
    .filter-group {
      display: flex;
      flex-direction: column;
      gap: 4px;
      flex: 1 1 160px;
      min-width: 140px;
    }
    .filter-group label {
      font-size: 12px;
      font-weight: 600;
      color: var(--muted);
    }
    .filter-group select, .search-input {
      font: inherit;
      font-size: 13px;
      padding: 8px 10px;
      border: 1px solid var(--border);
      border-radius: 8px;
      background: var(--surface-alt);
      color: var(--ink);
      width: 100%;
      transition: border-color 0.15s, box-shadow 0.15s;
    }
    .filter-group select:focus, .search-input:focus {
      outline: none;
      border-color: var(--brand);
      box-shadow: 0 0 0 3px rgba(15, 76, 129, 0.15);
      background: #ffffff;
    }
    .btn {
      font: inherit;
      font-size: 13px;
      font-weight: 600;
      padding: 8px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--ink);
      cursor: pointer;
      transition: background 0.15s, border-color 0.15s, transform 0.1s;
      white-space: nowrap;
    }
    .btn:hover { background: var(--surface-alt); border-color: #cbd5e1; }
    .btn:active { transform: translateY(1px); }
    .btn:focus-visible { outline: 2px solid var(--brand); outline-offset: 2px; }

    /* KPI Grid */
    .kpi-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
      gap: 16px;
    }
    .kpi-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 18px 20px;
      display: flex;
      flex-direction: column;
      gap: 6px;
      position: relative;
      overflow: hidden;
    }
    .kpi-card::before {
      content: "";
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 3px;
      background: var(--brand);
    }
    .kpi-card.teal::before { background: var(--accent); }
    .kpi-card.green::before { background: var(--success); }
    .kpi-card.amber::before { background: var(--warning); }
    .kpi-label {
      font-size: 13px;
      font-weight: 600;
      color: var(--muted);
    }
    .kpi-value {
      font-size: 28px;
      font-weight: 700;
      color: var(--ink);
      line-height: 1.2;
      font-variant-numeric: tabular-nums;
    }
    .kpi-sub {
      font-size: 12px;
      color: var(--muted);
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }
    .badge {
      display: inline-flex;
      align-items: center;
      padding: 2px 8px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 600;
    }
    .badge-success { background: var(--success-bg); color: var(--success); }
    .badge-warning { background: var(--warning-bg); color: var(--warning); }
    .badge-danger { background: var(--danger-bg); color: var(--danger); }
    .badge-brand { background: var(--brand-light); color: var(--brand); }
    .badge-teal { background: var(--accent-light); color: var(--accent); }

    /* Tabs */
    .tabs-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      border-bottom: 1px solid var(--border);
      padding-bottom: 12px;
    }
    .tab-btn {
      font: inherit;
      font-size: 14px;
      font-weight: 600;
      padding: 9px 16px;
      border-radius: 8px;
      border: 1px solid transparent;
      background: transparent;
      color: var(--muted);
      cursor: pointer;
      transition: all 0.15s;
    }
    .tab-btn:hover { color: var(--ink); background: rgba(15, 23, 42, 0.04); }
    .tab-btn.active {
      background: var(--brand);
      color: var(--brand-ink);
      box-shadow: 0 1px 2px rgba(15, 76, 129, 0.25);
    }
    .tab-btn:focus-visible { outline: 2px solid var(--brand); outline-offset: 2px; }

    .tab-panel { display: none; flex-direction: column; gap: 20px; }
    .tab-panel.active { display: flex; }

    /* Charts Grid */
    .chart-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
      gap: 16px;
    }
    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: var(--radius);
      box-shadow: var(--shadow);
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }
    .card.span-2 { grid-column: 1 / -1; }
    @media (min-width: 960px) {
      .chart-grid-2col {
        display: grid;
        grid-template-columns: 1.4fr 1fr;
        gap: 16px;
      }
    }
    @media (max-width: 959px) {
      .chart-grid-2col {
        display: flex;
        flex-direction: column;
        gap: 16px;
      }
    }
    .card-header {
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      gap: 12px;
      flex-wrap: wrap;
    }
    .card-title {
      margin: 0;
      font-size: 16px;
      font-weight: 700;
      color: var(--ink);
    }
    .card-subtitle {
      margin: 2px 0 0;
      font-size: 12px;
      color: var(--muted);
    }
    .chart-wrap {
      position: relative;
      height: 290px;
      width: 100%;
    }
    .chart-wrap.tall { height: 340px; }

    /* Tables */
    .table-controls {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: space-between;
    }
    .table-wrap {
      overflow-x: auto;
      border: 1px solid var(--border);
      border-radius: 8px;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 13px;
      text-align: left;
    }
    thead th {
      background: var(--surface-alt);
      color: var(--muted);
      font-weight: 600;
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      white-space: nowrap;
    }
    tbody td {
      padding: 10px 12px;
      border-bottom: 1px solid var(--border);
      vertical-align: middle;
    }
    tbody tr:last-child td { border-bottom: none; }
    tbody tr:hover { background: #f8fafc; }
    .num {
      text-align: right;
      font-variant-numeric: tabular-nums;
      white-space: nowrap;
    }
    .progress-bar-bg {
      width: 100%;
      min-width: 80px;
      height: 8px;
      background: #e2e8f0;
      border-radius: 999px;
      overflow: hidden;
    }
    .progress-bar-fill {
      height: 100%;
      background: var(--accent);
      border-radius: 999px;
    }
    .progress-bar-fill.high { background: var(--success); }
    .progress-bar-fill.low { background: var(--warning); }

    .empty-state {
      padding: 36px 16px;
      text-align: center;
      color: var(--muted);
      font-size: 14px;
      background: var(--surface-alt);
      border-radius: 8px;
      border: 1px dashed var(--border);
    }

    .fallback-bars {
      display: flex;
      flex-direction: column;
      gap: 8px;
      padding: 8px 0;
    }
    .fallback-row {
      display: grid;
      grid-template-columns: 140px 1fr 56px;
      align-items: center;
      gap: 10px;
      font-size: 12px;
    }
    .fallback-track {
      height: 12px;
      background: #e2e8f0;
      border-radius: 6px;
      overflow: hidden;
    }
    .fallback-fill {
      height: 100%;
      background: var(--brand);
    }

    .footer-note {
      font-size: 12px;
      color: var(--muted);
      text-align: center;
      padding-top: 8px;
    }

    @media (max-width: 640px) {
      .container { padding: 14px; }
      .topbar { padding: 16px 14px; }
      .kpi-value { font-size: 24px; }
      .chart-grid { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>
  <header class="topbar">
    <div class="topbar-inner">
      <div class="brand-block">
        <span class="brand-eyebrow">Executive Summary Dashboard • ปีงบประมาณ 2569 (2026)</span>
        <h1 class="brand-title">รายงานผลการดำเนินงานโครงการ AI Kaizen</h1>
        <p class="brand-sub">บริษัท ธรรมสรณ์ จำกัด และบริษัทในเครือ (ข้อมูลสะสมเดือน มกราคม – พฤศจิกายน 2569)</p>
      </div>
      <div class="header-meta">
        <span class="meta-pill" id="meta-scope">ทั้งหมด 1,192 เรื่อง</span>
        <span class="meta-pill">อัปเดตล่าสุด: พ.ย. 2569</span>
      </div>
    </div>
  </header>

  <main class="container">
    <!-- Global Filters -->
    <section class="filter-bar" aria-label="ตัวกรองข้อมูล">
      <div class="filter-group">
        <label for="f-month">เดือนที่เสนอ</label>
        <select id="f-month">
          <option value="all">ทุกเดือน (ม.ค. – พ.ย.)</option>
        </select>
      </div>
      <div class="filter-group">
        <label for="f-company">บริษัท / สำนัก</label>
        <select id="f-company">
          <option value="all">ทุกบริษัท / สำนัก</option>
        </select>
      </div>
      <div class="filter-group">
        <label for="f-status">สถานะการพิจารณา</label>
        <select id="f-status">
          <option value="all">ทุกสถานะ</option>
        </select>
      </div>
      <div class="filter-group">
        <label for="f-abbr">ด้านที่ปรับปรุง (Q/D/C/E/S)</label>
        <select id="f-abbr">
          <option value="all">ทุกด้าน</option>
          <option value="D">D : ลดเวลา / ขั้นตอน / ส่งมอบ</option>
          <option value="Q">Q : คุณภาพสินค้า / บริการ</option>
          <option value="C">C : ลดต้นทุน / ค่าใช้จ่าย</option>
          <option value="E">E : สภาพการทำงาน / 5ส.</option>
          <option value="S">S : ความปลอดภัย</option>
        </select>
      </div>
      <button type="button" class="btn" id="btn-reset">ล้างตัวกรอง</button>
    </section>

    <!-- KPI Row -->
    <section class="kpi-grid" aria-label="ตัวชี้วัดหลัก">
      <article class="kpi-card">
        <span class="kpi-label">จำนวนข้อเสนอทั้งหมด</span>
        <span class="kpi-value" id="kpi-total">-</span>
        <span class="kpi-sub" id="kpi-total-sub">-</span>
      </article>
      <article class="kpi-card green">
        <span class="kpi-label">ปฏิบัติสำเร็จ / ให้รางวัลแล้ว</span>
        <span class="kpi-value" id="kpi-awarded">-</span>
        <span class="kpi-sub" id="kpi-awarded-sub">-</span>
      </article>
      <article class="kpi-card teal">
        <span class="kpi-label">ผู้ร่วมเสนอโครงการ</span>
        <span class="kpi-value" id="kpi-participants">-</span>
        <span class="kpi-sub" id="kpi-participants-sub">-</span>
      </article>
      <article class="kpi-card amber">
        <span class="kpi-label">เวลาที่ลดได้ (ต่อครั้ง)</span>
        <span class="kpi-value" id="kpi-time">-</span>
        <span class="kpi-sub" id="kpi-time-sub">-</span>
      </article>
      <article class="kpi-card green">
        <span class="kpi-label">มูลค่าที่ลดได้ (บาท)</span>
        <span class="kpi-value" id="kpi-cost">-</span>
        <span class="kpi-sub" id="kpi-cost-sub">-</span>
      </article>
    </section>

    <!-- View Tabs -->
    <nav class="tabs-bar" role="tablist" aria-label="มุมมองรายงาน">
      <button type="button" class="tab-btn active" role="tab" aria-selected="true" data-tab="overview">ภาพรวมผู้บริหาร</button>
      <button type="button" class="tab-btn" role="tab" aria-selected="false" data-tab="participation">การมีส่วนร่วม &amp; KPI ส่วนผลิต</button>
      <button type="button" class="tab-btn" role="tab" aria-selected="false" data-tab="projects">โครงการเด่น &amp; ผลลัพธ์สำคัญ</button>
    </nav>

    <!-- Tab 1: Executive Overview -->
    <section id="tab-overview" class="tab-panel active">
      <div class="chart-grid-2col">
        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">แนวโน้มการส่งข้อเสนอ AI Kaizen รายเดือน (ม.ค. – พ.ย. 2569)</h2>
              <p class="card-subtitle">แยกตามสถานะ: ให้รางวัลแล้ว / รับข้อเสนอ (รอดำเนินการ) / ไม่รับข้อเสนอ</p>
            </div>
          </div>
          <div class="chart-wrap" id="wrap-monthly">
            <canvas id="chart-monthly"></canvas>
          </div>
        </div>

        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">10 อันดับหน่วยงานที่ส่งข้อเสนอสูงสุด</h2>
              <p class="card-subtitle">นับตามจำนวนเรื่องที่เสนอในระบบ (ตามตัวกรองที่เลือก)</p>
            </div>
          </div>
          <div class="chart-wrap" id="wrap-depts">
            <canvas id="chart-depts"></canvas>
          </div>
        </div>
      </div>

      <div class="chart-grid">
        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">สัดส่วนตามด้านที่ปรับปรุง (Q / D / C / E / S)</h2>
              <p class="card-subtitle">จำแนกตามหมวดหมู่ผลลัพธ์ของข้อเสนอ</p>
            </div>
          </div>
          <div class="chart-wrap" id="wrap-abbr">
            <canvas id="chart-abbr"></canvas>
          </div>
        </div>

        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">เครื่องมือ AI และประเภทข้อเสนอ</h2>
              <p class="card-subtitle">เปรียบเทียบการใช้ AI ทั่วไป, Gemini Enterprise และหมวด Kaizen</p>
            </div>
          </div>
          <div class="chart-wrap" id="wrap-tools">
            <canvas id="chart-tools"></canvas>
          </div>
        </div>
      </div>

      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">ทำเนียบผู้เสนอผลงานสูงสุด (Top 10 Contributors)</h2>
            <p class="card-subtitle">เรียงตามจำนวนข้อเสนอทั้งหมด และแสดงจำนวนเรื่องที่ได้รับรางวัลแล้ว</p>
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>อันดับ</th>
                <th>ชื่อ - สกุล</th>
                <th>หน่วยงาน</th>
                <th class="num">ส่งทั้งหมด (เรื่อง)</th>
                <th class="num">ให้รางวัลแล้ว (เรื่อง)</th>
                <th class="num">อัตราสำเร็จ</th>
              </tr>
            </thead>
            <tbody id="tbody-top-proposers"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- Tab 2: Participation & Production KPI -->
    <section id="tab-participation" class="tab-panel">
      <div class="chart-grid-2col">
        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">อัตราการมีส่วนร่วมรายแผนก (% Participation)</h2>
              <p class="card-subtitle">จากตารางนับคนร่วม (รวม 133 คน จากพนักงาน 818 คน = 16.26%)</p>
            </div>
            <input type="search" id="search-part" class="search-input" style="max-width:240px" placeholder="ค้นหาชื่อแผนก...">
          </div>
          <div class="table-wrap" style="max-height:420px; overflow-y:auto;">
            <table>
              <thead>
                <tr>
                  <th>แผนก / หน่วยงาน</th>
                  <th class="num">พนักงาน</th>
                  <th class="num">ผู้ร่วมเสนอ</th>
                  <th style="min-width:120px">อัตราการมีส่วนร่วม (%)</th>
                </tr>
              </thead>
              <tbody id="tbody-participation"></tbody>
            </table>
          </div>
        </div>

        <div class="card">
          <div class="card-header">
            <div>
              <h2 class="card-title">ติดตาม KPI ส่วนผลิต (เป้า 1 เรื่อง/เดือน/หน่วยงาน)</h2>
              <p class="card-subtitle">สรุปผลงานส่วนผลิต 17 หน่วยงาน (ส่งรวม 457 เรื่อง เทียบเป้า 11 เดือน)</p>
            </div>
          </div>
          <div class="table-wrap" style="max-height:420px; overflow-y:auto;">
            <table>
              <thead>
                <tr>
                  <th>หน่วยงานผลิต</th>
                  <th class="num">เป้า (เรื่อง)</th>
                  <th class="num">ส่งจริง</th>
                  <th style="min-width:110px">% เทียบเป้า</th>
                </tr>
              </thead>
              <tbody id="tbody-prod-kpi"></tbody>
            </table>
          </div>
        </div>
      </div>
    </section>

    <!-- Tab 3: High-Impact Projects -->
    <section id="tab-projects" class="tab-panel">
      <div class="card">
        <div class="card-header">
          <div>
            <h2 class="card-title">โครงการเด่นและผลลัพธ์สำคัญ (High-Impact &amp; Highlights)</h2>
            <p class="card-subtitle">รวบรวมโครงการที่ลดต้นทุนเป็นตัวเงิน โครงการลดเวลาสูงสุด และตัวอย่างผลงานเด่นจากหลากหลายหน่วยงาน (60 โครงการ)</p>
          </div>
          <div class="table-controls">
            <input type="search" id="search-projects" class="search-input" style="width:260px" placeholder="ค้นหาชื่อเรื่อง, เลขที่เอกสาร, ผู้เสนอ...">
          </div>
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>เลขที่เอกสาร</th>
                <th>เดือน</th>
                <th>ชื่อเรื่อง</th>
                <th>ด้าน</th>
                <th class="num">ปริมาณที่ลดได้</th>
                <th>ผู้เสนอ</th>
                <th>หน่วยงาน</th>
                <th>สถานะ</th>
              </tr>
            </thead>
            <tbody id="tbody-notable"></tbody>
          </table>
        </div>
      </div>
    </section>

    <p class="footer-note">แหล่งข้อมูล: รายงาน AI-Kizen กราฟ 2569.xlsx (Sheet: DATA, นับคนร่วม, กราฟ, กราฟAIผลิต69) • สร้างเพื่อการนำเสนอผู้บริหาร บริษัท ธรรมสรณ์ จำกัด</p>
  </main>

  <script id="app-data" type="application/json">{"lookups": {"companies": ["AC : สำนักบัญชี - การเงิน", "CE : สำนักบริหารกลาง", "RP : บริษัท เรโปร เฮ้าส์ จำกัด", "SWA : บริษัท สยามเวสท์ แมนเนจเม้น คอนซัลแทนท์ (เอเชี่ยน) จำกัด", "TE : บริษัท ธรรมสรณ์ เอ็นจิเนียริ่ง จำกัด", "TM : บริษัท ธรรมสรณ์ จำกัด"], "cats": ["AI 1 : ใช้ AI มาช่วยในการทำงาน (AI ทั่วไป)", "AI 2 : ใช้ AI มาช่วยในการทำงาน (Gemini Enterprise)", "AI : ใช้ AI มาช่วยในการทำงาน", "C : ลดต้นทุน / ค่าใช้จ่าย", "D : การจัดส่ง / ส่งมอบ / ลดเวลา /ลดขั้นตอน", "E : สร้างสภาพการทำงาน / 5ส.", "Q : คุณภาพสินค้า / บริการ", "S : ความปลอดภัย / ลดอุบัติเหตุ"], "units": ["%", "นาที/ครั้ง", "นาที/วัน", "นาที/เดือน", "บาท/ครั้ง", "บาท/เดือน"], "depts": ["(1003) ส่วนบัญชีทั่วไป", "(1004) ส่วนบัญชีต้นทุน", "(1008) แผนกธุรการขายกลาง", "(1012) ส่วนบริหารสำนักงาน", "(1018) ส่วน TQM และพัฒนาพนักงาน", "(1021) ส่วนกิจการผลิตภัณฑ์ Lite Tite", "(1023) ส่วนกิจการผลิตภัณฑ์ Lynn", "(1066) ส่วนผลิตภัณฑ์ปั้มน้ำอาคารสูง", "(1074) ส่วนงาน Allkons", "(1080) ส่วน Public Relation and Event Exhibition", "(1101) แผนกผลิตถัง PE", "(1102) แผนก Injection", "(1103) ส่วน โรงBlow", "(1104) แผนกไฟเบอร์กลาส", "(1105) ส่วนควบคุมคุณภาพ", "(1106) แผนกวิจัย \u0026 พัฒนาโรงงาน", "(1107) แผนกคลังสินค้าสำเร็จรูป", "(1108) แผนกจัดส่ง", "(1110) ส่วนวางแผนการผลิต และ ธุรการผลิต", "(1111) แผนก TQM/ISO", "(1113) ส่วน Service Solution", "(1115) ส่วนงาน Recycle", "(1116) ส่วนคลังวัตถุดิบ/กระทุ่มแบน", "(1117) ส่วนสารสนเทศ", "(1120) ส่วนบุคคลและธุรการโรงงาน", "(1121) ส่วนทรัพยากรบุคคล/กระทุ่มแบน", "(1124) โรงงานขอนแก่น (1)", "(1127) โรงงานอุบลฯ", "(1129) โรงงานหาดใหญ่", "(1130) โรงงานขอนแก่น (2)", "(1136) ส่วนบริหารโรงงาน (Repro)-LYNN", "(1137) หน่วยงานความปลอดภัย", "(1139) ประตูหน้าต่าง (ติดตั้ง)-LYNN", "(7001) SWA (ASIAN)"], "statuses": ["รับข้อเสนอ", "ให้รางวัลแล้ว", "ไม่รับข้อเสนอ"], "proposers": ["OHN MAR LWIN _", "SHWE LIN _", "ZAW PHYO WAI _", "กรรณิการ์ บุญมาก", "กรรณิการ์ มาหา", "กฤษฎี ทวีรัตน์", "กัลยกร ฟักฉิม", "กัลยาณี รสทะสา", "กานดา รอดเชื้อจีน", "กิตติภณ กลิ่นสุวรรณ", "กิติศักดิ์ จิตรประยูร", "จันทราภรณ์ วงอนุ", "จันทร์ฉาย แสนใจบาล", "จารุวรรณ รักณรงค์", "จิดาภา บุญจรัส", "จิตรภานุ พันพลู", "จิรรัตน์ แก้วงาม", "จิราวรรณ บัวคลัง", "จุฑามณี วิมูลชาติ", "จุฑารัตน์ วงคำจันทร์", "จุรีภรณ์ แสงศิลา", "ชญาน์ภักดิ์ ป้องกัน", "ชนาภัทร พุ่มพันธุ์", "ชัญญานุช ณ วิจิตร", "ชัยพิชิต เหนือทอง", "ชุติพงษ์ เกตุทิม", "ณรงค์พันธ์ โพธิ์ถนอม", "ณัฐชยา ผลวัฒนะ", "ณัฐชยา มารุ่งเรือง", "ณัฐชุดา หวังอนันต์สุขดี", "ณัฐพล ฐิติอมรรัตน์", "ณัฐพล หุ่นภู", "ถนัดชัย ชัยชิต", "ทศพล รุ่งดำรงเกียรติ", "ทัศวรรณ พิมพ์ประจง", "ทิพย์สุคนธ์ มยุรา", "ธนกฤต สาริกา", "ธนบดี หอมเกษร", "ธนันชัย ทองชุม", "ธนาวุฒิ เรืองศรี", "ธรรมพงษ์ วิโรจน์แดนไทย", "ธาดา ศรีกุลวงษ์", "ธีรพงษ์ ชะนะเพีย", "ธีรภัทร์ ปันนาผล", "ธีระศักดิ์ พุ่มหริ่ง", "นภสร แก้วส่องศึก", "นภาพร เมรัตน์", "นฤมล นพคุณ", "นฤมล บุญรุ่งศิริธร", "นันทภพ สุภากรณ์", "นิณัชดา บุญหนุน", "นิรัญญา ปังเอี้ยน", "น้ำผึ้ง บุตรสีวงษ์", "น้ำฝน ตาแก้ว", "น้ำฝน เถาว์มูล", "ปนัสญา หงษ์เวียงจันทร์", "ประณาภรณ์ ต่อพันธ์", "ปาน คำแสง", "ปิยอนันต์ พิมพ์ประจง", "ปิยะพงษ์ เนียมอุ่ม", "ผกามาศ จันทร์ชิดฟ้า", "พงศกร ฮะบุญมี", "พนิดา มัทธะปะนัง", "พรรณชนก หวานมณี", "พรรณทิวา เจริญทองศรีวิไล", "พรเทพ อยู่คำ", "พัชราพร อรุณไพจิตร", "พัณณิตา สีใส", "พิชามญชุ์ คำไข", "พีระพล เทพสมุทร", "ภานุพงษ์ สวัสดิ์รุ่ง", "ภูมิรัตน์ เชื้อทอง", "ภูษณิศา กรภัทรพิชิต", "มณเฑียร บุญมาสุวราญ", "มินตรา คำสาแก้ว", "รจนา มุ่งสุเพ็ง", "รติกร หมวกอินทร์", "รัชตวรรณ วงศ์โพธิสาร", "รัตนชัย ชรากลาง", "รัตนพร มีบุญมา", "รินรดา งามวิลัย", "ร่มฉัตร บัวบาน", "ฤทัยกานต์ บุญจรัส", "ลัดดาวัลย์ แก้วอุทัศน์", "ลิขิต วรรณชาติ", "วริสรา จักรเสน", "วิจิตตรา อินอ่อน", "วิภาพร เอี่ยมละออ", "วิลาวรรณ ศิลาคม", "วีรยุทธ คล่องแคล่ว", "วีระ เคียนพรมราช", "วีระยุทธ คิดประเสริฐ", "ศรายุทธ ลือดารา", "ศราวุธ ดอกกุลบุตร", "ศิวดล อินทร์นอก", "สยมภู อินทฤทธิ์", "สัณห์สมร ต้อสอ", "สุจริต เหลาเกิ้ม", "สุดาลักษ์ เทือกเพีย", "สุพรรษา รวมศักดิ์", "สุพัตรา วรุณธรรม", "สุภัสสรา สุวรรณบล", "สุภาพร หมายมุ่ง", "สุลินฑา ศรีลาคำ", "สุวนัน พิมพาทอง", "หทัยกานต์ พันโคตร", "อรดา แก้วหาญ", "อรรคนิค เมฆสุวรรณ์", "อรรณพ ไชยศรี", "อารีย์รัตน์ ทองสันต์", "อำพล สมเพชร", "อุกฤษ วงษ์สำราญ", "อุไรวรรณ กมลเลิศ", "เกษมสันต์ วังเย็น", "เกษร พานศรี", "เบญจมาพร อังดา", "เพ็ญภัค วันทา", "เสาวณีย์ ชูเย็น", "แพรวพรรณ ปิยวัชรเดช", "ไพสิทธิ์ เตชะเลิศมงคล", "ไอลวิน คนลำ"], "abbrs": ["D", "Q", "C", "E", "S"]}, "records": [[1, 5, 2, 1, 80, 0, 89, 12, 0], [1, 5, 2, 1, 40, 0, 41, 29, 0], [1, 5, 2, 0, 120, 1, 72, 8, 0], [1, 5, 2, 0, 30, 1, 6, 22, 0], [1, 5, 2, 0, 52, 1, 7, 17, 0], [1, 5, 2, 1, 100, 0, 29, 15, 1], [1, 5, 2, 1, 100, 0, 29, 15, 1], [1, 5, 2, 0, 10, 1, 27, 17, 1], [1, 5, 2, 0, 10, 1, 103, 17, 1], [1, 5, 2, 0, 15, 1, 103, 17, 1], [1, 5, 2, 0, 20, 1, 83, 26, 1], [1, 5, 5, 3, 100, 0, 17, 18, 1], [1, 5, 2, 0, 20, 1, 63, 3, 1], [1, 3, 2, 0, 100, 1, 99, 33, 1], [1, 5, 2, 0, 20, 1, 119, 23, 1], [1, 5, 2, 0, 15, 1, 66, 4, 1], [1, 5, 2, 0, 20, 1, 66, 4, 1], [1, 5, 2, 0, 20, 1, 66, 4, 1], [1, 5, 2, 0, 20, 1, 66, 4, 1], [1, 5, 2, 0, 20, 1, 66, 4, 1], [1, 5, 2, 0, 30, 1, 23, 24, 1], [1, 5, 2, 0, 20, 1, 66, 4, 1], [1, 5, 2, 0, 30, 1, 66, 4, 1], [1, 5, 2, 2, 1000000, 4, 9, 31, 1], [1, 5, 2, 1, 100, 0, 29, 15, 1], [1, 5, 2, 0, 40, 1, 46, 25, 1], [1, 5, 2, 0, 20, 1, 96, 19, 1], [1, 5, 2, 0, 20, 1, 46, 25, 1], [1, 5, 2, 0, 10, 1, 96, 19, 1], [1, 5, 2, 0, 5, 1, 96, 19, 1], [1, 5, 2, 0, 5, 1, 96, 19, 1], [1, 5, 2, 0, 10, 1, 96, 19, 1], [1, 5, 2, 0, 15, 1, 96, 19, 1], [1, 5, 2, 0, 15, 1, 96, 19, 1], [1, 5, 2, 1, 100, 0, 14, 17, 1], [1, 5, 2, 0, 20, 1, 96, 19, 1], [1, 5, 2, 0, 10, 1, 96, 19, 1], [1, 5, 2, 0, 20, 1, 96, 19, 1], [1, 5, 2, 0, 15, 1, 96, 19, 1], [1, 5, 2, 0, 15, 1, 96, 19, 1], [1, 5, 2, 0, 15, 1, 96, 19, 1], [1, 5, 2, 0, 20, 1, 46, 25, 1], [1, 5, 2, 0, 20, 1, 46, 25, 1], [1, 5, 2, 0, 2850, 1, 46, 25, 1], [1, 5, 2, 0, 15, 1, 96, 19, 1], [1, 5, 2, 0, 150, 1, 96, 19, 1], [1, 5, 2, 0, 45, 1, 96, 19, 1], [1, 5, 2, 0, 15, 1, 96, 19, 1], [1, 5, 2, 0, 5, 1, 71, 14, 1], [1, 5, 2, 0, 10, 1, 83, 26, 1], [1, 5, 2, 0, 5, 1, 50, 17, 1], [1, 5, 2, 0, 30, 1, 3, 22, 1], [1, 5, 2, 0, 30, 1, 35, 22, 1], [1, 5, 2, 0, 5, 1, 50, 17, 1], [1, 5, 4, 0, 30, 1, 19, 17, 1], [1, 5, 4, 0, 30, 1, 19, 17, 1], [1, 5, 4, 0, 30, 1, 19, 17, 1], [1, 5, 4, 0, 30, 1, 55, 25, 1], [1, 1, 4, 0, 40, 1, 54, 25, 1], [1, 5, 2, 0, 720, 1, 66, 4, 1], [1, 5, 2, 0, 25, 1, 46, 25, 1], [1, 5, 2, 0, 50, 1, 46, 25, 1], [1, 5, 2, 0, 120, 1, 46, 25, 1], [1, 5, 2, 0, 20, 1, 96, 19, 1], [1, 5, 2, 0, 480, 1, 46, 25, 1], [1, 5, 2, 0, 90, 1, 46, 25, 1], [1, 5, 6, 1, 30, 1, 19, 17, 1], [1, 5, 4, 0, 30, 1, 19, 17, 1], [1, 5, 6, 1, 30, 1, 19, 17, 1], [1, 5, 4, 0, 30, 1, 19, 17, 1], [1, 5, 4, 0, 30, 1, 19, 17, 1], [1, 5, 4, 0, 30, 1, 19, 17, 1], [1, 5, 4, 0, 30, 1, 19, 17, 1], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 6, 1, 30, 1, 19, 17, 2], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 6, 1, 100, 0, 34, 17, 2], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 6, 1, 30, 1, 19, 17, 2], [2, 5, 6, 1, 30, 1, 19, 17, 2], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 4, 0, 30, 1, 19, 17, 2], [2, 5, 2, 2, 800000, 4, 9, 31, 0], [2, 5, 6, 1, 100, 0, 106, 15, 1], [2, 5, 2, 0, 30, 1, 3, 22, 1], [2, 2, 2, 1, 100, 0, 10, 30, 1], [2, 2, 2, 1, 100, 0, 10, 30, 1], [2, 5, 2, 0, 5, 1, 115, 17, 1], [2, 5, 2, 0, 5, 1, 115, 17, 1], [2, 5, 2, 0, 80, 1, 47, 17, 1], [2, 5, 2, 1, 100, 0, 17, 18, 1], [2, 5, 2, 0, 1, 2, 93, 12, 1], [2, 5, 2, 0, 10, 1, 81, 15, 1], [2, 5, 2, 0, 0.1, 1, 81, 15, 1], [2, 5, 4, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 120, 1, 29, 15, 1], [2, 5, 2, 0, 10, 1, 81, 15, 1], [2, 5, 2, 0, 100, 0, 29, 15, 1], [2, 5, 2, 0, 100, 1, 29, 15, 1], [2, 5, 2, 0, 100, 1, 34, 17, 1], [2, 5, 2, 0, 480, 1, 95, 10, 1], [2, 5, 2, 0, 80, 1, 34, 17, 1], [2, 5, 2, 0, 20, 1, 96, 19, 1], [2, 5, 2, 0, 90, 1, 34, 17, 1], [2, 5, 2, 0, 20, 1, 96, 19, 1], [2, 5, 2, 0, 15, 1, 96, 19, 1], [2, 5, 2, 0, 20, 1, 96, 19, 1], [2, 5, 2, 1, 100, 0, 29, 15, 1], [2, 5, 2, 1, 100, 0, 29, 15, 1], [2, 5, 2, 1, 100, 0, 29, 15, 1], [2, 5, 2, 1, 100, 0, 29, 15, 1], [2, 5, 2, 1, 100, 0, 30, 16, 1], [2, 5, 2, 1, 100, 0, 53, 16, 1], [2, 5, 2, 0, 15, 1, 96, 19, 1], [2, 5, 2, 0, 10, 1, 96, 19, 1], [2, 5, 2, 0, 10, 1, 34, 17, 1], [2, 5, 2, 1, 100, 0, 14, 17, 1], [2, 5, 2, 0, 5, 1, 57, 13, 1], [2, 5, 4, 0, 30, 1, 19, 17, 1], [2, 5, 4, 0, 30, 1, 19, 17, 1], [2, 5, 4, 0, 30, 1, 19, 17, 1], [2, 5, 4, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 100, 1, 34, 17, 1], [2, 5, 2, 0, 100, 1, 34, 17, 1], [2, 5, 2, 1, 100, 0, 14, 17, 1], [2, 5, 2, 1, 100, 1, 34, 17, 1], [2, 5, 2, 0, 5, 1, 50, 17, 1], [2, 5, 2, 0, 5, 1, 50, 17, 1], [2, 5, 2, 0, 100, 1, 34, 17, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 90, 1, 34, 17, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 20, 1, 46, 25, 1], [2, 5, 2, 0, 90, 1, 46, 25, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 0, 30, 1, 19, 17, 1], [2, 5, 2, 1, 100, 0, 14, 17, 1], [2, 5, 2, 1, 100, 0, 14, 17, 1], [2, 5, 2, 1, 100, 0, 14, 17, 1], [2, 5, 2, 0, 90, 1, 46, 25, 1], [2, 5, 2, 0, 25, 1, 46, 25, 1], [2, 5, 2, 0, 30, 1, 46, 25, 1], [2, 5, 2, 0, 10, 1, 46, 25, 1], [2, 5, 2, 0, 40, 3, 59, 1, 1], [3, 5, 2, 0, 10, 1, 96, 19, 2], [3, 5, 2, 0, 5, 1, 50, 17, 2], [3, 5, 2, 1, 100, 0, 94, 21, 2], [3, 5, 2, 1, 100, 0, 81, 15, 0], [3, 5, 2, 1, 100, 0, 49, 13, 0], [3, 5, 2, 1, 100, 0, 70, 30, 0], [3, 5, 2, 1, 100, 0, 0, 10, 1], [3, 5, 2, 0, 60, 1, 29, 15, 1], [3, 5, 2, 0, 30, 1, 29, 15, 1], [3, 5, 2, 0, 5, 1, 22, 20, 1], [3, 5, 2, 0, 120, 1, 29, 15, 1], [3, 5, 2, 0, 30, 1, 29, 15, 1], [3, 5, 2, 0, 60, 1, 29, 15, 1], [3, 5, 2, 1, 100, 0, 29, 15, 1], [3, 5, 2, 1, 100, 0, 29, 15, 1], [3, 5, 2, 1, 100, 0, 94, 21, 1], [3, 5, 2, 1, 100, 0, 94, 21, 1], [3, 5, 2, 0, 20, 1, 94, 21, 1], [3, 5, 2, 1, 100, 0, 94, 21, 1], [3, 5, 2, 0, 15, 1, 96, 19, 1], [3, 5, 2, 0, 15, 1, 54, 25, 1], [3, 5, 2, 0, 1320, 1, 11, 20, 1], [3, 5, 2, 0, 940, 1, 11, 20, 1], [3, 5, 2, 1, 100, 0, 114, 16, 1], [3, 5, 2, 0, 30, 1, 66, 4, 1], [3, 5, 2, 0, 10, 1, 1, 12, 1], [3, 5, 2, 0, 15, 1, 80, 18, 1], [3, 5, 2, 1, 100, 0, 81, 15, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 1, 20, 0, 81, 15, 1], [3, 5, 2, 1, 20, 0, 14, 17, 1], [3, 5, 2, 1, 20, 0, 81, 15, 1], [3, 5, 2, 0, 20, 1, 81, 15, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 2, 20, 5, 93, 12, 1], [3, 1, 2, 0, 20, 1, 54, 25, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 1, 20, 0, 14, 17, 1], [3, 5, 2, 1, 20, 0, 14, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 46, 25, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 1, 20, 0, 81, 15, 1], [3, 5, 2, 0, 20, 1, 8, 15, 1], [3, 5, 2, 0, 20, 1, 29, 15, 1], [3, 5, 2, 0, 20, 1, 97, 26, 1], [3, 5, 2, 0, 20, 1, 29, 15, 1], [3, 5, 2, 0, 20, 1, 96, 19, 1], [3, 5, 2, 0, 20, 1, 29, 15, 1], [3, 5, 2, 0, 20, 1, 94, 11, 1], [3, 5, 2, 0, 20, 1, 29, 15, 1], [3, 5, 2, 0, 20, 1, 9, 31, 1], [3, 5, 2, 0, 20, 1, 37, 9, 1], [3, 5, 2, 1, 20, 0, 14, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 29, 15, 1], [3, 5, 2, 0, 20, 1, 29, 15, 1], [3, 5, 2, 0, 20, 1, 29, 15, 1], [3, 5, 2, 0, 20, 1, 96, 19, 1], [3, 5, 2, 0, 20, 1, 96, 19, 1], [3, 5, 2, 0, 20, 1, 96, 19, 1], [3, 5, 2, 0, 20, 1, 29, 15, 1], [3, 5, 2, 1, 20, 0, 14, 17, 1], [3, 5, 2, 0, 20, 1, 83, 26, 1], [3, 5, 2, 0, 20, 1, 60, 18, 1], [3, 5, 2, 0, 20, 1, 60, 18, 1], [3, 5, 2, 0, 20, 1, 34, 17, 1], [3, 5, 2, 0, 20, 1, 34, 17, 1], [3, 5, 2, 1, 20, 0, 86, 25, 1], [3, 2, 2, 0, 20, 1, 107, 6, 1], [3, 5, 2, 0, 20, 1, 98, 26, 1], [3, 5, 2, 0, 20, 1, 66, 4, 1], [3, 5, 2, 0, 20, 1, 46, 25, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 46, 25, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 34, 17, 1], [3, 5, 2, 0, 20, 1, 96, 19, 1], [3, 5, 2, 1, 20, 0, 14, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 46, 25, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 46, 25, 1], [3, 5, 2, 0, 20, 1, 46, 25, 1], [3, 5, 2, 0, 20, 1, 46, 25, 1], [3, 5, 2, 0, 20, 1, 46, 25, 1], [3, 5, 2, 0, 20, 1, 46, 25, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 0, 20, 1, 19, 17, 1], [3, 5, 2, 1, 20, 0, 14, 17, 1], [3, 5, 2, 1, 20, 0, 14, 17, 1], [3, 5, 2, 1, 20, 0, 14, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 0, 2, 0, 20, 1, 64, 1, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 2, 0, 20, 1, 50, 17, 1], [3, 5, 6, 1, 20, 0, 34, 17, 2], [3, 5, 6, 1, 20, 1, 6, 22, 1], [3, 5, 6, 1, 20, 1, 19, 17, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 120, 1, 29, 15, 1], [4, 5, 2, 0, 120, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 30, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 45, 1, 29, 15, 1], [4, 5, 2, 0, 45, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 25, 15, 1], [4, 5, 2, 0, 100, 1, 106, 15, 1], [4, 5, 2, 0, 45, 1, 29, 15, 1], [4, 5, 2, 0, 45, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 1, 100, 0, 20, 16, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 5, 1, 81, 15, 1], [4, 5, 2, 0, 3, 1, 81, 15, 1], [4, 5, 2, 0, 15, 1, 19, 17, 1], [4, 5, 2, 0, 15, 1, 19, 17, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 15, 1, 19, 17, 1], [4, 5, 2, 0, 15, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 60, 1, 34, 17, 1], [4, 5, 2, 0, 180, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 0, 80, 1, 34, 17, 1], [4, 5, 2, 0, 20, 1, 60, 18, 1], [4, 5, 2, 1, 100, 0, 82, 10, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 114, 16, 1], [4, 5, 2, 1, 100, 0, 14, 17, 1], [4, 5, 2, 0, 30, 1, 29, 15, 1], [4, 5, 2, 1, 100, 0, 20, 16, 1], [4, 5, 2, 0, 30, 1, 46, 25, 1], [4, 5, 2, 0, 120, 1, 8, 15, 1], [4, 5, 2, 0, 120, 1, 8, 15, 1], [4, 5, 2, 1, 100, 0, 83, 26, 1], [4, 5, 2, 0, 100, 1, 34, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 1, 2, 0, 20, 1, 54, 25, 1], [4, 5, 2, 1, 100, 0, 14, 17, 1], [4, 5, 2, 1, 100, 0, 14, 17, 1], [4, 5, 2, 1, 100, 0, 14, 17, 1], [4, 5, 2, 1, 100, 0, 14, 17, 1], [4, 5, 2, 0, 30, 1, 55, 25, 1], [4, 5, 2, 0, 30, 3, 96, 19, 1], [4, 5, 2, 1, 100, 0, 20, 16, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 1, 70, 0, 34, 17, 1], [4, 5, 2, 0, 30, 1, 29, 15, 1], [4, 5, 2, 0, 45, 1, 29, 15, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 60, 1, 29, 15, 1], [4, 5, 2, 1, 80, 0, 34, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 1, 100, 0, 20, 16, 1], [4, 5, 2, 1, 100, 0, 14, 17, 1], [4, 5, 2, 0, 25, 1, 46, 25, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 5, 2, 0, 20, 1, 19, 17, 1], [4, 1, 2, 0, 40, 1, 54, 25, 1], [4, 5, 2, 0, 5, 1, 40, 7, 1], [4, 5, 2, 1, 100, 0, 14, 17, 1], [4, 5, 4, 0, 10, 0, 40, 7, 0], [4, 5, 4, 0, 100, 0, 118, 18, 0], [4, 5, 4, 0, 90, 0, 50, 17, 1], [4, 5, 3, 2, 150, 4, 93, 12, 1], [4, 5, 6, 1, 100, 0, 34, 17, 1], [4, 5, 6, 1, 90, 0, 34, 17, 1], [4, 5, 4, 0, 90, 0, 34, 17, 1], [4, 5, 4, 0, 80, 0, 34, 17, 1], [4, 5, 6, 1, 100, 0, 34, 17, 1], [4, 5, 7, 4, 90, 0, 34, 17, 1], [4, 5, 7, 4, 90, 0, 34, 17, 1], [4, 5, 4, 0, 60, 2, 40, 7, 1], [5, 5, 4, 0, 30, 1, 55, 25, 1], [5, 5, 2, 0, 60, 1, 29, 15, 2], [5, 5, 2, 0, 60, 1, 29, 15, 2], [5, 5, 2, 0, 60, 1, 29, 15, 2], [5, 5, 2, 0, 60, 1, 29, 15, 2], [5, 5, 2, 0, 60, 1, 29, 15, 2], [5, 5, 2, 0, 60, 1, 29, 15, 2], [5, 5, 2, 0, 60, 1, 29, 15, 2], [5, 5, 2, 0, 1, 1, 35, 22, 2], [5, 4, 2, 0, 60, 2, 43, 5, 0], [5, 5, 2, 0, 30, 1, 98, 26, 0], [5, 5, 2, 1, 100, 0, 106, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 1, 100, 0, 29, 15, 1], [5, 5, 2, 0, 60, 1, 94, 21, 1], [5, 5, 2, 0, 60, 1, 94, 21, 1], [5, 5, 2, 0, 60, 1, 94, 21, 1], [5, 5, 2, 0, 60, 1, 94, 21, 1], [5, 5, 2, 1, 100, 0, 94, 21, 1], [5, 5, 2, 0, 30, 1, 8, 15, 1], [5, 5, 2, 0, 120, 1, 94, 21, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 0, 60, 1, 23, 24, 1], [5, 5, 2, 0, 100, 1, 106, 15, 1], [5, 5, 2, 1, 100, 0, 106, 15, 1], [5, 5, 2, 0, 100, 1, 106, 15, 1], [5, 5, 2, 0, 180, 1, 37, 9, 1], [5, 5, 2, 0, 30, 1, 29, 15, 1], [5, 5, 2, 0, 40, 1, 81, 15, 1], [5, 5, 2, 0, 60, 1, 29, 15, 1], [5, 5, 2, 0, 60, 1, 29, 15, 1], [5, 5, 2, 0, 30, 1, 81, 15, 1], [5, 5, 2, 0, 20, 1, 81, 15, 1], [5, 5, 2, 0, 15, 1, 81, 15, 1], [5, 5, 2, 0, 15, 1, 81, 15, 1], [5, 5, 2, 0, 60, 1, 29, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 0, 120, 1, 29, 15, 1], [5, 5, 2, 1, 100, 0, 29, 15, 1], [5, 5, 2, 0, 20, 1, 39, 10, 1], [5, 5, 2, 0, 1, 1, 65, 22, 1], [5, 5, 2, 0, 1, 1, 88, 22, 1], [5, 5, 2, 0, 1, 1, 6, 22, 1], [5, 5, 2, 0, 60, 1, 81, 15, 1], [5, 5, 2, 0, 30, 1, 81, 15, 1], [5, 5, 2, 0, 15, 1, 81, 15, 1], [5, 5, 2, 1, 100, 0, 24, 16, 1], [5, 2, 2, 1, 100, 0, 53, 16, 1], [5, 5, 2, 1, 100, 0, 92, 16, 1], [5, 5, 2, 1, 100, 0, 114, 16, 1], [5, 5, 2, 1, 100, 0, 33, 16, 1], [5, 5, 2, 1, 100, 0, 44, 16, 1], [5, 5, 2, 0, 20, 1, 96, 19, 1], [5, 1, 2, 0, 60, 1, 54, 25, 1], [5, 5, 2, 0, 120, 1, 8, 15, 1], [5, 5, 2, 0, 60, 1, 8, 15, 1], [5, 5, 2, 0, 30, 1, 52, 26, 1], [5, 1, 2, 0, 60, 1, 54, 25, 1], [5, 5, 2, 1, 100, 0, 29, 15, 1], [5, 5, 2, 0, 1, 1, 13, 26, 1], [5, 5, 2, 0, 20, 1, 96, 19, 1], [5, 5, 2, 1, 50, 0, 78, 12, 1], [5, 5, 2, 1, 15, 0, 41, 10, 1], [5, 5, 2, 1, 100, 0, 29, 15, 1], [5, 5, 2, 0, 10, 1, 96, 19, 1], [5, 0, 2, 0, 120, 1, 64, 1, 1], [5, 5, 2, 0, 10, 1, 96, 19, 1], [5, 5, 2, 0, 30, 1, 37, 9, 1], [5, 5, 2, 0, 10, 1, 96, 19, 1], [5, 5, 2, 0, 10, 1, 96, 19, 1], [5, 1, 2, 0, 220, 1, 90, 31, 1], [5, 0, 2, 0, 60, 1, 64, 1, 1], [6, 5, 6, 1, 30, 1, 94, 11, 1], [6, 5, 6, 1, 5, 1, 75, 26, 1], [6, 5, 2, 1, 100, 0, 113, 16, 1], [6, 5, 2, 0, 30, 1, 94, 21, 1], [6, 5, 2, 0, 30, 1, 94, 21, 1], [6, 5, 2, 0, 30, 1, 94, 21, 1], [6, 5, 2, 0, 30, 1, 94, 11, 1], [6, 5, 2, 0, 20, 1, 29, 15, 1], [6, 5, 2, 0, 20, 1, 29, 15, 1], [6, 5, 2, 0, 40, 1, 94, 11, 1], [6, 5, 2, 0, 30, 1, 29, 15, 1], [6, 5, 2, 0, 40, 1, 29, 15, 1], [6, 5, 2, 0, 45, 1, 29, 15, 1], [6, 5, 2, 0, 100, 1, 106, 15, 1], [6, 5, 2, 1, 100, 0, 15, 10, 1], [6, 5, 2, 0, 5, 1, 79, 26, 1], [6, 5, 2, 0, 60, 1, 29, 15, 1], [6, 5, 2, 1, 90, 0, 81, 15, 1], [6, 5, 2, 1, 80, 0, 81, 15, 1], [6, 5, 2, 0, 60, 1, 29, 15, 1], [6, 5, 2, 1, 100, 0, 81, 15, 1], [6, 5, 2, 0, 30, 1, 29, 15, 1], [6, 5, 2, 0, 100, 1, 24, 16, 1], [6, 5, 2, 1, 100, 0, 53, 16, 1], [6, 5, 2, 1, 100, 0, 30, 16, 1], [6, 5, 2, 1, 100, 0, 114, 16, 1], [6, 5, 2, 1, 100, 0, 44, 16, 1], [6, 5, 2, 1, 100, 0, 20, 16, 1], [6, 5, 2, 0, 40, 1, 29, 15, 1], [6, 5, 2, 0, 20, 1, 29, 15, 1], [6, 5, 2, 0, 60, 1, 29, 15, 1], [6, 5, 2, 0, 20, 1, 29, 15, 1], [6, 5, 2, 1, 100, 0, 110, 15, 1], [6, 5, 2, 0, 60, 1, 29, 15, 1], [6, 5, 2, 0, 20, 1, 29, 15, 1], [6, 5, 2, 0, 60, 1, 29, 15, 1], [6, 5, 2, 0, 60, 1, 29, 15, 1], [6, 5, 2, 0, 60, 1, 29, 15, 1], [6, 5, 2, 0, 30, 1, 81, 15, 1], [6, 5, 2, 1, 100, 0, 81, 15, 1], [6, 5, 2, 0, 120, 1, 8, 15, 1], [6, 5, 2, 1, 100, 0, 81, 15, 1], [6, 5, 2, 0, 120, 1, 8, 15, 1], [6, 5, 2, 0, 180, 1, 8, 15, 1], [6, 5, 2, 0, 10, 1, 12, 18, 1], [6, 5, 2, 0, 20, 1, 96, 19, 1], [6, 5, 2, 0, 20, 1, 96, 19, 1], [6, 5, 2, 0, 240, 1, 95, 10, 1], [6, 5, 2, 0, 60, 1, 39, 10, 1], [6, 5, 2, 0, 30, 1, 70, 30, 1], [6, 1, 2, 0, 60, 1, 54, 25, 1], [6, 5, 2, 0, 1, 1, 51, 28, 1], [6, 5, 2, 0, 10, 1, 109, 27, 1], [6, 1, 2, 0, 30, 1, 54, 25, 1], [6, 5, 2, 1, 100, 0, 53, 16, 1], [6, 5, 2, 0, 25, 1, 26, 22, 1], [6, 0, 2, 0, 30, 1, 64, 1, 1], [6, 5, 2, 0, 15, 1, 96, 19, 1], [6, 5, 2, 0, 10, 1, 61, 22, 1], [6, 5, 2, 0, 10, 1, 61, 22, 1], [6, 5, 2, 0, 30, 1, 61, 22, 1], [6, 5, 2, 0, 40, 1, 61, 22, 1], [6, 5, 2, 0, 10, 1, 61, 22, 1], [6, 5, 2, 0, 10, 1, 61, 22, 1], [7, 5, 0, 0, 10, 1, 93, 12, 2], [7, 5, 1, 0, 30, 1, 95, 10, 0], [7, 5, 1, 2, 23000, 5, 69, 17, 0], [7, 5, 1, 0, 60, 1, 69, 17, 0], [7, 5, 1, 1, 90, 0, 115, 17, 0], [7, 5, 1, 0, 15, 1, 115, 17, 0], [7, 5, 0, 0, 30, 1, 51, 28, 0], [7, 5, 1, 0, 30, 1, 51, 28, 0], [7, 5, 0, 0, 30, 2, 51, 28, 0], [7, 5, 1, 0, 10, 1, 61, 22, 1], [7, 5, 1, 0, 10, 1, 61, 22, 1], [7, 5, 1, 0, 30, 1, 61, 22, 1], [7, 5, 1, 0, 10, 1, 61, 22, 1], [7, 5, 1, 1, 100, 0, 70, 30, 1], [7, 5, 1, 0, 10, 1, 61, 22, 1], [7, 5, 1, 1, 99, 0, 83, 26, 1], [7, 5, 1, 0, 30, 1, 39, 10, 1], [7, 5, 1, 1, 100, 0, 87, 10, 1], [7, 5, 0, 0, 10, 1, 61, 22, 1], [7, 5, 0, 0, 120, 1, 23, 24, 1], [7, 5, 0, 0, 30, 1, 29, 15, 1], [7, 5, 0, 1, 100, 0, 29, 15, 1], [7, 5, 1, 1, 100, 0, 20, 16, 1], [7, 5, 1, 0, 10, 1, 61, 22, 1], [7, 5, 1, 0, 15, 1, 12, 18, 1], [7, 5, 1, 0, 10, 1, 12, 18, 1], [7, 5, 1, 0, 20, 1, 19, 17, 1], [7, 5, 1, 1, 10, 0, 105, 17, 1], [7, 5, 1, 0, 60, 1, 94, 11, 1], [7, 5, 1, 0, 30, 1, 95, 10, 1], [7, 5, 1, 0, 10, 1, 105, 17, 1], [7, 5, 1, 0, 30, 1, 61, 22, 1], [7, 5, 1, 0, 10, 1, 100, 18, 1], [7, 5, 1, 1, 100, 0, 70, 30, 1], [7, 5, 1, 0, 60, 1, 73, 22, 1], [7, 5, 1, 0, 90, 1, 73, 22, 1], [7, 5, 1, 0, 30, 1, 26, 22, 1], [7, 5, 1, 0, 15, 1, 35, 22, 1], [7, 5, 1, 1, 40, 0, 12, 18, 1], [7, 5, 1, 0, 10, 1, 114, 16, 1], [7, 5, 1, 0, 5, 1, 114, 16, 1], [7, 5, 0, 1, 50, 0, 39, 10, 1], [7, 5, 1, 0, 20, 1, 20, 16, 1], [7, 1, 0, 0, 20, 1, 54, 25, 1], [7, 5, 1, 0, 10, 1, 94, 11, 1], [7, 5, 1, 0, 20, 1, 19, 17, 1], [7, 5, 1, 1, 100, 0, 68, 18, 1], [7, 1, 0, 0, 60, 1, 90, 31, 1], [7, 5, 1, 1, 100, 0, 17, 18, 1], [7, 5, 1, 0, 43, 1, 60, 18, 1], [7, 5, 1, 1, 80, 0, 60, 18, 1], [7, 5, 1, 1, 100, 0, 104, 14, 1], [7, 5, 1, 1, 100, 0, 17, 18, 1], [7, 5, 0, 0, 120, 1, 117, 28, 1], [7, 5, 1, 0, 20, 1, 104, 14, 1], [7, 5, 0, 0, 10, 1, 62, 27, 1], [7, 5, 1, 0, 10, 1, 62, 27, 1], [7, 5, 1, 0, 20, 1, 96, 19, 1], [7, 5, 0, 0, 20, 1, 96, 19, 1], [7, 5, 0, 0, 15, 1, 96, 19, 1], [7, 5, 0, 0, 15, 1, 96, 19, 1], [7, 5, 0, 0, 60, 3, 52, 26, 1], [7, 5, 1, 1, 90, 0, 83, 26, 1], [7, 5, 0, 0, 30, 1, 100, 28, 1], [7, 5, 0, 0, 1, 1, 51, 28, 1], [7, 1, 0, 0, 20, 1, 54, 25, 1], [7, 1, 0, 0, 30, 1, 54, 25, 1], [7, 5, 0, 1, 30, 0, 80, 18, 1], [7, 5, 1, 1, 100, 0, 68, 18, 1], [7, 5, 0, 0, 120, 1, 23, 24, 1], [7, 5, 0, 0, 60, 1, 23, 24, 1], [7, 5, 0, 0, 1, 1, 93, 12, 1], [7, 5, 0, 0, 1, 2, 93, 12, 1], [7, 5, 0, 0, 1, 1, 58, 17, 1], [7, 5, 0, 0, 10, 2, 101, 17, 1], [7, 5, 0, 0, 10, 1, 101, 17, 1], [7, 5, 0, 1, 100, 0, 14, 17, 1], [7, 5, 0, 0, 30, 1, 55, 25, 1], [7, 5, 0, 0, 30, 1, 81, 15, 1], [7, 5, 1, 1, 90, 0, 81, 15, 1], [7, 5, 0, 1, 70, 0, 81, 15, 1], [7, 5, 0, 0, 30, 1, 81, 15, 1], [7, 5, 1, 1, 100, 0, 29, 15, 1], [7, 5, 1, 0, 30, 1, 81, 15, 1], [7, 5, 1, 1, 100, 0, 29, 15, 1], [7, 5, 1, 0, 30, 1, 29, 15, 1], [7, 5, 0, 0, 40, 1, 29, 15, 1], [7, 5, 0, 1, 100, 0, 29, 15, 1], [7, 5, 0, 0, 40, 1, 29, 15, 1], [7, 5, 0, 1, 100, 0, 29, 15, 1], [7, 5, 0, 1, 80, 0, 110, 15, 1], [7, 5, 0, 0, 480, 1, 29, 15, 1], [7, 5, 0, 0, 100, 1, 106, 15, 1], [7, 5, 0, 1, 70, 0, 110, 15, 1], [7, 5, 0, 0, 120, 1, 8, 15, 1], [7, 5, 0, 1, 100, 0, 42, 15, 1], [7, 5, 0, 1, 100, 0, 42, 15, 1], [7, 5, 0, 0, 20, 3, 36, 10, 1], [7, 5, 0, 0, 60, 1, 108, 1, 1], [7, 5, 0, 2, 50000, 4, 108, 1, 1], [7, 5, 1, 1, 30, 0, 37, 9, 1], [7, 5, 0, 1, 50, 0, 37, 9, 1], [7, 0, 0, 0, 30, 1, 64, 1, 1], [7, 5, 0, 1, 100, 0, 119, 23, 1], [8, 5, 4, 0, 3, 1, 56, 18, 1], [8, 5, 5, 3, 30, 1, 23, 24, 1], [8, 5, 0, 0, 40, 1, 29, 15, 2], [8, 5, 1, 0, 90, 1, 95, 10, 2], [8, 5, 0, 0, 30, 1, 85, 28, 2], [8, 5, 0, 1, 100, 0, 77, 2, 0], [8, 5, 1, 1, 100, 0, 69, 17, 0], [8, 5, 0, 0, 10, 1, 51, 28, 0], [8, 5, 0, 0, 10, 1, 74, 26, 0], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 0, 0, 45, 1, 29, 15, 1], [8, 5, 0, 0, 30, 1, 25, 15, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 30, 2, 6, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 28, 17, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 28, 17, 1], [8, 5, 0, 1, 100, 0, 87, 10, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 20, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 35, 22, 1], [8, 5, 1, 1, 100, 0, 120, 10, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 30, 1, 61, 22, 1], [8, 5, 0, 1, 80, 0, 77, 2, 1], [8, 5, 1, 1, 100, 0, 84, 10, 1], [8, 5, 1, 0, 30, 1, 39, 10, 1], [8, 5, 1, 0, 100, 1, 91, 10, 1], [8, 5, 1, 1, 100, 0, 17, 18, 1], [8, 5, 1, 0, 40, 1, 29, 15, 1], [8, 5, 0, 0, 30, 1, 29, 15, 1], [8, 5, 1, 0, 40, 1, 29, 15, 1], [8, 5, 0, 0, 100, 1, 106, 15, 1], [8, 5, 0, 0, 45, 1, 29, 15, 1], [8, 5, 0, 0, 30, 1, 29, 15, 1], [8, 5, 1, 1, 40, 0, 115, 17, 1], [8, 5, 0, 1, 100, 0, 67, 32, 1], [8, 5, 1, 0, 15, 1, 12, 18, 1], [8, 5, 1, 0, 30, 1, 8, 15, 1], [8, 5, 1, 0, 30, 1, 81, 15, 1], [8, 5, 1, 0, 20, 1, 81, 15, 1], [8, 5, 0, 0, 30, 1, 29, 15, 1], [8, 5, 0, 0, 15, 1, 110, 15, 1], [8, 5, 0, 0, 60, 1, 42, 15, 1], [8, 5, 1, 0, 60, 1, 8, 15, 1], [8, 5, 0, 0, 20, 1, 110, 15, 1], [8, 5, 0, 0, 60, 1, 110, 15, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 20, 1, 69, 17, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 19, 17, 1], [8, 5, 1, 0, 10, 1, 19, 17, 1], [8, 5, 1, 0, 30, 1, 115, 17, 1], [8, 5, 1, 0, 10, 1, 62, 27, 1], [8, 5, 1, 0, 60, 1, 95, 10, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 62, 27, 1], [8, 5, 1, 0, 30, 1, 12, 18, 1], [8, 5, 1, 1, 100, 0, 70, 30, 1], [8, 5, 1, 0, 120, 1, 60, 18, 1], [8, 5, 1, 0, 30, 1, 60, 18, 1], [8, 5, 1, 0, 30, 2, 100, 18, 1], [8, 5, 1, 1, 100, 0, 24, 16, 1], [8, 5, 1, 0, 240, 2, 83, 26, 1], [8, 5, 0, 0, 60, 1, 94, 11, 1], [8, 5, 0, 1, 100, 0, 44, 16, 1], [8, 5, 1, 1, 100, 0, 30, 16, 1], [8, 5, 1, 0, 10, 1, 76, 16, 1], [8, 5, 1, 0, 60, 1, 94, 21, 1], [8, 5, 1, 0, 60, 1, 94, 21, 1], [8, 5, 1, 1, 100, 0, 114, 16, 1], [8, 5, 1, 0, 10, 1, 114, 16, 1], [8, 5, 0, 0, 240, 1, 39, 10, 1], [8, 5, 1, 0, 420, 1, 5, 29, 1], [8, 5, 0, 0, 60, 2, 80, 18, 1], [8, 5, 1, 0, 100, 1, 70, 30, 1], [8, 5, 0, 0, 30, 1, 52, 26, 1], [8, 5, 0, 0, 160, 3, 21, 27, 1], [8, 5, 1, 0, 15, 1, 68, 18, 1], [8, 5, 0, 0, 28, 1, 21, 27, 1], [8, 5, 1, 1, 100, 0, 15, 10, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 0, 0, 30, 1, 23, 24, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 30, 1, 100, 18, 1], [8, 1, 0, 0, 30, 1, 54, 25, 1], [8, 1, 0, 0, 30, 1, 54, 25, 1], [8, 5, 1, 1, 90, 0, 83, 26, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 0, 0, 30, 1, 117, 28, 1], [8, 5, 1, 1, 100, 0, 17, 18, 1], [8, 5, 0, 0, 5, 1, 75, 26, 1], [8, 5, 1, 0, 20, 1, 104, 14, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 0, 60, 1, 51, 28, 1], [8, 5, 0, 0, 20, 1, 79, 26, 1], [8, 5, 1, 0, 15, 1, 104, 14, 1], [8, 5, 1, 1, 80, 0, 68, 18, 1], [8, 5, 1, 0, 30, 1, 61, 22, 1], [8, 5, 1, 0, 10, 1, 61, 22, 1], [8, 5, 1, 1, 100, 0, 20, 16, 1], [8, 5, 1, 1, 100, 0, 20, 16, 1], [8, 5, 0, 1, 100, 0, 34, 17, 1], [8, 5, 0, 1, 90, 0, 34, 17, 1], [8, 5, 0, 0, 100, 1, 34, 17, 1], [8, 5, 0, 0, 80, 1, 34, 17, 1], [8, 2, 0, 0, 80, 1, 34, 17, 1], [8, 2, 0, 1, 90, 0, 34, 17, 1], [8, 2, 0, 1, 100, 0, 34, 17, 1], [8, 2, 0, 0, 100, 1, 34, 17, 1], [8, 2, 0, 1, 100, 0, 34, 17, 1], [8, 5, 0, 1, 90, 0, 34, 17, 1], [8, 5, 0, 0, 70, 1, 34, 17, 1], [8, 5, 0, 0, 80, 1, 34, 17, 1], [8, 5, 0, 1, 60, 0, 34, 17, 1], [8, 5, 0, 0, 60, 1, 119, 23, 1], [8, 0, 1, 0, 30, 1, 64, 1, 1], [9, 5, 1, 1, 100, 0, 70, 30, 0], [9, 5, 0, 1, 100, 0, 70, 30, 0], [9, 5, 0, 0, 90, 1, 117, 28, 0], [9, 5, 1, 0, 20, 1, 94, 11, 0], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 20, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 20, 1, 61, 22, 1], [9, 5, 1, 0, 20, 1, 61, 22, 1], [9, 5, 1, 0, 20, 1, 61, 22, 1], [9, 5, 1, 0, 20, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 50, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 30, 1, 61, 22, 1], [9, 5, 1, 0, 30, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 30, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 5, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 30, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 10, 1, 61, 22, 1], [9, 5, 1, 0, 20, 1, 95, 10, 1], [9, 5, 1, 0, 60, 1, 96, 19, 1], [9, 5, 0, 0, 20, 1, 96, 19, 1], [9, 5, 0, 0, 10, 1, 96, 19, 1], [9, 5, 0, 0, 30, 1, 81, 15, 1], [9, 5, 0, 0, 30, 1, 81, 15, 1], [9, 5, 0, 0, 20, 1, 81, 15, 1], [9, 5, 0, 1, 98, 0, 45, 18, 1], [9, 5, 0, 1, 100, 0, 106, 15, 1], [9, 5, 0, 1, 100, 0, 106, 15, 1], [9, 5, 0, 0, 100, 1, 102, 18, 1], [9, 5, 1, 1, 100, 0, 15, 10, 1], [9, 5, 1, 0, 25, 1, 88, 22, 1], [9, 5, 1, 0, 20, 1, 35, 22, 1], [9, 5, 1, 0, 15, 1, 104, 14, 1], [9, 5, 1, 1, 100, 0, 68, 18, 1], [9, 5, 1, 1, 100, 0, 68, 18, 1], [9, 5, 0, 0, 60, 1, 8, 15, 1], [9, 5, 0, 0, 120, 1, 42, 15, 1], [9, 5, 0, 0, 15, 1, 86, 25, 1], [9, 5, 0, 0, 120, 1, 9, 31, 1], [9, 5, 0, 0, 60, 1, 117, 28, 1], [9, 5, 0, 0, 120, 1, 39, 10, 1], [9, 5, 1, 1, 100, 0, 94, 11, 1], [9, 5, 0, 1, 50, 0, 89, 12, 1], [9, 5, 1, 0, 100, 1, 67, 32, 1], [9, 5, 1, 0, 15, 1, 104, 14, 1], [9, 5, 0, 1, 100, 0, 111, 11, 1], [9, 5, 1, 1, 99, 0, 83, 26, 1], [9, 5, 0, 1, 80, 0, 89, 12, 1], [9, 5, 0, 1, 80, 0, 89, 12, 1], [9, 5, 0, 1, 90, 0, 89, 12, 1], [9, 1, 0, 0, 20, 1, 54, 25, 1], [9, 1, 0, 1, 100, 0, 54, 25, 1], [9, 5, 0, 1, 50, 0, 89, 12, 1], [9, 1, 0, 0, 10, 1, 54, 25, 1], [9, 5, 0, 1, 100, 0, 89, 12, 1], [9, 5, 0, 1, 100, 0, 17, 18, 1], [9, 5, 1, 1, 100, 0, 17, 18, 1], [9, 5, 0, 1, 100, 0, 89, 12, 1], [9, 5, 0, 0, 120, 1, 31, 10, 1], [9, 5, 0, 0, 30, 1, 55, 25, 1], [9, 5, 0, 0, 30, 1, 55, 25, 1], [9, 0, 0, 0, 120, 1, 48, 0, 1], [9, 5, 0, 0, 30, 1, 119, 23, 1], [9, 5, 0, 0, 60, 1, 119, 23, 1], [9, 5, 1, 0, 30, 1, 119, 23, 1], [9, 5, 1, 1, 100, 0, 20, 16, 1], [10, 5, 0, 0, 180, 1, 39, 10, 2], [10, 5, 0, 1, 100, 0, 106, 15, 0], [10, 5, 0, 1, 40, 0, 85, 28, 0], [10, 5, 0, 0, 20, 1, 38, 27, 0], [10, 5, 0, 0, 20, 1, 38, 27, 0], [10, 5, 0, 1, 100, 0, 77, 2, 0], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 1, 50, 0, 84, 10, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 30, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 18, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 30, 1, 18, 22, 1], [10, 5, 1, 1, 100, 0, 39, 10, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 1, 100, 0, 39, 10, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 18, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 0, 0, 30, 1, 0, 10, 1], [10, 5, 0, 1, 100, 0, 89, 12, 1], [10, 5, 0, 0, 30, 1, 16, 15, 1], [10, 5, 0, 0, 60, 1, 16, 15, 1], [10, 5, 0, 0, 60, 1, 16, 15, 1], [10, 5, 1, 1, 100, 0, 39, 10, 1], [10, 5, 1, 0, 10, 1, 20, 16, 1], [10, 5, 0, 0, 120, 1, 32, 14, 1], [10, 5, 0, 0, 60, 1, 32, 14, 1], [10, 5, 0, 0, 35, 1, 81, 15, 1], [10, 5, 0, 0, 30, 1, 81, 15, 1], [10, 5, 0, 0, 20, 1, 81, 15, 1], [10, 5, 0, 0, 10, 1, 110, 15, 1], [10, 5, 1, 0, 15, 1, 6, 22, 1], [10, 5, 1, 0, 15, 1, 35, 22, 1], [10, 5, 0, 0, 20, 1, 110, 15, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 0, 1, 100, 0, 106, 15, 1], [10, 5, 0, 0, 10, 1, 81, 15, 1], [10, 5, 0, 0, 120, 1, 8, 15, 1], [10, 5, 0, 0, 30, 1, 8, 15, 1], [10, 5, 0, 0, 60, 1, 60, 18, 1], [10, 5, 1, 0, 10, 1, 61, 22, 1], [10, 5, 1, 1, 100, 0, 17, 18, 1], [10, 5, 0, 1, 100, 0, 17, 18, 1], [10, 5, 1, 0, 20, 1, 12, 18, 1], [10, 5, 0, 1, 100, 0, 114, 16, 1], [10, 3, 0, 1, 80, 0, 4, 33, 1], [10, 5, 0, 0, 60, 2, 82, 10, 1], [10, 5, 1, 0, 60, 1, 15, 10, 1], [10, 1, 0, 0, 10, 1, 54, 25, 1], [10, 5, 1, 1, 99, 0, 60, 18, 1], [10, 5, 1, 0, 120, 1, 15, 10, 1], [10, 5, 1, 1, 100, 0, 15, 10, 1], [10, 5, 1, 0, 20, 1, 65, 22, 1], [10, 5, 1, 1, 99, 0, 68, 18, 1], [10, 5, 1, 1, 100, 0, 104, 14, 1], [10, 5, 0, 0, 30, 1, 51, 28, 1], [10, 5, 0, 1, 100, 0, 111, 11, 1], [10, 5, 1, 0, 30, 1, 12, 18, 1], [10, 5, 0, 0, 30, 1, 51, 28, 1], [10, 5, 0, 0, 30, 1, 23, 24, 1], [10, 5, 1, 0, 20, 1, 94, 11, 1], [10, 5, 1, 0, 10, 1, 68, 18, 1], [10, 5, 0, 0, 5, 1, 79, 26, 1], [10, 5, 1, 0, 10, 2, 68, 18, 1], [10, 5, 0, 1, 100, 0, 89, 12, 1], [10, 1, 0, 0, 20, 1, 54, 25, 1], [10, 5, 0, 1, 100, 0, 68, 18, 1], [11, 5, 0, 0, 100, 0, 77, 2, 1], [11, 5, 6, 0, 60, 1, 8, 15, 1], [11, 5, 1, 0, 30, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 90, 1, 39, 10, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 100, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 1, 0, 10, 1, 61, 22, 2], [11, 5, 0, 0, 100, 1, 38, 27, 0], [11, 5, 0, 0, 60, 1, 32, 14, 0], [11, 5, 0, 0, 30, 1, 116, 27, 0], [11, 5, 1, 0, 30, 1, 116, 27, 0], [11, 5, 0, 1, 100, 0, 112, 27, 0], [11, 5, 0, 1, 100, 0, 112, 27, 0], [11, 5, 1, 0, 30, 1, 61, 22, 1], [11, 5, 0, 0, 120, 1, 16, 15, 1], [11, 5, 0, 0, 240, 1, 16, 15, 1], [11, 5, 0, 0, 180, 1, 16, 15, 1], [11, 5, 1, 1, 100, 0, 87, 10, 1], [11, 5, 0, 0, 15, 1, 81, 15, 1], [11, 5, 0, 1, 100, 0, 106, 15, 1], [11, 5, 0, 1, 100, 0, 106, 15, 1], [11, 5, 0, 1, 100, 0, 106, 15, 1], [11, 5, 0, 0, 100, 1, 2, 15, 1], [11, 5, 1, 0, 10, 1, 61, 22, 1], [11, 5, 1, 0, 10, 1, 61, 22, 1], [11, 5, 0, 1, 40, 0, 85, 28, 1], [11, 5, 1, 0, 30, 1, 61, 22, 1], [11, 5, 1, 0, 10, 1, 61, 22, 1], [11, 5, 0, 0, 60, 1, 23, 24, 1], [11, 5, 0, 0, 480, 1, 16, 15, 1], [11, 5, 1, 0, 10, 1, 61, 22, 1], [11, 5, 1, 0, 60, 1, 96, 19, 1], [11, 5, 0, 0, 120, 1, 16, 15, 1], [11, 5, 0, 0, 120, 1, 16, 15, 1], [11, 5, 0, 0, 60, 1, 16, 15, 1], [11, 5, 0, 1, 100, 0, 42, 15, 1], [11, 5, 0, 1, 100, 0, 42, 15, 1], [11, 5, 0, 0, 15, 1, 81, 15, 1], [11, 5, 0, 0, 10, 1, 81, 15, 1], [11, 5, 0, 0, 15, 1, 81, 15, 1], [11, 5, 1, 1, 100, 0, 15, 10, 1], [11, 5, 0, 0, 60, 1, 39, 10, 1], [11, 5, 0, 0, 15, 1, 81, 15, 1], [11, 5, 0, 0, 5, 1, 81, 15, 1], [11, 5, 0, 1, 10, 0, 82, 10, 1], [11, 5, 0, 0, 5, 1, 81, 15, 1], [11, 5, 0, 0, 5, 1, 81, 15, 1], [11, 5, 1, 0, 30, 1, 6, 22, 1], [11, 5, 1, 0, 30, 1, 35, 22, 1], [11, 5, 0, 1, 100, 0, 106, 15, 1], [11, 5, 0, 1, 100, 0, 106, 15, 1], [11, 5, 0, 1, 100, 0, 106, 15, 1], [11, 5, 0, 1, 100, 0, 110, 15, 1], [11, 5, 0, 1, 100, 0, 25, 15, 1], [11, 5, 1, 1, 100, 0, 70, 30, 1], [11, 5, 0, 0, 20, 1, 32, 14, 1], [11, 5, 0, 0, 30, 1, 32, 14, 1], [11, 5, 1, 0, 25, 1, 104, 14, 1], [11, 5, 0, 0, 30, 1, 32, 14, 1], [11, 5, 0, 0, 30, 1, 32, 14, 1], [11, 5, 0, 0, 60, 1, 32, 14, 1], [11, 5, 0, 0, 60, 1, 8, 15, 1], [11, 5, 0, 1, 100, 0, 17, 18, 1], [11, 5, 1, 0, 10, 1, 61, 22, 1], [11, 5, 1, 0, 15, 1, 96, 19, 1], [11, 5, 1, 2, 499, 4, 96, 19, 1], [11, 5, 1, 0, 30, 1, 51, 28, 1], [11, 5, 1, 0, 25, 1, 104, 14, 1], [11, 5, 0, 0, 10, 1, 79, 26, 1], [11, 5, 1, 1, 100, 0, 70, 30, 1], [11, 5, 1, 0, 50, 1, 46, 25, 1], [11, 5, 0, 0, 60, 1, 46, 25, 1], [11, 5, 0, 0, 60, 1, 8, 15, 1], [11, 5, 0, 1, 100, 0, 17, 18, 1], [11, 1, 0, 1, 100, 0, 54, 25, 1], [11, 5, 1, 1, 100, 0, 94, 21, 1], [11, 5, 1, 0, 10, 1, 61, 22, 1], [11, 1, 0, 0, 30, 1, 54, 25, 1], [11, 5, 0, 0, 40, 1, 85, 28, 1], [11, 5, 0, 0, 30, 1, 23, 24, 1], [11, 5, 0, 0, 60, 1, 23, 24, 1], [11, 5, 0, 1, 100, 0, 36, 10, 1], [11, 5, 0, 0, 50000, 1, 108, 1, 1], [11, 5, 0, 0, 50000, 1, 108, 1, 1], [11, 5, 0, 0, 10000, 1, 108, 1, 1]], "participation": [{"dept": "Nanos", "hc": 0, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 0, "pct": 0.0}, {"dept": "กิจการผลิตภัณฑ์ Sourcing", "hc": 0, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 0, "pct": 0.0}, {"dept": "ขายโครงการ (PS1)", "hc": 0, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 0, "pct": 0.0}, {"dept": "จัดซื้อ", "hc": 0, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 0, "pct": 0.0}, {"dept": "ฌาณตา", "hc": 0, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 0, "pct": 0.0}, {"dept": "ตรวจสอบภายในและพัฒนาระบบ", "hc": 0, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 0, "pct": 0.0}, {"dept": "พัฒนาธุรกิจออนไลน์", "hc": 0, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 0, "pct": 0.0}, {"dept": "จป", "hc": 2, "m": [1, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0], "total": 2, "pct": 100.0}, {"dept": "คลังวัตถุดิบ RP", "hc": 8, "m": [3, 0, 2, 0, 2, 0, 0, 1, 0, 0, 0, 0], "total": 8, "pct": 100.0}, {"dept": "RD", "hc": 11, "m": [2, 2, 2, 0, 1, 1, 1, 0, 0, 0, 0, 0], "total": 9, "pct": 81.82}, {"dept": "จัดส่ง", "hc": 19, "m": [7, 2, 0, 0, 0, 0, 5, 1, 0, 0, 0, 0], "total": 15, "pct": 78.95}, {"dept": "วางแผนและธุรการผลิต", "hc": 20, "m": [1, 0, 2, 1, 0, 1, 2, 1, 2, 0, 0, 0], "total": 10, "pct": 50.0}, {"dept": "คลังสินค้าสำเร็จรูป", "hc": 22, "m": [1, 2, 1, 0, 4, 1, 0, 1, 0, 0, 0, 0], "total": 10, "pct": 45.45}, {"dept": "Public Relation and Event Exhibition", "hc": 5, "m": [0, 0, 1, 0, 1, 0, 0, 0, 0, 0, 0, 0], "total": 2, "pct": 40.0}, {"dept": "QA", "hc": 8, "m": [1, 0, 0, 0, 0, 0, 1, 0, 0, 1, 0, 0], "total": 3, "pct": 37.5}, {"dept": "HR", "hc": 20, "m": [6, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 7, "pct": 35.0}, {"dept": "ผลิตภัณฑ์ปั้มน้ำอาคารสูง", "hc": 3, "m": [0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0], "total": 1, "pct": 33.33}, {"dept": "โรงงานอุบล", "hc": 20, "m": [0, 0, 0, 0, 0, 0, 2, 0, 0, 0, 4, 0], "total": 6, "pct": 30.0}, {"dept": "SWA", "hc": 7, "m": [1, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0], "total": 2, "pct": 28.57}, {"dept": "คลังวัตถุดิบ TM", "hc": 10, "m": [0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0], "total": 2, "pct": 20.0}, {"dept": "บริหารกลาง", "hc": 5, "m": [1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 1, "pct": 20.0}, {"dept": "กิจการผลิตภัณฑ์ Lynn", "hc": 5, "m": [0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 1, "pct": 20.0}, {"dept": "โรงงานขอนแก่น", "hc": 56, "m": [2, 0, 2, 0, 2, 2, 0, 0, 0, 0, 2, 0], "total": 10, "pct": 17.86}, {"dept": "งาน Allkons", "hc": 6, "m": [1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 1, "pct": 16.67}, {"dept": "IT", "hc": 13, "m": [1, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0], "total": 2, "pct": 15.38}, {"dept": "โรงงานหาดใหญ่", "hc": 26, "m": [0, 0, 0, 0, 0, 0, 3, 0, 1, 0, 0, 0], "total": 4, "pct": 15.38}, {"dept": "ธุรการขายกลาง", "hc": 8, "m": [0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0], "total": 1, "pct": 12.5}, {"dept": "บัญชี", "hc": 35, "m": [0, 1, 1, 0, 0, 0, 1, 0, 1, 0, 0, 0], "total": 4, "pct": 11.43}, {"dept": "ผลิต PE", "hc": 121, "m": [0, 1, 1, 1, 0, 3, 2, 3, 1, 0, 0, 0], "total": 12, "pct": 9.92}, {"dept": "ผลิต Blow", "hc": 53, "m": [2, 1, 1, 0, 1, 0, 0, 0, 0, 0, 0, 0], "total": 5, "pct": 9.43}, {"dept": "ศูนย์วิศวกรรมบริการ", "hc": 33, "m": [0, 0, 2, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 2, "pct": 6.06}, {"dept": "ผลิต Lynn", "hc": 84, "m": [0, 3, 0, 0, 1, 0, 1, 0, 0, 0, 0, 0], "total": 5, "pct": 5.95}, {"dept": "ผลิต Recycle", "hc": 20, "m": [0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 1, "pct": 5.0}, {"dept": "ผลิตไฟเบอร์กลาส", "hc": 41, "m": [0, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0], "total": 2, "pct": 4.88}, {"dept": "กิจการผลิตภัณฑ์ Lite Tite", "hc": 25, "m": [0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0], "total": 1, "pct": 4.0}, {"dept": "ผลิต Injection", "hc": 94, "m": [0, 0, 1, 0, 0, 0, 0, 0, 0, 2, 0, 0], "total": 3, "pct": 3.19}, {"dept": "โรงงานสาขาลำพูน", "hc": 38, "m": [0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0], "total": 1, "pct": 2.63}], "prod_kpi": [{"dept": "RD", "target": 11, "m": [3, 11, 22, 32, 41, 28, 21, 18, 7, 13, 29, 0], "sent": 225, "pct": 2045.45}, {"dept": "วางแผนและธุรการผลิต", "target": 11, "m": [1, 1, 3, 2, 0, 1, 11, 12, 6, 10, 2, 0], "sent": 49, "pct": 445.45}, {"dept": "ผลิต PE", "target": 11, "m": [0, 1, 1, 1, 2, 3, 6, 9, 4, 10, 6, 0], "sent": 43, "pct": 390.91}, {"dept": "โรงงานขอนแก่น", "target": 11, "m": [3, 0, 3, 1, 3, 2, 5, 7, 0, 1, 1, 0], "sent": 26, "pct": 236.36}, {"dept": "โรงงานหาดใหญ่", "target": 11, "m": [0, 0, 0, 0, 0, 1, 6, 4, 2, 3, 3, 0], "sent": 19, "pct": 172.73}, {"dept": "QA", "target": 11, "m": [1, 0, 0, 0, 0, 0, 2, 2, 2, 3, 8, 0], "sent": 18, "pct": 163.64}, {"dept": "ผลิต Recycle", "target": 11, "m": [0, 0, 5, 0, 6, 3, 0, 2, 0, 0, 1, 0], "sent": 17, "pct": 154.55}, {"dept": "โรงงานอุบล", "target": 11, "m": [0, 0, 0, 0, 0, 1, 2, 4, 0, 2, 5, 0], "sent": 14, "pct": 127.27}, {"dept": "ผลิต Lynn", "target": 11, "m": [0, 2, 1, 0, 0, 1, 2, 2, 2, 0, 2, 0], "sent": 12, "pct": 109.09}, {"dept": "ผลิต Injection", "target": 11, "m": [0, 0, 1, 0, 0, 3, 2, 1, 3, 2, 0, 0], "sent": 12, "pct": 109.09}, {"dept": "ผลิต Blow", "target": 11, "m": [1, 1, 2, 1, 1, 0, 3, 0, 0, 2, 0, 0], "sent": 11, "pct": 100.0}, {"dept": "ผลิตไฟเบอร์กลาส", "target": 11, "m": [0, 1, 1, 0, 0, 0, 0, 0, 7, 0, 0, 0], "sent": 9, "pct": 81.82}, {"dept": "ติดตั้ง", "target": 11, "m": [0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0], "sent": 2, "pct": 18.18}, {"dept": "ซ่อมบำรุง", "target": 11, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "sent": 0, "pct": 0.0}, {"dept": "โรงงานภูเก็ต", "target": 11, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "sent": 0, "pct": 0.0}, {"dept": "โรงงานลำพูน", "target": 11, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "sent": 0, "pct": 0.0}, {"dept": "โรงแม่พิมพ์", "target": 11, "m": [0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0], "sent": 0, "pct": 0.0}], "notable": [{"doc": "TM-PN-69010002", "m": 1, "title": "AI ออกแบบป้ายติดประกาศ", "abbr": "E", "val": 100, "unit": "%", "proposer": "จิราวรรณ บัวคลัง", "dept": "(1110) ส่วนวางแผนการผลิต และ ธุรการผลิต", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-HR-69020001", "m": 1, "title": "OCR Billing Note / Invoice ด้วย AI", "abbr": "D", "val": 20, "unit": "นาที/ครั้ง", "proposer": "พรรณชนก หวานมณี", "dept": "(1012) ส่วนบริหารสำนักงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-HR-69020010", "m": 1, "title": "AI สร้างคลิปเสียงประชาสัมพันธ์การแข่งขัน AI Kaizen Contest และ Kaizen Contest", "abbr": "D", "val": 15, "unit": "นาที/ครั้ง", "proposer": "พัชราพร อรุณไพจิตร", "dept": "(1018) ส่วน TQM และพัฒนาพนักงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-ST-69010001", "m": 1, "title": "การประเมินความเสี่ยง เครื่องหลอมพลาสติก", "abbr": "C", "val": 1000000, "unit": "บาท/ครั้ง", "proposer": "กิตติภณ กลิ่นสุวรรณ", "dept": "(1137) หน่วยงานความปลอดภัย", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-HR-69010007", "m": 1, "title": "Copilot  ผู้ช่วยแปลภาษาพม่า (แบบฟอร์ม HR)", "abbr": "D", "val": 2850, "unit": "นาที/ครั้ง", "proposer": "นภาพร เมรัตน์", "dept": "(1121) ส่วนทรัพยากรบุคคล/กระทุ่มแบน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-HR-69010003", "m": 1, "title": "ลดงานพิมพ์ เพิ่มงานไว: แปลงภาพกฎระเบียบเป็นข้อความด้วย ChatGPT", "abbr": "D", "val": 150, "unit": "นาที/ครั้ง", "proposer": "สัณห์สมร ต้อสอ", "dept": "(1111) แผนก TQM/ISO", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-QA-69010002", "m": 1, "title": "เอกสารรายชื่อ อุปกรณ์ TM รับเข้า incoming", "abbr": "D", "val": 5, "unit": "นาที/ครั้ง", "proposer": "ภูมิรัตน์ เชื้อทอง", "dept": "(1105) ส่วนควบคุมคุณภาพ", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-HR-69020003", "m": 1, "title": "AI สร้าง VDO ทีมเข้าแข่งขัน Kaizen", "abbr": "D", "val": 720, "unit": "นาที/ครั้ง", "proposer": "พัชราพร อรุณไพจิตร", "dept": "(1018) ส่วน TQM และพัฒนาพนักงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-HR-69010010", "m": 1, "title": "AI ผู้ช่วยคิดสูตร KPI รายบุคคล  ( อิง JDและข้อมูลหน่วยงาน )", "abbr": "D", "val": 480, "unit": "นาที/ครั้ง", "proposer": "นภาพร เมรัตน์", "dept": "(1121) ส่วนทรัพยากรบุคคล/กระทุ่มแบน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-ST-69020002", "m": 2, "title": "ทำการชี้บ่งอันตรายงาน วางระบบถังบำบัด ในที่ชุมชน ด้วยวิธี what if", "abbr": "C", "val": 800000, "unit": "บาท/ครั้ง", "proposer": "กิตติภณ กลิ่นสุวรรณ", "dept": "(1137) หน่วยงานความปลอดภัย", "status": "รับข้อเสนอ"}, {"doc": "TM-BL-69020006", "m": 2, "title": "ให้ AI สรุปอัตรากำลังพลการทำงานในแต่ละวัน", "abbr": "D", "val": 1, "unit": "นาที/วัน", "proposer": "ศราวุธ ดอกกุลบุตร", "dept": "(1103) ส่วน โรงBlow", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-PE-69020010", "m": 2, "title": "ใช้ AI แปลง PDF เป็นข้อความ ทำเอกสาร สอ.1", "abbr": "D", "val": 480, "unit": "นาที/ครั้ง", "proposer": "สยมภู อินทฤทธิ์", "dept": "(1101) แผนกผลิตถัง PE", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-FG-69020001", "m": 2, "title": "ให้ AI ทำลิงค์สำหรับรายงานยอดกำลังพลประจำวัน", "abbr": "D", "val": 5, "unit": "นาที/ครั้ง", "proposer": "ปาน คำแสง", "dept": "(1104) แผนกไฟเบอร์กลาส", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-AC-69020003", "m": 2, "title": "ปรับรายงานสินค้าคงเหลือให้ทันสมัย", "abbr": "D", "val": 40, "unit": "นาที/เดือน", "proposer": "ปิยะพงษ์ เนียมอุ่ม", "dept": "(1004) ส่วนบัญชีต้นทุน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-SV-69030002", "m": 3, "title": "AI ทำฟอร์มข้อสอบปั้มกรุนร์ฟอส ( สำหรับประเมินทักษะช่าง เชอร์วิส และ Sup", "abbr": "D", "val": 1320, "unit": "นาที/ครั้ง", "proposer": "จันทราภรณ์ วงอนุ", "dept": "(1113) ส่วน Service Solution", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-SV-69030001", "m": 3, "title": "เรื่องใช้ AI ออกข้อสอบปั๊มกรุณด์ฟอส (สำหรับประเมินทักษะช่าง เซอร์วิส และSUP)", "abbr": "D", "val": 940, "unit": "นาที/ครั้ง", "proposer": "จันทราภรณ์ วงอนุ", "dept": "(1113) ส่วน Service Solution", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-BL-69030002", "m": 3, "title": "สรุปของเสียจากเครื่องจักรโดยการใช้ AI", "abbr": "C", "val": 20, "unit": "บาท/เดือน", "proposer": "ศราวุธ ดอกกุลบุตร", "dept": "(1103) ส่วน โรงBlow", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-IJ-69030003", "m": 3, "title": "AI  ออกแบบแบบฟอร์มการลงรายงานผลิตท่อหน่วยงาน INJECTION", "abbr": "D", "val": 20, "unit": "นาที/ครั้ง", "proposer": "ศิวดล อินทร์นอก", "dept": "(1102) แผนก Injection", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-PR-69030001", "m": 3, "title": "Gen รูปภาพจาก AI เป็นภาษาไทยไม่ให้เพื้ยน ด้วย Canva", "abbr": "D", "val": 20, "unit": "นาที/ครั้ง", "proposer": "ธนบดี หอมเกษร", "dept": "(1080) ส่วน Public Relation and Event Exhibition", "status": "ให้รางวัลแล้ว"}, {"doc": "RP-LN-69030001", "m": 3, "title": "Gemini ออกแบบสติ๊กเกอร์วิธีการยกบานอลูมิเนียม", "abbr": "D", "val": 20, "unit": "นาที/ครั้ง", "proposer": "อรรคนิค เมฆสุวรรณ์", "dept": "(1023) ส่วนกิจการผลิตภัณฑ์ Lynn", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-RD-69040011", "m": 4, "title": "AI ช่วยสรุปสาระสำคัญของมาตรฐาน EN 12566-2 เพื่อใช้ในการศึกษาและอ้างอิงเบื้องต้น", "abbr": "D", "val": 180, "unit": "นาที/ครั้ง", "proposer": "ณัฐชุดา หวังอนันต์สุขดี", "dept": "(1106) แผนกวิจัย \u0026 พัฒนาโรงงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-LT-69040001", "m": 4, "title": "AI Follow UP PROJECT", "abbr": "D", "val": 5, "unit": "นาที/ครั้ง", "proposer": "ธรรมพงษ์ วิโรจน์แดนไทย", "dept": "(1066) ส่วนผลิตภัณฑ์ปั้มน้ำอาคารสูง", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-BL-69040003", "m": 4, "title": "ให้ AI ช่วยวิเคราะห์อาการเสียเครื่องไมโครเวฟเพื่อซ่อม", "abbr": "C", "val": 150, "unit": "บาท/ครั้ง", "proposer": "ศราวุธ ดอกกุลบุตร", "dept": "(1103) ส่วน โรงBlow", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-DR-69040019", "m": 4, "title": "ใช้ AI ทำสื่อสารสื่ออบรมณ์ เรื่องการตกรถ ระหว่างขึ้นสินค้า", "abbr": "S", "val": 90, "unit": "%", "proposer": "ทัศวรรณ พิมพ์ประจง", "dept": "(1108) แผนกจัดส่ง", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-DR-69040018", "m": 4, "title": "ใช้ AI notebook   ทำสื่ออบรมณ์ มาตรฐานการขับขี่และความปลอดภัย", "abbr": "S", "val": 90, "unit": "%", "proposer": "ทัศวรรณ พิมพ์ประจง", "dept": "(1108) แผนกจัดส่ง", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-PR-69050001", "m": 5, "title": "นำ AI มาช่วยในการทำ Subtitles ด้วยโปรแกรม Capcut", "abbr": "D", "val": 180, "unit": "นาที/ครั้ง", "proposer": "ธนบดี หอมเกษร", "dept": "(1080) ส่วน Public Relation and Event Exhibition", "status": "ให้รางวัลแล้ว"}, {"doc": "CE-ST-69040001", "m": 5, "title": "ใช้ AI สรุปบันทึกงานประชุม คปอ.", "abbr": "D", "val": 220, "unit": "นาที/ครั้ง", "proposer": "วีระ เคียนพรมราช", "dept": "(1137) หน่วยงานความปลอดภัย", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-RD-69060002", "m": 6, "title": "ให้ AI หาและสรุปข้อมูลประเภทก็อกน้ำทั้งหมดที่นิยมใช้ในประเทศไทย", "abbr": "D", "val": 180, "unit": "นาที/ครั้ง", "proposer": "กานดา รอดเชื้อจีน", "dept": "(1106) แผนกวิจัย \u0026 พัฒนาโรงงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-PE-69060010", "m": 6, "title": "AI List to Matrix", "abbr": "D", "val": 240, "unit": "นาที/ครั้ง", "proposer": "สยมภู อินทฤทธิ์", "dept": "(1101) แผนกผลิตถัง PE", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-DR-69070005", "m": 7, "title": "การสร้างมาตรฐานการสื่อสารและเตรียมความพร้อมลูกค้าก่อนส่งสินค้า", "abbr": "C", "val": 23000, "unit": "บาท/เดือน", "proposer": "พีระพล เทพสมุทร", "dept": "(1108) แผนกจัดส่ง", "status": "รับข้อเสนอ"}, {"doc": "TM-RD-69070012", "m": 7, "title": "AI ช่วยออกแบบซองจุลินทรีย์อเนกประสงค์สำหรับถังบำบัด ถังดักไขมัน และถังหมักเศษอาหาร", "abbr": "D", "val": 480, "unit": "นาที/ครั้ง", "proposer": "ณัฐชุดา หวังอนันต์สุขดี", "dept": "(1106) แผนกวิจัย \u0026 พัฒนาโรงงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-AC-69070001", "m": 7, "title": "Sales Performance (Blow)", "abbr": "C", "val": 50000, "unit": "บาท/ครั้ง", "proposer": "อรรณพ ไชยศรี", "dept": "(1004) ส่วนบัญชีต้นทุน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-HR-69080002", "m": 8, "title": "ChatGPT ป้ายทิ้งขยะให้ลงถัง", "abbr": "E", "val": 30, "unit": "นาที/ครั้ง", "proposer": "ชัญญานุช ณ วิจิตร", "dept": "(1120) ส่วนบุคคลและธุรการโรงงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-AD-69070001", "m": 8, "title": "TW มีแผนที่จะปรับ leadtine การส่งมอบสินค้า", "abbr": "Q", "val": 80, "unit": "%", "proposer": "รัชตวรรณ วงศ์โพธิสาร", "dept": "(1008) แผนกธุรการขายกลาง", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-KK-69080010", "m": 8, "title": "ใช้ Gemini Enterprise เขียนเส้นทางเดินรถ จากโรงงานธรรมสรณ์ขอนแก่น ไป หนองบัวลำภูปลายทาง  จ.เลย", "abbr": "D", "val": 240, "unit": "นาที/วัน", "proposer": "ลัดดาวัลย์ แก้วอุทัศน์", "dept": "(1124) โรงงานขอนแก่น (1)", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-PE-69080015", "m": 8, "title": "ใช้ Chat GPT ช่วยทำไฟท์นำเสนอ Kaizen", "abbr": "D", "val": 240, "unit": "นาที/ครั้ง", "proposer": "ธนาวุฒิ เรืองศรี", "dept": "(1101) แผนกผลิตถัง PE", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-KK-69080009", "m": 8, "title": "การลดระยะเวลาในการแปลเอกสารภาษาอังกฤษเป็นภาษาไทยด้วย ChatGPT", "abbr": "D", "val": 420, "unit": "นาที/ครั้ง", "proposer": "กฤษฎี ทวีรัตน์", "dept": "(1130) โรงงานขอนแก่น (2)", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-UB-69080005", "m": 8, "title": "ถ่าย/Scan(ใบเสร็จ/ใบกำกับ/บิลเงินสด) ใช้ AI แปลเป็นข้อความ (เพื่อ Copy ไปลงในExcel+ระบบ) (เงินสดย่อย", "abbr": "D", "val": 160, "unit": "นาที/เดือน", "proposer": "ชญาน์ภักดิ์ ป้องกัน", "dept": "(1127) โรงงานอุบลฯ", "status": "ให้รางวัลแล้ว"}, {"doc": "AC-AC-69090001", "m": 9, "title": "รายงานสรุปค่าคอมมิชชั่น ค่า Fee ประจำเดือนแบบอัตโนมัติ โดย AI Copilot", "abbr": "D", "val": 120, "unit": "นาที/ครั้ง", "proposer": "นฤมล บุญรุ่งศิริธร", "dept": "(1003) ส่วนบัญชีทั่วไป", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-PE-69100013", "m": 10, "title": "นำ AI Chat GPT ช่วยทำไฟท์ Kaizen ประจำเดือน", "abbr": "D", "val": 180, "unit": "นาที/ครั้ง", "proposer": "ธนาวุฒิ เรืองศรี", "dept": "(1101) แผนกผลิตถัง PE", "status": "ไม่รับข้อเสนอ"}, {"doc": "TM-RD-69110041", "m": 11, "title": "สรุปข้อมูลสินค้าจากท้องตลาดเพื่อนำมาเป็นตัวอย่างในการพัฒนาสินค้า", "abbr": "D", "val": 240, "unit": "นาที/ครั้ง", "proposer": "จิรรัตน์ แก้วงาม", "dept": "(1106) แผนกวิจัย \u0026 พัฒนาโรงงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-RD-69110040", "m": 11, "title": "ออกแบบ ฐานวางปั๊ม แบบ t-slot โดยปรับจากต้นแบบเดิมที่เป็นการเจาะรู", "abbr": "D", "val": 180, "unit": "นาที/ครั้ง", "proposer": "จิรรัตน์ แก้วงาม", "dept": "(1106) แผนกวิจัย \u0026 พัฒนาโรงงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-RD-69110042", "m": 11, "title": "ออกแบบ เวียร์ รองรับน้ำขาออกถัง wash \u0026 dry", "abbr": "D", "val": 480, "unit": "นาที/ครั้ง", "proposer": "จิรรัตน์ แก้วงาม", "dept": "(1106) แผนกวิจัย \u0026 พัฒนาโรงงาน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-HR-69110004", "m": 11, "title": "ใช้ Gemini AI สร้างเกม LIGHT UP CHALLENGE ลดค่าใช้จ่ายในการจัดกิจกรรมสัมมนา MOP", "abbr": "C", "val": 499, "unit": "บาท/ครั้ง", "proposer": "สัณห์สมร ต้อสอ", "dept": "(1111) แผนก TQM/ISO", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-AC-69110002", "m": 11, "title": "วิเคราะห์ยอดขายที่ลดลงของกลุ่มสินค้า Blow", "abbr": "D", "val": 50000, "unit": "นาที/ครั้ง", "proposer": "อรรณพ ไชยศรี", "dept": "(1004) ส่วนบัญชีต้นทุน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-AC-69110001", "m": 11, "title": "Financial performance", "abbr": "D", "val": 50000, "unit": "นาที/ครั้ง", "proposer": "อรรณพ ไชยศรี", "dept": "(1004) ส่วนบัญชีต้นทุน", "status": "ให้รางวัลแล้ว"}, {"doc": "TM-AC-69100002", "m": 11, "title": "Gross Profit ลดลง สรุปเชิงธุรกิจ", "abbr": "D", "val": 10000, "unit": "นาที/ครั้ง", "proposer": "อรรณพ ไชยศรี", "dept": "(1004) ส่วนบัญชีต้นทุน", "status": "ให้รางวัลแล้ว"}]}</script>
  <script>
    (function () {
      const MONTH_NAMES = ["", "ม.ค.", "ก.พ.", "มี.ค.", "เม.ย.", "พ.ค.", "มิ.ย.", "ก.ค.", "ส.ค.", "ก.ย.", "ต.ค.", "พ.ย.", "ธ.ค."];
      const fmtInt = new Intl.NumberFormat("th-TH", { maximumFractionDigits: 0 });
      const fmtDec = new Intl.NumberFormat("th-TH", { maximumFractionDigits: 1 });

      let RAW = null;
      try {
        RAW = JSON.parse(document.getElementById("app-data").textContent);
      } catch (e) {
        RAW = null;
      }

      if (!RAW || !Array.isArray(RAW.records)) {
        document.querySelector(".container").innerHTML = '<div class="empty-state">ไม่พบข้อมูลสำหรับแสดงผล กรุณาตรวจสอบไฟล์ข้อมูล</div>';
        return;
      }

      const L = RAW.lookups;
      const RECORDS = RAW.records; // [m, comp, cat, abbr, val, unit, prop, dept, stat]
      const PARTICIPATION = RAW.participation || [];
      const PROD_KPI = RAW.prod_kpi || [];
      const NOTABLE = RAW.notable || [];

      const state = {
        month: "all",
        company: "all",
        status: "all",
        abbr: "all",
        partSearch: "",
        projSearch: ""
      };

      const charts = {};

      function escapeHtml(str) {
        return String(str)
          .replace(/&/g, "&amp;")
          .replace(/</g, "&lt;")
          .replace(/>/g, "&gt;")
          .replace(/"/g, "&quot;");
      }

      function populateFilters() {
        const mSel = document.getElementById("f-month");
        const months = Array.from(new Set(RECORDS.map(r => r[0]))).filter(Boolean).sort((a, b) => a - b);
        months.forEach(m => {
          const opt = document.createElement("option");
          opt.value = String(m);
          opt.textContent = `เดือน ${MONTH_NAMES[m]} 2569`;
          mSel.appendChild(opt);
        });

        const cSel = document.getElementById("f-company");
        L.companies.forEach((c, idx) => {
          const opt = document.createElement("option");
          opt.value = String(idx);
          opt.textContent = c;
          cSel.appendChild(opt);
        });

        const sSel = document.getElementById("f-status");
        L.statuses.forEach((s, idx) => {
          const opt = document.createElement("option");
          opt.value = String(idx);
          opt.textContent = s;
          sSel.appendChild(opt);
        });
      }

      function getFilteredRecords() {
        return RECORDS.filter(r => {
          if (state.month !== "all" && r[0] !== Number(state.month)) return false;
          if (state.company !== "all" && r[1] !== Number(state.company)) return false;
          if (state.status !== "all" && r[8] !== Number(state.status)) return false;
          if (state.abbr !== "all" && L.abbrs[r[3]] !== state.abbr) return false;
          return true;
        });
      }

      function isAllUnfiltered() {
        return state.month === "all" && state.company === "all" && state.status === "all" && state.abbr === "all";
      }

      function renderKPIs(rows) {
        const total = rows.length;
        const awardedIdx = L.statuses.indexOf("ให้รางวัลแล้ว");
        const pendingIdx = L.statuses.indexOf("รับข้อเสนอ");
        const rejectedIdx = L.statuses.indexOf("ไม่รับข้อเสนอ");

        let awarded = 0, pending = 0, rejected = 0;
        let timeMinOnce = 0, costBaht = 0;
        const uniqProps = new Set();

        rows.forEach(r => {
          if (r[8] === awardedIdx) awarded++;
          else if (r[8] === pendingIdx) pending++;
          else if (r[8] === rejectedIdx) rejected++;
          uniqProps.add(r[6]);

          const unit = L.units[r[5]] || "";
          const val = Number(r[4]) || 0;
          if (unit === "นาที/ครั้ง") timeMinOnce += val;
          if (unit.includes("บาท")) costBaht += val;
        });

        document.getElementById("meta-scope").textContent = `แสดงผล ${fmtInt.format(total)} เรื่อง`;
        document.getElementById("kpi-total").textContent = fmtInt.format(total);
        document.getElementById("kpi-total-sub").innerHTML =
          `<span class="badge badge-warning">รอปฏิบัติ ${fmtInt.format(pending)}</span>` +
          `<span class="badge badge-danger">ไม่รับ ${fmtInt.format(rejected)}</span>`;

        const awardPct = total > 0 ? ((awarded / total) * 100).toFixed(1) : "0.0";
        document.getElementById("kpi-awarded").textContent = fmtInt.format(awarded);
        document.getElementById("kpi-awarded-sub").innerHTML =
          `<span class="badge badge-success">${awardPct}% ของข้อเสนอ</span>`;

        if (isAllUnfiltered()) {
          const totalPart = PARTICIPATION.reduce((s, x) => s + x.total, 0);
          const totalHC = PARTICIPATION.reduce((s, x) => s + x.hc, 0);
          const partPct = totalHC > 0 ? ((totalPart / totalHC) * 100).toFixed(2) : "0.00";
          document.getElementById("kpi-participants").textContent = `${fmtInt.format(totalPart)} คน`;
          document.getElementById("kpi-participants-sub").textContent = `จากพนักงานทั้งหมด ${fmtInt.format(totalHC)} คน (${partPct}%)`;
        } else {
          document.getElementById("kpi-participants").textContent = `${fmtInt.format(uniqProps.size)} คน`;
          document.getElementById("kpi-participants-sub").textContent = `ผู้เสนอที่ไม่ซ้ำ (ตามตัวกรอง)`;
        }

        const hoursOnce = timeMinOnce / 60;
        document.getElementById("kpi-time").textContent = `${fmtInt.format(Math.round(timeMinOnce))} นาที`;
        document.getElementById("kpi-time-sub").textContent = `≈ ${fmtDec.format(hoursOnce)} ชั่วโมง/ครั้ง`;

        document.getElementById("kpi-cost").textContent = `${fmtInt.format(costBaht)} ฿`;
        document.getElementById("kpi-cost-sub").textContent = `จากข้อเสนอหมวดลดต้นทุน`;
      }

      function renderFallbackBars(containerId, labels, values, color) {
        const el = document.getElementById(containerId);
        const max = Math.max(...values, 1);
        el.innerHTML = '<div class="fallback-bars">' + labels.map((lbl, i) => `
          <div class="fallback-row">
            <span title="${escapeHtml(lbl)}" style="overflow:hidden;text-overflow:ellipsis;white-space:nowrap">${escapeHtml(lbl)}</span>
            <div class="fallback-track"><div class="fallback-fill" style="width:${(values[i] / max) * 100}%;background:${color || 'var(--brand)'}"></div></div>
            <span class="num">${fmtInt.format(values[i])}</span>
          </div>
        `).join("") + '</div>';
      }

      function renderCharts(rows) {
        const hasChartJs = typeof Chart !== "undefined";

        // 1. Monthly Trend
        const mLabels = MONTH_NAMES.slice(1, 12); // ม.ค. - พ.ย.
        const awardedIdx = L.statuses.indexOf("ให้รางวัลแล้ว");
        const pendingIdx = L.statuses.indexOf("รับข้อเสนอ");
        const rejectedIdx = L.statuses.indexOf("ไม่รับข้อเสนอ");

        const mAwarded = Array(11).fill(0);
        const mPending = Array(11).fill(0);
        const mRejected = Array(11).fill(0);
        const mTotal = Array(11).fill(0);

        rows.forEach(r => {
          const idx = r[0] - 1;
          if (idx >= 0 && idx < 11) {
            mTotal[idx]++;
            if (r[8] === awardedIdx) mAwarded[idx]++;
            else if (r[8] === pendingIdx) mPending[idx]++;
            else if (r[8] === rejectedIdx) mRejected[idx]++;
          }
        });

        if (!hasChartJs) {
          renderFallbackBars("wrap-monthly", mLabels, mTotal, "#0f4c81");
        } else {
          if (charts.monthly) charts.monthly.destroy();
          charts.monthly = new Chart(document.getElementById("chart-monthly"), {
            type: "bar",
            data: {
              labels: mLabels,
              datasets: [
                { label: "ให้รางวัลแล้ว", data: mAwarded, backgroundColor: "#059669", borderRadius: 4 },
                { label: "รับข้อเสนอ", data: mPending, backgroundColor: "#f59e0b", borderRadius: 4 },
                { label: "ไม่รับข้อเสนอ", data: mRejected, backgroundColor: "#ef4444", borderRadius: 4 }
              ]
            },
            options: {
              responsive: true,
              maintainAspectRatio: false,
              scales: {
                x: { stacked: true, grid: { display: false } },
                y: { stacked: true, beginAtZero: true, ticks: { precision: 0 } }
              },
              plugins: { legend: { position: "bottom" } }
            }
          });
        }

        // 2. Top 10 Departments
        const deptCounts = new Map();
        rows.forEach(r => {
          const d = L.depts[r[7]] || "ไม่ระบุ";
          deptCounts.set(d, (deptCounts.get(d) || 0) + 1);
        });
        const topDepts = Array.from(deptCounts.entries()).sort((a, b) => b[1] - a[1]).slice(0, 10);
        const dLabels = topDepts.map(x => x[0].replace(/^\(\d+\)\s*/, ""));
        const dVals = topDepts.map(x => x[1]);

        if (!hasChartJs) {
          renderFallbackBars("wrap-depts", dLabels, dVals, "#0d9488");
        } else {
          if (charts.depts) charts.depts.destroy();
          charts.depts = new Chart(document.getElementById("chart-depts"), {
            type: "bar",
            data: {
              labels: dLabels,
              datasets: [{ label: "จำนวนข้อเสนอ", data: dVals, backgroundColor: "#0f4c81", borderRadius: 4 }]
            },
            options: {
              indexAxis: "y",
              responsive: true,
              maintainAspectRatio: false,
              scales: { x: { beginAtZero: true, ticks: { precision: 0 } }, y: { grid: { display: false } } },
              plugins: { legend: { display: false } }
            }
          });
        }

        // 3. Q / D / C / E / S Breakdown
        const abbrLabelsMap = {
          D: "D : ลดเวลา/ส่งมอบ",
          Q: "Q : คุณภาพสินค้า/บริการ",
          C: "C : ลดต้นทุน",
          E: "E : สภาพการทำงาน/5ส.",
          S: "S : ความปลอดภัย"
        };
        const abbrCounts = { D: 0, Q: 0, C: 0, E: 0, S: 0 };
        rows.forEach(r => {
          const ab = L.abbrs[r[3]] || "D";
          abbrCounts[ab] = (abbrCounts[ab] || 0) + 1;
        });
        const aKeys = Object.keys(abbrCounts).filter(k => abbrCounts[k] > 0);
        const aLabels = aKeys.map(k => abbrLabelsMap[k] || k);
        const aVals = aKeys.map(k => abbrCounts[k]);

        if (!hasChartJs) {
          renderFallbackBars("wrap-abbr", aLabels, aVals, "#059669");
        } else {
          if (charts.abbr) charts.abbr.destroy();
          charts.abbr = new Chart(document.getElementById("chart-abbr"), {
            type: "doughnut",
            data: {
              labels: aLabels,
              datasets: [{
                data: aVals,
                backgroundColor: ["#0f4c81", "#0d9488", "#059669", "#f59e0b", "#dc2626"],
                borderWidth: 2,
                borderColor: "#ffffff"
              }]
            },
            options: {
              responsive: true,
              maintainAspectRatio: false,
              cutout: "60%",
              plugins: { legend: { position: "right" } }
            }
          });
        }

        // 4. AI Tools / Category
        const catCounts = new Map();
        rows.forEach(r => {
          const c = L.cats[r[2]] || "อื่นๆ";
          let shortC = c;
          if (c.startsWith("AI 2")) shortC = "Gemini Enterprise (AI 2)";
          else if (c.startsWith("AI 1")) shortC = "AI ทั่วไป (AI 1)";
          else if (c.startsWith("AI :")) shortC = "ใช้ AI ช่วยทำงาน (ม.ค.-มิ.ย.)";
          else shortC = c.split(":")[0].trim() + " (Kaizen ทั่วไป)";
          catCounts.set(shortC, (catCounts.get(shortC) || 0) + 1);
        });
        const sortedCats = Array.from(catCounts.entries()).sort((a, b) => b[1] - a[1]);
        const cLabels = sortedCats.map(x => x[0]);
        const cVals = sortedCats.map(x => x[1]);

        if (!hasChartJs) {
          renderFallbackBars("wrap-tools", cLabels, cVals, "#0d9488");
        } else {
          if (charts.tools) charts.tools.destroy();
          charts.tools = new Chart(document.getElementById("chart-tools"), {
            type: "bar",
            data: {
              labels: cLabels,
              datasets: [{ label: "จำนวนเรื่อง", data: cVals, backgroundColor: "#0d9488", borderRadius: 4 }]
            },
            options: {
              indexAxis: "y",
              responsive: true,
              maintainAspectRatio: false,
              scales: { x: { beginAtZero: true, ticks: { precision: 0 } }, y: { grid: { display: false } } },
              plugins: { legend: { display: false } }
            }
          });
        }
      }

      function renderTopProposers(rows) {
        const awardedIdx = L.statuses.indexOf("ให้รางวัลแล้ว");
        const map = new Map();
        rows.forEach(r => {
          const p = L.proposers[r[6]] || "-";
          const d = L.depts[r[7]] || "-";
          if (!map.has(p)) map.set(p, { name: p, dept: d, total: 0, awarded: 0 });
          const item = map.get(p);
          item.total++;
          if (r[8] === awardedIdx) item.awarded++;
        });
        const top = Array.from(map.values()).sort((a, b) => b.total - a.total).slice(0, 10);
        const tbody = document.getElementById("tbody-top-proposers");
        if (top.length === 0) {
          tbody.innerHTML = '<tr><td colspan="6" class="empty-state">ไม่พบข้อมูลตามเงื่อนไขที่เลือก</td></tr>';
          return;
        }
        tbody.innerHTML = top.map((x, i) => {
          const rate = x.total > 0 ? ((x.awarded / x.total) * 100).toFixed(1) : "0.0";
          return `<tr>
            <td><strong>#${i + 1}</strong></td>
            <td><strong>${escapeHtml(x.name)}</strong></td>
            <td>${escapeHtml(x.dept)}</td>
            <td class="num">${fmtInt.format(x.total)}</td>
            <td class="num">${fmtInt.format(x.awarded)}</td>
            <td class="num"><span class="badge badge-success">${rate}%</span></td>
          </tr>`;
        }).join("");
      }

      function renderParticipation() {
        const q = state.partSearch.trim().toLowerCase();
        const filtered = PARTICIPATION.filter(x => !q || x.dept.toLowerCase().includes(q));
        const tbody = document.getElementById("tbody-participation");
        if (filtered.length === 0) {
          tbody.innerHTML = '<tr><td colspan="4" class="empty-state">ไม่พบแผนกที่ค้นหา</td></tr>';
          return;
        }
        tbody.innerHTML = filtered.map(x => {
          const barClass = x.pct >= 50 ? "high" : (x.pct > 0 ? "" : "low");
          return `<tr>
            <td>${escapeHtml(x.dept)}</td>
            <td class="num">${x.hc > 0 ? fmtInt.format(x.hc) : "-"}</td>
            <td class="num"><strong>${fmtInt.format(x.total)}</strong></td>
            <td>
              <div style="display:flex;align-items:center;gap:8px;">
                <div class="progress-bar-bg"><div class="progress-bar-fill ${barClass}" style="width:${Math.min(x.pct, 100)}%"></div></div>
                <span class="num" style="min-width:44px;font-weight:600">${x.pct.toFixed(1)}%</span>
              </div>
            </td>
          </tr>`;
        }).join("");
      }

      function renderProdKPI() {
        const tbody = document.getElementById("tbody-prod-kpi");
        tbody.innerHTML = PROD_KPI.map(x => {
          const barClass = x.pct >= 100 ? "high" : "low";
          return `<tr>
            <td>${escapeHtml(x.dept)}</td>
            <td class="num">${fmtInt.format(x.target)}</td>
            <td class="num"><strong>${fmtInt.format(x.sent)}</strong></td>
            <td>
              <div style="display:flex;align-items:center;gap:8px;">
                <div class="progress-bar-bg"><div class="progress-bar-fill ${barClass}" style="width:${Math.min(x.pct, 100)}%"></div></div>
                <span class="num" style="min-width:52px;font-weight:600">${fmtInt.format(Math.round(x.pct))}%</span>
              </div>
            </td>
          </tr>`;
        }).join("");
      }

      function renderNotable() {
        const q = state.projSearch.trim().toLowerCase();
        const filtered = NOTABLE.filter(x => {
          if (state.month !== "all" && x.m !== Number(state.month)) return false;
          if (state.abbr !== "all" && x.abbr !== state.abbr) return false;
          if (state.status !== "all" && x.status !== L.statuses[Number(state.status)]) return false;
          if (!q) return true;
          return (
            x.title.toLowerCase().includes(q) ||
            x.doc.toLowerCase().includes(q) ||
            x.proposer.toLowerCase().includes(q) ||
            x.dept.toLowerCase().includes(q)
          );
        });
        const tbody = document.getElementById("tbody-notable");
        if (filtered.length === 0) {
          tbody.innerHTML = '<tr><td colspan="8" class="empty-state">ไม่พบโครงการเด่นที่ตรงกับตัวกรอง</td></tr>';
          return;
        }
        tbody.innerHTML = filtered.map(x => {
          const stClass = x.status === "ให้รางวัลแล้ว" ? "badge-success" : (x.status === "รับข้อเสนอ" ? "badge-warning" : "badge-danger");
          return `<tr>
            <td style="white-space:nowrap;font-family:monospace;font-size:12px;">${escapeHtml(x.doc)}</td>
            <td>${MONTH_NAMES[x.m] || x.m}</td>
            <td style="min-width:220px;"><strong>${escapeHtml(x.title)}</strong></td>
            <td><span class="badge badge-brand">${escapeHtml(x.abbr)}</span></td>
            <td class="num"><strong>${fmtDec.format(x.val)}</strong> <span style="color:var(--muted);font-size:11px">${escapeHtml(x.unit)}</span></td>
            <td style="white-space:nowrap">${escapeHtml(x.proposer)}</td>
            <td>${escapeHtml(x.dept)}</td>
            <td><span class="badge ${stClass}">${escapeHtml(x.status)}</span></td>
          </tr>`;
        }).join("");
      }

      function updateAll() {
        const rows = getFilteredRecords();
        renderKPIs(rows);
        renderCharts(rows);
        renderTopProposers(rows);
        renderNotable();
      }

      // Wire events
      populateFilters();
      renderParticipation();
      renderProdKPI();

      ["f-month", "f-company", "f-status", "f-abbr"].forEach(id => {
        document.getElementById(id).addEventListener("change", e => {
          const key = id.replace("f-", "");
          state[key] = e.target.value;
          updateAll();
        });
      });

      document.getElementById("btn-reset").addEventListener("click", () => {
        state.month = "all"; state.company = "all"; state.status = "all"; state.abbr = "all";
        document.getElementById("f-month").value = "all";
        document.getElementById("f-company").value = "all";
        document.getElementById("f-status").value = "all";
        document.getElementById("f-abbr").value = "all";
        updateAll();
      });

      document.getElementById("search-part").addEventListener("input", e => {
        state.partSearch = e.target.value;
        renderParticipation();
      });

      document.getElementById("search-projects").addEventListener("input", e => {
        state.projSearch = e.target.value;
        renderNotable();
      });

      document.querySelectorAll(".tab-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          document.querySelectorAll(".tab-btn").forEach(b => {
            b.classList.remove("active");
            b.setAttribute("aria-selected", "false");
          });
          document.querySelectorAll(".tab-panel").forEach(p => p.classList.remove("active"));
          btn.classList.add("active");
          btn.setAttribute("aria-selected", "true");
          document.getElementById("tab-" + btn.dataset.tab).classList.add("active");
        });
      });

      // Wait for Chart.js if deferred
      if (typeof Chart !== "undefined") {
        updateAll();
      } else {
        window.addEventListener("load", updateAll);
      }
    })();
  </script>
</body>
</html>
