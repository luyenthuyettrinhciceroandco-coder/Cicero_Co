<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cicero&amp;Co</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root{
  --ink:#2c6e73;
  --deep:#087d8b;
  --teal:#cceee5;
  --mint:#dcf8ec;
  --yellow:#fff2bd;
  --shadow:0 10px 26px rgba(34,124,135,.12);
}
*{box-sizing:border-box}
html,body{
  width:100%;
  min-height:100%;
  margin:0;
  padding:0;
  font-family:'Nunito','Trebuchet MS',Arial,sans-serif;
  color:var(--ink);
  background:repeating-linear-gradient(90deg,#d8f5f0 0 32px,#c7ece6 32px 64px) fixed;
  overflow-x:hidden;
  scroll-behavior:smooth;
}
button,input,textarea,select{font:inherit;max-width:100%}
img,video,canvas,iframe{max-width:100%}
button{touch-action:manipulation}

/* Full-screen / Full-width layout */
.app{
  width:100%;
  max-width:100%;
  min-height:100vh;
  margin:0;
  display:grid;
  grid-template-columns:236px minmax(0,1fr);
}

/* Sidebar */
aside.cicero-sidebar{
  position:sticky;
  top:0;
  height:100vh;
  overflow-y:auto;
  background:rgba(217,255,240,.92);
  backdrop-filter:blur(8px);
  border-right:1px solid #b5e5dc;
  padding:16px 12px 24px;
  display:flex;
  flex-direction:column;
  gap:8px;
  z-index:80;
}
.mobile-menu-head{
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:8px;
  padding:4px 6px 10px;
}
.mobile-menu-toggle{
  display:none;
  align-items:center;
  justify-content:center;
  width:42px;
  height:42px;
  border:1px solid #bce8d6;
  border-radius:12px;
  background:#ffffff;
  color:var(--deep);
  font-size:22px;
  font-weight:900;
  cursor:pointer;
}
.logo{
  font-family:Georgia,serif;
  font-style:italic;
  font-weight:900;
  font-size:22px;
  color:var(--deep);
  text-decoration:underline;
  cursor:pointer;
  user-select:none;
}
.nav-group{
  background:rgba(255,255,255,.55);
  border:1px solid #d4efe9;
  border-radius:16px;
  padding:6px;
}
.nav-group-title{
  display:flex;
  align-items:center;
  justify-content:space-between;
  padding:8px 10px;
  font-size:12px;
  font-weight:900;
  color:#48898e;
  cursor:pointer;
  user-select:none;
  border-radius:11px;
}
.nav-group-title:hover{background:rgba(255,255,255,.7)}
.nav-group-title::after{content:"⌄";font-size:15px;transition:transform .18s ease}
.nav-group.is-collapsed .nav-group-title::after{transform:rotate(-90deg)}
.nav-group.is-collapsed .sidebtn{display:none}
.sidebtn{
  width:100%;
  border:0;
  border-radius:12px;
  background:transparent;
  color:var(--ink);
  font-weight:800;
  font-size:13px;
  text-align:left;
  padding:9px 11px;
  margin:2px 0;
  cursor:pointer;
  transition:background .15s,color .15s,transform .15s;
}
.sidebtn:hover,.sidebtn.active{
  background:#ffffff;
  color:var(--deep);
  box-shadow:0 4px 12px rgba(8,125,139,.08);
}

/* Main full-width workspace */
main{
  min-width:0;
  width:100%;
  padding:16px clamp(16px,2.5vw,36px) 44px;
}
.topbar{
  position:sticky;
  top:10px;
  z-index:50;
  width:100%;
  min-height:58px;
  border-radius:24px;
  background:rgba(245,255,255,.92);
  backdrop-filter:blur(8px);
  border:1px solid #ffffff;
  box-shadow:var(--shadow);
  padding:10px 18px;
  display:flex;
  align-items:center;
  justify-content:space-between;
  gap:12px;
  flex-wrap:wrap;
}
.topbar-brand{
  font-weight:900;
  font-size:15px;
  color:var(--deep);
}
.topbar-brand span{font-weight:600;color:#538c91}
.topbar-actions{
  display:flex;
  align-items:center;
  gap:8px;
  flex-wrap:wrap;
}
.nav{
  border:0;
  border-radius:999px;
  background:#e5f7f3;
  color:var(--deep);
  font-weight:800;
  font-size:13px;
  padding:8px 14px;
  cursor:pointer;
  transition:background .15s,transform .15s;
}
.nav:hover,.nav.active{
  background:#287b69;
  color:#ffffff;
}

/* Global accessibility bar */
.cicero-global-access{
  width:100%;
  display:flex;
  gap:8px;
  align-items:center;
  flex-wrap:wrap;
  margin-top:10px;
  padding:8px 14px;
  border-radius:16px;
  background:rgba(255,255,255,.78);
  border:1px solid #d5eee2;
  font-size:13px;
}
.cicero-global-access button,.cicero-camera-global button{
  border:0;
  border-radius:10px;
  padding:7px 11px;
  background:#e4f8ef;
  color:#247c69;
  font-weight:800;
  font-size:12px;
  cursor:pointer;
}
.cicero-global-access button[aria-pressed="true"]{
  background:#247c69;
  color:#ffffff;
}

/* View container full width */
#view{
  width:100%;
  max-width:100%;
  margin:14px auto 0;
}
.content-area{
  width:100%;
  max-width:100%;
  margin:0 auto;
}
.hero{
  text-align:center;
  margin:22px 0 22px;
  color:#ffffff;
  text-shadow:0 2px 8px rgba(34,112,120,.35);
  font-size:clamp(22px,2.8vw,34px);
  font-weight:900;
}

/* Companion banner */
.companion-home{
  width:100%;
  display:flex;
  align-items:center;
  gap:16px;
  background:rgba(255,246,204,.94);
  border:1px solid #ffe99e;
  border-radius:22px;
  padding:14px 20px;
  margin-bottom:20px;
  box-shadow:var(--shadow);
}
.companion-home .mascot{font-size:44px;line-height:1}

/* Skills grid - responsive full width */
.grid{
  width:100%;
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
  gap:18px;
}
.skill{
  position:relative;
  min-height:165px;
  background:#ffffff;
  border:2px solid transparent;
  border-radius:24px;
  box-shadow:var(--shadow);
  padding:18px 14px;
  display:flex;
  flex-direction:column;
  align-items:center;
  justify-content:center;
  gap:10px;
  cursor:pointer;
  color:var(--deep);
  transition:transform .18s ease,box-shadow .18s ease,border-color .18s ease;
}
.skill:hover{
  transform:translateY(-3px);
  border-color:#a6e2d4;
  box-shadow:0 14px 28px rgba(34,124,135,.18);
}
.art{
  width:88px;
  height:78px;
  border-radius:50%;
  display:flex;
  align-items:center;
  justify-content:center;
  background:#fff3c7;
  font-size:46px;
  line-height:1;
}
.skill:nth-child(2) .art,.skill:nth-child(5) .art{background:#d9f7f0}
.skill:nth-child(3) .art,.skill:nth-child(4) .art{background:#f2efff}
.skill-label{
  font-size:15px;
  font-weight:900;
  line-height:1.25;
  text-align:center;
}

.notice{
  margin:22px auto 0;
  width:100%;
  text-align:center;
  color:#27757d;
  font-size:14px;
  font-weight:800;
  background:rgba(255,255,255,.82);
  border-radius:16px;
  padding:14px;
}

/* Panels & cards */
.panel,.studio-card,.cicero-upgrade-card,.team-compare{
  width:100%;
  background:rgba(255,255,255,.92);
  border:1px solid #dff2ec;
  border-radius:24px;
  padding:22px;
  box-shadow:var(--shadow);
  color:#276f7b;
}
.panel h2,.panel h3,.studio-card h2,.studio-card h3,.cicero-upgrade-card h2,.cicero-upgrade-card h3,.team-compare h2{
  margin:0 0 10px;
  color:var(--deep);
}
.panel p,.studio-card p,.cicero-upgrade-card p{line-height:1.55}

.btn{
  border:0;
  border-radius:14px;
  padding:11px 16px;
  background:linear-gradient(135deg,#52b89b,#288b8e);
  color:#ffffff;
  font-weight:800;
  cursor:pointer;
  margin:4px 4px 4px 0;
  box-shadow:0 6px 14px rgba(40,139,142,.2);
  transition:transform .15s,filter .15s;
}
.btn:hover{transform:translateY(-1px);filter:brightness(1.03)}
.btn:disabled{opacity:.48;cursor:not-allowed;transform:none}
.btn.alt{background:#e5f7f3;color:var(--deep);box-shadow:none}
.btn.yellow{background:#fff0b5;color:#7a611c;box-shadow:none}

.cicero-upgrade-btn{
  border:0;
  border-radius:12px;
  padding:9px 14px;
  background:#087d8b;
  color:#ffffff;
  font-weight:800;
  cursor:pointer;
}
.cicero-upgrade-btn.alt{background:#e4f7f2;color:#087d8b}

.field{
  width:100%;
  padding:11px 13px;
  border:1px solid #c7e6e2;
  border-radius:13px;
  margin:6px 0 12px;
  background:#ffffff;
  color:#255b63;
  outline:none;
}
.field:focus{border-color:#288b8e;box-shadow:0 0 0 3px rgba(40,139,142,.15)}

.activity-grid,.cicero-upgrade-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
  gap:14px;
}
.mini{
  background:#f2fffc;
  border:1px solid #d5f0ec;
  border-radius:16px;
  padding:15px;
  margin:8px 0;
}
.result{
  background:#fff6cc;
  border:1px solid #f2e19b;
  padding:14px 16px;
  border-radius:16px;
  margin-top:12px;
  color:#5f598d;
}
.reading-box,.guide-box,.body-guide{
  background:#f1fff8;
  border:1px solid #c8ecdc;
  border-radius:16px;
  padding:14px 16px;
  margin:12px 0;
}
.body-guide li{margin:6px 0;line-height:1.45}
.small-note,.muted{font-size:12.5px;color:#62868c;line-height:1.5}
.question{font-size:19px;font-weight:800;text-align:center;color:var(--deep);padding:16px}
.timer,.countdown{font-size:clamp(30px,4.5vw,44px);font-weight:900;text-align:center;color:var(--deep);margin:12px 0;font-variant-numeric:tabular-nums}
.pill{display:inline-block;background:#e3f8f5;color:var(--deep);border-radius:30px;padding:4px 10px;margin:2px;font-size:12px;font-weight:800}

/* Practice room */
.practice-layout{
  display:grid;
  grid-template-columns:minmax(0,1.45fr) minmax(300px,.75fr);
  gap:18px;
  margin-top:16px;
  align-items:start;
}
.studio-head{display:flex;align-items:center;gap:12px;margin-bottom:14px}
.studio-icon{
  width:44px;
  height:44px;
  border-radius:15px;
  background:#e0f8f3;
  display:grid;
  place-items:center;
  font-size:22px;
  flex:0 0 44px;
}
.camera-frame{
  position:relative;
  width:100%;
  height:clamp(380px,62vh,700px);
  min-height:360px;
  background:linear-gradient(135deg,#173f45,#1f5c63);
  border-radius:20px;
  overflow:hidden;
  display:grid;
  place-items:center;
  margin:12px 0;
}
.camera-frame video{
  position:absolute;
  inset:0;
  width:100%;
  height:100%;
  object-fit:contain;
  background:#102f33;
  transition:transform .18s ease;
}
#cam,#bodyCam{transform:scaleX(-1)}
.camera-frame.cicero-camera-full{
  position:fixed!important;
  inset:0!important;
  width:100vw!important;
  height:100dvh!important;
  z-index:99999!important;
  border-radius:0!important;
  margin:0!important;
  background:#061e20!important;
}
.camera-placeholder{padding:24px;text-align:center;color:#d8f4f0}
.camera-placeholder .big{font-size:44px;display:block;margin-bottom:8px}
.session-controls{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.live-pill{
  display:inline-flex;
  align-items:center;
  gap:7px;
  background:#fff0f1;
  color:#bf5365;
  border-radius:999px;
  padding:7px 12px;
  font-size:12px;
  font-weight:800;
}
.live-dot{width:8px;height:8px;border-radius:50%;background:#ec6275}
.metric-grid,.cicero-metric-grid{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(160px,1fr));
  gap:10px;
  margin-top:12px;
}
.metric,.cicero-metric{
  background:#f4fbfa;
  border:1px solid #e0efed;
  border-radius:16px;
  padding:13px;
}
.metric-top{display:flex;justify-content:space-between;gap:8px;font-size:13px;font-weight:800;color:#3d6b73}
.metric strong,.cicero-metric b{display:block;font-size:23px;color:var(--deep);margin:6px 0}
.meter{height:7px;background:#e2eeee;border-radius:99px;overflow:hidden}
.meter span{display:block;height:100%;width:0;background:linear-gradient(90deg,#52c4b2,#087d8b);border-radius:99px;transition:width .3s}

.score-hero{
  display:flex;
  align-items:center;
  gap:18px;
  flex-wrap:wrap;
  background:linear-gradient(120deg,#e2fbf4,#eef6ff);
  border-radius:20px;
  padding:18px;
  margin:14px 0;
}
.score-ring{
  width:84px;
  height:84px;
  flex:0 0 84px;
  border-radius:50%;
  display:grid;
  place-items:center;
  background:conic-gradient(#26a69a 0deg 260deg,#d8e8e8 260deg);
  position:relative;
}
.score-ring:before{content:'';position:absolute;inset:7px;background:#f5fffd;border-radius:50%}
.score-ring b{position:relative;font-size:21px;color:var(--deep)}
.feedback-list{display:grid;gap:8px;margin-top:12px}
.feedback-item{background:#f7fcfc;border:1px solid #e3f0ee;border-radius:13px;padding:11px 14px;line-height:1.5}

/* Extras */
.cicero-camera-tools,.cicero-camera-global{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin:8px 0}
.cicero-camera-tools label,.cicero-camera-global label{font-size:13px;font-weight:800;color:var(--deep)}
.cicero-camera-tools select,.cicero-camera-tools input,.cicero-camera-global select{border:1px solid #cce9e3;border-radius:10px;padding:7px 9px;background:#fff;color:#28575a}
.cicero-transcript{background:#f3fbf9;border:1px solid #d8eee8;border-radius:15px;padding:13px;min-height:90px;max-height:220px;overflow:auto;white-space:pre-wrap;line-height:1.6}
.cicero-slide{background:#f5fbfa;border:2px dashed #c5e7df;border-radius:16px;min-height:120px;padding:12px;display:grid;place-items:center;text-align:center;margin-top:8px}
.cicero-slide img{max-width:100%;max-height:320px;object-fit:contain}
.cicero-chart{width:100%;height:230px;display:block}
.cicero-person-layer{position:absolute;inset:0;pointer-events:none;z-index:5}
.cicero-person-box{position:absolute;border:3px solid #27c6a5;border-radius:12px}
.cicero-person-box b{position:absolute;left:-2px;top:-26px;background:#087f83;color:#fff;border-radius:8px;padding:2px 8px;font-size:12px;white-space:nowrap}
.cicero-detect-status{font-size:12px;color:#527e77}
.cicero-upload{border:1px solid #cfe9e0;background:#f8fffb;border-radius:15px;padding:12px;margin:10px 0}
.cicero-upload label{display:inline-flex;align-items:center;gap:8px;border-radius:12px;background:#dff7ed;color:#247c69;padding:9px 14px;font-weight:800;cursor:pointer}
.cicero-upload input[type=file]{position:absolute;width:1px;height:1px;opacity:0;overflow:hidden}
.cicero-upload .file-name{font-size:13px;color:#587c73;margin:8px 0;overflow-wrap:anywhere}
.cicero-upload-preview img{max-width:100%;max-height:360px;object-fit:contain;border-radius:12px;display:block}
.cicero-upload-preview iframe{width:100%;height:400px;border:0;border-radius:12px}

.animal-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(135px,1fr));gap:12px;margin-top:16px}
.animal-card{border:1px solid #d7eee2;background:#fff;border-radius:20px;padding:15px 10px;text-align:center;cursor:pointer;color:var(--ink);box-shadow:0 6px 16px rgba(52,127,106,.08);transition:.18s}
.animal-card:hover{transform:translateY(-2px);border-color:#8ed2b2}
.animal-card .animal{display:block;font-size:38px;margin-bottom:8px}
.animal-card.locked{opacity:.65}
.animal-card.selected{outline:3px solid #43a58c;background:#f0fff7}
.badge-count{display:inline-flex;align-items:center;gap:8px;border-radius:999px;background:#fff4c9;padding:9px 15px;font-weight:800;color:#7a6220;margin-bottom:10px}
.login-row,.share-link{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.login-row .field,.share-link input{flex:1;min-width:180px}

.team-compare{margin-top:18px}
.team-form-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:8px;align-items:end}
.team-form-grid label{font-size:12px;font-weight:800;display:block}
.team-form-grid input{width:100%;padding:9px;border:1px solid #d8e9e8;border-radius:10px;background:#fff;color:#2c5961;margin-top:4px}
.team-person-row{display:grid;grid-template-columns:1.3fr repeat(4,minmax(60px,.6fr)) .6fr;gap:8px;align-items:center;padding:10px;border-bottom:1px solid #e6f1f0}
.team-bar{height:8px;border-radius:99px;background:#e5f3f0;overflow:hidden;margin-top:5px}
.team-bar>span{display:block;height:100%;background:linear-gradient(90deg,#39c7ba,#087d8b);border-radius:99px}

/* Accessibility mode & accessible presentation */
.cicero-global-large #view{font-size:1.15em}
.cicero-global-large #view button,.cicero-global-large #view input,.cicero-global-large #view textarea,.cicero-global-large #view select{font-size:1.06em}
.cicero-global-contrast{filter:contrast(1.18)}
.cicero-accessible-page.cicero-a11y-large{font-size:1.22em}
.cicero-accessible-page.cicero-high-contrast{background:#000!important;color:#fff!important}
.cicero-accessible-page.cicero-high-contrast .cicero-upgrade-card{background:#111!important;color:#fff!important;border:2px solid #fff!important}
.cicero-access-workspace{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:16px;margin-top:12px}
.cicero-access-workspace textarea,.cicero-access-workspace .teleprompter{width:100%;min-height:210px;border:1px solid #cfe9e3;border-radius:14px;padding:14px;line-height:1.75;background:#f7fffc}
.hidden{display:none!important}

/* Responsive */
@media(max-width:900px){
  .practice-layout{grid-template-columns:1fr}
}
@media(max-width:760px){
  .app{grid-template-columns:1fr}
  aside.cicero-sidebar{
    position:relative;
    height:auto;
    border-right:0;
    border-bottom:1px solid #b5e5dc;
    padding:10px 12px;
  }
  .mobile-menu-toggle{display:inline-flex}
  .cicero-sidebar .nav-group{display:none}
  .cicero-sidebar.menu-open .nav-group{display:block}
  main{padding:12px 12px 28px}
  .topbar{position:relative;top:auto}
  .team-person-row{grid-template-columns:1fr 1fr 1fr}
  .team-person-row>*:first-child{grid-column:1/-1}
}
</style>
</head>
<body>
<div class="app">
  <aside class="cicero-sidebar">
    <div class="mobile-menu-head">
      <div class="logo" data-page="Luyện tập" role="button" tabindex="0">Cicero&amp;Co</div>
      <button class="mobile-menu-toggle" type="button" aria-label="Mở menu" aria-expanded="false">☰</button>
    </div>
    <div class="nav-group">
      <div class="nav-group-title">🏠 Không gian</div>
      <button class="sidebtn" data-page="Luyện tập">🏡 Trang chủ</button>
    </div>
    <div class="nav-group">
      <div class="nav-group-title">📚 Học tập</div>
      <button class="sidebtn" data-page="Luyện tập">🎤 Luyện tập</button>
      <button class="sidebtn" data-page="Thuyết trình tiếp cận">🦯 Thuyết trình tiếp cận</button>
      <button class="sidebtn" data-page="Đánh giá">📊 Đánh giá</button>
      <button class="sidebtn" data-page="Kiến thức">📖 Kiến thức</button>
      <button class="sidebtn" data-page="Trợ lý ảo">🤖 Trợ lý ảo</button>
    </div>
    <div class="nav-group">
      <div class="nav-group-title">💬 Cộng đồng</div>
      <button class="sidebtn" data-page="Bạn bè">👥 Bạn bè</button>
      <button class="sidebtn" data-page="Thi đấu">🏅 Thi đấu</button>
      <button class="sidebtn" data-page="Bảng xếp hạng">🏆 Bảng xếp hạng</button>
    </div>
    <div class="nav-group">
      <div class="nav-group-title">👤 Tài khoản</div>
      <button class="sidebtn" data-page="Tài khoản">🔐 Đăng nhập</button>
      <button class="sidebtn" data-page="Cá nhân">🌷 Cá nhân</button>
      <button class="sidebtn" data-page="Nhân vật">🧸 Nhân vật</button>
      <button class="sidebtn" data-page="Đổi quà">🎁 Đổi quà</button>
    </div>
    <div class="nav-group">
      <div class="nav-group-title">✉️ Khác</div>
      <button class="sidebtn" data-page="Góp ý">💌 Góp ý</button>
    </div>
  </aside>

  <main>
    <nav class="topbar">
      <div class="topbar-brand">Cicero&amp;Co <span>· Cùng bạn tự tin tỏa sáng</span></div>
      <div class="topbar-actions">
        <button class="nav" data-page="Đánh giá">📈 Tiến độ</button>
        <button class="nav" data-page="Thuyết trình tiếp cận">♿ Thuyết trình khiếm thị</button>
        <button class="nav" data-page="Tài khoản">👤 Tài khoản</button>
      </div>
    </nav>

    <div class="cicero-global-access" id="ciceroGlobalAccess" aria-label="Truy cập dễ dàng – áp dụng toàn website">
      <strong>Truy cập dễ dàng:</strong>
      <button type="button" id="ciceroGlobalText" aria-pressed="false">A+ Cỡ chữ</button>
      <button type="button" id="ciceroGlobalContrast" aria-pressed="false">◐ Tương phản</button>
      <button type="button" id="ciceroGlobalRead">🔊 Đọc nội dung</button>
      <button type="button" id="ciceroGlobalStop">■ Dừng đọc</button>
    </div>

    <div id="view"></div>
  </main>
</div>

<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<script>
const skills=[
 {name:'Luyện ngôn ngữ cơ thể',emoji:'🕺',desc:'Tập tư thế đứng, ánh mắt, nét mặt và cử chỉ tự nhiên.',task:'Hãy giới thiệu bản thân trong 45 giây. Đứng thẳng, nhìn vào camera và dùng tay minh họa vừa phải.',steps:['Đứng thẳng, thả lỏng vai','Nhìn vào camera như đang nhìn người nghe','Dùng cử chỉ để nhấn mạnh 2 ý chính']},
 {name:'Luyện diễn đạt',emoji:'🗣️',desc:'Luyện nói rõ ý, sắp xếp ý theo trình tự và tránh nói vòng vo.',task:'Nói trong 60 giây về một cuốn sách, bộ phim hoặc môn học em yêu thích.',steps:['Nêu ý chính trong câu đầu','Đưa ra 2 lý do hoặc ví dụ','Kết lại bằng một câu tổng kết']},
 {name:'Luyện giọng nói',emoji:'🎤',desc:'Luyện âm lượng, tốc độ, phát âm và nhấn nhá.',task:'Đọc một đoạn văn ngắn trong 30–60 giây. Thử thay đổi giọng ở câu quan trọng.',steps:['Đọc rõ từng từ','Dừng ngắn ở dấu câu','Nhấn giọng ở từ khóa, không nói quá nhanh']},
 {name:'Luyện phản xạ & ứng biến',emoji:'💬',desc:'Tập trả lời câu hỏi bất ngờ bằng ý rõ ràng và bình tĩnh.',task:'Bốc một câu hỏi, suy nghĩ 10 giây rồi trả lời trong 30 giây.',steps:['Trả lời thẳng vào câu hỏi','Nêu một lý do','Đưa ví dụ ngắn để làm rõ']},
 {name:'Luyện tập tổng hợp',emoji:'🧠',desc:'Kết hợp ngôn ngữ cơ thể, diễn đạt, giọng nói và phản xạ.',task:'Thuyết trình 90 giây về chủ đề “Một thay đổi nhỏ giúp trường học tốt hơn”.',steps:['Mở đầu thu hút','Trình bày 2 ý kèm ví dụ','Kết luận và sẵn sàng trả lời câu hỏi']}
];

const view=document.getElementById('view');
let timerInt=null,seconds=0,stream=null,questionIndex=0,sessionInt=null,sessionEndAt=0,sessionSeconds=0,recognition=null,recognitionText='',recognitionProcessed=0,audioCtx=null,analyser=null,levelLoop=null,levelSamples=[],speechMarks=[],lastRecognizedAt=0;

const qs=[
 'Nếu em có thể thay đổi một điều ở trường học, em sẽ chọn điều gì và vì sao?',
 'Hãy kể về một lần em học được điều mới từ người khác.',
 'Theo em, làm việc nhóm cần điều gì nhất? Hãy đưa ra ví dụ.',
 'Nếu gặp một vấn đề khó mà chưa biết đáp án, em sẽ làm gì trước tiên?',
 'Hãy thuyết phục bạn thử một thói quen học tập có ích.',
 'Em nghĩ mạng xã hội mang lại lợi ích và thách thức nào cho học sinh?',
 'Nếu có một phút để giới thiệu bản thân trước lớp, em sẽ nói những gì?',
 'Theo em, một người biết lắng nghe thể hiện điều đó bằng hành động nào?',
 'Hãy giải thích một kiến thức em vừa học theo cách dễ hiểu cho học sinh nhỏ tuổi.',
 'Nếu kế hoạch của em không thành công, em sẽ điều chỉnh như thế nào?',
 'Hãy nêu một nhận định và dùng hai lý do để bảo vệ ý kiến đó.',
 'Em sẽ làm gì để giúp một bạn mới hòa nhập với lớp?',
 'Nhận định: “Thành công chủ yếu đến từ sự chăm chỉ, không phải tài năng.” Em đồng ý hay không? Vì sao?',
 'Theo em, học sinh có nên được dùng điện thoại trong giờ ra chơi không? Hãy nêu quan điểm.',
 'Nhận định: “Điểm số không phản ánh toàn bộ năng lực của một học sinh.” Em nghĩ sao?',
 'Theo em, bảo vệ môi trường nên bắt đầu từ cá nhân hay từ chính quyền? Giải thích.',
 'Nhận định: “Làm việc nhóm luôn hiệu quả hơn làm việc một mình.” Em đồng tình không?',
 'Theo em, mạng xã hội mang lại nhiều lợi ích hay tác hại hơn cho học sinh? Vì sao?',
 'Nhận định: “Thất bại là một phần cần thiết của thành công.” Em có đồng ý không?',
 'Nếu được thay đổi một quy định ở trường, em sẽ thay đổi điều gì? Vì sao?',
 'Theo em, nên ưu tiên thành tích cá nhân hay kết quả chung khi làm việc nhóm?',
 'Nhận định: “Mỗi người trẻ đều có trách nhiệm bảo vệ môi trường.” Em đồng ý không?',
 'Theo em, học trực tuyến có thể thay thế hoàn toàn học trực tiếp không? Vì sao?',
 'Nhận định: “Biết lắng nghe quan trọng hơn biết tranh luận.” Em nghĩ sao?',
 'Có ý kiến cho rằng “Nên học cách quản lý thời gian từ khi còn nhỏ”. Em đồng tình không? Hãy giải thích.',
 'Theo em, khi chứng kiến bạn bị đối xử không công bằng, mình nên làm gì?',
 'Nhận định: “Một lời xin lỗi chân thành có thể giúp giải quyết nhiều mâu thuẫn.” Em có đồng ý không?',
 'Theo em, trí tuệ nhân tạo giúp học sinh học tốt hơn hay khiến học sinh phụ thuộc hơn?',
 'Nhận định: “Đọc sách giấy vẫn cần thiết trong thời đại số.” Em hãy nêu quan điểm.',
 'Nếu có một ngày không sử dụng mạng xã hội, em nghĩ điều gì sẽ thay đổi?',
 'Theo em, điều gì quan trọng nhất để xây dựng tình bạn bền vững?',
 'Nhận định: “Bảo vệ môi trường bắt đầu từ những hành động nhỏ.” Em đồng ý hay không?',
 'Khi hai người có ý kiến trái ngược, làm thế nào để trao đổi mà vẫn tôn trọng nhau?',
 'Nhận định: “Kỷ luật quan trọng hơn cảm hứng.” Em có đồng tình không? Vì sao?',
 'Theo em, học sinh nên tham gia hoạt động tình nguyện dù lịch học bận rộn không?',
 'Có ý kiến cho rằng “Im lặng trước điều sai cũng là một cách tiếp tay”. Em nghĩ sao?',
 'Theo em, một người lãnh đạo tốt cần biết lắng nghe hay quyết đoán hơn?',
 'Nhận định: “Cạnh tranh giúp con người tiến bộ.” Em đồng ý trong mọi trường hợp không?',
 'Nếu bạn thân mắc lỗi, em sẽ góp ý thẳng thắn hay chờ bạn tự nhận ra? Vì sao?',
 'Theo em, nên đánh giá một người qua lời nói hay hành động của họ?',
 'Nhận định: “Ai cũng có thể học cách tự tin khi nói trước đám đông.” Em đồng ý không?',
 'Theo em, học sinh nên được tự chọn một phần nội dung học tập của mình không?',
 'Có ý kiến cho rằng “Tiết kiệm thời gian quan trọng hơn tiết kiệm tiền”. Em đồng tình không?',
 'Nhận định: “Một quyết định đúng đôi khi vẫn khiến người khác không hài lòng.” Em nghĩ sao?',
 'Theo em, nên làm gì khi thấy thông tin đáng ngờ được chia sẻ trên mạng?',
 'Nhận định: “Tôn trọng sự khác biệt giúp tập thể mạnh hơn.” Em đồng ý hay không?',
 'Em nghĩ thế nào về việc dùng AI để hỗ trợ làm bài tập? Ranh giới nào là phù hợp?',
 'Theo em, học sinh có nên được phép mắc lỗi khi thử cách học mới không?',
 'Nhận định: “Lời khen đúng lúc có thể tạo động lực lớn.” Em hãy giải thích quan điểm.',
 'Khi có quá nhiều việc cần làm, em sẽ chọn việc quan trọng nhất bằng cách nào?',
 'Theo em, điều gì quan trọng hơn trong tình bạn: luôn đồng ý hay góp ý chân thành?',
 'Nhận định: “Một người có thể thay đổi suy nghĩ khi biết thêm thông tin.” Em đồng tình không?',
 'Em sẽ làm gì nếu nhóm của mình chọn một phương án mà em cho là chưa tốt?',
 'Theo em, trường học nên dành nhiều thời gian hơn cho kỹ năng sống hay kiến thức lý thuyết?',
 'Nhận định: “Bảo vệ quyền riêng tư trên mạng là trách nhiệm của mỗi người.” Em nghĩ sao?',
 'Theo em, có nên bắt buộc mọi học sinh tham gia ít nhất một hoạt động ngoại khóa không?',
 'Khi nhận được lời phê bình, làm sao để phân biệt góp ý hữu ích với lời chê bai?',
 'Nhận định: “Đi chậm nhưng chắc tốt hơn làm nhanh mà thiếu cẩn thận.” Em đồng ý không?',
 'Theo em, một lớp học tốt cần cạnh tranh hay hợp tác nhiều hơn?',
 'Em nghĩ sao về câu nói: “Không phải ý kiến nào cũng cần được đáp trả ngay lập tức”?',
 'Nhận định: “Giữ lời hứa nhỏ cũng quan trọng như lời hứa lớn.” Em đồng tình không?',
 'Theo em, mỗi người nên chịu trách nhiệm đến đâu với những bình luận mình đăng trên mạng?',
 'Nếu được tổ chức một hoạt động có ích cho trường, em sẽ chọn hoạt động gì và vì sao?',
 'Nhận định: “Biết nói ‘em chưa biết’ cũng là biểu hiện của sự tự tin.” Em có đồng ý không?',
 'Theo em, nên giải quyết mâu thuẫn ngay khi xảy ra hay đợi mọi người bình tĩnh?',
 'Có ý kiến cho rằng “Sự công bằng không phải lúc nào cũng có nghĩa là đối xử giống hệt nhau”. Em nghĩ sao?',
 'Theo em, điều gì giúp một người giữ được động lực khi kết quả chưa như mong muốn?',
 'Nhận định: “Thói quen nhỏ mỗi ngày có thể tạo ra thay đổi lớn.” Em đồng ý không?',
 'Theo em, học sinh nên được tham gia góp ý về nội quy trường học không?',
 'Em sẽ làm gì để thuyết phục người khác khi hai bên đang bất đồng quan điểm?',
 'Nhận định: “Không phải lúc nào chiến thắng cũng là kết quả quan trọng nhất.” Em đồng tình không?',
 'Theo em, làm thế nào để sử dụng công nghệ mà vẫn giữ được thời gian cho gia đình và bạn bè?',
 'Nếu một kế hoạch thất bại, em sẽ thử lại, điều chỉnh hay chọn cách khác? Vì sao?',
 'Nhận định: “Sự tử tế cần đi cùng với khả năng đặt giới hạn.” Em hiểu ý này thế nào?',
 'Em cho rằng người trẻ có thể đóng góp gì thiết thực cho cộng đồng nơi mình sống?'
];

const critters=[
 ['🐰','Thỏ Mây'],['🦊','Cáo Cam'],['🐼','Gấu Trúc'],['🐱','Mèo Mun'],['🐶','Cún Bông'],
 ['🦉','Cú Đêm'],['🐸','Ếch Xanh'],['🦋','Bướm Ngọc'],['🐧','Cánh Cụt'],['🦄','Kỳ Lân'],
 ['🐻','Gấu Nâu'],['🦁','Sư Tử'],['🐯','Hổ Vằn'],['🐨','Koala'],['🦝','Gấu Mèo'],
 ['🐹','Hamster'],['🦦','Rái Cá'],['🐬','Cá Heo'],['🦚','Công Xanh'],['🐲','Rồng Mây']
];

let bodyGuideRetry=false,isAnswerRound=false,presentationSeconds=0,questionPhaseTimer=null,selectedRoundQuestion='',firstRoundTranscript='',firstRoundSamples=[],firstRoundMarks=[];
let activeSkill=0;

function getBadges(){return Number(localStorage.getItem('ciceroBadges')||0)}
function setBadges(n){localStorage.setItem('ciceroBadges',String(Math.max(0,n)))}
function awardBadges(n,reason){setBadges(getBadges()+n);return `+${n} huy hiệu chăm chỉ ${reason||''} · Tổng: ${getBadges()}`}
function stopTimer(){if(timerInt){clearInterval(timerInt);timerInt=null}}
function escapeHtml(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}

// CICERO SUPABASE
const CICERO_SUPABASE_URL='https://odddbacmtfgooorkyvav.supabase.co';
const CICERO_SUPABASE_KEY='sb_publishable_qeUMK_C2SU_mGLBHF0pUdA_QIr91-KC';
const ciceroSupabase=window.supabase?.createClient(CICERO_SUPABASE_URL,CICERO_SUPABASE_KEY);
let ciceroCloudUser=null;
(async()=>{
  try{
    const {data}=await ciceroSupabase.auth.getSession();
    ciceroCloudUser=data.session?.user||null;
    ciceroSupabase.auth.onAuthStateChange((_event,session)=>{ciceroSetCloudUser(session?.user||null)});
  }catch(e){console.warn(e)}
})();
function ciceroSetCloudUser(user){
  ciceroCloudUser=user;
  const p=JSON.parse(localStorage.getItem('ciceroProfile')||'{}');
  localStorage.setItem('ciceroProfile',JSON.stringify({...p,loggedIn:!!user,email:user?.email||''}));
}

function home(){
  stopTimer();
  view.classList.remove('cicero-accessible-page','cicero-a11y-large','cicero-high-contrast');
  let chosen=Number(localStorage.getItem('ciceroCharacter')||0);
  const pet=critters[chosen]||critters[0];
  view.innerHTML=`
    <h1 class="hero">Hôm nay bạn muốn luyện gì nào?</h1>
    <div class="companion-home">
      <span class="mascot">${pet[0]}</span>
      <div>
        <b>Bạn đồng hành: ${pet[1]}</b>
        <div class="small-note">Chạm để chọn một người bạn khác.</div>
        <button class="btn alt" id="chooseCompanionHome">🐾 Chọn bạn đồng hành</button>
      </div>
    </div>
    <section class="grid">
      ${skills.map((s,i)=>`
        <button class="skill" data-skill="${i}">
          <span class="art">${s.emoji}</span>
          <span class="skill-label">${s.name}</span>
        </button>
      `).join('')}
      <button class="skill" id="ciceroAccessTile" type="button">
        <span class="art">🦯</span>
        <span class="skill-label">Thuyết trình tiếp cận</span>
      </button>
    </section>
    <div class="notice">Chọn một kỹ năng để bắt đầu ✨</div>
  `;
  view.querySelectorAll('[data-skill]').forEach(b=>b.onclick=()=>openSkill(+b.dataset.skill));
  document.getElementById('chooseCompanionHome').onclick=()=>page('Nhân vật');
  document.getElementById('ciceroAccessTile').onclick=()=>renderAccessiblePresentation();
}

function cleanupPractice(){
  if(sessionInt){clearInterval(sessionInt);sessionInt=null}
  if(levelLoop){cancelAnimationFrame(levelLoop);levelLoop=null}
  try{if(recognition){recognition.onresult=null;recognition.onerror=null;recognition.onend=null;recognition.stop()}}catch(e){}
  recognition=null;
  if(stream){stream.getTracks().forEach(t=>t.stop());stream=null}
  if(audioCtx){try{audioCtx.close()}catch(e){} audioCtx=null}
  analyser=null;
  const video=document.getElementById('cam');if(video){video.srcObject=null;video.classList.add('hidden')}
  const placeholder=document.getElementById('cameraPlaceholder');if(placeholder)placeholder.classList.remove('hidden');
  const btn=document.getElementById('cameraBtn');if(btn){btn.textContent='Bắt đầu buổi luyện';btn.disabled=false}
  const pill=document.getElementById('livePill');if(pill)pill.classList.add('hidden');
}

function endPractice(showResults=true,reason='manual'){
  const wasActive=!!stream||!!sessionInt;
  if(!wasActive)return;
  cleanupPractice();
  if(showResults&&activeSkill===4&&!isAnswerRound){
    presentationSeconds=sessionSeconds;
    firstRoundTranscript=recognitionText;
    firstRoundSamples=levelSamples.slice();
    firstRoundMarks=speechMarks.slice();
    showQuestionThinkingPhase();
    return;
  }
  if(showResults&&activeSkill===4&&isAnswerRound){isAnswerRound=false}
  if(showResults)renderScore(reason);
}

function buildTopicQuestions(topic){
  const t=(topic||'chủ đề này').trim().replace(/[.!?]+$/,'');
  return [
    `Theo em, vì sao “${t}” là vấn đề đáng quan tâm? Hãy nêu quan điểm và một ví dụ.`,
    `Có ý kiến cho rằng ${t} mang lại nhiều lợi ích nhưng cũng có thách thức. Em đồng ý không? Vì sao?`,
    `Nếu được thay đổi hoặc cải thiện một điều liên quan đến ${t}, em sẽ chọn điều gì? Giải thích lý do.`,
    `Theo suy nghĩ của em, ${t} ảnh hưởng đến cuộc sống học sinh như thế nào? Hãy nêu ví dụ cụ thể.`,
    `Hãy đưa ra một nhận định của riêng em về ${t} và giải thích vì sao em nghĩ như vậy.`,
    `Nếu một người có quan điểm trái ngược với em về ${t}, em sẽ dùng lý lẽ hoặc ví dụ nào để trao đổi?`,
    `Theo em, điều gì là khó khăn lớn nhất khi tìm hiểu hoặc giải quyết vấn đề ${t}? Vì sao?`,
    `Em có đồng ý rằng mỗi người đều có thể góp phần cải thiện ${t} không? Nêu cách làm cụ thể.`
  ];
}

function showQuestionThinkingPhase(){
  const stage=document.getElementById('questionStage');if(!stage){renderScore('timeout');return}
  const pool=(document.getElementById('questionPool')?.value||'').split(/\n+/).map(x=>x.trim()).filter(Boolean);
  const topic=document.getElementById('topicInput')?.value.trim()||'';
  const candidates=pool.length?pool:(topic?buildTopicQuestions(topic):qs);
  const pickQuestion=()=>candidates[Math.floor(Math.random()*candidates.length)];
  selectedRoundQuestion=pickQuestion();
  stage.classList.remove('hidden');
  let left=20;
  stage.innerHTML=`
    <div style="background:#fffdf6;border:1px solid #c5e4dc;border-radius:22px;padding:24px;color:#123c3a;text-align:left">
      <h2 style="margin:0 0 10px">🎲 Câu hỏi ngẫu nhiên sau thuyết trình</h2>
      <p class="small-note">Hãy nêu quan điểm và giải thích lý do. Nhấn đổi câu nếu muốn lấy câu khác.</p>
      <div id="roundQuestionCard" style="background:#f4faf6;border:1px solid #c5e4dc;border-radius:16px;padding:18px;margin:14px 0;font-size:20px;font-weight:800">${escapeHtml(selectedRoundQuestion)}</div>
      <button class="btn" id="changeRoundQuestion" type="button">🎲 Đổi câu hỏi</button>
      <div style="margin-top:16px;padding:14px;background:#f7fbfa;border-radius:16px">
        <b>Chuẩn bị trả lời</b>
        <p class="small-note">Bạn có <b id="thinkingCountdown">00:20</b> giây suy nghĩ.</p>
        <button class="btn alt" id="skipThinking" type="button">🎤 Bắt đầu trả lời ngay</button>
      </div>
    </div>
  `;
  const update=()=>{const el=document.getElementById('thinkingCountdown');if(el)el.textContent='00:'+String(left).padStart(2,'0')};
  document.getElementById('changeRoundQuestion').onclick=()=>{selectedRoundQuestion=pickQuestion();const card=document.getElementById('roundQuestionCard');if(card)card.textContent=selectedRoundQuestion};
  const begin=()=>{if(questionPhaseTimer){clearInterval(questionPhaseTimer);questionPhaseTimer=null}startPractice(true)};
  document.getElementById('skipThinking').onclick=begin;
  update();
  if(questionPhaseTimer)clearInterval(questionPhaseTimer);
  questionPhaseTimer=setInterval(()=>{left--;update();if(left<=0)begin()},1000);
}

function renderScore(reason){
  const box=document.getElementById('scoreResult');if(!box)return;
  const words=(recognitionText.match(/[\p{L}\p{N}]+(?:['’][\p{L}]+)?/gu)||[]);
  const mins=Math.max(sessionSeconds/60,1/60);
  const wpm=Math.round(words.length/mins);
  const sorted=speechMarks.slice().sort((a,b)=>a-b);
  let pauses=0;for(let j=1;j<sorted.length;j++)if(sorted[j]-sorted[j-1]>1500)pauses++;
  const levels=levelSamples;
  const avg=levels.length?levels.reduce((a,b)=>a+b,0)/levels.length:0;
  const variance=levels.length?Math.sqrt(levels.reduce((a,b)=>a+(b-avg)**2,0)/levels.length):0;
  const fillerCount=(recognitionText.match(/\b(ừm|ừ|à|ờ|kiểu như|nói chung là|thì là|ý là)\b/giu)||[]).length;
  const clarityScore=words.length<8?45:Math.max(45,Math.min(96,96-fillerCount*9));
  const speedScore=words.length<8?45:(wpm>=95&&wpm<=155?92:wpm>=75&&wpm<=175?75:55);
  const fluencyScore=words.length<8?40:Math.max(45,Math.min(96,94-pauses*7));
  const voiceScore=levels.length<5?50:Math.max(45,Math.min(95,Math.round(58+variance*260)));
  const durationScore=sessionSeconds>=30?90:sessionSeconds>=15?72:45;
  const readingText=document.getElementById('readingText')?.value||'';
  const normalizeWords=t=>(t.toLocaleLowerCase('vi').match(/[\p{L}\p{N}]+/gu)||[]);
  const refWords=normalizeWords(readingText),saidWords=normalizeWords(recognitionText);
  let readingScore=0;
  if(activeSkill===2&&refWords.length){
    const counts={};refWords.forEach(w=>counts[w]=(counts[w]||0)+1);
    let hit=0;saidWords.forEach(w=>{if(counts[w]>0){hit++;counts[w]--}});
    readingScore=Math.round(hit/refWords.length*100);
  }
  const overall=Math.round(activeSkill===2&&refWords.length
    ?(speedScore+fluencyScore+voiceScore+durationScore+clarityScore+readingScore)/6
    :(speedScore+fluencyScore+voiceScore+durationScore+clarityScore)/5);

  box.classList.remove('hidden');
  const pinned=document.getElementById('currentScore');if(pinned)pinned.textContent=overall+'/100';
  box.innerHTML=`
    <div class="studio-card" style="margin-top:16px">
      <div class="studio-head">
        <div class="studio-icon">📊</div>
        <div>
          <h2>Kết quả buổi luyện</h2>
          <div class="small-note">Điểm ước tính từ dữ liệu trình duyệt, không thay thế đánh giá của giáo viên.</div>
        </div>
      </div>
      <div class="score-hero">
        <div class="score-ring"><b>${overall}/100</b></div>
        <div>
          <h3>ĐIỂM CỦA BẠN: ${overall}/100</h3>
          <p style="margin:4px 0">${overall>=85?'Rất tốt!':overall>=70?'Đang tiến bộ!':'Cùng luyện thêm nhé!'}</p>
          <span class="small-note">Thời gian: ${Math.floor(sessionSeconds/60)} phút ${sessionSeconds%60} giây · Nhận diện được ${words.length} từ</span>
        </div>
      </div>
      <div class="metric-grid">
        <div class="metric"><div class="metric-top"><span>Tốc độ nói</span><span>🗣️</span></div><strong>${words.length<8?'—':wpm+' từ/phút'}</strong><div class="meter"><span style="width:${speedScore}%"></span></div></div>
        <div class="metric"><div class="metric-top"><span>Độ lưu loát</span><span>🌊</span></div><strong>${words.length<8?'—':fluencyScore+'/100'}</strong><div class="meter"><span style="width:${fluencyScore}%"></span></div></div>
        <div class="metric"><div class="metric-top"><span>Biến đổi giọng</span><span>🎙️</span></div><strong>${levels.length<5?'—':voiceScore+'/100'}</strong><div class="meter"><span style="width:${voiceScore}%"></span></div></div>
        <div class="metric"><div class="metric-top"><span>Thời lượng</span><span>⏱️</span></div><strong>${Math.floor(sessionSeconds/60)}:${String(sessionSeconds%60).padStart(2,'0')}</strong><div class="meter"><span style="width:${durationScore}%"></span></div></div>
        <div class="metric"><div class="metric-top"><span>Hạn chế từ đệm</span><span>💬</span></div><strong>${words.length<8?'—':fillerCount+' từ đệm'}</strong><div class="meter"><span style="width:${clarityScore}%"></span></div></div>
      </div>
      <details style="margin-top:12px"><summary style="cursor:pointer;font-weight:800">Xem nội dung nhận diện</summary><p class="small-note">${escapeHtml(recognitionText||'Chưa nhận diện được lời nói.')}</p></details>
      <div class="session-controls" style="margin-top:14px">
        <button class="btn" id="saveScore">Lưu điểm này</button>
        <button class="btn alt" id="retryPractice">Luyện lại</button>
      </div>
      <div id="scoreSaved" class="small-note" style="margin-top:8px"></div>
    </div>
  `;
  document.getElementById('saveScore').onclick=()=>{
    let arr=JSON.parse(localStorage.getItem('ciceroResults')||'[]');
    arr.unshift({skill:skills[activeSkill].name,date:new Date().toLocaleString('vi-VN'),seconds:sessionSeconds,score:overall,wpm,fluency:fluencyScore,voice:voiceScore,reading:readingScore,words:words.length,notes:document.getElementById('topic')?.value||''});
    localStorage.setItem('ciceroResults',JSON.stringify(arr));
    if(ciceroCloudUser&&ciceroSupabase){
      ciceroSupabase.from('practice_results').insert({user_id:ciceroCloudUser.id,skill:skills[activeSkill].name,score:overall,details:{seconds:sessionSeconds,wpm,fluency:fluencyScore,voice:voiceScore,reading:readingScore,words:words.length}}).then(({error})=>{if(error)console.warn(error.message)});
    }
    const prof=JSON.parse(localStorage.getItem('ciceroProfile')||'{}');
    const playerName=prof.name||'Khách';
    let board=JSON.parse(localStorage.getItem('ciceroLocalBoard')||'[]');
    const existing=board.find(x=>x.name===playerName);
    if(existing)existing.score=Math.max(existing.score,overall);
    else board.push({name:playerName,score:overall});
    localStorage.setItem('ciceroLocalBoard',JSON.stringify(board));
    const n=overall>=80?10:overall>=50?5:2;
    document.getElementById('scoreSaved').textContent='Đã lưu điểm. '+awardBadges(n,'theo điểm số')+'.';
  };
  document.getElementById('retryPractice').onclick=()=>openSkill(activeSkill);
  document.getElementById('saveScore').click();
  document.getElementById('saveScore').disabled=true;
  document.getElementById('saveScore').textContent='Đã tự lưu kết quả';
}

function renderBodyLanguageRoom(){
  const steps=[
    {title:'Tay nghỉ tự nhiên',desc:'Đặt hai tay trước bụng hoặc ngang eo, vai thả lỏng.',tip:'Giữ tay trong khung hình, không cần đứng im cứng nhắc.'},
    {title:'Mở lòng bàn tay',desc:'Khi giải thích một ý, mở lòng bàn tay nhẹ nhàng hướng lên.',tip:'Không chĩa ngón tay vào người nghe.'},
    {title:'Đếm ý bằng ngón tay',desc:'Dùng 1–3 ngón tay khi liệt kê ý chính.',tip:'Đưa tay lên ngang ngực, tránh đưa sát mặt.'},
    {title:'Kết thúc và thả lỏng',desc:'Hạ tay về vị trí nghỉ khi nói xong ý.',tip:'Tránh vung tay liên tục hoặc che mắt, mũi, miệng.'}
  ];
  let stepIndex=0,streamLocal=null,poseModel=null,poseReady=false,poseLatest=null,poseLoop=false,poseLoading=false;

  view.innerHTML=`
    <h1 class="hero">Luyện ngôn ngữ cơ thể</h1>
    <section class="content-area">
      <div class="panel">
        <button class="btn alt" id="back">← Quay lại kỹ năng</button>
        <div class="body-guide"><b>🌿 Nhắc nhở trước khi bắt đầu</b><p>Đặt thiết bị ngang tầm mắt, thấy từ đầu đến hông và cả hai bàn tay.</p></div>
        <div class="practice-layout">
          <div class="studio-card">
            <div class="studio-head"><div class="studio-icon">📷</div><div><h2>Camera luyện tập</h2><div class="small-note">Chỉ dùng camera · Không bật micro</div></div></div>
            <div class="camera-frame">
              <div class="camera-placeholder" id="bodyCamPlaceholder"><span class="big">👐</span><b>Sẵn sàng luyện tay?</b><p>Bấm mở camera để tự quan sát tư thế.</p></div>
              <video id="bodyCam" autoplay muted playsinline class="hidden"></video>
            </div>
            <div class="session-controls">
              <button class="btn" id="bodyCamStart">Mở camera</button>
              <button class="btn alt" id="bodyCamStop" disabled>⏹ Kết thúc luyện tập</button>
            </div>
            <p id="bodyCamMsg" class="small-note">Camera không ghi âm và không tải hình ảnh lên máy chủ.</p>
          </div>

          <div class="studio-card">
            <div class="studio-head"><div class="studio-icon">🖐️</div><div><h2>Hướng dẫn từng bước</h2><div class="small-note" id="bodyStepCount">Động tác 1/4</div></div></div>
            <div id="bodyHandGuide" class="mini">
              <b id="bodyStepTitle">Tay nghỉ tự nhiên</b>
              <p id="bodyStepDesc"></p>
            </div>
            <p id="bodyStepTip" class="small-note"></p>
            <div class="session-controls">
              <button class="btn alt" id="bodyPrev">← Trước</button>
              <button class="btn" id="bodyNext">Động tác tiếp →</button>
            </div>
          </div>
        </div>

        <div class="studio-card" style="margin-top:16px">
          <h2>🎯 Máy chấm ngôn ngữ cơ thể</h2>
          <div class="feedback-item" id="autoBodyStatus" aria-live="polite">Chưa phân tích. Bấm “Mở camera” để bắt đầu.</div>
          <div class="metric-grid">
            <div class="metric"><span>Tư thế thân trên</span><strong id="autoPosture">—</strong></div>
            <div class="metric"><span>Tay trong khung hình</span><strong id="autoHands">—</strong></div>
            <div class="metric"><span>Tay không che mặt</span><strong id="autoFace">—</strong></div>
            <div class="metric"><span>Độ cân bằng vai</span><strong id="autoShoulders">—</strong></div>
          </div>
          <div class="session-controls" style="margin-top:12px">
            <button class="btn" id="bodyComplete" disabled>Chấm điểm tự động</button>
            <button class="btn alt" id="bodyReset">Làm lại lượt này</button>
          </div>
          <div id="bodyResult" class="result hidden" aria-live="polite"></div>
        </div>
      </div>
    </section>
  `;

  const setAutoMetric=(id,ok)=>{const el=document.getElementById(id);if(el)el.textContent=ok===null?'Chưa rõ':ok?'Đạt':'Cần chỉnh'};
  const loadPoseModel=async()=>{
    if(poseReady)return true;
    if(poseLoading)return false;
    poseLoading=true;
    try{
      if(!window.Pose){
        await new Promise((resolve,reject)=>{
          const sc=document.createElement('script');
          sc.src='https://cdn.jsdelivr.net/npm/@mediapipe/pose/pose.js';
          sc.onload=resolve;sc.onerror=()=>reject(new Error('Không tải được mô hình nhận diện'));
          document.head.appendChild(sc);
        });
      }
      poseModel=new window.Pose({locateFile:(file)=>'https://cdn.jsdelivr.net/npm/@mediapipe/pose/'+file});
      poseModel.setOptions({modelComplexity:0,smoothLandmarks:true,enableSegmentation:false,minDetectionConfidence:0.5,minTrackingConfidence:0.5});
      poseModel.onResults(results=>{
        const lm=results.poseLandmarks;
        if(!lm){poseLatest=null;document.getElementById('autoBodyStatus').textContent='Chưa thấy đủ cơ thể.';return}
        poseLatest=lm;
        const vis=(i)=>lm[i]&&((lm[i].visibility??0)>0.45);
        const leftShoulder=lm[11],rightShoulder=lm[12],leftHip=lm[23],rightHip=lm[24];
        const shoulders=vis(11)&&vis(12)&&Math.abs(leftShoulder.y-rightShoulder.y)<0.12;
        const torso=vis(11)&&vis(12)&&vis(23)&&vis(24)&&Math.abs(((leftShoulder.x+rightShoulder.x)/2)-((leftHip.x+rightHip.x)/2))<0.18;
        const hands=vis(15)&&vis(16)&&lm[15].x>0.02&&lm[15].x<0.98&&lm[16].x>0.02&&lm[16].x<0.98&&lm[15].y>0.03&&lm[15].y<0.98&&lm[16].y>0.03&&lm[16].y<0.98;
        const faceClear=vis(0)&&vis(15)&&vis(16)&&Math.abs(lm[15].x-lm[0].x)>0.045&&Math.abs(lm[16].x-lm[0].x)>0.045;
        setAutoMetric('autoPosture',torso);setAutoMetric('autoHands',hands);setAutoMetric('autoFace',faceClear);setAutoMetric('autoShoulders',shoulders);
        document.getElementById('bodyComplete').disabled=false;
        document.getElementById('autoBodyStatus').textContent='Đã nhận diện cơ thể. Bạn có thể bấm “Chấm điểm tự động”.';
      });
      poseReady=true;return true;
    }catch(e){
      document.getElementById('autoBodyStatus').textContent=e.message||'Không tải được mô hình.';
      return false;
    }finally{poseLoading=false}
  };
  const runPoseLoop=async()=>{
    if(poseLoop)return;poseLoop=true;
    while(streamLocal&&poseLoop){
      const v=document.getElementById('bodyCam');
      if(poseModel&&v&&v.readyState>=2){try{await poseModel.send({image:v})}catch(e){}}
      await new Promise(r=>setTimeout(r,250));
    }
  };
  const renderStep=()=>{
    const st=steps[stepIndex];
    document.getElementById('bodyStepTitle').textContent=st.title;
    document.getElementById('bodyStepDesc').textContent=st.desc;
    document.getElementById('bodyStepTip').textContent='Nhắc nhở: '+st.tip;
    document.getElementById('bodyStepCount').textContent=`Động tác ${stepIndex+1}/${steps.length}`;
    document.getElementById('bodyPrev').disabled=stepIndex===0;
  };
  renderStep();
  document.getElementById('bodyPrev').onclick=()=>{stepIndex=Math.max(0,stepIndex-1);renderStep()};
  document.getElementById('bodyNext').onclick=()=>{stepIndex=(stepIndex+1)%steps.length;renderStep()};
  document.getElementById('bodyCamStart').onclick=async()=>{
    try{
      document.getElementById('autoBodyStatus').textContent='Đang tải mô hình nhận diện…';
      const ready=await loadPoseModel();if(!ready)return;
      streamLocal=await navigator.mediaDevices.getUserMedia({video:{facingMode:'user'},audio:false});
      const v=document.getElementById('bodyCam');v.srcObject=streamLocal;v.classList.remove('hidden');
      document.getElementById('bodyCamPlaceholder').classList.add('hidden');
      document.getElementById('bodyCamStart').disabled=true;document.getElementById('bodyCamStop').disabled=false;
      runPoseLoop();
    }catch(e){document.getElementById('bodyCamMsg').textContent='Không mở được camera. Hãy cấp quyền camera qua HTTPS.'}
  };
  const stopBodyCam=()=>{
    poseLoop=false;
    if(streamLocal){streamLocal.getTracks().forEach(t=>t.stop());streamLocal=null}
    const v=document.getElementById('bodyCam');if(v){v.srcObject=null;v.classList.add('hidden')}
    document.getElementById('bodyCamPlaceholder').classList.remove('hidden');
    document.getElementById('bodyCamStart').disabled=false;document.getElementById('bodyCamStop').disabled=true;
  };
  document.getElementById('bodyCamStop').onclick=()=>{stopBodyCam();if(poseLatest)document.getElementById('bodyComplete').click()};
  document.getElementById('back').onclick=()=>{stopBodyCam();home()};
  document.getElementById('bodyReset').onclick=()=>{document.getElementById('bodyResult').classList.add('hidden');document.getElementById('bodyComplete').disabled=!poseLatest};
  document.getElementById('bodyComplete').onclick=()=>{
    if(!poseLatest)return;
    const lm=poseLatest,vis=(i)=>(lm[i]&&(lm[i].visibility??0)>0.45);
    const handFrame=vis(15)&&vis(16)&&[15,16].every(i=>lm[i].x>0.02&&lm[i].x<0.98&&lm[i].y>0.03&&lm[i].y<0.98);
    const noFace=vis(0)&&vis(15)&&vis(16)&&Math.hypot(lm[15].x-lm[0].x,lm[15].y-lm[0].y)>0.10&&Math.hypot(lm[16].x-lm[0].x,lm[16].y-lm[0].y)>0.10;
    const shoulders=vis(11)&&vis(12)&&Math.abs(lm[11].y-lm[12].y)<0.12;
    const upright=vis(11)&&vis(12)&&vis(23)&&vis(24)&&Math.abs(((lm[11].x+lm[12].x)/2)-((lm[23].x+lm[24].x)/2))<0.18;
    const symmetry=shoulders?Math.max(0,Math.min(100,Math.round(100-Math.abs(lm[11].y-lm[12].y)*500))):0;
    const pct=[noFace?100:35,handFrame?100:30,symmetry,upright?90:40,handFrame?80:45,shoulders?80:45,handFrame&&noFace?80:45];
    const labels=['Tay không che mặt','Tay xuất hiện đúng khung hình','Độ cân xứng hai bên vai','Tư thế đứng thẳng, ổn định','Cử chỉ tay phù hợp nội dung','Động tác tay tự nhiên','Phối hợp giữa hai tay'];
    const score=Math.round(pct.reduce((a,b)=>a+b,0)/pct.length);
    const res=document.getElementById('bodyResult');
    res.classList.remove('hidden');
    res.innerHTML=`<b>📊 ĐIỂM NGÔN NGỮ CƠ THỂ: ${score}/100</b><div class="metric-grid">${labels.map((label,i)=>`<div class="metric"><div class="metric-top"><span>${label}</span><span>${pct[i]}%</span></div><div class="meter"><span style="width:${pct[i]}%"></span></div></div>`).join('')}</div>`;
    let arr=JSON.parse(localStorage.getItem('ciceroResults')||'[]');
    arr.unshift({skill:'Luyện ngôn ngữ cơ thể',date:new Date().toLocaleString('vi-VN'),seconds:0,score,notes:labels.map((x,i)=>x+': '+pct[i]+'%').join('; ')});
    localStorage.setItem('ciceroResults',JSON.stringify(arr));
  };
}

function openSkill(i){
  stopTimer();
  if(questionPhaseTimer){clearInterval(questionPhaseTimer);questionPhaseTimer=null}
  isAnswerRound=false;
  cleanupPractice();
  activeSkill=i;
  if(i===0){renderBodyLanguageRoom();enhanceAllTools();return;}
  const s=skills[i];
  const randomPrompt=qs[Math.floor(Math.random()*qs.length)];
  seconds=0;sessionSeconds=0;recognitionText='';levelSamples=[];speechMarks=[];

  view.innerHTML=`
    <h1 class="hero">${s.name}</h1>
    <section class="content-area">
      <div class="panel">
        <button class="btn alt" id="back">← Quay lại kỹ năng</button>
        <div class="result">
          <b>🎯 Nhiệm vụ của bạn</b>
          <p>${s.task}</p>
          <p class="small-note">${s.steps.join(' · ')}</p>
          ${activeSkill===3?`<div class="reading-box"><b>🎲 Câu hỏi ngẫu nhiên</b><p id="randomQuestionText">${randomPrompt}</p><button type="button" class="btn alt" id="newRandomQuestion">🎲 Bốc câu hỏi khác</button></div>`:''}
        </div>
        ${activeSkill===2?`<div class="reading-box"><b>📖 Đoạn văn mẫu</b><textarea class="field" id="readingText" rows="3">Xin chào mọi người. Hôm nay, tôi muốn chia sẻ một ý tưởng nhỏ có thể tạo nên thay đổi tích cực. Khi chúng ta lắng nghe, suy nghĩ rõ ràng và nói bằng sự tự tin, thông điệp sẽ đến với người nghe tốt hơn.</textarea></div>`:''}
        <div class="result" style="display:flex;justify-content:space-between;align-items:center;gap:12px;margin:12px 0;background:#fff4c9;color:#806a32">
          <b>🏆 ĐIỂM TỔNG BUỔI LUYỆN</b>
          <strong id="currentScore" style="font-size:22px">Chưa chấm</strong>
        </div>
        <label for="topic"><b>Chủ đề hoặc dàn ý (không bắt buộc)</b></label>
        <textarea class="field" id="topic" rows="2" placeholder="Ghi nhanh các ý muốn trình bày..."></textarea>

        <div class="practice-layout">
          <div class="studio-card">
            <div class="studio-head"><div class="studio-icon">🎥</div><div><h2>Phòng luyện nói</h2><div class="small-note">Camera + micro · Tự kết thúc khi hết giờ</div></div></div>
            <div class="camera-frame">
              <div class="camera-placeholder" id="cameraPlaceholder"><span class="big">🎬</span><b>Sẵn sàng lên hình?</b><p>Chọn thời lượng rồi bấm bắt đầu.</p></div>
              <video id="cam" class="hidden" autoplay muted playsinline></video>
            </div>
            <div class="session-controls">
              <label for="duration"><b>Thời lượng (phút):</b></label>
              <input class="field" id="duration" type="number" min="0.25" max="60" step="0.25" value="2" style="width:110px;margin:0">
              <span id="livePill" class="live-pill hidden"><span class="live-dot"></span><span>ĐANG LUYỆN</span></span>
            </div>
            <div class="countdown" id="countdown">02:00</div>
            <div class="session-controls">
              <button class="btn" id="cameraBtn">Bắt đầu buổi luyện</button>
              <button class="btn alt" id="finishBtn" disabled>Kết thúc sớm</button>
            </div>
            <p id="camMsg" class="small-note">Bản ghi hình không được tải lên máy chủ.</p>
          </div>

          <div class="studio-card">
            <div class="studio-head"><div class="studio-icon">📈</div><div><h2>Phân tích trực tiếp</h2><div class="small-note">Tổng hợp khi kết thúc</div></div></div>
            <div class="metric-grid">
              <div class="metric"><div class="metric-top"><span>Tốc độ nói</span><span>🗣️</span></div><strong id="liveWpm">—</strong></div>
              <div class="metric"><div class="metric-top"><span>Từ nhận diện</span><span>📝</span></div><strong id="liveWords">0</strong></div>
              <div class="metric"><div class="metric-top"><span>Âm lượng</span><span>🎙️</span></div><strong id="liveVolume">—</strong></div>
              <div class="metric"><div class="metric-top"><span>Khoảng ngắt</span><span>🌊</span></div><strong id="livePauses">0</strong></div>
            </div>
            ${activeSkill===4?`
              <div class="reading-box" style="margin-top:14px">
                <label for="topicInput"><b>📚 Chủ đề / bài học</b></label>
                <input class="field" id="topicInput" type="text" placeholder="Ví dụ: Quang hợp ở thực vật...">
                <label for="questionPool"><b>🎲 Kho câu hỏi tự soạn (tùy chọn)</b></label>
                <textarea class="field" id="questionPool" rows="4" placeholder="Mỗi câu một dòng..."></textarea>
              </div>
            `:''}
          </div>
        </div>

        <div id="questionStage" class="studio-card hidden" style="margin-top:16px"></div>
        <div id="scoreResult" class="hidden"></div>
      </div>
    </section>
  `;

  document.getElementById('back').onclick=()=>{endPractice(false);home()};
  const rq=document.getElementById('newRandomQuestion');
  if(rq)rq.onclick=()=>{
    let q=qs[Math.floor(Math.random()*qs.length)];
    if(q===document.getElementById('randomQuestionText')?.textContent)q=qs[(qs.indexOf(q)+1)%qs.length];
    document.getElementById('randomQuestionText').textContent=q;
  };
  document.getElementById('duration').onchange=e=>{
    if(!stream){
      const n=Math.round(+e.target.value*60);
      if(n>0)document.getElementById('countdown').textContent=fmtTime(n);
    }
  };
  document.getElementById('cameraBtn').onclick=()=>startPractice(false);
  document.getElementById('finishBtn').onclick=()=>endPractice(true,'manual');
  enhanceAllTools();
}

function fmtTime(n){return String(Math.floor(n/60)).padStart(2,'0')+':'+String(n%60).padStart(2,'0')}
function countPauses(){let n=0;for(let k=1;k<speechMarks.length;k++)if(speechMarks[k]-speechMarks[k-1]>1500)n++;return n}

async function startPractice(answerRound=false){
  if(activeSkill===4&&!answerRound){
    const topic=document.getElementById('topicInput')?.value.trim();
    if(!topic){alert('Bạn hãy nhập chủ đề hoặc tên bài học trước khi bắt đầu nhé!');return}
  }
  const btn=document.getElementById('cameraBtn');btn.disabled=true;
  isAnswerRound=!!answerRound;
  try{
    if(!navigator.mediaDevices?.getUserMedia)throw new Error('Cần HTTPS và trình duyệt hỗ trợ camera.');
    stream=await navigator.mediaDevices.getUserMedia({audio:true,video:{facingMode:{ideal:'user'}}});
    const video=document.getElementById('cam');
    video.srcObject=stream;video.classList.remove('hidden');
    document.getElementById('cameraPlaceholder').classList.add('hidden');
    await video.play().catch(()=>{});

    if(!answerRound){recognitionText='';recognitionProcessed=0;levelSamples=[];speechMarks=[];sessionSeconds=0;presentationSeconds=0}
    const total=Math.round(+document.getElementById('duration').value*60);
    const baseSeconds=answerRound?presentationSeconds:0;
    sessionEndAt=Date.now()+total*1000;
    document.getElementById('countdown').textContent=fmtTime(total);
    document.getElementById('livePill').classList.remove('hidden');
    document.getElementById('finishBtn').disabled=false;
    btn.textContent='Đang luyện…';

    try{
      audioCtx=new(window.AudioContext||window.webkitAudioContext)();
      const src=audioCtx.createMediaStreamSource(stream);
      analyser=audioCtx.createAnalyser();analyser.fftSize=512;src.connect(analyser);
      const buf=new Uint8Array(analyser.fftSize);
      const sample=()=>{
        if(!analyser)return;
        analyser.getByteTimeDomainData(buf);
        let sum=0;for(let x of buf){let v=(x-128)/128;sum+=v*v}
        let rms=Math.sqrt(sum/buf.length);
        levelSamples.push(rms);if(levelSamples.length>1500)levelSamples.shift();
        const el=document.getElementById('liveVolume');if(el)el.textContent=Math.round(rms*100)+'%';
        levelLoop=requestAnimationFrame(sample);
      };
      sample();
    }catch(e){}

    const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
    if(SR){
      recognition=new SR();recognition.lang='vi-VN';recognition.continuous=true;recognition.interimResults=true;
      recognition.onresult=e=>{
        let finalText='';
        for(let k=Math.max(e.resultIndex,recognitionProcessed);k<e.results.length;k++){
          if(e.results[k].isFinal){finalText+=e.results[k][0].transcript+' ';speechMarks.push(Date.now())}
        }
        recognitionProcessed=e.results.length;
        if(finalText)recognitionText+=finalText;
        const words=(recognitionText.match(/[\p{L}\p{N}]+/gu)||[]).length;
        const el=document.getElementById('liveWords');if(el)el.textContent=words;
        const p=document.getElementById('livePauses');if(p)p.textContent=countPauses();
        const liveT=document.getElementById('ciceroLiveTranscript');if(liveT&&recognitionText.trim())liveT.textContent=recognitionText;
      };
      recognition.onend=()=>{if(stream&&recognition&&sessionInt){try{recognition.start()}catch(e){}}};
      try{recognition.start()}catch(e){}
    }

    sessionInt=setInterval(()=>{
      if(!stream)return;
      const left=Math.max(0,Math.ceil((sessionEndAt-Date.now())/1000));
      sessionSeconds=baseSeconds+Math.min(total,total-left);
      const cd=document.getElementById('countdown');if(cd)cd.textContent=fmtTime(left);
      const live=document.getElementById('liveWpm');
      if(live){
        const n=(recognitionText.match(/[\p{L}\p{N}]+/gu)||[]).length;
        live.textContent=n?Math.round(n/Math.max(sessionSeconds/60,1/60)):'—';
      }
      if(left<=0){sessionSeconds=baseSeconds+total;endPractice(true,answerRound?'answer-timeout':'timeout')}
    },250);
  }catch(e){
    cleanupPractice();
    const m=document.getElementById('camMsg');
    if(m)m.textContent='Không mở được camera/micro: '+e.message;
  }
}

function renderHistory(){
  const el=document.getElementById('history');if(!el)return;
  const arr=JSON.parse(localStorage.getItem('ciceroResults')||'[]');
  el.innerHTML=arr.length
    ?arr.slice(0,12).map(x=>`<div class="mini"><b>${escapeHtml(x.skill)}</b> · <small>${escapeHtml(x.date)}</small><p>Thời gian: ${Math.floor((x.seconds||0)/60)} phút ${(x.seconds||0)%60} giây${x.score!==undefined&&x.score!==null?' · Điểm: '+x.score+'/100':''}</p></div>`).join('')
    :'<p class="small-note">Chưa có buổi luyện tập nào được lưu.</p>';
}

function renderAccessiblePresentation(){
  stopTimer();
  if(questionPhaseTimer){clearInterval(questionPhaseTimer);questionPhaseTimer=null}
  cleanupPractice();
  view.classList.add('cicero-accessible-page');
  view.innerHTML=`
    <h1 class="hero">🦯 Thuyết trình tiếp cận</h1>
    <section class="cicero-upgrade-card">
      <h2>Không gian hỗ trợ người khiếm thị</h2>
      <p class="small-note">Hỗ trợ phóng to chữ, tương phản cao, đọc văn bản bằng giọng nói và teleprompter.</p>
      <div class="cicero-camera-tools">
        <button class="cicero-upgrade-btn" id="a11yBigger">A+ Phóng to chữ</button>
        <button class="cicero-upgrade-btn alt" id="a11yContrast">◐ Tương phản cao</button>
        <button class="cicero-upgrade-btn alt" id="a11ySpeak">🔊 Đọc hướng dẫn</button>
        <button class="cicero-upgrade-btn alt" id="a11yStop">Dừng đọc</button>
      </div>
    </section>
    <section class="cicero-upgrade-card">
      <h2>🗂️ Kịch bản &amp; Teleprompter</h2>
      <input id="a11yTitle" class="field" placeholder="Tên bài thuyết trình">
      <div class="cicero-access-workspace">
        <textarea id="a11yScript" placeholder="Nhập nội dung bài nói tại đây..."></textarea>
        <div id="a11yTeleprompter" class="teleprompter">Nội dung bài nói sẽ hiển thị ở đây.</div>
      </div>
      <div class="cicero-camera-tools" style="margin-top:12px">
        <button class="cicero-upgrade-btn" id="a11yReadScript">🔊 Đọc bài nói</button>
        <button class="cicero-upgrade-btn alt" id="a11ySaveScript">Lưu nội dung</button>
      </div>
    </section>
  `;
  let large=false,contrast=false;
  const speak=t=>{speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(t);u.lang='vi-VN';speechSynthesis.speak(u)};
  document.getElementById('a11yBigger').onclick=()=>{large=!large;view.classList.toggle('cicero-a11y-large',large)};
  document.getElementById('a11yContrast').onclick=()=>{contrast=!contrast;view.classList.toggle('cicero-high-contrast',contrast)};
  document.getElementById('a11ySpeak').onclick=()=>speak('Chào mừng bạn đến với chế độ thuyết trình tiếp cận của Cicero.');
  document.getElementById('a11yStop').onclick=()=>speechSynthesis.cancel();
  document.getElementById('a11yScript').oninput=e=>document.getElementById('a11yTeleprompter').textContent=e.target.value||'Nội dung bài nói sẽ hiển thị ở đây.';
  document.getElementById('a11yReadScript').onclick=()=>{const t=document.getElementById('a11yScript').value.trim();if(t)speak(t)};
  document.getElementById('a11ySaveScript').onclick=()=>{
    localStorage.setItem('ciceroAccessibleScript',JSON.stringify({title:document.getElementById('a11yTitle').value,script:document.getElementById('a11yScript').value}));
    alert('Đã lưu nội dung trên thiết bị.');
  };
  try{
    const s=JSON.parse(localStorage.getItem('ciceroAccessibleScript')||'{}');
    document.getElementById('a11yTitle').value=s.title||'';
    document.getElementById('a11yScript').value=s.script||'';
    if(s.script)document.getElementById('a11yTeleprompter').textContent=s.script;
  }catch(e){}
}

function addAnalyticsSection(){
  if(document.getElementById('ciceroAnalyticsCard'))return;
  const results=JSON.parse(localStorage.getItem('ciceroResults')||'[]');
  const scored=results.filter(x=>Number.isFinite(Number(x.score)));
  const avg=scored.length?Math.round(scored.reduce((a,x)=>a+Number(x.score),0)/scored.length):0;
  const best=scored.reduce((a,x)=>Math.max(a,Number(x.score)||0),0);
  const totalSec=results.reduce((a,x)=>a+Math.max(0,Number(x.seconds)||0),0);
  const sec=document.createElement('section');
  sec.id='ciceroAnalyticsCard';
  sec.className='cicero-upgrade-card';
  sec.style.marginTop='18px';
  sec.innerHTML=`
    <h2>📊 Bức tranh tiến bộ</h2>
    <div class="cicero-metric-grid">
      <div class="cicero-metric"><span>Điểm trung bình</span><b>${avg}/100</b></div>
      <div class="cicero-metric"><span>Điểm cao nhất</span><b>${best}/100</b></div>
      <div class="cicero-metric"><span>Tổng thời gian</span><b>${Math.floor(totalSec/60)} phút</b></div>
      <div class="cicero-metric"><span>Số buổi luyện</span><b>${results.length}</b></div>
    </div>
  `;
  view.appendChild(sec);
}

function addTeamComparison(){
  if(document.getElementById('teamComparePanel'))return;
  const safeRead=()=>{try{return JSON.parse(localStorage.getItem('ciceroTeamCompare')||'[]')}catch(e){return []}};
  const safeWrite=x=>localStorage.setItem('ciceroTeamCompare',JSON.stringify(x));
  const panel=document.createElement('section');
  panel.id='teamComparePanel';
  panel.className='team-compare';
  panel.innerHTML=`
    <h2>👥 Đánh giá và so sánh nhóm thuyết trình</h2>
    <div class="team-form-grid">
      <label>Tên thành viên<input id="teamName" placeholder="Tên người nói"></label>
      <label>Diễn đạt<input id="teamClarity" type="number" min="0" max="10" step=".5" value="7"></label>
      <label>Giọng nói<input id="teamVoice" type="number" min="0" max="10" step=".5" value="7"></label>
      <label>Cơ thể<input id="teamBody" type="number" min="0" max="10" step=".5" value="7"></label>
      <label>Tương tác<input id="teamEngage" type="number" min="0" max="10" step=".5" value="7"></label>
    </div>
    <div style="margin:12px 0">
      <button class="btn" id="teamAdd">＋ Thêm thành viên</button>
      <button class="btn alt" id="teamClear">Xóa bảng</button>
    </div>
    <div id="teamCompareRows"></div>
  `;
  view.appendChild(panel);
  const draw=()=>{
    const rows=safeRead();
    const host=panel.querySelector('#teamCompareRows');
    if(!rows.length){host.innerHTML='<p class="small-note">Chưa có thành viên nào.</p>';return}
    host.innerHTML=rows.map((r,i)=>{
      const avg=((r.clarity+r.voice+r.body+r.engage)/4).toFixed(1);
      return `<div class="team-person-row"><b>${i+1}. ${escapeHtml(r.name)}<div class="team-bar"><span style="width:${avg*10}%"></span></div></b><span>${r.clarity}</span><span>${r.voice}</span><span>${r.body}</span><span>${r.engage}</span><strong>${avg}</strong></div>`;
    }).join('');
  };
  panel.querySelector('#teamAdd').onclick=()=>{
    const name=panel.querySelector('#teamName').value.trim();
    if(!name){alert('Nhập tên thành viên trước nhé.');return}
    const val=id=>Number(panel.querySelector('#'+id).value);
    const rows=safeRead();
    rows.push({name,clarity:val('teamClarity'),voice:val('teamVoice'),body:val('teamBody'),engage:val('teamEngage')});
    safeWrite(rows);panel.querySelector('#teamName').value='';draw();
  };
  panel.querySelector('#teamClear').onclick=()=>{safeWrite([]);draw()};
  draw();
}

function enhanceAllTools(){
  document.querySelectorAll('#view .camera-frame').forEach(frame=>{
    const video=frame.querySelector('video');
    if(!video||frame.dataset.enhanced==='1')return;
    frame.dataset.enhanced='1';
    const tools=document.createElement('div');
    tools.className='cicero-camera-global';
    const select=document.createElement('select');
    ['0.5','0.75','1','1.25','1.5','2'].forEach(v=>{
      const o=document.createElement('option');o.value=v;o.textContent=v+'×';if(v==='1')o.selected=true;select.appendChild(o);
    });
    const label=document.createElement('label');label.textContent='Zoom camera ';label.appendChild(select);
    const full=document.createElement('button');full.type='button';full.textContent='⛶ Toàn màn hình';
    tools.append(label,full);
    frame.insertAdjacentElement('afterend',tools);
    select.onchange=()=>{
      const z=Number(select.value);
      const mirror=(video.id==='cam'||video.id==='bodyCam')?'scaleX(-1) ':'';
      video.style.transform=`${mirror}scale(${z})`;
    };
    full.onclick=()=>frame.classList.toggle('cicero-camera-full');
  });

  if(document.getElementById('cam')&&!document.getElementById('ciceroLiveTranscript')){
    const box=document.createElement('div');
    box.className='cicero-upgrade-card';
    box.innerHTML='<h3>📝 Nội dung lời nói được nhận diện</h3><div id="ciceroLiveTranscript" class="cicero-transcript">Lời nói sẽ hiện ở đây khi trình duyệt nhận diện giọng nói.</div>';
    view.querySelector('.panel')?.appendChild(box);
  }
}

function page(name){
  stopTimer();
  if(questionPhaseTimer){clearInterval(questionPhaseTimer);questionPhaseTimer=null}
  cleanupPractice();
  view.classList.remove('cicero-accessible-page','cicero-a11y-large','cicero-high-contrast');

  if(name==='Luyện tập'){home();return}
  if(name==='Thuyết trình tiếp cận'){renderAccessiblePresentation();return}

  const pages={
    'Cá nhân':`<h1 class="hero">Hồ sơ cá nhân</h1><div class="content-area panel"><h2>🌷 Góc của bạn</h2><label>Tên hiển thị</label><input class="field" id="username" placeholder="Nhập tên của bạn"><label>Mục tiêu luyện tập</label><select class="field" id="goal"><option>Tự tin nói trước lớp</option><option>Diễn đạt rõ ràng</option><option>Luyện giọng nói</option><option>Ứng biến khi được hỏi</option></select><button class="btn" id="saveProfile">Lưu hồ sơ</button><div id="profileMsg" class="small-note"></div><h3>Kết quả gần đây</h3><div id="history"></div></div>`,
    'Kiến thức':`<h1 class="hero">Kiến thức thuyết trình</h1><div class="content-area panel"><h2>📚 Bí quyết nói tự tin</h2><div class="activity-grid"><div class="mini"><h3>1. Mở đầu</h3><p>Chào người nghe, nêu chủ đề và đặt một câu hỏi gợi tò mò.</p></div><div class="mini"><h3>2. Triển khai</h3><p>Mỗi ý chính nên có giải thích và ví dụ cụ thể.</p></div><div class="mini"><h3>3. Giọng nói</h3><p>Nói vừa đủ nghe, ngắt nghỉ ở dấu câu và nhấn từ khóa.</p></div><div class="mini"><h3>4. Kết thúc</h3><p>Tóm tắt thông điệp và cảm ơn người nghe.</p></div></div><div class="result"><b>Công thức dễ nhớ:</b> Mở đầu → 2–3 ý chính → Ví dụ → Kết luận</div></div>`,
    'Đánh giá':`<h1 class="hero">Đánh giá tiến bộ</h1><div class="content-area panel"><h2>📈 Nhật ký luyện tập</h2><div id="history"></div><button class="btn alt" id="clearHistory">Xóa lịch sử luyện tập</button></div>`,
    'Bảng xếp hạng':`<h1 class="hero">Bảng xếp hạng</h1><div class="content-area panel"><h2>🏆 Đấu trường Cicero</h2><div class="badge-count">🏅 Huy hiệu chăm chỉ: <span id="leaderBadges">${getBadges()}</span></div><div id="leaderboardRows"></div></div>`,
    'Đổi quà':`<h1 class="hero">Đổi quà</h1><div class="content-area panel"><h2>🎁 Cửa hàng phần thưởng</h2><div class="badge-count">🏅 Huy hiệu chăm chỉ: <span id="rewardBadges">${getBadges()}</span></div><div id="rewardMsg" class="result">Chọn nhân vật để đổi huy hiệu.</div><div class="activity-grid" id="rewardGrid"></div></div>`,
    'Góp ý':`<h1 class="hero">💌 Góp ý</h1><div class="content-area panel"><h2>Đánh giá và gửi phản hồi</h2><form id="feedbackForm"><label>Tên của bạn</label><input id="feedbackName" class="field" placeholder="Tên hoặc để trống"><label>Loại góp ý</label><select id="feedbackType" class="field"><option>Báo lỗi</option><option>Đề xuất tính năng</option><option>Góp ý nội dung</option><option>Chia sẻ cảm nhận</option></select><label>Nội dung</label><textarea id="feedbackMessage" class="field" rows="4" placeholder="Nhập góp ý..."></textarea><button class="btn" type="submit">✉️ Gửi góp ý</button><p id="feedbackStatus" class="small-note"></p></form><div id="publicFeedbackList" class="feedback-list"></div></div>`,
    'Trợ lý ảo':`<h1 class="hero">Trợ lý ảo Cicero</h1><div class="content-area panel"><h2>💬 Trò chuyện cùng Cicero AI</h2><div id="aiChatWindow" style="height:280px;overflow:auto;background:#f7ffff;border:1px solid #bfe7e5;border-radius:14px;padding:12px;margin:10px 0"></div><textarea id="aiQuestion" class="field" rows="2" placeholder="Nhập câu hỏi..."></textarea><button class="btn" id="askCicero">Gửi câu hỏi ✨</button><button class="btn alt" id="clearAiChat">Xóa lịch sử</button><p id="aiStatus" class="small-note"></p></div>`,
    'Nhân vật':`<h1 class="hero">20 người bạn động vật</h1><div class="content-area panel"><h2>🐾 Bộ sưu tập Cicero</h2><div class="animal-grid" id="animalGrid"></div><div id="characterMsg" class="result">Chọn nhân vật bạn thích.</div></div>`,
    'Bạn bè':`<h1 class="hero">Bạn bè</h1><div class="content-area panel"><h2>🔗 Chia sẻ liên kết Cicero</h2><div class="share-link"><input id="shareUrl" class="field" readonly><button class="btn" id="copyShareUrl">Sao chép liên kết</button></div><p id="shareMsg" class="small-note"></p></div>`,
    'Thi đấu':`<h1 class="hero">Đấu trường hùng biện</h1><div class="content-area panel"><h2>🎤 Thử thách 30 giây</h2><div id="question" class="question">${qs[questionIndex]}</div><div class="timer" id="challengeTimer">00:30</div><button class="btn" id="startChallenge">Bắt đầu 30 giây</button><button class="btn alt" id="nextQuestion">Câu hỏi khác</button></div>`,
    'Tài khoản':`<h1 class="hero">Tài khoản Cicero</h1><div class="content-area panel"><h2>🌿 Đăng ký hoặc đăng nhập</h2><label>Email</label><input class="field" id="accountEmail" type="email" placeholder="ban@example.com"><label>Tên hiển thị</label><input class="field" id="accountName" placeholder="Tên của bạn"><label>Mật khẩu</label><input class="field" id="accountPass" type="password" placeholder="Ít nhất 6 ký tự"><div class="session-controls"><button class="btn" id="registerAccount">Đăng ký</button><button class="btn alt" id="loginAccount">Đăng nhập</button><button class="btn alt" id="logoutAccount">Đăng xuất</button></div><div id="accountMsg" class="result">${ciceroCloudUser?'Đang đăng nhập: '+escapeHtml(ciceroCloudUser.email):'Chưa đăng nhập.'}</div></div>`
  };

  view.innerHTML=pages[name]||pages['Luyện tập'];

  if(name==='Cá nhân'){
    const p=JSON.parse(localStorage.getItem('ciceroProfile')||'{}');
    document.getElementById('username').value=p.name||'';
    document.getElementById('goal').value=p.goal||'Tự tin nói trước lớp';
    document.getElementById('saveProfile').onclick=()=>{
      const saved={name:document.getElementById('username').value.trim(),goal:document.getElementById('goal').value};
      localStorage.setItem('ciceroProfile',JSON.stringify(saved));
      document.getElementById('profileMsg').textContent='Đã lưu hồ sơ trên thiết bị.';
    };
    renderHistory();
  }
  if(name==='Đánh giá'){
    renderHistory();
    document.getElementById('clearHistory').onclick=()=>{localStorage.removeItem('ciceroResults');renderHistory()};
    addAnalyticsSection();
    addTeamComparison();
  }
  if(name==='Bảng xếp hạng'){
    let board=[];try{board=JSON.parse(localStorage.getItem('ciceroLocalBoard')||'[]')}catch(e){}
    board.sort((a,b)=>b.score-a.score);
    document.getElementById('leaderboardRows').innerHTML=board.length
      ?board.map((x,i)=>`<div class="mini"><b>#${i+1} ${escapeHtml(x.name)}</b> — <strong>${x.score} điểm</strong></div>`).join('')
      :'<p class="small-note">Chưa có dữ liệu điểm.</p>';
  }
  if(name==='Đổi quà'){
    const grid=document.getElementById('rewardGrid');
    const owned=JSON.parse(localStorage.getItem('ciceroRewards')||'[]');
    grid.innerHTML=critters.slice(5).map((c,idx)=>{
      const id=idx===0?'owl':'char'+(idx+5);
      const cost=(idx+1)*10;
      const isOwn=owned.includes(id);
      return `<div class="mini"><h3>${c[0]} ${c[1]}</h3><p class="small-note">${cost} huy hiệu</p><button class="btn ${isOwn?'alt':''}" data-reward="${id}" data-cost="${cost}" data-label="${c[1]}" ${isOwn?'disabled':''}>${isOwn?'Đã sở hữu ✓':'Đổi · '+cost+' 🏅'}</button></div>`;
    }).join('');
    grid.querySelectorAll('[data-reward]').forEach(b=>{
      b.onclick=()=>{
        const id=b.dataset.reward,cost=Number(b.dataset.cost),label=b.dataset.label;
        let list=JSON.parse(localStorage.getItem('ciceroRewards')||'[]');
        if(list.includes(id))return;
        if(getBadges()<cost){document.getElementById('rewardMsg').textContent=`Cần ${cost} huy hiệu, bạn đang có ${getBadges()}.`;return}
        setBadges(getBadges()-cost);list.push(id);localStorage.setItem('ciceroRewards',JSON.stringify(list));
        document.getElementById('rewardBadges').textContent=getBadges();
        b.textContent='Đã sở hữu ✓';b.disabled=true;
        document.getElementById('rewardMsg').textContent=`🎉 Đã mở khóa ${label}!`;
      };
    });
  }
  if(name==='Nhân vật'){
    const owned=JSON.parse(localStorage.getItem('ciceroRewards')||'[]');
    const savedPet=Number(localStorage.getItem('ciceroCharacter')||0);
    document.getElementById('animalGrid').innerHTML=critters.map((a,i)=>{
      const unlocked=i<5||owned.includes(i===5?'owl':'char'+i);
      return `<button class="animal-card ${unlocked?'':'locked'} ${savedPet===i?'selected':''}" data-animal="${i}"><span class="animal">${a[0]}</span><b>${a[1]}</b><div class="small-note">${unlocked?'Chọn':'🔒 Khóa'}</div></button>`;
    }).join('');
    document.querySelectorAll('[data-animal]').forEach(b=>{
      b.onclick=()=>{
        const i=+b.dataset.animal;
        const unlocked=i<5||owned.includes(i===5?'owl':'char'+i);
        if(!unlocked){document.getElementById('characterMsg').textContent='Nhân vật này đang khóa.';return}
        localStorage.setItem('ciceroCharacter',String(i));
        document.querySelectorAll('.animal-card').forEach(x=>x.classList.remove('selected'));
        b.classList.add('selected');
        document.getElementById('characterMsg').textContent='Đã chọn '+critters[i][1]+' làm bạn đồng hành ✨';
      };
    });
  }
  if(name==='Bạn bè'){
    const inp=document.getElementById('shareUrl');inp.value=location.href;
    document.getElementById('copyShareUrl').onclick=async()=>{
      try{await navigator.clipboard.writeText(inp.value)}catch(e){}
      document.getElementById('shareMsg').textContent='Đã sao chép liên kết.';
    };
  }
  if(name==='Thi đấu'){
    document.getElementById('nextQuestion').onclick=()=>{questionIndex=(questionIndex+1)%qs.length;document.getElementById('question').textContent=qs[questionIndex]};
    document.getElementById('startChallenge').onclick=()=>{
      let left=30;document.getElementById('challengeTimer').textContent='00:30';
      const id=setInterval(()=>{left--;document.getElementById('challengeTimer').textContent='00:'+String(left).padStart(2,'0');if(left<=0){clearInterval(id);document.getElementById('challengeTimer').textContent='Hết giờ!'}},1000);
    };
  }
  if(name==='Góp ý'){
    const form=document.getElementById('feedbackForm');
    const list=document.getElementById('publicFeedbackList');
    const loadFb=async()=>{
      if(!ciceroSupabase)return;
      const {data}=await ciceroSupabase.from('cicero_feedback').select('display_name,feedback_type,message,created_at').order('created_at',{ascending:false}).limit(30);
      list.innerHTML=(data||[]).map(x=>`<div class="feedback-item"><b>${escapeHtml(x.display_name||'Ẩn danh')}</b> · <small>${escapeHtml(x.feedback_type||'')}</small><p style="margin:4px 0">${escapeHtml(x.message||'')}</p></div>`).join('');
    };
    loadFb();
    form.onsubmit=async e=>{
      e.preventDefault();
      const msg=document.getElementById('feedbackMessage').value.trim();
      if(!msg)return;
      const {error}=await ciceroSupabase.from('cicero_feedback').insert({display_name:document.getElementById('feedbackName').value.trim()||'Ẩn danh',feedback_type:document.getElementById('feedbackType').value,rating:5,message:msg});
      document.getElementById('feedbackStatus').textContent=error?'Chưa gửi được: '+error.message:'Đã gửi góp ý!';
      if(!error){form.reset();loadFb()}
    };
  }
  if(name==='Trợ lý ảo'){
    const win=document.getElementById('aiChatWindow'),inp=document.getElementById('aiQuestion'),st=document.getElementById('aiStatus');
    const key='ciceroAiHistory_v1';
    const getH=()=>{try{return JSON.parse(localStorage.getItem(key)||'[]')}catch(e){return []}};
    const paint=()=>{win.innerHTML=getH().map(m=>`<div style="margin:8px 0;text-align:${m.role==='user'?'right':'left'}"><span style="display:inline-block;padding:9px 13px;border-radius:14px;background:${m.role==='user'?'#d9fff0':'#fff2bd'}">${escapeHtml(m.text)}</span></div>`).join('');win.scrollTop=win.scrollHeight};
    paint();
    document.getElementById('askCicero').onclick=async()=>{
      const q=inp.value.trim();if(!q)return;
      const h=getH();h.push({role:'user',text:q});localStorage.setItem(key,JSON.stringify(h));inp.value='';paint();st.textContent='Đang gửi...';
      try{
        const session=(await ciceroSupabase.auth.getSession()).data.session;
        const res=await fetch(CICERO_SUPABASE_URL+'/functions/v1/cicero-ai',{method:'POST',headers:{'Content-Type':'application/json','apikey':CICERO_SUPABASE_KEY,'Authorization':'Bearer '+(session?.access_token||CICERO_SUPABASE_KEY)},body:JSON.stringify({message:q})});
        const data=await res.json();
        const ans=data.reply||data.answer||data.text||'Chưa có phản hồi.';
        h.push({role:'assistant',text:ans});localStorage.setItem(key,JSON.stringify(h));paint();st.textContent='Đã trả lời.';
      }catch(e){st.textContent='Lỗi kết nối AI: '+e.message}
    };
    document.getElementById('clearAiChat').onclick=()=>{localStorage.removeItem(key);paint()};
  }
  if(name==='Tài khoản'){
    const msg=document.getElementById('accountMsg');
    const act=async register=>{
      const email=document.getElementById('accountEmail').value.trim();
      const name=document.getElementById('accountName').value.trim();
      const password=document.getElementById('accountPass').value;
      if(!email||password.length<6){msg.textContent='Nhập email và mật khẩu ít nhất 6 ký tự.';return}
      const res=register
        ?await ciceroSupabase.auth.signUp({email,password,options:{data:{display_name:name||email.split('@')[0]}}})
        :await ciceroSupabase.auth.signInWithPassword({email,password});
      if(res.error){msg.textContent='Lỗi: '+res.error.message;return}
      if(res.data.user){
        ciceroSetCloudUser(res.data.user);
        localStorage.setItem('ciceroProfile',JSON.stringify({name:name||res.data.user.user_metadata?.display_name||email.split('@')[0],email,loggedIn:true}));
      }
      msg.textContent=register?'Đăng ký thành công!':'Đăng nhập thành công!';
    };
    document.getElementById('registerAccount').onclick=()=>act(true);
    document.getElementById('loginAccount').onclick=()=>act(false);
    document.getElementById('logoutAccount').onclick=async()=>{await ciceroSupabase?.auth.signOut();ciceroSetCloudUser(null);msg.textContent='Đã đăng xuất.'};
  }
}

// Sidebar collapsible groups & mobile toggle
document.querySelectorAll('.nav-group-title').forEach(title=>{
  title.addEventListener('click',()=>title.parentElement.classList.toggle('is-collapsed'));
});
const asideEl=document.querySelector('.cicero-sidebar');
const toggleBtn=document.querySelector('.mobile-menu-toggle');
if(toggleBtn&&asideEl){
  toggleBtn.onclick=()=>{
    const open=asideEl.classList.toggle('menu-open');
    toggleBtn.setAttribute('aria-expanded',String(open));
    toggleBtn.textContent=open?'✕':'☰';
  };
}

// Global accessibility controls
document.getElementById('ciceroGlobalText').onclick=function(){
  const on=document.body.classList.toggle('cicero-global-large');
  this.setAttribute('aria-pressed',String(on));
};
document.getElementById('ciceroGlobalContrast').onclick=function(){
  const on=document.body.classList.toggle('cicero-global-contrast');
  this.setAttribute('aria-pressed',String(on));
};
document.getElementById('ciceroGlobalRead').onclick=()=>{
  const txt=view.innerText||'';
  if(txt&&'speechSynthesis'in window){
    speechSynthesis.cancel();
    const u=new SpeechSynthesisUtterance(txt.slice(0,5000));
    u.lang='vi-VN';speechSynthesis.speak(u);
  }
};
document.getElementById('ciceroGlobalStop').onclick=()=>speechSynthesis.cancel();

// Bind navigation
document.querySelectorAll('[data-page]').forEach(el=>{
  el.addEventListener('click',()=>{
    document.querySelectorAll('[data-page]').forEach(x=>x.classList.remove('active'));
    el.classList.add('active');
    page(el.dataset.page);
    if(asideEl)asideEl.classList.remove('menu-open');
  });
});

home();
</script>
</body>
</html>
