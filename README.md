/* PHÒNG 5: LUYỆN TẬP KHIẾM THÍNH (CAMERA GƯƠNG Ở TRÊN + BẢN DỊCH KÝ HIỆU TAY Ở PHÍA DƯỚI) */
function renderDeafSignRoom(){
  let signStream=null,signInt=null,signEndAt=0,signSec=0,signLoop=false,poseSignModel=null;
  let strokeActive=false,strokeStart=null,strokePeak=null,lastCommittedAt=0,lastWord='';
  let detectedCount=0,translatedLines=[];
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
          <p id="signCamMsg" class="small-note">Đưa tay vào khung camera gương và làm từng động tác ký hiệu dứt khoát.</p>
        </div>

        <div class="sign-translation-box">
          <h2>✋ Bản dịch ký hiệu tay</h2>
          <p class="small-note" id="signHint">Mỗi động tác tay hoàn chỉnh sẽ hiện trực tiếp thành từ/cụm từ trên bản dịch.</p>
          <div id="speakerLiveStatus" class="small-note">Người ký hiệu chính: Người 1</div>

          <div class="sign-live-output" id="signTranslationOutput">Chưa có ký hiệu nào được dịch. Hãy làm 1 động tác tay trước camera hoặc chọn từ nhanh bên dưới.</div>

          <div class="session-controls" style="margin-top:10px">
            ${quickWords.map(w=>`<button class="btn alt" type="button" data-quickword="${escapeHtml(w)}">${escapeHtml(w)}</button>`).join('')}
          </div>

          <div class="session-controls" style="margin-top:12px">
            <input class="field" id="signManualInput" placeholder="Gõ từ hoặc câu dịch nếu muốn thêm thủ công..." style="flex:1;min-width:200px;margin:0">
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

  const classifyHandGesture=(startPt,peakPt,nosePt,hipY)=>{
    const dx=peakPt.x-startPt.x;
    const dy=peakPt.y-startPt.y;
    const absX=Math.abs(dx);
    const absY=Math.abs(dy);

    if(nosePt&&peakPt.y<nosePt.y-0.03){
      return 'Quan trọng';
    }
    if(nosePt&&peakPt.y>=nosePt.y-0.02&&peakPt.y<=nosePt.y+0.14&&absX>0.09&&absY<0.09){
      return dx>0?'Xin chào':'Tạm biệt';
    }
    if(hipY!==null&&peakPt.y>nosePt?.y+0.14&&peakPt.y<hipY+0.05&&absX>0.08){
      return absY>0.07?'Không đồng ý':'Cảm ơn';
    }
    if(absX>=absY){
      return dx>0?'Tiếp tục':'Đồng ý';
    }
    return dy<0?'Xin chào':'Dừng lại';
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
        const lVis=(lw?.visibility??0)>0.45;
        const rVis=(rw?.visibility??0)>0.45;
        if(!lVis&&!rVis)return;

        const activeHand=lVis&&rVis
          ? (Math.hypot(lw.x-(nose?.x??0.5),lw.y-(nose?.y??0.3))<=Math.hypot(rw.x-(nose?.x??0.5),rw.y-(nose?.y??0.3))?lw:rw)
          : (lVis?lw:rw);

        const hipY=(lm[23]&&lm[24])?((lm[23].y+lm[24].y)/2):null;
        const distFromStart=strokeStart?Math.hypot(activeHand.x-strokeStart.x,activeHand.y-strokeStart.y):0;

        if(!strokeActive){
          if(distFromStart>0.06){
            strokeActive=true;
            strokePeak={x:activeHand.x,y:activeHand.y};
          }else{
            strokeStart={x:activeHand.x,y:activeHand.y};
          }
          return;
        }

        if(strokePeak&&Math.hypot(activeHand.x-strokeStart.x,activeHand.y-strokeStart.y)>Math.hypot(strokePeak.x-strokeStart.x,strokePeak.y-strokeStart.y)){
          strokePeak={x:activeHand.x,y:activeHand.y};
        }

        const now=Date.now();
        const movedEnough=strokePeak&&Math.hypot(strokePeak.x-strokeStart.x,strokePeak.y-strokeStart.y)>0.085;
        const settling=distFromStart<0.055||(now-lastCommittedAt>1400);

        if(movedEnough&&settling&&(now-lastCommittedAt>950)){
          const word=classifyHandGesture(strokeStart,strokePeak,nose,hipY);
          if(word&&(word!==lastWord||(now-lastCommittedAt>2200))){
            detectedCount++;
            lastCommittedAt=now;
            lastWord=word;
            recordSpeakerWords((word.match(/[\p{L}\p{N}]+/gu)||[]).length);
            pushWordLine(word);
          }
          strokeActive=false;
          strokeStart={x:activeHand.x,y:activeHand.y};
          strokePeak=null;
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
      await new Promise(r=>setTimeout(r,220));
    }
  };

  const stopSignSession=(evaluate=true)=>{
    if(signInt){clearInterval(signInt);signInt=null}
    signLoop=false;
    strokeActive=false;
    strokeStart=null;
    strokePeak=null;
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
      strokeActive=false;strokeStart=null;strokePeak=null;lastWord='';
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
    renderTranslations();
  };
  document.getElementById('back').onclick=()=>{stopSignSession(false);home()};
}
