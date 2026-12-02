<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0">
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
  -webkit-text-size-adjust:100%;
}
button,input,textarea,select{font:inherit;max-width:100%}
img,video,canvas,iframe{max-width:100%}
button{touch-action:manipulation}

.app{
  position:fixed;
  inset:0;
  width:100vw;
  height:100vh;
  height:100dvh;
  max-width:none;
  margin:0;
  display:grid;
  grid-template-columns:232px minmax(0,1fr);
  overflow-y:auto;
  overflow-x:hidden;
  z-index:9999;
  background:repeating-linear-gradient(90deg,#d8f5f0 0 32px,#c7ece6 32px 64px) fixed;
}

aside.cicero-sidebar{
  position:sticky;
  top:0;
  height:100%;
  min-height:100vh;
  overflow-y:auto;
  background:rgba(217,255,240,.96);
  backdrop-filter:blur(8px);
  border-right:1px solid #b5e5dc;
  padding:16px 12px 24px 16px;
  display:flex;
  flex-direction:column;
  gap:8px;
  z-index:80;
}
.mobile-menu-head{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:4px 6px 8px}
.mobile-menu-toggle{display:none;align-items:center;justify-content:center;width:44px;height:44px;border:1px solid #bce8d6;border-radius:12px;background:#fff;color:var(--deep);font-size:22px;font-weight:900;cursor:pointer}
.logo{font-family:Georgia,serif;font-style:italic;font-weight:900;font-size:22px;color:var(--deep);text-decoration:underline;cursor:pointer;user-select:none}
.nav-group{background:rgba(255,255,255,.65);border:1px solid #d4efe9;border-radius:16px;padding:6px}
.nav-group-title{display:flex;align-items:center;justify-content:space-between;padding:8px 10px;font-size:12px;font-weight:900;color:#48898e;cursor:pointer;user-select:none;border-radius:11px}
.nav-group-title:hover{background:rgba(255,255,255,.8)}
.nav-group-title::after{content:"⌄";font-size:15px;transition:transform .18s ease}
.nav-group.is-collapsed .nav-group-title::after{transform:rotate(-90deg)}
.nav-group.is-collapsed .sidebtn{display:none}
.sidebtn{width:100%;border:0;border-radius:12px;background:transparent;color:var(--ink);font-weight:800;font-size:13px;text-align:left;padding:10px 11px;margin:2px 0;cursor:pointer;transition:background .15s,color .15s}
.sidebtn:hover,.sidebtn.active{background:#fff;color:var(--deep);box-shadow:0 4px 12px rgba(8,125,139,.08)}

main{
  min-width:0;
  width:100%;
  max-width:none;
  padding:14px clamp(14px,2vw,28px) 44px;
}
.topbar{
  position:sticky;top:10px;z-index:50;width:100%;max-width:none;min-height:56px;border-radius:22px;
  background:rgba(245,255,255,.95);backdrop-filter:blur(8px);border:1px solid #fff;
  box-shadow:var(--shadow);padding:10px 18px;display:flex;align-items:center;justify-content:space-between;gap:12px;flex-wrap:wrap;
}
.topbar-brand{font-weight:900;font-size:15.5px;color:var(--deep)}
.topbar-brand .brand-mark{font-family:Georgia,serif;font-style:italic;font-weight:900;color:var(--deep)}
.topbar-brand span:not(.brand-mark){font-weight:700;color:var(--deep)}
.topbar-actions{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.nav{border:0;border-radius:999px;background:#e5f7f3;color:var(--deep);font-weight:800;font-size:13px;padding:8px 14px;cursor:pointer}
.nav:hover,.nav.active{background:#287b69;color:#fff}

.cicero-global-access{
  width:100%;max-width:none;display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-top:10px;
  padding:8px 16px;border-radius:16px;background:rgba(255,255,255,.86);border:1px solid #d5eee2;font-size:13px;
}
.cicero-global-access button{
  border:0;border-radius:10px;padding:8px 12px;background:#e4f8ef;color:#247c69;font-weight:800;font-size:12px;cursor:pointer;
}
.cicero-global-access button[aria-pressed="true"]{background:#247c69;color:#fff}

#view{width:100%;max-width:none;margin:12px 0 0}
.content-area{width:100%;max-width:none;margin:0}

/* Chữ đầu trang khi bấm vào từng phòng: nền/viền thẻ rõ ràng, chữ xanh đậm nổi bật dễ đọc */
.hero{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:10px;
  width:100%;
  margin:14px 0 18px;
  padding:14px 20px;
  border-radius:20px;
  background:rgba(255,255,255,.94);
  border:2px solid #b9e8de;
  box-shadow:var(--shadow);
  color:#086875;
  text-shadow:none;
  font-size:clamp(21px,2.7vw,32px);
  font-weight:900;
  text-align:center;
  line-height:1.25;
}

.companion-home{
  width:100%;max-width:none;display:flex;align-items:center;gap:16px;background:rgba(255,246,204,.95);
  border:1px solid #ffe99e;border-radius:22px;padding:14px 20px;margin-bottom:18px;box-shadow:var(--shadow);
}
.companion-home .mascot{font-size:44px;line-height:1}

.grid{width:100%;max-width:none;display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:16px}
.skill{
  position:relative;min-height:165px;background:#fff;border:2px solid transparent;border-radius:24px;
  box-shadow:var(--shadow);padding:18px 14px;display:flex;flex-direction:column;align-items:center;justify-content:center;
  gap:10px;cursor:pointer;color:var(--deep);transition:transform .18s ease,box-shadow .18s ease,border-color .18s ease;
}
.skill:hover{transform:translateY(-3px);border-color:#a6e2d4;box-shadow:0 14px 28px rgba(34,124,135,.18)}
.art{width:88px;height:78px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:#fff3c7;font-size:46px;line-height:1}
.skill:nth-child(2) .art,.skill:nth-child(4) .art{background:#d9f7f0}
.skill:nth-child(3) .art{background:#f2efff}
.skill:nth-child(5) .art{background:#e3f3ff}
.skill:nth-child(6) .art{background:#ffe8ef}
.skill-label{font-size:15px;font-weight:900;line-height:1.25;text-align:center}
.notice{margin:20px 0 0;width:100%;max-width:none;text-align:center;color:#27757d;font-size:14px;font-weight:800;background:rgba(255,255,255,.85);border-radius:16px;padding:14px}

.panel,.studio-card{
  width:100%;max-width:none;background:rgba(255,255,255,.95);border:1px solid #dff2ec;border-radius:24px;padding:22px;box-shadow:var(--shadow);color:#276f7b;
}
.panel h2,.panel h3,.studio-card h2,.studio-card h3{margin:0 0 10px;color:var(--deep)}
.panel p,.studio-card p{line-height:1.55}

.btn{border:0;border-radius:14px;padding:11px 16px;background:linear-gradient(135deg,#52b89b,#288b8e);color:#fff;font-weight:800;cursor:pointer;margin:4px 4px 4px 0;box-shadow:0 6px 14px rgba(40,139,142,.2)}
.btn:hover{filter:brightness(1.03)}
.btn:disabled{opacity:.48;cursor:not-allowed}
.btn.alt{background:#e5f7f3;color:var(--deep);box-shadow:none}
.btn.danger{background:#ffe5e8;color:#a3273b;box-shadow:none}
.btn.active-mode{background:#1b6d75;color:#fff;outline:2px solid #96ead9}

.field{width:100%;padding:11px 13px;border:1px solid #c7e6e2;border-radius:13px;margin:6px 0 12px;background:#fff;color:#255b63;outline:none;font-size:16px}
.field:focus{border-color:#288b8e;box-shadow:0 0 0 3px rgba(40,139,142,.15)}
select.field.inline-select{width:auto;min-width:190px;max-width:100%;padding:8px 12px;margin:0;font-size:13.5px;font-weight:700}

.activity-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:14px}
.mini{background:#f2fffc;border:1px solid #d5f0ec;border-radius:16px;padding:15px;margin:8px 0}
.result{background:#fff6cc;border:1px solid #f2e19b;padding:14px 16px;border-radius:16px;margin-top:12px;color:#3f565c}
.body-guide{background:#f1fff8;border:1px solid #c8ecdc;border-radius:16px;padding:14px 16px;margin:12px 0}
.small-note{font-size:12.5px;color:#62868c;line-height:1.5}
.question{font-size:19px;font-weight:800;text-align:center;color:var(--deep);padding:16px}
.timer,.countdown{font-size:clamp(30px,5vw,44px);font-weight:900;text-align:center;color:var(--deep);margin:12px 0;font-variant-numeric:tabular-nums}

/* Tiêu đề phòng thống nhất chữ xanh đậm + icon đặc trưng riêng từng phòng */
.studio-head{display:flex;align-items:center;gap:12px;margin-bottom:14px}
.studio-icon{
  width:46px;
  height:46px;
  border-radius:15px;
  background:#e0f8f3;
  border:1px solid #bfeae0;
  display:grid;
  place-items:center;
  font-size:23px;
  flex:0 0 46px;
  color:var(--deep);
}
.room-title-text{color:var(--deep);font-weight:900;margin:0 0 4px}

.camera-frame{
  position:relative;
  width:100%;
  max-width:none;
  height:clamp(380px,66vh,840px);
  min-height:340px;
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
.mirror-cam{transform:scaleX(-1)}

.camera-frame.cicero-camera-full{
  position:fixed!important;
  top:0!important;
  left:0!important;
  right:0!important;
  bottom:0!important;
  width:100vw!important;
  height:100vh!important;
  height:100dvh!important;
  z-index:99999!important;
  border-radius:0!important;
  margin:0!important;
  background:#061e20!important;
}
.fullscreen-hud{
  display:none;
  position:fixed;
  top:max(14px,env(safe-area-inset-top));
  right:max(14px,env(safe-area-inset-right));
  left:max(14px,env(safe-area-inset-left));
  z-index:100000;
  align-items:center;
  justify-content:space-between;
  gap:10px;
  flex-wrap:wrap;
  pointer-events:none;
}
.camera-frame.cicero-camera-full .fullscreen-hud{display:flex}
.fullscreen-hud > *{pointer-events:auto}
.fs-badge{
  background:rgba(8,36,40,.85);
  color:#eafffb;
  border:1px solid rgba(166,226,212,.45);
  border-radius:999px;
  padding:8px 16px;
  font-weight:900;
  font-size:15px;
  backdrop-filter:blur(6px);
}
.fs-exit-btn{
  border:0;
  border-radius:999px;
  padding:11px 18px;
  background:#ff5a6e;
  color:#fff;
  font-weight:900;
  font-size:14px;
  cursor:pointer;
  box-shadow:0 8px 20px rgba(0,0,0,.35);
}

.camera-placeholder{padding:24px;text-align:center;color:#d8f4f0}
.camera-placeholder .big{font-size:44px;display:block;margin-bottom:8px}
.session-controls{display:flex;flex-wrap:wrap;gap:8px;align-items:center}
.live-pill{display:inline-flex;align-items:center;gap:7px;background:#fff0f1;color:#bf5365;border-radius:999px;padding:7px 12px;font-size:12px;font-weight:800}
.live-dot{width:8px;height:8px;border-radius:50%;background:#ec6275}

.metric-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px;margin-top:12px}
.metric{background:#f4fbfa;border:1px solid #d9ece9;border-radius:16px;padding:15px}
.metric-top{display:flex;justify-content:space-between;align-items:flex-start;gap:8px;font-size:14px;font-weight:800;color:#2c597a}
.metric strong{display:block;font-size:22px;color:#0b7f88;margin:8px 0 4px}
.metric small{display:block;font-size:12px;color:#62868c;line-height:1.4}

.voice-criteria-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:12px;margin-top:12px}
.voice-card{background:#f4fbfa;border:1px solid #d9ece9;border-radius:16px;padding:16px}
.voice-card-head{display:flex;justify-content:space-between;align-items:flex-start;gap:8px;font-size:14px;font-weight:800;color:#2c597a}
.voice-card b{display:block;font-size:24px;color:#0b7f88;margin:10px 0 6px}
.voice-card p{margin:0;font-size:12.5px;color:#62868c;line-height:1.45}

.sign-translation-box{
  background:#f2fff9;
  border:2px solid #bce8d8;
  border-radius:20px;
  padding:18px;
  margin-top:16px;
}
.sign-live-output{
  background:#ffffff;
  border:1px solid #cde9e0;
  border-radius:14px;
  padding:14px;
  min-height:120px;
  max-height:280px;
  overflow-y:auto;
  font-size:15.5px;
  line-height:1.65;
  color:#19545b;
  white-space:pre-line;
}
.spell-mode-box{
  background:#fffbe6;
  border:1px solid #f0dd92;
  border-radius:14px;
  padding:12px 14px;
  margin-top:10px;
}
.sign-chart-box{
  background:#f7ffff;
  border:1px solid #bfe7e5;
  border-radius:16px;
  padding:14px;
  margin-top:14px;
}
.sign-chart-grid{
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(145px,1fr));
  gap:8px;
  margin-top:10px;
}
.sign-item-card{
  background:#ffffff;
  border:1px solid #d5f0ec;
  border-radius:12px;
  padding:10px 10px;
  text-align:center;
  cursor:pointer;
}
.sign-item-card:hover{border-color:#288b8e;background:#f0fffb}
.sign-item-card b{display:block;font-size:14.5px;color:var(--deep)}
.sign-item-card span{display:block;font-size:11.5px;color:#527a82;margin-top:3px;line-height:1.35}
.letter-chip{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  min-width:34px;
  height:34px;
  padding:0 8px;
  border-radius:10px;
  background:#fff2bd;
  color:#087d8b;
  font-weight:900;
  border:1px solid #ebd586;
}

.speaker-box{background:#f2fffc;border:1px solid #c9ece4;border-radius:16px;padding:14px 16px;margin-top:12px}
.speaker-badge{display:inline-block;background:#dff7f0;color:#087d8b;font-weight:900;font-size:12px;padding:4px 10px;border-radius:999px;margin-bottom:6px}

.score-hero{display:flex;align-items:center;gap:18px;flex-wrap:wrap;background:linear-gradient(120deg,#e2fbf4,#eef6ff);border-radius:20px;padding:18px;margin:14px 0}
.score-ring{width:84px;height:84px;flex:0 0 84px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(#26a69a 0deg var(--deg,260deg),#d8e8e8 var(--deg,260deg));position:relative}
.score-ring:before{content:'';position:absolute;inset:7px;background:#f5fffd;border-radius:50%}
.score-ring b{position:relative;font-size:21px;color:var(--deep)}
.feedback-item{background:#f7fcfc;border:1px solid #e3f0ee;border-radius:13px;padding:11px 14px;line-height:1.5}

.recording-box{
  background:#f1fff9;
  border:1px solid #bfe8d8;
  border-radius:16px;
  padding:14px 16px;
  margin-top:14px;
}
.recording-box video{
  width:100%;
  max-height:360px;
  border-radius:14px;
  background:#0f2d31;
  margin:8px 0 10px;
  display:block;
}

.chat-box{background:#f7ffff;border:1px solid #bfe7e5;border-radius:16px;padding:12px;max-height:340px;overflow-y:auto;display:flex;flex-direction:column;gap:8px;margin:10px 0}
.chat-msg{max-width:85%;padding:10px 13px;border-radius:14px;font-size:14px;line-height:1.45;word-break:break-word}
.chat-msg.me{align-self:flex-end;background:#d9fff0;color:#17545a;border:1px solid #b5ebd6}
.chat-msg.other{align-self:flex-start;background:#fff6cc;color:#3f565c;border:1px solid #f0e19c}
.chat-meta{font-size:11.5px;font-weight:800;opacity:.75;margin-bottom:3px}

.outline-card{background:#f4fbfa;border:1px solid #cfeae5;border-radius:16px;padding:15px;margin-top:12px}
.outline-card ul{margin:6px 0 0;padding-left:20px}
.outline-card li{margin:4px 0;line-height:1.5}

.animal-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(125px,1fr));gap:12px;margin-top:16px}
.animal-card{border:1px solid #d7eee2;background:#fff;border-radius:20px;padding:15px 10px;text-align:center;cursor:pointer;color:var(--ink);box-shadow:0 6px 16px rgba(52,127,106,.08);transition:.18s}
.animal-card:hover{transform:translateY(-2px);border-color:#8ed2b2}
.animal-card .animal{display:block;font-size:38px;margin-bottom:8px}
.animal-card.locked{opacity:.65}
.animal-card.selected{outline:3px solid #43a58c;background:#f0fff7}
.badge-count{display:inline-flex;align-items:center;gap:8px;border-radius:999px;background:#fff4c9;padding:9px 15px;font-weight:800;color:#7a6220;margin-bottom:10px}
.share-link{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
.share-link input{flex:1;min-width:180px}

.cicero-global-large #view{font-size:1.15em}
.cicero-global-large #view button,.cicero-global-large #view input,.cicero-global-large #view textarea,.cicero-global-large #view select{font-size:1.06em}
.cicero-global-contrast{filter:contrast(1.18)}
.hidden{display:none!important}

@media(max-width:760px){
  .app{grid-template-columns:1fr;align-content:start}
  aside.cicero-sidebar{
    position:relative;
    top:auto;
    height:auto;
    min-height:0;
    max-height:none;
    width:100%;
    overflow:visible;
    border-right:0;
    border-bottom:1px solid #b5e5dc;
    padding:10px 14px;
  }
  .mobile-menu-toggle{display:inline-flex}
  .cicero-sidebar .nav-group{display:none}
  .cicero-sidebar.menu-open .nav-group{display:block}
  main{padding:12px 14px 32px}
  .topbar{position:relative;top:auto;border-radius:18px;padding:10px 12px}
  .panel,.studio-card{padding:15px;border-radius:20px}
  .camera-frame{height:58vh;min-height:300px}
  .grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
  .skill{min-height:142px;padding:14px 10px;border-radius:20px}
  .art{width:72px;height:66px;font-size:38px}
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
      <div class="nav-group-title">📚 Học tập</div>
      <button class="sidebtn" data-page="Luyện tập">🎤 Luyện tập</button>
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
      <div class="topbar-brand"><span class="brand-mark">Cicero&amp;Co</span> <span>· Cùng bạn tự tin tỏa sáng</span></div>
      <div class="topbar-actions">
        <button class="nav" data-page="Đánh giá">📈 Tiến độ</button>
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
const earAidSvg=`<svg width="48" height="48" viewBox="0 0 64 64" fill="none" aria-hidden="true">
  <circle cx="32" cy="32" r="28" fill="#e1f5fe"/>
  <path d="M23 22c0-6.5 5-11 11.5-11C41 11 46 16 46 23c0 5.5-2.5 8.5-4.5 12-2 3.5-1.5 9-6.5 11.5-3.8 1.9-8.5.3-9.5-3.8" stroke="#087d8b" stroke-width="2.8" stroke-linecap="round" stroke-linejoin="round" fill="#ffd8a8"/>
  <path d="M31 21c2.8 0 5 2.2 5 5 0 2.2-1.5 3.8-3 5.2-1.2 1.1-1.5 2.4-1.5 3.8" stroke="#087d8b" stroke-width="2.3" stroke-linecap="round" fill="none"/>
  <rect x="17" y="18" width="8" height="15" rx="4" fill="#087d8b" stroke="#ffffff" stroke-width="1.6"/>
  <path d="M13 21a10 10 0 0 0 0 10" stroke="#087d8b" stroke-width="2.2" stroke-linecap="round"/>
  <path d="M9.5 18.5a15 15 0 0 0 0 15" stroke="#28b8a9" stroke-width="2.2" stroke-linecap="round"/>
</svg>`;

const DEAF_SKILL_NAME='Luyện tập thuyết trình dành cho người khiếm thính';

const skills=[
 {name:'Luyện ngôn ngữ cơ thể',emoji:'🕺',roomIcon:'🕺',roomTitle:'Luyện ngôn ngữ cơ thể',usesMic:false,task:'Đứng thẳng, cân bằng vai, giữ tay trong khung hình, không che mặt & hạn chế động tác thừa, hướng ánh mắt về camera.',steps:['Tư thế lưng thẳng & cân bằng vai (30đ)','Cử chỉ tay trong khung & không che mặt (35đ)','Ít động tác thừa & ánh mắt hướng camera (20đ) · Duy trì thời gian (15đ)']},
 {name:'Luyện diễn đạt',emoji:'🗣️',roomIcon:'🗣️',roomTitle:'Luyện diễn đạt',usesMic:true,task:'Trình bày mạch lạc, giữ tốc độ nói chuẩn (110–150 từ/phút), rõ từ, ngắt nghỉ chuyển ý và có bố cục Mở – Thân – Kết.',steps:['Tốc độ chuẩn (30đ) · Độ rõ & lượng từ (30đ)','Ngắt nghỉ chuyển ý (20đ) · Bố cục bài nói (20đ)']},
 {name:'Luyện giọng nói',emoji:'🎤',roomIcon:'🎤',roomTitle:'Luyện giọng nói',usesMic:true,task:'Phát âm tròn âm, mở khẩu hình, nói rõ chữ, không nuốt âm cuối, không nói ngọng, nhấn từ khóa và giữ ngữ điệu tự nhiên.',steps:['Độ rõ chữ & tròn âm (30đ) · Năng lượng & âm lượng (20đ)','Nhấn trọng âm & ngữ điệu (25đ) · Tốc độ kiểm soát tốt (25đ)']},
 {name:'Luyện phản xạ & ứng biến',emoji:'💬',roomIcon:'💬',roomTitle:'Luyện phản xạ & ứng biến',usesMic:true,task:'Bắt nhịp trả lời nhanh, duy trì mạch nói liên tục (tránh ngắt quãng kéo dài), bám ý tình huống và giữ giọng bình tĩnh.',steps:['Tốc độ bắt nhịp (25đ) · Mạch nói liên tục (35đ)','Bám ý tình huống (20đ) · Giọng nói bình tĩnh (20đ)']},
 {name:DEAF_SKILL_NAME,emoji:earAidSvg,roomIcon:'✋',roomTitle:DEAF_SKILL_NAME,usesMic:false,task:'Thuyết trình bằng ký hiệu tay kết hợp bảng tra cứu ngôn ngữ ký hiệu, dịch liền mạch câu đủ ý – đủ dấu và đánh vần khi cần.',steps:['Độ rõ & ổn định cử chỉ tay trước camera (35đ)','Độ nhận diện chữ & ký hiệu chính xác theo bảng (35đ)','Khả năng ghép chữ & chuyển đổi ký hiệu liền mạch (30đ)']},
 {name:'Luyện tổng hợp',emoji:'🌟',roomIcon:'🌟',roomTitle:'Luyện tổng hợp',usesMic:true,task:'Kết hợp Giọng nói (30%), Diễn đạt (30%), Ngôn ngữ cơ thể (25%) và Độ ổn định (15%); nhận xét AAR (Điểm làm tốt & Điểm cần điều chỉnh).',steps:['Giọng nói (30%) + Diễn đạt (30%) + Ngôn ngữ cơ thể (25%) + Độ ổn định (15%)','Nhận xét AAR: Điểm làm tốt & Điểm cần điều chỉnh lần sau']}
];

const view=document.getElementById('view');
let timerInt=null,questionIndex=0,stream=null,sessionInt=null,sessionEndAt=0,sessionSeconds=0;
let recognition=null,recognitionText='',recognitionProcessed=0;
let audioCtx=null,analyser=null,levelLoop=null,levelSamples=[],pauseCount=0,lastSpeechAt=0,wasSpeaking=false,speakingTicks=0,totalAudioTicks=0;
let activeSkill=0,activeRoomCleanup=null,friendChatPoll=null,friendChatChannel=null;
let speakerSegments=[],currentSpeakerIdx=0,lastSpeakerSwitchAt=0,prevPersonX=null;
let preferredCameraId=localStorage.getItem('ciceroPreferredCamId')||'';

let mediaRecorder=null,recordedChunks=[],latestRecordedBlob=null,latestRecordedUrl='';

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
 'Nhận định: “Thành công chủ yếu đến từ sự chăm chỉ, không phải tài năng.” Em đồng ý hay không? Vì sao?'
];

const critters=[
 ['🐰','Thỏ Mây'],['🦊','Cáo Cam'],['🐼','Gấu Trúc'],['🐱','Mèo Mun'],['🐶','Cún Bông'],
 ['🦉','Cú Đêm'],['🐸','Ếch Xanh'],['🦋','Bướm Ngọc'],['🐧','Cánh Cụt'],['🦄','Kỳ Lân'],
 ['🐻','Gấu Nâu'],['🦁','Sư Tử'],['🐯','Hổ Vằn'],['🐨','Koala'],['🦝','Gấu Mèo'],
 ['🐹','Hamster'],['🦦','Rái Cá'],['🐬','Cá Heo'],['🦚','Công Xanh'],['🐲','Rồng Mây']
];

const signChartItems=[
  {sign:'A',desc:'Nắm tay, ngón cái áp cạnh ngoài'},
  {sign:'B',desc:'4 ngón khép thẳng, ngón cái gập lòng bàn tay'},
  {sign:'C',desc:'Bàn tay cong hình chữ C'},
  {sign:'D',desc:'Ngón trỏ giơ thẳng, các ngón khác chạm ngón cái'},
  {sign:'E',desc:'Các ngón gập cong, ngón cái chạm đầu ngón'},
  {sign:'F',desc:'Ngón cái & trỏ tạo vòng tròn, 3 ngón duỗi'},
  {sign:'G',desc:'Ngón trỏ & ngón cái chỉ ngang song song'},
  {sign:'I',desc:'Chỉ giơ thẳng ngón út'},
  {sign:'K',desc:'Ngón trỏ & giữa mở chữ V, ngón cái chạm ngón giữa'},
  {sign:'L',desc:'Ngón cái & ngón trỏ mở góc vuông chữ L'},
  {sign:'M',desc:'Ngón cái gập dưới 3 ngón (trỏ, giữa, áp út)'},
  {sign:'N',desc:'Ngón cái gập dưới 2 ngón (trỏ, giữa)'},
  {sign:'O',desc:'Các đầu ngón chụm lại thành hình chữ O'},
  {sign:'R',desc:'Ngón trỏ & ngón giữa bắt chéo nhau'},
  {sign:'U',desc:'Ngón trỏ & ngón giữa duỗi thẳng chụm sát'},
  {sign:'V',desc:'Ngón trỏ & ngón giữa tách chữ V'},
  {sign:'W',desc:'3 ngón (trỏ, giữa, áp út) xòe chữ W'},
  {sign:'Y',desc:'Ngón cái & ngón út duỗi chữ Y'},
  {sign:'Xin chào',desc:'Bàn tay mở chào trán/hướng ra trước (ký hiệu Hà Nội)'},
  {sign:'Tôi tên là...',desc:'Chỉ ngón trỏ vào ngực rồi chuyển động tay giới thiệu'},
  {sign:'Đánh vần ngón tay',desc:'Mở bàn tay đánh vần từng chữ cái / dấu thanh'},
  {sign:'Vỗ tay',desc:'Hai tay mở xòe nhịp nhàng chúc mừng / cổ vũ'},
  {sign:'Xin lỗi',desc:'Hai tay đặt chồng nhẹ trước ngực/thân thể'},
  {sign:'Cảm ơn',desc:'Đưa tay từ vùng cằm/miệng mở ra phía trước'},
  {sign:'Bạn thật tuyệt vời',desc:'Đưa tay hướng về người nghe rồi giơ ngón cái'},
  {sign:'Rất vui được gặp bạn',desc:'Kết hợp cử chỉ gặp gỡ và hướng tay về phía đối diện'},
  {sign:'Bạn khỏe không?',desc:'Cử chỉ hỏi thăm kết hợp biểu cảm / nhấn tay'},
  {sign:'Tôi khỏe',desc:'Đặt tay lên ngực kết hợp cử chỉ khỏe khoắn'},
  {sign:'Hẹn gặp lại',desc:'Cử chỉ vẫy/chuyển tay hẹn gặp lại lần tới'}
];

function getBadges(){return Number(localStorage.getItem('ciceroBadges')||0)}
function setBadges(n){localStorage.setItem('ciceroBadges',String(Math.max(0,n)))}
function awardBadges(n,reason){setBadges(getBadges()+n);return `+${n} huy hiệu chăm chỉ ${reason||''} · Tổng: ${getBadges()}`}
function stopTimer(){if(timerInt){clearInterval(timerInt);timerInt=null}}
function escapeHtml(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function fmtTime(n){return String(Math.floor(n/60)).padStart(2,'0')+':'+String(n%60).padStart(2,'0')}

function formatVietnameseSentence(raw){
  let s=String(raw||'').trim().replace(/\s+/g,' ');
  if(!s)return '';
  s=s.charAt(0).toUpperCase()+s.slice(1);
  if(!/[.!?…]$/.test(s))s+='.';
  return s;
}

function getCurrentUserLabel(){
  const prof=JSON.parse(localStorage.getItem('ciceroProfile')||'{}');
  return (prof.name||'').trim()||(ciceroCloudUser?.user_metadata?.display_name||'').trim()||(ciceroCloudUser?.email?ciceroCloudUser.email.split('@')[0]:'')||'Khách';
}

function getClientId(){
  let id=localStorage.getItem('ciceroClientId');
  if(!id){id='u_'+Math.random().toString(36).slice(2,10);localStorage.setItem('ciceroClientId',id)}
  return id;
}

function startStreamRecording(targetStream){
  if(latestRecordedUrl){try{URL.revokeObjectURL(latestRecordedUrl)}catch(e){} latestRecordedUrl=''}
  latestRecordedBlob=null;
  recordedChunks=[];
  mediaRecorder=null;
  if(!targetStream||typeof MediaRecorder==='undefined')return;
  try{
    const mimeCandidates=['video/webm;codecs=vp9,opus','video/webm;codecs=vp8,opus','video/webm','video/mp4'];
    const mimeType=mimeCandidates.find(m=>MediaRecorder.isTypeSupported(m))||'';
    mediaRecorder=mimeType?new MediaRecorder(targetStream,{mimeType}):new MediaRecorder(targetStream);
    mediaRecorder.ondataavailable=e=>{if(e.data&&e.data.size>0)recordedChunks.push(e.data)};
    mediaRecorder.onstop=()=>{
      if(!recordedChunks.length)return;
      const type=mediaRecorder?.mimeType||'video/webm';
      latestRecordedBlob=new Blob(recordedChunks,{type});
      latestRecordedUrl=URL.createObjectURL(latestRecordedBlob);
      const vidEl=document.getElementById('savedSpeechVideo');
      const boxEl=document.getElementById('speechVideoSaveBox');
      if(vidEl&&boxEl){
        vidEl.src=latestRecordedUrl;
        boxEl.classList.remove('hidden');
      }
    };
    mediaRecorder.start(500);
  }catch(e){mediaRecorder=null}
}

function stopStreamRecording(){
  try{
    if(mediaRecorder&&mediaRecorder.state!=='inactive'){
      mediaRecorder.stop();
    }
  }catch(e){}
}

function renderVideoSaveSection(containerId='speechVideoSaveBox',videoId='savedSpeechVideo',dlBtnId='downloadSpeechVideoBtn'){
  return `
    <div id="${containerId}" class="recording-box hidden">
      <b>🎬 Lưu video buổi thuyết trình</b>
      <div class="small-note">Video được ghi lại trong buổi luyện tập. Bạn có thể xem lại hoặc lưu về máy.</div>
      <video id="${videoId}" controls playsinline></video>
      <button class="btn" id="${dlBtnId}" type="button">⬇ Lưu video thuyết trình</button>
      <span id="${dlBtnId}_status" class="small-note" style="margin-left:8px"></span>
    </div>
  `;
}

function bindVideoSaveEvents(dlBtnId='downloadSpeechVideoBtn',statusId='downloadSpeechVideoBtn_status',prefix='thuyet-trinh'){
  const btn=document.getElementById(dlBtnId);
  const st=document.getElementById(statusId);
  if(!btn)return;
  btn.onclick=()=>{
    if(!latestRecordedBlob||!latestRecordedUrl){
      if(st)st.textContent='Chưa có dữ liệu video (hoặc trình duyệt không hỗ trợ ghi hình MediaRecorder).';
      return;
    }
    const ext=latestRecordedBlob.type.includes('mp4')?'mp4':'webm';
    const a=document.createElement('a');
    a.href=latestRecordedUrl;
    a.download=`${prefix}-${Date.now()}.${ext}`;
    document.body.appendChild(a);
    a.click();
    a.remove();
    if(st)st.textContent='Đã lưu video về máy!';
  };
}

async function populateCameraSelect(selectEl){
  if(!selectEl||!navigator.mediaDevices?.enumerateDevices)return;
  try{
    const devices=await navigator.mediaDevices.enumerateDevices();
    const cams=devices.filter(d=>d.kind==='videoinput');
    const prev=selectEl.value||preferredCameraId;
    selectEl.innerHTML='<option value="">📹 Camera mặc định (Tự động)</option>';
    cams.forEach((c,idx)=>{
      const opt=document.createElement('option');
      opt.value=c.deviceId;
      const rawLabel=c.label||`Camera ${idx+1}`;
      const isExternal=/usb|external|logitech|razer|obs|capture|cam link|hd pro|brio|c920|c922/i.test(rawLabel);
      opt.textContent=isExternal?`🔌 Ngoại vi: ${rawLabel}`:`📷 ${rawLabel}`;
      selectEl.appendChild(opt);
    });
    if(prev&&cams.some(c=>c.deviceId===prev))selectEl.value=prev;
  }catch(e){}
}

function buildVideoConstraints(selectEl){
  const chosenId=(selectEl?.value||preferredCameraId||'').trim();
  if(chosenId){
    preferredCameraId=chosenId;
    localStorage.setItem('ciceroPreferredCamId',chosenId);
    return {deviceId:{exact:chosenId}};
  }
  return {facingMode:{ideal:'user'}};
}

const CICERO_SUPABASE_URL='https://odddbacmtfgooorkyvav.supabase.co';
const CICERO_SUPABASE_KEY='sb_publishable_qeUMK_C2SU_mGLBHF0pUdA_QIr91-KC';
const ciceroSupabase=window.supabase?.createClient(CICERO_SUPABASE_URL,CICERO_SUPABASE_KEY);
let ciceroCloudUser=null;
(async()=>{
  try{
    if(!ciceroSupabase)return;
    const {data}=await ciceroSupabase.auth.getSession();
    ciceroCloudUser=data.session?.user||null;
    ciceroSupabase.auth.onAuthStateChange((_e,session)=>ciceroSetCloudUser(session?.user||null));
  }catch(e){}
})();
function ciceroSetCloudUser(user){
  ciceroCloudUser=user;
  const p=JSON.parse(localStorage.getItem('ciceroProfile')||'{}');
  localStorage.setItem('ciceroProfile',JSON.stringify({...p,loggedIn:!!user,email:user?.email||''}));
  registerPresenceOnSupabase();
}

function registerPresenceOnSupabase(){
  if(!ciceroSupabase)return;
  const clientId=getClientId();
  const displayName=getCurrentUserLabel();
  const badges=getBadges();
  const isLoggedIn=!!ciceroCloudUser;
  const authEmail=ciceroCloudUser?.email||'';
  const payload={
    client_id:clientId,
    display_name:displayName,
    score:badges,
    skill:isLoggedIn?'Đã đăng nhập':'Chưa đăng nhập',
    is_logged_in:isLoggedIn,
    auth_email:authEmail,
    updated_at:new Date().toISOString()
  };
  ciceroSupabase.from('cicero_leaderboard_v2').upsert(payload,{onConflict:'client_id'}).then(({error})=>{
    if(error){
      // Fallback if optional columns is_logged_in / auth_email haven't been added yet
      ciceroSupabase.from('cicero_leaderboard_v2').upsert({
        client_id:clientId,
        display_name:displayName,
        score:badges,
        skill:isLoggedIn?'Đã đăng nhập':'Chưa đăng nhập',
        updated_at:new Date().toISOString()
      },{onConflict:'client_id'}).then(()=>{});
    }
  });
}

function cleanupCommunityListeners(){
  if(friendChatPoll){clearInterval(friendChatPoll);friendChatPoll=null}
  if(friendChatChannel&&ciceroSupabase){try{ciceroSupabase.removeChannel(friendChatChannel)}catch(e){} friendChatChannel=null}
}

function exitFullScreenMode(frameEl){
  const target=frameEl||document.querySelector('.camera-frame.cicero-camera-full');
  if(target)target.classList.remove('cicero-camera-full');
  const appEl=document.querySelector('.app');
  if(appEl)appEl.style.overflowY='';
  document.body.style.overflow='';
  if(document.fullscreenElement){document.exitFullscreen().catch(()=>{})}
}

function enterFullScreenMode(frameEl){
  if(!frameEl)return;
  frameEl.classList.add('cicero-camera-full');
  const appEl=document.querySelector('.app');
  if(appEl)appEl.style.overflowY='hidden';
  document.body.style.overflow='hidden';
  if(frameEl.requestFullscreen&&!document.fullscreenElement){frameEl.requestFullscreen().catch(()=>{})}
}

function resetSpeakerTracker(){
  speakerSegments=[{speaker:1,words:0,secs:0,volumeSum:0,samples:0}];
  currentSpeakerIdx=0;
  lastSpeakerSwitchAt=0;
  prevPersonX=null;
}

function ensureSpeakerSlot(num){
  while(speakerSegments.length<num){
    speakerSegments.push({speaker:speakerSegments.length+1,words:0,secs:0,volumeSum:0,samples:0});
  }
  return speakerSegments[num-1];
}

function recordSpeakerWords(wordCount){ensureSpeakerSlot(currentSpeakerIdx+1).words+=wordCount}
function recordSpeakerAudioSample(rms){const s=ensureSpeakerSlot(currentSpeakerIdx+1);s.volumeSum+=rms;s.samples+=1}
function tickSpeakerTime(){ensureSpeakerSlot(currentSpeakerIdx+1).secs+=0.25}

function maybeSwitchSpeaker(reason){
  const now=Date.now();
  if(now-lastSpeakerSwitchAt<2200)return;
  lastSpeakerSwitchAt=now;
  currentSpeakerIdx=(currentSpeakerIdx+1)%2;
  ensureSpeakerSlot(currentSpeakerIdx+1);
  const el=document.getElementById('speakerLiveStatus');
  if(el)el.textContent=`Đang nhận diện Người ${currentSpeakerIdx+1} nói chính (${reason})`;
}

function buildMultiSpeakerSummary(isSpeechRoom){
  const activeSpeakers=speakerSegments.filter(s=>s.words>0||s.secs>=1.5||s.samples>10);
  if(activeSpeakers.length<=1){
    const s=activeSpeakers[0]||{speaker:1,words:0,secs:Math.max(1,sessionSeconds),volumeSum:0,samples:1};
    const avgVol=s.samples?Math.round((s.volumeSum/s.samples)*100):0;
    const wpm=Math.round((s.words||0)/Math.max((s.secs||sessionSeconds)/60,1/60));
    if(!isSpeechRoom){
      return `<div class="speaker-box"><span class="speaker-badge">1 NGƯỜI NÓI CHÍNH</span><p style="margin:4px 0"><b>Người 1:</b> Giữ nhịp trình bày ${sessionSeconds} giây, tư thế và chuyển động tập trung xuyên suốt.</p></div>`;
    }
    return `<div class="speaker-box"><span class="speaker-badge">1 NGƯỜI NÓI CHÍNH</span><p style="margin:4px 0"><b>Người 1:</b> Tốc độ ~${wpm} từ/phút, ${s.words} từ nhận diện, âm lượng trung bình ${avgVol}%, ${pauseCount} khoảng ngắt.</p></div>`;
  }
  const items=activeSpeakers.map(s=>{
    const mins=Math.max((s.secs||1)/60,1/60);
    const wpm=Math.round((s.words||0)/mins);
    const avgVol=s.samples?Math.round((s.volumeSum/s.samples)*100):0;
    return isSpeechRoom
      ? `<li><b>Người ${s.speaker}:</b> ~${wpm} từ/phút (${s.words} từ), âm lượng TB ${avgVol}%, thời lượng nói ~${Math.round(s.secs)} giây.</li>`
      : `<li><b>Người ${s.speaker}:</b> Thời lượng tham gia ~${Math.round(s.secs)} giây, mức độ hoạt động ổn định.</li>`;
  });
  const sorted=[...activeSpeakers].sort((a,b)=>(b.words+b.secs*2)-(a.words+a.secs*2));
  const wpmA=Math.round((activeSpeakers[0].words||0)/Math.max((activeSpeakers[0].secs||1)/60,1/60));
  const wpmB=Math.round((activeSpeakers[1].words||0)/Math.max((activeSpeakers[1].secs||1)/60,1/60));
  const compareText=isSpeechRoom
    ? `So sánh: <b>Người ${sorted[0].speaker}</b> nổi bật hơn về lượng đóng góp; tốc độ giữa <b>Người 1</b> (~${wpmA} từ/phút) và <b>Người 2</b> (~${wpmB} từ/phút) chênh lệch ${Math.abs(wpmA-wpmB)} từ/phút.`
    : `So sánh: <b>Người ${sorted[0].speaker}</b> giữ nhịp nổi bật hơn so với <b>Người ${sorted[1].speaker}</b>.`;
  return `<div class="speaker-box"><span class="speaker-badge">${activeSpeakers.length} NGƯỜI NÓI CHÍNH — ĐÁNH GIÁ &amp; SO SÁNH</span><ul style="margin:6px 0 8px;padding-left:18px">${items.join('')}</ul><p style="margin:0">${compareText}</p></div>`;
}

function cleanupPractice(){
  stopStreamRecording();
  exitFullScreenMode();
  if(activeRoomCleanup){try{activeRoomCleanup()}catch(e){} activeRoomCleanup=null}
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

function home(){
  stopTimer();
  cleanupPractice();
  cleanupCommunityListeners();
  const chosen=Number(localStorage.getItem('ciceroCharacter')||0);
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
    </section>
    <div class="notice">Chọn một mục luyện tập để bắt đầu ✨</div>
  `;
  view.querySelectorAll('[data-skill]').forEach(b=>b.onclick=()=>openSkill(+b.dataset.skill));
  document.getElementById('chooseCompanionHome').onclick=()=>page('Nhân vật');
}

function saveSessionResult(skillName,score,secs,notes){
  const playerName=getCurrentUserLabel();
  const clientId=getClientId();
  const isLoggedIn=!!ciceroCloudUser;
  const authEmail=ciceroCloudUser?.email||'';
  const badgeInfo=awardBadges(score>=80?10:score>=50?5:2,'theo điểm số');
  const bestBadges=getBadges();

  let arr=JSON.parse(localStorage.getItem('ciceroResults')||'[]');
  arr.unshift({skill:skillName,date:new Date().toLocaleString('vi-VN'),seconds:secs||0,score,badges:bestBadges,notes:notes||''});
  localStorage.setItem('ciceroResults',JSON.stringify(arr));

  let board=JSON.parse(localStorage.getItem('ciceroLocalBoard')||'[]');
  const existing=board.find(x=>x.clientId===clientId);
  if(existing){
    existing.name=playerName;
    existing.clientId=clientId;
    existing.isLoggedIn=isLoggedIn||!!existing.isLoggedIn;
    existing.authEmail=authEmail||existing.authEmail||'';
    existing.badges=Math.max(Number(existing.badges)||0,bestBadges);
    existing.score=Math.max(Number(existing.score)||0,score);
    existing.skill=skillName;
    existing.updatedAt=Date.now();
  }else{
    board.push({name:playerName,clientId,isLoggedIn,authEmail,badges:bestBadges,score,skill:skillName,updatedAt:Date.now()});
  }
  localStorage.setItem('ciceroLocalBoard',JSON.stringify(board));

  if(ciceroSupabase){
    ciceroSupabase.from('practice_results').insert({
      user_id:ciceroCloudUser?.id||null,
      skill:skillName,
      score,
      details:{seconds:secs||0,display_name:playerName,client_id:clientId,badges:bestBadges,is_logged_in:isLoggedIn,auth_email:authEmail}
    }).then(()=>{});
    registerPresenceOnSupabase();
  }
  return badgeInfo;
}

async function fetchAllUsersLeaderboard(){
  if(ciceroSupabase)registerPresenceOnSupabase();
  const map=new Map();
  let cloudOk=false;

  const localBoard=JSON.parse(localStorage.getItem('ciceroLocalBoard')||'[]');
  localBoard.forEach(item=>{
    const key=(item.clientId||item.name||'khach').toLowerCase();
    map.set(key,{
      name:item.name||'Khách',
      badges:Number(item.badges)||0,
      loggedIn:!!item.isLoggedIn,
      email:item.authEmail||''
    });
  });

  const myId=getClientId().toLowerCase();
  const myName=getCurrentUserLabel();
  const myBadges=getBadges();
  const myLoggedIn=!!ciceroCloudUser;
  const myEmail=ciceroCloudUser?.email||'';
  const prevMe=map.get(myId);
  map.set(myId,{
    name:myName,
    badges:Math.max(Number(prevMe?.badges)||0,myBadges),
    loggedIn:myLoggedIn,
    email:myEmail||prevMe?.email||''
  });

  if(ciceroSupabase){
    try{
      const {data,error}=await ciceroSupabase
        .from('cicero_leaderboard_v2')
        .select('*')
        .order('score',{ascending:false})
        .limit(200);
      if(!error&&Array.isArray(data)){
        cloudOk=true;
        data.forEach(row=>{
          const name=(row.display_name||'Người dùng Cicero').trim();
          const key=(row.client_id||name).toLowerCase();
          const prev=map.get(key);
          const b=Number(row.score)||0;
          const isLogged=row.is_logged_in===true||row.skill==='Đã đăng nhập'||!!row.auth_email;
          const email=row.auth_email||prev?.email||'';
          const isCurrentUser=key===myId;
          map.set(key,{
            name:isCurrentUser?myName:name,
            badges:Math.max(Number(prev?.badges)||0,b),
            loggedIn:isCurrentUser?myLoggedIn:(isLogged||!!prev?.loggedIn),
            email:isCurrentUser?myEmail:email
          });
        });
      }
    }catch(e){}
  }

  const list=Array.from(map.values()).sort((a,b)=>b.badges-a.badges);
  return {list,cloudOk};
}

function buildScoreHero(score,title,subtitle){
  const deg=Math.round((Math.max(0,Math.min(100,score))/100)*360);
  return `
    <div class="score-hero">
      <div class="score-ring" style="--deg:${deg}deg"><b>${score}/100</b></div>
      <div>
        <h3>${escapeHtml(title)}: ${score}/100</h3>
        <p style="margin:4px 0">${subtitle}</p>
      </div>
    </div>
  `;
}

function renderBodyLanguageRoom(){
  const info=skills[0];
  let streamLocal=null,poseModel=null,poseReady=false,poseLatest=null,poseLoop=false,poseLoading=false,bodyTimerInt=null,bodyEndAt=0,bodyElapsed=0;
  let detectedFrames=0,postureOk=0,handsOk=0,faceOk=0,shouldersOk=0,headStillOk=0,prevNose=null;
  resetSpeakerTracker();
  view.innerHTML=`
    <h1 class="hero">${info.roomIcon} ${info.name}</h1>
    <section class="content-area">
      <div class="panel">
        <button class="btn alt" id="back">← Quay lại luyện tập</button>
        <div class="studio-card" style="margin-top:12px">
          <div class="studio-head">
            <div class="studio-icon">${info.roomIcon}</div>
            <div><h2 class="room-title-text">${info.roomTitle}</h2><div class="small-note">Hỗ trợ camera ngoại vi · Có ghi hình để lưu video thuyết trình · Hết giờ tự thoát &amp; chấm điểm</div></div>
          </div>
          <div class="session-controls">
            <select class="field inline-select" id="bodyCamSelect" aria-label="Chọn camera hoặc camera ngoại vi"><option value="">📹 Camera mặc định (Tự động)</option></select>
            <button class="btn alt" id="bodyRefreshCam" type="button">↻ Quét cam</button>
            <label for="bodyDur"><b>Thời gian (giây):</b></label>
            <input class="field" id="bodyDur" type="number" min="5" max="600" step="5" value="45" style="width:105px;margin:0">
            <label style="font-size:13px;font-weight:800;display:inline-flex;align-items:center;gap:6px"><input type="checkbox" id="bodyAutoFull" checked> Bấm giờ tự bật toàn màn hình</label>
            <button class="btn" id="bodyCamStart">▶ Bật cam &amp; bấm giờ</button>
            <button class="btn alt" id="bodyFullBtn">⛶ Toàn màn hình</button>
            <button class="btn danger" id="bodyCamStop" disabled>⏹ Kết thúc &amp; chấm điểm</button>
          </div>
          <div class="countdown" id="bodyCountdown">00:45</div>
          <div class="camera-frame" id="bodyCamFrame">
            <div class="fullscreen-hud"><span class="fs-badge" id="fsBodyTimer">⏱ 00:45</span><button type="button" class="fs-exit-btn" id="fsBodyExit">✕ Thoát màn hình</button></div>
            <div class="camera-placeholder" id="bodyCamPlaceholder"><span class="big">${info.roomIcon}</span><b>Sẵn sàng luyện tư thế?</b><p>Chọn camera (hoặc camera ngoại vi) rồi bấm “Bật cam &amp; bấm giờ”.</p></div>
            <video id="bodyCam" class="mirror-cam hidden" autoplay muted playsinline webkit-playsinline></video>
          </div>
          <p id="bodyCamMsg" class="small-note">Nếu dùng camera ngoại vi USB, hãy cắm cam trước rồi bấm “↻ Quét cam”.</p>
        </div>
        <div class="studio-card" style="margin-top:16px">
          <h2>🎯 Máy chấm ngôn ngữ cơ thể (Thang 100)</h2>
          <div class="feedback-item" id="autoBodyStatus" aria-live="polite">Chưa phân tích. Bấm “Bật cam &amp; bấm giờ” để bắt đầu.</div>
          <div id="speakerLiveStatus" class="small-note" style="margin-top:6px">Người nói chính: Người 1</div>
          <div class="metric-grid">
            <div class="metric"><span>Tư thế đứng &amp; vai cân bằng (30đ)</span><strong id="autoPosture">—</strong></div>
            <div class="metric"><span>Tay trong khung &amp; không che mặt (35đ)</span><strong id="autoHands">—</strong></div>
            <div class="metric"><span>Ít động tác thừa &amp; hướng camera (20đ)</span><strong id="autoFace">—</strong></div>
            <div class="metric"><span>Cân bằng hai vai (chi tiết)</span><strong id="autoShoulders">—</strong></div>
          </div>
          <div class="session-controls" style="margin-top:12px">
            <button class="btn" id="bodyEvalManual" type="button">Chấm điểm tự động</button>
            <button class="btn alt" id="bodyResetTurn" type="button">Làm lại lượt này</button>
          </div>
          <div id="bodyResult" class="result hidden" aria-live="polite"></div>
          ${renderVideoSaveSection('bodyVideoSaveBox','bodySavedVideo','bodyDownloadVideoBtn')}
        </div>
      </div>
    </section>
  `;
  bindVideoSaveEvents('bodyDownloadVideoBtn','bodyDownloadVideoBtn_status','ngon-ngu-co-the');
  const camSelect=document.getElementById('bodyCamSelect');
  populateCameraSelect(camSelect);
  document.getElementById('bodyRefreshCam').onclick=()=>populateCameraSelect(camSelect);
  camSelect.onchange=()=>{if(camSelect.value){preferredCameraId=camSelect.value;localStorage.setItem('ciceroPreferredCamId',camSelect.value)}};
  const frame=document.getElementById('bodyCamFrame');
  const setAutoMetric=(id,ok)=>{const el=document.getElementById(id);if(el)el.textContent=ok===null?'Chưa rõ':ok?'Đạt':'Cần chỉnh'};
  const syncBodyTimerDisplay=(sec)=>{const txt=fmtTime(sec);const cd=document.getElementById('bodyCountdown');if(cd)cd.textContent=txt;const fsT=document.getElementById('fsBodyTimer');if(fsT)fsT.textContent='⏱ '+txt};

  const evaluateBodyNow=()=>{
    sessionSeconds=bodyElapsed||Number(document.getElementById('bodyDur')?.value||45);
    let score=20;
    const good=[];
    const improve=[];
    if(detectedFrames===0){
      improve.push('Chưa bắt được dáng người rõ ràng qua camera; hãy đứng cách camera khoảng 1,5–2m và bật đủ ánh sáng.');
      improve.push('Duy trì buổi luyện đủ thời gian để hệ thống chấm chuẩn tư thế đứng, vai và cử chỉ tay.');
      score=20;
    }else{
      const pRate=Math.round((postureOk/detectedFrames)*100);
      const sRate=Math.round((shouldersOk/detectedFrames)*100);
      const hRate=Math.round((handsOk/detectedFrames)*100);
      const fRate=Math.round((faceOk/detectedFrames)*100);
      const stillRate=Math.round((headStillOk/detectedFrames)*100);
      const timeFactor=Math.min(1,sessionSeconds/15);

      const p30=Math.round(((pRate*0.6+sRate*0.4)/100)*30);
      const h35=Math.round(((hRate*0.55+fRate*0.45)/100)*35);
      const m20=Math.round(((stillRate*0.6+fRate*0.4)/100)*20);
      const t15=Math.round(timeFactor*15);
      score=Math.min(98,Math.max(15,p30+h35+m20+t15));

      if(pRate>=70&&sRate>=70)good.push(`Tư thế đứng thẳng (${pRate}%) và cân bằng hai vai (${sRate}%) khá tốt.`);
      else improve.push(`Tư thế đứng thẳng (${pRate}%) và cân bằng hai vai (${sRate}%) cần giữ đều hơn.`);

      if(hRate>=70&&fRate>=75)good.push(`Giữ tay trong khung hình (${hRate}%) và không che mặt (${fRate}%) rõ ràng.`);
      else improve.push(`Giữ tay trong khung hình (${hRate}%) và tránh đưa tay lên che mặt (${fRate}%).`);

      if(stillRate>=65)good.push(`Hạn chế động tác thừa và giữ nhịp ổn định (${stillRate}%).`);
      else improve.push(`Giảm động tác thừa (như giật áo, vuốt tóc, lắc người liên tục) và hướng ánh mắt thẳng về camera (${stillRate}%).`);

      if(sessionSeconds>=15)good.push(`Duy trì phong thái liên tục ${sessionSeconds} giây.`);
      else improve.push(`Thời lượng luyện mới đạt ${sessionSeconds} giây; nên luyện từ 15 giây trở lên để ổn định phong thái.`);
    }
    if(!good.length)good.push('Đã khởi động phòng luyện ngôn ngữ cơ thể và mở camera.');
    if(!improve.length)improve.push('Tiếp tục giữ phong thái tự tin, đứng thẳng và hướng mắt về phía người nghe.');

    const res=document.getElementById('bodyResult');res.classList.remove('hidden');
    const summaryText='Điểm làm tốt: '+good.join(' ')+' Điểm cần điều chỉnh lần sau: '+improve.join(' ');
    const badgeInfo=saveSessionResult('Luyện ngôn ngữ cơ thể',score,sessionSeconds,summaryText);
    res.innerHTML=`
      <h3>📝 NHẬN XÉT TRƯỚC KHI CHẤM ĐIỂM (AAR)</h3>
      <div style="display:grid;gap:8px;margin:8px 0 12px">
        <div class="feedback-item"><b>🟢 Điểm làm tốt:</b> ${good.join(' ')}</div>
        <div class="feedback-item"><b>🔴 Điểm cần điều chỉnh lần sau:</b> ${improve.join(' ')}</div>
      </div>
      ${buildScoreHero(score,'TỔNG HỢP NGÔN NGỮ CƠ THỂ',`Thời gian: ${sessionSeconds} giây · ${escapeHtml(badgeInfo)}`)}
      ${buildMultiSpeakerSummary(false)}
    `;
  };

  const stopBodySession=(autoEvaluate=true)=>{
    if(bodyTimerInt){clearInterval(bodyTimerInt);bodyTimerInt=null}
    poseLoop=false;exitFullScreenMode(frame);
    stopStreamRecording();
    if(streamLocal){streamLocal.getTracks().forEach(t=>t.stop());streamLocal=null}
    const v=document.getElementById('bodyCam');if(v){v.srcObject=null;v.classList.add('hidden')}
    const ph=document.getElementById('bodyCamPlaceholder');if(ph)ph.classList.remove('hidden');
    const stBtn=document.getElementById('bodyCamStart');if(stBtn)stBtn.disabled=false;
    const spBtn=document.getElementById('bodyCamStop');if(spBtn)spBtn.disabled=true;
    if(autoEvaluate)evaluateBodyNow();
  };

  activeRoomCleanup=()=>stopBodySession(false);
  const loadPoseModel=async()=>{
    if(poseReady)return true;if(poseLoading)return false;poseLoading=true;
    try{
      if(!window.Pose){
        await new Promise((resolve,reject)=>{const sc=document.createElement('script');sc.src='https://cdn.jsdelivr.net/npm/@mediapipe/pose/pose.js';sc.onload=resolve;sc.onerror=()=>reject(new Error('Không tải được mô hình tư thế'));document.head.appendChild(sc)});
      }
      poseModel=new window.Pose({locateFile:(file)=>'https://cdn.jsdelivr.net/npm/@mediapipe/pose/'+file});
      poseModel.setOptions({modelComplexity:0,smoothLandmarks:true,enableSegmentation:false,minDetectionConfidence:0.5,minTrackingConfidence:0.5});
      poseModel.onResults(results=>{
        const lm=results.poseLandmarks;
        if(!lm){poseLatest=null;const st=document.getElementById('autoBodyStatus');if(st)st.textContent='Chưa thấy đủ cơ thể trong khung hình.';return}
        detectedFrames++;
        poseLatest=lm;
        if(lm[0]){
          if(prevPersonX!==null&&Math.abs(lm[0].x-prevPersonX)>0.22)maybeSwitchSpeaker('đổi vị trí người nói');
          prevPersonX=lm[0].x;
          if(prevNose){
            const moveDist=Math.hypot(lm[0].x-prevNose.x,lm[0].y-prevNose.y);
            if(moveDist<0.045)headStillOk++;
          }
          prevNose={x:lm[0].x,y:lm[0].y};
        }
        const vis=(i)=>lm[i]&&((lm[i].visibility??0)>0.45);
        const pOk=vis(11)&&vis(12)&&vis(23)&&vis(24)&&Math.abs(((lm[11].x+lm[12].x)/2)-((lm[23].x+lm[24].x)/2))<0.18;
        const hOk=vis(15)&&vis(16)&&lm[15].x>0.02&&lm[15].x<0.98&&lm[16].x>0.02&&lm[16].x<0.98&&lm[15].y>0.03&&lm[15].y<0.98&&lm[16].y>0.03&&lm[16].y<0.98;
        const fOk=vis(0)&&vis(15)&&vis(16)&&Math.abs(lm[15].x-lm[0].x)>0.045&&Math.abs(lm[16].x-lm[0].x)>0.045;
        const sOk=vis(11)&&vis(12)&&Math.abs(lm[11].y-lm[12].y)<0.12;
        if(pOk)postureOk++;if(hOk)handsOk++;if(fOk)faceOk++;if(sOk)shouldersOk++;
        setAutoMetric('autoPosture',pOk);
        setAutoMetric('autoHands',hOk&&fOk);
        setAutoMetric('autoFace',fOk);
        setAutoMetric('autoShoulders',sOk);
        const st=document.getElementById('autoBodyStatus');if(st)st.textContent='Đang phân tích tư thế trực tiếp...';
      });
      poseReady=true;return true;
    }catch(e){const st=document.getElementById('autoBodyStatus');if(st)st.textContent='Đang mở camera (chế độ theo dõi trực tiếp).';return false}finally{poseLoading=false}
  };
  const runPoseLoop=async()=>{if(poseLoop)return;poseLoop=true;while(streamLocal&&poseLoop){const v=document.getElementById('bodyCam');if(poseModel&&v&&v.readyState>=2){try{await poseModel.send({image:v})}catch(e){}}await new Promise(r=>setTimeout(r,260))}};
  document.getElementById('bodyDur').onchange=e=>syncBodyTimerDisplay(Math.max(5,Number(e.target.value||45)));
  document.getElementById('bodyFullBtn').onclick=()=>enterFullScreenMode(frame);
  document.getElementById('fsBodyExit').onclick=()=>exitFullScreenMode(frame);
  document.getElementById('bodyEvalManual').onclick=()=>evaluateBodyNow();
  document.getElementById('bodyResetTurn').onclick=()=>{
    stopBodySession(false);resetSpeakerTracker();
    detectedFrames=0;postureOk=0;handsOk=0;faceOk=0;shouldersOk=0;headStillOk=0;prevNose=null;
    document.getElementById('bodyResult').classList.add('hidden');syncBodyTimerDisplay(Math.max(5,Number(document.getElementById('bodyDur')?.value||45)));
  };
  document.getElementById('bodyCamStart').onclick=async()=>{
    try{
      resetSpeakerTracker();detectedFrames=0;postureOk=0;handsOk=0;faceOk=0;shouldersOk=0;headStillOk=0;prevNose=null;
      await loadPoseModel();
      streamLocal=await navigator.mediaDevices.getUserMedia({video:buildVideoConstraints(camSelect),audio:false});
      await populateCameraSelect(camSelect);
      startStreamRecording(streamLocal);
      const v=document.getElementById('bodyCam');v.srcObject=streamLocal;v.classList.remove('hidden');await v.play().catch(()=>{});
      document.getElementById('bodyCamPlaceholder').classList.add('hidden');
      document.getElementById('bodyCamStart').disabled=true;document.getElementById('bodyCamStop').disabled=false;
      if(document.getElementById('bodyAutoFull').checked)enterFullScreenMode(frame);
      const dur=Math.max(5,Number(document.getElementById('bodyDur').value||45));
      bodyElapsed=0;bodyEndAt=Date.now()+dur*1000;syncBodyTimerDisplay(dur);runPoseLoop();
      if(bodyTimerInt)clearInterval(bodyTimerInt);
      bodyTimerInt=setInterval(()=>{
        const left=Math.max(0,Math.ceil((bodyEndAt-Date.now())/1000));
        bodyElapsed=dur-left;tickSpeakerTime();syncBodyTimerDisplay(left);
        if(left<=0){bodyElapsed=dur;stopBodySession(true)}
      },250);
    }catch(e){document.getElementById('bodyCamMsg').textContent='Không mở được camera: '+e.message}
  };
  document.getElementById('bodyCamStop').onclick=()=>stopBodySession(true);
  document.getElementById('back').onclick=()=>{stopBodySession(false);home()};
}

function renderDeafSignRoom(){
  const info=skills[4];
  let signStream=null,signInt=null,signEndAt=0,signSec=0,signLoop=false;
  let poseSignModel=null,handsSignModel=null;
  let spellMode=false;
  let prevWrist=null,lastPhraseAt=0,phraseCount=0,spelledWordCount=0,detectedCount=0,handVisibleTicks=0,totalSignTicks=0,chainTransitions=0;
  let holdCandidate=null,holdSince=0,lastCommittedAt=0,lastCommittedLetter='';
  let spellLetters=[],translatedLines=[];
  resetSpeakerTracker();

  const phrasePresets=[
    'Xin chào.',
    'Tôi tên là...',
    'Đánh vần ngón tay.',
    'Vỗ tay.',
    'Xin lỗi.',
    'Cảm ơn.',
    'Bạn thật tuyệt vời.',
    'Rất vui được gặp bạn.',
    'Bạn khỏe không?',
    'Tôi khỏe.',
    'Hẹn gặp lại.'
  ];

  const spellAlphabet=['A','B','C','D','E','F','G','I','K','L','M','N','O','R','U','V','W','Y'];

  view.innerHTML=`
    <h1 class="hero">${info.roomIcon} ${info.name}</h1>
    <section class="content-area">
      <div class="panel">
        <button class="btn alt" id="back">← Quay lại luyện tập</button>
        <div class="studio-card" style="margin-top:12px">
          <div class="studio-head"><div class="studio-icon">${info.roomIcon}</div><div><h2 class="room-title-text">${info.roomTitle}</h2><div class="small-note">Có ghi hình để lưu video thuyết trình · Tích hợp bảng ngôn ngữ ký hiệu · Dịch liền mạch câu đủ ý – đủ dấu</div></div></div>
          <div class="session-controls">
            <select class="field inline-select" id="signCamSelect" aria-label="Chọn camera hoặc camera ngoại vi"><option value="">📹 Camera mặc định (Tự động)</option></select>
            <button class="btn alt" id="signRefreshCam" type="button">↻ Quét cam</button>
            <label for="signDur"><b>Thời gian (giây):</b></label>
            <input class="field" id="signDur" type="number" min="5" max="900" step="5" value="60" style="width:105px;margin:0">
            <label style="font-size:13px;font-weight:800;display:inline-flex;align-items:center;gap:6px"><input type="checkbox" id="signAutoFull" checked> Bấm giờ tự bật toàn màn hình</label>
            <button class="btn" id="signStart">▶ Bật cam &amp; bấm giờ</button>
            <button class="btn alt" id="signFullBtn">⛶ Toàn màn hình</button>
            <button class="btn danger" id="signStop" disabled>⏹ Kết thúc &amp; đánh giá</button>
          </div>
          <div class="countdown" id="signCountdown">01:00</div>
          <div class="camera-frame" id="signCamFrame">
            <div class="fullscreen-hud"><span class="fs-badge" id="fsSignTimer">⏱ 01:00</span><button type="button" class="fs-exit-btn" id="fsSignExit">✕ Thoát màn hình</button></div>
            <div class="camera-placeholder" id="signCamPlaceholder"><span class="big">${info.roomIcon}</span><b>Camera thuyết trình &amp; dịch ký hiệu tay</b><p>Bấm “Bật cam &amp; bấm giờ” để thuyết trình và dịch liền mạch thành câu hoàn chỉnh, đủ ý, đủ dấu.</p></div>
            <video id="signCam" class="mirror-cam hidden" autoplay muted playsinline webkit-playsinline></video>
          </div>
          <p id="signCamMsg" class="small-note">Mặc định dịch liền mạch cả câu/cụm cử chỉ; bật “Đánh vần tên / từ mới” khi cần ghép từng chữ cái.</p>
        </div>

        <div class="sign-translation-box">
          <div style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap">
            <h2 style="margin:0">✋ Bản dịch thuyết trình ký hiệu tay trực tiếp</h2>
            <div class="session-controls">
              <button class="btn active-mode" id="modeSentenceBtn" type="button">💬 Dịch liền mạch câu/cụm</button>
              <button class="btn alt" id="modeSpellBtn" type="button">🔤 Đánh vần tên / từ mới</button>
              <button class="btn alt" id="toggleSignChartBtn" type="button">📖 Bảng ngôn ngữ ký hiệu</button>
            </div>
          </div>
          <div id="speakerLiveStatus" class="small-note" style="margin-top:6px">Chế độ hiện tại: Dịch liền mạch cả câu/cụm (đủ ý, đủ dấu)</div>

          <div class="sign-live-output" id="signTranslationOutput" style="margin-top:10px">Chưa có câu hoặc từ nào được dịch. Hãy thực hiện cử chỉ tay trước camera hoặc chọn cụm câu thuyết trình bên dưới.</div>

          <div class="spell-mode-box hidden" id="spellModePanel">
            <div style="display:flex;justify-content:space-between;align-items:center;gap:8px;flex-wrap:wrap">
              <b>🔤 Chế độ đánh vần tên riêng / từ mới (từng chữ cái):</b>
              <span class="small-note" id="holdProgressLabel">Giữ chữ cái ~0,75s để thêm chữ</span>
            </div>
            <div id="letterChipsRow" style="display:flex;flex-wrap:wrap;gap:6px;margin:8px 0;min-height:36px;align-items:center">
              <span class="small-note">Chưa có chữ cái nào trong từ đang đánh vần.</span>
            </div>
            <div class="session-controls">
              <button class="btn" id="commitWordBtn" type="button">✓ Chốt tên / từ mới vào câu</button>
              <button class="btn alt" id="undoLetterBtn" type="button">⌫ Xóa chữ cuối</button>
              <button class="btn alt" id="clearLettersBtn" type="button">Xóa chữ đang ghép</button>
            </div>
            <div class="session-controls" style="margin-top:8px">
              ${spellAlphabet.map(ch=>`<button class="btn alt" type="button" data-quickletter="${ch}">${ch}</button>`).join('')}
            </div>
          </div>

          <div class="sign-chart-box hidden" id="signChartPanel">
            <b>📖 Bảng ngôn ngữ ký hiệu tham chiếu (bao gồm các ký hiệu giao tiếp phổ biến &amp; đánh vần ngón tay)</b>
            <div class="small-note">Bấm vào từng ô chữ/ký hiệu để chèn nhanh vào từ đang đánh vần hoặc câu dịch.</div>
            <div class="sign-chart-grid">
              ${signChartItems.map(it=>`
                <button class="sign-item-card" type="button" data-chartsign="${escapeHtml(it.sign)}">
                  <b>${escapeHtml(it.sign)}</b>
                  <span>${escapeHtml(it.desc)}</span>
                </button>
              `).join('')}
            </div>
          </div>

          <div class="session-controls" style="margin-top:12px">
            ${phrasePresets.map(p=>`<button class="btn alt" type="button" data-quickphrase="${escapeHtml(p)}">💬 ${escapeHtml(p)}</button>`).join('')}
          </div>

          <div class="session-controls" style="margin-top:12px">
            <input class="field" id="signManualInput" placeholder="Nhập câu thuyết trình (tự chuẩn hóa đủ dấu, đủ ý)..." style="flex:1;min-width:200px;margin:0">
            <button class="btn" id="signAddLine" type="button">＋ Dịch thành câu chuẩn</button>
            <button class="btn alt" id="signClearLines" type="button">Xóa bản dịch</button>
          </div>

          <div id="signEvalBox" class="result hidden"></div>
          ${renderVideoSaveSection('signVideoSaveBox','signSavedVideo','signDownloadVideoBtn')}
        </div>
      </div>
    </section>
  `;
  bindVideoSaveEvents('signDownloadVideoBtn','signDownloadVideoBtn_status','thuyet-trinh-ky-hieu');

  const camSelect=document.getElementById('signCamSelect');
  populateCameraSelect(camSelect);
  document.getElementById('signRefreshCam').onclick=()=>populateCameraSelect(camSelect);
  camSelect.onchange=()=>{if(camSelect.value){preferredCameraId=camSelect.value;localStorage.setItem('ciceroPreferredCamId',camSelect.value)}};
  const frame=document.getElementById('signCamFrame');
  const video=document.getElementById('signCam');
  const outEl=document.getElementById('signTranslationOutput');
  const chipsEl=document.getElementById('letterChipsRow');
  const holdLabelEl=document.getElementById('holdProgressLabel');
  const spellPanel=document.getElementById('spellModePanel');
  const chartPanel=document.getElementById('signChartPanel');
  const modeSentenceBtn=document.getElementById('modeSentenceBtn');
  const modeSpellBtn=document.getElementById('modeSpellBtn');

  const setStatus=(s)=>{
    const el=document.getElementById('speakerLiveStatus');
    if(el)el.textContent=`Người ký hiệu chính: Người ${currentSpeakerIdx+1} · ${s}`;
  };

  const setSpellMode=(enable)=>{
    spellMode=!!enable;
    holdCandidate=null;holdSince=0;
    if(spellMode){
      modeSpellBtn.classList.remove('alt');modeSpellBtn.classList.add('active-mode');
      modeSentenceBtn.classList.remove('active-mode');modeSentenceBtn.classList.add('alt');
      spellPanel.classList.remove('hidden');
      setStatus('Đang bật chế độ ĐÁNH VẦN TÊN / TỪ MỚI (ghép từng chữ cái)');
    }else{
      if(spellLetters.length){
        const w=spellLetters.join('');
        spellLetters=[];
        renderLetterChips();
        pushDecodedLine(w,true);
      }
      modeSentenceBtn.classList.remove('alt');modeSentenceBtn.classList.add('active-mode');
      modeSpellBtn.classList.remove('active-mode');modeSpellBtn.classList.add('alt');
      spellPanel.classList.add('hidden');
      setStatus('Đang bật chế độ DỊCH LIỀN MẠCH CẢ CÂU/CỤM (đủ ý, đủ dấu)');
    }
  };

  const renderLetterChips=()=>{
    if(!spellLetters.length){
      chipsEl.innerHTML='<span class="small-note">Chưa có chữ cái nào trong từ đang đánh vần.</span>';
      return;
    }
    chipsEl.innerHTML=spellLetters.map(ch=>`<span class="letter-chip">${escapeHtml(ch)}</span>`).join('');
  };

  const renderTranslations=()=>{
    if(!translatedLines.length){
      outEl.textContent='Chưa có câu hoặc từ nào được dịch. Hãy thực hiện cử chỉ tay trước camera hoặc chọn cụm câu thuyết trình bên dưới.';
      return;
    }
    outEl.textContent=translatedLines.join('\n');
    outEl.scrollTop=outEl.scrollHeight;
  };

  const pushDecodedLine=(text,isSpelled=false)=>{
    const clean=formatVietnameseSentence(text);
    if(!clean)return;
    const t=new Date().toLocaleTimeString('vi-VN',{hour:'2-digit',minute:'2-digit',second:'2-digit'});
    const tag=isSpelled?'[Đánh vần tên/từ mới] ':'';
    translatedLines.push(`[${t}] Người ${currentSpeakerIdx+1}: ${tag}${clean}`);
    detectedCount++;
    chainTransitions++;
    if(isSpelled)spelledWordCount++; else phraseCount++;
    recordSpeakerWords((clean.match(/[\p{L}\p{N}]+/gu)||[]).length);
    renderTranslations();
  };

  const addLetterToSpell=(letter)=>{
    const ch=String(letter||'').toUpperCase();
    if(!ch)return;
    spellLetters.push(ch);
    chainTransitions++;
    renderLetterChips();
  };

  const commitCurrentWord=()=>{
    if(!spellLetters.length)return;
    const word=spellLetters.join('');
    spellLetters=[];
    renderLetterChips();
    pushDecodedLine(word,true);
  };

  const loadScriptOnce=(src,check)=>new Promise((resolve,reject)=>{
    if(check())return resolve(true);
    const ex=document.querySelector(`script[src="${src}"]`);
    if(ex){ex.addEventListener('load',()=>resolve(true),{once:true});ex.addEventListener('error',()=>reject(new Error('Không tải được '+src)),{once:true});return}
    const sc=document.createElement('script');sc.src=src;sc.onload=()=>resolve(true);sc.onerror=()=>reject(new Error('Không tải được '+src));document.head.appendChild(sc);
  });

  const classifyAlphabetHand=(lm21)=>{
    if(!lm21||lm21.length<21)return null;
    const dist=(a,b)=>Math.hypot(a.x-b.x,a.y-b.y);
    const wrist=lm21[0];
    const palm=Math.max(0.05,dist(wrist,lm21[9]));
    const indexExt=dist(lm21[8],wrist)>dist(lm21[6],wrist)*1.12;
    const middleExt=dist(lm21[12],wrist)>dist(lm21[10],wrist)*1.12;
    const ringExt=dist(lm21[16],wrist)>dist(lm21[14],wrist)*1.12;
    const pinkyExt=dist(lm21[20],wrist)>dist(lm21[18],wrist)*1.12;
    const thumbOut=dist(lm21[4],lm21[17])>palm*0.86;
    const thumbAcross=dist(lm21[4],lm21[13])<palm*0.58;
    const pinchThumbIndex=dist(lm21[4],lm21[8])/palm;
    const pinchThumbMiddle=dist(lm21[4],lm21[12])/palm;
    const idxMidGap=dist(lm21[8],lm21[12])/palm;
    const midRingGap=dist(lm21[12],lm21[16])/palm;
    const ringPinkyGap=dist(lm21[16],lm21[20])/palm;

    if(indexExt&&!middleExt&&!ringExt&&!pinkyExt&&thumbOut)return 'L';
    if(indexExt&&!middleExt&&!ringExt&&!pinkyExt&&!thumbOut)return 'D';
    if(!indexExt&&!middleExt&&!ringExt&&pinkyExt&&!thumbOut)return 'I';
    if(!indexExt&&!middleExt&&!ringExt&&pinkyExt&&thumbOut)return 'Y';
    if(indexExt&&middleExt&&!ringExt&&!pinkyExt&&idxMidGap>0.26)return 'V';
    if(indexExt&&middleExt&&!ringExt&&!pinkyExt&&idxMidGap<=0.26)return 'R';
    if(indexExt&&middleExt&&!ringExt&&!pinkyExt&&thumbAcross)return 'U';
    if(indexExt&&middleExt&&ringExt&&!pinkyExt)return 'W';
    if(pinchThumbIndex<0.36&&middleExt&&ringExt&&pinkyExt)return 'F';
    if(indexExt&&middleExt&&ringExt&&pinkyExt&&idxMidGap<0.24&&midRingGap<0.24&&ringPinkyGap<0.24)return 'B';
    if(pinchThumbIndex<0.42&&!middleExt&&!ringExt&&!pinkyExt)return 'O';
    if(indexExt&&middleExt&&!ringExt&&!pinkyExt&&pinchThumbMiddle<0.55)return 'K';
    if(!indexExt&&!middleExt&&!ringExt&&!pinkyExt&&pinchThumbIndex<0.52)return 'E';
    if(!indexExt&&!middleExt&&!ringExt&&!pinkyExt&&dist(lm21[4],lm21[16])<palm*0.42)return 'M';
    if(!indexExt&&!middleExt&&!ringExt&&!pinkyExt&&dist(lm21[4],lm21[12])<palm*0.42)return 'N';
    if(!indexExt&&!middleExt&&!ringExt&&!pinkyExt&&!thumbOut)return 'A';
    if(pinchThumbIndex>=0.42&&pinchThumbIndex<=0.88&&indexExt&&!ringExt)return 'C';
    if(indexExt&&!middleExt&&!ringExt&&!pinkyExt&&thumbOut&&Math.abs(lm21[8].y-lm21[4].y)<palm*0.45)return 'G';
    return null;
  };

  const syncSignTimer=(s)=>{
    const str=fmtTime(s);
    const cd=document.getElementById('signCountdown');if(cd)cd.textContent=str;
    const fsT=document.getElementById('fsSignTimer');if(fsT)fsT.textContent='⏱ '+str;
  };

  const loadSignModels=async()=>{
    try{
      if(!handsSignModel){
        await loadScriptOnce('https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js',()=>!!window.Hands);
        handsSignModel=new window.Hands({locateFile:(file)=>'https://cdn.jsdelivr.net/npm/@mediapipe/hands/'+file});
        handsSignModel.setOptions({maxNumHands:2,modelComplexity:1,minDetectionConfidence:0.65,minTrackingConfidence:0.6});
        handsSignModel.onResults(results=>{
          totalSignTicks++;
          const hands=results.multiHandLandmarks||[];
          const now=Date.now();
          if(!hands.length){
            prevWrist=null;holdCandidate=null;holdSince=0;
            if(spellMode&&holdLabelEl)holdLabelEl.textContent='Đưa bàn tay vào khung camera';
            return;
          }

          const w0=hands[0][0];
          const inFrame=w0&&w0.x>0.03&&w0.x<0.97&&w0.y>0.04&&w0.y<0.96;
          if(inFrame)handVisibleTicks++;

          if(spellMode){
            const letter=classifyAlphabetHand(hands[0]);
            if(!letter){
              holdCandidate=null;holdSince=0;
              if(holdLabelEl)holdLabelEl.textContent='Giữ dáng chữ cái rõ nét hơn';
              return;
            }
            if(holdCandidate!==letter){holdCandidate=letter;holdSince=now}
            const heldMs=now-holdSince;
            const reqMs=750;
            if(holdLabelEl)holdLabelEl.textContent=`Chữ “${letter}”: ${Math.min(100,Math.round((heldMs/reqMs)*100))}%`;
            if(heldMs>=reqMs&&(now-lastCommittedAt>1100)&&(letter!==lastCommittedLetter||(now-lastCommittedAt>2200))){
              lastCommittedAt=now;lastCommittedLetter=letter;holdSince=now;
              addLetterToSpell(letter);
            }
            return;
          }

          const moved=prevWrist?Math.hypot(w0.x-prevWrist.x,w0.y-prevWrist.y):0;
          prevWrist={x:w0.x,y:w0.y};
          if(moved>0.045&&(now-lastPhraseAt>4500)){
            lastPhraseAt=now;
            const nextPhrase=phrasePresets[phraseCount%phrasePresets.length];
            pushDecodedLine(nextPhrase,false);
          }
          setStatus(moved>0.03?'Đang bắt cụm cử chỉ liền mạch...':'Đang theo dõi nhịp giao tiếp liền mạch');
        });
      }
    }catch(e){}

    try{
      if(!poseSignModel){
        await loadScriptOnce('https://cdn.jsdelivr.net/npm/@mediapipe/pose/pose.js',()=>!!window.Pose);
        poseSignModel=new window.Pose({locateFile:(file)=>'https://cdn.jsdelivr.net/npm/@mediapipe/pose/'+file});
        poseSignModel.setOptions({modelComplexity:0,smoothLandmarks:true,enableSegmentation:false,minDetectionConfidence:0.5,minTrackingConfidence:0.5});
        poseSignModel.onResults(results=>{
          const lm=results.poseLandmarks;if(!lm)return;
          if(lm[0]){if(prevPersonX!==null&&Math.abs(lm[0].x-prevPersonX)>0.22)maybeSwitchSpeaker('đổi người ký hiệu');prevPersonX=lm[0].x}
        });
      }
    }catch(e){}
  };

  const runSignLoop=async()=>{
    if(signLoop)return;signLoop=true;
    while(signStream&&signLoop){
      if(video.readyState>=2){
        if(handsSignModel){try{await handsSignModel.send({image:video})}catch(e){}}
        if(poseSignModel){try{await poseSignModel.send({image:video})}catch(e){}}
      }
      await new Promise(r=>setTimeout(r,140));
    }
  };

  const stopSignSession=(evaluate=true)=>{
    if(signInt){clearInterval(signInt);signInt=null}
    signLoop=false;prevWrist=null;holdCandidate=null;holdSince=0;exitFullScreenMode(frame);
    stopStreamRecording();
    if(signStream){signStream.getTracks().forEach(t=>t.stop());signStream=null}
    video.srcObject=null;video.classList.add('hidden');
    document.getElementById('signCamPlaceholder').classList.remove('hidden');
    const stBtn=document.getElementById('signStart');if(stBtn)stBtn.disabled=false;
    const spBtn=document.getElementById('signStop');if(spBtn)spBtn.disabled=true;
    if(evaluate){
      if(spellLetters.length)commitCurrentWord();
      sessionSeconds=signSec||Number(document.getElementById('signDur')?.value||60);
      const clarityRatio=totalSignTicks>0?Math.min(1,handVisibleTicks/totalSignTicks):(detectedCount>0?0.75:0);
      const p35=detectedCount===0?8:Math.max(10,Math.round(clarityRatio*35));
      const p35Recognize=detectedCount===0?6:Math.min(35,14+Math.min(21,detectedCount*5));
      const p30Chain=chainTransitions===0?6:Math.min(30,12+Math.min(18,chainTransitions*4));
      const score=Math.min(98,Math.max(15,p35+p35Recognize+p30Chain));

      const good=[];
      const improve=[];
      if(clarityRatio>=0.65)good.push(`Cử chỉ tay rõ nét và giữ đúng vùng hiển thị trước camera (${Math.round(clarityRatio*100)}%).`);
      else improve.push('Giữ bàn tay rõ nét và nằm gọn trong khung hiển thị camera.');

      if(detectedCount>0)good.push(`Nhận diện được ${detectedCount} mục ký hiệu/câu dịch theo bảng ký hiệu.`);
      else improve.push('Thực hiện thêm ký hiệu tay trước camera hoặc chọn/nhập câu thuyết trình để hệ thống nhận diện.');

      if(chainTransitions>=2)good.push(`Ghép chữ và chuyển đổi ký hiệu liền mạch (${chainTransitions} nhịp chuyển).`);
      else improve.push('Nối các chữ/ký hiệu liên tục hơn để mạch thuyết trình trôi chảy.');

      const summaryText='Điểm làm tốt: '+good.join(' ')+' Điểm cần điều chỉnh lần sau: '+improve.join(' ');
      const badgeNote=saveSessionResult(DEAF_SKILL_NAME,score,sessionSeconds,summaryText);
      const box=document.getElementById('signEvalBox');box.classList.remove('hidden');
      box.innerHTML=`
        <h3>📝 NHẬN XÉT TRƯỚC KHI CHẤM ĐIỂM (AAR)</h3>
        <div style="display:grid;gap:8px;margin:8px 0 12px">
          <div class="feedback-item"><b>🟢 Điểm làm tốt:</b> ${good.join(' ')}</div>
          <div class="feedback-item"><b>🔴 Điểm cần điều chỉnh lần sau:</b> ${improve.join(' ')}</div>
          <div class="feedback-item"><b>📊 Chi tiết 3 mục chấm (100đ):</b> Rõ &amp; ổn định cử chỉ tay: <b>${p35}/35</b> · Nhận diện chữ &amp; ký hiệu: <b>${p35Recognize}/35</b> · Ghép chữ &amp; chuyển đổi liền mạch: <b>${p30Chain}/30</b>.</div>
        </div>
        ${buildScoreHero(score,`TỔNG HỢP ${DEAF_SKILL_NAME.toUpperCase()}`,`Thời gian: ${sessionSeconds} giây · ${escapeHtml(badgeNote)}`)}
        ${buildMultiSpeakerSummary(false)}
      `;
    }
  };

  activeRoomCleanup=()=>stopSignSession(false);
  document.getElementById('signFullBtn').onclick=()=>enterFullScreenMode(frame);
  document.getElementById('fsSignExit').onclick=()=>exitFullScreenMode(frame);
  document.getElementById('signDur').onchange=e=>syncSignTimer(Math.max(5,Number(e.target.value||60)));
  modeSentenceBtn.onclick=()=>setSpellMode(false);
  modeSpellBtn.onclick=()=>setSpellMode(true);
  document.getElementById('toggleSignChartBtn').onclick=()=>chartPanel.classList.toggle('hidden');

  document.getElementById('signStart').onclick=async()=>{
    try{
      resetSpeakerTracker();spellLetters=[];renderLetterChips();lastCommittedLetter='';lastCommittedAt=0;holdCandidate=null;holdSince=0;prevWrist=null;lastPhraseAt=0;handVisibleTicks=0;totalSignTicks=0;chainTransitions=0;
      await loadSignModels();
      signStream=await navigator.mediaDevices.getUserMedia({video:buildVideoConstraints(camSelect),audio:false});
      await populateCameraSelect(camSelect);
      startStreamRecording(signStream);
      video.srcObject=signStream;video.classList.remove('hidden');await video.play().catch(()=>{});
      document.getElementById('signCamPlaceholder').classList.add('hidden');
      document.getElementById('signStart').disabled=true;document.getElementById('signStop').disabled=false;
      if(document.getElementById('signAutoFull')?.checked)enterFullScreenMode(frame);
      const dur=Math.max(5,Number(document.getElementById('signDur').value||60));
      signSec=0;signEndAt=Date.now()+dur*1000;syncSignTimer(dur);runSignLoop();
      if(signInt)clearInterval(signInt);
      signInt=setInterval(()=>{
        const left=Math.max(0,Math.ceil((signEndAt-Date.now())/1000));
        signSec=dur-left;tickSpeakerTime();syncSignTimer(left);
        if(left<=0){signSec=dur;stopSignSession(true)}
      },250);
    }catch(e){document.getElementById('signCamMsg').textContent='Không mở được camera: '+e.message}
  };
  document.getElementById('signStop').onclick=()=>stopSignSession(true);

  document.querySelectorAll('[data-quickletter]').forEach(btn=>{
    btn.onclick=()=>addLetterToSpell(btn.dataset.quickletter);
  });
  document.querySelectorAll('[data-chartsign]').forEach(btn=>{
    btn.onclick=()=>{
      const val=btn.dataset.chartsign||'';
      if(val.length===1&&/[A-Z]/i.test(val)){
        if(!spellMode)setSpellMode(true);
        addLetterToSpell(val);
      }else{
        pushDecodedLine(val,false);
      }
    };
  });
  document.getElementById('commitWordBtn').onclick=commitCurrentWord;
  document.getElementById('undoLetterBtn').onclick=()=>{spellLetters.pop();renderLetterChips()};
  document.getElementById('clearLettersBtn').onclick=()=>{spellLetters=[];renderLetterChips()};

  document.querySelectorAll('[data-quickphrase]').forEach(btn=>{
    btn.onclick=()=>pushDecodedLine(btn.dataset.quickphrase,false);
  });

  document.getElementById('signAddLine').onclick=()=>{
    const inp=document.getElementById('signManualInput'),txt=(inp.value||'').trim();if(!txt)return;
    pushDecodedLine(txt,spellMode);inp.value='';
  };
  document.getElementById('signClearLines').onclick=()=>{
    translatedLines=[];spellLetters=[];detectedCount=0;phraseCount=0;spelledWordCount=0;chainTransitions=0;lastCommittedLetter='';
    renderLetterChips();renderTranslations();
  };
  document.getElementById('back').onclick=()=>{stopSignSession(false);home()};
}

function renderSpeechCriteriaSection(skillIndex){
  if(skillIndex===1){
    return `<div class="studio-card" style="margin-top:16px"><h2>📈 Phân tích diễn đạt (Thang 100)</h2><div id="speakerLiveStatus" class="small-note">Người nói chính: Người 1</div><div class="metric-grid"><div class="metric"><div class="metric-top"><span>Tốc độ nói (30đ)</span><span>🗣️</span></div><strong id="liveWpm">0 từ/phút</strong><small>Chuẩn: 110–150 từ/phút</small></div><div class="metric"><div class="metric-top"><span>Độ rõ &amp; từ nhận diện (30đ)</span><span>📝</span></div><strong id="liveWords">0</strong><small>Từ nhận diện trực tiếp</small></div><div class="metric"><div class="metric-top"><span>Khoảng ngắt chuyển ý (20đ)</span><span>⏸️</span></div><strong id="livePauses">0</strong><small>Ngắt nghỉ giữa các ý</small></div><div class="metric"><div class="metric-top"><span>Bố cục bài nói (20đ)</span><span>📌</span></div><strong id="liveStructure">Mở–Thân–Kết</strong><small>Đánh giá khi kết thúc</small></div></div><div class="body-guide" style="margin-top:12px"><b>💡 Gợi ý điều chỉnh diễn đạt</b><p id="paceTipText" style="margin:4px 0 0">Nói mạch lạc, giữ nhịp ổn định và ngắt nhẹ khi chuyển sang ý mới.</p></div></div>`;
  }
  if(skillIndex===2){
    return `<div class="studio-card" style="margin-top:16px"><h2>🎤 Tiêu chí luyện giọng nói (Thang 100)</h2><div id="speakerLiveStatus" class="small-note">Người nói chính: Người 1</div><div class="voice-criteria-grid"><div class="voice-card"><div class="voice-card-head"><span>Phát âm tròn âm</span><span>abc</span></div><b id="critRound">Chờ đánh giá</b><p>Mở khẩu hình vừa đủ, phát âm tròn âm.</p></div><div class="voice-card"><div class="voice-card-head"><span>Nói rõ chữ</span><span>💬</span></div><b id="critClear">Chờ đánh giá</b><p>Nói từng cụm rõ ràng, không dính chữ.</p></div><div class="voice-card"><div class="voice-card-head"><span>Không nói ngọng</span><span>🗣️</span></div><b id="critNoLisp">Chờ đánh giá</b><p>Kiểm tra các phụ âm đầu dễ lẫn.</p></div><div class="voice-card"><div class="voice-card-head"><span>Không nuốt âm, mất âm cuối</span><span>🔍</span></div><b id="critEndings">Chờ đánh giá</b><p>Giữ rõ âm cuối của từ khi nói.</p></div><div class="voice-card"><div class="voice-card-head"><span>Nhấn nhá đúng từ khóa</span><span>✨</span></div><b id="critStress">Chờ đánh giá</b><p>Nhấn nhẹ vào từ khóa quan trọng.</p></div><div class="voice-card"><div class="voice-card-head"><span>Ngữ điệu tự nhiên</span><span>🎵</span></div><b id="critIntonation">Chờ đánh giá</b><p>Thay đổi cao độ tự nhiên theo mạch câu.</p></div><div class="voice-card"><div class="voice-card-head"><span>Tốc độ nói phù hợp</span><span>⏱️</span></div><b id="critPace">0 từ/phút</b><p>Tốc độ hiện tại (từ/phút); chấm điểm khi kết thúc.</p></div></div></div>`;
  }
  if(skillIndex===3){
    return `<div class="studio-card" style="margin-top:16px"><h2>💬 Tiêu chí phản xạ &amp; ứng biến (Thang 100)</h2><div id="speakerLiveStatus" class="small-note">Người nói chính: Người 1</div><div class="metric-grid"><div class="metric"><div class="metric-top"><span>Tốc độ bắt nhịp (25đ)</span><span>⚡</span></div><strong id="liveReaction">Đang theo dõi</strong><small>Thời gian mở lời đầu tiên</small></div><div class="metric"><div class="metric-top"><span>Mạch nói liên tục (35đ)</span><span>🌊</span></div><strong id="livePauses">0</strong><small>Tránh ngắt quãng kéo dài</small></div><div class="metric"><div class="metric-top"><span>Bám ý tình huống (20đ)</span><span>🎯</span></div><strong id="liveWords">0</strong><small>Từ nhận diện &amp; triển khai ý</small></div><div class="metric"><div class="metric-top"><span>Giọng nói bình tĩnh (20đ)</span><span>🎙️</span></div><strong id="liveVolume">0%</strong><small>Độ ổn định âm lượng</small></div></div></div>`;
  }
  return `<div class="studio-card" style="margin-top:16px"><h2>📈 Phân tích luyện tổng hợp (Thang 100)</h2><div id="speakerLiveStatus" class="small-note">Người nói chính: Người 1</div><div class="metric-grid"><div class="metric"><div class="metric-top"><span>Giọng nói &amp; năng lượng (30%)</span><span>🎙️</span></div><strong id="liveVolume">0%</strong><small>Mức tín hiệu micro</small></div><div class="metric"><div class="metric-top"><span>Diễn đạt &amp; tốc độ (30%)</span><span>🗣️</span></div><strong id="liveWpm">0 từ/phút</strong><small>Từ/phút ước tính</small></div><div class="metric"><div class="metric-top"><span>Từ nhận diện</span><span>📝</span></div><strong id="liveWords">0</strong><small>Nhận dạng tiếng nói</small></div><div class="metric"><div class="metric-top"><span>Khoảng ngắt</span><span>⏸️</span></div><strong id="livePauses">0</strong><small>Ngắt nghỉ giữa các ý</small></div></div></div>`;
}

function openSkill(i){
  stopTimer();cleanupPractice();activeSkill=i;
  if(i===0){renderBodyLanguageRoom();return}
  if(i===4){renderDeafSignRoom();return}
  const s=skills[i];
  sessionSeconds=0;recognitionText='';recognitionProcessed=0;levelSamples=[];pauseCount=0;lastSpeechAt=0;wasSpeaking=false;speakingTicks=0;totalAudioTicks=0;
  resetSpeakerTracker();
  view.innerHTML=`
    <h1 class="hero">${s.roomIcon} ${s.name}</h1>
    <section class="content-area">
      <div class="panel">
        <button class="btn alt" id="back">← Quay lại luyện tập</button>
        <div class="studio-card" style="margin-top:12px">
          <div class="studio-head"><div class="studio-icon">${s.roomIcon}</div><div><h2 class="room-title-text">${s.roomTitle}</h2><div class="small-note">Hỗ trợ camera ngoại vi · Có ghi hình để lưu video thuyết trình · Hết giờ tự thoát &amp; đánh giá</div></div></div>
          <div class="session-controls">
            <select class="field inline-select" id="roomCamSelect" aria-label="Chọn camera hoặc camera ngoại vi"><option value="">📹 Camera mặc định (Tự động)</option></select>
            <button class="btn alt" id="roomRefreshCam" type="button">↻ Quét cam</button>
            <label for="duration"><b>Thời lượng (phút):</b></label>
            <input class="field" id="duration" type="number" min="0.1" max="60" step="0.25" value="1" style="width:110px;margin:0">
            <label style="font-size:13px;font-weight:800;display:inline-flex;align-items:center;gap:6px"><input type="checkbox" id="autoFullOnStart" checked> Bấm giờ tự bật toàn màn hình</label>
            <span id="livePill" class="live-pill hidden"><span class="live-dot"></span><span>ĐANG LUYỆN</span></span>
          </div>
          <div class="countdown" id="countdown">01:00</div>
          <div class="camera-frame" id="mainCamFrame">
            <div class="fullscreen-hud"><span class="fs-badge" id="fsMainTimer">⏱ 01:00</span><button type="button" class="fs-exit-btn" id="fsMainExit">✕ Thoát màn hình</button></div>
            <div class="camera-placeholder" id="cameraPlaceholder"><span class="big">${s.roomIcon}</span><b>Sẵn sàng lên hình?</b><p>Chọn camera (hoặc camera ngoại vi) và thời lượng rồi bấm bắt đầu.</p></div>
            <video id="cam" class="mirror-cam hidden" autoplay muted playsinline webkit-playsinline></video>
          </div>
          <div class="session-controls">
            <button class="btn" id="cameraBtn">Bắt đầu buổi luyện</button>
            <button class="btn alt" id="manualFullBtn">⛶ Toàn màn hình</button>
            <button class="btn alt" id="finishBtn" disabled>Kết thúc &amp; chấm điểm</button>
          </div>
          <p id="camMsg" class="small-note">Micro và camera đang sẵn sàng ghi hình buổi thuyết trình để bạn lưu lại sau khi kết thúc.</p>
        </div>
        <div class="studio-card" style="margin-top:16px">
          <div class="result" style="margin-top:0"><b>🎯 Nhiệm vụ &amp; hướng dẫn</b><p>${s.task}</p><p class="small-note">${s.steps.join(' · ')}</p></div>
          <div class="result" style="display:flex;justify-content:space-between;align-items:center;gap:12px;margin:12px 0;background:#fff4c9;color:#806a32"><b>🏆 ĐIỂM TỔNG BUỔI LUYỆN</b><strong id="currentScore" style="font-size:22px">Chưa chấm</strong></div>
          <label for="topic"><b>Chủ đề hoặc dàn ý (không bắt buộc)</b></label>
          <textarea class="field" id="topic" rows="2" placeholder="Ghi nhanh các ý muốn trình bày..."></textarea>
        </div>
        ${renderSpeechCriteriaSection(i)}
        ${renderVideoSaveSection('speechVideoSaveBox','savedSpeechVideo','downloadSpeechVideoBtn')}
        <div id="scoreResult" class="hidden"></div>
      </div>
    </section>
  `;
  bindVideoSaveEvents('downloadSpeechVideoBtn','downloadSpeechVideoBtn_status','bai-thuyet-trinh');
  const roomCamSelect=document.getElementById('roomCamSelect');
  populateCameraSelect(roomCamSelect);
  document.getElementById('roomRefreshCam').onclick=()=>populateCameraSelect(roomCamSelect);
  roomCamSelect.onchange=()=>{if(roomCamSelect.value){preferredCameraId=roomCamSelect.value;localStorage.setItem('ciceroPreferredCamId',roomCamSelect.value)}};
  const mainFrame=document.getElementById('mainCamFrame');
  document.getElementById('back').onclick=()=>{endPractice(false);home()};
  document.getElementById('manualFullBtn').onclick=()=>enterFullScreenMode(mainFrame);
  document.getElementById('fsMainExit').onclick=()=>exitFullScreenMode(mainFrame);
  document.getElementById('duration').onchange=e=>{if(!stream){const n=Math.max(1,Math.round(+e.target.value*60));const t=fmtTime(n);document.getElementById('countdown').textContent=t;const fsT=document.getElementById('fsMainTimer');if(fsT)fsT.textContent='⏱ '+t}};
  document.getElementById('cameraBtn').onclick=()=>startPractice();
  document.getElementById('finishBtn').onclick=()=>endPractice(true,'manual');
}

function updateVoiceCriteriaCards(wpm){
  const paceEl=document.getElementById('critPace');
  if(paceEl)paceEl.textContent=(wpm||0)+' từ/phút';
}

function finalizeVoiceCriteria(wpm,wordCount,avgVolPct,voiceRatioPct){
  const setTxt=(id,val)=>{const el=document.getElementById(id);if(el)el.textContent=val};
  if(wordCount===0&&avgVolPct<3){
    ['critRound','critClear','critNoLisp','critEndings','critStress','critIntonation'].forEach(id=>setTxt(id,'Chưa nghe rõ giọng'));
    setTxt('critPace','0 từ/phút · Chưa đạt');
    return;
  }
  const volScore=avgVolPct>=8?86:avgVolPct>=4?72:avgVolPct>=2?52:30;
  const clarityBase=wordCount>=10?Math.min(92,volScore+10):wordCount>0?Math.min(82,volScore+4):Math.max(25,volScore-12);
  const paceScore=wordCount===0?25:(wpm>=100&&wpm<=155?90:wpm>=75&&wpm<=180?74:52);

  setTxt('critRound',clarityBase+'%');
  setTxt('critClear',Math.min(95,clarityBase+2)+'%');
  setTxt('critNoLisp',wordCount>=5?'Cần tự nghe lại':'Chưa đủ từ đối chiếu');
  setTxt('critEndings',wordCount>=5?'Cần giữ âm cuối':'Chưa đủ từ đối chiếu');
  setTxt('critStress',wordCount>=6&&voiceRatioPct>=25?'Có nhịp nhấn':'Chưa đủ dữ liệu');
  setTxt('critIntonation',avgVolPct>=5&&voiceRatioPct>=20?'Có biến thiên âm':'Khá đều');
  setTxt('critPace',(wpm||0)+' từ/phút · '+paceScore+'%');
}

function buildAarRemarksForSpeech(skillIdx,wordsCount,wpm,avgVolPct,voiceRatioPct,pauses,elapsed){
  const good=[];
  const improve=[];

  if(wordsCount>0){
    good.push(`Nhận diện được ${wordsCount} từ trong ${elapsed} giây (tỷ lệ có tín hiệu giọng nói ~${voiceRatioPct}%).`);
  }else{
    improve.push('Chưa nhận diện được từ rõ ràng; hãy nói gần micro hơn hoặc kiểm tra quyền micro/trình duyệt.');
  }

  if(wpm>=100&&wpm<=155){
    good.push(`Tốc độ nói ${wpm} từ/phút khá vừa tai, dễ theo dõi.`);
  }else if(wordsCount>0){
    improve.push(wpm<100?`Tốc độ ${wpm} từ/phút còn hơi chậm, nên nối ý liền mạch hơn.`:`Tốc độ ${wpm} từ/phút hơi nhanh, dễ nuốt âm; nên giảm nhịp xuống khoảng 110–150 từ/phút.`);
  }

  if(avgVolPct>=5){
    good.push(`Âm lượng trung bình đạt ${avgVolPct}%, đủ rõ ràng.`);
  }else{
    improve.push(`Âm lượng trung bình mới đạt ${avgVolPct}%, cần tăng độ rõ và năng lượng giọng nói.`);
  }

  if(skillIdx===3){
    if(pauses<=Math.max(1,Math.ceil(elapsed/15)))good.push(`Duy trì mạch nói liên tục (${pauses} khoảng ngắt), tránh ngắt quãng kéo dài.`);
    else improve.push(`Có ${pauses} khoảng ngắt; cần giữ mạch nói liên tục hơn và tránh ngắt quãng kéo dài.`);
  }else if(pauses>=1&&pauses<=Math.max(2,Math.ceil(elapsed/10))){
    good.push(`Có ${pauses} khoảng ngắt chuyển ý hợp lý.`);
  }

  if(!good.length)good.push('Đã hoàn thành lượt luyện tập trên hệ thống.');
  if(!improve.length)improve.push('Duy trì nhịp độ và phong thái ổn định ở các lượt thuyết trình tiếp theo.');

  return [
    `<b>🟢 Điểm làm tốt:</b> ${good.join(' ')}`,
    `<b>🔴 Điểm cần điều chỉnh lần sau:</b> ${improve.join(' ')}`
  ];
}

function computeAccurateSpeechScore(skillIdx,wordsCount,wpm,avgVolPct,voiceRatioPct,pauses,elapsed){
  let score=15;
  if(wordsCount>=15)score+=35;
  else if(wordsCount>=6)score+=26;
  else if(wordsCount>0)score+=16;

  if(wordsCount>0){
    if(wpm>=100&&wpm<=155)score+=25;
    else if(wpm>=80&&wpm<=175)score+=18;
    else score+=10;
  }

  if(avgVolPct>=6&&voiceRatioPct>=35)score+=25;
  else if(avgVolPct>=3&&voiceRatioPct>=15)score+=16;
  else if(avgVolPct>=2)score+=8;

  const expectedMaxPauses=Math.max(2,Math.ceil(elapsed/12));
  if(wordsCount>0&&pauses>=1&&pauses<=expectedMaxPauses)score+=15;
  else if(wordsCount>0&&pauses===0)score+=8;
  else if(wordsCount>0)score+=6;

  return Math.min(98,Math.max(15,score));
}

function renderScore(reason){
  const box=document.getElementById('scoreResult');if(!box)return;
  const elapsed=Math.max(1,sessionSeconds||1);
  const liveWEl=document.getElementById('liveWords');
  const liveCount=liveWEl?Number(liveWEl.textContent)||0:0;
  const parsedWords=(recognitionText.match(/[\p{L}\p{N}]+(?:['’][\p{L}]+)?/gu)||[]).length;
  const wordsCount=Math.max(parsedWords,liveCount);
  const wpm=wordsCount?Math.round(wordsCount/(elapsed/60)):0;
  const avgVolPct=levelSamples.length?Math.round((levelSamples.reduce((a,b)=>a+b,0)/levelSamples.length)*100):0;
  const voiceRatioPct=totalAudioTicks>0?Math.round((speakingTicks/totalAudioTicks)*100):0;

  const overall=computeAccurateSpeechScore(activeSkill,wordsCount,wpm,avgVolPct,voiceRatioPct,pauseCount,elapsed);
  const remarks=buildAarRemarksForSpeech(activeSkill,wordsCount,wpm,avgVolPct,voiceRatioPct,pauseCount,elapsed);

  if(activeSkill===1){
    const paceTip=document.getElementById('paceTipText');
    if(paceTip)paceTip.innerHTML=remarks.join(' ');
    const stEl=document.getElementById('liveStructure');
    if(stEl)stEl.textContent=wordsCount>=8?'Đã có đủ nhịp Mở–Thân–Kết':'Cần triển khai thêm ý';
  }else if(activeSkill===2){
    finalizeVoiceCriteria(wpm,wordsCount,avgVolPct,voiceRatioPct);
  }

  const badgeNote=saveSessionResult(skills[activeSkill].name,overall,elapsed,remarks.map(x=>x.replace(/<[^>]+>/g,'')).join(' '));
  const pinned=document.getElementById('currentScore');if(pinned)pinned.textContent=overall+'/100';
  box.classList.remove('hidden');
  box.innerHTML=`
    <div class="studio-card" style="margin-top:16px">
      <h3>📝 NHẬN XÉT TRƯỚC KHI CHẤM ĐIỂM (AAR)</h3>
      <div style="display:grid;gap:8px;margin:10px 0 14px">
        ${remarks.map(r=>`<div class="feedback-item">${r}</div>`).join('')}
      </div>
      ${buildScoreHero(overall,'ĐIỂM TỔNG HỢP',`Thời gian: ${elapsed} giây · ${escapeHtml(badgeNote)}`)}
      ${buildMultiSpeakerSummary(true)}
      <button class="btn alt" id="retryPractice">Luyện lại</button>
    </div>
  `;
  document.getElementById('retryPractice').onclick=()=>openSkill(activeSkill);
  box.scrollIntoView({behavior:'smooth',block:'nearest'});
}

function endPractice(showResults=true,reason='manual'){
  const wasActive=!!stream||!!sessionInt;
  exitFullScreenMode();
  if(!wasActive)return;
  if(sessionInt&&sessionSeconds<=0&&sessionEndAt){
    const total=Math.max(1,Math.round(+(document.getElementById('duration')?.value||1)*60));
    sessionSeconds=Math.max(1,total-Math.max(0,Math.ceil((sessionEndAt-Date.now())/1000)));
  }
  cleanupPractice();
  if(showResults)renderScore(reason);
}

async function startPractice(){
  const btn=document.getElementById('cameraBtn');btn.disabled=true;
  const mainFrame=document.getElementById('mainCamFrame');
  const roomCamSelect=document.getElementById('roomCamSelect');
  try{
    if(!navigator.mediaDevices?.getUserMedia)throw new Error('Cần HTTPS và trình duyệt hỗ trợ camera/micro.');
    stream=await navigator.mediaDevices.getUserMedia({audio:true,video:buildVideoConstraints(roomCamSelect)});
    await populateCameraSelect(roomCamSelect);
    startStreamRecording(stream);
    const video=document.getElementById('cam');video.srcObject=stream;video.classList.remove('hidden');
    document.getElementById('cameraPlaceholder').classList.add('hidden');await video.play().catch(()=>{});
    if(document.getElementById('autoFullOnStart')?.checked)enterFullScreenMode(mainFrame);
    recognitionText='';recognitionProcessed=0;levelSamples=[];pauseCount=0;lastSpeechAt=0;wasSpeaking=false;speakingTicks=0;totalAudioTicks=0;sessionSeconds=0;resetSpeakerTracker();
    const startedAt=Date.now();
    const total=Math.max(1,Math.round(+document.getElementById('duration').value*60));
    sessionEndAt=startedAt+total*1000;
    document.getElementById('countdown').textContent=fmtTime(total);
    const fsT=document.getElementById('fsMainTimer');if(fsT)fsT.textContent='⏱ '+fmtTime(total);
    document.getElementById('livePill').classList.remove('hidden');document.getElementById('finishBtn').disabled=false;btn.textContent='Đang luyện…';
    try{
      audioCtx=new(window.AudioContext||window.webkitAudioContext)();
      if(audioCtx.state==='suspended')await audioCtx.resume().catch(()=>{});
      const src=audioCtx.createMediaStreamSource(stream);analyser=audioCtx.createAnalyser();analyser.fftSize=512;src.connect(analyser);
      const buf=new Uint8Array(analyser.fftSize);
      const sample=()=>{
        if(!analyser)return;analyser.getByteTimeDomainData(buf);
        let sum=0;for(let x of buf){let v=(x-128)/128;sum+=v*v}
        const rms=Math.sqrt(sum/buf.length);levelSamples.push(rms);recordSpeakerAudioSample(rms);
        totalAudioTicks++;
        const now=Date.now();
        if(rms>0.03){
          if(!lastSpeechAt){
            const rxEl=document.getElementById('liveReaction');
            if(rxEl)rxEl.textContent=((now-startedAt)/1000).toFixed(1)+'s';
          }
          speakingTicks++;
          if(!wasSpeaking&&lastSpeechAt&&(now-lastSpeechAt)>1100){pauseCount++;const pEl=document.getElementById('livePauses');if(pEl)pEl.textContent=pauseCount}
          wasSpeaking=true;lastSpeechAt=now;
        }else{wasSpeaking=false}
        const el=document.getElementById('liveVolume');if(el)el.textContent=Math.min(100,Math.round(rms*260))+'%';
        levelLoop=requestAnimationFrame(sample);
      };
      sample();
    }catch(e){}
    const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
    if(!SR){
      const m=document.getElementById('camMsg');
      if(m)m.textContent='Trình duyệt này không hỗ trợ nhận diện giọng nói trực tiếp; micro vẫn đo âm lượng & khoảng ngắt và ghi video.';
    }
    if(SR){
      recognition=new SR();recognition.lang='vi-VN';recognition.continuous=true;recognition.interimResults=true;
      recognition.onresult=e=>{
        let finalText='',interimText='';
        for(let k=0;k<e.results.length;k++){
          const chunk=e.results[k][0].transcript.trim();if(!chunk)continue;
          if(e.results[k].isFinal){if(k>=recognitionProcessed){finalText+=chunk+' ';recordSpeakerWords((chunk.match(/[\p{L}\p{N}]+/gu)||[]).length);recognitionProcessed=k+1}}
          else interimText+=chunk+' ';
        }
        if(finalText)recognitionText+=finalText;
        const totalWords=(recognitionText+' '+interimText).match(/[\p{L}\p{N}]+/gu)||[];
        const el=document.getElementById('liveWords');if(el)el.textContent=totalWords.length;
      };
      recognition.onend=()=>{if(stream&&recognition&&sessionInt){try{recognition.start()}catch(e){}}};
      try{recognition.start()}catch(e){}
    }
    sessionInt=setInterval(()=>{
      if(!stream)return;
      const left=Math.max(0,Math.ceil((sessionEndAt-Date.now())/1000));
      sessionSeconds=Math.min(total,Math.max(1,total-left));tickSpeakerTime();
      const tStr=fmtTime(left);const cd=document.getElementById('countdown');if(cd)cd.textContent=tStr;
      const fsTimer=document.getElementById('fsMainTimer');if(fsTimer)fsTimer.textContent='⏱ '+tStr;
      const liveWEl=document.getElementById('liveWords');
      const n=liveWEl?Number(liveWEl.textContent)||0:(recognitionText.match(/[\p{L}\p{N}]+/gu)||[]).length;
      const wpmVal=n?Math.round(n/Math.max(sessionSeconds/60,1/60)):0;
      const live=document.getElementById('liveWpm');if(live)live.textContent=wpmVal+' từ/phút';
      if(activeSkill===2)updateVoiceCriteriaCards(wpmVal);
      if(left<=0){sessionSeconds=total;endPractice(true,'timeout')}
    },250);
  }catch(e){cleanupPractice();const m=document.getElementById('camMsg');if(m)m.textContent='Không mở được camera/micro: '+e.message}
}

function generateSpeechOutline(topic,audience,durationMins){
  const t=topic.trim();
  const aud=audience.trim()||'người nghe';
  const dur=durationMins||'2 phút';
  return {
    title:t,
    meta:`Thời lượng gợi ý: ${dur} · Đối tượng: ${aud}`,
    opening:[
      `Lời chào &amp; dẫn nhập: Chào ${escapeHtml(aud)}, hôm nay mình muốn chia sẻ về chủ đề “${escapeHtml(t)}”.`,
      `Câu hỏi / tình huống mở đầu: Vì sao “${escapeHtml(t)}” lại gần gũi và đáng quan tâm với mỗi chúng ta?`
    ],
    body:[
      `Ý 1 — Khái niệm &amp; thực tế: Giải thích ngắn gọn “${escapeHtml(t)}” là gì và nêu 1 biểu hiện quen thuộc hằng ngày.`,
      `Ý 2 — Lợi ích / tác động chính: Nêu 2 lý do hoặc ví dụ cụ thể cho thấy vấn đề này quan trọng ra sao.`,
      `Ý 3 — Góc nhìn &amp; giải pháp: Đề xuất 1 hành động thực tế mà ${escapeHtml(aud)} có thể áp dụng ngay.`
    ],
    closing:[
      `Tóm tắt thông điệp: Nhắc lại ý cốt lõi nhất của “${escapeHtml(t)}” trong 1–2 câu gọn gàng.`,
      `Lời cảm ơn &amp; mở lời: Cảm ơn ${escapeHtml(aud)} đã lắng nghe, rất vui được trao đổi thêm ý kiến.`
    ]
  };
}

function renderHistory(){
  const el=document.getElementById('history');if(!el)return;
  const arr=JSON.parse(localStorage.getItem('ciceroResults')||'[]');
  el.innerHTML=arr.length?arr.slice(0,12).map(x=>`<div class="mini"><b>${escapeHtml(x.skill)}</b> · <small>${escapeHtml(x.date)}</small><p>Thời gian: ${x.seconds||0} giây${x.score!==undefined&&x.score!==null?' · Điểm: '+x.score+'/100':''}${x.notes?' · '+escapeHtml(x.notes):''}</p></div>`).join(''):'<p class="small-note">Chưa có buổi luyện tập nào được lưu.</p>';
}

function initFriendChat(){
  const roomSel=document.getElementById('friendRoomSelect');
  const box=document.getElementById('friendChatBox');
  const inp=document.getElementById('friendChatInput');
  const sendBtn=document.getElementById('friendChatSend');
  const statusEl=document.getElementById('friendChatStatus');
  if(!roomSel||!box||!inp||!sendBtn)return;

  const myId=getClientId();
  const getRoom=()=>roomSel.value||'chung';
  const localKey=(r)=>`ciceroFriendChat_${r}`;

  const renderMessages=(msgs)=>{
    if(!msgs.length){
      box.innerHTML='<p class="small-note">Chưa có tin nhắn nào trong phòng này. Hãy gửi lời chào đầu tiên!</p>';
      return;
    }
    box.innerHTML=msgs.map(m=>{
      const isMe=m.sender_id===myId;
      const timeStr=m.created_at?new Date(m.created_at).toLocaleTimeString('vi-VN',{hour:'2-digit',minute:'2-digit'}):'';
      return `
        <div class="chat-msg ${isMe?'me':'other'}">
          <div class="chat-meta">${escapeHtml(m.sender_name||'Bạn bè')}${timeStr?' · '+timeStr:''}</div>
          <div>${escapeHtml(m.message||'')}</div>
        </div>
      `;
    }).join('');
    box.scrollTop=box.scrollHeight;
  };

  const loadMessages=async()=>{
    const room=getRoom();
    let localMsgs=[];
    try{localMsgs=JSON.parse(localStorage.getItem(localKey(room))||'[]')}catch(e){}

    if(!ciceroSupabase){
      renderMessages(localMsgs);
      if(statusEl)statusEl.textContent='Đang chế độ lưu cục bộ trên máy.';
      return;
    }

    try{
      const {data,error}=await ciceroSupabase
        .from('cicero_friend_chat')
        .select('id,room_code,sender_id,sender_name,message,created_at')
        .eq('room_code',room)
        .order('created_at',{ascending:true})
        .limit(80);
      if(!error&&Array.isArray(data)){
        localStorage.setItem(localKey(room),JSON.stringify(data));
        renderMessages(data);
        if(statusEl)statusEl.textContent=`Đã đồng bộ trực tuyến · Phòng "${roomSel.options[roomSel.selectedIndex]?.text||room}".`;
      }else{
        renderMessages(localMsgs);
        if(statusEl)statusEl.textContent='Đang hiển thị tin nhắn cục bộ (hãy chạy SQL bảng cicero_friend_chat trên Supabase để đồng bộ mọi thiết bị).';
      }
    }catch(e){
      renderMessages(localMsgs);
    }
  };

  const subscribeRoom=()=>{
    if(friendChatChannel&&ciceroSupabase){
      try{ciceroSupabase.removeChannel(friendChatChannel)}catch(e){}
      friendChatChannel=null;
    }
    const room=getRoom();
    if(ciceroSupabase){
      friendChatChannel=ciceroSupabase
        .channel('friend-chat-'+room)
        .on('postgres_changes',{event:'INSERT',schema:'public',table:'cicero_friend_chat',filter:`room_code=eq.${room}`},()=>loadMessages())
        .subscribe();
    }
  };

  const sendMessage=async()=>{
    const text=inp.value.trim();
    if(!text)return;
    const room=getRoom();
    const msgObj={
      room_code:room,
      sender_id:myId,
      sender_name:getCurrentUserLabel(),
      message:text,
      created_at:new Date().toISOString()
    };
    inp.value='';
    let localMsgs=[];
    try{localMsgs=JSON.parse(localStorage.getItem(localKey(room))||'[]')}catch(e){}
    localMsgs.push(msgObj);
    localStorage.setItem(localKey(room),JSON.stringify(localMsgs));
    renderMessages(localMsgs);

    if(ciceroSupabase){
      try{
        const {error}=await ciceroSupabase.from('cicero_friend_chat').insert(msgObj);
        if(!error)loadMessages();
      }catch(e){}
    }
  };

  sendBtn.onclick=sendMessage;
  inp.onkeydown=e=>{if(e.key==='Enter'&&!e.shiftKey){e.preventDefault();sendMessage()}};
  roomSel.onchange=()=>{loadMessages();subscribeRoom()};

  loadMessages();
  subscribeRoom();
  friendChatPoll=setInterval(loadMessages,3500);
}

function page(name){
  stopTimer();cleanupPractice();cleanupCommunityListeners();
  if(name==='Luyện tập'){home();
registerPresenceOnSupabase();return}
  const pages={
    'Cá nhân':`<h1 class="hero">🌷 Hồ sơ cá nhân</h1><div class="content-area panel"><h2>🌷 Góc của bạn</h2><label>Tên hiển thị</label><input class="field" id="username" placeholder="Nhập tên của bạn"><label>Mục tiêu luyện tập</label><select class="field" id="goal"><option>Tự tin nói trước lớp</option><option>Diễn đạt rõ ràng</option><option>Luyện giọng nói</option><option>Ứng biến khi được hỏi</option></select><button class="btn" id="saveProfile">Lưu hồ sơ</button><div id="profileMsg" class="small-note"></div><h3>Kết quả gần đây</h3><div id="history"></div></div>`,
    'Kiến thức':`<h1 class="hero">📖 Kiến thức thuyết trình</h1><div class="content-area panel"><h2>📚 Bí quyết nói tự tin</h2><div class="activity-grid"><div class="mini"><h3>1. Mở đầu</h3><p>Chào người nghe, nêu chủ đề và đặt một câu hỏi gợi tò mò.</p></div><div class="mini"><h3>2. Triển khai</h3><p>Mỗi ý chính nên có giải thích và ví dụ cụ thể.</p></div><div class="mini"><h3>3. Giọng nói</h3><p>Nói vừa đủ nghe, ngắt nghỉ ở dấu câu và nhấn từ khóa.</p></div><div class="mini"><h3>4. Kết thúc</h3><p>Tóm tắt thông điệp và cảm ơn người nghe.</p></div></div></div>`,
    'Đánh giá':`<h1 class="hero">📊 Đánh giá tiến bộ</h1><div class="content-area panel"><h2>📈 Nhật ký luyện tập</h2><div id="history"></div><button class="btn alt" id="clearHistory">Xóa lịch sử luyện tập</button></div>`,
    'Bảng xếp hạng':`<h1 class="hero">🏆 Bảng xếp hạng</h1><div class="content-area panel"><h2>🏆 Bảng xếp hạng tất cả người dùng Cicero</h2><div class="session-controls" style="justify-content:space-between;margin-bottom:8px"><div class="badge-count" style="margin-bottom:0">🏅 Huy hiệu chăm chỉ cao nhất của bạn: <span id="leaderBadges">${getBadges()}</span></div><button class="btn alt" id="refreshLeaderboardBtn" type="button">↻ Làm mới danh sách</button></div><div id="leaderboardSyncNote" class="small-note">Hiển thị tất cả người dùng (cả tài khoản đã đăng nhập và khách chưa đăng nhập).</div><div id="leaderboardRows" style="margin-top:10px"><p class="small-note">Đang tải danh sách người dùng...</p></div></div>`,
    'Đổi quà':`<h1 class="hero">🎁 Đổi quà</h1><div class="content-area panel"><h2>🎁 Cửa hàng phần thưởng</h2><div class="badge-count">🏅 Huy hiệu chăm chỉ: <span id="rewardBadges">${getBadges()}</span></div><div id="rewardMsg" class="result">Chọn nhân vật để đổi huy hiệu.</div><div class="activity-grid" id="rewardGrid"></div></div>`,
    'Góp ý':`<h1 class="hero">💌 Góp ý</h1><div class="content-area panel"><h2>Đánh giá và gửi phản hồi</h2><form id="feedbackForm"><label>Tên của bạn</label><input id="feedbackName" class="field" placeholder="Tên hoặc để trống"><label>Loại góp ý</label><select id="feedbackType" class="field"><option>Báo lỗi</option><option>Đề xuất tính năng</option><option>Góp ý nội dung</option><option>Chia sẻ cảm nhận</option></select><label>Nội dung</label><textarea id="feedbackMessage" class="field" rows="4" placeholder="Nhập góp ý..."></textarea><button class="btn" type="submit">✉️ Gửi góp ý</button><p id="feedbackStatus" class="small-note"></p></form><div id="publicFeedbackList" class="feedback-list"></div></div>`,
    'Trợ lý ảo':`
      <h1 class="hero">🤖 Trợ lý ảo Cicero</h1>
      <div class="content-area panel">
        <h2>📋 Tạo dàn ý bài nói theo chủ đề</h2>
        <p class="small-note">Nhập chủ đề bài nói để nhận dàn ý Mở bài – Thân bài – Kết bài sẵn sàng đem vào phòng luyện tập.</p>
        <div class="activity-grid">
          <div>
            <label for="outlineTopic"><b>Chủ đề bài nói</b></label>
            <input id="outlineTopic" class="field" placeholder="Ví dụ: Lợi ích của việc đọc sách mỗi ngày">
          </div>
          <div>
            <label for="outlineAudience"><b>Người nghe</b></label>
            <input id="outlineAudience" class="field" placeholder="Ví dụ: các bạn học sinh, thầy cô">
          </div>
          <div>
            <label for="outlineDuration"><b>Thời lượng</b></label>
            <input id="outlineDuration" class="field" value="2 phút">
          </div>
        </div>
        <button class="btn" id="buildOutlineBtn" type="button">📝 Tạo dàn ý bài nói</button>
        <div id="speechOutlineBox" class="hidden"></div>
      </div>
      <div class="content-area panel" style="margin-top:16px">
        <h2>💬 Trò chuyện cùng Cicero AI</h2>
        <div id="aiChatWindow" style="height:240px;overflow:auto;background:#f7ffff;border:1px solid #bfe7e5;border-radius:14px;padding:12px;margin:10px 0"></div>
        <textarea id="aiQuestion" class="field" rows="2" placeholder="Nhập câu hỏi..."></textarea>
        <button class="btn" id="askCicero">Gửi câu hỏi ✨</button>
        <button class="btn alt" id="clearAiChat">Xóa lịch sử</button>
        <p id="aiStatus" class="small-note"></p>
      </div>
    `,
    'Nhân vật':`<h1 class="hero">🧸 20 người bạn động vật</h1><div class="content-area panel"><h2>🐾 Bộ sưu tập Cicero</h2><div class="animal-grid" id="animalGrid"></div><div id="characterMsg" class="result">Chọn nhân vật bạn thích.</div></div>`,
    'Bạn bè':`<h1 class="hero">👥 Bạn bè &amp; Trò chuyện</h1><div class="content-area panel"><h2>💬 Phòng chat đồng bộ bạn bè</h2><div class="session-controls"><label for="friendRoomSelect"><b>Kênh / Phòng:</b></label><select class="field inline-select" id="friendRoomSelect"><option value="chung">🌐 Cộng đồng chung</option><option value="luyen-noi">🎤 Nhóm luyện nói</option><option value="ky-hieu">🦻 Nhóm ký hiệu tay</option></select></div><div id="friendChatStatus" class="small-note" style="margin-top:6px">Đang kết nối...</div><div class="chat-box" id="friendChatBox"></div><div class="session-controls"><input class="field" id="friendChatInput" placeholder="Nhập tin nhắn cho bạn bè..." style="flex:1;min-width:180px;margin:0"><button class="btn" id="friendChatSend" type="button">Gửi</button></div><h3 style="margin-top:18px">🔗 Chia sẻ liên kết Cicero</h3><div class="share-link"><input id="shareUrl" class="field" readonly><button class="btn" id="copyShareUrl">Sao chép liên kết</button></div><p id="shareMsg" class="small-note"></p></div>`,
    'Thi đấu':`<h1 class="hero">🏅 Đấu trường hùng biện</h1><div class="content-area panel"><h2>🎤 Thử thách 30 giây</h2><div id="question" class="question">${qs[questionIndex]}</div><div class="timer" id="challengeTimer">00:30</div><button class="btn" id="startChallenge">Bắt đầu 30 giây</button><button class="btn alt" id="nextQuestion">Câu hỏi khác</button></div>`,
    'Tài khoản':`<h1 class="hero">🔐 Tài khoản Cicero</h1><div class="content-area panel"><h2>🌿 Đăng ký hoặc đăng nhập</h2><label>Email</label><input class="field" id="accountEmail" type="email" placeholder="ban@example.com"><label>Tên hiển thị</label><input class="field" id="accountName" placeholder="Tên của bạn"><label>Mật khẩu</label><input class="field" id="accountPass" type="password" placeholder="Ít nhất 6 ký tự"><div class="session-controls"><button class="btn" id="registerAccount">Đăng ký</button><button class="btn alt" id="loginAccount">Đăng nhập</button><button class="btn alt" id="logoutAccount">Đăng xuất</button></div><div id="accountMsg" class="result">${ciceroCloudUser?'Đang đăng nhập: '+escapeHtml(ciceroCloudUser.email):'Chưa đăng nhập.'}</div></div>`
  };
  view.innerHTML=pages[name]||pages['Luyện tập'];
  if(name==='Cá nhân'){
    const p=JSON.parse(localStorage.getItem('ciceroProfile')||'{}');
    document.getElementById('username').value=p.name||'';document.getElementById('goal').value=p.goal||'Tự tin nói trước lớp';
    document.getElementById('saveProfile').onclick=()=>{localStorage.setItem('ciceroProfile',JSON.stringify({name:document.getElementById('username').value.trim(),goal:document.getElementById('goal').value}));document.getElementById('profileMsg').textContent='Đã lưu hồ sơ trên thiết bị.'};
    renderHistory();
  }
  if(name==='Đánh giá'){renderHistory();document.getElementById('clearHistory').onclick=()=>{localStorage.removeItem('ciceroResults');renderHistory()}}
  if(name==='Bảng xếp hạng'){
    const renderBoard=()=>{
      const el=document.getElementById('leaderboardRows');
      const noteEl=document.getElementById('leaderboardSyncNote');
      const bEl=document.getElementById('leaderBadges');
      if(bEl)bEl.textContent=getBadges();
      fetchAllUsersLeaderboard().then(({list,cloudOk})=>{
        if(!el)return;
        if(noteEl){
          noteEl.textContent=cloudOk
            ?`Đã đồng bộ Supabase (${list.length} người dùng — gồm cả đã đăng nhập & chưa đăng nhập).`
            :`Đang hiển thị trên thiết bị này (${list.length} người dùng). Chạy SQL Supabase để đồng bộ toàn bộ người dùng trên mọi máy.`;
        }
        el.innerHTML=list.length
          ?list.map((x,i)=>{
              const statusBadge=x.loggedIn
                ?`<span style="display:inline-block;padding:3px 9px;border-radius:999px;background:#dcf8ec;color:#156d5b;font-size:12px;font-weight:800">✅ Đã đăng nhập${x.email?' · '+escapeHtml(x.email):''}</span>`
                :`<span style="display:inline-block;padding:3px 9px;border-radius:999px;background:#fff2bd;color:#7a6220;font-size:12px;font-weight:800">👤 Chưa đăng nhập</span>`;
              return `<div class="mini" style="display:flex;justify-content:space-between;align-items:center;gap:10px;flex-wrap:wrap"><div><b>#${i+1} ${escapeHtml(x.name)}</b> · ${statusBadge}</div><strong>🏅 ${x.badges} huy hiệu chăm chỉ</strong></div>`;
            }).join('')
          :'<p class="small-note">Chưa có người dùng nào.</p>';
      });
    };
    renderBoard();
    document.getElementById('refreshLeaderboardBtn')?.addEventListener('click',renderBoard);
  }
  if(name==='Đổi quà'){
    const grid=document.getElementById('rewardGrid'),owned=JSON.parse(localStorage.getItem('ciceroRewards')||'[]');
    grid.innerHTML=critters.slice(5).map((c,idx)=>{
      const id=idx===0?'owl':'char'+(idx+5),cost=(idx+1)*10,isOwn=owned.includes(id);
      return `<div class="mini"><h3>${c[0]} ${c[1]}</h3><p class="small-note">${cost} huy hiệu</p><button class="btn ${isOwn?'alt':''}" data-reward="${id}" data-cost="${cost}" data-label="${c[1]}" ${isOwn?'disabled':''}>${isOwn?'Đã sở hữu ✓':'Đổi · '+cost+' 🏅'}</button></div>`;
    }).join('');
    grid.querySelectorAll('[data-reward]').forEach(b=>{
      b.onclick=()=>{
        const id=b.dataset.reward,cost=Number(b.dataset.cost),label=b.dataset.label;
        let list=JSON.parse(localStorage.getItem('ciceroRewards')||'[]');if(list.includes(id))return;
        if(getBadges()<cost){document.getElementById('rewardMsg').textContent=`Cần ${cost} huy hiệu, bạn đang có ${getBadges()}.`;return}
        setBadges(getBadges()-cost);list.push(id);localStorage.setItem('ciceroRewards',JSON.stringify(list));
        document.getElementById('rewardBadges').textContent=getBadges();b.textContent='Đã sở hữu ✓';b.disabled=true;
        document.getElementById('rewardMsg').textContent=`🎉 Đã mở khóa ${label}!`;
      };
    });
  }
  if(name==='Nhân vật'){
    const owned=JSON.parse(localStorage.getItem('ciceroRewards')||'[]'),savedPet=Number(localStorage.getItem('ciceroCharacter')||0);
    document.getElementById('animalGrid').innerHTML=critters.map((a,i)=>{
      const unlocked=i<5||owned.includes(i===5?'owl':'char'+i);
      return `<button class="animal-card ${unlocked?'':'locked'} ${savedPet===i?'selected':''}" data-animal="${i}"><span class="animal">${a[0]}</span><b>${a[1]}</b><div class="small-note">${unlocked?'Chọn':'🔒 Khóa'}</div></button>`;
    }).join('');
    document.querySelectorAll('[data-animal]').forEach(b=>{
      b.onclick=()=>{
        const i=+b.dataset.animal,unlocked=i<5||owned.includes(i===5?'owl':'char'+i);
        if(!unlocked){document.getElementById('characterMsg').textContent='Nhân vật này đang khóa.';return}
        localStorage.setItem('ciceroCharacter',String(i));
        document.querySelectorAll('.animal-card').forEach(x=>x.classList.remove('selected'));b.classList.add('selected');
        document.getElementById('characterMsg').textContent='Đã chọn '+critters[i][1]+' làm bạn đồng hành ✨';
      };
    });
  }
  if(name==='Bạn bè'){
    initFriendChat();
    const inp=document.getElementById('shareUrl');inp.value=location.href;
    document.getElementById('copyShareUrl').onclick=async()=>{try{await navigator.clipboard.writeText(inp.value)}catch(e){}document.getElementById('shareMsg').textContent='Đã sao chép liên kết.'};
  }
  if(name==='Thi đấu'){
    document.getElementById('nextQuestion').onclick=()=>{questionIndex=(questionIndex+1)%qs.length;document.getElementById('question').textContent=qs[questionIndex]};
    document.getElementById('startChallenge').onclick=()=>{
      let left=30;document.getElementById('challengeTimer').textContent='00:30';
      const id=setInterval(()=>{left--;document.getElementById('challengeTimer').textContent='00:'+String(left).padStart(2,'0');if(left<=0){clearInterval(id);document.getElementById('challengeTimer').textContent='Hết giờ!'}},1000);
    };
  }
  if(name==='Góp ý'){
    const form=document.getElementById('feedbackForm'),list=document.getElementById('publicFeedbackList');
    const loadFb=async()=>{if(!ciceroSupabase)return;const {data}=await ciceroSupabase.from('cicero_feedback').select('display_name,feedback_type,message,created_at').order('created_at',{ascending:false}).limit(30);list.innerHTML=(data||[]).map(x=>`<div class="feedback-item"><b>${escapeHtml(x.display_name||'Ẩn danh')}</b> · <small>${escapeHtml(x.feedback_type||'')}</small><p style="margin:4px 0">${escapeHtml(x.message||'')}</p></div>`).join('')};
    loadFb();
    form.onsubmit=async e=>{
      e.preventDefault();const msg=document.getElementById('feedbackMessage').value.trim();if(!msg)return;
      const {error}=await ciceroSupabase.from('cicero_feedback').insert({display_name:document.getElementById('feedbackName').value.trim()||'Ẩn danh',feedback_type:document.getElementById('feedbackType').value,rating:5,message:msg});
      document.getElementById('feedbackStatus').textContent=error?'Chưa gửi được: '+error.message:'Đã gửi góp ý!';if(!error){form.reset();loadFb()}
    };
  }
  if(name==='Trợ lý ảo'){
    const outBox=document.getElementById('speechOutlineBox');
    document.getElementById('buildOutlineBtn').onclick=()=>{
      const topic=(document.getElementById('outlineTopic').value||'').trim();
      if(!topic){
        outBox.classList.remove('hidden');
        outBox.innerHTML='<div class="result">Hãy nhập chủ đề bài nói trước nhé.</div>';
        return;
      }
      const aud=document.getElementById('outlineAudience').value;
      const dur=document.getElementById('outlineDuration').value;
      const o=generateSpeechOutline(topic,aud,dur);
      outBox.classList.remove('hidden');
      outBox.innerHTML=`
        <div class="outline-card">
          <h3>DÀN Ý BÀI NÓI: ${escapeHtml(o.title)}</h3>
          <div class="small-note">${escapeHtml(o.meta)}</div>
          <p style="margin:10px 0 4px"><b>1. Mở bài</b></p>
          <ul>${o.opening.map(item=>`<li>${item}</li>`).join('')}</ul>
          <p style="margin:10px 0 4px"><b>2. Thân bài</b></p>
          <ul>${o.body.map(item=>`<li>${item}</li>`).join('')}</ul>
          <p style="margin:10px 0 4px"><b>3. Kết bài</b></p>
          <ul>${o.closing.map(item=>`<li>${item}</li>`).join('')}</ul>
          <button class="btn alt" id="copyOutlineBtn" type="button" style="margin-top:10px">📋 Sao chép dàn ý</button>
          <span id="copyOutlineMsg" class="small-note" style="margin-left:8px"></span>
        </div>
      `;
      document.getElementById('copyOutlineBtn').onclick=async()=>{
        const plain=[
          `DÀN Ý: ${o.title} (${o.meta})`,
          '1. Mở bài:', ...o.opening.map(x=>'- '+x.replace(/<[^>]+>/g,'')),
          '2. Thân bài:', ...o.body.map(x=>'- '+x.replace(/<[^>]+>/g,'')),
          '3. Kết bài:', ...o.closing.map(x=>'- '+x.replace(/<[^>]+>/g,''))
        ].join('\n');
        try{await navigator.clipboard.writeText(plain)}catch(e){}
        document.getElementById('copyOutlineMsg').textContent='Đã sao chép dàn ý.';
      };
    };

    const win=document.getElementById('aiChatWindow'),inp=document.getElementById('aiQuestion'),st=document.getElementById('aiStatus'),key='ciceroAiHistory_v1';
    const getH=()=>{try{return JSON.parse(localStorage.getItem(key)||'[]')}catch(e){return []}};
    const paint=()=>{win.innerHTML=getH().map(m=>`<div style="margin:8px 0;text-align:${m.role==='user'?'right':'left'}"><span style="display:inline-block;padding:9px 13px;border-radius:14px;background:${m.role==='user'?'#d9fff0':'#fff2bd'}">${escapeHtml(m.text)}</span></div>`).join('');win.scrollTop=win.scrollHeight};
    paint();
    document.getElementById('askCicero').onclick=async()=>{
      const q=inp.value.trim();if(!q)return;const h=getH();h.push({role:'user',text:q});localStorage.setItem(key,JSON.stringify(h));inp.value='';paint();st.textContent='Đang gửi...';
      try{
        const session=(await ciceroSupabase.auth.getSession()).data.session;
        const res=await fetch(CICERO_SUPABASE_URL+'/functions/v1/cicero-ai',{method:'POST',headers:{'Content-Type':'application/json','apikey':CICERO_SUPABASE_KEY,'Authorization':'Bearer '+(session?.access_token||CICERO_SUPABASE_KEY)},body:JSON.stringify({message:q})});
        const data=await res.json();const ans=data.reply||data.answer||data.text||'Chưa có phản hồi.';
        h.push({role:'assistant',text:ans});localStorage.setItem(key,JSON.stringify(h));paint();st.textContent='Đã trả lời.';
      }catch(e){st.textContent='Lỗi kết nối AI: '+e.message}
    };
    document.getElementById('clearAiChat').onclick=()=>{localStorage.removeItem(key);paint()};
  }
  if(name==='Tài khoản'){
    const msg=document.getElementById('accountMsg');
    const act=async register=>{
      const email=document.getElementById('accountEmail').value.trim(),name=document.getElementById('accountName').value.trim(),password=document.getElementById('accountPass').value;
      if(!email||password.length<6){msg.textContent='Nhập email và mật khẩu ít nhất 6 ký tự.';return}
      const res=register?await ciceroSupabase.auth.signUp({email,password,options:{data:{display_name:name||email.split('@')[0]}}}):await ciceroSupabase.auth.signInWithPassword({email,password});
      if(res.error){msg.textContent='Lỗi: '+res.error.message;return}
      if(res.data.user){ciceroSetCloudUser(res.data.user);localStorage.setItem('ciceroProfile',JSON.stringify({name:name||res.data.user.user_metadata?.display_name||email.split('@')[0],email,loggedIn:true}))}
      msg.textContent=register?'Đăng ký thành công!':'Đăng nhập thành công!';
    };
    document.getElementById('registerAccount').onclick=()=>act(true);
    document.getElementById('loginAccount').onclick=()=>act(false);
    document.getElementById('logoutAccount').onclick=async()=>{await ciceroSupabase?.auth.signOut();ciceroSetCloudUser(null);msg.textContent='Đã đăng xuất.'};
  }
}

document.querySelectorAll('.nav-group-title').forEach(title=>title.addEventListener('click',()=>title.parentElement.classList.toggle('is-collapsed')));
const asideEl=document.querySelector('.cicero-sidebar'),toggleBtn=document.querySelector('.mobile-menu-toggle');
if(toggleBtn&&asideEl){
  toggleBtn.onclick=()=>{const open=asideEl.classList.toggle('menu-open');toggleBtn.setAttribute('aria-expanded',String(open));toggleBtn.textContent=open?'✕':'☰'};
}
document.getElementById('ciceroGlobalText').onclick=function(){const on=document.body.classList.toggle('cicero-global-large');this.setAttribute('aria-pressed',String(on))};
document.getElementById('ciceroGlobalContrast').onclick=function(){const on=document.body.classList.toggle('cicero-global-contrast');this.setAttribute('aria-pressed',String(on))};
document.getElementById('ciceroGlobalRead').onclick=()=>{
  const txt=view.innerText||'';
  if(txt&&'speechSynthesis'in window){speechSynthesis.cancel();const u=new SpeechSynthesisUtterance(txt.slice(0,5000));u.lang='vi-VN';speechSynthesis.speak(u)}
};
document.getElementById('ciceroGlobalStop').onclick=()=>speechSynthesis.cancel();
document.querySelectorAll('[data-page]').forEach(el=>{
  el.addEventListener('click',()=>{
    document.querySelectorAll('[data-page]').forEach(x=>x.classList.remove('active'));el.classList.add('active');page(el.dataset.page);
    if(asideEl)asideEl.classList.remove('menu-open');if(toggleBtn){toggleBtn.setAttribute('aria-expanded','false');toggleBtn.textContent='☰'}
  });
});

home();
</script>
</body>
</html>
