---
title: "Three.jsで作る、余白を編むエディトリアルスライダー"
description: "生成静物を分節リビールで読み進めるThree.js製エディトリアルスライダー。最後の入力の予約、図版と本文の完了同期、GPUと静的表示に共通する画像説明、分割生成とリソース解放まで設計します。"
category: "WebGLスライダー"
categorySlug: "webgl-slider"
categoryDescription: "Three.jsとGLSLによる画像遷移を、DOMのナビゲーション・本文・代替説明と同期させる、実務向けのWebGLスライダー。"
tags:
  - "Three.js"
  - "GLSL"
  - "エディトリアル"
  - "スライダー"
  - "CanvasTexture"
  - "アクセシビリティ"
  - "Daily Lab"
date: "2026年12月2日"
publishedAt: "2026-12-02"
readTime: "10分"
viewer: playground
thumbnail: runtime
layout: tutorial
dailyLab: true
day: 61
focus: "Three.js"
concept: "生成した建築的静物を、分節された露光のようなリビールで読み進めるデジタル図録。図版と本文は完了時に確定し、最後の入力を一件予約する。GPUと静的表示に共通する画像説明を常設し、映像的な間合いと編集物の可読性を両立する。"
referenceTitle: "Clmt. — Photography — Clement Merouani / development by Guillaume Colombel"
referenceUrl: "https://www.cssdesignawards.com/sites/clmt-photography/37055/"
referencePlatform: "CSS Design Awards"
qualityScore: 89
files:
  - name: index.html
    language: html
    content: |
      <section class="daily-stage" aria-label="余白を編む、作品図録" aria-roledescription="カルーセル">
        <header class="ed-masthead"><span class="ed-mark">STILL / INTERVAL</span><span>AN INDEPENDENT FORM JOURNAL<br>VOL. 061 — DECEMBER 2026</span></header>
        <div class="ed-heading"><h1>余白を、編む。</h1><p>THREE STUDIES<br>ON SPACE &amp; SILENCE</p></div>
        <div class="ed-layout">
          <figure class="ed-figure">
            <div class="ed-viewport" role="group" aria-label="作品1：静けさの開口">
              <div class="ed-image" role="img" aria-label="砂色の空間に立つ緑灰色のアーチと、小さな赤土色の球体">
                <div class="ed-fallback" aria-hidden="true">
                  <svg viewBox="0 0 1200 960" preserveAspectRatio="xMidYMid slice" aria-hidden="true" focusable="false"><path fill="#c6c5ad" d="M0 0h1200v960H0z"/><path fill="#b7af97" d="M0 675h1200v285H0z"/><path fill="#6e7665" opacity=".25" d="M410 735h370l300 170H680z"/><path fill="#77816a" fill-rule="evenodd" d="M418 725V370a210 210 0 0 1 420 0v355H418zm125 0h170V380a85 85 0 0 0-170 0z"/><path fill="#3d5147" fill-rule="evenodd" d="M390 750V385a210 210 0 0 1 420 0v365H390zm125 0h170V395a85 85 0 0 0-170 0z"/><ellipse fill="#686d59" opacity=".35" cx="796" cy="810" rx="98" ry="18"/><circle fill="#b0744d" cx="782" cy="745" r="73"/></svg>
                </div>
              </div>
              <span class="ed-plate-label" aria-hidden="true">PLATE <span data-plate>01</span> / GENERATED STILL LIFE</span>
              <div class="ed-scan" aria-hidden="true"><span></span></div>
            </div>
            <figcaption><span>FIG. <span data-fig>01</span> — SPATIAL NOTES</span><span>FORM / LIGHT / MATTER</span></figcaption>
          </figure>
          <div class="ed-side">
            <div class="ed-caption">
              <p class="ed-kicker">COLLECTED SPACES / 2026</p>
              <span class="ed-number" aria-hidden="true">01</span>
              <h2>Quiet aperture</h2>
              <p class="ed-subtitle">静けさの開口</p>
              <p class="ed-description">形の内側に、もうひとつの風景を置く。厚みのある輪郭と小さな球体が、見えない距離を測っている。</p>
              <dl class="ed-meta"><div><dt>MATERIAL</dt><dd data-material>Mineral / Clay</dd></div><div><dt>OBSERVATION</dt><dd data-observation>Opening &amp; weight</dd></div></dl>
            </div>
            <nav class="ed-controls" aria-label="作品を選択" hidden>
              <button type="button" data-step="-1" aria-label="前の作品">←</button>
              <div class="ed-index"><button type="button" data-index="0" aria-label="作品1：静けさの開口" aria-current="true">01</button><button type="button" data-index="1" aria-label="作品2：重なる水平">02</button><button type="button" data-index="2" aria-label="作品3：傾いた光">03</button></div>
              <button type="button" data-step="1" aria-label="次の作品">→</button>
            </nav>
            <p class="ed-mode">静的図版 / 01</p>
            <p class="ed-help" hidden></p>
            <p class="ed-sr" role="status" aria-live="polite" aria-atomic="true"></p>
          </div>
        </div>
        <footer class="ed-footer"><span>061 / 365 — EDITORIAL STUDIES</span><span>ORIGINAL PROCEDURAL IMAGERY<br>2026.12.02</span></footer>
      </section>
  - name: styles.css
    language: css
    content: |
      .daily-stage{--paper:#eeeae1;--ink:#252b28;--muted:#596156;--accent:#92482f;box-sizing:border-box;background:var(--paper);color:var(--ink);padding:28px clamp(20px,4.5vw,76px);font-family:Arial,'Noto Sans JP',sans-serif;overflow:hidden}.daily-stage *{box-sizing:border-box}.daily-stage [hidden]{display:none!important}.daily-stage button{font:inherit}.ed-masthead,.ed-heading,.ed-footer{display:flex;justify-content:space-between;align-items:center;gap:24px}.ed-masthead{border-bottom:1px solid #adb2a6;padding-bottom:20px;font-size:12px;line-height:1.6;letter-spacing:.08em}.ed-mark{font-size:14px;font-weight:700;letter-spacing:.15em}.ed-heading{align-items:flex-end;margin:34px 0 32px}.ed-heading h1{font-family:Georgia,'Yu Mincho',serif;font-weight:400;font-size:clamp(36px,5.4vw,76px);letter-spacing:-.055em;line-height:1.2;margin:0}.ed-heading p{font-size:12px;letter-spacing:.1em;line-height:1.8;text-align:right;margin:0}.ed-layout{display:grid;grid-template-columns:minmax(0,1.65fr) minmax(300px,.9fr);gap:clamp(28px,4.5vw,72px);align-items:start}.ed-figure{margin:0;min-width:0}.ed-viewport{position:relative;width:100%;aspect-ratio:5/4;background:#b2b4a3}.ed-image{position:absolute;inset:0;overflow:hidden}.ed-fallback,.ed-gpu{position:absolute;inset:0;width:100%;height:100%;display:block}.ed-fallback>*{display:block;width:100%;height:100%;object-fit:cover}.ed-gpu{pointer-events:none}.ed-plate-label{position:absolute;top:16px;left:16px;right:16px;width:fit-content;max-width:calc(100% - 32px);padding:8px 10px;background:#eeeae1eb;color:var(--ink);font-size:12px;letter-spacing:.08em;pointer-events:none}.ed-scan{position:absolute;bottom:0;left:0;height:3px;width:100%;background:#eeeae188;opacity:0;transition:opacity .2s}.ed-scan span{display:block;width:100%;height:100%;background:var(--accent);transform:scaleX(var(--reveal,0));transform-origin:left}.daily-stage.is-changing .ed-scan{opacity:1}.ed-figure figcaption{display:flex;justify-content:space-between;flex-wrap:wrap;gap:8px 16px;padding-top:14px;font-size:12px;line-height:1.6;letter-spacing:.04em;color:var(--muted)}.ed-side{display:flex;flex-direction:column;min-width:0}.ed-caption{transition:opacity .22s ease,transform .22s ease;flex:1}.daily-stage.is-changing .ed-caption{opacity:0;transform:translateY(8px)}.ed-kicker{font-size:12px;color:var(--accent);letter-spacing:.1em;margin:0 0 18px}.ed-number{display:block;font-family:Georgia,serif;font-size:clamp(66px,8vw,108px);line-height:1;color:var(--accent);letter-spacing:-.065em;margin:0 0 22px}.ed-caption h2{font-family:Georgia,'Yu Mincho',serif;font-size:clamp(30px,3vw,42px);font-weight:400;line-height:1.16;letter-spacing:-.035em;margin:0 0 14px;overflow-wrap:anywhere}.ed-subtitle{font-size:14px;letter-spacing:.07em;margin:0 0 22px}.ed-description{font-size:16px;line-height:1.95;max-width:32em;margin:0 0 28px;color:#485146;min-height:7.8em}.ed-meta{display:grid;grid-template-columns:1fr 1fr;gap:16px;border-top:1px solid #adb2a6;padding-top:16px;margin:0 0 28px;font-size:14px;line-height:1.6}.ed-meta dt{color:var(--muted);font-size:12px;letter-spacing:.06em;margin-bottom:6px}.ed-meta dd{margin:0;overflow-wrap:anywhere}.ed-controls{display:flex;align-items:center;gap:8px;justify-content:space-between;border-top:1px solid #adb2a6;padding-top:16px}.ed-controls button{position:relative;border:1px solid #8c9588;color:var(--ink);background:transparent;min-width:44px;min-height:44px;cursor:pointer;transition:background .2s,color .2s}.ed-controls button:hover{background:#dedfd3}.ed-controls button:focus-visible,.ed-viewport:focus-visible{outline:2px solid var(--accent);outline-offset:5px}.ed-index{display:flex;gap:4px}.ed-index button{border-color:transparent;font-size:14px}.ed-index button[aria-current='true']{background:var(--ink);color:var(--paper)}.ed-index button[data-queued]::after{content:'';position:absolute;bottom:-6px;left:12px;right:12px;height:2px;background:var(--accent)}.ed-mode,.ed-help{color:var(--muted);font-size:12px;line-height:1.7;margin:16px 0 0}.ed-help{margin-top:5px}.ed-footer{border-top:1px solid #adb2a6;margin-top:34px;padding-top:18px;font-size:12px;line-height:1.7;letter-spacing:.04em;color:var(--muted)}.ed-footer span:last-child{text-align:right}.ed-sr{position:absolute;width:1px;height:1px;margin:-1px;padding:0;overflow:hidden;clip-path:inset(50%);white-space:nowrap;border:0}@media(min-width:1500px){.daily-stage{padding-left:max(60px,calc((100vw - 1380px)/2));padding-right:max(60px,calc((100vw - 1380px)/2))}}@media(max-width:860px){.daily-stage{padding:22px}.ed-masthead{align-items:flex-start;flex-wrap:wrap;gap:12px}.ed-heading{margin:28px 0 24px;align-items:flex-start;flex-wrap:wrap;gap:16px}.ed-heading p{text-align:left}.ed-layout{grid-template-columns:1fr;gap:30px}.ed-viewport{aspect-ratio:1/1.08}.ed-number{font-size:64px;margin-bottom:18px}.ed-caption h2{font-size:36px}.ed-description{max-width:none;min-height:0}.ed-meta{margin-bottom:24px}.ed-footer{align-items:flex-start;flex-wrap:wrap;gap:12px}.ed-footer span:last-child{text-align:left}.ed-index{margin:auto}}@media(max-width:360px){.daily-stage{padding:18px}.ed-controls{gap:4px}.ed-index{gap:0}.ed-mark{letter-spacing:.08em}}@media(prefers-reduced-motion:reduce){.daily-stage *{transition:none!important}.daily-stage.is-changing .ed-caption{transform:none}}
  - name: experiment.js
    language: javascript
    content: |
      const CONFIG = Object.freeze({ duration: 980, settle: 240, generationGap: 40, dprCap: 1.6, textureWidth: 1200, textureHeight: 960, bands: 9, stagger: 0.048, distortion: 0.032 });
      const WORKS = [
        { title: 'Quiet aperture', sub: '静けさの開口', text: '形の内側に、もうひとつの風景を置く。厚みのある輪郭と小さな球体が、見えない距離を測っている。', material: 'Mineral / Clay', observation: 'Opening & weight', alt: '砂色の空間に立つ緑灰色のアーチと、小さな赤土色の球体' },
        { title: 'Layered horizon', sub: '重なる水平', text: '積み重ねるほど、隙間が輪郭になる。低い光を受けた円盤の連なりに、静止した時間の厚みを読む。', material: 'Chalk / Pigment', observation: 'Layer & interval', alt: '暗い青緑の空間に積み重なる、白亜色と赤土色の三枚の厚い円盤' },
        { title: 'Leaning light', sub: '傾いた光', text: '支える面と、寄りかかる面。わずかな傾きが影を長く伸ばし、空間にひとつの方向を与える。', material: 'Plaster / Oxide', observation: 'Balance & shadow', alt: '淡い石膏色の空間で交差する、黄土色と濃灰色の二枚の傾いた板' }
      ];
      let instanceId = 0;
      
      // Original artwork; the same canvases supply the fallback and GPU textures.
      function makePlate(index) {
        const canvas = document.createElement('canvas');
        canvas.width = CONFIG.textureWidth; canvas.height = CONFIG.textureHeight;
        canvas.setAttribute('aria-hidden', 'true');
        const c = canvas.getContext('2d');
        if (!c) throw new Error('Canvas 2D unavailable');
        c.scale(canvas.width / 1200, canvas.height / 960);
        const palettes = [['#ded2b9','#8a9988','#b8b19a'],['#516d69','#1d393b','#3c5651'],['#e6d9c4','#b3b0a0','#c6bca5']];
        const p = palettes[index];
        const wall = c.createLinearGradient(120,0,1100,850);
        wall.addColorStop(0,p[0]); wall.addColorStop(1,p[1]); c.fillStyle=wall; c.fillRect(0,0,1200,960);
        c.fillStyle=p[2]; c.fillRect(0,675,1200,285);
        c.strokeStyle='rgba(255,255,255,.16)'; c.beginPath(); c.moveTo(0,675); c.lineTo(1200,675); c.stroke();
        const poly=(points,fill)=>{c.beginPath();points.forEach(([x,y],i)=>i?c.lineTo(x,y):c.moveTo(x,y));c.closePath();c.fillStyle=fill;c.fill();};
        c.save();c.filter='blur(20px)';poly([[350,745],[780,720],[1100,905],[625,872]],'rgba(14,27,23,.25)');c.restore();
        if(index===0){
          const arch=new Path2D();arch.moveTo(390,750);arch.lineTo(390,385);arch.arc(600,385,210,Math.PI,0);arch.lineTo(810,750);arch.closePath();arch.moveTo(515,750);arch.lineTo(515,395);arch.arc(600,395,85,Math.PI,0);arch.lineTo(685,750);arch.closePath();
          c.save();c.translate(28,-15);c.fillStyle='#77816a';c.fill(arch,'evenodd');c.restore();
          const stone=c.createLinearGradient(380,240,810,750);stone.addColorStop(0,'#7f8b70');stone.addColorStop(.5,'#485f50');stone.addColorStop(1,'#30463e');c.fillStyle=stone;c.fill(arch,'evenodd');
          c.save();c.filter='blur(13px)';c.fillStyle='rgba(24,30,24,.32)';c.beginPath();c.ellipse(796,810,98,18,0,0,Math.PI*2);c.fill();c.restore();
          const sphere=c.createRadialGradient(755,714,4,780,750,85);sphere.addColorStop(0,'#d5aa7a');sphere.addColorStop(.55,'#b77b50');sphere.addColorStop(1,'#674535');c.fillStyle=sphere;c.beginPath();c.arc(782,745,73,0,Math.PI*2);c.fill();
        }else if(index===1){
          [710,555,400].forEach((y,i)=>{
            const x=600+(i-1)*36,rx=226-i*17,ry=65;
            const side=c.createLinearGradient(x-rx,0,x+rx,0);side.addColorStop(0,i===1?'#7b462e':'#939a85');side.addColorStop(.4,i===1?'#c08a60':'#d4d0b4');side.addColorStop(1,i===1?'#714937':'#7b8878');
            c.fillStyle=side;c.beginPath();c.ellipse(x,y+63,rx,ry,0,0,Math.PI);c.lineTo(x-rx,y);c.ellipse(x,y,rx,ry,0,Math.PI,Math.PI*2);c.closePath();c.fill();
            const top=c.createLinearGradient(x-rx,y-ry,x+rx,y+ry);top.addColorStop(0,i===1?'#d9a379':'#eee4c9');top.addColorStop(1,i===1?'#9d6747':'#b2baa1');c.fillStyle=top;c.beginPath();c.ellipse(x,y,rx,ry,0,0,Math.PI*2);c.fill();c.strokeStyle='rgba(255,255,255,.2)';c.stroke();
          });
        }else{
          poly([[365,770],[510,280],[554,265],[412,765]],'#e4ba78');
          const ochre=c.createLinearGradient(400,300,770,750);ochre.addColorStop(0,'#cba463');ochre.addColorStop(1,'#926536');poly([[412,765],[554,265],[805,362],[665,830]],ochre);
          poly([[570,795],[481,462],[514,440],[608,795]],'#718071');
          const dark=c.createLinearGradient(500,450,790,800);dark.addColorStop(0,'#52675b');dark.addColorStop(1,'#263f38');poly([[608,795],[514,440],[714,402],[820,742]],dark);
          c.fillStyle='#e0d5b9';c.beginPath();c.ellipse(427,805,54,18,0,0,Math.PI*2);c.fill();
        }
        let seed=913+index*177;
        const rand=()=>{seed=(Math.imul(seed,1664525)+1013904223)>>>0;return seed/4294967296;};
        for(let n=0;n<28000;n++){c.fillStyle=n%2?'rgba(255,255,240,.055)':'rgba(20,30,23,.045)';c.fillRect(rand()*1200,rand()*960,1+rand()*2,1+rand()*2);}
        const shade=c.createRadialGradient(560,420,260,600,480,850);shade.addColorStop(0,'rgba(0,0,0,0)');shade.addColorStop(1,'rgba(13,24,19,.18)');c.fillStyle=shade;c.fillRect(0,0,1200,960);
        return canvas;
      }
      
      export function mountEditorial(root) {
        root.editorialCleanup?.();
        const $=s=>root.querySelector(s);
        const viewport=$('.ed-viewport'), image=$('.ed-image'), fallback=$('.ed-fallback');
        const controls=$('.ed-controls'), mode=$('.ed-mode'), help=$('.ed-help');
        const buttons=[...controls.querySelectorAll('button')];
        // Keep the authored no-JS artwork for subsequent mounts as well.
        if(!root.editorialInitial)root.editorialInitial=fallback.firstElementChild.cloneNode(true);
        fallback.replaceChildren(root.editorialInitial.cloneNode(true));fallback.hidden=false;
        const abort=new AbortController(), signal=abort.signal;
        const motion=matchMedia('(prefers-reduced-motion: reduce)');
        const plates=Array(WORKS.length).fill(null);
        let alive=true, interactive=false, current=0, target=0, intent=0;
        let busy=false, pending=null, started=0, raf=0, generationTimer=0, settleTimer=0;
        let gpu=null, loading=false, failed=false, sizeDirty=true, observer=null;
        help.id=`editorial-help-${++instanceId}`;
        const number=i=>String(i+1).padStart(2,'0');
      
        function showStatic(){if(plates[current])fallback.replaceChildren(plates[current]);fallback.hidden=false;}
        function hint(){
          if(!interactive)return;
          const base=gpu?'WEBGL EDITION':motion.matches?'動きを抑えた表示':failed?'静的表示':'静的表示 / GPU準備中';
          mode.textContent=base+(pending?` — ${number(pending.index)}を予約`:'');
          buttons.forEach(b=>b.toggleAttribute('data-queued',!!pending&&Number(b.dataset.index)===pending.index));
        }
        function caption(announce=false){
          const w=WORKS[current];
          $('.ed-number').textContent=number(current);$('[data-plate]').textContent=number(current);$('[data-fig]').textContent=number(current);
          $('.ed-caption h2').textContent=w.title;$('.ed-subtitle').textContent=w.sub;$('.ed-description').textContent=w.text;
          $('[data-material]').textContent=w.material;$('[data-observation]').textContent=w.observation;
          // Never hidden: shared semantics for SVG, Canvas 2D and WebGL.
          image.setAttribute('aria-label',w.alt);
          viewport.setAttribute('aria-label',`作品${current+1}：${w.sub}`);
          buttons.forEach(b=>{if(b.hasAttribute('data-index')){if(Number(b.dataset.index)===current)b.setAttribute('aria-current','true');else b.removeAttribute('aria-current');}});
          if(announce)$('.ed-sr').textContent=`${current+1} / ${WORKS.length}：${w.sub}`;
        }
        function changing(value){busy=value;root.classList.toggle('is-changing',value);}
        function request(){if(alive&&gpu&&!raf)raf=requestAnimationFrame(tick);}
        function resizeGPU(){
          if(!gpu)return;
          const r=viewport.getBoundingClientRect(),w=Math.max(1,r.width),h=Math.max(1,r.height);
          gpu.renderer.setPixelRatio(Math.min(window.devicePixelRatio||1,CONFIG.dprCap));gpu.renderer.setSize(w,h,false);gpu.material.uniforms.uAspect.value=w/h;sizeDirty=false;
        }
        function invalidate(){sizeDirty=true;request();}
        function release(g){
          g.renderer.domElement.removeEventListener('webglcontextlost',lost);
          g.geometry?.dispose();g.material?.dispose();g.textures.forEach(t=>t?.dispose());
          g.renderer.dispose();g.renderer.forceContextLoss();g.renderer.domElement.remove();
        }
        function disposeGPU(){if(gpu){const g=gpu;gpu=null;release(g);}}
        function planDrain(delay=0){
          if(!alive||!pending||busy||settleTimer)return;
          settleTimer=setTimeout(()=>{settleTimer=0;drain();},delay);
        }
        function commit(announce=true,hold=true){
          current=target;changing(false);caption(announce);
          if(gpu){const u=gpu.material.uniforms;u.uA.value=gpu.textures[current];u.uB.value=gpu.textures[current];u.uP.value=0;}
          else showStatic();
          if(pending?.index===current)pending=null;
          if(!pending)intent=current;
          hint();
          if(hold&&!motion.matches){
            clearTimeout(settleTimer);
            settleTimer=setTimeout(()=>{settleTimer=0;drain();},CONFIG.settle);
          }else planDrain();
        }
        function degrade(){
          failed=true;cancelAnimationFrame(raf);raf=0;disposeGPU();
          if(busy)commit();else{showStatic();hint();planDrain();}
        }
        function lost(event){event.preventDefault();degrade();}
        function tick(now){
          raf=0;if(!alive||!gpu)return;
          try{
            if(sizeDirty)resizeGPU();
            if(busy){
              const t=Math.min(1,Math.max(0,(now-started)/CONFIG.duration)),p=t*t*(3-2*t);
              gpu.material.uniforms.uP.value=p;root.style.setProperty('--reveal',String(p));
              if(t===1)commit();
            }
            gpu.renderer.render(gpu.scene,gpu.camera);
          }catch(error){degrade();return;}
          if(busy)request();
        }
        function start(next,direction){
          target=next;
          if(!gpu||motion.matches){commit(true,false);return;}
          const u=gpu.material.uniforms;
          u.uA.value=gpu.textures[current];u.uB.value=gpu.textures[target];u.uDirection.value=direction||Math.sign(target-current);u.uP.value=0;
          root.style.setProperty('--reveal','0');changing(true);started=performance.now();request();
        }
        function drain(){
          if(!alive||!interactive||busy||settleTimer||!pending)return;
          const job=pending;
          if(!plates[job.index]){scheduleGeneration();return;}
          pending=null;hint();
          if(job.index===current){intent=current;return;}
          start(job.index,job.direction);
        }
        // All commands share one slot. Relative commands use the latest requested index.
        function select(next,direction){
          if(!alive||!interactive)return;
          next=(next%WORKS.length+WORKS.length)%WORKS.length;
          const previousIntent=intent;intent=next;
          pending={index:next,direction:direction||Math.sign(next-previousIntent)||1};
          hint();drain();
        }
        function activate(){
          controls.addEventListener('click',event=>{
            const b=event.target.closest('button');if(!b||!controls.contains(b))return;
            if(b.hasAttribute('data-step')){const d=Number(b.dataset.step);select(intent+d,d);}else select(Number(b.dataset.index));
          },{signal});
          root.addEventListener('keydown',event=>{
            if(event.altKey||event.ctrlKey||event.metaKey||event.shiftKey||/INPUT|TEXTAREA|SELECT/.test(event.target.tagName)||event.target.isContentEditable)return;
            if(event.key==='ArrowRight'){event.preventDefault();select(intent+1,1);}
            else if(event.key==='ArrowLeft'){event.preventDefault();select(intent-1,-1);}
            else if(event.key==='Home'){event.preventDefault();select(0,-1);}
            else if(event.key==='End'){event.preventDefault();select(WORKS.length-1,1);}
          },{signal});
          interactive=true;controls.hidden=false;
          help.textContent='番号・前後ボタンで選択。図版またはボタンにフォーカス中は ← → / Home / End。遷移中は最後の入力を予約します。';
          help.hidden=false;viewport.setAttribute('tabindex','0');viewport.setAttribute('aria-describedby',help.id);hint();
        }
        function scheduleGeneration(delay=CONFIG.generationGap){
          if(!alive||generationTimer||plates.every(Boolean))return;
          generationTimer=setTimeout(generateNext,delay);
        }
        function generateNext(){
          generationTimer=0;if(!alive)return;
          const i=pending&&!plates[pending.index]?pending.index:plates.findIndex(p=>!p);
          if(i<0)return;
          try{plates[i]=makePlate(i);}catch(error){cleanup();mode.textContent='静的図版 / 図版生成を利用できません';return;}
          if(gpu){try{gpu.textures[i]=gpu.makeTexture(plates[i]);}catch(error){degrade();}}
          if(!interactive){showStatic();caption();activate();boot();}
          drain();scheduleGeneration();
        }
      
        async function boot(){
          if(!alive||!interactive||gpu||loading||motion.matches||failed)return;
          loading=true;hint();let candidate=null;
          try{
            const THREE=await import('three');
            if(!alive||motion.matches)return;
            const renderer=new THREE.WebGLRenderer({alpha:false,antialias:false,depth:false,stencil:false,powerPreference:'low-power'});
            candidate={renderer,geometry:null,material:null,textures:Array(WORKS.length).fill(null)};
            renderer.outputColorSpace=THREE.SRGBColorSpace;
            let shaderError=false;renderer.debug.onShaderError=()=>{shaderError=true;};
            const makeTexture=plate=>{const t=new THREE.CanvasTexture(plate);t.colorSpace=THREE.SRGBColorSpace;t.generateMipmaps=false;t.minFilter=THREE.LinearFilter;t.magFilter=THREE.LinearFilter;return t;};
            const textures=candidate.textures;
            plates.forEach((plate,i)=>{if(plate)textures[i]=makeTexture(plate);});
            const geometry=candidate.geometry=new THREE.PlaneGeometry(2,2);
            const material=candidate.material=new THREE.ShaderMaterial({depthTest:false,depthWrite:false,uniforms:{uA:{value:textures[current]},uB:{value:textures[current]},uP:{value:0},uDirection:{value:1},uAspect:{value:1.25},uImageAspect:{value:CONFIG.textureWidth/CONFIG.textureHeight},uBands:{value:CONFIG.bands},uStagger:{value:CONFIG.stagger},uDistortion:{value:CONFIG.distortion}},vertexShader:`varying vec2 vUv;
      void main(){vUv=uv;gl_Position=vec4(position.xy,0.0,1.0);}`,fragmentShader:`precision highp float;
      uniform sampler2D uA,uB;
      uniform float uP,uDirection,uAspect,uImageAspect,uBands,uStagger,uDistortion;
      varying vec2 vUv;
      vec2 cover(vec2 uv){vec2 s=vec2(1.0);if(uAspect<uImageAspect)s.x=uAspect/uImageAspect;else s.y=uImageAspect/uAspect;return (uv-.5)*s+.5;}
      void main(){
       float q=uDirection>0.0?vUv.x:1.0-vUv.x;
       float row=floor(vUv.y*uBands);
       float threshold=mix(-.16,1.16,uP);
       float edge=q+sin(row*1.71)*uStagger-threshold;
       float mask=1.0-smoothstep(-.018,.018,edge);
       if(uP<=0.0)mask=0.0;if(uP>=1.0)mask=1.0;
       float envelope=sin(uP*3.14159265);
       float seam=exp(-abs(edge)*32.0)*envelope;
       vec2 delta=vec2(uDirection*uDistortion*seam,sin(row*2.1)*.004*seam);
       vec3 a=texture2D(uA,clamp(cover(vUv+delta),.001,.999)).rgb;
       vec3 b=texture2D(uB,clamp(cover(vUv-delta*.65),.001,.999)).rgb;
       vec3 color=mix(a,b,mask)*(1.0-.14*seam);
       color+=vec3(.035,.029,.021)*seam*mask;
       gl_FragColor=vec4(color,1.0);
       #include <colorspace_fragment>
      }`});
            const scene=new THREE.Scene();scene.add(new THREE.Mesh(geometry,material));
            const camera=new THREE.OrthographicCamera(-1,1,1,-1,0,1);
            const r=viewport.getBoundingClientRect(),w=Math.max(1,r.width),h=Math.max(1,r.height);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio||1,CONFIG.dprCap));renderer.setSize(w,h,false);material.uniforms.uAspect.value=w/h;
            renderer.compile(scene,camera);renderer.render(scene,camera);
            if(shaderError||renderer.getContext().isContextLost())throw new Error('GPU startup failed');
            gpu={renderer,geometry,material,textures,scene,camera,makeTexture};candidate=null;sizeDirty=false;
            renderer.domElement.className='ed-gpu';renderer.domElement.setAttribute('aria-hidden','true');renderer.domElement.addEventListener('webglcontextlost',lost);
            image.append(renderer.domElement);fallback.hidden=true;hint();
          }catch(error){if(candidate)release(candidate);if(alive)degrade();}
          finally{loading=false;}
        }
      
        function cleanup(){
          if(!alive)return;
          alive=false;interactive=false;abort.abort();observer?.disconnect();
          cancelAnimationFrame(raf);clearTimeout(generationTimer);clearTimeout(settleTimer);
          raf=generationTimer=settleTimer=0;pending=null;target=intent=current;
          disposeGPU();changing(false);showStatic();caption(false);
          viewport.removeAttribute('tabindex');viewport.removeAttribute('aria-describedby');
          controls.hidden=true;help.hidden=true;help.textContent='';help.removeAttribute('id');
          buttons.forEach(b=>b.removeAttribute('data-queued'));
          $('.ed-sr').textContent='';mode.textContent='静的図版 / '+number(current);root.style.removeProperty('--reveal');
          // Preserve only the visible fallback canvas; release other CPU-side images.
          plates.fill(null);
          if(root.editorialCleanup===cleanup)delete root.editorialCleanup;
        }
      
        root.editorialCleanup=cleanup;
        controls.hidden=true;help.hidden=true;help.textContent='';
        viewport.removeAttribute('tabindex');viewport.removeAttribute('aria-describedby');
        changing(false);caption();$('.ed-sr').textContent='';mode.textContent='静的図版 / 図版を準備中';
        observer=typeof ResizeObserver==='function'?new ResizeObserver(invalidate):null;observer?.observe(viewport);
        window.addEventListener('resize',invalidate,{signal,passive:true});
        window.addEventListener('pageshow',()=>{invalidate();planDrain();},{signal});
        window.addEventListener('pagehide',event=>{if(!event.persisted)cleanup();},{signal});
        motion.addEventListener('change',()=>{
          if(motion.matches){
            cancelAnimationFrame(raf);raf=0;clearTimeout(settleTimer);settleTimer=0;disposeGPU();
            if(busy)commit(true,false);else{showStatic();hint();planDrain();}
          }else boot();
        },{signal});
        scheduleGeneration(0);
        return cleanup;
      }
      
      const stage=document.querySelector('.daily-stage');
      if(stage)mountEditorial(stage);
