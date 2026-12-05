# condo-cleaning-ledger
Mobile-friendly condo cleaning shift tracker and payment ledger
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Condo Cleaning & Business Ledger</title>
  <style>
    :root {
      --bg: #090d16;
      --card: #151f32;
      --card-border: #23334d;
      --text: #f1f5f9;
      --muted: #94a3b8;
      --green: #10b981;
      --orange: #f97316;
      --yellow: #f59e0b;
      --red: #ef4444;
      --blue: #3b82f6;
      --purple: #8b5cf6;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; }
    body { background: var(--bg); color: var(--text); padding: 12px; display: flex; justify-content: center; }
    .container { width: 100%; max-width: 490px; display: flex; flex-direction: column; gap: 14px; padding-bottom: 70px; }
    
    .card { background: var(--card); border: 1px solid var(--card-border); border-radius: 14px; padding: 16px; }
    h1 { font-size: 1.15rem; font-weight: 800; text-align: center; }
    h2 { font-size: 0.95rem; font-weight: 700; margin-bottom: 10px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.5px; }

    /* Badges */
    .status-badge { display: inline-block; padding: 5px 12px; border-radius: 999px; font-size: 0.8rem; font-weight: 700; text-transform: uppercase; }
    .status-out { background: rgba(239,68,68,0.2); color: var(--red); }
    .status-working { background: rgba(16,185,129,0.2); color: var(--green); }
    .status-personal { background: rgba(249,115,22,0.2); color: var(--orange); }
    .status-paid-break { background: rgba(245,158,11,0.2); color: var(--yellow); }

    /* Lifetime & Shift Earnings */
    .earnings-box { text-align: center; margin: 8px 0; }
    .pay-accrued { font-size: 2.6rem; font-weight: 900; color: var(--green); font-variant-numeric: tabular-nums; }
    .timer-val { font-size: 1.3rem; font-weight: 700; font-variant-numeric: tabular-nums; margin-top: 2px; }
    .subtext { font-size: 0.78rem; color: var(--muted); }
    
    .progress-bar-wrap { background: #1e293b; height: 8px; border-radius: 4px; overflow: hidden; margin: 8px 0; }
    .progress-bar { height: 100%; background: var(--green); width: 0%; transition: width 0.3s; }

    .stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }
    .stat-card { background: #0c1322; padding: 10px; border-radius: 8px; text-align: center; border: 1px solid #1e293b; }
    .stat-card .val { font-size: 1.1rem; font-weight: 800; margin-top: 2px; }

    /* Buttons */
    button { padding: 12px 14px; border: none; border-radius: 10px; font-size: 0.9rem; font-weight: 700; cursor: pointer; transition: opacity 0.2s; }
    button:active { opacity: 0.75; }
    .btn-green { background: var(--green); color: #000; width: 100%; }
    .btn-orange { background: var(--orange); color: #000; width: 100%; }
    .btn-yellow { background: var(--yellow); color: #000; width: 100%; }
    .btn-red { background: var(--red); color: #fff; width: 100%; }
    .btn-blue { background: var(--blue); color: #fff; width: 100%; }
    .btn-secondary { background: #23334d; color: var(--text); }

    /* Checklist */
    .task-group { margin-bottom: 12px; }
    .task-group h3 { font-size: 0.85rem; color: var(--blue); margin-bottom: 6px; }
    .task-row { display: flex; align-items: center; justify-content: space-between; padding: 7px 0; border-bottom: 1px solid #1e293b; font-size: 0.82rem; }
    .task-state-btn { padding: 4px 8px; border-radius: 6px; font-size: 0.72rem; font-weight: 700; cursor: pointer; }
    .state-none { background: #242f42; color: var(--muted); }
    .state-standard { background: rgba(59,130,246,0.3); color: #60a5fa; border: 1px solid var(--blue); }
    .state-deep { background: rgba(139,92,246,0.3); color: #c084fc; border: 1px solid var(--purple); }

    /* History & Ledger */
    .history-item { background: #0c1322; border: 1px solid #1e293b; border-radius: 8px; padding: 10px; margin-bottom: 8px; font-size: 0.82rem; }
    .history-header { display: flex; justify-content: space-between; font-weight: 700; margin-bottom: 4px; }
    .pay-tag { font-size: 0.7rem; padding: 2px 6px; border-radius: 4px; font-weight: 700; }
    .tag-paid { background: rgba(16,185,129,0.2); color: var(--green); }
    .tag-pending { background: rgba(245,158,11,0.2); color: var(--yellow); }

    .photo-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-top: 10px; }
    .photo-thumb { width: 100%; aspect-ratio: 1; object-fit: cover; border-radius: 8px; border: 1px solid var(--card-border); }

    textarea, select, input { width: 100%; background: #0c1322; border: 1px solid var(--card-border); color: #fff; padding: 8px; border-radius: 8px; font-size: 0.85rem; }
    
    .collapsible-box { display: none; margin-top: 10px; padding-top: 10px; border-top: 1px solid #1e293b; }
    .sub-box { background: #0c1322; border: 1px dashed #23334d; border-radius: 8px; padding: 10px; margin-top: 8px; }
  </style>
</head>
<body>

<div class="container">

  <!-- TOP SUMMARY: TOTAL EARNINGS TO DATE -->
  <div class="card" style="background: linear-gradient(180deg, #182740 0%, #151f32 100%);">
    <div style="display:flex; justify-content: space-between; align-items: center;">
      <h2 style="color: #cbd5e1; margin: 0;">Earnings Dashboard</h2>
      <span class="subtext" style="color: var(--green); font-weight: 700;">Rate: $20.00/hr</span>
    </div>
    
    <div class="stats-grid" style="margin-top: 10px;">
      <div class="stat-card">
        <div class="subtext">Total Paid (YTD)</div>
        <div id="totalPaidLedger" class="val" style="color: var(--green);">$0.00</div>
      </div>
      <div class="stat-card">
        <div class="subtext">Unpaid / Pending</div>
        <div id="totalPendingLedger" class="val" style="color: var(--yellow);">$0.00</div>
      </div>
    </div>
  </div>

  <!-- CURRENT SHIFT TRACKER -->
  <div class="card" style="text-align: center;">
    <div style="display:flex; justify-content: space-between; align-items: center;">
      <div class="subtext">CURRENT SHIFT EARNINGS</div>
      <div id="statusBadge" class="status-badge status-out">Clocked Out</div>
    </div>
    
    <div class="earnings-box">
      <div id="shiftEarnings" class="pay-accrued">$0.00</div>
      <div id="payableTimer" class="timer-val">00:00:00</div>
      
      <div class="progress-bar-wrap">
        <div id="progressBar" class="progress-bar"></div>
      </div>
      <div style="display: flex; justify-content: space-between; align-items: center;" class="subtext">
        <span>Target Shift:</span>
        <select id="goalSelect" onchange="updateGoal()" style="width: auto; padding: 2px 6px;">
          <option value="3">3 Hours</option>
          <option value="4">4 Hours</option>
          <option value="5" selected>5 Hours</option>
          <option value="6">6 Hours</option>
        </select>
      </div>
    </div>

    <div class="stats-grid">
      <div class="stat-card">
        <div class="subtext">Personal (Unpaid Pause)</div>
        <div id="personalTimer" class="val" style="color: var(--orange);">00:00:00</div>
      </div>
      <div class="stat-card">
        <div class="subtext">Paid 15m Break</div>
        <div id="paidBreakTimer" class="val" style="color: var(--yellow);">00:00:00</div>
      </div>
    </div>
  </div>

  <!-- ACTION BUTTONS & MANUAL LIVE BREAK ADJUSTMENT -->
  <div class="card" style="display: flex; flex-direction: column; gap: 8px;">
    <div id="controlPanel" style="display: flex; flex-direction: column; gap: 8px;">
      <!-- Populated dynamically -->
    </div>
    
    <!-- MANUAL BREAK ADDER FOR ACTIVE SHIFT -->
    <div id="activeShiftManualBox" style="display: none; border-top: 1px solid #1e293b; padding-top: 8px; margin-top: 4px;">
      <button class="btn-secondary" style="width: 100%; font-size: 0.8rem; padding: 8px;" onclick="toggleActiveManualBreak()">
        ⏱️ Add Missed Break to Active Shift (Start / End Times)
      </button>
      <div id="activeManualBreakForm" class="sub-box" style="display: none;">
        <div class="subtext" style="margin-bottom: 4px;">Break Type:</div>
        <select id="activeBreakType" style="margin-bottom: 6px;">
          <option value="PERSONAL">Unpaid Personal Time (Calls / Bathroom / Errand)</option>
          <option value="PAID_BREAK">Paid 15m Entitled Break</option>
        </select>
        <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 6px;">
          <div>
            <div class="subtext">Went on Break:</div>
            <input type="time" id="activeBreakStart">
          </div>
          <div>
            <div class="subtext">Returned / Got Off:</div>
            <input type="time" id="activeBreakEnd">
          </div>
        </div>
        <button class="btn-orange" style="font-size: 0.8rem; padding: 8px;" onclick="applyManualBreakToActiveShift()">Apply Break to Today's Shift</button>
      </div>
    </div>
  </div>

  <!-- LOG MISSED / PAST SHIFTS WITH MANUAL BREAKS -->
  <div class="card">
    <div style="display:flex; justify-content: space-between; align-items: center;">
      <h2>Log Past / Missed Shift</h2>
      <button class="btn-secondary" style="font-size: 0.75rem; padding: 4px 10px;" onclick="toggleMissedDayForm()">
        <span id="missedToggleText">➕ Add Past Shift</span>
      </button>
    </div>

    <div id="missedDayBox" class="collapsible-box">
      <div class="subtext" style="margin-bottom: 4px;">Date of Shift:</div>
      <input type="date" id="manualDate" style="margin-bottom: 8px;">

      <!-- Exact Shift Clock In/Out Times -->
      <div class="subtext" style="margin-bottom: 4px;">Shift Start & End Times:</div>
      <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 8px;">
        <div>
          <div class="subtext">Shift Start:</div>
          <input type="time" id="manualShiftStart" value="09:00" onchange="calculateManualShiftHours()">
        </div>
        <div>
          <div class="subtext">Shift End:</div>
          <input type="time" id="manualShiftEnd" value="14:00" onchange="calculateManualShiftHours()">
        </div>
      </div>

      <!-- Manual Break Section -->
      <div class="sub-box" style="margin-bottom: 8px;">
        <div style="display:flex; justify-content: space-between; align-items: center; margin-bottom: 6px;">
          <strong style="font-size: 0.8rem; color: var(--orange);">Break Start & End Times:</strong>
          <label style="font-size: 0.75rem; color: var(--muted);">
            <input type="checkbox" id="hadBreakCheckbox" onchange="toggleManualBreakFields()" checked style="width: auto; margin-right: 4px;"> Took Break
          </label>
        </div>
        
        <div id="manualBreakFields">
          <div class="subtext" style="margin-bottom: 4px;">Break Type:</div>
          <select id="manualPastBreakType" style="margin-bottom: 6px;" onchange="calculateManualShiftHours()">
            <option value="PERSONAL">Unpaid Personal Break (Deducted from Pay)</option>
            <option value="PAID_BREAK">Paid 15m Entitled Break (Included in Pay)</option>
          </select>
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 6px;">
            <div>
              <div class="subtext">Went on Break:</div>
              <input type="time" id="manualBreakStart" value="11:30" onchange="calculateManualShiftHours()">
            </div>
            <div>
              <div class="subtext">Got Off Break:</div>
              <input type="time" id="manualBreakEnd" value="12:00" onchange="calculateManualShiftHours()">
            </div>
          </div>
        </div>
      </div>

      <!-- Calculated Net Hours & Pay -->
      <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 8px;">
        <div>
          <div class="subtext" style="margin-bottom: 4px;">Net Work Hours:</div>
          <input type="number" id="manualHours" step="0.01" min="0" value="4.50" oninput="updateManualPayFromHours()">
        </div>
        <div>
          <div class="subtext" style="margin-bottom: 4px;">Amount Due ($20/hr):</div>
          <input type="text" id="manualPayPreview" value="$90.00" disabled style="color: var(--green); font-weight: 700;">
        </div>
      </div>

      <div class="subtext" style="margin-bottom: 4px;">What did he clean?</div>
      <select id="manualScope" style="margin-bottom: 8px;">
        <option value="Full Condo Standard Clean (1,400 sq ft)">Full Condo Standard Clean (1,400 sq ft)</option>
        <option value="Downstairs Only (Wood, Kitchen, Half Bath)">Downstairs Only (Wood, Kitchen, Half Bath)</option>
        <option value="Upstairs Only (Carpets, 3 Bed, 2 Full Baths)">Upstairs Only (Carpets, 3 Bed, 2 Full Baths)</option>
        <option value="Kitchen Deep Clean (Fridge, Stove, Cabinets)">Kitchen Deep Clean (Fridge, Stove, Cabinets)</option>
        <option value="Deep Clean Baseboards & Windows/Drapes">Deep Clean Baseboards & Windows/Drapes</option>
        <option value="Custom Clean">Custom Clean (Specified in notes)</option>
      </select>

      <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 8px;">
        <div>
          <div class="subtext" style="margin-bottom: 4px;">Payment Method:</div>
          <select id="manualMethod">
            <option value="Apple Pay">Apple Pay</option>
            <option value="Cash">Cash</option>
            <option value="Zelle">Zelle</option>
            <option value="Venmo">Venmo</option>
          </select>
        </div>
        <div>
          <div class="subtext" style="margin-bottom: 4px;">Payment Status:</div>
          <select id="manualStatus">
            <option value="Paid">Mark as PAID</option>
            <option value="Pending">Mark as PENDING</option>
          </select>
        </div>
      </div>

      <div class="subtext" style="margin-bottom: 4px;">Notes / Specifics (optional):</div>
      <input type="text" id="manualNotes" placeholder="e.g. Took 30m personal break for phone calls, cleaned oven" style="margin-bottom: 10px;">

      <button class="btn-green" onclick="saveManualShift()">✓ Save Shift with Breaks to Records</button>
    </div>
  </div>

  <!-- CURRENT SHIFT WORK DETAILS -->
  <div class="card">
    <h2>Active Shift Notes & Details</h2>
    <div class="subtext" style="margin-bottom: 4px;">Shift Scope (for today):</div>
    <select id="shiftScope" style="margin-bottom: 10px;">
      <option value="Full Condo Standard Clean (1,400 sq ft)">Full Condo Standard Clean (1,400 sq ft)</option>
      <option value="Downstairs Only (Wood, Kitchen, Half Bath)">Downstairs Only (Wood, Kitchen, Half Bath)</option>
      <option value="Upstairs Only (Carpets, 3 Bed, 2 Full Baths)">Upstairs Only (Carpets, 3 Bed, 2 Full Baths)</option>
      <option value="Kitchen Deep Clean (Fridge, Stove, Cabinets)">Kitchen Deep Clean (Fridge, Stove, Cabinets)</option>
      <option value="Deep Clean Baseboards & Windows/Drapes">Deep Clean Baseboards & Windows/Drapes</option>
      <option value="Custom Clean (See notes below)">Custom Clean (See notes below)</option>
    </select>

    <div class="subtext" style="margin-bottom: 4px;">Active Shift Payment Method:</div>
    <div style="display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-bottom: 10px;">
      <select id="payMethod">
        <option value="Apple Pay">Apple Pay</option>
        <option value="Cash">Cash</option>
        <option value="Zelle">Zelle</option>
        <option value="Venmo">Venmo</option>
      </select>
      <select id="payStatus">
        <option value="Paid">Mark as PAID</option>
        <option value="Pending">Mark as PENDING</option>
      </select>
    </div>

    <div class="subtext" style="margin-bottom: 4px;">Notes & Communication:</div>
    <textarea id="notesField" rows="2" placeholder="e.g., Ran out of cleaner, took trash out." oninput="saveNotes()"></textarea>
  </div>

  <!-- CHECKLIST -->
  <div class="card">
    <div style="display:flex; justify-content: space-between; align-items: center; margin-bottom: 8px;">
      <h2>1,400 sq ft Condo Checklist</h2>
      <button class="btn-secondary" style="font-size: 0.7rem; padding: 4px 8px;" onclick="resetChecklist()">Reset</button>
    </div>
    
    <div class="task-group">
      <h3>Downstairs (Wood / Kitchen / Half Bath)</h3>
      <div id="downstairsTasks"></div>
    </div>

    <div class="task-group">
      <h3>Upstairs (Carpets / 3 Bed / 2 Bath)</h3>
      <div id="upstairsTasks"></div>
    </div>
  </div>

  <!-- PHOTOS -->
  <div class="card">
    <h2>Detailed Clean Photos</h2>
    <input type="file" id="cameraInput" accept="image/*" capture="environment" onchange="handlePhotoUpload(event)" style="display: none;">
    <button class="btn-blue" onclick="document.getElementById('cameraInput').click()">📸 Take Cleaning Photo</button>
    <div class="photo-grid" id="photoGallery"></div>
  </div>

  <!-- HISTORICAL SHIFT LEDGER & TAX EXPORT -->
  <div class="card">
    <div style="display:flex; justify-content: space-between; align-items: center; margin-bottom: 10px;">
      <h2>Payment Ledger & Tax Receipts</h2>
      <button class="btn-secondary" style="font-size: 0.72rem; padding: 4px 8px;" onclick="exportTaxReceipt()">Export Receipt</button>
    </div>
    <div id="historyList"></div>
  </div>

</div>

<script>
  const RATE_PER_HOUR = 20.00;

  const DEFAULT_TASKS = {
    downstairs: [
      { id: 'd1', name: 'Wood floors: Sweep & Mop', status: 'none' },
      { id: 'd2', name: 'Kitchen: Clean Stove', status: 'none' },
      { id: 'd3', name: 'Kitchen: Clean Fridge (Inside/Out)', status: 'none' },
      { id: 'd4', name: 'Kitchen: White Cabinets & Floating Shelves', status: 'none' },
      { id: 'd5', name: 'Living: Wipe Dining Table & Sofa', status: 'none' },
      { id: 'd6', name: 'Living: Dust Fireplace', status: 'none' },
      { id: 'd7', name: 'Downstairs: 2 Windows & Drapes Dusted', status: 'none' },
      { id: 'd8', name: 'Downstairs: Wipe Baseboards', status: 'none' },
      { id: 'd9', name: 'Half Bath: Toilet, Sink, Mirror, Mop Floor', status: 'none' },
      { id: 'd10', name: 'Trash: Empty all bins & carry OUTSIDE', status: 'none' }
    ],
    upstairs: [
      { id: 'u1', name: 'Carpets: Vacuum all 3 Bedrooms & Hallway', status: 'none' },
      { id: 'u2', name: 'Master: Dust Dressers & Work Desk', status: 'none' },
      { id: 'u3', name: 'Master: Dust Treadmill', status: 'none' },
      { id: 'u4', name: 'Master: Window & Drapes cleaned', status: 'none' },
      { id: 'u5', name: 'Upstairs: Dust & Windex surfaces', status: 'none' },
      { id: 'u6', name: 'Upstairs: 2 Windows & Drapes', status: 'none' },
      { id: 'u7', name: 'Full Bath 1: Toilet, Tub, Sink, Mop Floor', status: 'none' },
      { id: 'u8', name: 'Full Bath 2: Toilet, Shower, Sink, Mop Floor', status: 'none' },
      { id: 'u9', name: 'Bathrooms: Dust Cabinets', status: 'none' },
      { id: 'u10', name: 'Trash: Empty Upstairs to outside bins', status: 'none' }
    ]
  };

  let state = JSON.parse(localStorage.getItem('condo_clean_ledger_v4')) || {
    status: 'OUT',
    targetHours: 5,
    shiftStartTime: null,
    totalPayableMs: 0,
    totalPersonalMs: 0,
    totalPaidBreakMs: 0,
    lastTick: null,
    notes: '',
    tasks: DEFAULT_TASKS,
    photos: [],
    shifts: []
  };

  function saveState() {
    localStorage.setItem('condo_clean_ledger_v4', JSON.stringify(state));
  }

  function formatDuration(ms) {
    const totalSec = Math.floor(ms / 1000);
    const hrs = String(Math.floor(totalSec / 3600)).padStart(2, '0');
    const mins = String(Math.floor((totalSec % 3600) / 60)).padStart(2, '0');
    const secs = String(totalSec % 60).padStart(2, '0');
    return `${hrs}:${mins}:${secs}`;
  }

  function timeStringToMinutes(timeStr) {
    if (!timeStr) return 0;
    const [h, m] = timeStr.split(':').map(Number);
    return h * 60 + m;
  }

  function updateGoal() {
    state.targetHours = parseFloat(document.getElementById('goalSelect').value);
    saveState();
  }

  // --- MANUAL BREAKS ON ACTIVE SHIFTS ---
  function toggleActiveManualBreak() {
    const form = document.getElementById('activeManualBreakForm');
    form.style.display = form.style.display === 'block' ? 'none' : 'block';
  }

  function applyManualBreakToActiveShift() {
    const startStr = document.getElementById('activeBreakStart').value;
    const endStr = document.getElementById('activeBreakEnd').value;
    const type = document.getElementById('activeBreakType').value;

    if (!startStr || !endStr) {
      alert("Please select both a break start and end time.");
      return;
    }

    const startMin = timeStringToMinutes(startStr);
    const endMin = timeStringToMinutes(endStr);
    let diffMin = endMin - startMin;

    if (diffMin <= 0) {
      alert("Break end time must be after break start time.");
      return;
    }

    const breakMs = diffMin * 60 * 1000;

    if (type === 'PERSONAL') {
      state.totalPersonalMs += breakMs;
      // If the timer was running during that time, deduct from payable time
      if (state.totalPayableMs >= breakMs) {
        state.totalPayableMs -= breakMs;
      }
      alert(`Deducted ${diffMin} minutes of unpaid personal time from active shift.`);
    } else {
      state.totalPaidBreakMs += breakMs;
      alert(`Recorded ${diffMin} minutes of paid rest break.`);
    }

    saveState();
    toggleActiveManualBreak();
    document.getElementById('activeBreakStart').value = '';
    document.getElementById('activeBreakEnd').value = '';
  }

  // --- MANUAL SHIFT & BREAK CALCULATION ---
  function initMissedDayDefaults() {
    const yest = new Date();
    yest.setDate(yest.getDate() - 1);
    const yyyy = yest.getFullYear();
    const mm = String(yest.getMonth() + 1).padStart(2, '0');
    const dd = String(yest.getDate()).padStart(2, '0');
    document.getElementById('manualDate').value = `${yyyy}-${mm}-${dd}`;
    calculateManualShiftHours();
  }

  function toggleMissedDayForm() {
    const box = document.getElementById('missedDayBox');
    const btn = document.getElementById('missedToggleText');
    if (box.style.display === 'block') {
      box.style.display = 'none';
      btn.textContent = '➕ Add Past Shift';
    } else {
      box.style.display = 'block';
      btn.textContent = '✖ Close';
    }
  }

  function toggleManualBreakFields() {
    const checked = document.getElementById('hadBreakCheckbox').checked;
    document.getElementById('manualBreakFields').style.display = checked ? 'block' : 'none';
    calculateManualShiftHours();
  }

  function calculateManualShiftHours() {
    const shiftStart = timeStringToMinutes(document.getElementById('manualShiftStart').value);
    const shiftEnd = timeStringToMinutes(document.getElementById('manualShiftEnd').value);
    
    let grossMinutes = shiftEnd - shiftStart;
    if (grossMinutes <= 0) grossMinutes = 0;

    let unpaidBreakMinutes = 0;
    const hadBreak = document.getElementById('hadBreakCheckbox').checked;
    const breakType = document.getElementById('manualPastBreakType').value;

    if (hadBreak && breakType === 'PERSONAL') {
      const bStart = timeStringToMinutes(document.getElementById('manualBreakStart').value);
      const bEnd = timeStringToMinutes(document.getElementById('manualBreakEnd').value);
      if (bEnd > bStart) {
        unpaidBreakMinutes = bEnd - bStart;
      }
    }

    const netMinutes = Math.max(0, grossMinutes - unpaidBreakMinutes);
    const netHours = parseFloat((netMinutes / 60).toFixed(2));

    document.getElementById('manualHours').value = netHours;
    updateManualPayFromHours();
  }

  function updateManualPayFromHours() {
    const hrs = parseFloat(document.getElementById('manualHours').value) || 0;
    const total = hrs * RATE_PER_HOUR;
    document.getElementById('manualPayPreview').value = `$${total.toFixed(2)}`;
  }

  function saveManualShift() {
    const dateInput = document.getElementById('manualDate').value;
    if (!dateInput) {
      alert("Please select a date for the shift.");
      return;
    }

    const hrs = parseFloat(document.getElementById('manualHours').value);
    if (hrs <= 0) {
      alert("Please enter valid hours worked.");
      return;
    }

    const parts = dateInput.split('-');
    const formattedDate = `${parts[1]}/${parts[2]}/${parts[0]}`;
    const totalPay = parseFloat((hrs * RATE_PER_HOUR).toFixed(2));
    const scope = document.getElementById('manualScope').value;
    const method = document.getElementById('manualMethod').value;
    const payStatus = document.getElementById('manualStatus').value;
    
    const hadBreak = document.getElementById('hadBreakCheckbox').checked;
    const bStart = document.getElementById('manualBreakStart').value;
    const bEnd = document.getElementById('manualBreakEnd').value;
    const bType = document.getElementById('manualPastBreakType').value;
    
    let breakNote = '';
    let personalHours = 0;
    if (hadBreak) {
      const diff = timeStringToMinutes(bEnd) - timeStringToMinutes(bStart);
      if (diff > 0) {
        personalHours = (diff / 60).toFixed(2);
        breakNote = ` [Break: ${bStart}-${bEnd} (${bType === 'PERSONAL' ? 'Unpaid Personal' : 'Paid Rest'})]`;
      }
    }

    const userNote = document.getElementById('manualNotes').value;
    const finalNote = (userNote ? userNote + ' ' : '') + breakNote;

    const record = {
      id: Date.now(),
      date: formattedDate,
      hours: hrs,
      personalHours: personalHours,
      rate: RATE_PER_HOUR,
      amount: totalPay,
      method: method,
      status: payStatus,
      scope: scope,
      notes: finalNote.trim() || 'Manual shift entry'
    };

    if (!state.shifts) state.shifts = [];
    state.shifts.unshift(record);
    saveState();
    renderUI();

    alert(`Saved shift for ${formattedDate} (${hrs} hrs = $${totalPay.toFixed(2)})!`);
    document.getElementById('manualNotes').value = '';
    toggleMissedDayForm();
  }

  function deleteShift(shiftId) {
    if (confirm("Delete this shift entry from the records?")) {
      state.shifts = state.shifts.filter(s => s.id !== shiftId);
      saveState();
      renderUI();
    }
  }

  // --- LIVE SHIFT TICKING ---
  function updateAccumulatedTime(now) {
    if (!state.lastTick) return;
    const diff = now - state.lastTick;

    if (state.status === 'WORKING') {
      state.totalPayableMs += diff;
    } else if (state.status === 'PAID_BREAK') {
      state.totalPayableMs += diff;
      state.totalPaidBreakMs += diff;
    } else if (state.status === 'PERSONAL') {
      state.totalPersonalMs += diff;
    }
    state.lastTick = now;
  }

  function setStatus(newStatus) {
    const now = Date.now();
    updateAccumulatedTime(now);

    if (newStatus === 'WORKING' && state.status === 'OUT') {
      state.shiftStartTime = now;
      state.totalPayableMs = 0;
      state.totalPersonalMs = 0;
      state.totalPaidBreakMs = 0;
    }

    state.status = newStatus;
    state.lastTick = now;
    saveState();
    renderUI();
  }

  function clockOutAndRecord() {
    const now = Date.now();
    updateAccumulatedTime(now);

    const payableHours = parseFloat((state.totalPayableMs / (1000 * 60 * 60)).toFixed(2));
    const personalHours = parseFloat((state.totalPersonalMs / (1000 * 60 * 60)).toFixed(2));
    const totalPay = parseFloat((payableHours * RATE_PER_HOUR).toFixed(2));

    const method = document.getElementById('payMethod').value;
    const payStatus = document.getElementById('payStatus').value;
    const scope = document.getElementById('shiftScope').value;

    const shiftRecord = {
      id: Date.now(),
      date: new Date().toLocaleDateString(),
      hours: payableHours,
      personalHours: personalHours,
      rate: RATE_PER_HOUR,
      amount: totalPay,
      method: method,
      status: payStatus,
      scope: scope,
      notes: state.notes || ''
    };

    if (!state.shifts) state.shifts = [];
    state.shifts.unshift(shiftRecord);

    state.status = 'OUT';
    state.lastTick = null;
    state.totalPayableMs = 0;
    state.totalPersonalMs = 0;
    state.totalPaidBreakMs = 0;
    state.notes = '';
    
    saveState();
    renderUI();
    alert(`Shift logged! ${shiftRecord.status === 'Paid' ? 'Paid' : 'Pending'}: $${totalPay.toFixed(2)} via ${method}`);
  }

  function togglePaymentStatus(shiftId) {
    const shift = state.shifts.find(s => s.id === shiftId);
    if (!shift) return;
    shift.status = shift.status === 'Paid' ? 'Pending' : 'Paid';
    saveState();
    renderUI();
  }

  function toggleTask(area, id) {
    const task = state.tasks[area].find(t => t.id === id);
    if (!task) return;
    if (task.status === 'none') task.status = 'standard';
    else if (task.status === 'standard') task.status = 'deep';
    else task.status = 'none';

    saveState();
    renderTasks();
  }

  function resetChecklist() {
    if (confirm("Reset all cleaning items to Not Done?")) {
      state.tasks = JSON.parse(JSON.stringify(DEFAULT_TASKS));
      saveState();
      renderTasks();
    }
  }

  function saveNotes() {
    state.notes = document.getElementById('notesField').value;
    saveState();
  }

  function handlePhotoUpload(event) {
    const file = event.target.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = function(e) {
      const img = new Image();
      img.onload = function() {
        const canvas = document.createElement('canvas');
        const ctx = canvas.getContext('2d');
        const maxW = 500;
        const scale = maxW / img.width;
        canvas.width = maxW;
        canvas.height = img.height * scale;
        ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
        
        const compressed = canvas.toDataURL('image/jpeg', 0.7);
        if (!state.photos) state.photos = [];
        state.photos.push(compressed);
        saveState();
        renderPhotos();
      };
      img.src = e.target.result;
    };
    reader.readAsDataURL(file);
  }

  function renderPhotos() {
    const container = document.getElementById('photoGallery');
    container.innerHTML = (state.photos || []).map(p => `
      <img src="${p}" class="photo-thumb" alt="Clean Detail" />
    `).join('');
  }

  function renderTasks() {
    ['downstairs', 'upstairs'].forEach(area => {
      const container = document.getElementById(`${area}Tasks`);
      container.innerHTML = state.tasks[area].map(t => {
        let label = 'Not Done';
        let cls = 'state-none';
        if (t.status === 'standard') { label = 'Standard'; cls = 'state-standard'; }
        if (t.status === 'deep') { label = 'Deep Clean'; cls = 'state-deep'; }

        return `
          <div class="task-row">
            <span>${t.name}</span>
            <button class="task-state-btn ${cls}" onclick="toggleTask('${area}', '${t.id}')">${label}</button>
          </div>
        `;
      }).join('');
    });
  }

  function renderLedger() {
    let paidTotal = 0;
    let pendingTotal = 0;

    (state.shifts || []).forEach(s => {
      if (s.status === 'Paid') paidTotal += s.amount;
      else pendingTotal += s.amount;
    });

    document.getElementById('totalPaidLedger').textContent = `$${paidTotal.toFixed(2)}`;
    document.getElementById('totalPendingLedger').textContent = `$${pendingTotal.toFixed(2)}`;

    const historyBox = document.getElementById('historyList');
    if (!state.shifts || state.shifts.length === 0) {
      historyBox.innerHTML = '<div style="color: var(--muted); text-align: center; font-size: 0.8rem; padding: 10px;">No completed shifts recorded yet.</div>';
      return;
    }

    historyBox.innerHTML = state.shifts.map(s => `
      <div class="history-item">
        <div class="history-header">
          <span>${s.date} • ${s.hours} hrs @ $20/hr</span>
          <span style="color: var(--green);">$${s.amount.toFixed(2)}</span>
        </div>
        <div style="font-size: 0.76rem; color: var(--muted); margin-bottom: 2px;">${s.scope}</div>
        ${s.notes ? `<div style="font-size: 0.72rem; color: #cbd5e1; margin-bottom: 4px;"><em>"${s.notes}"</em></div>` : ''}
        <div style="display:flex; justify-content: space-between; align-items: center; margin-top: 6px;">
          <span>Method: <strong>${s.method}</strong></span>
          <div style="display: flex; gap: 6px; align-items: center;">
            <button class="pay-tag ${s.status === 'Paid' ? 'tag-paid' : 'tag-pending'}" onclick="togglePaymentStatus(${s.id})">
              ${s.status === 'Paid' ? '✓ PAID' : '⏳ PENDING'}
            </button>
            <button style="background: none; border: none; color: var(--red); font-size: 0.75rem; cursor: pointer; padding: 0 4px;" onclick="deleteShift(${s.id})">✕</button>
          </div>
        </div>
      </div>
    `).join('');
  }

  function exportTaxReceipt() {
    if (!state.shifts || state.shifts.length === 0) {
      alert("No shifts to generate a tax receipt for.");
      return;
    }

    let total = 0;
    let lines = state.shifts.map(s => {
      total += s.amount;
      return `${s.date} | ${s.hours} hrs | $${s.amount.toFixed(2)} | ${s.method} (${s.status}) | ${s.scope}`;
    }).join('\n');

    const taxDoc = 
`=========================================
CLEANING SERVICE INVOICE & TAX RECEIPT
Service Provider: [Brother's Business Name / Sole Prop]
Client Name: [Your Name]
Location: 1,400 sq ft Condo
Rate: $20.00 / hour
=========================================
ITEMIZED SERVICES & SHIFTS:
${lines}
-----------------------------------------
TOTAL BILLED / EARNED (YTD): $${total.toFixed(2)}
=========================================
Statement for business records, invoice archives, and Schedule C tax filing.`;

    navigator.clipboard.writeText(taxDoc).then(() => {
      alert("Tax Statement copied to clipboard! You can paste it into an email, Notes, or a text message.");
    }).catch(() => {
      alert("Could not copy directly. Check ledger entries below.");
    });
  }

  function renderUI() {
    const badge = document.getElementById('statusBadge');
    const controls = document.getElementById('controlPanel');
    const activeManualBox = document.getElementById('activeShiftManualBox');
    document.getElementById('goalSelect').value = state.targetHours || 5;

    if (state.status === 'OUT') {
      badge.textContent = 'Clocked Out';
      badge.className = 'status-badge status-out';
      activeManualBox.style.display = 'none';
      controls.innerHTML = `
        <button class="btn-green" onclick="setStatus('WORKING')">Clock In & Start Shift</button>
      `;
    } else {
      activeManualBox.style.display = 'block';

      if (state.status === 'WORKING') {
        badge.textContent = 'Active Working';
        badge.className = 'status-badge status-working';
        controls.innerHTML = `
          <button class="btn-orange" onclick="setStatus('PERSONAL')">Pause for Personal Time (Calls / Bathroom)</button>
          <button class="btn-yellow" onclick="setStatus('PAID_BREAK')">Take 15m Paid Rest Break</button>
          <button class="btn-red" onclick="clockOutAndRecord()">Clock Out & Finish Shift</button>
        `;
      } else if (state.status === 'PERSONAL') {
        badge.textContent = 'Paused (Personal Time)';
        badge.className = 'status-badge status-personal';
        controls.innerHTML = `
          <button class="btn-green" onclick="setStatus('WORKING')">Resume Cleaning / Work</button>
          <button class="btn-red" onclick="clockOutAndRecord()">Clock Out & Finish Shift</button>
        `;
      } else if (state.status === 'PAID_BREAK') {
        badge.textContent = '15m Paid Break';
        badge.className = 'status-badge status-paid-break';
        controls.innerHTML = `
          <button class="btn-green" onclick="setStatus('WORKING')">Resume Cleaning / Work</button>
          <button class="btn-red" onclick="clockOutAndRecord()">Clock Out & Finish Shift</button>
        `;
      }
    }

    renderTasks();
    renderPhotos();
    renderLedger();
  }

  setInterval(() => {
    if (state.status !== 'OUT') {
      const now = Date.now();
      updateAccumulatedTime(now);
      saveState();
    }

    const payableHours = state.totalPayableMs / (1000 * 60 * 60);
    const moneyEarned = (payableHours * RATE_PER_HOUR).toFixed(2);

    document.getElementById('shiftEarnings').textContent = `$${moneyEarned}`;
    document.getElementById('payableTimer').textContent = formatDuration(state.totalPayableMs);
    document.getElementById('personalTimer').textContent = formatDuration(state.totalPersonalMs);
    document.getElementById('paidBreakTimer').textContent = formatDuration(state.totalPaidBreakMs);

    const targetMs = (state.targetHours || 5) * 60 * 60 * 1000;
    const progress = Math.min((state.totalPayableMs / targetMs) * 100, 100);
    document.getElementById('progressBar').style.width = `${progress}%`;
  }, 1000);

  initMissedDayDefaults();
  renderUI();
</script>
</body>
</html>
