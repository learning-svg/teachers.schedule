<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Coconut English Scheduling</title>
<script src="https://static.line-scdn.net/liff/edge/2/sdk.js"></script>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang TC", "Microsoft JhengHei", Roboto, sans-serif;
    background: #f5f6f7;
    color: #222;
  }
  #bootStatus {
    text-align: center;
    padding: 60px 16px;
    color: #888;
    font-size: 14px;
  }

  /* ===================== Teacher view ===================== */
  #teacherRoot { display: none; padding-bottom: 120px; }

  #teacherRoot header {
    background: #06C755;
    color: #fff;
    padding: 16px;
    text-align: center;
  }
  #teacherRoot header h1 { margin: 0; font-size: 17px; }
  #teacherRoot header p { margin: 4px 0 0; font-size: 12px; opacity: .9; }

  #t_profileBar {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px 16px;
    background: #fff;
    border-bottom: 1px solid #e0e0e0;
  }
  #t_profileBar img { width: 32px; height: 32px; border-radius: 50%; }
  #t_profileBar span { font-size: 14px; font-weight: 600; }

  #t_status { text-align: center; padding: 40px 16px; color: #888; font-size: 14px; }

  #t_app { padding: 16px; display: none; }

  #t_emailCard {
    background: #fff;
    border: 1px solid #e0e0e0;
    border-radius: 10px;
    padding: 14px;
    margin-bottom: 16px;
  }
  #t_emailCard.needsEmail { border-color: #f0b429; background: #fffbf0; }
  #t_emailCard h3 { margin: 0 0 4px; font-size: 13px; }
  #t_emailCard p { margin: 0 0 10px; font-size: 11px; color: #888; line-height: 1.5; }
  #t_emailRow { display: flex; gap: 8px; }
  #t_emailInput {
    flex: 1;
    min-width: 0;
    padding: 9px 10px;
    border: 1px solid #ddd;
    border-radius: 8px;
    font-size: 14px;
  }
  #t_emailSaveBtn {
    flex: 0 0 auto;
    background: #222;
    color: #fff;
    border: none;
    border-radius: 8px;
    padding: 9px 16px;
    font-size: 13px;
    font-weight: 700;
    cursor: pointer;
  }
  #t_emailSaveBtn:disabled { background: #bbb; }

  /* Learning Portal 入口:放在 email 欄位下面、星期選單上面 */
  #t_portalBtn {
    display: flex;
    align-items: center;
    gap: 10px;
    width: 100%;
    background: #2e7dfa;
    color: #fff;
    border: none;
    border-radius: 10px;
    padding: 13px 16px;
    margin-bottom: 16px;
    font-family: inherit;
    text-align: left;
    cursor: pointer;
    text-decoration: none;
  }
  #t_portalBtn .icon { font-size: 20px; flex: 0 0 auto; }
  #t_portalBtn .txt { flex: 1; min-width: 0; }
  #t_portalBtn .txt b { display: block; font-size: 14px; font-weight: 700; }
  #t_portalBtn .txt small { display: block; font-size: 11px; opacity: .9; margin-top: 2px; }
  #t_portalBtn .arrow { flex: 0 0 auto; font-size: 16px; opacity: .8; }

  #t_dayTabs { display: flex; gap: 6px; margin-bottom: 14px; flex-wrap: wrap; }
  .dayTab {
    flex: 1 1 auto;
    min-width: 40px;
    padding: 8px 4px;
    border-radius: 8px;
    border: 1px solid #e0e0e0;
    background: #fff;
    font-size: 12px;
    text-align: center;
    cursor: pointer;
  }
  .dayTab .cnt { display: block; font-size: 10px; color: #06913c; margin-top: 2px; }
  .dayTab.active { background: #222; border-color: #222; color: #fff; }
  .dayTab.active .cnt { color: #9be7c4; }
  .dayTab.hasSlots:not(.active) { border-color: #06C755; }

  .gridLegend {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    margin: 10px 0 10px;
    font-size: 11px;
    color: #666;
  }
  .gridLegend span { display: inline-flex; align-items: center; gap: 4px; }

  /* ===========================================================
     整週表格(管理後台用):時間為列、星期為欄
     -----------------------------------------------------------
     注意:這裡「不使用」position: sticky,也不用 <table>。
     LINE 內建瀏覽器對表格儲存格的 sticky 支援不完整,往右捲之後
     時間欄會整欄消失(變成空白),所以改成三塊各自獨立的結構:

        ┌──────────┬───────────────────────────┐
        │  時間     │  週一 週二 ... (跟著下面一起左右捲) │ ← 標題列,永遠在
        ├──────────┼───────────────────────────┤
        │ 9:00 AM  │ [格子][格子][格子] ...       │ ← 這一整塊一起上下捲
        │ 9:30 AM  │ ...                        │   右邊那塊可以左右捲
        └──────────┴───────────────────────────┘

     時間欄跟星期格子是分開的兩個區塊,左右捲動只動右邊,
     所以時間永遠看得到,不依賴任何瀏覽器的進階特性。
     標題列的左右位置用 JS 跟內容同步(bindWeekScroll)。
     =========================================================== */
  .weekFrame {
    --rowH: 32px;
    --headH: 34px;
    --timeW: 66px;
    --dayW: 74px;
    border: 1px solid #e6e6e6;
    border-radius: 10px;
    background: #fff;
    overflow: hidden;
  }
  .weekHead { display: flex; background: #222; }
  .weekHead .timeHeadCell {
    flex: 0 0 var(--timeW);
    height: var(--headH);
    display: flex;
    align-items: center;
    justify-content: center;
    color: #fff;
    font-size: 11px;
    font-weight: 700;
  }
  .weekHead .headScroll {
    flex: 1 1 auto;
    min-width: 0;
    overflow: hidden;           /* 由 JS 跟著內容同步捲動位置 */
  }
  .weekBodyWrap {
    display: flex;
    /* flex-start:讓兩邊各自長成內容的高度,不要被容器拉成一樣高,
       否則右邊的格子區會被裁掉(上下捲到一半就沒有格子了) */
    align-items: flex-start;
    max-height: 58vh;
    overflow-y: auto;
    -webkit-overflow-scrolling: touch;
  }
  .weekBodyWrap .timeCol { flex: 0 0 var(--timeW); }
  .weekBodyWrap .bodyScroll {
    flex: 1 1 auto;
    min-width: 0;
    overflow-x: auto;
    overflow-y: hidden;
    -webkit-overflow-scrolling: touch;
  }
  .timeCell {
    height: var(--rowH);
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 10px;
    font-weight: 600;
    color: #444;
    background: #f5f6f7;
    border-bottom: 1px solid #ececec;
    border-right: 1px solid #e0e0e0;
    white-space: nowrap;
  }
  .dayRowHead, .dayGrid {
    display: grid;
    grid-template-columns: repeat(7, var(--dayW));
    width: max-content;
  }
  .dayRowHead > div {
    height: var(--headH);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    color: #fff;
    font-size: 10px;
    font-weight: 700;
    line-height: 1.15;
    border-left: 1px solid #3a3a3a;
  }
  .dayRowHead > div b { font-size: 11px; }
  .dayRowHead > div span { font-size: 9px; opacity: .75; font-weight: 600; }
  /* 今天那一欄標成綠色,一眼看得出表格是從今天開始排的 */
  .dayRowHead > div.todayCol { background: #06913c; }
  .dayRowHead > div.todayCol span { opacity: 1; }
  .dayGrid { grid-auto-rows: var(--rowH); }
  .dayGrid > div {
    display: flex;
    align-items: center;
    justify-content: center;
    text-align: center;
    font-size: 10px;
    line-height: 1.15;
    padding: 2px 3px;
    overflow: hidden;
    border-bottom: 1px solid #ececec;
    border-left: 1px solid #ececec;
    word-break: break-word;
  }
  .dayGrid > div.booked { background: #e8effe; color: #123a7a; font-weight: 600; }
  .dayGrid > div.open { background: #e6f9ee; color: #06913c; font-weight: 700; }
  .dayGrid > div.empty { background: #fff; }
  /* 每個整點畫一條比較深的線,上下捲動時比較好對位 */
  .timeCell.hourTop, .dayGrid > div.hourTop { border-top: 1px solid #d8d8d8; }
  .weekHint { font-size: 10px; color: #aaa; margin: 6px 0 0; }

  #t_legend {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
    padding: 0 0 12px;
    font-size: 11px;
    color: #666;
  }
  #t_legend span { display: inline-flex; align-items: center; gap: 4px; }
  .dot { width: 10px; height: 10px; border-radius: 3px; display: inline-block; }

  .slotGrid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
  .slotBtn {
    padding: 10px 4px;
    border-radius: 8px;
    border: 1px solid #e0e0e0;
    background: #fff;
    font-size: 13px;
    text-align: center;
    cursor: pointer;
    user-select: none;
    line-height: 1.3;
  }
  .slotBtn.open { background: #06C755; border-color: #06C755; color: #fff; font-weight: 700; }
  .slotBtn.booked { background: #2e7dfa; border-color: #2e7dfa; color: #fff; font-weight: 700; cursor: default; }
  .slotBtn small { display: block; font-size: 10px; margin-top: 2px; }
  /* 剛剛被改動、但還沒存檔的格子:畫一圈橘色虛線,老師一眼看得出哪幾格還沒存 */
  .slotBtn.pending { outline: 2px dashed #f08c00; outline-offset: -3px; }

  #t_footer {
    text-align: center;
    padding: 20px 16px 4px;
    font-size: 10px;
    color: #bbb;
  }

  /* 儲存列固定在畫面最下方,老師不用捲到底才找得到按鈕 */
  #t_saveBar {
    position: fixed;
    left: 0; right: 0; bottom: 0;
    background: #fff;
    border-top: 1px solid #e0e0e0;
    padding: 10px 16px;
    padding-bottom: calc(10px + env(safe-area-inset-bottom, 0px));
    display: none;
    z-index: 20;
    box-shadow: 0 -2px 8px rgba(0,0,0,.06);
    transition: background .2s, border-color .2s;
  }
  /* 有未存檔變更時整條列都變成橘色警示,不只是一行小字 */
  #t_saveBar.unsavedBar {
    background: #fff7e8;
    border-top: 2px solid #f0b429;
  }
  #t_saveHint { font-size: 11px; color: #888; margin-bottom: 6px; text-align: center; }
  #t_saveHint.unsaved { color: #b35c00; font-weight: 700; font-size: 12px; }
  #t_saveBtn {
    width: 100%;
    background: #06C755;
    color: #fff;
    border: none;
    border-radius: 10px;
    padding: 13px 20px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
  }
  #t_saveBtn.clean { background: #9aa0a6; }
  #t_saveBtn.unsavedBtn { background: #f08c00; animation: pulseSave 1.6s ease-in-out infinite; }
  #t_saveBtn:disabled { background: #bbb; animation: none; }
  @keyframes pulseSave {
    0%, 100% { box-shadow: 0 0 0 0 rgba(240,140,0,.55); }
    50%      { box-shadow: 0 0 0 7px rgba(240,140,0,0); }
  }

  #t_toast {
    position: fixed;
    left: 50%; bottom: 24px;
    transform: translateX(-50%);
    background: #333;
    color: #fff;
    padding: 10px 16px;
    border-radius: 8px;
    font-size: 13px;
    opacity: 0;
    transition: opacity .25s;
    pointer-events: none;
    max-width: 90%;
    text-align: center;
  }
  #t_toast.show { opacity: 1; }

  /* 未存檔就想離開時跳出的提醒(自己畫的,不依賴瀏覽器的 beforeunload) */
  #t_leaveMask {
    position: fixed;
    inset: 0;
    background: rgba(0,0,0,.45);
    display: none;
    align-items: center;
    justify-content: center;
    z-index: 60;
    padding: 24px;
  }
  #t_leaveMask.show { display: flex; }
  #t_leaveBox {
    background: #fff;
    border-radius: 14px;
    padding: 20px;
    max-width: 340px;
    width: 100%;
    text-align: center;
    box-shadow: 0 10px 30px rgba(0,0,0,.25);
  }
  #t_leaveBox h3 { margin: 0 0 8px; font-size: 16px; color: #b35c00; }
  #t_leaveBox p { margin: 0 0 16px; font-size: 13px; color: #555; line-height: 1.6; }
  #t_leaveBox .acts { display: flex; flex-direction: column; gap: 8px; }
  #t_leaveBox button {
    width: 100%;
    border: none;
    border-radius: 10px;
    padding: 12px;
    font-size: 14px;
    font-weight: 700;
    font-family: inherit;
    cursor: pointer;
  }
  #t_leaveSave { background: #06C755; color: #fff; }
  #t_leaveStay { background: #f0f1f2; color: #555; }

  /* ===================== Admin view ===================== */
  #adminRoot { display: none; }

  #adminRoot .adminHeader {
    background: #222;
    color: #fff;
    padding: 16px 20px;
    display: flex;
    align-items: flex-start;
    justify-content: space-between;
    gap: 12px;
  }
  #adminRoot .adminHeader h1 { margin: 0; font-size: 18px; }
  #adminRoot .adminHeader p { margin: 4px 0 0; font-size: 12px; color: #bbb; }
  #a_langBtn {
    flex: 0 0 auto;
    background: #444;
    color: #fff;
    border: 1px solid #666;
    border-radius: 8px;
    padding: 6px 12px;
    font-size: 12px;
    cursor: pointer;
  }

  .adminContainer { padding: 16px 20px 60px; max-width: 900px; margin: 0 auto; }

  .adminTabs { display: flex; gap: 8px; margin-bottom: 14px; }
  .tabBtn {
    background: #fff;
    border: 1px solid #ddd;
    color: #555;
    border-radius: 8px;
    padding: 8px 16px;
    font-size: 13px;
    cursor: pointer;
  }
  .tabBtn.active { background: #222; color: #fff; border-color: #222; font-weight: 700; }

  .btn {
    background: #06C755;
    color: #fff;
    border: none;
    border-radius: 8px;
    padding: 10px 18px;
    font-size: 14px;
    font-weight: 700;
    cursor: pointer;
  }

  .copyIdBtn {
    background: #f5f6f7;
    border: 1px solid #ddd;
    border-radius: 6px;
    padding: 2px 8px;
    font-size: 11px;
    cursor: pointer;
    margin-left: 6px;
  }

  .adminToolbar {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    align-items: center;
    margin-bottom: 14px;
  }

  /* ---- 搜尋老師 ---- */
  .searchRow { position: relative; margin-bottom: 10px; }
  .searchRow input {
    width: 100%;
    padding: 10px 34px 10px 34px;
    border: 1px solid #ddd;
    border-radius: 10px;
    font-size: 14px;
    background: #fff;
    font-family: inherit;
  }
  .searchRow input:focus { outline: none; border-color: #06C755; }
  /* 關掉瀏覽器自己的清除圖示,避免跟下面的 × 按鈕重複 */
  .searchRow input::-webkit-search-cancel-button { display: none; }
  .searchRow .sIcon {
    position: absolute;
    left: 11px; top: 50%;
    transform: translateY(-50%);
    font-size: 13px;
    color: #aaa;
    pointer-events: none;
  }
  .searchRow .sClear {
    position: absolute;
    right: 6px; top: 50%;
    transform: translateY(-50%);
    border: none;
    background: #e6e8ea;
    color: #666;
    width: 22px; height: 22px;
    border-radius: 50%;
    font-size: 13px;
    line-height: 1;
    cursor: pointer;
    display: none;
  }
  .searchRow.hasText .sClear { display: block; }
  .searchHint { font-size: 11px; color: #999; margin: -4px 0 8px; }

  /* ---- Open Slots: folder tabs ---- */
  .folderTabs {
    display: flex;
    gap: 4px;
    overflow-x: auto;
    padding: 0 2px;
    -webkit-overflow-scrolling: touch;
  }
  .folderTab {
    flex: 0 0 auto;
    padding: 10px 16px 9px;
    border-radius: 10px 10px 0 0;
    background: #eceef0;
    color: #777;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    white-space: nowrap;
    border: 1px solid #e0e0e0;
    border-bottom: none;
    position: relative;
    top: 1px;
  }
  .folderTab .cnt {
    display: inline-block;
    margin-left: 6px;
    font-size: 10px;
    font-weight: 700;
    padding: 1px 6px;
    border-radius: 10px;
    background: #dfe3e6;
    color: #888;
  }
  .folderTab.active {
    background: #fff;
    color: #222;
    border-color: #06C755;
    box-shadow: 0 -2px 0 #06C755 inset;
  }
  .folderTab.active .cnt { background: #e6f9ee; color: #06913c; }

  .folderPanel {
    background: #fff;
    border: 1px solid #e0e0e0;
    border-radius: 0 10px 10px 10px;
    padding: 16px;
  }
  .folderPanel .panelTitle { font-size: 15px; font-weight: 700; margin: 0 0 4px; }
  .folderPanel .panelSub { font-size: 12px; color: #888; margin: 0 0 14px; }

  .openDayRow { display: flex; align-items: flex-start; gap: 10px; padding: 8px 0; border-top: 1px solid #f2f2f2; }
  .openDayRow:first-of-type { border-top: none; }
  .openDayRow .dName { flex: 0 0 52px; font-size: 12px; font-weight: 700; color: #555; padding-top: 4px; }
  .openDayRow .dChips { flex: 1; display: flex; flex-wrap: wrap; gap: 4px; }

  .chip { display: inline-block; padding: 3px 8px; border-radius: 6px; font-size: 11px; white-space: nowrap; margin: 2px 2px 0 0; }
  .chip.open { background: #e6f9ee; color: #06913c; border: 1px solid #b8ecd0; }

  .emptyState { text-align: center; color: #999; font-size: 12px; padding: 24px 10px; }

  /* ---- 時段找老師 ---- */
  .dayTabsRow { display: flex; gap: 6px; margin-bottom: 14px; flex-wrap: wrap; }
  .plainPanel { background: #fff; border: 1px solid #e0e0e0; border-radius: 10px; padding: 16px; }
  .timeRow { display: flex; align-items: flex-start; gap: 12px; padding: 9px 0; border-top: 1px solid #f2f2f2; }
  .timeRow:first-of-type { border-top: none; }
  .timeRow .tSlot {
    flex: 0 0 136px;
    font-size: 13px;
    font-weight: 700;
    padding-top: 3px;
    font-variant-numeric: tabular-nums;
  }
  .timeRow .tNames { flex: 1; display: flex; flex-wrap: wrap; gap: 4px; }
  .chip.teacher { background: #eef4ff; color: #2554d1; border: 1px solid #c3d3fb; }

  .warnBox {
    background: #fffbf0;
    border: 1px solid #f0d98c;
    border-radius: 8px;
    padding: 8px 12px;
    font-size: 11px;
    color: #6b5900;
    line-height: 1.5;
    margin-bottom: 12px;
  }

  /* ---- Teacher roster table ---- */
  .tableWrap { overflow-x: auto; border-radius: 10px; }
  #a_teachersTable { border-collapse: collapse; width: 100%; background: #fff; border-radius: 10px; overflow: hidden; }
  #a_teachersTable th, #a_teachersTable td { border: 1px solid #eee; padding: 8px; vertical-align: top; font-size: 12px; }
  #a_teachersTable th { background: #fafafa; text-align: left; }

  #a_status { text-align: center; color: #888; padding: 30px; font-size: 13px; }
  .empty { color: #ccc; font-size: 11px; }
</style>
</head>
<body>

<div id="bootStatus">Connecting to LINE...</div>

<!-- ===================== Teacher view ===================== -->
<div id="teacherRoot">
  <header>
    <h1>My Weekly Schedule</h1>
    <p>These are the times you teach every week. This repeats automatically — you won't need to fill it in again unless your regular schedule changes.</p>
  </header>

  <div id="t_profileBar" style="display:none;">
    <img id="t_avatar" src="" alt="">
    <span id="t_displayName"></span>
  </div>

  <div id="t_status">Loading your schedule...</div>

  <div id="t_app">
    <div id="t_emailCard">
      <h3>Your email address</h3>
      <p>Use the email address where you receive the calendar invitations for your classes. This is how the system knows which classes on the calendar are yours.</p>
      <div id="t_emailRow">
        <input id="t_emailInput" type="email" inputmode="email" autocapitalize="off" autocorrect="off" spellcheck="false" placeholder="you@example.com">
        <button id="t_emailSaveBtn">Save</button>
      </div>
    </div>

    <a id="t_portalBtn" href="#" rel="noopener">
      <span class="icon">📚</span>
      <span class="txt">
        <b>Learning Portal</b>
        <small>Student homework, feedback &amp; teaching materials</small>
      </span>
      <span class="arrow">›</span>
    </a>

    <div id="t_dayTabs"></div>
    <div id="t_legend">
      <span><i class="dot" style="background:#2e7dfa;"></i>Booked (student matched from calendar)</span>
      <span><i class="dot" style="background:#06C755;"></i>My usual time (open)</span>
      <span><i class="dot" style="background:#fff;border:1px solid #e0e0e0;"></i>Not scheduled</span>
    </div>
    <div class="slotGrid" id="t_slotGrid"></div>

    <div id="t_saveBar">
      <div id="t_saveHint"></div>
      <button id="t_saveBtn">Save Weekly Schedule</button>
    </div>

    <div id="t_footer"></div>
  </div>

  <!-- 未存檔就想離開時的提醒視窗 -->
  <div id="t_leaveMask">
    <div id="t_leaveBox">
      <h3>⚠️ You have unsaved changes</h3>
      <p id="t_leaveMsg"></p>
      <div class="acts">
        <button id="t_leaveSave">Save now</button>
        <button id="t_leaveStay">Keep editing</button>
      </div>
    </div>
  </div>

  <div id="t_toast"></div>
</div>

<!-- ===================== Admin view ===================== -->
<div id="adminRoot">
  <div class="adminHeader">
    <div>
      <h1 id="a_hTitle"></h1>
      <p id="a_hSubtitle"></p>
    </div>
    <button id="a_langBtn"></button>
  </div>

  <div class="adminContainer">
    <div class="adminTabs">
      <button class="tabBtn active" id="a_tabOpenSlots"></button>
      <button class="tabBtn" id="a_tabByTime"></button>
      <button class="tabBtn" id="a_tabTeachers"></button>
    </div>

    <!-- ---- Open Slots (folder tabs per teacher) ---- -->
    <div id="a_openSlotsView">
      <div class="adminToolbar">
        <button class="btn" id="a_openRefreshBtn"></button>
        <span id="a_openLastUpdated" style="font-size:11px;color:#999;"></span>
      </div>
      <div id="a_openStatus" style="text-align:center;color:#888;padding:24px;font-size:13px;"></div>
      <div id="a_openApp" style="display:none;">
        <div class="searchRow" id="a_searchRow">
          <span class="sIcon">🔍</span>
          <input id="a_teacherSearch" type="text" autocomplete="off" autocapitalize="off" spellcheck="false">
          <button class="sClear" id="a_searchClear" type="button">×</button>
        </div>
        <div class="searchHint" id="a_searchHint"></div>
        <div class="folderTabs" id="a_folderTabs"></div>
        <div class="folderPanel" id="a_folderPanel"></div>
      </div>
    </div>

    <!-- ---- 時段找老師 ---- -->
    <div id="a_byTimeView" style="display:none;">
      <div class="adminToolbar">
        <button class="btn" id="a_timeRefreshBtn"></button>
        <span id="a_timeUpdated" style="font-size:11px;color:#999;"></span>
      </div>
      <div id="a_timeStatus" style="text-align:center;color:#888;padding:24px;font-size:13px;"></div>
      <div id="a_timeApp" style="display:none;">
        <div class="dayTabsRow" id="a_timeDayTabs"></div>
        <div class="plainPanel">
          <div class="panelTitle" id="a_timeTitle" style="font-size:15px;font-weight:700;margin-bottom:4px;"></div>
          <div class="panelSub" id="a_timeSub" style="font-size:12px;color:#888;margin-bottom:14px;"></div>
          <div id="a_timeList"></div>
        </div>
      </div>
    </div>

    <!-- ---- Teacher Roster ---- -->
    <div id="a_teachersView" style="display:none;">
      <div class="adminToolbar">
        <button class="btn" id="a_teachersRefreshBtn"></button>
        <span id="a_teachersCount" style="font-size:11px;color:#999;"></span>
      </div>
      <div class="searchRow" id="a_rosterSearchRow">
        <span class="sIcon">🔍</span>
        <input id="a_rosterSearch" type="text" autocomplete="off" autocapitalize="off" spellcheck="false">
        <button class="sClear" id="a_rosterSearchClear" type="button">×</button>
      </div>
      <div class="tableWrap">
        <table id="a_teachersTable"></table>
      </div>
    </div>
  </div>
</div>

<script>
  // ==========================================================
  // >>>>>>>>>> 這裡是你唯一需要修改的地方 <<<<<<<<<<
  // ==========================================================
  // 以下三個值已經填好椰菲英文目前使用的設定,直接上傳即可,不用再修改。
  //
  // LIFF_ID             LINE Developers Console 裡 LIFF App 的 ID
  // GAS_EXEC_URL        Apps Script 部署成「網路應用程式」後拿到的網址,一定是
  //                     https://script.google.com/macros/s/.../exec 這種格式。
  //                     填錯或留著預設值的話,網頁會往 GitHub 自己送請求,出現 HTTP 405。
  // LEARNING_PORTAL_URL 老師頁面上「Learning Portal」按鈕連到的地方,是一個
  //                     https://liff.line.me/... 的 LINE 連結,不要跟上面那個搞混。
  const LIFF_ID = '2009789905-1PJRkuCz';
  const GAS_EXEC_URL = 'https://script.google.com/macros/s/AKfycbxPw648Qh3CnNIGvkWF__I-A-d3Bci550hxUkV7bVRrrSatOX5hrtzUzsNM8QoesGpS/exec';
  const LEARNING_PORTAL_URL = 'https://liff.line.me/2008845693-L2SUJz8X';

  // 老師改了課表但沒按 Save 時的保險機制
  // ----------------------------------------------------------
  // AUTO_SAVE_SECONDS
  //   0  = 關閉自動存檔(老師一定要自己按 Save)
  //   >0 = 老師最後一次點格子之後這麼多秒,系統自動幫他存檔
  //        想開啟的話建議填 5。開啟後畫面會顯示 "Saved automatically"。
  const AUTO_SAVE_SECONDS = 0;
  // ==========================================================

  // 排課參數的預設值(登入成功後會自動被 Code.gs 的 CONFIG 覆蓋,
  // 這裡只是在還沒登入完成前，畫面需要用到時的暫時預設值）
  const CONFIG = { SLOT_START_HOUR: 9, SLOT_END_HOUR: 23, SLOT_MINUTES: 30 };

  /**
   * 表格的欄位順序:從「今天」起算 7 天,所以第一欄永遠是今天。
   * 登入後會被後端回傳的 role.days 覆蓋(裡面帶日期,例如 12/20 週日)。
   * 午夜過後後端就會回傳往前滾一天的清單,不需要前端自己算。
   */
  let DAYS = [
    { key: 'Mon', date: '', zh: '週一' }, { key: 'Tue', date: '', zh: '週二' },
    { key: 'Wed', date: '', zh: '週三' }, { key: 'Thu', date: '', zh: '週四' },
    { key: 'Fri', date: '', zh: '週五' }, { key: 'Sat', date: '', zh: '週六' },
    { key: 'Sun', date: '', zh: '週日' }
  ];
  let RANGE_LABEL = '';   // 例:"12/20–12/26"

  /**
   * 呼叫 Google Apps Script 後端。
   *
   * 重要:body 用 JSON.stringify 送出,但「不要」自己加
   * `headers: { 'Content-Type': 'application/json' }`。
   * 瀏覽器在沒有自訂 headers 時,fetch 的 POST 預設是 text/plain,
   * 這樣才會被視為「簡單請求」,不會觸發 CORS 的 OPTIONS 預檢 ——
   * 而 Apps Script 的網路應用程式並不支援回應預檢請求。
   * Code.gs 那邊會自己用 JSON.parse(e.postData.contents) 解析內容,
   * 所以不需要正確的 Content-Type 也沒關係。
   */
  /**
   * LINE 的登入憑證(ID Token)大約一小時就過期,而且 LIFF 不會自動換新的:
   * 使用者看起來還是「已登入」,但送到後端的憑證已經失效,後端就會回報驗證失敗。
   * 下面這幾個函式負責偵測這種情況,並自動重新登入一次拿到新的憑證。
   */
  function isTokenExpired(res) {
    if (!res || res.ok) return false;
    const msg = String(res.message || '') + ' ' + String(res.error || '');
    return msg.indexOf('expired') !== -1 || msg.indexOf('IdToken') !== -1;
  }

  // 記錄上次自動重新登入的時間,避免萬一一直失敗時陷入無限跳轉
  function relogRecently() {
    try {
      const t = parseInt(sessionStorage.getItem('reloginAt') || '0', 10);
      return !!t && (Date.now() - t < 30000);
    } catch (err) { return false; }
  }

  function forceRelogin() {
    try { sessionStorage.setItem('reloginAt', String(Date.now())); } catch (err) {}
    try { liff.logout(); } catch (err) {}
    try {
      liff.login({ redirectUri: window.location.href.split('#')[0] });
    } catch (err) {
      window.location.reload();
    }
  }

  /**
   * 顯示用的 12 小時制格式化。
   * 注意:只影響「畫面上看到的文字」,系統內部與試算表存的一律還是 24 小時制的
   * "HH:mm"(比對行事曆、存檔都靠它),所以這裡不能拿來當資料用。
   */
  function to12(hhmm) {
    const parts = String(hhmm).split(':');
    let h = parseInt(parts[0], 10);
    const m = parts[1] || '00';
    const ampm = h >= 12 ? 'PM' : 'AM';
    h = h % 12;
    if (h === 0) h = 12;
    return { h: h, m: m, ampm: ampm };
  }

  // 例:17:00-17:30 -> 5:00–5:30 PM;11:30-12:00 -> 11:30 AM–12:00 PM
  function formatRange12(start, end) {
    const a = to12(start);
    const b = to12(end);
    if (a.ampm === b.ampm) {
      return a.h + ':' + a.m + '–' + b.h + ':' + b.m + ' ' + b.ampm;
    }
    return a.h + ':' + a.m + ' ' + a.ampm + '–' + b.h + ':' + b.m + ' ' + b.ampm;
  }

  // 例:09:00 -> 9:00 AM(整週表格的時間欄只顯示開始時間)
  function timeLabel12(hhmm) {
    const a = to12(hhmm);
    return a.h + ':' + a.m + ' ' + a.ampm;
  }

  function callApi(action, params) {
    const payload = Object.assign({ action: action }, params || {});
    return fetch(GAS_EXEC_URL, {
      method: 'POST',
      body: JSON.stringify(payload),
    }).then(function (res) {
      if (!res.ok) throw new Error('HTTP ' + res.status);
      return res.json();
    }).then(function (json) {
      // 憑證過期就自動重新登入(頁面會跳轉,拿到新憑證後回到原本畫面)
      if (isTokenExpired(json) && !relogRecently()) forceRelogin();
      return json;
    });
  }

  // ==========================================================
  // Shared bootstrap: one LIFF login, then route by role
  // ==========================================================
  function boot() {
    let idToken = null;
    let profile = null;

    liff.init({ liffId: LIFF_ID }).then(function () {
      if (!liff.isLoggedIn()) {
        liff.login();
        return;
      }
      // 先自己檢查憑證的到期時間,快過期就直接重新登入,不用等後端報錯
      const decoded = liff.getDecodedIDToken();
      if (!decoded || !decoded.exp || (decoded.exp * 1000) <= Date.now() + 60000) {
        if (!relogRecently()) {
          document.getElementById('bootStatus').textContent = 'Session expired, signing you in again...';
          forceRelogin();
          return;
        }
      }

      idToken = liff.getIDToken();
      return liff.getProfile();
    }).then(function (p) {
      if (!p) return; // redirecting to login
      profile = p;
      return callApi('getMyRole', { idToken: idToken });
    }).then(function (role) {
      if (!role) return; // redirecting to login
      document.getElementById('bootStatus').style.display = 'none';
      if (role.config) Object.assign(CONFIG, role.config);
      if (role.days && role.days.length === 7) DAYS = role.days;
      if (role.rangeLabel) RANGE_LABEL = role.rangeLabel;

      if (role.ok && role.isAdmin) {
        document.getElementById('adminRoot').style.display = 'block';
        AdminApp.init(idToken);
      } else if (role.ok) {
        document.getElementById('teacherRoot').style.display = 'block';
        TeacherApp.init(idToken, profile, role);
      } else {
        document.getElementById('bootStatus').style.display = 'block';
        document.getElementById('bootStatus').textContent = isTokenExpired(role)
          ? 'Your login has expired. Please close this page and open the link again.'
          : ('Failed to check permissions: ' + (role.message || role.error || 'unknown error'));
      }
    }).catch(function (err) {
      document.getElementById('bootStatus').style.display = 'block';
      document.getElementById('bootStatus').textContent = 'LINE login failed: ' + err;
    });
  }

  boot();
</script>

<script>
  // ==========================================================
  // TeacherApp — "My Weekly Schedule"
  // ==========================================================
  var TeacherApp = (function () {
    const DAY_KEYS = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'];
    let idToken = null;
    let template = []; // [{day, start, end, student}]
    let activeDay = 'Mon';  // 載入後會改成「今天」
    let dirty = false;
    let savedKeys = {};   // 上次存檔後的狀態,用來算「改了幾格」
    let autoSaveTimer = null;
    let saving = false;

    function pad(n) { return n < 10 ? '0' + n : '' + n; }
    function hhmm(m) { return pad(Math.floor(m / 60)) + ':' + pad(m % 60); }
    function slotLabel(m) { return formatRange12(hhmm(m), hhmm(m + CONFIG.SLOT_MINUTES)); }

    function slotList() {
      const out = [];
      for (let m = CONFIG.SLOT_START_HOUR * 60; m < CONFIG.SLOT_END_HOUR * 60; m += CONFIG.SLOT_MINUTES) {
        out.push(m);
      }
      return out;
    }

    function findSlot(day, startHHMM) {
      return template.find(function (s) { return s.day === day && s.start === startHHMM; });
    }

    function countForDay(day) {
      return template.filter(function (s) { return s.day === day; }).length;
    }

    /** 目前畫面上的時段,整理成 { "Mon|14:00": true } 方便比對 */
    function currentKeys() {
      const map = {};
      template.forEach(function (s) { map[s.day + '|' + s.start] = true; });
      return map;
    }

    /** 跟上次存檔的狀態比,總共差了幾格(新增的 + 被拿掉的) */
    function changedCount() {
      const now = currentKeys();
      let n = 0;
      Object.keys(now).forEach(function (k) { if (!savedKeys[k]) n++; });
      Object.keys(savedKeys).forEach(function (k) { if (!now[k]) n++; });
      return n;
    }

    /** 這一格跟上次存檔時不一樣嗎(用來畫橘色虛線) */
    function isPending(day, startStr) {
      const k = day + '|' + startStr;
      return !!findSlot(day, startStr) !== !!savedKeys[k];
    }

    function showToast(msg) {
      const t = document.getElementById('t_toast');
      t.textContent = msg;
      t.classList.add('show');
      setTimeout(function () { t.classList.remove('show'); }, 2600);
    }

    function setStatus(msg) { document.getElementById('t_status').textContent = msg; }

    function init(token, profile, role) {
      idToken = token;
      document.getElementById('t_avatar').src = profile.pictureUrl || '';
      document.getElementById('t_displayName').textContent = 'Hi, ' + profile.displayName;
      document.getElementById('t_profileBar').style.display = 'flex';
      if (role && role.lineUserId) {
        document.getElementById('t_footer').textContent = 'LINE ID: ' + role.lineUserId;
      }
      loadData();
    }

    function loadData() {
      setStatus('Loading your schedule...');
      document.getElementById('t_app').style.display = 'none';
      document.getElementById('t_saveBar').style.display = 'none';

      callApi('getMyWeeklyTemplate', { idToken: idToken })
        .then(function (res) {
          if (!res || !res.ok) {
            setStatus('Failed to load. Please refresh the page and try again.');
            return;
          }
          template = res.template || [];
          if (res.days && res.days.length === 7) DAYS = res.days;
          // 預設停在今天那一天
          if (DAYS[0] && DAYS[0].date && !dirty) activeDay = DAYS[0].key;
          savedKeys = currentKeys(); // 這就是「已存檔」的基準
          dirty = false;
          document.getElementById('t_status').style.display = 'none';
          document.getElementById('t_app').style.display = 'block';
          renderEmail(res.email || '');
          renderAll();
        })
        .catch(function (err) {
          setStatus('Failed to load: ' + err.message);
        });
    }

    document.getElementById('t_portalBtn').addEventListener('click', function (e) {
      e.preventDefault();
      // 還沒存檔就要去別的頁面,先提醒一次(這個頁面會留在背景,資料不會不見,
      // 但老師常常就這樣忘記回來按 Save,所以還是擋一下)
      if (dirty) {
        openLeaveDialog(function () {
          openPortal();
        });
        return;
      }
      openPortal();
    });

    function openPortal() {
      try {
        if (typeof liff !== 'undefined' && liff.openWindow) {
          liff.openWindow({ url: LEARNING_PORTAL_URL, external: false });
          return;
        }
      } catch (err) { /* 不在 LINE 環境就用下面的方式開 */ }
      window.open(LEARNING_PORTAL_URL, '_blank');
    }

    function renderEmail(email) {
      document.getElementById('t_emailInput').value = email;
      // 還沒填 email 時,把這張卡片標成黃色提醒老師先填
      document.getElementById('t_emailCard').classList.toggle('needsEmail', !email);
    }

    document.getElementById('t_emailSaveBtn').addEventListener('click', function () {
      const btn = document.getElementById('t_emailSaveBtn');
      const email = document.getElementById('t_emailInput').value.trim();
      if (!email) {
        showToast('Please enter your email address first.');
        return;
      }
      btn.disabled = true;
      btn.textContent = 'Saving...';

      callApi('saveMyEmail', { idToken: idToken, email: email })
        .then(function (res) {
          btn.disabled = false;
          btn.textContent = 'Save';
          if (res && res.ok) {
            showToast('Email saved. Your booked classes will now show up automatically.');
            loadData(); // 重新比對行事曆,馬上看到已預約的學生
          } else if (res && res.error === 'INVALID_EMAIL') {
            showToast('That does not look like a valid email address.');
          } else {
            showToast('Save failed, please try again.');
          }
        })
        .catch(function (err) {
          btn.disabled = false;
          btn.textContent = 'Save';
          showToast('Save failed: ' + err.message);
        });
    });

    function renderAll() {
      renderDayTabs();
      renderSlotGrid();
      updateSaveBar();
    }

    /** 點一格空堂/未排課的格子時的切換邏輯 */
    function toggleSlot(day, startStr, endStr) {
      const slot = findSlot(day, startStr);
      if (slot && slot.student) {
        showToast('Matched from your Google Calendar booking. To change this, edit the class directly in Calendar.');
        return;
      }
      if (slot) {
        template = template.filter(function (s) { return s !== slot; });
      } else {
        template.push({ day: day, start: startStr, end: endStr, student: null });
      }
      dirty = changedCount() > 0; // 改回原狀時會自動變回「已存檔」
      renderAll();
      scheduleAutoSave();
    }

    /** 開啟自動存檔時,老師停手幾秒後自動幫他存 */
    function scheduleAutoSave() {
      if (!AUTO_SAVE_SECONDS || AUTO_SAVE_SECONDS <= 0) return;
      if (autoSaveTimer) clearTimeout(autoSaveTimer);
      autoSaveTimer = setTimeout(function () {
        if (dirty && !saving) doSave({ silent: true });
      }, AUTO_SAVE_SECONDS * 1000);
    }

    function renderDayTabs() {
      const wrap = document.getElementById('t_dayTabs');
      wrap.innerHTML = '';
      // 從今天開始排,第一個標籤就是今天
      DAYS.forEach(function (d) {
        const k = d.key;
        const cnt = countForDay(k);
        const tab = document.createElement('div');
        tab.className = 'dayTab' + (k === activeDay ? ' active' : '') + (cnt > 0 ? ' hasSlots' : '');
        tab.innerHTML = k + (d.date ? '<span class="cnt" style="color:inherit;opacity:.7;">' + d.date + '</span>' : '') +
          (cnt > 0 ? '<span class="cnt">' + cnt + '</span>' : '');
        tab.addEventListener('click', function () { activeDay = k; renderAll(); });
        wrap.appendChild(tab);
      });
    }

    function renderSlotGrid() {
      const grid = document.getElementById('t_slotGrid');
      grid.innerHTML = '';
      slotList().forEach(function (m) {
        const startStr = hhmm(m);
        const endStr = hhmm(m + CONFIG.SLOT_MINUTES);
        const slot = findSlot(activeDay, startStr);
        const btn = document.createElement('div');
        btn.className = 'slotBtn';

        if (slot && slot.student) {
          btn.classList.add('booked');
          btn.innerHTML = slotLabel(m) + '<small>with ' + escapeHtml(slot.student) + '</small>';
        } else if (slot) {
          btn.classList.add('open');
          btn.innerHTML = slotLabel(m) + '<small>Open</small>';
        } else {
          btn.textContent = slotLabel(m);
        }
        // 這一格跟上次存檔不一樣 → 加一圈橘色虛線
        if (isPending(activeDay, startStr)) btn.classList.add('pending');

        btn.addEventListener('click', function () { toggleSlot(activeDay, startStr, endStr); });
        grid.appendChild(btn);
      });
    }

    /**
     * 儲存列永遠留在畫面上,依「有沒有未存檔的變更」改變外觀:
     *   有變更 → 整條列變橘色 + 按鈕橘色會呼吸 + 直接寫出改了幾格
     *   沒變更 → 灰色按鈕 + "All changes saved"
     * (按鈕不會鎖住,老師隨時可以再按一次存檔,不會覺得系統壞掉)
     */
    function updateSaveBar() {
      const bar = document.getElementById('t_saveBar');
      const btn = document.getElementById('t_saveBtn');
      const hint = document.getElementById('t_saveHint');
      bar.style.display = 'block';
      if (saving) return; // 存檔進行中的文字由 doSave 控制

      const n = changedCount();
      if (dirty && n > 0) {
        bar.classList.add('unsavedBar');
        btn.classList.remove('clean');
        btn.classList.add('unsavedBtn');
        btn.textContent = 'Save ' + n + ' change' + (n === 1 ? '' : 's');
        hint.className = 'unsaved';
        hint.textContent = '⚠️ Not saved yet — tap the button below';
      } else {
        bar.classList.remove('unsavedBar');
        btn.classList.remove('unsavedBtn');
        btn.classList.add('clean');
        btn.textContent = 'Save Weekly Schedule';
        hint.className = '';
        hint.textContent = 'All changes saved';
      }
    }

    function escapeHtml(s) {
      return String(s).replace(/[&<>"']/g, function (c) {
        return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c];
      });
    }

    // ------------------------------------------------------
    // 存檔
    // ------------------------------------------------------
    function doSave(opts) {
      opts = opts || {};
      if (saving) return Promise.resolve(false);
      saving = true;
      if (autoSaveTimer) { clearTimeout(autoSaveTimer); autoSaveTimer = null; }

      const btn = document.getElementById('t_saveBtn');
      btn.disabled = true;
      btn.textContent = 'Saving...';

      const slots = template.map(function (s) { return { day: s.day, start: s.start, end: s.end }; });

      return callApi('saveWeeklyTemplate', { idToken: idToken, slots: slots })
        .then(function (res) {
          saving = false;
          btn.disabled = false;
          if (res && res.ok) {
            savedKeys = currentKeys();
            dirty = false;
            showToast(opts.silent
              ? 'Saved automatically.'
              : 'Saved! This schedule now applies to every week.');
            loadData(); // 重新載入,順便拿到最新的行事曆比對結果
            return true;
          }
          updateSaveBar();
          showToast('Save failed, please try again.');
          return false;
        })
        .catch(function (err) {
          saving = false;
          btn.disabled = false;
          updateSaveBar();
          showToast('Save failed: ' + err.message);
          return false;
        });
    }

    document.getElementById('t_saveBtn').addEventListener('click', function () { doSave(); });

    // ------------------------------------------------------
    // 「還沒存檔就要離開」的提醒
    // ------------------------------------------------------
    let leaveThen = null; // 按下 Save now 並存檔成功後,要接著做的事

    function openLeaveDialog(thenFn) {
      leaveThen = thenFn || null;
      const n = changedCount();
      document.getElementById('t_leaveMsg').textContent =
        'You changed ' + n + ' time slot' + (n === 1 ? '' : 's') +
        ' but have not saved yet. If you leave now, the change will be lost and your schedule will stay as it was.';
      document.getElementById('t_leaveMask').classList.add('show');
    }

    function closeLeaveDialog() {
      document.getElementById('t_leaveMask').classList.remove('show');
    }

    document.getElementById('t_leaveSave').addEventListener('click', function () {
      closeLeaveDialog();
      const next = leaveThen;
      leaveThen = null;
      doSave().then(function (ok) {
        if (ok && next) next();
      });
    });

    document.getElementById('t_leaveStay').addEventListener('click', function () {
      leaveThen = null;
      closeLeaveDialog();
    });

    /**
     * 關閉分頁 / 按上一頁時的瀏覽器原生提醒。
     * 注意:LINE 內建瀏覽器不一定支援這個事件,所以它只是「多一層保險」,
     * 真正的防線是上面那條橘色的儲存列和格子上的虛線。
     */
    window.addEventListener('beforeunload', function (e) {
      if (!dirty) return;
      e.preventDefault();
      e.returnValue = '';
      return '';
    });

    /**
     * 頁面被切到背景(關掉、切到別的 App、鎖螢幕)時,如果還有沒存的變更,
     * 回到頁面時立刻跳出提醒。LINE 內建瀏覽器對 beforeunload 支援不穩,
     * 但 visibilitychange 幾乎都會觸發,所以這是比較可靠的那一層。
     */
    document.addEventListener('visibilitychange', function () {
      if (document.visibilityState === 'visible' && dirty && !saving) {
        openLeaveDialog(null);
      }
    });

    return { init: init };
  })();
</script>

<script>
  // ==========================================================
  // AdminApp — Open Slots (folder tabs) + Teacher Roster
  // ==========================================================
  var AdminApp = (function () {
    const DAY_KEYS = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'];
    let idToken = null;
    let currentLang = 'zh';
    let currentView = 'openSlots'; // 'openSlots' | 'byTime' | 'teachers'

    let lastTeachersOverview = null; // getAdminWeeklyOverview 的 teachers[]
    let activeTeacherId = null;
    let lastRoster = null; // getTeacherRoster 的 teachers[]

    const LANG = {
      zh: {
        title: '老師排課管理後台',
        subtitle: '瀏覽每位老師的固定課表,快速找到還能安排新學生的空堂',
        langBtn: 'EN',
        tabOpenSlots: '老師空堂',
        tabByTime: '時段找老師',
        tabTeachers: '老師名單',
        refresh: '重新整理',
        lastUpdated: '更新時間: ',
        statusLoading: '載入中...',
        loadFailed: '讀取失敗: ',
        unknownError: '未知錯誤',
        dayShort: { Mon: '週一', Tue: '週二', Wed: '週三', Thu: '週四', Fri: '週五', Sat: '週六', Sun: '週日' },
        panelSubtitle: function (n) {
          return n > 0
            ? ('目前有 ' + n + ' 個開放時段可以安排新學生')
            : '目前所有固定時段都已經有學生,沒有空堂可以安排新學生。';
        },
        folderCnt: function (n) { return n + ' 開放'; },
        noTeachersOpen: '目前還沒有老師設定固定課表',
        searchPlaceholder: '搜尋老師姓名...',
        searchNoMatch: function (q) { return '找不到名字包含「' + q + '」的老師'; },
        searchCount: function (n, total) { return '顯示 ' + n + ' / ' + total + ' 位老師'; },
        timeTitle: function (d) { return d + ' 有空堂的時段'; },
        timeSub: function (n) {
          return n > 0
            ? ('這一天有 ' + n + ' 個時段可以安排新學生,點下面的時間看有哪些老師有空')
            : '這一天目前所有老師的固定時段都已經有學生了';
        },
        timeDayCnt: function (n) { return n + ' 段'; },
        noOpenThisDay: '這一天目前沒有可以安排新學生的時段',
        noEmailWarning: '這位老師還沒填 email,目前是用「名字比對行事曆」,建議請他打開連結填一下 email 會更準確。',
        timeCol: '時間',
        gridOpen: '空堂',
        legendBooked: '已有學生',
        legendOpen: '空堂(可安排)',
        legendNone: '未排課',
        scrollHint: '← 左右滑動看後面幾天(時間欄會固定在左邊)',
        rangeLabel: '資料範圍: ',
        colName: '姓名',
        colLineId: 'LINE ID',
        colEmail: 'Email',
        emailMissing: '(未填)',
        colKeyword: '比對關鍵字',
        colFirstSeen: '首次使用',
        colLastUpdated: '最近使用',
        copyBtn: '複製',
        copiedMsg: '已複製!',
        teachersCount: function (n) { return '共 ' + n + ' 位老師'; },
        noTeachersRoster: '目前還沒有老師打開過排課連結',
      },
      en: {
        title: 'Teacher Scheduling Admin',
        subtitle: "Browse each teacher's weekly schedule and quickly find open slots for a new student",
        langBtn: '中文',
        tabOpenSlots: 'Open Slots',
        tabByTime: 'Find by Time',
        tabTeachers: 'Teacher Roster',
        refresh: 'Refresh',
        lastUpdated: 'Last updated: ',
        statusLoading: 'Loading...',
        loadFailed: 'Failed to load: ',
        unknownError: 'Unknown error',
        dayShort: { Mon: 'Mon', Tue: 'Tue', Wed: 'Wed', Thu: 'Thu', Fri: 'Fri', Sat: 'Sat', Sun: 'Sun' },
        panelSubtitle: function (n) {
          return n > 0
            ? (n + ' open slot' + (n === 1 ? '' : 's') + ' available to book')
            : "All of this teacher's regular time slots are currently booked.";
        },
        folderCnt: function (n) { return n + ' open'; },
        noTeachersOpen: 'No teacher has set up a weekly schedule yet',
        searchPlaceholder: 'Search teacher name...',
        searchNoMatch: function (q) { return 'No teacher matching "' + q + '"'; },
        searchCount: function (n, total) { return 'Showing ' + n + ' of ' + total + ' teachers'; },
        timeTitle: function (d) { return 'Open time slots on ' + d; },
        timeSub: function (n) {
          return n > 0
            ? (n + ' time slot' + (n === 1 ? '' : 's') + ' available to book a new student')
            : 'Every regular slot on this day is already booked';
        },
        timeDayCnt: function (n) { return '' + n; },
        noOpenThisDay: 'No open time slots on this day',
        noEmailWarning: "This teacher hasn't entered an email yet, so their classes are matched by name. Ask them to open the link and fill it in for accurate matching.",
        timeCol: 'Time',
        gridOpen: 'Open',
        legendBooked: 'Booked',
        legendOpen: 'Open (bookable)',
        legendNone: 'Not scheduled',
        scrollHint: '← Swipe sideways for the later days (the time column stays put)',
        rangeLabel: 'Range: ',
        colName: 'Name',
        colLineId: 'LINE ID',
        colEmail: 'Email',
        emailMissing: '(not set)',
        colKeyword: 'Match Keyword',
        colFirstSeen: 'First seen',
        colLastUpdated: 'Last active',
        copyBtn: 'Copy',
        copiedMsg: 'Copied!',
        teachersCount: function (n) { return n + ' teacher(s)'; },
        noTeachersRoster: 'No teacher has opened the scheduling link yet',
      },
    };

    function t(key) { return LANG[currentLang][key]; }

    function escapeHtml(s) {
      return String(s).replace(/[&<>"']/g, function (c) {
        return { '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' }[c];
      });
    }

    function applyStaticText() {
      document.getElementById('a_hTitle').textContent = t('title');
      document.getElementById('a_hSubtitle').textContent = t('subtitle');
      document.getElementById('a_langBtn').textContent = t('langBtn');
      document.getElementById('a_tabOpenSlots').textContent = t('tabOpenSlots');
      document.getElementById('a_tabByTime').textContent = t('tabByTime');
      document.getElementById('a_timeRefreshBtn').textContent = t('refresh');
      document.getElementById('a_tabTeachers').textContent = t('tabTeachers');
      document.getElementById('a_openRefreshBtn').textContent = t('refresh');
      document.getElementById('a_teachersRefreshBtn').textContent = t('refresh');
      document.getElementById('a_teacherSearch').placeholder = t('searchPlaceholder');
      document.getElementById('a_rosterSearch').placeholder = t('searchPlaceholder');
    }

    document.getElementById('a_langBtn').addEventListener('click', function () {
      currentLang = currentLang === 'zh' ? 'en' : 'zh';
      applyStaticText();
      if (lastTeachersOverview) renderFolderTabs();
      if (lastTeachersOverview) renderFolderPanel();
      if (lastTeachersOverview) renderByTime();
      if (lastRoster) renderTeachers(lastRoster);
    });

    function showView(view) {
      currentView = view;
      document.getElementById('a_openSlotsView').style.display = view === 'openSlots' ? 'block' : 'none';
      document.getElementById('a_byTimeView').style.display = view === 'byTime' ? 'block' : 'none';
      document.getElementById('a_teachersView').style.display = view === 'teachers' ? 'block' : 'none';
      document.getElementById('a_tabOpenSlots').classList.toggle('active', view === 'openSlots');
      document.getElementById('a_tabByTime').classList.toggle('active', view === 'byTime');
      document.getElementById('a_tabTeachers').classList.toggle('active', view === 'teachers');
      if (view === 'teachers' && !lastRoster) loadTeachers();
      if (view === 'byTime') {
        // 兩個分頁用的是同一份資料,已經載過就直接畫,不用再打一次 API
        if (lastTeachersOverview) renderByTime();
        else loadOpenSlots();
      }
    }
    document.getElementById('a_tabOpenSlots').addEventListener('click', function () { showView('openSlots'); });
    document.getElementById('a_tabByTime').addEventListener('click', function () { showView('byTime'); });
    document.getElementById('a_tabTeachers').addEventListener('click', function () { showView('teachers'); });
    document.getElementById('a_timeRefreshBtn').addEventListener('click', function () { loadOpenSlots(true); });
    document.getElementById('a_openRefreshBtn').addEventListener('click', function () { loadOpenSlots(true); });
    document.getElementById('a_teachersRefreshBtn').addEventListener('click', loadTeachers);

    // ---------------- 搜尋老師 ----------------
    let teacherQuery = '';   // 老師空堂分頁的搜尋字串
    let rosterQuery = '';    // 老師名單分頁的搜尋字串

    /** 名字有沒有包含搜尋字串(不分大小寫、前後空白不計) */
    function nameMatches(name, q) {
      if (!q) return true;
      return String(name || '').toLowerCase().indexOf(q) !== -1;
    }

    /** 依搜尋字串篩選後的老師清單 */
    function filteredOverview() {
      return (lastTeachersOverview || []).filter(function (tc) {
        return nameMatches(tc.name, teacherQuery);
      });
    }

    function bindSearchBox(inputId, clearId, rowId, onChange) {
      const input = document.getElementById(inputId);
      const row = document.getElementById(rowId);
      const apply = function () {
        row.classList.toggle('hasText', !!input.value);
        onChange(input.value.trim().toLowerCase());
      };
      input.addEventListener('input', apply);
      document.getElementById(clearId).addEventListener('click', function () {
        input.value = '';
        apply();
        input.focus();
      });
    }

    bindSearchBox('a_teacherSearch', 'a_searchClear', 'a_searchRow', function (q) {
      teacherQuery = q;
      renderFolderTabs();
      renderFolderPanel();
    });
    bindSearchBox('a_rosterSearch', 'a_rosterSearchClear', 'a_rosterSearchRow', function (q) {
      rosterQuery = q;
      if (lastRoster) renderTeachers(lastRoster);
    });

    // ---------------- Open Slots (folder tabs per teacher) ----------------
    function loadOpenSlots(force) {
      document.getElementById('a_openStatus').style.display = 'block';
      document.getElementById('a_openStatus').textContent = t('statusLoading');
      document.getElementById('a_openApp').style.display = 'none';

      callApi('getAdminWeeklyOverview', { idToken: idToken, refresh: !!force })
        .then(function (res) {
          if (!res || !res.ok) {
            document.getElementById('a_openStatus').textContent = t('loadFailed') + (res ? res.error : t('unknownError'));
            return;
          }
          lastTeachersOverview = res.teachers || [];
          if (res.days && res.days.length === 7) {
            DAYS = res.days;
            // 「時段找老師」預設停在今天
            if (!timeDayTouched) timeActiveDay = DAYS[0].key;
          }
          if (res.rangeLabel) RANGE_LABEL = res.rangeLabel;
          if (!activeTeacherId && lastTeachersOverview.length) activeTeacherId = lastTeachersOverview[0].lineUserId;
          document.getElementById('a_openStatus').style.display = 'none';
          document.getElementById('a_openApp').style.display = 'block';
          // 顯示資料實際產生的時間(可能來自 2 分鐘內的快取),而不是畫面繪製時間
          const generated = res.generatedAt ? new Date(res.generatedAt) : new Date();
          document.getElementById('a_openLastUpdated').textContent =
            t('lastUpdated') + generated.toLocaleString() +
            (RANGE_LABEL ? '　' + t('rangeLabel') + RANGE_LABEL : '');
          renderFolderTabs();
          renderFolderPanel();
          renderByTime();
        })
        .catch(function (err) {
          document.getElementById('a_openStatus').textContent = t('loadFailed') + err.message;
          document.getElementById('a_timeStatus').textContent = t('loadFailed') + err.message;
        });
    }

    function renderFolderTabs() {
      const wrap = document.getElementById('a_folderTabs');
      const hint = document.getElementById('a_searchHint');
      wrap.innerHTML = '';
      hint.textContent = '';

      const all = lastTeachersOverview || [];
      if (!all.length) {
        wrap.innerHTML = '<div class="empty" style="padding:10px 4px;">' + t('noTeachersOpen') + '</div>';
        return;
      }

      const list = filteredOverview();
      // 有在搜尋時,顯示「顯示 N / 共 M 位老師」讓人知道還有被篩掉的
      if (teacherQuery) hint.textContent = t('searchCount')(list.length, all.length);

      if (!list.length) {
        wrap.innerHTML = '<div class="empty" style="padding:10px 4px;">' +
          escapeHtml(t('searchNoMatch')(teacherQuery)) + '</div>';
        return;
      }

      // 目前選到的老師被搜尋條件篩掉時,自動改選第一個符合的
      const stillThere = list.some(function (tc) { return tc.lineUserId === activeTeacherId; });
      if (!stillThere) activeTeacherId = list[0].lineUserId;

      let activeTab = null;
      list.forEach(function (tc) {
        const tab = document.createElement('div');
        tab.className = 'folderTab' + (tc.lineUserId === activeTeacherId ? ' active' : '');
        tab.innerHTML = escapeHtml(tc.name) + '<span class="cnt">' + t('folderCnt')(tc.openCount) + '</span>';
        tab.addEventListener('click', function () {
          activeTeacherId = tc.lineUserId;
          renderFolderTabs();
          renderFolderPanel();
        });
        if (tc.lineUserId === activeTeacherId) activeTab = tab;
        wrap.appendChild(tab);
      });

      // 老師很多時,把選到的那個標籤捲進畫面內
      if (activeTab && activeTab.scrollIntoView) {
        try { activeTab.scrollIntoView({ block: 'nearest', inline: 'nearest' }); } catch (err) {}
      }
    }

    function renderFolderPanel() {
      const panel = document.getElementById('a_folderPanel');
      const tc = (lastTeachersOverview || []).find(function (x) { return x.lineUserId === activeTeacherId; });
      if (!tc) { panel.innerHTML = ''; return; }

      let html = '<div class="panelTitle">' + escapeHtml(tc.name) + '</div>';
      html += '<div class="panelSub">' + escapeHtml(t('panelSubtitle')(tc.openCount)) + '</div>';
      if (!tc.hasEmail) {
        html += '<div class="warnBox">' + escapeHtml(t('noEmailWarning')) + '</div>';
      }

      html += '<div class="gridLegend">' +
        '<span><i class="dot" style="background:#2e7dfa;"></i>' + escapeHtml(t('legendBooked')) + '</span>' +
        '<span><i class="dot" style="background:#06C755;"></i>' + escapeHtml(t('legendOpen')) + '</span>' +
        '<span><i class="dot" style="background:#fff;border:1px solid #ddd;"></i>' + escapeHtml(t('legendNone')) + '</span>' +
        '</div>';
      html += weekGridHtml(tc.template || []);
      html += '<div class="weekHint">' + escapeHtml(t('scrollHint')) + '</div>';

      panel.innerHTML = html;
      bindWeekScroll(panel);
    }

    /**
     * 把一位老師的固定課表畫成「時間 × 星期」的表格。
     *
     * 結構上刻意拆成三塊(標題列、時間欄、星期格子),而不是用一個 <table>:
     * LINE 內建瀏覽器對表格儲存格的 position: sticky 支援不完整,往右捲之後
     * 時間欄會整欄變成空白。拆開之後,左右捲動只會動到右邊的格子,
     * 時間欄跟標題列是獨立的區塊,永遠看得到。
     *
     *   藍底 = 已經有學生(格子裡是學生姓名)
     *   綠底 = 空堂,可以安排新學生
     *   白底 = 這個時段老師沒有排課
     */
    function weekGridHtml(template) {
      const map = {};
      template.forEach(function (s) { map[s.day + '|' + s.start] = s; });

      // 標題列:左邊「時間」+ 右邊七天(右邊這塊會跟著內容一起左右捲)
      let head = '<div class="weekHead">' +
        '<div class="timeHeadCell">' + escapeHtml(t('timeCol')) + '</div>' +
        '<div class="headScroll"><div class="dayRowHead">';
      DAYS.forEach(function (d) {
        // 標題寫「12/20」+「週日」兩行,今天那一欄加一個點標出來
        const name = currentLang === 'zh' ? (d.zh || t('dayShort')[d.key]) : d.key;
        head += '<div' + (d.isToday ? ' class="todayCol"' : '') + '>' +
          (d.date ? '<b>' + escapeHtml(d.date) + '</b>' : '') +
          '<span>' + escapeHtml(name) + '</span></div>';
      });
      head += '</div></div></div>';

      // 內容:左邊時間欄 + 右邊格子(兩邊列高相同,所以會對齊)
      let times = '<div class="timeCol">';
      let cells = '<div class="dayGrid">';

      slotStartList().forEach(function (m) {
        const startStr = minToHhmm(m);
        const hourTop = (m % 60 === 0) ? ' hourTop' : '';
        // 手機畫面窄,時間欄只顯示開始時間(每一格固定是一個時段)
        times += '<div class="timeCell' + hourTop + '">' + timeLabel12(startStr) + '</div>';

        DAYS.forEach(function (d) {
          const k = d.key;
          const s = map[k + '|' + startStr];
          let cls = 'empty';
          let txt = '';
          if (s && s.student) {
            cls = 'booked';
            txt = escapeHtml(s.student);
          } else if (s) {
            cls = 'open';
            txt = escapeHtml(t('gridOpen'));
          }
          cells += '<div class="' + cls + hourTop + '">' + txt + '</div>';
        });
      });

      times += '</div>';
      cells += '</div>';

      return '<div class="weekFrame">' + head +
        '<div class="weekBodyWrap">' + times + '<div class="bodyScroll">' + cells + '</div></div>' +
        '</div>';
    }

    /**
     * 讓標題列(週一～週日)跟著下面的格子一起左右捲動。
     * 每次重畫表格之後都要再呼叫一次,因為裡面的元素是新的。
     */
    function bindWeekScroll(root) {
      const body = root.querySelector('.bodyScroll');
      const head = root.querySelector('.headScroll');
      if (!body || !head) return;
      body.addEventListener('scroll', function () {
        head.scrollLeft = body.scrollLeft;
      });
    }

    // ---------------- 時段找老師(把同一份資料改用「時間」的角度切) ----------------
    let timeActiveDay = 'Mon';  // 載入資料後會改成今天
    let timeDayTouched = false; // 使用者自己點過星期標籤之後就不要再自動跳回今天

    function slotStartList() {
      const out = [];
      for (let m = CONFIG.SLOT_START_HOUR * 60; m < CONFIG.SLOT_END_HOUR * 60; m += CONFIG.SLOT_MINUTES) {
        out.push(m);
      }
      return out;
    }
    function padNum(n) { return n < 10 ? '0' + n : '' + n; }
    function minToHhmm(m) { return padNum(Math.floor(m / 60)) + ':' + padNum(m % 60); }

    // 這個星期幾、這個時間點,有哪些老師是空的
    function openTeachersAt(day, startStr) {
      return (lastTeachersOverview || []).filter(function (tc) {
        return (tc.template || []).some(function (s) {
          return s.day === day && s.start === startStr && !s.student;
        });
      });
    }

    function openSlotCountForDay(day) {
      let n = 0;
      slotStartList().forEach(function (m) {
        if (openTeachersAt(day, minToHhmm(m)).length > 0) n++;
      });
      return n;
    }

    function renderByTime() {
      if (!lastTeachersOverview) return;
      document.getElementById('a_timeStatus').style.display = 'none';
      document.getElementById('a_timeApp').style.display = 'block';
      document.getElementById('a_timeUpdated').textContent =
        document.getElementById('a_openLastUpdated').textContent;

      // 星期標籤(顯示每天有幾個時段還排得進新學生)
      const tabs = document.getElementById('a_timeDayTabs');
      tabs.innerHTML = '';
      DAYS.forEach(function (d) {
        const k = d.key;
        const cnt = openSlotCountForDay(k);
        const tab = document.createElement('div');
        tab.className = 'dayTab' + (k === timeActiveDay ? ' active' : '') + (cnt > 0 ? ' hasSlots' : '');
        const name = currentLang === 'zh' ? (d.zh || t('dayShort')[k]) : k;
        tab.innerHTML = (d.date ? d.date + ' ' : '') + name +
          (cnt > 0 ? '<span class="cnt">' + t('timeDayCnt')(cnt) + '</span>' : '');
        tab.addEventListener('click', function () { timeActiveDay = k; timeDayTouched = true; renderByTime(); });
        tabs.appendChild(tab);
      });

      // 時段清單:只列出「至少有一位老師有空」的時間
      const list = document.getElementById('a_timeList');
      list.innerHTML = '';
      let shown = 0;
      slotStartList().forEach(function (m) {
        const startStr = minToHhmm(m);
        const endStr = minToHhmm(m + CONFIG.SLOT_MINUTES);
        const teachers = openTeachersAt(timeActiveDay, startStr);
        if (!teachers.length) return;
        shown++;

        const row = document.createElement('div');
        row.className = 'timeRow';
        let names = '';
        teachers.forEach(function (tc) {
          names += '<span class="chip teacher">' + escapeHtml(tc.name) + '</span>';
        });
        row.innerHTML = '<div class="tSlot">' + formatRange12(startStr, endStr) + '</div>' +
          '<div class="tNames">' + names + '</div>';
        list.appendChild(row);
      });

      const activeDayInfo = DAYS.filter(function (d) { return d.key === timeActiveDay; })[0];
      const activeLabel = (activeDayInfo && activeDayInfo.date ? activeDayInfo.date + ' ' : '') +
        (currentLang === 'zh' && activeDayInfo && activeDayInfo.zh ? activeDayInfo.zh : t('dayShort')[timeActiveDay]);
      document.getElementById('a_timeTitle').textContent = t('timeTitle')(activeLabel);
      document.getElementById('a_timeSub').textContent = t('timeSub')(shown);
      if (!shown) {
        list.innerHTML = '<div class="emptyState">' + t('noOpenThisDay') + '</div>';
      }
    }

    // ---------------- Teacher Roster ----------------
    function copyToClipboard(text, btn) {
      const done = function () {
        const original = btn.textContent;
        btn.textContent = t('copiedMsg');
        setTimeout(function () { btn.textContent = original; }, 1500);
      };
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(done).catch(function () { window.prompt('Copy:', text); });
      } else {
        window.prompt('Copy:', text);
      }
    }

    function loadTeachers() {
      document.getElementById('a_teachersTable').innerHTML = '';
      document.getElementById('a_teachersCount').textContent = t('statusLoading');
      callApi('getTeacherRoster', { idToken: idToken })
        .then(function (res) {
          if (!res || !res.ok) {
            document.getElementById('a_teachersCount').textContent = t('loadFailed') + (res ? res.error : t('unknownError'));
            return;
          }
          lastRoster = res.teachers;
          renderTeachers(res.teachers);
        })
        .catch(function (err) {
          document.getElementById('a_teachersCount').textContent = t('loadFailed') + err.message;
        });
    }

    function renderTeachers(allTeachers) {
      const teachers = (allTeachers || []).filter(function (tc) {
        return nameMatches(tc.name, rosterQuery);
      });
      document.getElementById('a_teachersCount').textContent = rosterQuery
        ? t('searchCount')(teachers.length, (allTeachers || []).length)
        : t('teachersCount')(teachers.length);
      const table = document.getElementById('a_teachersTable');
      let html = '<tr><th>' + t('colName') + '</th><th>' + t('colLineId') + '</th><th>' +
        t('colEmail') + '</th><th>' +
        t('colKeyword') + '</th><th>' + t('colFirstSeen') + '</th><th>' + t('colLastUpdated') + '</th></tr>';
      if (teachers.length === 0) {
        html += '<tr><td colspan="6" class="empty">' +
          escapeHtml(rosterQuery ? t('searchNoMatch')(rosterQuery) : t('noTeachersRoster')) + '</td></tr>';
      }
      table.innerHTML = html;
      teachers.forEach(function (tc) {
        const tr = document.createElement('tr');
        const emailCell = tc.email
          ? escapeHtml(tc.email)
          : '<span style="color:#d17a00;">' + t('emailMissing') + '</span>';
        tr.innerHTML =
          '<td>' + escapeHtml(tc.name) + '</td>' +
          '<td style="font-family:monospace;">' + escapeHtml(tc.lineUserId) + '</td>' +
          '<td>' + emailCell + '</td>' +
          '<td>' + escapeHtml(tc.matchKeyword) + '</td>' +
          '<td>' + (tc.firstSeen ? new Date(tc.firstSeen).toLocaleString() : '-') + '</td>' +
          '<td>' + (tc.lastUpdated ? new Date(tc.lastUpdated).toLocaleString() : '-') + '</td>';
        const idCell = tr.children[1];
        const copyBtn = document.createElement('button');
        copyBtn.className = 'copyIdBtn';
        copyBtn.textContent = t('copyBtn');
        copyBtn.addEventListener('click', function () { copyToClipboard(tc.lineUserId, copyBtn); });
        idCell.appendChild(copyBtn);
        table.appendChild(tr);
      });
    }

    function init(token) {
      idToken = token;
      applyStaticText();
      showView('openSlots');
      loadOpenSlots();
    }

    return { init: init };
  })();
</script>

</body>
</html>
