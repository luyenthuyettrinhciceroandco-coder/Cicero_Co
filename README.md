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

/* Khung vòng tròn đỏ bự bao trùm phần app & che hết phần tiêu đề/doctype phía trên */
.red-ring-shell{
  position:relative;
  width:100%;
  min-height:100vh;
}
.red-ring-shell::before{
  content:"";
  position:fixed;
  inset:-26px -22px;
  border:22px solid #e11d2a;
  border-radius:160px;
  pointer-events:none;
  z-index:9990;
  box-shadow:inset 0 0 0 8px rgba(225,29,42,.22),0 0 0 10px rgba(225,29,42,.18);
}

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

main{min-width:0;width:100%;padding:18px clamp(18px,3vw,42px) 48px}
.topbar{
  position:sticky;top:12px;z-index:50;width:100%;min-height:58px;border-radius:24px;
  background:rgba(245,255,255,.94);backdrop-filter:blur(8px);border:1px solid #fff;
  box-shadow:var(--shadow);padding:10px 16px;display:flex;align-items:center;justify-content:space-between;gap:10px;flex-wrap:wrap;
}
.topbar-brand{font-weight:900;font-size:15px;color:var(--deep)}
.topbar-brand span{font-weight:600;color:#538c91}
.topbar-actions{display:flex;align-items:center;gap:8px;flex-wrap:wrap}
.nav{border:0;border-radius:999px;background:#e5f7f3;color:var(--deep);font-weight:800;font-size:13px;padding:8px 14px;cursor:pointer}
.nav:hover,.nav.active{background:#287b69;color:#fff}

.cicero-global-access{
  width:100%;display:flex;gap:8px;align-items:center;flex-wrap:wrap;margin-top:10px;
  padding:8px 14px;border-radius:16px;background:rgba(255,255,255,.82);border:1px solid #d5eee2;font-size:13px;
}
.cicero-global-access button,.cicero-camera-global button{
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

.grid{width:100%;display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:16px}
.skill{
  position:relative;min-height:165px;background:#fff;border:2px solid transparent;border-radius:24px;
  box-shadow:var(--shadow);padding:18px 14px;display:flex;flex-direction:column;align-items:center;justify-content:center;
  gap:10px;cursor:pointer;color:var(--deep);transition:transform .18s ease,box-shadow .18s ease,border-color .18s ease;
}
.skill:hover{transform:translateY(-3px);border-color:#a6e2d4;box-shadow:0 14px 28px rgba(34,124,135,.18)}
.art{width:88px;height:78px;border-radius:50%;display:flex;align-items:center;justify-content:center;background:#fff3c7;font-size:46px;line-height:1}
.skill:nth-child(2) .art,.skill:nth-child(5) .art{background:#d9f7f0}
.skill:nth-child(3) .art,.skill:nth-child(4) .art{background:#f2efff}
.skill:nth-child(7) .art{background:#e3f3ff}
.skill-label{font-size:15px;font-weight:900;line-height:1.25;text-align:center}
.notice{margin:22px auto 0;width:100%;text-align:center;color:#27757d;font-size:14px;font-weight:800;background:rgba(255,255,255,.82);border-radius:16px;padding:14px}

.panel,.studio-card,.cicero-upgrade-card,.team-compare{
  width:100%;background:rgba(255,255,255,.94);border:1px solid #dff2ec;border-radius:24px;padding:20px;box-shadow:var(--shadow);color:#276f7b;
}
.panel h2,.panel h3,.studio-card h2,.studio-card h3,.cicero-upgrade-card h2,.cicero-upgrade-card h3,.team-compare h2{margin:0 0 10px;color:var(--deep)}
.panel p,.studio-card p,.cicero-upgrade-card p{line-height:1.55}

.btn{border:0;border-radius:14px;padding:11px 16px;background:linear-gradient(135deg,#52b89b,#288b8e);color:#fff;font-weight:800;cursor:pointer;margin:4px 4px 4px 0;box-shadow:0 6px 14px rgba(40,139,142,.2)}
.btn:hover{filter:brightness(1.03)}
.btn:disabled{opacity:.48;cursor:not-allowed}
.btn.alt{background:#e5f7f3;color:var(--deep);box-shadow:none}
.btn.yellow{background:#fff0b5;color:#7a611c;box-shadow:none}
.btn.danger{background:#ffe5e8;color:#a3273b;box-shadow:none}

.cicero-upgrade-btn{border:0;border-radius:12px;padding:10px 14px;background:#087d8b;color:#fff;font-weight:800;cursor:pointer}
.cicero-upgrade-btn.alt{background:#e4f7f2;color:#087d8b}

.field{width:100%;padding:11px 13px;border:1px solid #c7e6e2;border-radius:13px;margin:6px 0 12px;background:#fff;color:#255b63;outline:none;font-size:16px}
.field:focus{border-color:#288b8e;box-shadow:0 0 0 3px rgba(40,139,142,.15)}

.activity-grid,.cicero-upgrade-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:14px}
.mini{background:#f2fffc;border:1px solid #d5f0ec;border-radius:16px;padding:15px;margin:8px 0}
.result{background:#fff6cc;border:1px solid #f2e19b;padding:14px 16px;border-radius:16px;margin-top:12px;color:#5f598d}
.reading-box,.guide-box,.body-guide{background:#f1fff8;border:1px solid #c8ecdc;border-radius:16px;padding:14px 16px;margin:12px 0}
.body-guide li{margin:6px 0;line-height:1.45}
.small-note,.muted{font-size:12.5px;color:#62868c;line-height:1.5}
.question{font-size:19px;font-weight:800;text-align:center;color:var(--deep);padding:16px}
.timer,.countdown{font-size:clamp(30px,5vw,44px);font-weight:900;text-align:center;color:var(--deep);margin:12px 0;font-variant-numeric:tabular-nums}

.studio-head{display:flex;align-items:center;gap:12px;margin-bottom:14px}
.studio-icon{width:44px;height:44px;border-radius:15px;background:#e0f8f3;display:grid;place-items:center;font-size:22px;flex:0 0 44px}

.camera-frame{
  position:relative;
  width:100%;
  height:clamp(340px,62vh,760px);
  min-height:320px;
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
  backdrop-