---

# Day 061 — Three.jsで作る、余白を編むエディトリアルスライダー

> **Reference study:** [Clmt. — Photography — Clement Merouani / development by Guillaume Colombel](https://www.cssdesignawards.com/sites/clmt-photography/37055/) / CSS Design Awards  
> **主軸:** Three.js / **品質レビュー:** 89/100

提供されたCSSDA資料で確認できるWebGL採用と受賞歴を起点に、図版の順序・動き・本文の可読性を研究しました。具体的なスライダー機構とThree.js採用は未確認です。約1.65：0.9の誌面比率、980msの分節リビール、完了時の本文更新は独自の設計判断であり、図版もCanvasで生成しています。

# Day 061 / 365 — 余白を編む、エディトリアルスライダー

公開日：2026-12-02  
主軸技術：Three.js

## 参考にした表現

参考は **Clmt. — Photography**。写真はClement Merouani、開発はGuillaume Colombel。提供された[CSS Design Awardsの掲載資料](https://www.cssdesignawards.com/sites/clmt-photography/37055/)では、WebGLの使用と2020年5月の受賞実績が確認できます。一方、具体的なスライダー機構やThree.jsの採用は確認できません。今回の分節リビールは、元サイトのコードを再現するものではなく、独自の実装仮説です。

研究の主題は「動く図版と、読むための時間をどう共存させるか」。これを次の三つの設計へ翻訳しました。

- **図版と本文の比率は約1.65：0.9。** 図版に視線を集めつつ、文章を画像上へ重ねず独立した読書領域へ置きます。
- **遷移は980ms。** 写真集のページを送るような間合いを狙った初期値です。参考サイトの計測値ではありません。本文は220msで退場し、その後は図版の移行を見せます。
- **本文は遷移完了時に確定。** 境界の通過率で文章を往復させず、現在作品と説明の対応関係を安定させます。予約入力がある場合にも240msの停止区間を挟みます。ただし、これは全文を読むための時間ではなく、確定状態を認識するための間です。

ブランド、写真、ロゴ、コピーは使用せず、Canvasで生成する建築的静物と独自の誌面構成へ再構築しています。

## 完成形

架空の造形誌「STILL / INTERVAL」。紙色、墨色、錆色を基調に、アーチ・円盤・傾いた板の三作品を紹介します。図版は横段ごとにわずかな時差を持って開き、境界だけに変位と薄い陰影が現れます。

デスクトップは見開き、モバイルは図版から本文へ読む一列構成。本文を16px、補助情報を原則12px以上とし、小さな文字へ依存せず、余白と罫線で編集物らしさを作ります。

前後ボタン、番号、左右矢印、Home / Endに対応します。自動再生、wheelの抑止、独自のページ履歴はありません。

## 実装設計

### 共通の画像説明

常設の `.ed-image` に `role="img"` と作品の詳細説明を持たせます。その内部にあるSVG、Canvas、WebGL Canvasは装飾扱いです。GPUへ切り替えても、非表示にするのは静的描画層だけであり、意味情報を持つラッパーは残ります。

操作領域は外側の `.ed-viewport` です。作品名を示すグループ名、詳細な画像説明、操作説明をそれぞれ分離し、確定時に作品名と画像説明を更新します。

### 操作可能状態

初期HTMLには `tabindex` とキーボード案内を置きません。初期図版の生成が成功し、操作リスナーを登録した後にだけフォーカスと案内を有効化します。JavaScript無効時、生成失敗時、破棄後には操作不能なフォーカス対象を残しません。

Three.jsの読み込み失敗やWebGL非対応は、操作全体の失敗とは分けています。この場合は生成Canvasを使った静的スライダーとして操作を継続します。

### 最後の入力を一件予約

すべての操作を `select()` へ集約します。遷移中の入力は捨てず、最後の目的地だけを予約します。前後操作は「最後に要求した番号」を基準にするため、連打で目的地を進められます。番号選択とHome / Endは絶対位置で上書きします。

遷移中のボタンも操作可能なので、`aria-disabled` は付けません。予約番号は下線で示し、live regionでは確定した作品だけを通知します。シェーダーを途中で別の画像へ差し替えることはせず、現在の遷移を完了させてから予約を処理します。

### 分割生成

初期作品を先に生成して操作を有効化し、残りは別々のタイマーへ分割します。生成待ちの作品が選択された場合は、その作品を次の生成対象として優先します。未生成の画像へ遷移することはありません。

一作品内の描画は同期処理です。この分割だけで長時間タスクを完全に防げるわけではないため、実画像や高密度生成へ拡張する場合は、WorkerやOffscreenCanvasを別途検討してください。

HTML・CSS・JavaScriptを同じページに配置し、JavaScriptはES moduleとして実行します。`three` を解決できるビルド環境が必要です。SPAでは `mountEditorial(root)` の戻り値をアンマウント時に呼んでください。末尾の自動初期化は、必要に応じてルート管理側へ移します。

## シェーダー/レンダリング

正投影カメラと一枚のPlaneに、旧図版と新図版のCanvasTextureを渡します。横段の番号から小さな位相差を作り、方向付きのマスクで二枚を合成します。

UV変位は境界からの距離に応じて減衰させ、さらに `sin(π × progress)` を掛けます。したがって開始・完了時には変形と陰影が消え、静止図版へ戻ります。cover用UVで縦横比を維持し、CanvasTextureにはsRGBを指定、シェーダー出力にも色空間変換を適用します。

静止中は継続RAFを回しません。遷移、リサイズ、復帰時だけ描画します。リサイズ要求はRAFへ集約し、DPRを1.6に制限します。

## 実務での使いどころ

建築Works、工芸ブランドの素材特集、展示会の作品紹介、出版社のキャンペーンに向いています。図版上に説明を重ねないため、写真の明暗に左右されず本文のコントラストを維持できます。

実画像へ置き換える場合は、作品データへ代替説明とトリミング位置を追加し、デコード完了後に遷移を許可します。多数の作品を扱う場合は全画像をGPUへ保持せず、現在画像と隣接画像を中心とするキャッシュへ変更してください。

## 調整パラメータ

| パラメータ | 初期値 | 役割 |
| --- | --- | --- |
| `duration` | 980ms | 分節リビールの尺 |
| `settle` | 240ms | 予約遷移までの静止区間 |
| `generationGap` | 40ms | 作品生成タスク間の間隔 |
| `dprCap` | 1.6 | 描画密度の上限 |
| `textureWidth / textureHeight` | 1200 / 960 | 生成図版の解像度 |
| `bands` | 9 | 横段の数 |
| `stagger` | 0.048 | 段ごとの位相差 |
| `distortion` | 0.032 | 境界の変位量 |

動きを抑えたい場合は、まず `distortion` と `stagger` を下げます。尺は実際の写真と文章量を入れてから判断してください。

## パフォーマンスとアクセシビリティ

reduced-motionではGPUを起動せず、静的図版を即時切り替えします。実行中に設定が変わった場合も、進行中の遷移を確定し、静的表示へ移ります。設定解除後は、GPUが失敗状態でなければ再起動します。

WebGL生成失敗、シェーダー診断、コンテキスト喪失時にはCanvasへ退避します。GPU表示中も詳細な画像説明は常設ラッパーに残ります。非表示層には `hidden` と、それを保証するCSSを用います。

cleanupではRAF、生成・予約タイマー、イベント、ResizeObserver、Geometry、Material、Texture、Rendererを解放します。操作案内とtabindexを除去し、現在の図版と説明を静的に残します。BFCacheへ入るpagehideでは破棄せず、復帰時に再描画します。

**検証状況：この出力ではブラウザ・実機・性能検証を実施していません。** 以下を納品前の確認項目としてください。

1. GPU／Canvas／初期SVGそれぞれで、画像説明が一度だけ読まれ、操作説明と分離されていること。
2. JavaScript無効、初期生成失敗、後続生成失敗、cleanup後に、偽の操作案内やフォーカス対象が残らないこと。
3. 遷移中の連打、番号選択、Home / Endで最後の要求が予約され、確定通知と図版・本文が一致すること。
4. 対象Three.jsバージョンのシェーダー診断と、WebGL／Canvas間の色差。
5. Chrome・Firefox・Safari、iOS・Androidでの初期応答性、文字の釣り合い、320px幅、200%文字拡大、縦横回転、図版のトリミング。
6. reduced-motionの実行中変更、コンテキスト喪失、BFCache、連続マウント／破棄。
7. Performanceパネルで一作品の生成時間、遷移中のフレーム時間、静止時のRAF停止を確認すること。
