<!DOCTYPE html>
<html lang="sw">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>J ROLLOVER</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/html-to-image/1.11.11/html-to-image.min.js"></script>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    html {
      -webkit-font-smoothing: antialiased;
      -moz-osx-font-smoothing: grayscale;
      text-rendering: optimizeLegibility;
    }

    body {
      font-family: 'Segoe UI', system-ui, -apple-system, BlinkMacSystemFont, sans-serif;
      background: #060d18;
      color: #fff;
      min-height: 100vh;
      padding: 12px 10px 32px;
      display: flex;
      flex-direction: column;
      align-items: center;
      background-image: 
        radial-gradient(circle at 50% 12%, rgba(0, 180, 230, 0.16) 0%, transparent 45%),
        radial-gradient(circle at 20% 85%, rgba(20, 90, 180, 0.14) 0%, transparent 50%),
        linear-gradient(180deg, #040912 0%, #091526 50%, #050b14 100%);
    }

    .container {
      width: 100%;
      max-width: 400px;
    }

    #capture-area {
      padding: 8px 6px;
      border-radius: 16px;
      background: #060d18;
      background-image: 
        radial-gradient(circle at 50% 12%, rgba(0, 180, 230, 0.16) 0%, transparent 45%),
        radial-gradient(circle at 20% 85%, rgba(20, 90, 180, 0.14) 0%, transparent 50%),
        linear-gradient(180deg, #040912 0%, #091526 50%, #050b14 100%);
    }

    /* ===== TITLE (Double Frame + Cyan/Gold Glow) ===== */
    .title-wrap {
      text-align: center;
      margin-bottom: 12px;
      position: relative;
    }

    .title-banner {
      display: inline-block;
      position: relative;
      background: linear-gradient(180deg, #0e223d 0%, #09172b 100%);
      border: 1.5px solid #e69d24;
      border-radius: 12px;
      padding: 9px 26px 10px;
      box-shadow: 
        0 0 0 3px rgba(10, 25, 47, 0.92),
        0 0 0 4.5px rgba(100, 175, 235, 0.5),
        0 8px 24px rgba(0, 195, 255, 0.28),
        inset 0 -4px 12px rgba(0, 195, 255, 0.22);
    }

    .title-banner h1 {
      font-size: 23px;
      font-weight: 800;
      letter-spacing: 1.5px;
      text-shadow: 0 2px 6px rgba(0, 0, 0, 0.7);
    }

    .title-banner .j {
      color: #ffffff;
    }

    .title-banner .rollover {
      color: #f59e0b;
      text-shadow: 0 0 12px rgba(245, 158, 11, 0.4);
    }

    /* ===== TABLE CARD (Compact Spacing) ===== */
    .table-card {
      background: linear-gradient(180deg, rgba(14, 30, 54, 0.98) 0%, rgba(9, 20, 38, 0.99) 100%);
      border: 1.5px solid rgba(72, 145, 215, 0.62);
      border-radius: 15px;
      overflow: hidden;
      box-shadow: 
        0 10px 30px rgba(0, 0, 0, 0.6),
        inset 0 1px 0 rgba(255, 255, 255, 0.12);
      margin-bottom: 10px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
    }

    thead {
      background: linear-gradient(180deg, rgba(18, 42, 74, 0.94) 0%, rgba(12, 28, 52, 0.94) 100%);
      border-bottom: 1px solid rgba(72, 145, 215, 0.3);
    }

    th {
      padding: 8px 4px;
      font-size: 10px;
      font-weight: 700;
      text-align: center;
      text-transform: uppercase;
      letter-spacing: 0.4px;
      line-height: 1.2;
    }

    th:nth-child(1),
    th:nth-child(2),
    th:nth-child(3) {
      color: #38bdf8;
    }

    th:nth-child(4),
    th:nth-child(5) {
      color: #fbbf24;
    }

    td {
      padding: 5px 4px;
      text-align: center;
      font-size: 12.5px;
      font-weight: 700;
      line-height: 1.15;
      border-bottom: 1px solid rgba(56, 115, 180, 0.16);
      background: transparent !important;
    }

    tr:last-child td {
      border-bottom: none;
      padding-bottom: 7px;
    }

    th:nth-child(1), td:nth-child(1) {
      border-right: 1px solid rgba(56, 115, 180, 0.15);
    }

    .day       { color: #60a5fa; font-weight: 700; }
    .stake     { color: #e2e8f0; }
    .odds      { color: #22d3ee; font-weight: 700; }
    .potential { color: #fbbf24; font-weight: 700; }

    /* Compact Outcome Pill Button */
    .outcome-btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      min-width: 80px;
      height: 25px;
      border-radius: 7px;
      border: 1.5px solid rgba(110, 145, 185, 0.5);
      background: rgba(15, 28, 48, 0.82);
      box-shadow: inset 0 2px 4px rgba(0, 0, 0, 0.45);
      color: transparent;
      font-size: 10.5px;
      font-weight: 700;
      cursor: pointer;
      transition: all 0.16s ease;
      user-select: none;
    }

    .outcome-btn.empty {
      border-color: rgba(110, 145, 185, 0.5);
    }

    .outcome-btn.win {
      background: linear-gradient(180deg, #10b981 0%, #059669 100%);
      border-color: #34d399;
      color: #fff;
      box-shadow: 0 0 12px rgba(16, 185, 129, 0.5);
    }

    .outcome-btn.lose {
      background: linear-gradient(180deg, #ef4444 0%, #dc2626 100%);
      border-color: #f87171;
      color: #fff;
      box-shadow: 0 0 12px rgba(239, 68, 68, 0.5);
    }

    .outcome-btn:active {
      transform: scale(0.94);
    }

    /* ===== LEGEND ===== */
    .legend {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 18px;
      margin: 4px 0 10px;
      font-size: 11px;
      font-weight: 500;
      color: #cbd5e1;
    }

    .legend span {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .dot {
      width: 10px;
      height: 10px;
    }

    .dot.empty {
      border-radius: 3px;
      border: 1.5px solid #64748b;
      background: rgba(15, 28, 48, 0.8);
    }

    .dot.win {
      border-radius: 50%;
      background: #22c55e;
      box-shadow: 0 0 8px rgba(34, 197, 94, 0.75);
    }

    .dot.lose {
      border-radius: 50%;
      background: #ef4444;
      box-shadow: 0 0 8px rgba(239, 68, 68, 0.75);
    }

    /* ===== BOOKING CODE (Circular Sportbet Logo + Text Below) ===== */
    .booking-wrap {
      display: flex;
      align-items: center;
      background: linear-gradient(180deg, #0d1b30 0%, #091322 100%);
      border-radius: 13px;
      padding: 7px 10px;
      border: 1.5px solid rgba(72, 130, 195, 0.45);
      box-shadow: 0 6px 22px rgba(0, 0, 0, 0.48);
      margin-bottom: 10px;
      gap: 10px;
    }

    .sportbet-circle-box {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-width: 72px;
      padding: 2px 4px;
      flex-shrink: 0;
    }

    .sportbet-circle {
      width: 44px;
      height: 44px;
      border-radius: 50%;
      background: radial-gradient(circle at 32% 28%, #ff262e 0%, #e40511 65%, #ad020b 100%);
      border: 1.5px solid rgba(255, 135, 140, 0.5);
      box-shadow: 0 0 14px rgba(228, 5, 17, 0.62);
      display: flex;
      align-items: center;
      justify-content: center;
    }

    .sportbet-circle svg {
      width: 30px;
      height: 30px;
      display: block;
      shape-rendering: geometricPrecision;
    }

    .sportbet-caption {
      color: #f8fafc;
      font-size: 9px;
      font-weight: 800;
      letter-spacing: 0.45px;
      line-height: 1.1;
      margin-top: 3px;
      text-transform: uppercase;
    }

    .booking-content {
      flex: 1;
      background: rgba(6, 13, 24, 0.8);
      border: 1px solid rgba(72, 130, 195, 0.35);
      border-radius: 9px;
      padding: 6px 12px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      text-align: center;
      box-shadow: inset 0 2px 6px rgba(0, 0, 0, 0.55);
      min-height: 54px;
      position: relative;
    }

    .booking-label {
      font-size: 11px;
      color: #e2e8f0;
      font-weight: 500;
      letter-spacing: 0.3px;
      margin-bottom: 2px;
      width: 100%;
      text-align: center;
    }

    .booking-input {
      width: 100%;
      background: transparent;
      border: none;
      outline: none;
      color: #4ade80;
      font-size: 24px;
      font-weight: 900;
      font-family: 'Arial Narrow', 'Impact', 'Segoe UI', system-ui, sans-serif;
      font-stretch: condensed;
      letter-spacing: 1px;
      line-height: 1.05;
      text-align: center;
      text-transform: uppercase;
      text-shadow: 0 0 12px rgba(74, 222, 128, 0.25);
    }

    .booking-input::placeholder {
      color: transparent;
    }

    /* Static display mirror used cleanly during export */
    .booking-export-text {
      display: none;
      width: 100%;
      color: #4ade80;
      font-size: 24px;
      font-weight: 900;
      font-family: 'Arial Narrow', 'Impact', 'Segoe UI', system-ui, sans-serif;
      font-stretch: condensed;
      letter-spacing: 1px;
      line-height: 1.05;
      text-align: center;
      text-transform: uppercase;
      min-height: 25px;
    }

    /* ===== FOOTER ===== */
    .footer {
      text-align: center;
      font-size: 10.5px;
      color: #8fa6c2;
      line-height: 1.5;
      margin-top: 4px;
    }

    .footer .responsible {
      color: #d97706;
      font-weight: 700;
      font-size: 10px;
      letter-spacing: 0.6px;
      margin: 2px 0;
    }

    /* ===== DOWNLOAD BUTTON ===== */
    .download-btn {
      display: block;
      width: 100%;
      max-width: 400px;
      margin: 14px auto 0;
      padding: 14px 20px;
      background: linear-gradient(90deg, #059669, #10b981);
      border: 1px solid #34d399;
      border-radius: 12px;
      color: white;
      font-size: 15px;
      font-weight: 700;
      cursor: pointer;
      box-shadow: 0 4px 18px rgba(16, 185, 129, 0.35);
      transition: 0.2s;
    }

    .download-btn:active {
      transform: scale(0.97);
    }

    .download-btn:disabled {
      background: #475569;
      border-color: #64748b;
      box-shadow: none;
      cursor: wait;
    }
  </style>
</head>
<body>
  <div class="container">

    <!-- ========== CAPTURE AREA (hii ndiyo itadownloadiwa) ========== -->
    <div id="capture-area">

      <!-- TITLE -->
      <div class="title-wrap">
        <div class="title-banner">
          <h1>
            <span class="j">J</span>
            <span class="rollover"> ROLLOVER</span>
          </h1>
        </div>
      </div>

      <!-- TABLE -->
      <div class="table-card">
        <table>
          <thead>
            <tr>
              <th>DAY</th>
              <th>STAKE<br/>(TSH)</th>
              <th>ODDS</th>
              <th>POTENTIAL<br/>WIN (TSH)</th>
              <th>OUTCOME</th>
            </tr>
          </thead>
          <tbody id="table-body"></tbody>
        </table>
      </div>

      <!-- Legend -->
      <div class="legend">
        <span><div class="dot empty"></div> Tupu</span>
        <span><div class="dot win"></div> WIN</span>
        <span><div class="dot lose"></div> LOSE</span>
      </div>

      <!-- BOOKING CODE -->
      <div class="booking-wrap">
        <div class="sportbet-circle-box">
          <div class="sportbet-circle" aria-label="SPORTBET Circular Logo">
            <svg viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
              <path d="M27.5 15.5H41.5C44.2614 15.5 46.5 17.7386 46.5 20.5V22.5H29.5C27.2909 22.5 25.5 24.2909 25.5 26.5C25.5 28.7091 27.2909 30.5 29.5 30.5H39.5C43.6421 30.5 47 33.8579 47 38V41.5C47 45.0899 44.0899 48 40.5 48H22.5C19.7386 48 17.5 45.7614 17.5 43V40.5H37.5C39.1569 40.5 40.5 39.1569 40.5 37.5C40.5 35.8431 39.1569 34.5 37.5 34.5H27C22.3056 34.5 18.5 30.6944 18.5 26V24.5C18.5 19.5294 22.5294 15.5 27.5 15.5Z" fill="#FFFFFF"/>
              <circle cx="51" cy="18.5" r="3.4" fill="#FFFFFF"/>
              <circle cx="13" cy="44.5" r="3.4" fill="#FFFFFF"/>
            </svg>
          </div>
          <span class="sportbet-caption">SPORTBET</span>
        </div>

        <div class="booking-content">
          <div class="booking-label">Booking Code</div>
          <input 
            type="text" 
            class="booking-input" 
            id="bookingCode" 
            placeholder="" 
            maxlength="12"
            autocomplete="off"
            spellcheck="false"
          />
          <div class="booking-export-text" id="bookingExportText"></div>
        </div>
      </div>

      <!-- Footer -->
      <div class="footer">
        <div>#JRollover &nbsp;•&nbsp; #10DayChallenge</div>
        <div class="responsible">GAMBLE RESPONSIBLY</div>
        <div>Full Rollover • Odds 2.00 • 10 Days</div>
      </div>

    </div>
    <!-- ========== END CAPTURE AREA ========== -->

    <!-- DOWNLOAD BUTTON (haitaonekana kwenye picha) -->
    <button class="download-btn" id="downloadBtn" onclick="downloadImage()">
      📥 Download Picha
    </button>

  </div>

  <script>
    const data = [
      { day: 1, stake: 1000, potential: 2000 },
      { day: 2, stake: 2000, potential: 4000 },
      { day: 3, stake: 4000, potential: 8000 },
      { day: 4, stake: 8000, potential: 16000 },
      { day: 5, stake: 16000, potential: 32000 },
      { day: 6, stake: 32000, potential: 64000 },
      { day: 7, stake: 64000, potential: 128000 },
      { day: 8, stake: 128000, potential: 256000 },
      { day: 9, stake: 256000, potential: 512000 },
      { day: 10, stake: 512000, potential: 1024000 }
    ];

    function formatNumber(n) {
      return n.toLocaleString('en-US');
    }

    const tbody = document.getElementById('table-body');

    data.forEach((row) => {
      const tr = document.createElement('tr');
      tr.innerHTML = `
        <td class="day">${row.day}</td>
        <td class="stake">${formatNumber(row.stake)}</td>
        <td class="odds">2.00</td>
        <td class="potential">${formatNumber(row.potential)}</td>
        <td>
          <button class="outcome-btn empty" data-state="0" onclick="toggleOutcome(this)">&nbsp;</button>
        </td>
      `;
      tbody.appendChild(tr);
    });

    function toggleOutcome(btn) {
      let state = parseInt(btn.getAttribute('data-state'));
      state = (state + 1) % 3;
      btn.setAttribute('data-state', state);

      btn.classList.remove('empty', 'win', 'lose');

      if (state === 0) {
        btn.classList.add('empty');
        btn.innerHTML = '&nbsp;';
      } else if (state === 1) {
        btn.classList.add('win');
        btn.textContent = 'WIN ✓';
      } else {
        btn.classList.add('lose');
        btn.textContent = 'LOSE ✗';
      }
    }

    // Save Booking Code
    const bookingInput = document.getElementById('bookingCode');
    const bookingExportText = document.getElementById('bookingExportText');
    bookingInput.value = localStorage.getItem('j_booking_code') || '';

    bookingInput.addEventListener('input', () => {
      const upper = bookingInput.value.toUpperCase();
      bookingInput.value = upper;
      localStorage.setItem('j_booking_code', upper);
    });

    // ========== EXACT SCREEN-FIDELITY HIGH-RES DOWNLOAD ==========
    async function downloadImage() {
      const btn = document.getElementById('downloadBtn');
      const area = document.getElementById('capture-area');

      btn.disabled = true;
      btn.textContent = 'Inatengeneza picha...';

      // Swap input for centered text node during render so text never shifts
      bookingExportText.textContent = bookingInput.value || ' ';
      bookingInput.style.display = 'none';
      bookingExportText.style.display = 'block';

      try {
        const pixelRatio = Math.min(Math.max(window.devicePixelRatio || 1, 3), 4);

        const dataUrl = await htmlToImage.toPng(area, {
          pixelRatio: pixelRatio,
          cacheBust: true,
          backgroundColor: '#060d18',
          style: {
            transform: 'none'
          }
        });

        const link = document.createElement('a');
        link.download = 'J_Rollover_' + new Date().toISOString().slice(0, 10) + '_HD.png';
        link.href = dataUrl;
        link.click();

      } catch (err) {
        alert('Hitilafu wakati wa kupakua picha: ' + err.message);
      } finally {
        bookingExportText.style.display = 'none';
        bookingInput.style.display = 'block';
        btn.disabled = false;
        btn.textContent = '📥 Download Picha';
      }
    }
  </script>
</body>
</html>

