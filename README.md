<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>🔥 불굴 길드 DB</title>
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@400;500;700;900&display=swap" rel="stylesheet">
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.0/firebase-database-compat.js"></script>
<style>
:root {
  --bg: #1c0a0a;
  --surface: #2d1010;
  --surface2: #3a1515;
  --border: rgba(255,100,80,0.2);
  --accent: #ff5533;
  --glow: 0 0 20px rgba(255,85,51,0.5);
  --text: #ffffff;
  --text2: #e8c4bc;
  --text3: #b08070;
  --radius: 14px;
  --sidebar-w: 230px;
  --tab-h: 64px;
}
* { box-sizing: border-box; -webkit-tap-highlight-color: transparent; margin: 0; padding: 0; }
html, body { background: linear-gradient(160deg,#1c0a0a 0%,#2e1010 40%,#1c0a0a 100%); color: var(--text); font-family: 'Noto Sans KR', sans-serif; min-height: 100vh; overflow-x: hidden; }
body::before { content:''; position:fixed; inset:0; z-index:0; background: radial-gradient(ellipse 80% 50% at 50% 100%, rgba(255,85,51,0.18) 0%, transparent 65%); pointer-events:none; }

#toast { position:fixed; top:20px; left:50%; transform:translateX(-50%) translateY(-80px); background:var(--surface); border:1px solid var(--border); border-radius:12px; padding:12px 24px; font-size:14px; font-weight:700; z-index:9999; transition:transform 0.3s; white-space:nowrap; }
#toast.show { transform:translateX(-50%) translateY(0); }

#loginScreen { display:flex; flex-direction:column; align-items:center; justify-content:center; min-height:100vh; padding:30px 24px; position:relative; z-index:1; }
.login-logo { font-size:56px; margin-bottom:8px; animation:logoPulse 3s ease-in-out infinite; }
@keyframes logoPulse { 0%,100%{filter:drop-shadow(0 0 15px rgba(255,61,61,0.6))} 50%{filter:drop-shadow(0 0 30px rgba(255,112,67,0.9))} }
.login-title { font-size:26px; font-weight:900; background:linear-gradient(135deg,#ff6b35,#ff3d3d); -webkit-background-clip:text; -webkit-text-fill-color:transparent; margin-bottom:4px; }
.login-sub { font-size:13px; color:var(--text3); margin-bottom:36px; }
.login-card { background:var(--surface); border:1px solid var(--border); border-radius:20px; padding:28px 24px; width:100%; max-width:320px; }
.login-card label { display:block; font-size:11px; font-weight:700; color:var(--text3); text-transform:uppercase; letter-spacing:1px; margin-bottom:6px; margin-top:14px; }
.login-card label:first-child { margin-top:0; }
.login-card input { width:100%; background:var(--bg); border:1px solid var(--border); color:var(--text); padding:14px 16px; border-radius:10px; font-size:16px; outline:none; font-family:inherit; transition:border 0.2s; }
.login-card input:focus { border-color:var(--accent); box-shadow:0 0 0 3px rgba(255,85,51,0.1); }
.btn-primary { width:100%; background:linear-gradient(135deg,#ff4b2b,#ff3d3d); color:#fff; border:none; padding:16px; border-radius:12px; font-size:16px; font-weight:700; cursor:pointer; font-family:inherit; transition:0.2s; box-shadow:var(--glow); margin-top:16px; }
.btn-primary:active { transform:scale(0.98); }
.admin-link { margin-top:24px; background:none; border:none; color:var(--text3); font-size:12px; cursor:pointer; font-family:inherit; }

#tabBar { position:fixed; bottom:0; left:0; right:0; z-index:1000; height:var(--tab-h); background:rgba(28,10,10,0.97); border-top:1px solid var(--border); backdrop-filter:blur(20px); display:grid; grid-template-columns:repeat(4,1fr); }
#tabBar.hidden { display:none; }
.tab-item { display:flex; flex-direction:column; align-items:center; justify-content:center; gap:3px; cursor:pointer; padding:8px 4px; color:var(--text3); border:none; background:none; font-family:inherit; }
.tab-item .tab-icon { font-size:22px; transition:0.2s; }
.tab-item .tab-label { font-size:10px; font-weight:600; }
.tab-item.active { color:var(--accent); }
.tab-item.active .tab-icon { filter:drop-shadow(0 0 6px var(--accent)); transform:translateY(-2px); }

#sidebar { display:none; }

.screen { display:none; position:relative; z-index:1; padding:20px 16px; padding-bottom:calc(var(--tab-h)+20px); max-width:100%; }
.screen.active { display:block; }

@media (min-width: 900px) {
  #tabBar { display:none !important; }
  #sidebar {
    display:flex !important; flex-direction:column;
    position:fixed; top:0; left:0; width:var(--sidebar-w); height:100vh;
    background:rgba(26,8,8,0.98); border-right:1px solid var(--border);
    backdrop-filter:blur(20px); z-index:100; overflow-y:auto;
  }
  .sb-logo { padding:24px 20px; border-bottom:1px solid var(--border); }
  .sb-logo .sb-icon { font-size:24px; }
  .sb-logo .sb-name { font-size:15px; font-weight:900; background:linear-gradient(135deg,#ff6b35,#ff3d3d); -webkit-background-clip:text; -webkit-text-fill-color:transparent; margin-top:4px; }
  .sb-logo .sb-sub { font-size:11px; color:var(--text3); margin-top:2px; }
  .sb-nav { padding:12px 0; flex:1; }
  .sb-divider { padding:14px 20px 4px; font-size:10px; font-weight:700; color:var(--accent); letter-spacing:1px; text-transform:uppercase; opacity:0.7; }
  .sb-item { display:flex; align-items:center; gap:12px; padding:13px 20px; cursor:pointer; border:none; background:none; width:100%; text-align:left; color:var(--text3); font-family:inherit; font-size:14px; font-weight:700; transition:0.15s; border-left:3px solid transparent; }
  .sb-item:hover { background:rgba(255,85,51,0.05); color:var(--text2); }
  .sb-item.active { background:rgba(255,85,51,0.08); color:var(--accent); border-left-color:var(--accent); }
  .sb-item .si-icon { font-size:17px; width:22px; text-align:center; }
  .sb-bottom { padding:16px 20px; border-top:1px solid var(--border); }
  .sb-nick { font-size:11px; color:var(--text3); margin-bottom:8px; }
  .sb-nick b { color:var(--accent); }
  .sb-admin-btn { width:100%; background:rgba(255,85,51,0.08); border:1px solid rgba(255,85,51,0.25); color:var(--text3); padding:9px; border-radius:8px; font-size:12px; font-weight:700; cursor:pointer; font-family:inherit; margin-bottom:8px; }
  .sb-admin-btn:hover { background:rgba(255,85,51,0.15); color:var(--text2); }
  .sb-logout { width:100%; background:rgba(255,255,255,0.04); border:1px solid var(--border); color:var(--text3); padding:9px; border-radius:8px; font-size:12px; font-weight:700; cursor:pointer; font-family:inherit; }
  #mainContent { margin-left:var(--sidebar-w); display:flex; justify-content:center; }
  .screen { padding:36px 48px; padding-bottom:48px; width:100%; max-width:880px; }
  .home-top-row { display:grid !important; grid-template-columns:1fr 1fr; gap:16px; margin-bottom:24px; }
  .home-stat-card { margin-bottom:0 !important; }
  .home-menu-grid { grid-template-columns:repeat(3,1fr) !important; }
  .home-menu-btn.big { grid-column:span 1 !important; height:130px; }
  .attack-2col { display:grid !important; grid-template-columns:260px 1fr; gap:24px; align-items:start; }
  .attack-left-col { position:sticky; top:20px; }
  .atk-grid { grid-template-columns:repeat(2,1fr) !important; }
  .def-grid { grid-template-columns:repeat(3,1fr) !important; }
  .pve-grid { grid-template-columns:repeat(4,1fr) !important; }
  .admin-2col { display:grid !important; grid-template-columns:1fr 1fr; gap:24px; }
  .atk-btn:hover,.def-btn:hover,.pve-btn:hover { transform:translateY(-2px); box-shadow:0 4px 16px rgba(0,0,0,0.4); }
  .home-menu-btn:hover { transform:translateY(-2px); box-shadow:0 6px 20px rgba(0,0,0,0.3); }
  .dropdown-sheet { position:absolute !important; inset:unset !important; top:calc(100% + 6px) !important; left:0 !important; right:0 !important; background:transparent !important; backdrop-filter:none !important; display:none !important; align-items:flex-start !important; }
  .dropdown-sheet.open { display:block !important; }
  .dropdown-inner { border-radius:var(--radius) !important; border:1px solid var(--border) !important; box-shadow:0 12px 40px rgba(0,0,0,0.7) !important; max-height:320px !important; }
  .dropdown-handle { display:none !important; }
  .def-selector-wrap { position:relative; }
  .modal-overlay { align-items:center !important; justify-content:center !important; }
  .modal-sheet { border-radius:20px !important; max-width:500px !important; padding:32px !important; max-height:80vh !important; }
  .modal-handle { display:none !important; }
}

.page-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:20px; padding-top:8px; }
.page-title { font-size:18px; font-weight:900; }
.btn-icon { background:var(--surface2); border:1px solid var(--border); color:var(--text2); padding:8px 14px; border-radius:10px; font-size:12px; font-weight:700; cursor:pointer; font-family:inherit; transition:0.2s; }
.section-title { font-size:12px; font-weight:700; color:var(--text3); margin-bottom:10px; text-transform:uppercase; letter-spacing:0.6px; }

.home-greeting { margin-bottom:20px; }
.home-greeting .hi { font-size:13px; color:var(--text3); }
.home-greeting .name { font-size:22px; font-weight:900; }
.home-greeting .name span { color:var(--accent); }
.home-top-row { margin-bottom:16px; }
.home-stat-card { background:var(--surface); border:1px solid var(--border); border-radius:var(--radius); padding:16px 20px; margin-bottom:16px; }
.home-stat-card .stat-label { font-size:11px; color:var(--text3); font-weight:700; text-transform:uppercase; letter-spacing:0.8px; margin-bottom:6px; }
.home-stat-card .stat-value { font-size:22px; font-weight:900; }
.home-stat-card .stat-value span { color:var(--accent); }
.home-stat-card .stat-rank { font-size:13px; color:var(--text2); margin-top:2px; }
.home-menu-grid { display:grid; grid-template-columns:1fr 1fr; gap:12px; margin-bottom:20px; }
.home-menu-btn { background:var(--surface); border:1px solid var(--border); border-radius:var(--radius); padding:18px 14px; cursor:pointer; font-family:inherit; text-align:center; transition:0.2s; display:flex; flex-direction:column; align-items:center; gap:8px; color:var(--text); }
.home-menu-btn:active { transform:scale(0.97); }
.home-menu-btn.big { grid-column:span 2; background:linear-gradient(135deg,rgba(255,75,43,0.12),rgba(255,61,61,0.06)); border-color:rgba(255,85,51,0.25); }
.home-menu-btn .menu-icon { font-size:26px; }
.home-menu-btn .menu-label { font-size:13px; font-weight:700; }
.home-menu-btn .menu-desc { font-size:11px; color:var(--text3); }

.def-selector { background:var(--surface); border:1px solid var(--border); border-radius:var(--radius); padding:16px; margin-bottom:14px; cursor:pointer; display:flex; align-items:center; justify-content:space-between; }
.def-sel-label { font-size:10px; color:var(--text3); font-weight:700; margin-bottom:3px; }
.def-sel-value { font-size:15px; font-weight:700; }
.def-arrow { font-size:16px; color:var(--accent); }

.dropdown-sheet { display:none; position:fixed; inset:0; z-index:2000; background:rgba(0,0,0,0.7); backdrop-filter:blur(4px); align-items:flex-end; }
.dropdown-sheet.open { display:flex; }
.dropdown-inner { background:var(--surface); border-radius:20px 20px 0 0; width:100%; max-height:65vh; overflow:hidden; display:flex; flex-direction:column; padding-bottom:20px; }
.dropdown-handle { width:36px; height:4px; background:rgba(255,255,255,0.2); border-radius:2px; margin:12px auto 14px; }
.dropdown-search { margin:0 14px 10px; background:var(--bg); border:1px solid var(--border); color:var(--text); padding:12px 14px; border-radius:10px; font-size:15px; outline:none; font-family:inherit; }
.dropdown-search:focus { border-color:var(--accent); }
.dropdown-list-inner { overflow-y:auto; flex:1; }
.dropdown-item { padding:15px 20px; border-bottom:1px solid rgba(255,255,255,0.04); cursor:pointer; display:flex; justify-content:space-between; align-items:center; }
.dropdown-item:active { background:rgba(255,85,51,0.07); }
.d-name { font-size:15px; font-weight:700; }
.d-stat { font-size:11px; color:var(--text3); }

.atk-grid { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-bottom:14px; }
.atk-btn { background:var(--surface); border:1px solid var(--border); border-radius:12px; padding:14px 10px; cursor:pointer; text-align:center; transition:0.2s; }
.atk-btn:active { transform:scale(0.97); }
.atk-btn.active { background:rgba(255,85,51,0.1); border-color:var(--accent); box-shadow:0 0 12px rgba(255,85,51,0.2); }
.a-name { font-size:13px; font-weight:700; margin-bottom:4px; }
.a-stat { font-size:11px; color:var(--text3); }

.atk-card { background:var(--surface); border:1px solid var(--border); border-radius:var(--radius); padding:20px; margin-bottom:14px; display:none; }
.atk-card-header { display:flex; justify-content:space-between; align-items:flex-start; margin-bottom:14px; padding-bottom:12px; border-bottom:1px solid var(--border); }
.atk-card-name { font-size:19px; font-weight:900; }
.atk-card-maker { font-size:11px; color:var(--text3); margin-top:3px; }
.win-rate-badge { background:rgba(255,85,51,0.08); border:1px solid rgba(255,85,51,0.25); border-radius:10px; padding:8px 14px; text-align:center; flex-shrink:0; }
.rate-num { font-size:20px; font-weight:900; color:var(--accent); }
.rate-label { font-size:10px; color:var(--text3); }
.info-chips { display:flex; flex-wrap:wrap; gap:8px; margin-bottom:12px; }
.chip { background:var(--surface2); border:1px solid var(--border); border-radius:8px; padding:6px 12px; font-size:12px; }
.chip-label { color:var(--text3); font-size:10px; display:block; margin-bottom:2px; }
.chip-value { color:var(--text); font-weight:600; }
.info-block { background:var(--surface2); border-radius:10px; padding:12px 14px; margin-bottom:8px; }
.ib-label { font-size:10px; color:var(--accent); font-weight:700; margin-bottom:5px; text-transform:uppercase; letter-spacing:0.5px; }
.ib-value { font-size:13px; color:var(--text); line-height:1.7; white-space:pre-wrap; word-break:break-word; }
.recent-record { display:flex; gap:6px; }
.rec-dot { width:28px; height:28px; border-radius:50%; display:flex; align-items:center; justify-content:center; font-size:11px; font-weight:900; }
.rec-dot.win { background:rgba(40,167,69,0.15); color:#5cb85c; }
.rec-dot.lose { background:rgba(220,53,69,0.15); color:#e55353; }
.wl-btns { display:grid; grid-template-columns:1fr 1fr; gap:12px; margin-top:14px; }
.btn-win { background:linear-gradient(135deg,#1a5c38,#27ae60); color:#fff; border:none; padding:18px; border-radius:12px; font-size:17px; font-weight:900; cursor:pointer; font-family:inherit; transition:0.2s; }
.btn-lose { background:linear-gradient(135deg,#6b1515,#c0392b); color:#fff; border:none; padding:18px; border-radius:12px; font-size:17px; font-weight:900; cursor:pointer; font-family:inherit; transition:0.2s; }
.btn-win:active,.btn-lose:active { transform:scale(0.97); }

.rank-card { background:var(--surface); border:1px solid var(--border); border-radius:var(--radius); overflow:hidden; margin-bottom:8px; }
.rank-row { display:flex; align-items:center; padding:12px 16px; gap:12px; border-bottom:1px solid rgba(255,255,255,0.04); }
.rank-row:last-child { border-bottom:none; }
.rank-num { font-size:13px; font-weight:900; color:var(--text3); width:22px; text-align:center; flex-shrink:0; }
.rank-name { flex:1; font-size:14px; font-weight:700; }
.rank-stat { text-align:right; }
.rs-main { font-size:13px; font-weight:700; }
.rs-sub { font-size:11px; color:var(--text3); margin-top:1px; }
.more-rank-msg { text-align:center; font-size:12px; color:var(--text3); padding:10px; display:none; }

.def-grid { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-bottom:14px; }
.def-btn { background:var(--surface); border:1px solid var(--border); border-radius:12px; padding:16px 12px; cursor:pointer; text-align:center; font-size:13px; font-weight:700; color:var(--text); transition:0.2s; }
.def-btn:active { transform:scale(0.97); }
.def-btn.active { background:rgba(255,85,51,0.1); border-color:var(--accent); }

.pve-tabs { display:flex; gap:8px; margin-bottom:14px; }
.pve-tab-btn { flex:1; padding:12px; background:var(--surface); border:1px solid var(--border); border-radius:10px; color:var(--text2); font-size:14px; font-weight:700; cursor:pointer; font-family:inherit; transition:0.2s; }
.pve-tab-btn.active { background:rgba(255,85,51,0.1); border-color:var(--accent); color:#fff; }
.pve-grid { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-bottom:14px; }
.pve-btn { background:var(--surface); border:1px solid var(--border); border-radius:12px; padding:16px 10px; cursor:pointer; text-align:center; font-size:13px; font-weight:700; color:var(--text); transition:0.2s; }
.pve-btn:active { transform:scale(0.97); }
.pve-btn.active { background:rgba(255,85,51,0.1); border-color:var(--accent); }
.pve-btn.fire { background:linear-gradient(135deg,rgba(241,39,17,0.18),rgba(245,175,25,0.12)); border-color:#f5af19; color:#f5af19; animation:fireGlow 2s ease-in-out infinite alternate; }
@keyframes fireGlow { 0%{box-shadow:0 0 8px rgba(241,39,17,0.3)} 100%{box-shadow:0 0 20px rgba(245,175,25,0.5)} }
.pve-sel { background:var(--surface2); border:1px solid var(--border); color:var(--text); padding:11px 12px; border-radius:10px; font-size:14px; font-weight:700; font-family:inherit; outline:none; }
.pve-sel:focus { border-color:var(--accent); }
.pve-detail-wrap { margin-bottom:14px; }
.pve-detail-chips { display:flex; flex-wrap:wrap; gap:8px; }
.pve-detail-chip { background:var(--surface2); border:1px solid var(--border); color:var(--text2); padding:8px 12px; border-radius:999px; font-size:12px; font-weight:700; cursor:pointer; font-family:inherit; }
.pve-detail-chip.active { background:rgba(255,85,51,0.12); border-color:var(--accent); color:#fff; }
.pve-manage-box { background:var(--surface2); border:1px solid var(--border); border-radius:12px; padding:12px; margin-bottom:12px; }
.pve-manage-title { font-size:11px; color:var(--accent); font-weight:700; margin-bottom:8px; text-transform:uppercase; letter-spacing:0.5px; }
.pve-detail-list-admin { display:flex; flex-direction:column; gap:8px; margin-top:10px; }
.pve-detail-row { display:flex; align-items:center; justify-content:space-between; gap:8px; background:rgba(0,0,0,0.12); border:1px solid rgba(255,255,255,0.06); border-radius:10px; padding:9px 10px; }
.pve-detail-row.active { border-color:var(--accent); background:rgba(255,85,51,0.08); }
.pve-detail-row-name { font-size:12px; font-weight:700; flex:1; }

.admin-section { margin-bottom:20px; padding-bottom:20px; border-bottom:1px solid var(--border); }
.admin-section:last-child { border-bottom:none; }
.admin-section-title { font-size:11px; font-weight:700; color:var(--accent); text-transform:uppercase; letter-spacing:0.8px; margin-bottom:10px; }
.form-input,.form-select,.form-textarea { width:100%; background:var(--bg); border:1px solid var(--border); color:var(--text); padding:11px 13px; border-radius:9px; font-size:14px; outline:none; margin-bottom:7px; font-family:inherit; }
.form-textarea { resize:vertical; }
.form-input:focus,.form-select:focus,.form-textarea:focus { border-color:var(--accent); }
.btn-row { display:flex; gap:8px; flex-wrap:wrap; }
.btn-sm { padding:9px 15px; border-radius:8px; font-size:13px; font-weight:700; cursor:pointer; border:none; font-family:inherit; }
.btn-blue { background:var(--accent); color:#fff; }
.btn-red { background:#c0392b; color:#fff; }
.btn-gray { background:var(--surface2); color:var(--text2); border:1px solid var(--border); }
.btn-green { background:#27ae60; color:#fff; }
.btn-xs { width:26px; height:26px; border-radius:6px; font-size:14px; font-weight:900; cursor:pointer; border:none; display:flex; align-items:center; justify-content:center; font-family:inherit; }
.danger-btn { width:100%; background:linear-gradient(135deg,#7b0000,#c0392b); color:#fff; border:none; padding:15px; border-radius:12px; font-size:14px; font-weight:700; cursor:pointer; font-family:inherit; margin-top:8px; }

.member-row { display:flex; align-items:center; justify-content:space-between; padding:14px 16px; border-bottom:1px solid rgba(255,255,255,0.05); }
.member-row:last-child { border-bottom:none; }
.member-name { font-size:14px; font-weight:700; }
.member-code { font-size:12px; color:var(--text3); margin-top:3px; letter-spacing:1px; }
.report-row { display:flex; align-items:center; justify-content:space-between; padding:12px 0; border-bottom:1px solid var(--border); }
.report-row:last-child { border-bottom:none; }
.report-name { font-size:13px; font-weight:700; }
.report-sub { font-size:11px; color:var(--text3); margin-top:3px; }
.score-row { display:flex; align-items:center; justify-content:space-between; padding:12px 16px; border-bottom:1px solid rgba(255,255,255,0.05); }
.score-row:last-child { border-bottom:none; }
.score-row-name { font-size:13px; font-weight:700; min-width:70px; }
.score-controls { display:flex; align-items:center; gap:5px; flex-wrap:wrap; }
.score-val { font-size:12px; font-weight:700; min-width:30px; text-align:center; }
.score-val.win { color:#5cb85c; }
.score-val.lose { color:#e55353; }
.list-card { background:var(--surface); border:1px solid var(--border); border-radius:var(--radius); overflow:hidden; }
.empty-state { text-align:center; padding:36px 20px; color:var(--text3); font-size:14px; }

.modal-overlay { display:none; position:fixed; inset:0; z-index:3000; background:rgba(0,0,0,0.8); backdrop-filter:blur(4px); align-items:flex-end; }
.modal-overlay.open { display:flex; }
.modal-sheet { background:var(--surface); border-radius:20px 20px 0 0; width:100%; max-height:85vh; overflow-y:auto; padding:24px 20px 36px; }
.modal-handle { width:36px; height:4px; background:rgba(255,255,255,0.2); border-radius:2px; margin:-12px auto 18px; }
.modal-title { font-size:17px; font-weight:900; margin-bottom:18px; }
.modal-btns { display:grid; grid-template-columns:1fr 1fr; gap:10px; margin-top:14px; }
.review-modal { display:none; position:fixed; inset:0; z-index:4000; background:rgba(0,0,0,0.85); backdrop-filter:blur(4px); align-items:center; justify-content:center; padding:20px; }
.review-modal.open { display:flex; }
.review-inner { background:var(--surface); border:1px solid var(--border); border-radius:20px; width:100%; max-width:420px; padding:24px; max-height:80vh; overflow-y:auto; }
.review-inner h3 { font-size:16px; font-weight:900; margin:0 0 14px; }
.review-field { margin-bottom:10px; }
.rf-label { font-size:10px; color:var(--accent); font-weight:700; margin-bottom:3px; }
.rf-value { font-size:13px; color:var(--text); white-space:pre-wrap; }
::-webkit-scrollbar { width:4px; }
::-webkit-scrollbar-thumb { background:rgba(255,85,51,0.25); border-radius:2px; }
</style>
</head>
<body>
<div id="toast"></div>

<div id="loginScreen">
  <div class="login-logo">🔥</div>
  <div class="login-title">불굴 길드 DB</div>
  <div class="login-sub">BULGUL GUILD</div>
  <div class="login-card">
    <label>닉네임</label>
    <input id="nickInput" type="text" placeholder="게임 닉네임" autocomplete="off">
    <label>입장 코드</label>
    <input id="codeInput" type="password" placeholder="6자리 코드" autocomplete="off">
    <button class="btn-primary" onclick="tryLogin()">입장하기 →</button>
  </div>
  <button class="admin-link" onclick="adminLogin()">관리자 로그인</button>
</div>

<div id="sidebar">
  <div class="sb-logo">
    <div class="sb-icon">🔥</div>
    <div class="sb-name">불굴 길드 DB</div>
    <div class="sb-sub">BULGUL GUILD</div>
  </div>
  <nav class="sb-nav">
    <button class="sb-item active" onclick="switchTab('home')"><span class="si-icon">🏠</span> 홈</button>
    <button class="sb-item" onclick="switchTab('attack')"><span class="si-icon">⚔️</span> 길드전 공격</button>
    <button class="sb-item" onclick="switchTab('defense')"><span class="si-icon">🛡️</span> 추천 방어</button>
    <button class="sb-item" onclick="switchTab('pve')"><span class="si-icon">🏰</span> PVE 공략</button>
    <div id="adminNavSection" style="display:none;">
      <div class="sb-divider">관리자</div>
      <button class="sb-item" onclick="switchTab('adminMembers')"><span class="si-icon">👥</span> 길드원 관리</button>
      <button class="sb-item" onclick="switchTab('adminReports')"><span class="si-icon">📋</span> 제보 관리</button>
      <button class="sb-item" onclick="switchTab('adminScores')"><span class="si-icon">📊</span> 승패 관리</button>
    </div>
  </nav>
  <div class="sb-bottom">
    <div class="sb-nick">접속 중: <b id="sidebarNick">-</b></div>
    <button id="sbAdminBtn" class="sb-admin-btn" onclick="tryAdminSwitch()">🔐 관리자 전환</button>
    <button class="sb-logout" onclick="doLogout()">로그아웃</button>
  </div>
</div>

<div id="mainContent">
  <div id="tabBar" class="hidden">
    <button class="tab-item active" onclick="switchTab('home')"><div class="tab-icon">🏠</div><div class="tab-label">홈</div></button>
    <button class="tab-item" onclick="switchTab('attack')"><div class="tab-icon">⚔️</div><div class="tab-label">공격</div></button>
    <button class="tab-item" onclick="switchTab('defense')"><div class="tab-icon">🛡️</div><div class="tab-label">방어</div></button>
    <button class="tab-item" onclick="switchTab('pve')"><div class="tab-icon">🏰</div><div class="tab-label">PVE</div></button>
  </div>

  <div id="homeScreen" class="screen">
    <div class="page-header">
      <div class="page-title">🔥 홈</div>
      <button class="btn-icon" id="mobileLogout" onclick="doLogout()">로그아웃</button>
    </div>
    <div class="home-greeting">
      <div class="hi">안녕하세요,</div>
      <div class="name"><span id="homeNick">길드원</span>님 👋</div>
    </div>
    <div class="home-top-row">
      <div class="home-stat-card">
        <div class="stat-label">내 시즌 전적</div>
        <div class="stat-value" id="homeStatValue"><span>0</span>승 0패</div>
        <div class="stat-rank" id="homeStatRank">로딩중...</div>
      </div>
    </div>
    <div class="section-title" style="margin-top:4px;">빠른 메뉴</div>
    <div class="home-menu-grid">
      <button class="home-menu-btn big" onclick="switchTab('attack')">
        <div class="menu-icon">⚔️</div>
        <div class="menu-label">길드전 공격</div>
        <div class="menu-desc">방어팀 선택 후 공격덱 기록</div>
      </button>
      <button class="home-menu-btn" onclick="switchTab('defense')">
        <div class="menu-icon">🛡️</div>
        <div class="menu-label">추천 방어</div>
        <div class="menu-desc">방어덱 공략 보기</div>
      </button>
      <button class="home-menu-btn" onclick="switchTab('pve')">
        <div class="menu-icon">🏰</div>
        <div class="menu-label">PVE 공략</div>
        <div class="menu-desc">공성전 · 강림원정대</div>
      </button>
    </div>
  </div>

  <div id="attackScreen" class="screen">
    <div class="page-header">
      <div class="page-title">⚔️ 길드전</div>
      <button class="btn-icon" id="atkAdminBtn" onclick="toggleAttackAdmin()">관리자</button>
    </div>
    <div class="attack-2col">
      <div class="attack-left-col">
        <div class="def-selector-wrap">
          <div class="def-selector" onclick="openDefDropdown()">
            <div>
              <div class="def-sel-label">방어팀 선택</div>
              <div class="def-sel-value" id="defCurrentText">선택해주세요</div>
            </div>
            <div class="def-arrow">▼</div>
          </div>
          <div id="defDropdownSheet" class="dropdown-sheet" onclick="closeDefDropdown(event)">
            <div class="dropdown-inner" onclick="event.stopPropagation()">
              <div class="dropdown-handle"></div>
              <input id="defSearchInput" class="dropdown-search" placeholder="🔍 검색..." oninput="filterDefense()">
              <div id="defRealList" class="dropdown-list-inner"></div>
            </div>
          </div>
        </div>
        <div id="attackList" class="atk-grid"></div>
        <div id="atkSuggestBtn" style="display:none; margin-bottom:14px;">
          <button onclick="openModal('attack')" class="btn-icon" style="width:100%;padding:13px;border-radius:12px;border-style:dashed;font-size:13px;">+ 공격덱 제보</button>
        </div>
      </div>
      <div>
        <div id="attackCard" class="atk-card">
          <div class="atk-card-header">
            <div>
              <div class="atk-card-name"><span id="cardFire"></span> <span id="cardName"></span></div>
              <div class="atk-card-maker" id="cardMaker"></div>
              <div style="margin-top:6px;font-size:13px;color:var(--text2);"><span id="cardWin">0</span>승 <span id="cardLose">0</span>패</div>
            </div>
            <div class="win-rate-badge">
              <div class="rate-num"><span id="cardRate">0</span>%</div>
              <div class="rate-label">승률</div>
            </div>
          </div>
          <div class="info-chips">
            <div class="chip"><span class="chip-label">속공</span><span class="chip-value" id="cardType">-</span></div>
            <div class="chip"><span class="chip-label">반지</span><span class="chip-value" id="cardRing">-</span></div>
            <div class="chip"><span class="chip-label">펫</span><span class="chip-value" id="cardPet">-</span></div>
          </div>
          <div class="info-block"><div class="ib-label">진형</div><div class="ib-value" id="cardFormation">-</div></div>
          <div class="info-block"><div class="ib-label">스킬순서</div><div class="ib-value" id="cardSkill">-</div></div>
          <div class="info-block"><div class="ib-label">장비 · 특이사항</div><div class="ib-value" id="cardArmor">-</div></div>
          <div class="info-block">
            <div class="ib-label">최근 5경기</div>
            <div id="recentRecord" class="recent-record"></div>
          </div>
          <div class="wl-btns">
            <button class="btn-win" onclick="addWin()">🏆 승리</button>
            <button class="btn-lose" onclick="addLose()">💀 패배</button>
          </div>
          <div style="text-align:right;margin-top:10px;">
            <button onclick="resetRecord()" style="background:none;border:none;color:var(--text3);font-size:12px;cursor:pointer;text-decoration:underline;font-family:inherit;">[관리자] 기록 초기화</button>
          </div>
        </div>
        <div style="margin-top:20px;">
          <div class="section-title">🏆 시즌 랭킹</div>
          <div id="rankingList" class="rank-card"></div>
          <div id="moreRankMsg" class="more-rank-msg">* 11위 이하는 관리자만 볼 수 있습니다</div>
        </div>
      </div>
    </div>
    <div id="attackAdminPanel" style="display:none; margin-top:24px; padding-top:24px; border-top:2px solid var(--border);">
      <div style="font-size:15px;font-weight:900;margin-bottom:16px;">🛠️ 공격 관리자</div>
      <div class="admin-section">
        <div class="admin-section-title">🛡️ 방어팀 관리</div>
        <input class="form-input" id="newDefName" placeholder="새 방어팀 이름">
        <div class="btn-row"><button class="btn-sm btn-blue" onclick="addDefense()">추가</button><button class="btn-sm btn-red" onclick="delDefense()">현재 삭제</button></div>
      </div>
      <div class="admin-section">
        <div class="admin-section-title">⚔️ 공격팀 관리</div>
        <input class="form-input" id="atkName" placeholder="공격팀 이름">
        <select class="form-select" id="atkType"><option value="" disabled selected>속공 선택</option><option value="속공 따야 함">⚡ 속공 따야 함</option><option value="내줘도 됨">🛡️ 내줘도 됨</option></select>
        <input class="form-input" id="ringRec" placeholder="반지">
        <input class="form-input" id="atkPet" placeholder="펫">
        <input class="form-input" id="atkFormation" placeholder="진형">
        <textarea class="form-textarea" id="armorRec" rows="2" placeholder="장비/특이사항"></textarea>
        <textarea class="form-textarea" id="skillOrder" rows="2" placeholder="스킬"></textarea>
        <div class="btn-row"><button class="btn-sm btn-blue" onclick="addAttack()">추가</button><button class="btn-sm btn-blue" onclick="editAttack()">수정</button><button class="btn-sm btn-red" onclick="delAttack()">삭제</button></div>
      </div>
    </div>
  </div>

  <div id="defenseScreen" class="screen">
    <div class="page-header">
      <div class="page-title">🛡️ 추천 방어</div>
      <button class="btn-icon" id="defAdminBtn" onclick="toggleDefenseAdmin()">관리자</button>
    </div>
    <div id="recDefList" class="def-grid"></div>
    <div style="margin-bottom:14px;">
      <button onclick="openModal('defense')" class="btn-icon" style="width:100%;padding:13px;border-radius:12px;border-style:dashed;font-size:13px;">+ 방어덱 제보</button>
    </div>
    <div id="recDefCard" class="atk-card">
      <div class="atk-card-header" style="margin-bottom:12px;padding-bottom:12px;">
        <div><div class="atk-card-name" id="rdName"></div><div class="atk-card-maker" id="rdMaker"></div></div>
      </div>
      <div class="info-block"><div class="ib-label">반지 추천</div><div class="ib-value" id="rdHeroes">-</div></div>
      <div class="info-chips">
        <div class="chip"><span class="chip-label">진형</span><span class="chip-value" id="rdFormation">-</span></div>
        <div class="chip"><span class="chip-label">펫</span><span class="chip-value" id="rdPet">-</span></div>
      </div>
      <div class="info-block"><div class="ib-label">스킬순서</div><div class="ib-value" id="rdSkill">-</div></div>
      <div class="info-block"><div class="ib-label">설명 · 팁</div><div class="ib-value" id="rdDesc">-</div></div>
    </div>
    <div id="defenseAdminPanel" style="display:none; margin-top:24px; padding-top:24px; border-top:2px solid var(--border);">
      <div style="font-size:15px;font-weight:900;margin-bottom:16px;">🛠️ 방어 관리자</div>
      <div class="admin-section">
        <div class="admin-section-title">📝 추천 방어팀 관리</div>
        <input class="form-input" id="rdInputName" placeholder="팀 이름">
        <input class="form-input" id="rdInputHeroes" placeholder="반지 추천">
        <input class="form-input" id="rdInputFormation" placeholder="진형">
        <input class="form-input" id="rdInputPet" placeholder="펫">
        <textarea class="form-textarea" id="rdInputSkill" rows="2" placeholder="스킬순서"></textarea>
        <textarea class="form-textarea" id="rdInputDesc" rows="3" placeholder="설명"></textarea>
        <div class="btn-row"><button class="btn-sm btn-blue" onclick="addRecDefense()">추가</button><button class="btn-sm btn-blue" onclick="editRecDefense()">수정</button><button class="btn-sm btn-red" onclick="delRecDefense()">삭제</button></div>
      </div>
    </div>
  </div>

  <div id="pveScreen" class="screen">
    <div class="page-header"><div class="page-title">🏰 PVE 공략</div></div>
    <div class="pve-tabs">
      <button id="tabSiege" class="pve-tab-btn active" onclick="renderPveList('siege')">공성전</button>
      <button id="tabAdvent" class="pve-tab-btn" onclick="renderPveList('advent')">강림원정대</button>
    </div>
    <div id="pveList" class="pve-grid"></div>
    <div id="pveDetailCard" class="atk-card" style="display:none;">
      <div class="atk-card-header" style="margin-bottom:14px;padding-bottom:12px;">
        <div class="atk-card-name" id="pveCardTitle"></div>
      </div>
      <div id="pveTurnArea" style="display:none;margin-bottom:10px;">
        <div style="font-size:10px;color:var(--text3);font-weight:700;margin-bottom:5px;">⏳ 턴 수</div>
        <select id="pveTurnSelect" class="pve-sel" onchange="changePveTurn()" style="width:auto;min-width:120px;">
          <option value="8">8턴</option><option value="12">12턴</option><option value="16">16턴</option><option value="20">20턴</option><option value="24">24턴</option>
        </select>
      </div>
      <div id="pveBuildArea" style="display:none;margin-bottom:14px;">
        <div style="font-size:10px;color:var(--text3);font-weight:700;margin-bottom:5px;">🛠️ 빌드</div>
        <select id="pveBuildSelect" class="pve-sel" onchange="changePveBuild()" style="width:auto;min-width:120px;">
          <option value="build1">빌드 1</option><option value="build2">빌드 2</option><option value="build3">빌드 3</option><option value="build4">빌드 4</option>
        </select>
      </div>
      <div id="pveDetailArea" class="pve-detail-wrap" style="display:none;">
        <div style="font-size:10px;color:var(--text3);font-weight:700;margin-bottom:5px;">📌 세부사항</div>
        <div id="pveDetailList" class="pve-detail-chips"></div>
      </div>
      <div id="pveViewMode">
        <div class="info-block"><div class="ib-label">⚔️ 덱 조합</div><div class="ib-value" id="viewPveDeck">-</div></div>
        <div class="info-block"><div class="ib-label">📜 스킬 순서</div><div class="ib-value" id="viewPveSkill">-</div></div>
        <div class="info-block"><div class="ib-label">🛡️ 장비 세팅</div><div class="ib-value" id="viewPveEquip">-</div></div>
        <div style="text-align:right;margin-top:10px;"><button onclick="enablePveEdit()" class="btn-sm btn-blue">관리자 수정</button></div>
      </div>
      <div id="pveEditMode" style="display:none;">
        <div class="btn-row" style="margin-bottom:10px;">
          <button onclick="copyPveData()" class="btn-sm btn-gray">📤 복사</button>
          <button onclick="pastePveData()" class="btn-sm btn-gray">📥 붙여넣기</button>
        </div>
        <div style="font-size:10px;color:var(--accent);font-weight:700;margin-bottom:4px;">빌드 이름</div>
        <input class="form-input" id="editBuildName" placeholder="예: 딜링 빌드, 탱커 빌드..." style="margin-bottom:12px;">

        <div class="pve-manage-box">
          <div class="pve-manage-title">+ UI · 세부사항 등록</div>
          <input class="form-input" id="editDetailName" placeholder="세부사항 이름 입력 (예: 카일 있음, 속공용, 안정형)">
          <div class="btn-row">
            <button onclick="addPveDetail()" class="btn-sm btn-blue">세부사항 등록</button>
            <button onclick="clearPveDetailSelection()" class="btn-sm btn-gray">기본 빌드 편집</button>
            <button onclick="deleteCurrentPveDetail()" class="btn-sm btn-red">현재 세부사항 삭제</button>
          </div>
          <div id="pveDetailAdminList" class="pve-detail-list-admin"></div>
        </div>

        <div style="font-size:10px;color:var(--accent);font-weight:700;margin-bottom:4px;">덱 조합</div>
        <textarea class="form-textarea" id="editPveDeck" rows="3"></textarea>
        <div style="font-size:10px;color:var(--accent);font-weight:700;margin-bottom:4px;">스킬 순서</div>
        <textarea class="form-textarea" id="editPveSkill" rows="4"></textarea>
        <div style="font-size:10px;color:var(--accent);font-weight:700;margin-bottom:4px;">장비 세팅</div>
        <textarea class="form-textarea" id="editPveEquip" rows="5"></textarea>
        <div class="btn-row" style="margin-top:6px;">
          <button onclick="savePveData()" class="btn-sm btn-green" style="flex:1;padding:12px;">저장</button>
          <button onclick="cancelPveEdit()" class="btn-sm btn-gray" style="flex:1;padding:12px;">취소</button>
        </div>
      </div>
    </div>
  </div>

  <div id="adminMembersScreen" class="screen">
    <div class="page-header">
      <div class="page-title">👥 길드원 관리</div>
    </div>
    <div class="admin-section">
      <div class="admin-section-title">🔑 입장코드 발급</div>
      <div style="display:flex;gap:8px;">
        <input class="form-input" id="newUserNick2" placeholder="닉네임 입력" style="margin:0;flex:1;">
        <button class="btn-sm btn-green" style="white-space:nowrap;" onclick="issueKey2()">발급</button>
      </div>
    </div>
    <div class="admin-section">
      <div class="admin-section-title">🔍 검색</div>
      <input class="form-input" id="keySearchInput2" placeholder="닉네임 검색..." oninput="filterKeys2()" style="margin:0;">
    </div>
    <div class="admin-section-title">전체 길드원</div>
    <div id="userKeyList2" class="list-card">
      <div class="empty-state">로딩중...</div>
    </div>
  </div>

  <div id="adminReportsScreen" class="screen">
    <div class="page-header">
      <div class="page-title">📋 제보 관리</div>
      <button class="btn-icon" onclick="loadAdminReports()">새로고침</button>
    </div>
    <div class="admin-section">
      <div class="admin-section-title">⚔️ 공격덱 제보</div>
      <div id="atkSuggestionList2" class="list-card">
        <div class="empty-state">로딩중...</div>
      </div>
    </div>
    <div>
      <div class="admin-section-title">🛡️ 방어덱 제보</div>
      <div id="defSuggestionList2" class="list-card">
        <div class="empty-state">로딩중...</div>
      </div>
    </div>
  </div>

  <div id="adminScoresScreen" class="screen">
    <div class="page-header">
      <div class="page-title">📊 승패 관리</div>
      <button class="btn-icon" onclick="loadAdminScores()">새로고침</button>
    </div>
    <div class="admin-section">
      <div class="admin-section-title">👥 승패 수정</div>
      <div id="adminUserList2" class="list-card">
        <div class="empty-state">로딩중...</div>
      </div>
    </div>
    <div>
      <div class="admin-section-title" style="color:#c0392b;">⚠️ 위험</div>
      <button class="danger-btn" onclick="resetSeason()">시즌 초기화 (모든 승패 삭제)</button>
    </div>
  </div>
</div>

<div id="modalOverlay" class="modal-overlay" onclick="closeModal(event)">
  <div class="modal-sheet" onclick="event.stopPropagation()">
    <div class="modal-handle"></div>
    <div class="modal-title" id="modalTitle">제보하기</div>
    <div id="modalBody"></div>
    <div class="modal-btns">
      <button id="modalSubmitBtn" class="btn-sm btn-blue" style="padding:14px;">제보 보내기</button>
      <button onclick="closeModal()" class="btn-sm btn-gray" style="padding:14px;">취소</button>
    </div>
  </div>
</div>

<div id="adminReviewModal" class="review-modal">
  <div class="review-inner">
    <h3>🧐 제보 검토</h3>
    <div id="adminReviewBody"></div>
    <div class="btn-row" style="margin-top:14px;">
      <button id="btnReviewApprove" class="btn-sm btn-green" style="flex:1;padding:11px;">✅ 승인</button>
      <button id="btnReviewReject" class="btn-sm btn-red" style="flex:1;padding:11px;">❌ 거절</button>
      <button onclick="closeAdminReviewModal()" class="btn-sm btn-gray" style="flex:1;padding:11px;">닫기</button>
    </div>
  </div>
</div>

<script>
const firebaseConfig = {
  apiKey: "AIzaSyDGruAOy6V_bxUculCXGzATj5SQCxeA0dc",
  authDomain: "meinryoug.firebaseapp.com",
  databaseURL: "https://meinryoug-default-rtdb.firebaseio.com",
  projectId: "meinryoug",
  storageBucket: "meinryoug.firebasestorage.app",
  messagingSenderId: "387769631633",
  appId: "1:387769631633:web:dbde18d46dc03c22185030"
};
if (!firebase.apps.length) firebase.initializeApp(firebaseConfig);
const db = firebase.database();
const ADMIN_PW = "0204";

let myNick="", currentDefense="", currentAttack="", currentRecDef="";
let isAdminAuthenticated=false, allLogsCache={}, defenseDataCache={};
let pveCurrentCategory="siege", pveCurrentId="", pveCurrentType="", pveCurrentDetail="";

function toast(msg) {
  const t=document.getElementById("toast");
  t.textContent=msg; t.classList.add("show");
  setTimeout(()=>t.classList.remove("show"),2200);
}

window.onload = () => {
  const nick=localStorage.getItem("nickname"), key=localStorage.getItem("accessKey");
  if(nick&&key){
    if(nick==="관리자"&&key==="ADMIN"){ isAdminAuthenticated=true; myNick="관리자"; enterApp(); }
    else { checkLogin(nick,key,true); }
  }
  document.getElementById("codeInput").addEventListener("keydown",e=>{if(e.key==="Enter")tryLogin();});
  document.getElementById("nickInput").addEventListener("keydown",e=>{if(e.key==="Enter")tryLogin();});
};

function isPC() { return window.innerWidth >= 900; }

function tryLogin() {
  const nick=document.getElementById("nickInput").value.trim(), key=document.getElementById("codeInput").value.trim();
  if(!nick||!key) return toast("닉네임과 코드를 입력해주세요");
  checkLogin(nick,key,false);
}
function checkLogin(nick,key,isAuto) {
  if(nick==="관리자"&&key==="ADMIN"){ isAdminAuthenticated=true; myNick=nick; enterApp(); return; }
  db.ref(`allowedUsers/${nick}`).get().then(snap=>{
    if(snap.exists()&&String(snap.val().code)===key){
      localStorage.setItem("nickname",nick); localStorage.setItem("accessKey",key); myNick=nick; enterApp();
    } else if(!isAuto) toast("닉네임 또는 코드가 올바르지 않습니다");
  });
}
function adminLogin() {
  const pw=prompt("관리자 비밀번호");
  if(pw===ADMIN_PW){
    localStorage.setItem("nickname","관리자"); localStorage.setItem("accessKey","ADMIN");
    myNick="관리자"; isAdminAuthenticated=true; enterApp();
  } else if(pw!==null) toast("비밀번호가 틀렸습니다");
}
function checkPW() {
  if(isAdminAuthenticated) return true;
  const pw=prompt("관리자 비밀번호");
  if(pw===ADMIN_PW){ isAdminAuthenticated=true; return true; }
  return false;
}

function enterApp() {
  document.getElementById("loginScreen").style.display="none";
  if(isPC()){
    document.getElementById("tabBar").classList.add("hidden");
    document.getElementById("mobileLogout").style.display="none";
  } else {
    document.getElementById("tabBar").classList.remove("hidden");
  }
  document.getElementById("homeNick").textContent=myNick;
  const sidebarNick=document.getElementById("sidebarNick");
  if(sidebarNick) sidebarNick.textContent=myNick;
  if(isAdminAuthenticated) showAdminNav();
  switchTab("home");
  renderRanking();
  loadDefenseTeamsListener();
}

function showAdminNav() {
  const adminNav=document.getElementById("adminNavSection");
  if(adminNav) adminNav.style.display="block";
  const sbAdminBtn=document.getElementById("sbAdminBtn");
  if(sbAdminBtn) sbAdminBtn.style.display="none";
}
function tryAdminSwitch() {
  if(isAdminAuthenticated){ showAdminNav(); toast("이미 관리자입니다"); return; }
  const pw=prompt("관리자 비밀번호");
  if(pw===ADMIN_PW){ isAdminAuthenticated=true; showAdminNav(); toast("🔐 관리자 모드 활성화!"); }
  else if(pw!==null) toast("비밀번호가 틀렸습니다");
}
function doLogout() { if(!confirm("로그아웃?")) return; localStorage.clear(); location.reload(); }

function switchTab(tab) {
  const allTabs=["home","attack","defense","pve","adminMembers","adminReports","adminScores"];
  allTabs.forEach(t=>{ const el=document.getElementById(t+"Screen"); if(el) el.classList.remove("active"); });
  const screen=document.getElementById(tab+"Screen");
  if(screen) screen.classList.add("active");
  document.querySelectorAll(".tab-item").forEach((el,i)=>{ el.classList.toggle("active",["home","attack","defense","pve"][i]===tab); });
  document.querySelectorAll(".sb-item").forEach(el=>el.classList.remove("active"));
  const tabToIdx={"home":0,"attack":1,"defense":2,"pve":3,"adminMembers":4,"adminReports":5,"adminScores":6};
  const allSbItems=document.querySelectorAll(".sb-item");
  if(tab in tabToIdx && allSbItems[tabToIdx[tab]]) allSbItems[tabToIdx[tab]].classList.add("active");
  if(tab==="defense") loadRecDefenseList();
  if(tab==="pve") renderPveList(pveCurrentCategory||"siege");
  if(tab==="attack") renderRanking();
  if(tab==="adminMembers") loadAdminMembers();
  if(tab==="adminReports") loadAdminReports();
  if(tab==="adminScores") loadAdminScores();
}

function loadDefenseTeamsListener() {
  db.ref("defenseTeams").on("value",snap=>{
    defenseDataCache=snap.val()||{};
    const list=document.getElementById("defRealList"); list.innerHTML="";
    Object.entries(defenseDataCache).forEach(([k,v])=>{
      const tW=Object.values(v.attackTeams||{}).reduce((a,b)=>a+(b.win||0),0);
      const tL=Object.values(v.attackTeams||{}).reduce((a,b)=>a+(b.lose||0),0);
      const rate=(tW+tL)?Math.round(tW/(tW+tL)*100):0;
      const div=document.createElement("div"); div.className="dropdown-item";
      div.innerHTML=`<span class="d-name">${v.name}</span><span class="d-stat">${rate}% · ${tW}승${tL}패</span>`;
      div.onclick=()=>{ document.getElementById("defCurrentText").textContent=v.name; closeDefDropdown(); loadAttackTeams(k); };
      list.appendChild(div);
    });
  });
}
function openDefDropdown() {
  document.getElementById("defDropdownSheet").classList.add("open");
  document.getElementById("defSearchInput").value=""; filterDefense();
  setTimeout(()=>document.getElementById("defSearchInput").focus(),100);
}
function closeDefDropdown(e) {
  if(!e||e.target===document.getElementById("defDropdownSheet")) document.getElementById("defDropdownSheet").classList.remove("open");
}
function filterDefense() {
  const f=document.getElementById("defSearchInput").value.toLowerCase();
  for(let item of document.getElementById("defRealList").children) item.style.display=item.textContent.toLowerCase().includes(f)?"":"none";
}

function loadAttackTeams(dk) {
  currentDefense=dk; currentAttack="";
  document.getElementById("attackCard").style.display="none";
  document.getElementById("atkSuggestBtn").style.display="block";
  ["atkName","ringRec","atkPet","atkFormation","armorRec","skillOrder"].forEach(id=>document.getElementById(id).value="");
  document.getElementById("atkType").value="";
  const list=document.getElementById("attackList"); list.innerHTML="";
  db.ref(`defenseTeams/${dk}/attackTeams`).on("value",snap=>{
    list.innerHTML="";
    const d=snap.val();
    if(!d){ list.innerHTML='<div style="grid-column:span 2;text-align:center;padding:24px;color:var(--text3);font-size:13px;">등록된 공격덱 없음</div>'; return; }
    Object.entries(d).forEach(([ak,av])=>{
      const t=av.win+av.lose, r=t?Math.round(av.win/t*100):0;
      const btn=document.createElement("div"); btn.className="atk-btn";
      btn.innerHTML=`<div class="a-name">${r>=70?"🔥 ":""}${av.name}</div><div class="a-stat">${r}% · ${av.win}승${av.lose}패</div>`;
      btn.onclick=()=>{ document.querySelectorAll(".atk-btn").forEach(x=>x.classList.remove("active")); btn.classList.add("active"); selectAttack(dk,ak); };
      list.appendChild(btn);
    });
  });
}
function selectAttack(dk,ak) {
  currentAttack=ak;
  db.ref(`defenseTeams/${dk}/attackTeams/${ak}`).on("value",snap=>{
    const d=snap.val(); if(!d) return;
    document.getElementById("attackCard").style.display="block";
    document.getElementById("cardName").textContent=d.name;
    document.getElementById("cardMaker").textContent=d.maker?`By. ${d.maker}`:"";
    document.getElementById("cardWin").textContent=d.win;
    document.getElementById("cardLose").textContent=d.lose;
    const total=d.win+d.lose, r=total?Math.round(d.win/total*100):0;
    document.getElementById("cardRate").textContent=r;
    document.getElementById("cardFire").textContent=r>=70?"🔥":"";
    document.getElementById("cardType").textContent=d.type||"-";
    document.getElementById("cardRing").textContent=d.ring||"-";
    document.getElementById("cardPet").textContent=d.pet||"-";
    document.getElementById("cardFormation").textContent=d.formation||"-";
    document.getElementById("cardArmor").textContent=d.armor||"-";
    document.getElementById("cardSkill").textContent=d.skill||"-";
    loadRecentRecord(dk,ak);
    document.getElementById("atkName").value=d.name;
    document.getElementById("atkType").value=d.type||"";
    document.getElementById("ringRec").value=d.ring||"";
    document.getElementById("atkPet").value=d.pet||"";
    document.getElementById("atkFormation").value=d.formation||"";
    document.getElementById("armorRec").value=d.armor||"";
    document.getElementById("skillOrder").value=d.skill||"";
    document.getElementById("attackCard").scrollIntoView({behavior:"smooth",block:"nearest"});
  });
}
function loadRecentRecord(dk,ak) {
  db.ref("logs").get().then(snap=>{
    const div=document.getElementById("recentRecord"); div.innerHTML="";
    if(!snap.exists()){ div.innerHTML='<span style="color:var(--text3);font-size:13px">기록 없음</span>'; return; }
    const logs=Object.values(snap.val()).filter(v=>v.defense===dk&&v.attack===ak).sort((a,b)=>b.time-a.time).slice(0,5);
    if(!logs.length){ div.innerHTML='<span style="color:var(--text3);font-size:13px">기록 없음</span>'; return; }
    logs.forEach(v=>{ const dot=document.createElement("div"); dot.className=`rec-dot ${v.result==="win"?"win":"lose"}`; dot.textContent=v.result==="win"?"W":"L"; div.appendChild(dot); });
  });
}
function writeLog(res) {
  if(!currentDefense||!currentAttack) return;
  db.ref(`defenseTeams/${currentDefense}/attackTeams/${currentAttack}`).get().then(snap=>{
    const atk=snap.val();
    db.ref("logs").push({nick:myNick,result:res,defense:currentDefense,attack:currentAttack,attackName:atk.name,attackType:atk.type,date:new Date().toISOString().slice(0,10),time:Date.now()});
  });
}
function addWin() { if(!confirm("승리를 기록할까요?")) return; const w=+document.getElementById("cardWin").textContent; db.ref(`defenseTeams/${currentDefense}/attackTeams/${currentAttack}`).update({win:w+1}); writeLog("win"); toast("🏆 승리!"); }
function addLose() { if(!confirm("패배를 기록할까요?")) return; const l=+document.getElementById("cardLose").textContent; db.ref(`defenseTeams/${currentDefense}/attackTeams/${currentAttack}`).update({lose:l+1}); writeLog("lose"); toast("💀 패배"); }
function resetRecord() { if(checkPW()){ db.ref(`defenseTeams/${currentDefense}/attackTeams/${currentAttack}`).update({win:0,lose:0}); toast("초기화됨"); } }
function addDefense() { if(checkPW()){ db.ref("defenseTeams").push({name:document.getElementById("newDefName").value,attackTeams:{}}); toast("방어팀 추가됨"); } }
function delDefense() { if(checkPW()&&currentDefense){ db.ref("defenseTeams/"+currentDefense).remove(); toast("삭제됨"); } }
function addAttack() { if(!checkPW()) return; db.ref(`defenseTeams/${currentDefense}/attackTeams`).push({name:document.getElementById("atkName").value,type:document.getElementById("atkType").value,ring:document.getElementById("ringRec").value,pet:document.getElementById("atkPet").value,formation:document.getElementById("atkFormation").value,armor:document.getElementById("armorRec").value,skill:document.getElementById("skillOrder").value,win:0,lose:0}); toast("추가됨"); }
function editAttack() { if(!checkPW()||!currentAttack) return; db.ref(`defenseTeams/${currentDefense}/attackTeams/${currentAttack}`).update({name:document.getElementById("atkName").value,type:document.getElementById("atkType").value,ring:document.getElementById("ringRec").value,pet:document.getElementById("atkPet").value,formation:document.getElementById("atkFormation").value,armor:document.getElementById("armorRec").value,skill:document.getElementById("skillOrder").value}); toast("수정됨"); }
function delAttack() { if(checkPW()&&currentAttack){ db.ref(`defenseTeams/${currentDefense}/attackTeams/${currentAttack}`).remove(); toast("삭제됨"); } }

function toggleAttackAdmin() {
  const panel=document.getElementById("attackAdminPanel"), btn=document.getElementById("atkAdminBtn");
  const open=panel.style.display==="block";
  if(!open){ if(!checkPW()) return; panel.style.display="block"; btn.textContent="닫기"; }
  else { panel.style.display="none"; btn.textContent="관리자"; }
  renderRanking();
}
function toggleDefenseAdmin() {
  const panel=document.getElementById("defenseAdminPanel"), btn=document.getElementById("defAdminBtn");
  const open=panel.style.display==="block";
  if(!open){ if(!checkPW()) return; panel.style.display="block"; btn.textContent="닫기"; }
  else { panel.style.display="none"; btn.textContent="관리자"; }
}

function loadRecDefenseList() {
  db.ref("recommendedDefenses").on("value",snap=>{
    const list=document.getElementById("recDefList"); list.innerHTML="";
    document.getElementById("recDefCard").style.display="none";
    const data=snap.val();
    if(!data){ list.innerHTML='<div style="grid-column:span 2;text-align:center;padding:24px;color:var(--text3);font-size:13px;">추천 방어팀 없음</div>'; return; }
    Object.entries(data).forEach(([key,val])=>{ const div=document.createElement("div"); div.className="def-btn"; div.textContent=val.name; div.onclick=()=>{ document.querySelectorAll(".def-btn").forEach(x=>x.classList.remove("active")); div.classList.add("active"); showRecDefDetail(key,val); }; list.appendChild(div); });
  });
}
function showRecDefDetail(key,val){ currentRecDef=key; document.getElementById("recDefCard").style.display="block"; document.getElementById("rdName").textContent=val.name; document.getElementById("rdMaker").textContent=val.maker?`By. ${val.maker}`:""; document.getElementById("rdHeroes").textContent=val.heroes||"-"; document.getElementById("rdFormation").textContent=val.formation||"-"; document.getElementById("rdPet").textContent=val.pet||"-"; document.getElementById("rdSkill").textContent=val.skill||"-"; document.getElementById("rdDesc").textContent=val.desc||"-"; document.getElementById("rdInputName").value=val.name; document.getElementById("rdInputHeroes").value=val.heroes||""; document.getElementById("rdInputFormation").value=val.formation||""; document.getElementById("rdInputPet").value=val.pet||""; document.getElementById("rdInputSkill").value=val.skill||""; document.getElementById("rdInputDesc").value=val.desc||""; document.getElementById("recDefCard").scrollIntoView({behavior:"smooth",block:"nearest"}); }
function addRecDefense(){ if(checkPW()){ db.ref("recommendedDefenses").push({name:document.getElementById("rdInputName").value,heroes:document.getElementById("rdInputHeroes").value,formation:document.getElementById("rdInputFormation").value,pet:document.getElementById("rdInputPet").value,skill:document.getElementById("rdInputSkill").value,desc:document.getElementById("rdInputDesc").value,maker:"관리자"}); toast("추가됨"); } }
function editRecDefense(){ if(!checkPW()||!currentRecDef) return; db.ref(`recommendedDefenses/${currentRecDef}`).update({name:document.getElementById("rdInputName").value,heroes:document.getElementById("rdInputHeroes").value,formation:document.getElementById("rdInputFormation").value,pet:document.getElementById("rdInputPet").value,skill:document.getElementById("rdInputSkill").value,desc:document.getElementById("rdInputDesc").value}); toast("수정됨"); }
function delRecDefense(){ if(checkPW()&&currentRecDef&&confirm("삭제?")){ db.ref(`recommendedDefenses/${currentRecDef}`).remove(); toast("삭제됨"); } }

const PVE_DATA_KEYS={
  siege:[{id:"mon",name:"월요일"},{id:"tue",name:"화요일"},{id:"wed",name:"수요일"},{id:"thu",name:"목요일"},{id:"fri",name:"금요일"},{id:"sat",name:"토요일"},{id:"sun",name:"일요일"}],
  advent:[{id:"destruct1",name:"🔥 파괴신 1라",type:"turn_build",fire:true},{id:"destruct2",name:"🔥 파괴신 2라",type:"turn_build",fire:true},{id:"teo",name:"태오"},{id:"kyle",name:"카일"},{id:"yeonhee",name:"연희"},{id:"karma",name:"카르마"}]
};
function renderPveList(cat){
  pveCurrentCategory=cat;
  pveCurrentDetail="";
  document.getElementById("pveDetailCard").style.display="none";
  document.getElementById("tabSiege").className=cat==="siege"?"pve-tab-btn active":"pve-tab-btn";
  document.getElementById("tabAdvent").className=cat==="advent"?"pve-tab-btn active":"pve-tab-btn";
  const list=document.getElementById("pveList"); list.innerHTML="";
  PVE_DATA_KEYS[cat].forEach(item=>{
    const div=document.createElement("div");
    div.className=item.fire?"pve-btn fire":"pve-btn";
    div.textContent=item.name;
    div.onclick=()=>{
      document.querySelectorAll(".pve-btn").forEach(b=>{ if(!b.classList.contains("fire")) b.classList.remove("active"); });
      if(!item.fire) div.classList.add("active");
      loadPveData(cat,item.id,item.name,item.type||"build");
    };
    list.appendChild(div);
  });
}
function loadPveData(cat,id,title,type){
  pveCurrentId=id;
  pveCurrentType=type;
  pveCurrentDetail="";
  document.getElementById("pveDetailCard").style.display="block";
  document.getElementById("pveCardTitle").textContent=title;
  document.getElementById("pveTurnArea").style.display=type==="turn_build"?"block":"none";
  document.getElementById("pveBuildArea").style.display="block";
  if(type==="turn_build") document.getElementById("pveTurnSelect").value="8";
  document.getElementById("pveBuildSelect").value="build1";
  fetchPveRealData();
}
function changePveTurn(){ pveCurrentDetail=""; fetchPveRealData(); }
function changePveBuild(){ pveCurrentDetail=""; fetchPveRealData(); }

function getPveBasePath(){
  return `pve/${pveCurrentCategory}/${pveCurrentId}`;
}
function getPveBuildPath(){
  const build=document.getElementById("pveBuildSelect").value;
  if(pveCurrentType==="turn_build") return `${getPveBasePath()}/${document.getElementById("pveTurnSelect").value}/${build}`;
  return `${getPveBasePath()}/${build}`;
}
function getPveCurrentDataPath(){
  const buildPath=getPveBuildPath();
  return pveCurrentDetail ? `${buildPath}/details/${pveCurrentDetail}` : buildPath;
}

function fetchPveRealData(){
  ["viewPveDeck","viewPveSkill","viewPveEquip"].forEach(id=>document.getElementById(id).textContent="로딩중...");
  const buildPath=getPveBuildPath();

  let namePath=getPveBasePath() + (pveCurrentType==="turn_build" ? `/${document.getElementById("pveTurnSelect").value}` : "");
  db.ref(namePath).once("value").then(snap=>{
    const data=snap.val()||{};
    const sel=document.getElementById("pveBuildSelect");
    const defaultNames=["빌드 1","빌드 2","빌드 3","빌드 4"];
    ["build1","build2","build3","build4"].forEach((bk,i)=>{
      const opt=sel.querySelector(`option[value="${bk}"]`);
      if(opt) opt.textContent=data[bk]?.buildName||defaultNames[i];
    });
  });

  db.ref(buildPath).once("value").then(snap=>{
    const buildData=snap.val()||{};
    const details=buildData.details||{};
    if(pveCurrentDetail && !details[pveCurrentDetail]) pveCurrentDetail="";
    const currentData=(pveCurrentDetail && details[pveCurrentDetail]) ? details[pveCurrentDetail] : buildData;

    document.getElementById("viewPveDeck").textContent=currentData?.deck || "(등록된 공략 없음)";
    document.getElementById("viewPveSkill").textContent=currentData?.skill || "-";
    document.getElementById("viewPveEquip").textContent=currentData?.equip || "-";

    renderPveDetailTabs(details);
    if(document.getElementById("pveEditMode").style.display==="block") fillPveEditForm(buildData, details);
  });
}

function renderPveDetailTabs(details){
  const area=document.getElementById("pveDetailArea");
  const list=document.getElementById("pveDetailList");
  list.innerHTML="";

  const baseBtn=document.createElement("button");
  baseBtn.className=`pve-detail-chip ${!pveCurrentDetail ? "active" : ""}`;
  baseBtn.textContent="기본";
  baseBtn.onclick=()=>{ pveCurrentDetail=""; fetchPveRealData(); };
  list.appendChild(baseBtn);

  const entries=Object.entries(details||{});
  entries.forEach(([key,val])=>{
    const btn=document.createElement("button");
    btn.className=`pve-detail-chip ${pveCurrentDetail===key ? "active" : ""}`;
    btn.textContent=val.name||"세부사항";
    btn.onclick=()=>{ pveCurrentDetail=key; fetchPveRealData(); };
    list.appendChild(btn);
  });

  area.style.display="block";
}

function fillPveEditForm(buildData={}, details={}){
  const currentData=(pveCurrentDetail && details[pveCurrentDetail]) ? details[pveCurrentDetail] : buildData;
  let deck=currentData?.deck || "";
  if(deck==="(등록된 공략 없음)") deck="";
  document.getElementById("editPveDeck").value=deck;
  document.getElementById("editPveSkill").value=currentData?.skill && currentData.skill!=="-" ? currentData.skill : "";
  document.getElementById("editPveEquip").value=currentData?.equip && currentData.equip!=="-" ? currentData.equip : "";

  const sel=document.getElementById("pveBuildSelect");
  const curOpt=sel.querySelector(`option[value="${sel.value}"]`);
  const defaultNames={"build1":"빌드 1","build2":"빌드 2","build3":"빌드 3","build4":"빌드 4"};
  const curText=curOpt?.textContent||defaultNames[sel.value]||"";
  document.getElementById("editBuildName").value=curText.startsWith("빌드 ")?"":curText;
  document.getElementById("editDetailName").value=pveCurrentDetail ? (details[pveCurrentDetail]?.name||"") : "";
  renderPveDetailAdminList(details);
}

function renderPveDetailAdminList(details={}){
  const list=document.getElementById("pveDetailAdminList");
  list.innerHTML="";

  const baseRow=document.createElement("div");
  baseRow.className=`pve-detail-row ${!pveCurrentDetail ? "active" : ""}`;
  baseRow.innerHTML=`<div class="pve-detail-row-name">기본 빌드 본문</div><button class="btn-sm btn-gray" style="padding:6px 10px;" onclick="clearPveDetailSelection()">선택</button>`;
  list.appendChild(baseRow);

  Object.entries(details).forEach(([key,val])=>{
    const row=document.createElement("div");
    row.className=`pve-detail-row ${pveCurrentDetail===key ? "active" : ""}`;
    row.innerHTML=`<div class="pve-detail-row-name">${val.name||"세부사항"}</div><div class="btn-row" style="gap:6px;"><button class="btn-sm btn-gray" style="padding:6px 10px;" onclick="selectAdminPveDetail('${key}')">선택</button><button class="btn-sm btn-red" style="padding:6px 10px;" onclick="deletePveDetailByKey('${key}')">삭제</button></div>`;
    list.appendChild(row);
  });
}

function enablePveEdit(){
  if(!checkPW()) return;
  document.getElementById("pveViewMode").style.display="none";
  document.getElementById("pveEditMode").style.display="block";
  db.ref(getPveBuildPath()).once("value").then(snap=>{
    const buildData=snap.val()||{};
    fillPveEditForm(buildData, buildData.details||{});
  });
}
function cancelPveEdit(){
  document.getElementById("pveViewMode").style.display="block";
  document.getElementById("pveEditMode").style.display="none";
}
function savePveData(){
  const deck=document.getElementById("editPveDeck").value;
  const skill=document.getElementById("editPveSkill").value;
  const equip=document.getElementById("editPveEquip").value;
  const buildNameInput=document.getElementById("editBuildName").value.trim();
  const detailNameInput=document.getElementById("editDetailName").value.trim();
  const build=document.getElementById("pveBuildSelect").value;
  const defaultNames={"build1":"빌드 1","build2":"빌드 2","build3":"빌드 3","build4":"빌드 4"};
  const buildName=buildNameInput||defaultNames[build];

  const updates=[];
  updates.push(db.ref(getPveBuildPath()).update({buildName,updatedAt:Date.now()}));

  const payload={deck,skill,equip,updatedAt:Date.now()};
  if(pveCurrentDetail && detailNameInput) payload.name=detailNameInput;
  updates.push(db.ref(getPveCurrentDataPath()).update(payload));

  Promise.all(updates).then(()=>{
    toast("저장됨 ✅");
    document.getElementById("viewPveDeck").textContent=deck||"(등록된 공략 없음)";
    document.getElementById("viewPveSkill").textContent=skill||"-";
    document.getElementById("viewPveEquip").textContent=equip||"-";
    const opt=document.getElementById("pveBuildSelect").querySelector(`option[value="${build}"]`);
    if(opt) opt.textContent=buildName;
    fetchPveRealData();
    cancelPveEdit();
  });
}
function copyPveData(){ const data={deck:document.getElementById("editPveDeck").value,skill:document.getElementById("editPveSkill").value,equip:document.getElementById("editPveEquip").value}; navigator.clipboard.writeText(btoa(encodeURIComponent(JSON.stringify(data)))).then(()=>toast("복사됨 📋")); }
function pastePveData(){ const c=prompt("공략 코드:"); if(!c) return; try{ const d=JSON.parse(decodeURIComponent(atob(c))); document.getElementById("editPveDeck").value=d.deck||""; document.getElementById("editPveSkill").value=d.skill||""; document.getElementById("editPveEquip").value=d.equip||""; toast("불러오기 완료"); }catch{ toast("잘못된 코드"); } }

function addPveDetail(){
  if(!checkPW()) return;
  const name=document.getElementById("editDetailName").value.trim();
  if(!name) return toast("세부사항 이름을 입력하세요");
  const ref=db.ref(`${getPveBuildPath()}/details`).push();
  ref.set({name,deck:"",skill:"",equip:"",createdAt:Date.now(),updatedAt:Date.now()}).then(()=>{
    pveCurrentDetail=ref.key;
    toast("세부사항 등록 완료");
    fetchPveRealData();
  });
}
function clearPveDetailSelection(){
  pveCurrentDetail="";
  fetchPveRealData();
}
function selectAdminPveDetail(key){
  pveCurrentDetail=key;
  fetchPveRealData();
}
function deleteCurrentPveDetail(){
  if(!pveCurrentDetail) return toast("삭제할 세부사항을 먼저 선택하세요");
  if(!confirm("현재 세부사항을 삭제할까요?")) return;
  deletePveDetailByKey(pveCurrentDetail);
}
function deletePveDetailByKey(key){
  if(!key) return;
  db.ref(`${getPveBuildPath()}/details/${key}`).remove().then(()=>{
    if(pveCurrentDetail===key) pveCurrentDetail="";
    toast("세부사항 삭제됨");
    fetchPveRealData();
  });
}

function openModal(type){ document.getElementById("modalOverlay").classList.add("open"); const body=document.getElementById("modalBody"); if(type==="attack"){ if(!currentDefense){ toast("방어팀을 먼저 선택하세요"); closeModal(); return; } document.getElementById("modalTitle").textContent="⚔️ 공격덱 제보"; body.innerHTML=`<input class="form-input" id="mName" placeholder="공격팀 이름 (필수)"><select class="form-select" id="mType"><option value="속공 따야 함">⚡ 속공 따야 함</option><option value="내줘도 됨">🛡️ 내줘도 됨</option></select><input class="form-input" id="mRing" placeholder="반지"><input class="form-input" id="mPet" placeholder="펫"><input class="form-input" id="mFormation" placeholder="진형"><textarea class="form-textarea" id="mArmor" rows="2" placeholder="장비/특이사항"></textarea><textarea class="form-textarea" id="mSkill" rows="2" placeholder="스킬순서"></textarea>`; document.getElementById("modalSubmitBtn").onclick=submitAttackSug; }else{ document.getElementById("modalTitle").textContent="🛡️ 방어덱 제보"; body.innerHTML=`<input class="form-input" id="mDefName" placeholder="방어팀 이름 (필수)"><input class="form-input" id="mHeroes" placeholder="반지 추천"><input class="form-input" id="mForm" placeholder="진형"><input class="form-input" id="mPet" placeholder="펫"><textarea class="form-textarea" id="mSkillDef" rows="2" placeholder="스킬순서"></textarea><textarea class="form-textarea" id="mDesc" rows="3" placeholder="설명 및 팁"></textarea>`; document.getElementById("modalSubmitBtn").onclick=submitDefenseSug; } }
function closeModal(e){ if(!e||e.target===document.getElementById("modalOverlay")) document.getElementById("modalOverlay").classList.remove("open"); }
function submitAttackSug(){ const name=document.getElementById("mName").value; if(!name) return toast("이름을 입력하세요"); db.ref(`suggestions/attack/${currentDefense}`).push({name,type:document.getElementById("mType").value,ring:document.getElementById("mRing").value,pet:document.getElementById("mPet").value,formation:document.getElementById("mFormation").value,armor:document.getElementById("mArmor").value,skill:document.getElementById("mSkill").value,suggester:myNick,timestamp:Date.now()}); toast("제보 완료! 🙏"); closeModal(); }
function submitDefenseSug(){ const name=document.getElementById("mDefName").value; if(!name) return toast("이름을 입력하세요"); db.ref("suggestions/defense").push({name,heroes:document.getElementById("mHeroes").value,formation:document.getElementById("mForm").value,pet:document.getElementById("mPet").value,skill:document.getElementById("mSkillDef").value,desc:document.getElementById("mDesc").value,suggester:myNick,timestamp:Date.now()}); toast("제보 완료! 🙏"); closeModal(); }

function renderRanking(){
  db.ref("logs").on("value",snap=>{
    allLogsCache=snap.val()||{};
    const list=document.getElementById("rankingList"); list.innerHTML="";
    if(!Object.keys(allLogsCache).length){ list.innerHTML='<div class="empty-state">기록 없음</div>'; return; }
    const stats={};
    Object.values(allLogsCache).forEach(v=>{ if(!stats[v.nick]) stats[v.nick]={logs:[]}; stats[v.nick].logs.push(v); });
    const rankData=Object.entries(stats).map(([n,d])=>{ d.logs.sort((a,b)=>b.time-a.time); const w=d.logs.filter(l=>l.result==="win").length,l=d.logs.filter(l=>l.result==="lose").length; const recent=d.logs.slice(0,30),rw=recent.filter(l=>l.result==="win").length,rl=recent.filter(l=>l.result==="lose").length; return{nick:n,w,l,rw,rl}; }).sort((a,b)=>b.w-a.w);
    const myD=rankData.find(x=>x.nick===myNick);
    if(myD){ const tot=myD.w+myD.l; document.getElementById("homeStatValue").innerHTML=`<span>${myD.w}</span>승 ${myD.l}패`; document.getElementById("homeStatRank").textContent=`전체 ${rankData.indexOf(myD)+1}위 · 승률 ${tot?Math.round(myD.w/tot*100):0}%`; }
    const adminOpen=document.getElementById("attackAdminPanel")?.style.display==="block";
    let hide=0;
    rankData.forEach((d,i)=>{ if(!adminOpen&&i>=10){ hide++; return; } const tot=d.w+d.l,r=tot?Math.round(d.w/tot*100):0,rTot=d.rw+d.rl,rr=rTot?Math.round(d.rw/rTot*100):0; const row=document.createElement("div"); row.className="rank-row"; const badges=["🥇","🥈","🥉"]; const badge=i<3?badges[i]:`${i+1}`; const isMe=d.nick===myNick; row.innerHTML=`<div class="rank-num" ${isMe?'style="color:var(--accent)"':''}>${badge}</div><div class="rank-name" ${isMe?'style="color:var(--accent)"':''}>${d.nick}${isMe?" ◀":""}</div><div class="rank-stat"><div class="rs-main">${d.w}승 ${d.l}패 <span style="color:var(--accent)">${r}%</span></div><div class="rs-sub">최근 ${d.rw}승${d.rl}패 ${rr}%</div></div>`; list.appendChild(row); });
    document.getElementById("moreRankMsg").style.display=hide>0?"block":"none";
  });
}

function issueKey2(){
  const n=document.getElementById("newUserNick2").value.trim(); if(!n) return;
  const c=Math.floor(100000+Math.random()*900000);
  db.ref(`allowedUsers/${n}`).set({code:c.toString(),createdAt:Date.now()}).then(()=>{ document.getElementById("newUserNick2").value=""; toast(`✅ ${n} → 코드: ${c}`); loadAdminMembers(); });
}
function filterKeys2(){
  const f=document.getElementById("keySearchInput2").value.toLowerCase();
  for(let row of document.getElementById("userKeyList2").children){ const name=row.querySelector(".member-name")?.textContent.toLowerCase()||""; row.style.display=name.includes(f)?"":"none"; }
}
function loadAdminMembers(){
  db.ref("allowedUsers").get().then(snap=>{
    const div=document.getElementById("userKeyList2"); div.innerHTML="";
    const d=snap.val();
    if(!d){ div.innerHTML='<div class="empty-state">등록된 길드원 없음</div>'; return; }
    Object.entries(d).sort((a,b)=>a[0].localeCompare(b[0])).forEach(([n,v])=>{
      const r=document.createElement("div"); r.className="member-row";
      r.innerHTML=`<div><div class="member-name">${n}</div><div class="member-code">코드: ${v.code}</div></div><button onclick="deleteUser('${n}')" class="btn-sm btn-red" style="padding:7px 14px;flex-shrink:0;">삭제</button>`;
      div.appendChild(r);
    });
    filterKeys2();
  });
}
function deleteUser(n){ if(confirm(`${n} 삭제?`)){ db.ref(`allowedUsers/${n}`).remove().then(()=>{ toast("삭제됨"); loadAdminMembers(); }); } }

function loadAdminReports(){
  db.ref("suggestions/attack").get().then(snap=>{
    const div=document.getElementById("atkSuggestionList2"); div.innerHTML="";
    const all=snap.val();
    if(!all){ div.innerHTML='<div class="empty-state">제보 없음</div>'; return; }
    let count=0;
    Object.entries(all).forEach(([dk,sub])=>{
      const dName=defenseDataCache[dk]?.name||"(삭제된 방어팀)";
      Object.entries(sub).forEach(([sk,v])=>{
        count++;
        const d=document.createElement("div"); d.className="report-row";
        d.innerHTML=`<div><div class="report-name">[${dName}] ${v.name}</div><div class="report-sub">제보자: ${v.suggester}</div></div><button class="btn-sm btn-blue" style="padding:7px 14px;flex-shrink:0;" onclick="openAdminReview('attack','${dk}','${sk}')">검토</button>`;
        div.appendChild(d);
      });
    });
    if(!count) div.innerHTML='<div class="empty-state">제보 없음</div>';
  });
  db.ref("suggestions/defense").get().then(snap=>{
    const div=document.getElementById("defSuggestionList2"); div.innerHTML="";
    const all=snap.val();
    if(!all){ div.innerHTML='<div class="empty-state">제보 없음</div>'; return; }
    Object.entries(all).forEach(([k,v])=>{
      const d=document.createElement("div"); d.className="report-row";
      d.innerHTML=`<div><div class="report-name">${v.name}</div><div class="report-sub">제보자: ${v.suggester}</div></div><button class="btn-sm btn-blue" style="padding:7px 14px;flex-shrink:0;" onclick="openAdminReview('defense','${k}','')">검토</button>`;
      div.appendChild(d);
    });
  });
}

function loadAdminScores(){
  const listDiv=document.getElementById("adminUserList2"); listDiv.innerHTML="";
  const stat={};
  Object.values(allLogsCache).forEach(v=>{ if(!stat[v.nick]) stat[v.nick]={w:0,l:0}; if(v.result==="win") stat[v.nick].w++; else stat[v.nick].l++; });
  db.ref("allowedUsers").get().then(snap=>{
    const users=snap.val()||{};
    Object.keys(users).forEach(u=>{ if(!stat[u]) stat[u]={w:0,l:0}; });
    const sorted=Object.keys(stat).sort();
    if(!sorted.length){ listDiv.innerHTML='<div class="empty-state">기록 없음</div>'; return; }
    sorted.forEach(nick=>{
      const val=stat[nick];
      const div=document.createElement("div"); div.className="score-row";
      div.innerHTML=`<span class="score-row-name">${nick}</span><div class="score-controls"><span class="score-val win">${val.w}승</span><button class="btn-xs btn-blue" onclick="adjustScore('${nick}','win',1)">+</button><button class="btn-xs btn-red" onclick="adjustScore('${nick}','win',-1)">−</button><span class="score-val lose" style="margin-left:4px">${val.l}패</span><button class="btn-xs btn-blue" onclick="adjustScore('${nick}','lose',1)">+</button><button class="btn-xs btn-red" onclick="adjustScore('${nick}','lose',-1)">−</button><button class="btn-xs btn-gray" style="width:auto;padding:0 8px;font-size:11px;margin-left:4px;" onclick="deleteUserLogs('${nick}')">삭제</button></div>`;
      listDiv.appendChild(div);
    });
  });
}

function openAdminReview(type,k1,k2){
  document.getElementById("adminReviewModal").classList.add("open");
  document.getElementById("adminReviewBody").innerHTML="로딩중...";
  const path=type==="attack"?`suggestions/attack/${k1}/${k2}`:`suggestions/defense/${k1}`;
  db.ref(path).get().then(snap=>{
    const data=snap.val(); if(!data){ document.getElementById("adminReviewBody").innerHTML="데이터 없음"; return; }
    const fields=type==="attack"?[["이름",data.name],["속공",data.type],["반지",data.ring],["펫",data.pet],["진형",data.formation||"-"],["장비",data.armor||"-"],["스킬",data.skill||"-"],["제보자",data.suggester]]:[["이름",data.name],["반지",data.heroes],["진형",data.formation||"-"],["펫",data.pet],["스킬",data.skill||"-"],["설명",data.desc||"-"],["제보자",data.suggester]];
    document.getElementById("adminReviewBody").innerHTML=fields.map(([l,v])=>`<div class="review-field"><div class="rf-label">${l}</div><div class="rf-value">${v}</div></div>`).join("");
    if(type==="attack"){ document.getElementById("btnReviewApprove").onclick=()=>{approveAtk(k1,k2);closeAdminReviewModal();}; document.getElementById("btnReviewReject").onclick=()=>{rejectAtk(k1,k2);closeAdminReviewModal();}; }
    else{ document.getElementById("btnReviewApprove").onclick=()=>{approveDef(k1);closeAdminReviewModal();}; document.getElementById("btnReviewReject").onclick=()=>{rejectDef(k1);closeAdminReviewModal();}; }
  });
}
function closeAdminReviewModal(){ document.getElementById("adminReviewModal").classList.remove("open"); }
function approveAtk(dk,sk){ db.ref(`suggestions/attack/${dk}/${sk}`).get().then(snap=>{ const d=snap.val(); if(!d) return; db.ref(`defenseTeams/${dk}/attackTeams`).push({name:d.name,type:d.type,ring:d.ring,pet:d.pet,formation:d.formation,armor:d.armor,skill:d.skill,win:0,lose:0,maker:d.suggester}); db.ref(`suggestions/attack/${dk}/${sk}`).remove(); toast("✅ 승인됨"); loadAdminReports(); }); }
function rejectAtk(dk,sk){ if(confirm("거절?")){ db.ref(`suggestions/attack/${dk}/${sk}`).remove(); toast("거절됨"); loadAdminReports(); } }
function approveDef(key){ db.ref(`suggestions/defense/${key}`).get().then(snap=>{ const d=snap.val(); if(!d) return; db.ref("recommendedDefenses").push({name:d.name,heroes:d.heroes,formation:d.formation,pet:d.pet,skill:d.skill||"",desc:d.desc,maker:d.suggester}); db.ref(`suggestions/defense/${key}`).remove(); toast("✅ 승인됨"); loadAdminReports(); }); }
function rejectDef(key){ if(confirm("거절?")){ db.ref(`suggestions/defense/${key}`).remove(); toast("거절됨"); loadAdminReports(); } }

function adjustScore(nick,type,delta){
  if(delta===1){ db.ref("logs").push({nick,result:type,defense:"admin",attack:"manual_adjust",attackName:"관리자수정",attackType:"",date:new Date().toISOString().slice(0,10),time:Date.now()}).then(()=>loadAdminScores()); }
  else{ db.ref("logs").get().then(snap=>{ if(!snap.exists()) return; const logs=Object.entries(snap.val()).map(([k,v])=>({...v,key:k})).filter(v=>v.nick===nick&&v.result===type).sort((a,b)=>b.time-a.time); if(!logs.length) return toast("기록 없음"); db.ref(`logs/${logs[0].key}`).remove().then(()=>loadAdminScores()); }); }
}
function deleteUserLogs(nick){ if(!confirm(`${nick} 기록 삭제?`)) return; db.ref("logs").get().then(snap=>{ if(!snap.exists()) return; const p=[]; Object.entries(snap.val()).forEach(([k,v])=>{ if(v.nick===nick) p.push(db.ref(`logs/${k}`).remove()); }); Promise.all(p).then(()=>{ toast("삭제됨"); loadAdminScores(); }); }); }
function resetSeason(){ if(!confirm("⚠️ 모든 승패 기록을 삭제합니다. 계속할까요?")) return; db.ref("logs").remove().then(()=>{ toast("시즌 초기화 완료!"); loadAdminScores(); }); }
</script>
</body>
</html>
