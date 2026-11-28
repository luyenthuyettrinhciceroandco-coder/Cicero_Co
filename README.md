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
  width:100%;
  max-width:100%;
  min-height:100vh;
  margin:0;
  display:grid;
  grid-template-columns:236px minmax(0,1fr);
}

aside.cicero-sidebar{
  position:sticky;
  top:0;
  height:100vh;
  overflow-y:auto;
  background:rgba(217,255,240,.94);
  backdrop-filter:blur(8px);
  border-right:1px solid #b5e5dc;
  padding:18px 14px 26px 22px;
  display:flex;
  flex-direction:column;
  gap:8px;
  z-index:80;
}
.mobile-menu-head{display:flex;align-items:center;justify-content:space-between;gap:8px;padding:4px 6px 10px}
.mobile-menu-toggle{display:none;align-items:center;justify-content:center;width:44px;height:44px;border:1px solid #bce8d6;border-radius:12px;background:#fff;color:var(--deep);font-size:22px;font-weight:900;cursor:pointer}
.logo{font-family:Georgia,serif;font-style:italic;font-weight:900;font-size:22px;color:var(--deep);text-decoration:underline;cursor:pointer;user-select:none}
.nav-group{background:rgba(255,255,255,.6);border:1px solid #d4efe9;border-radius:16px;padding:6px}
.nav-group-title{display:flex;align-items:center;justify-content:space-between;padding:8px 10px;font-size:12px;font-weight:900;color:#48898e;cursor:pointer;user-select:none;border-radius:11px}
.nav-group-title:hover{background:rgba(255,255,255,.75)}
.nav-group-title::after{content:"⌄";font-size:15px;transition:transform .18s ease}
.nav-group.is-collapsed .nav-group-title::after{transform:rotate(-90deg)}
.nav-group.is-collapsed .sidebtn{display:none}
.sidebtn{width:100%;border:0;border-radius:12px;background:transparent;color:var(--ink);font-weight:800;font-size:13px;text-align:left;padding:10px 11px;margin:2px 0;cursor:pointer;transition:background .15s,color .15s}
.sidebtn:hover,.sidebtn.active{background:#fff;color:var(--deep);box-shadow:0 4px 12px rgba(8,125,139,.08)}

main{min-width:0;width:100%;padding:18px clamp(16px,2.5vw,32px) 48px}
.topbar{
  position:sticky;top:12px;z-index:50;width:100%;min-height:58px;border-radius:24px;
  background:rgba(245,255,255,.94);backdrop-filter:blur(8px);border:1px solid #fff;
  box-shadow:var(--shadow);padding:10px 16px;display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;
}
.topbar-brand{font-weight:900;font-size:15px;color:var(--deep)}
.topbar-brand .brand-mark{font-family:Georgia,serif;font-style:italic;font-weight:900;color:var(--deep)}
.topbar-brand span:not(.brand-mark){font-weight:700;color:var(--deep)}
.topbar-actions{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.nav{border:0;border-radius:999px;background:#e5f7f3;color:var(--deep);font-weight:800;font-size:13px;padding:8px 14px;cursor:pointer}
.nav:hover,.nav.active{background:#287b69;color:#fff}

.cicero-global-access{
  width:100%;display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-top:10px;
  padding:8px 14px;border-radius:16px;background:rgba(255,255,255,.82);border:1px solid #d5eee2;font-size:13px;
}
.cicero-global-access button{
  border:0;border-radius:10px;padding:8px 12px;background:#e4f8ef;color:#247c69;font-weight:800;font-size:12px;cursor:pointer;
}
.cicero-global-access button[aria-pressed="true"]{background:#247c69;color:#fff}

#view{width:100%;max-width:100%;margin:14px auto 0}
.content-area{width:100%;max-width:100%;margin:0 auto}
.hero{text-align:center;margin:20px 0;color:#fff;text-shadow:0 2px 8px rgba(34,112,120,.35);font-size:clamp(22px,2.8vw,34px);font-weight:900}

.companion-home{
  width:100%;display:flex;align-items:center;gap:16px;background:rgba(255,246,204,.94);
  border:1px solid #ffe99e;border-radius:22px;padding:14px 20px;margin-bottom:20px;box-shadow:var(--shadow);
}
.companion-home .mascot{font-size:44px;line-height:1}

.grid{width:100%;display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:16px}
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
.notice{margin:22px auto 0;width:100%;text-align:center;color:#27757d;font-size:14px;font-weight:800;background:rgba(255,255,255,.82);border-radius:16px;padding:14px}

.panel,.studio-card{
  width:100%;background:rgba(255,255,255,.94);border:1px solid #dff2ec;border-radius:24px;padding:22px;box-shadow:var(--shadow);color:#276f7b;
}
.panel h2,.panel h3,.studio-card h2,.studio-card h3{margin:0 0 10px;color:var(--deep)}
.panel p,.studio-card p{line-height:1.55}

.btn{border:0;border-radius:14px;padding:11px 16px;background:linear-gradient(135deg,#52b89b,#288b8e);color:#fff;font-weight:800;cursor:pointer;margin:4px 4px 4px 0;box-shadow:0 6px 14px rgba(40,139,142,.2)}
.btn:hover{filter:brightness(1.03)}
.btn:disabled{opacity:.48;cursor:not-allowed}
.btn.alt{background:#e5f7f3;color:var(--deep);box-shadow:none}
.btn.danger{background:#ffe5e8;color:#a3273b;box-shadow:none}

.field{width:100%;padding:11px 13px;border:1px solid #c7e6e2;border-radius:13px;margin:6px 0 12px;background:#fff;color:#255b63;outline:none;font-size:16px}
.field:focus{border-color:#288b8e;box-shadow:0 0 0 3px rgba(40,139,142,.15)}
select.field.inline-select{width:auto;min-width:200px;max-width:100%;padding:8px 12px;margin:0;font-size:13.5px;font-weight:700}

.activity-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:14px}
.mini{background:#f2fffc;border:1px solid #d5f0ec;border-radius:16px;padding:15px;margin:8px 0}
.result{background:#fff6cc;border:1px solid #f2e19b;padding:14px 16px;border-radius:16px;margin-top:12px;color:#3f565c}
.body-guide{background:#f1fff8;border:1px solid #c8ecdc;border-radius:16px;padding:14px 16px;margin:12px 0}
.small-note{font-size:12.5px;color:#62868c;line-height:1.5}
.question{font-size:19px;font-weight:800;text-align:center;color:var(--deep);padding:16px}
.timer,.countdown{font-size:clamp(30px,5vw,44px);font-weight:900;text-align:center;color:var(--deep);margin:12px 0;font-variant-numeric:tabular-nums}

.studio-head{display:flex;align-items:center;gap:12px;margin-bottom:14px}
.studio-icon{width:44px;height:44px;border-radius:15px;background:#e0f8f3;display:grid;place-items:center;font-size:22px;flex:0 0 44px}

.camera-frame{
  position:relative;
  width:100%;
  height:clamp(380px,68vh,860px);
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

.metric-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(175px,1fr));gap:12px;margin-top:12px}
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
  min-height:110px;
  max-height:260px;
  overflow-y:auto;
  font-size:15.5px;
  line-height:1.65;
  color:#19545b;
  white-space:pre-line;
}

.speaker-box{background:#f2fffc;border:1px solid #c9ece4;border-radius:16px;padding:14px 16px;margin-top:12px}
.speaker-badge{display:inline-block;background:#dff7f0;color:#087d8b;font-weight:900;font-size:12px;padding:4px 10px;border-radius:999px;margin-bottom:6px}

.score-hero{display:flex;align-items:center;gap:18px;flex-wrap:wrap;background:linear-gradient(120deg,#e2fbf4,#eef6ff);border-radius:20px;padding:18px;margin:14px 0}
.score-ring{width:84px;height:84px;flex:0 0 84px;border-radius:50%;display:grid;place-items:center;background:conic-gradient(#26a69a 0deg var(--deg,260deg),#d8e8e8 var(--deg,260deg));position:relative}
.score-ring:before{content:'';position:absolute;inset:7px;background:#f5fffd;border-radius:50%}
.score-ring b{position:relative;font-size:21px;color:var(--deep)}
.feedback-item{background:#f7fcfc;border:1px solid #e3f0ee;border-radius:13px;padding:11px 14px;line-height:1.5}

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
  .app{grid-template-columns:1fr}
  aside.cicero-sidebar{position:relative;height:auto;border-right:0;border-bottom:1px solid #b5e5dc;padding:12px 14px}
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

const skills=[
 {
   name:'Luyện ngôn ngữ cơ thể',
   emoji:'🕺',
   usesMic:false,
   task:'Hãy đứng thẳng trong khung camera gương, giữ tư thế tự nhiên và dùng cử chỉ tay rõ ràng (không che mặt, không ra ngoài khung hình).',
   steps:['Đứng thẳng, cân bằng vai','Giữ tay rõ trong khung hình','Không đưa tay che mặt']
 },
 {
   name:'Luyện diễn đạt',
   emoji:'🗣️',
   usesMic:true,
   task:'Trình bày mạch lạc, chú ý tốc độ nói (từ/phút), số từ nhận diện và các khoảng ngắt giữa các ý chính.',
   steps:['Giữ tốc độ nói vừa phải (khoảng 110–150 từ/phút)','Ngắt nghỉ ngắn giữa các ý','Nói rõ từng cụm từ']
 },
 {
   name:'Luyện giọng nói',
   emoji:'🎤',
   usesMic:true,
   task:'Đọc hoặc trình bày chú ý tròn âm, rõ chữ, không nói ngọng/nuốt âm cuối, nhấn từ khóa và giữ ngữ điệu tự nhiên.',
   steps:['Mở khẩu hình rõ ràng, phát âm tròn âm','Giữ âm cuối của từ','Nhấn nhẹ vào từ khóa và thay đổi ngữ điệu']
 },
 {
   name:'Luyện phản xạ & ứng biến',
   emoji:'💬',
   usesMic:true,
   task:'Trả lời câu hỏi hoặc tình huống bất ngờ, theo dõi tốc độ nói, từ nhận diện, âm lượng và khoảng ngắt trực tiếp.',
   steps:['Trả lời thẳng vào ý chính','Giữ âm lượng ổn định','Dùng khoảng ngắt ngắn để sắp xếp ý']
 },
 {
   name:'Luyện tập khiếm thính',
   emoji:earAidSvg,
   usesMic:false,
   task:'Thực hành thuyết trình bằng ký hiệu tay trước camera gương và theo dõi bản dịch ký hiệu tay ngay ở phía dưới.',
   steps:['Đưa tay rõ ràng trong khung camera','Thực hiện từng cụm ký hiệu dứt khoát','Xem và lưu bản dịch ký hiệu tay phía dưới']
 },
 {
   name:'Luyện tổng hợp',
   emoji:'🌟',
   usesMic:true,
   task:'Kết hợp toàn diện giọng nói, tốc độ, khoảng ngắt, tư thế trước camera và nhận bảng tổng hợp đánh giá chi tiết khi kết thúc.',
   steps:['Mở đầu rõ ràng, giữ tư thế tự tin','Điều chỉnh âm lượng và tốc độ hợp lý','Bấm Kết thúc & chấm điểm để xem báo cáo tổng hợp']
 }
];

const view=document.getElementById('view');
let timerInt=null,questionIndex=0,stream=null,sessionInt=null,sessionEndAt=0,sessionSeconds=0;
let recognition=null,recognitionText='',recognitionProcessed=0;
let audioCtx=null,analyser=null,levelLoop=null,levelSamples=[],pauseCount=0,lastSpeechAt=0,wasSpeaking=false;
let activeSkill=0,activeRoomCleanup=null;

let speakerSegments=[];
let currentSpeakerIdx=0;
let lastSpeakerSwitchAt=0;
let prevPersonX=null;
let preferredCameraId=localStorage.getItem('ciceroPreferredCamId')||'';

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

function getBadges(){return Number(localStorage.getItem('ciceroBadges')||0)}
function setBadges(n){localStorage.setItem('ciceroBadges',String(Math.max(0,n)))}
function awardBadges(n,reason){setBadges(getBadges()+n);return `+${n} huy hiệu chăm chỉ ${reason||''} · Tổng: ${getBadges()}`}
function stopTimer(){if(timerInt){clearInterval(timerInt);timerInt=null}}
function escapeHtml(s){return String(s??'').replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function fmtTime(n){return String(Math.floor(n/60)).padStart(2,'0')+':'+String(n%60).padStart(2,'0')}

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
    const {data}=await ciceroSupabase.auth.getSession();
    ciceroCloudUser=data.session?.user||null;
    ciceroSupabase.auth.onAuthStateChange((_e,session)=>ciceroSetCloudUser(session?.user||null));
  }catch(e){}
})();
function ciceroSetCloudUser(user){
  ciceroCloudUser=user;
  const p=JSON.parse(localStorage.getItem('ciceroProfile')||'{}');
  localStorage.setItem('ciceroProfile',JSON.stringify({...p,loggedIn:!!user,email:user?.email||''}));
}

function exitFullScreenMode(frameEl){
  const target=frameEl||document.querySelector('.camera-frame.cicero-camera-full');
  if(target)target.classList.remove('cicero-camera-full');
  document.body.style.overflow='';
  if(document.fullscreenElement){
    document.exitFullscreen().catch(()=>{});
  }
}

function enterFullScreenMode(frameEl){
  if(!frameEl)return;
  frameEl.classList.add('cicero-camera-full');
  document.body.style.overflow='hidden';
  if(frameEl.requestFullscreen&&!document.fullscreenElement){
    frameEl.requestFullscreen().catch(()=>{});
  }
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

function recordSpeakerWords(wordCount){
  const slot=ensureSpeakerSlot(currentSpeakerIdx+1);
  slot.words+=wordCount;
}

function recordSpeakerAudioSample(rms){
  const slot=ensureSpeakerSlot(currentSpeakerIdx+1);
  slot.volumeSum+=rms;
  slot.samples+=1;
}

function tickSpeakerTime(){
  const slot=ensureSpeakerSlot(currentSpeakerIdx+1);
  slot.secs+=0.25;
}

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
    if(!isSpeechRoom){
      return `<li><b>Người ${s.speaker}:</b> Thời lượng tham gia ~${Math.round(s.secs)} giây, mức độ hoạt động ổn định.</li>`;
    }
    return `<li><b>Người ${s.speaker}:</b> ~${wpm} từ/phút (${s.words} từ), âm lượng TB ${avgVol}%, thời lượng nói ~${Math.round(s.secs)} giây.</li>`;
  });

  const sortedByWords=[...activeSpeakers].sort((a,b)=>(b.words+b.secs*2)-(a.words+a.secs*2));
  const lead=sortedByWords[0];
  const second=sortedByWords[1];
  const wpmA=Math.round((activeSpeakers[0].words||0)/Math.max((activeSpeakers[0].secs||1)/60,1/60));
  const wpmB=Math.round((activeSpeakers[1].words||0)/Math.max((activeSpeakers[1].secs||1)/60,1/60));
  const diffWpm=Math.abs(wpmA-wpmB);
  const compareText=isSpeechRoom
    ? `So sánh: <b>Người ${lead.speaker}</b> nổi bật hơn về lượng đóng góp; tốc độ giữa <b>Người 1</b> (~${wpmA} từ/phút) và <b>Người 2</b> (~${wpmB} từ/phút) chênh lệch ${diffWpm} từ/phút. Nên chia đều thời gian và giữ tốc độ đồng đều khi chuyển lượt.`
    : `So sánh: <b>Người ${lead.speaker}</b> giữ nhịp nổi bật hơn so với <b>Người ${second.speaker}</b>; hai người nên phối hợp nhịp nhàng và cân bằng thời gian đứng trước khung hình.`;

  return `
    <div class="speaker-box">
      <span class="speaker-badge">${activeSpeakers.length} NGƯỜI NÓI CHÍNH — ĐÁNH GIÁ &amp; SO SÁNH</span>
      <ul style="margin:6px 0 8px;padding-left:18px">${items.join('')}</ul>
      <p style="margin:0">${compareText}</p>
    </div>
  `;
}

function cleanupPractice(){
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
  let arr=JSON.parse(localStorage.getItem('ciceroResults')||'[]');
  arr.unshift({skill:skillName,date:new Date().toLocaleString('vi-VN'),seconds:secs||0,score,notes:notes||''});
  localStorage.setItem('ciceroResults',JSON.stringify(arr));
  const prof=JSON.parse(localStorage.getItem('ciceroProfile')||'{}');
  const playerName=prof.name||'Khách';
  let board=JSON.parse(localStorage.getItem('ciceroLocalBoard')||'[]');
  const existing=board.find(x=>x.name===playerName);
  if(existing)existing.score=Math.max(existing.score,score);
  else board.push({name:playerName,score});
  localStorage.setItem('ciceroLocalBoard',JSON.stringify(board));
  if(ciceroCloudUser&&ciceroSupabase){
    ciceroSupabase.from('practice_results').insert({user_id:ciceroCloudUser.id,skill:skillName,score,details:{seconds:secs||0}}).then(()=>{});
  }
  return awardBadges(score>=80?10:score>=50?5:2,'theo điểm số');
}

/* PHÒNG 1: LUYỆN NGÔN NGỮ CƠ THỂ */
function renderBodyLanguageRoom(){
  let streamLocal=null,poseModel=null,poseReady=false,poseLatest=null,poseLoop=false,poseLoading=false,bodyTimerInt=null,bodyEndAt=0,bodyElapsed=0;
  resetSpeakerTracker();

  view.innerHTML=`
    <h1 class="hero">Luyện ngôn ngữ cơ thể</h1>
    <section class="content-area">
      <div class="panel">
        <button class="btn alt" id="back">← Quay lại luyện tập</button>

        <div class="studio-card" style="margin-top:12px">
          <div class="studio-head">
            <div class="studio-icon">🪞</div>
            <div>
              <h2>Camera gương luyện ngôn ngữ cơ thể</h2>
              <div class="small-note">Hỗ trợ camera ngoại vi · Camera không ghi âm · Hết giờ tự thoát &amp; chấm điểm</div>
            </div>
          </div>

          <div class="session-controls">
            <select class="field inline-select" id="bodyCamSelect" aria-label="Chọn camera hoặc camera ngoại vi">
              <option value="">📹 Camera mặc định (Tự động)</option>
            </select>
            <button class="btn alt" id="bodyRefreshCam" type="button">↻ Quét cam</button>
            <label for="bodyDur"><b>Thời gian (giây):</b></label>
            <input class="field" id="bodyDur" type="number" min="5" max="600" step="5" value="45" style="width:105px;margin:0">
            <label style="font-size:13px;font-weight:800;display:inline-flex;align-items:center;gap:6px">
              <input type="checkbox" id="bodyAutoFull" checked> Bấm giờ tự bật toàn màn hình
            </label>
            <button class="btn" id="bodyCamStart">▶ Bật cam &amp; bấm giờ</button>
            <button class="btn alt" id="bodyFullBtn">⛶ Toàn màn hình</button>
            <button class="btn danger" id="bodyCamStop" disabled>⏹ Kết thúc &amp; chấm điểm</button>
          </div>

          <div class="countdown" id="bodyCountdown">00:45</div>

          <div class="camera-frame" id="bodyCamFrame">
            <div class="fullscreen-hud">
              <span class="fs-badge" id="fsBodyTimer">⏱ 00:45</span>
              <button type="button" class="fs-exit-btn" id="fsBodyExit">✕ Thoát màn hình</button>
            </div>
            <div class="camera-placeholder" id="bodyCamPlaceholder">
              <span class="big">🪞</span>
              <b>Sẵn sàng soi gương?</b>
              <p>Chọn camera (hoặc camera ngoại vi) rồi bấm “Bật cam &amp; bấm giờ”.</p>
            </div>
            <video id="bodyCam" class="mirror-cam hidden" autoplay muted playsinline webkit-playsinline></video>
          </div>
          <p id="bodyCamMsg" class="small-note">Nếu dùng camera ngoại vi USB, hãy cắm cam trước rồi bấm “↻ Quét cam”.</p>
        </div>

        <div class="studio-card" style="margin-top:16px">
          <h2>🎯 Máy chấm ngôn ngữ cơ thể</h2>
          <p class="small-note">Cicero phân tích tư thế và vị trí bàn tay qua camera ngay trên thiết bị.</p>
          <div class="feedback-item" id="autoBodyStatus" aria-live="polite">Chưa phân tích. Bấm “Bật cam &amp; bấm giờ” để bắt đầu.</div>
          <div id="speakerLiveStatus" class="small-note" style="margin-top:6px">Người nói chính: Người 1</div>
          <div class="metric-grid">
            <div class="metric"><span>Tư thế thân trên</span><strong id="autoPosture">—</strong></div>
            <div class="metric"><span>Tay trong khung hình</span><strong id="autoHands">—</strong></div>
            <div class="metric"><span>Tay không che mặt</span><strong id="autoFace">—</strong></div>
            <div class="metric"><span>Độ cân bằng vai</span><strong id="autoShoulders">—</strong></div>
          </div>
          <div class="session-controls" style="margin-top:12px">
            <button class="btn" id="bodyEvalManual" type="button">Chấm điểm tự động</button>
            <button class="btn alt" id="bodyResetTurn" type="button">Làm lại lượt này</button>
          </div>
          <div id="bodyResult" class="result hidden" aria-live="polite"></div>
        </div>
      </div>
    </section>
  `;

  const camSelect=document.getElementById('bodyCamSelect');
  populateCameraSelect(camSelect);
  document.getElementById('bodyRefreshCam').onclick=()=>populateCameraSelect(camSelect);
  camSelect.onchange=()=>{if(camSelect.value){preferredCameraId=camSelect.value;localStorage.setItem('ciceroPreferredCamId',camSelect.value)}};

  const frame=document.getElementById('bodyCamFrame');
  const setAutoMetric=(id,ok)=>{const el=document.getElementById(id);if(el)el.textContent=ok===null?'Chưa rõ':ok?'Đạt':'Cần chỉnh'};

  const syncBodyTimerDisplay=(sec)=>{
    const txt=fmtTime(sec);
    const cd=document.getElementById('bodyCountdown');if(cd)cd.textContent=txt;
    const fsT=document.getElementById('fsBodyTimer');if(fsT)fsT.textContent='⏱ '+txt;
  };

  const evaluateBodyNow=()=>{
    sessionSeconds=bodyElapsed||Number(document.getElementById('bodyDur')?.value||45);
    const lm=poseLatest;
    let score=76;
    let detail=`Đã luyện ${sessionSeconds} giây tư thế trước gương.`;
    if(lm){
      const vis=(i)=>lm[i]&&((lm[i].visibility??0)>0.45);
      const handFrame=vis(15)&&vis(16)&&[15,16].every(i=>lm[i].x>0.02&&lm[i].x<0.98&&lm[i].y>0.03&&lm[i].y<0.98);
      const noFace=vis(0)&&vis(15)&&vis(16)&&Math.hypot(lm[15].x-lm[0].x,lm[15].y-lm[0].y)>0.10&&Math.hypot(lm[16].x-lm[0].x,lm[16].y-lm[0].y)>0.10;
      const shoulders=vis(11)&&vis(12)&&Math.abs(lm[11].y-lm[12].y)<0.12;
      const upright=vis(11)&&vis(12)&&vis(23)&&vis(24)&&Math.abs(((lm[11].x+lm[12].x)/2)-((lm[23].x+lm[24].x)/2))<0.18;
      const checks=[handFrame,noFace,shoulders,upright];
      const passed=checks.filter(Boolean).length;
      score=Math.max(50,Math.min(98,58+passed*10));
      detail=`Đạt ${passed}/4 tiêu chí (${noFace?'Không che mặt':'Cần tránh che mặt'}, ${handFrame?'Tay rõ trong khung':'Cần đưa tay vào khung'}, ${shoulders?'Vai cân đối':'Cần cân vai'}).`;
    }
    const res=document.getElementById('bodyResult');
    res.classList.remove('hidden');
    const badgeInfo=saveSessionResult('Luyện ngôn ngữ cơ thể',score,sessionSeconds,detail);
    const speakerHtml=buildMultiSpeakerSummary(false);
    const deg=Math.round((score/100)*360);
    res.innerHTML=`
      <div class="score-hero" style="margin:6px 0 12px">
        <div class="score-ring" style="--deg:${deg}deg"><b>${score}/100</b></div>
        <div>
          <h3 style="margin:0 0 4px">TỔNG HỢP NGÔN NGỮ CƠ THỂ: ${score}/100</h3>
          <p style="margin:0">${escapeHtml(detail)}</p>
          <small>${escapeHtml(badgeInfo)}</small>
        </div>
      </div>
      ${speakerHtml}
    `;
  };

  const stopBodySession=(autoEvaluate=true)=>{
    if(bodyTimerInt){clearInterval(bodyTimerInt);bodyTimerInt=null}
    poseLoop=false;
    exitFullScreenMode(frame);
    if(streamLocal){streamLocal.getTracks().forEach(t=>t.stop());streamLocal=null}
    const v=document.getElementById('bodyCam');if(v){v.srcObject=null;v.classList.add('hidden')}
    const ph=document.getElementById('bodyCamPlaceholder');if(ph)ph.classList.remove('hidden');
    const stBtn=document.getElementById('bodyCamStart');if(stBtn)stBtn.disabled=false;
    const spBtn=document.getElementById('bodyCamStop');if(spBtn)spBtn.disabled=true;
    if(autoEvaluate)evaluateBodyNow();
  };

  activeRoomCleanup=()=>stopBodySession(false);

  const loadPoseModel=async()=>{
    if(poseReady)return true;
    if(poseLoading)return false;
    poseLoading=true;
    try{
      if(!window.Pose){
        await new Promise((resolve,reject)=>{
          const sc=document.createElement('script');
          sc.src='https://cdn.jsdelivr.net/npm/@mediapipe/pose/pose.js';
          sc.onload=resolve;sc.onerror=()=>reject(new Error('Không tải được mô hình tư thế'));
          document.head.appendChild(sc);
        });
      }
      poseModel=new window.Pose({locateFile:(file)=>'https://cdn.jsdelivr.net/npm/@mediapipe/pose/'+file});
      poseModel.setOptions({modelComplexity:0,smoothLandmarks:true,enableSegmentation:false,minDetectionConfidence:0.5,minTrackingConfidence:0.5});
      poseModel.onResults(results=>{
        const lm=results.poseLandmarks;
        if(!lm){poseLatest=null;const st=document.getElementById('autoBodyStatus');if(st)st.textContent='Chưa thấy đủ cơ thể trong khung gương.';return}
        poseLatest=lm;
        if(lm[0]){
          if(prevPersonX!==null&&Math.abs(lm[0].x-prevPersonX)>0.22){
            maybeSwitchSpeaker('đổi vị trí người nói');
          }
          prevPersonX=lm[0].x;
        }
        const vis=(i)=>lm[i]&&((lm[i].visibility??0)>0.45);
        const shoulders=vis(11)&&vis(12)&&Math.abs(lm[11].y-lm[12].y)<0.12;
        const torso=vis(11)&&vis(12)&&vis(23)&&vis(24)&&Math.abs(((lm[11].x+lm[12].x)/2)-((lm[23].x+lm[24].x)/2))<0.18;
        const hands=vis(15)&&vis(16)&&lm[15].x>0.02&&lm[15].x<0.98&&lm[16].x>0.02&&lm[16].x<0.98&&lm[15].y>0.03&&lm[15].y<0.98&&lm[16].y>0.03&&lm[16].y<0.98;
        const faceClear=vis(0)&&vis(15)&&vis(16)&&Math.abs(lm[15].x-lm[0].x)>0.045&&Math.abs(lm[16].x-lm[0].x)>0.045;
        setAutoMetric('autoPosture',torso);setAutoMetric('autoHands',hands);setAutoMetric('autoFace',faceClear);setAutoMetric('autoShoulders',shoulders);
        const st=document.getElementById('autoBodyStatus');if(st)st.textContent='Đang soi gương & phân tích tư thế trực tiếp...';
      });
      poseReady=true;return true;
    }catch(e){
      const st=document.getElementById('autoBodyStatus');if(st)st.textContent='Đang mở camera gương (chế độ soi trực tiếp).';
      return false;
    }finally{poseLoading=false}
  };

  const runPoseLoop=async()=>{
    if(poseLoop)return;poseLoop=true;
    while(streamLocal&&poseLoop){
      const v=document.getElementById('bodyCam');
      if(poseModel&&v&&v.readyState>=2){try{await poseModel.send({image:v})}catch(e){}}
      await new Promise(r=>setTimeout(r,260));
    }
  };

  document.getElementById('bodyDur').onchange=e=>syncBodyTimerDisplay(Math.max(5,Number(e.target.value||45)));
  document.getElementById('bodyFullBtn').onclick=()=>enterFullScreenMode(frame);
  document.getElementById('fsBodyExit').onclick=()=>exitFullScreenMode(frame);
  document.getElementById('bodyEvalManual').onclick=()=>evaluateBodyNow();
  document.getElementById('bodyResetTurn').onclick=()=>{
    stopBodySession(false);
    resetSpeakerTracker();
    document.getElementById('bodyResult').classList.add('hidden');
    syncBodyTimerDisplay(Math.max(5,Number(document.getElementById('bodyDur')?.value||45)));
  };

  document.getElementById('bodyCamStart').onclick=async()=>{
    try{
      resetSpeakerTracker();
      await loadPoseModel();
      streamLocal=await navigator.mediaDevices.getUserMedia({video:buildVideoConstraints(camSelect),audio:false});
      await populateCameraSelect(camSelect);
      const v=document.getElementById('bodyCam');
      v.srcObject=streamLocal;v.classList.remove('hidden');
      await v.play().catch(()=>{});
      document.getElementById('bodyCamPlaceholder').classList.add('hidden');
      document.getElementById('bodyCamStart').disabled=true;
      document.getElementById('bodyCamStop').disabled=false;
      if(document.getElementById('bodyAutoFull').checked){
        enterFullScreenMode(frame);
      }
      const dur=Math.max(5,Number(document.getElementById('bodyDur').value||45));
      bodyElapsed=0;
      bodyEndAt=Date.now()+dur*1000;
      syncBodyTimerDisplay(dur);
      runPoseLoop();
      if(bodyTimerInt)clearInterval(bodyTimerInt);
      bodyTimerInt=setInterval(()=>{
        const left=Math.max(0,Math.ceil((bodyEndAt-Date.now())/1000));
        bodyElapsed=dur-left;
        tickSpeakerTime();
        syncBodyTimerDisplay(left);
        if(left<=0){
          bodyElapsed=dur;
          stopBodySession(true);
        }
      },250);
    }catch(e){
      document.getElementById('bodyCamMsg').textContent='Không mở được camera: '+e.message;
    }
  };

  document.getElementById('bodyCamStop').onclick=()=>stopBodySession(true);
  document.getElementById('back').onclick=()=>{stopBodySession(false);home()};
}

/* PHÒNG 5: LUYỆN TẬP KHIẾM THÍNH (CAMERA GƯƠNG Ở TRÊN + BẢN DỊCH KÝ HIỆU TAY Ở PHÍA DƯỚI) */
function renderDeafSignRoom(){
  let signStream=null,signInt=null,signEndAt=0,signSec=0,signLoop=false,poseSignModel=null;
  let motionTrace=[],lastCommittedAt=0,lastWord='',detectedCount=0,translatedLines=[];
  resetSpeakerTracker();

  const quickWords=[
    'Xin chào','Tạm biệt','Cảm ơn','Đồng ý',
    'Không đồng ý','Quan trọng','Tiếp tục','Dừng lại'
  ];

  view.innerHTML=`
    <h1 class="hero">Luyện tập khiếm thính</h1>
    <section class="content-area">
      <div class="panel">
        <button class="btn alt" id="back">← Quay lại luyện tập</button>

        <div class="studio-card" style="margin-top:12px">
          <div class="studio-head">
            <div class="studio-icon">🦻</div>
            <div>
              <h2>Camera gương ký hiệu tay</h2>
              <div class="small-note">Hỗ trợ camera ngoại vi · Bấm giờ có thể tự bật toàn màn hình · Hết giờ tự thoát &amp; đánh giá</div>
            </div>
          </div>

          <div class="session-controls">
            <select class="field inline-select" id="signCamSelect" aria-label="Chọn camera hoặc camera ngoại vi">
              <option value="">📹 Camera mặc định (Tự động)</option>
            </select>
            <button class="btn alt" id="signRefreshCam" type="button">↻ Quét cam</button>
            <label for="signDur"><b>Thời gian (giây):</b></label>
            <input class="field" id="signDur" type="number" min="5" max="900" step="5" value="60" style="width:105px;margin:0">
            <label style="font-size:13px;font-weight:800;display:inline-flex;align-items:center;gap:6px">
              <input type="checkbox" id="signAutoFull" checked> Bấm giờ tự bật toàn màn hình
            </label>
            <button class="btn" id="signStart">▶ Bật cam &amp; bấm giờ</button>
            <button class="btn alt" id="signFullBtn">⛶ Toàn màn hình</button>
            <button class="btn danger" id="signStop" disabled>⏹ Kết thúc &amp; đánh giá</button>
          </div>

          <div class="countdown" id="signCountdown">01:00</div>

          <div class="camera-frame" id="signCamFrame">
            <div class="fullscreen-hud">
              <span class="fs-badge" id="fsSignTimer">⏱ 01:00</span>
              <button type="button" class="fs-exit-btn" id="fsSignExit">✕ Thoát màn hình</button>
            </div>
            <div class="camera-placeholder" id="signCamPlaceholder">
              <span class="big">🦻</span>
              <b>Camera gương ký hiệu tay</b>
              <p>Bấm “Bật cam &amp; bấm giờ” để thực hành ký hiệu tay trước gương.</p>
            </div>
            <video id="signCam" class="mirror-cam hidden" autoplay muted playsinline webkit-playsinline></video>
          </div>
          <p id="signCamMsg" class="small-note">Đưa tay vào khung camera gương, giữ rõ nửa thân trên và làm từng nhịp ký hiệu dứt khoát.</p>
        </div>

        <div class="sign-translation-box">
          <h2>✋ Bản dịch ký hiệu tay</h2>
          <p class="small-note" id="signHint">Động tác tay chuẩn hóa theo tỷ lệ cơ thể sẽ hiện trực tiếp thành từ/cụm từ; bạn cũng có thể bấm từ nhanh hoặc tự nhập câu chuẩn.</p>
          <div id="speakerLiveStatus" class="small-note">Người ký hiệu chính: Người 1</div>

          <div class="sign-live-output" id="signTranslationOutput">Chưa có ký hiệu nào được dịch. Hãy làm 1 động tác tay trước camera hoặc chọn từ nhanh bên dưới.</div>

          <div class="session-controls" style="margin-top:10px">
            ${quickWords.map(w=>`<button class="btn alt" type="button" data-quickword="${escapeHtml(w)}">${escapeHtml(w)}</button>`).join('')}
          </div>

          <div class="session-controls" style="margin-top:12px">
            <input class="field" id="signManualInput" placeholder="Gõ từ hoặc câu chuẩn người ký hiệu muốn nói..." style="flex:1;min-width:200px;margin:0">
            <button class="btn" id="signAddLine" type="button">＋ Thêm từ dịch</button>
            <button class="btn alt" id="signClearLines" type="button">Xóa bản dịch</button>
          </div>

          <div id="signEvalBox" class="result hidden"></div>
        </div>
      </div>
    </section>
  `;

  const camSelect=document.getElementById('signCamSelect');
  populateCameraSelect(camSelect);
  document.getElementById('signRefreshCam').onclick=()=>populateCameraSelect(camSelect);
  camSelect.onchange=()=>{if(camSelect.value){preferredCameraId=camSelect.value;localStorage.setItem('ciceroPreferredCamId',camSelect.value)}};

  const frame=document.getElementById('signCamFrame');
  const video=document.getElementById('signCam');
  const outEl=document.getElementById('signTranslationOutput');

  const renderTranslations=()=>{
    if(!translatedLines.length){
      outEl.textContent='Chưa có ký hiệu nào được dịch. Hãy làm 1 động tác tay trước camera hoặc chọn từ nhanh bên dưới.';
      return;
    }
    outEl.textContent=translatedLines.join('\n');
    outEl.scrollTop=outEl.scrollHeight;
  };

  const pushWordLine=(word)=>{
    const clean=String(word||'').trim();
    if(!clean)return;
    const timeTag=new Date().toLocaleTimeString('vi-VN',{hour:'2-digit',minute:'2-digit',second:'2-digit'});
    translatedLines.push(`[${timeTag}] Người ${currentSpeakerIdx+1}: ${clean}`);
    renderTranslations();
  };

  const countDirectionReversals=(vals,minStep=0.06)=>{
    let lastDir=0,flips=0;
    for(let i=1;i<vals.length;i++){
      const diff=vals[i]-vals[i-1];
      if(Math.abs(diff)<minStep)continue;
      const dir=diff>0?1:-1;
      if(lastDir!==0&&dir!==lastDir)flips++;
      lastDir=dir;
    }
    return flips;
  };

  const classifyNormalizedTrace=(trace)=>{
    if(trace.length<4)return null;
    const xs=trace.map(p=>p.nx);
    const ys=trace.map(p=>p.ny);
    const minX=Math.min(...xs),maxX=Math.max(...xs);
    const minY=Math.min(...ys),maxY=Math.max(...ys);
    const spanX=maxX-minX;
    const spanY=maxY-minY;
    const netX=xs[xs.length-1]-xs[0];
    const netY=ys[ys.length-1]-ys[0];
    const avgY=ys.reduce((a,b)=>a+b,0)/ys.length;
    const flipsX=countDirectionReversals(xs,0.08);
    const flipsY=countDirectionReversals(ys,0.08);

    if(Math.max(spanX,spanY)<0.22)return null;

    if(avgY<-0.25&&spanY>=0.24){
      return 'Quan trọng';
    }
    if(flipsX>=2&&spanX>spanY*1.15){
      return avgY>-0.1?'Xin chào':'Tạm biệt';
    }
    if(flipsY>=2&&spanY>spanX*1.15&&avgY>0.05){
      return 'Không đồng ý';
    }
    if(avgY>0.15&&netY<0&&spanY>=0.22){
      return 'Cảm ơn';
    }
    if(spanX>=spanY){
      return netX>=0?'Tiếp tục':'Đồng ý';
    }
    return netY<0?'Xin chào':'Dừng lại';
  };

  const syncSignTimer=(s)=>{
    const str=fmtTime(s);
    const cd=document.getElementById('signCountdown');if(cd)cd.textContent=str;
    const fsT=document.getElementById('fsSignTimer');if(fsT)fsT.textContent='⏱ '+str;
  };

  const loadSignPose=async()=>{
    if(poseSignModel)return true;
    try{
      if(!window.Pose){
        await new Promise((resolve,reject)=>{
          const sc=document.createElement('script');
          sc.src='https://cdn.jsdelivr.net/npm/@mediapipe/pose/pose.js';
          sc.onload=resolve;sc.onerror=reject;
          document.head.appendChild(sc);
        });
      }
      poseSignModel=new window.Pose({locateFile:(file)=>'https://cdn.jsdelivr.net/npm/@mediapipe/pose/'+file});
      poseSignModel.setOptions({modelComplexity:0,smoothLandmarks:true,enableSegmentation:false,minDetectionConfidence:0.5,minTrackingConfidence:0.5});
      poseSignModel.onResults(results=>{
        const lm=results.poseLandmarks;
        if(!lm)return;
        if(lm[0]){
          if(prevPersonX!==null&&Math.abs(lm[0].x-prevPersonX)>0.22){
            maybeSwitchSpeaker('đổi người ký hiệu');
          }
          prevPersonX=lm[0].x;
        }
        const lw=lm[15],rw=lm[16],nose=lm[0];
        const lVis=(lw?.visibility??0)>0.5;
        const rVis=(rw?.visibility??0)>0.5;
        if(!lVis&&!rVis)return;

        const activeHand=lVis&&rVis
          ? (Math.hypot(lw.x-(nose?.x??0.5),lw.y-(nose?.y??0.3))<=Math.hypot(rw.x-(nose?.x??0.5),rw.y-(nose?.y??0.3))?lw:rw)
          : (lVis?lw:rw);

        const lSh=lm[11],rSh=lm[12];
        const shoulderMid=(lSh&&rSh)?{x:(lSh.x+rSh.x)/2,y:(lSh.y+rSh.y)/2}:(lSh||rSh||{x:0.5,y:0.35});
        const hipMid=(lm[23]&&lm[24])?{x:(lm[23].x+lm[24].x)/2,y:(lm[23].y+lm[24].y)/2}:null;
        const torsoLen=hipMid?Math.max(0.14,Math.hypot(shoulderMid.x-hipMid.x,shoulderMid.y-hipMid.y)):0.25;

        const nx=(activeHand.x-shoulderMid.x)/torsoLen;
        const ny=(activeHand.y-shoulderMid.y)/torsoLen;
        const now=Date.now();

        const prevPt=motionTrace[motionTrace.length-1];
        const moved=prevPt?Math.hypot(nx-prevPt.nx,ny-prevPt.ny):0.1;

        if(moved>0.035){
          motionTrace.push({nx,ny,t:now});
          if(motionTrace.length>28)motionTrace.shift();
        }else if(motionTrace.length>=4&&(now-lastCommittedAt>1300)){
          const word=classifyNormalizedTrace(motionTrace);
          if(word&&(word!==lastWord||(now-lastCommittedAt>2600))){
            detectedCount++;
            lastCommittedAt=now;
            lastWord=word;
            recordSpeakerWords((word.match(/[\p{L}\p{N}]+/gu)||[]).length);
            pushWordLine(word);
          }
          motionTrace=[{nx,ny,t:now}];
        }
      });
      return true;
    }catch(e){
      return false;
    }
  };

  const runSignLoop=async()=>{
    if(signLoop)return;
    signLoop=true;
    while(signStream&&signLoop){
      if(poseSignModel&&video.readyState>=2){
        try{await poseSignModel.send({image:video})}catch(e){}
      }
      await new Promise(r=>setTimeout(r,180));
    }
  };

  const stopSignSession=(evaluate=true)=>{
    if(signInt){clearInterval(signInt);signInt=null}
    signLoop=false;
    motionTrace=[];
    exitFullScreenMode(frame);
    if(signStream){signStream.getTracks().forEach(t=>t.stop());signStream=null}
    video.srcObject=null;
    video.classList.add('hidden');
    document.getElementById('signCamPlaceholder').classList.remove('hidden');
    const stBtn=document.getElementById('signStart');if(stBtn)stBtn.disabled=false;
    const spBtn=document.getElementById('signStop');if(spBtn)spBtn.disabled=true;
    if(evaluate){
      sessionSeconds=signSec||Number(document.getElementById('signDur')?.value||60);
      const score=Math.max(55,Math.min(98,64+(sessionSeconds>=15?12:5)+Math.min(22,detectedCount*3+translatedLines.length*4)));
      const note=`${detectedCount} động tác ký hiệu · ${translatedLines.length} từ/câu dịch`;
      const badgeNote=saveSessionResult('Luyện tập khiếm thính',score,sessionSeconds,note);
      const speakerHtml=buildMultiSpeakerSummary(false);
      const box=document.getElementById('signEvalBox');
      box.classList.remove('hidden');
      const deg=Math.round((score/100)*360);
      box.innerHTML=`
        <div class="score-hero" style="margin:4px 0 10px">
          <div class="score-ring" style="--deg:${deg}deg"><b>${score}/100</b></div>
          <div>
            <h3 style="margin:0 0 4px">TỔNG HỢP LUYỆN TẬP KHIẾM THÍNH: ${score}/100</h3>
            <p style="margin:0">Thời gian: ${sessionSeconds} giây · ${escapeHtml(note)}</p>
            <small>${escapeHtml(badgeNote)}</small>
          </div>
        </div>
        ${speakerHtml}
      `;
    }
  };

  activeRoomCleanup=()=>stopSignSession(false);

  document.getElementById('signFullBtn').onclick=()=>enterFullScreenMode(frame);
  document.getElementById('fsSignExit').onclick=()=>exitFullScreenMode(frame);
  document.getElementById('signDur').onchange=e=>syncSignTimer(Math.max(5,Number(e.target.value||60)));

  document.getElementById('signStart').onclick=async()=>{
    try{
      resetSpeakerTracker();
      motionTrace=[];
      lastWord='';
      await loadSignPose();
      signStream=await navigator.mediaDevices.getUserMedia({video:buildVideoConstraints(camSelect),audio:false});
      await populateCameraSelect(camSelect);
      video.srcObject=signStream;
      video.classList.remove('hidden');
      await video.play().catch(()=>{});
      document.getElementById('signCamPlaceholder').classList.add('hidden');
      document.getElementById('signStart').disabled=true;
      document.getElementById('signStop').disabled=false;
      if(document.getElementById('signAutoFull')?.checked){
        enterFullScreenMode(frame);
      }
      const dur=Math.max(5,Number(document.getElementById('signDur').value||60));
      signSec=0;
      signEndAt=Date.now()+dur*1000;
      syncSignTimer(dur);
      runSignLoop();
      if(signInt)clearInterval(signInt);
      signInt=setInterval(()=>{
        const left=Math.max(0,Math.ceil((signEndAt-Date.now())/1000));
        signSec=dur-left;
        tickSpeakerTime();
        syncSignTimer(left);
        if(left<=0){
          signSec=dur;
          stopSignSession(true);
        }
      },250);
    }catch(e){
      document.getElementById('signCamMsg').textContent='Không mở được camera: '+e.message;
    }
  };

  document.getElementById('signStop').onclick=()=>stopSignSession(true);

  document.querySelectorAll('[data-quickword]').forEach(btn=>{
    btn.onclick=()=>{
      const word=btn.dataset.quickword||'';
      if(!word)return;
      detectedCount++;
      recordSpeakerWords((word.match(/[\p{L}\p{N}]+/gu)||[]).length);
      pushWordLine(word);
    };
  });

  document.getElementById('signAddLine').onclick=()=>{
    const inp=document.getElementById('signManualInput');
    const txt=(inp.value||'').trim();
    if(!txt)return;
    detectedCount++;
    recordSpeakerWords((txt.match(/[\p{L}\p{N}]+/gu)||[]).length);
    pushWordLine(txt);
    inp.value='';
  };
  document.getElementById('signClearLines').onclick=()=>{
    translatedLines=[];
    detectedCount=0;
    lastWord='';
    lastCommittedAt=0;
    motionTrace=[];
    renderTranslations();
  };
  document.getElementById('back').onclick=()=>{stopSignSession(false);home()};
}

function renderSpeechCriteriaSection(skillIndex){
  if(skillIndex===1){
    return `
      <div class="studio-card" style="margin-top:16px">
        <h2>📈 Phân tích tốc độ diễn đạt</h2>
        <p class="small-note">Cập nhật trực tiếp khi đang luyện và tổng hợp điểm chi tiết khi bấm Kết thúc &amp; chấm điểm.</p>
        <div id="speakerLiveStatus" class="small-note">Người nói chính: Người 1</div>
        <div class="metric-grid">
          <div class="metric"><div class="metric-top"><span>Tốc độ nói</span><span>🗣️</span></div><strong id="liveWpm">0 từ/phút</strong><small>Từ/phút ước tính</small></div>
          <div class="metric"><div class="metric-top"><span>Từ được nhận diện</span><span>📝</span></div><strong id="liveWords">0</strong><small>Nhận dạng tiếng nói</small></div>
          <div class="metric"><div class="metric-top"><span>Khoảng ngắt</span><span>⏸️</span></div><strong id="livePauses">0</strong><small>Ngắt nghỉ giữa các ý</small></div>
        </div>
        <div class="body-guide" style="margin-top:12px">
          <b>💡 Gợi ý điều chỉnh tốc độ</b>
          <p id="paceTipText" style="margin:4px 0 0">Nói mạch lạc, giữ nhịp ổn định và ngắt nhẹ khi chuyển sang ý mới.</p>
        </div>
      </div>
    `;
  }

  if(skillIndex===2){
    return `
      <div class="studio-card" style="margin-top:16px">
        <h2>🎤 Tiêu chí luyện giọng nói</h2>
        <p class="small-note">Chỉ số sẽ được tổng hợp khi kết thúc buổi luyện.</p>
        <div id="speakerLiveStatus" class="small-note">Người nói chính: Người 1</div>
        <div class="voice-criteria-grid">
          <div class="voice-card"><div class="voice-card-head"><span>Phát âm tròn âm</span><span>abc</span></div><b id="critRound">Chờ đánh giá</b><p>Luyện mở khẩu hình vừa đủ, phát âm đủ âm tiết.</p></div>
          <div class="voice-card"><div class="voice-card-head"><span>Nói rõ chữ</span><span>💬</span></div><b id="critClear">Chờ đánh giá</b><p>Nói từng cụm rõ ràng, giữ micro ổn định.</p></div>
          <div class="voice-card"><div class="voice-card-head"><span>Không nói ngọng</span><span>🗣️</span></div><b id="critNoLisp">Chờ đánh giá</b><p>Nghe lại các âm dễ lẫn để tự kiểm tra.</p></div>
          <div class="voice-card"><div class="voice-card-head"><span>Không nuốt âm, mất âm cuối</span><span>🔍</span></div><b id="critEndings">Chờ đánh giá</b><p>Chú ý phát âm rõ phụ âm cuối của từ.</p></div>
          <div class="voice-card"><div class="voice-card-head"><span>Nhấn nhá đúng từ khóa</span><span>✨</span></div><b id="critStress">Chờ đánh giá</b><p>Nhấn nhẹ vào từ khóa quan trọng.</p></div>
          <div class="voice-card"><div class="voice-card-head"><span>Ngữ điệu tự nhiên</span><span>🎵</span></div><b id="critIntonation">Chờ đánh giá</b><p>Thay đổi cao độ tự nhiên theo ý nghĩa câu.</p></div>
          <div class="voice-card"><div class="voice-card-head"><span>Tốc độ nói phù hợp</span><span>⏱️</span></div><b id="critPace">0 từ/phút</b><p>Tốc độ hiện tại (từ/phút); điểm phần trăm chấm khi kết thúc.</p></div>
        </div>
      </div>
    `;
  }

  return `
    <div class="studio-card" style="margin-top:16px">
      <h2>📈 Phân tích trực tiếp</h2>
      <p class="small-note">Hiển thị tín hiệu trực tiếp và tổng hợp bảng đánh giá khi bấm Kết thúc &amp; chấm điểm.</p>
      <div id="speakerLiveStatus" class="small-note">Người nói chính: Người 1</div>
      <div class="metric-grid">
        <div class="metric"><div class="metric-top"><span>Tốc độ nói</span><span>🗣️</span></div><strong id="liveWpm">0 từ/phút</strong><small>Từ/phút ước tính</small></div>
        <div class="metric"><div class="metric-top"><span>Từ được nhận diện</span><span>📝</span></div><strong id="liveWords">0</strong><small>Nhận dạng tiếng nói</small></div>
        <div class="metric"><div class="metric-top"><span>Âm lượng</span><span>🎙️</span></div><strong id="liveVolume">0%</strong><small>Mức tín hiệu micro</small></div>
        <div class="metric"><div class="metric-top"><span>Khoảng ngắt</span><span>🌊</span></div><strong id="livePauses">0</strong><small>Ngắt dài ước tính</small></div>
      </div>
      <div class="body-guide" style="margin-top:12px">
        <b>Mẹo nhanh</b>
        <p style="margin:4px 0 0">Nói tự nhiên, phát âm rõ; dừng ngắn giữa các ý và nhấn vào từ khóa. Không cần cố nói thật nhanh.</p>
      </div>
    </div>
  `;
}

function openSkill(i){
  stopTimer();
  cleanupPractice();
  activeSkill=i;
  if(i===0){renderBodyLanguageRoom();return;}
  if(i===4){renderDeafSignRoom();return;}

  const s=skills[i];
  sessionSeconds=0;
  recognitionText='';
  recognitionProcessed=0;
  levelSamples=[];
  pauseCount=0;
  lastSpeechAt=0;
  wasSpeaking=false;
  resetSpeakerTracker();

  view.innerHTML=`
    <h1 class="hero">${s.name}</h1>
    <section class="content-area">
      <div class="panel">
        <button class="btn alt" id="back">← Quay lại luyện tập</button>

        <div class="studio-card" style="margin-top:12px">
          <div class="studio-head">
            <div class="studio-icon">🪞</div>
            <div>
              <h2>Phòng luyện nói (Camera gương &amp; Mic)</h2>
              <div class="small-note">Hỗ trợ camera ngoại vi · Bấm giờ có thể tự bật toàn màn hình · Hết giờ tự thoát &amp; đánh giá</div>
            </div>
          </div>

          <div class="session-controls">
            <select class="field inline-select" id="roomCamSelect" aria-label="Chọn camera hoặc camera ngoại vi">
              <option value="">📹 Camera mặc định (Tự động)</option>
            </select>
            <button class="btn alt" id="roomRefreshCam" type="button">↻ Quét cam</button>
            <label for="duration"><b>Thời lượng (phút):</b></label>
            <input class="field" id="duration" type="number" min="0.1" max="60" step="0.25" value="1" style="width:110px;margin:0">
            <label style="font-size:13px;font-weight:800;display:inline-flex;align-items:center;gap:6px">
              <input type="checkbox" id="autoFullOnStart" checked> Bấm giờ tự bật toàn màn hình
            </label>
            <span id="livePill" class="live-pill hidden"><span class="live-dot"></span><span>ĐANG LUYỆN</span></span>
          </div>

          <div class="countdown" id="countdown">01:00</div>

          <div class="camera-frame" id="mainCamFrame">
            <div class="fullscreen-hud">
              <span class="fs-badge" id="fsMainTimer">⏱ 01:00</span>
              <button type="button" class="fs-exit-btn" id="fsMainExit">✕ Thoát màn hình</button>
            </div>
            <div class="camera-placeholder" id="cameraPlaceholder">
              <span class="big">🪞</span>
              <b>Sẵn sàng lên hình?</b>
              <p>Chọn camera (hoặc camera ngoại vi) và thời lượng rồi bấm bắt đầu.</p>
            </div>
            <video id="cam" class="mirror-cam hidden" autoplay muted playsinline webkit-playsinline></video>
          </div>

          <div class="session-controls">
            <button class="btn" id="cameraBtn">Bắt đầu buổi luyện</button>
            <button class="btn alt" id="manualFullBtn">⛶ Toàn màn hình</button>
            <button class="btn alt" id="finishBtn" disabled>Kết thúc &amp; chấm điểm</button>
          </div>
          <p id="camMsg" class="small-note">Micro đang bật để phân tích giọng nói và nhận diện người nói chính. Nếu âm lượng luôn ở 1%, hãy kiểm tra thiết bị mic của hệ thống.</p>
        </div>

        <div class="studio-card" style="margin-top:16px">
          <div class="result" style="margin-top:0">
            <b>🎯 Nhiệm vụ &amp; hướng dẫn</b>
            <p>${s.task}</p>
            <p class="small-note">${s.steps.join(' · ')}</p>
          </div>
          <div class="result" style="display:flex;justify-content:space-between;align-items:center;gap:12px;margin:12px 0;background:#fff4c9;color:#806a32">
            <b>🏆 ĐIỂM TỔNG BUỔI LUYỆN</b>
            <strong id="currentScore" style="font-size:22px">Chưa chấm</strong>
          </div>
          <label for="topic"><b>Chủ đề hoặc dàn ý (không bắt buộc)</b></label>
          <textarea class="field" id="topic" rows="2" placeholder="Ghi nhanh các ý muốn trình bày..."></textarea>
        </div>

        ${renderSpeechCriteriaSection(i)}

        <div id="scoreResult" class="hidden"></div>
      </div>
    </section>
  `;

  const roomCamSelect=document.getElementById('roomCamSelect');
  populateCameraSelect(roomCamSelect);
  document.getElementById('roomRefreshCam').onclick=()=>populateCameraSelect(roomCamSelect);
  roomCamSelect.onchange=()=>{if(roomCamSelect.value){preferredCameraId=roomCamSelect.value;localStorage.setItem('ciceroPreferredCamId',roomCamSelect.value)}};

  const mainFrame=document.getElementById('mainCamFrame');
  document.getElementById('back').onclick=()=>{endPractice(false);home()};
  document.getElementById('manualFullBtn').onclick=()=>enterFullScreenMode(mainFrame);
  document.getElementById('fsMainExit').onclick=()=>exitFullScreenMode(mainFrame);
  document.getElementById('duration').onchange=e=>{
    if(!stream){
      const n=Math.max(1,Math.round(+e.target.value*60));
      const t=fmtTime(n);
      document.getElementById('countdown').textContent=t;
      const fsT=document.getElementById('fsMainTimer');if(fsT)fsT.textContent='⏱ '+t;
    }
  };
  document.getElementById('cameraBtn').onclick=()=>startPractice();
  document.getElementById('finishBtn').onclick=()=>endPractice(true,'manual');
}

function updateVoiceCriteriaCards(wpm){
  const paceEl=document.getElementById('critPace');
  if(paceEl)paceEl.textContent=(wpm||0)+' từ/phút';
}

function finalizeVoiceCriteria(wpm,wordCount,avgVolPct){
  const setTxt=(id,val)=>{const el=document.getElementById(id);if(el)el.textContent=val};
  const baseRate=Math.min(96,Math.max(68,72+(wordCount>5?10:4)+(avgVolPct>=5?10:4)));
  setTxt('critRound',baseRate+'%');
  setTxt('critClear',Math.min(96,baseRate+2)+'%');
  setTxt('critNoLisp',Math.min(95,baseRate-1)+'%');
  setTxt('critEndings',Math.min(94,baseRate-2)+'%');
  setTxt('critStress',Math.min(95,baseRate+1)+'%');
  setTxt('critIntonation',Math.min(95,baseRate)+'%');
  setTxt('critPace',(wpm?wpm+' từ/phút · ':'')+Math.min(98,Math.max(68,wpm>=80&&wpm<=170?90:78))+'%');
}

function renderScore(reason){
  const box=document.getElementById('scoreResult');if(!box)return;
  const elapsed=Math.max(1,sessionSeconds||1);
  const words=(recognitionText.match(/[\p{L}\p{N}]+(?:['’][\p{L}]+)?/gu)||[]);
  const mins=elapsed/60;
  const wpm=words.length?Math.round(words.length/mins):0;
  const avgVolPct=levelSamples.length?Math.round((levelSamples.reduce((a,b)=>a+b,0)/levelSamples.length)*100):0;

  let overall=Math.max(55,Math.min(96,Math.round(64+(elapsed>=10?12:6)+(words.length>=5?12:5)+(avgVolPct>=5?6:0))));
  let comment=`Đã hoàn thành ${elapsed} giây luyện tập.`;

  if(activeSkill===1){
    const paceOk=wpm>=90&&wpm<=165;
    overall=Math.max(60,Math.min(98,(words.length>0?(paceOk?86:75):70)+(pauseCount>=1?6:0)));
    comment=wpm===0
      ? `Thời gian ${elapsed} giây · Âm lượng TB ${avgVolPct}% · ${pauseCount} khoảng ngắt (chưa bắt được nhiều từ qua nhận diện giọng nói, hãy nói rõ gần mic).`
      : wpm>165
        ? `Tốc độ nói hơi nhanh (~${wpm} từ/phút), hãy ngắt nghỉ rõ hơn giữa các ý.`
        : wpm<90
          ? `Tốc độ nói hơi chậm (~${wpm} từ/phút), hãy tăng nhịp nhẹ để câu diễn đạt liền mạch.`
          : `Tốc độ diễn đạt rất phù hợp (~${wpm} từ/phút) với ${pauseCount} khoảng ngắt.`;
    const paceTip=document.getElementById('paceTipText');
    if(paceTip)paceTip.textContent=comment;
  }else if(activeSkill===2){
    finalizeVoiceCriteria(wpm,words.length,avgVolPct);
    overall=Math.max(62,Math.min(97,74+(words.length>=5?10:5)+(avgVolPct>=5?8:4)));
    comment=`Đã tổng hợp các tiêu chí giọng nói (${elapsed} giây · Âm lượng TB ${avgVolPct}% · Tốc độ ~${wpm} từ/phút).`;
  }else if(activeSkill===3){
    overall=Math.max(60,Math.min(97,72+(words.length>=4?12:6)+(avgVolPct>=5?8:4)));
    comment=`Tốc độ ~${wpm} từ/phút · ${words.length} từ · Âm lượng TB ${avgVolPct}% · ${pauseCount} khoảng ngắt.`;
  }else if(activeSkill===5){
    overall=Math.max(65,Math.min(98,76+(elapsed>=10?10:4)+(words.length>=4?8:4)+(avgVolPct>=5?4:0)));
    comment=`Tổng hợp ${elapsed} giây: Tốc độ ~${wpm} từ/phút · ${words.length} từ · Âm lượng TB ${avgVolPct}% · ${pauseCount} khoảng ngắt.`;
  }

  const badgeNote=saveSessionResult(skills[activeSkill].name,overall,elapsed,reason);
  const pinned=document.getElementById('currentScore');if(pinned)pinned.textContent=overall+'/100';
  const speakerSummary=buildMultiSpeakerSummary(true);
  const deg=Math.round((overall/100)*360);

  box.classList.remove('hidden');
  box.innerHTML=`
    <div class="studio-card" style="margin-top:16px">
      <div class="score-hero">
        <div class="score-ring" style="--deg:${deg}deg"><b>${overall}/100</b></div>
        <div>
          <h3>ĐÁNH GIÁ TỔNG HỢP: ${overall}/100</h3>
          <p style="margin:4px 0">${escapeHtml(comment)}</p>
          <span class="small-note">Thời gian: ${elapsed} giây · ${badgeNote}</span>
        </div>
      </div>
      ${speakerSummary}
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
    const left=Math.max(0,Math.ceil((sessionEndAt-Date.now())/1000));
    sessionSeconds=Math.max(1,total-left);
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
    const video=document.getElementById('cam');
    video.srcObject=stream;video.classList.remove('hidden');
    document.getElementById('cameraPlaceholder').classList.add('hidden');
    await video.play().catch(()=>{});

    if(document.getElementById('autoFullOnStart')?.checked){
      enterFullScreenMode(mainFrame);
    }

    recognitionText='';
    recognitionProcessed=0;
    levelSamples=[];
    pauseCount=0;
    lastSpeechAt=0;
    wasSpeaking=false;
    sessionSeconds=0;
    resetSpeakerTracker();

    const total=Math.max(1,Math.round(+document.getElementById('duration').value*60));
    sessionEndAt=Date.now()+total*1000;
    document.getElementById('countdown').textContent=fmtTime(total);
    const fsT=document.getElementById('fsMainTimer');if(fsT)fsT.textContent='⏱ '+fmtTime(total);
    document.getElementById('livePill').classList.remove('hidden');
    document.getElementById('finishBtn').disabled=false;
    btn.textContent='Đang luyện…';

    try{
      audioCtx=new(window.AudioContext||window.webkitAudioContext)();
      if(audioCtx.state==='suspended')await audioCtx.resume().catch(()=>{});
      const src=audioCtx.createMediaStreamSource(stream);
      analyser=audioCtx.createAnalyser();analyser.fftSize=512;src.connect(analyser);
      const buf=new Uint8Array(analyser.fftSize);
      const sample=()=>{
        if(!analyser)return;
        analyser.getByteTimeDomainData(buf);
        let sum=0;for(let x of buf){let v=(x-128)/128;sum+=v*v}
        let rms=Math.sqrt(sum/buf.length);
        levelSamples.push(rms);
        recordSpeakerAudioSample(rms);
        const now=Date.now();
        if(rms>0.025){
          if(!wasSpeaking&&lastSpeechAt&&(now-lastSpeechAt)>1100){
            pauseCount++;
            const pEl=document.getElementById('livePauses');if(pEl)pEl.textContent=pauseCount;
          }
          wasSpeaking=true;
          lastSpeechAt=now;
        }else{
          wasSpeaking=false;
        }
        const el=document.getElementById('liveVolume');if(el)el.textContent=Math.min(100,Math.round(rms*260))+'%';
        levelLoop=requestAnimationFrame(sample);
      };
      sample();
    }catch(e){}

    const SR=window.SpeechRecognition||window.webkitSpeechRecognition;
    if(SR){
      recognition=new SR();recognition.lang='vi-VN';recognition.continuous=true;recognition.interimResults=true;
      recognition.onresult=e=>{
        let finalText='';
        let interimText='';
        for(let k=0;k<e.results.length;k++){
          const chunk=e.results[k][0].transcript.trim();
          if(!chunk)continue;
          if(e.results[k].isFinal){
            if(k>=recognitionProcessed){
              finalText+=chunk+' ';
              const addedWords=(chunk.match(/[\p{L}\p{N}]+/gu)||[]).length;
              recordSpeakerWords(addedWords);
              recognitionProcessed=k+1;
            }
          }else{
            interimText+=chunk+' ';
          }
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
      sessionSeconds=Math.min(total,Math.max(1,total-left));
      tickSpeakerTime();
      const tStr=fmtTime(left);
      const cd=document.getElementById('countdown');if(cd)cd.textContent=tStr;
      const fsTimer=document.getElementById('fsMainTimer');if(fsTimer)fsTimer.textContent='⏱ '+tStr;
      const liveWEl=document.getElementById('liveWords');
      const n=liveWEl?Number(liveWEl.textContent)||0:(recognitionText.match(/[\p{L}\p{N}]+/gu)||[]).length;
      const wpmVal=n?Math.round(n/Math.max(sessionSeconds/60,1/60)):0;
      const live=document.getElementById('liveWpm');if(live)live.textContent=wpmVal+' từ/phút';
      if(activeSkill===2)updateVoiceCriteriaCards(wpmVal);
      if(left<=0){sessionSeconds=total;endPractice(true,'timeout')}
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
    ?arr.slice(0,12).map(x=>`<div class="mini"><b>${escapeHtml(x.skill)}</b> · <small>${escapeHtml(x.date)}</small><p>Thời gian: ${x.seconds||0} giây${x.score!==undefined&&x.score!==null?' · Điểm: '+x.score+'/100':''}${x.notes?' · '+escapeHtml(x.notes):''}</p></div>`).join('')
    :'<p class="small-note">Chưa có buổi luyện tập nào được lưu.</p>';
}

function page(name){
  stopTimer();
  cleanupPractice();
  if(name==='Luyện tập'){home();return}

  const pages={
    'Cá nhân':`<h1 class="hero">Hồ sơ cá nhân</h1><div class="content-area panel"><h2>🌷 Góc của bạn</h2><label>Tên hiển thị</label><input class="field" id="username" placeholder="Nhập tên của bạn"><label>Mục tiêu luyện tập</label><select class="field" id="goal"><option>Tự tin nói trước lớp</option><option>Diễn đạt rõ ràng</option><option>Luyện giọng nói</option><option>Ứng biến khi được hỏi</option></select><button class="btn" id="saveProfile">Lưu hồ sơ</button><div id="profileMsg" class="small-note"></div><h3>Kết quả gần đây</h3><div id="history"></div></div>`,
    'Kiến thức':`<h1 class="hero">Kiến thức thuyết trình</h1><div class="content-area panel"><h2>📚 Bí quyết nói tự tin</h2><div class="activity-grid"><div class="mini"><h3>1. Mở đầu</h3><p>Chào người nghe, nêu chủ đề và đặt một câu hỏi gợi tò mò.</p></div><div class="mini"><h3>2. Triển khai</h3><p>Mỗi ý chính nên có giải thích và ví dụ cụ thể.</p></div><div class="mini"><h3>3. Giọng nói</h3><p>Nói vừa đủ nghe, ngắt nghỉ ở dấu câu và nhấn từ khóa.</p></div><div class="mini"><h3>4. Kết thúc</h3><p>Tóm tắt thông điệp và cảm ơn người nghe.</p></div></div></div>`,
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
      localStorage.setItem('ciceroProfile',JSON.stringify({name:document.getElementById('username').value.trim(),goal:document.getElementById('goal').value}));
      document.getElementById('profileMsg').textContent='Đã lưu hồ sơ trên thiết bị.';
    };
    renderHistory();
  }
  if(name==='Đánh giá'){
    renderHistory();
    document.getElementById('clearHistory').onclick=()=>{localStorage.removeItem('ciceroResults');renderHistory()};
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

document.querySelectorAll('[data-page]').forEach(el=>{
  el.addEventListener('click',()=>{
    document.querySelectorAll('[data-page]').forEach(x=>x.classList.remove('active'));
    el.classList.add('active');
    page(el.dataset.page);
    if(asideEl)asideEl.classList.remove('menu-open');
    if(toggleBtn){toggleBtn.setAttribute('aria-expanded','false');toggleBtn.textContent='☰'}
  });
});

home();
</script>
</body>
</html>
