---
title: "GLSLで作る、引いた形を残して比べるドラッグ・ディストーション"
description: "生成版画を引き、変形を保持して原画と比較するGLSL素材実験室。固定時間ステップの復元、変位場のゼロ検出、設定変更後も有効なcleanup、複数配置のARIAまで設計します。"
category: "GLSLマテリアルコントローラー"
categorySlug: "glsl-material-controller"
categoryDescription: "GLSLの生成・変位処理を、素材の印象や形状を操作して比較する実務向けUIへ組み込むデザインスタディ。"
tags:
  - "GLSL"
  - "drag distortion"
  - "固定時間ステップ"
  - "ping-pong"
  - "生成版画"
  - "アクセシビリティ"
  - "Daily Lab"
date: "2026年12月3日"
publishedAt: "2026-12-03"
readTime: "10分"
viewer: playground
thumbnail: runtime
layout: tutorial
dailyLab: true
day: 62
focus: "GLSL"
concept: "生成版画を引き、残った形を保持して原画と比較する素材実験室。局所的なGLSL変位場を造形と観察のUIにし、固定時間ステップの復元、実際のゼロ判定、安定した所有コントローラーで実装を支える。"
referenceTitle: "Nod Marketing — WebGL fluid distortion"
referenceUrl: "https://www.cssdesignawards.com/sites/nod-marketing/49785/"
referencePlatform: "CSS Design Awards"
qualityScore: 87
files:
  - name: index.html
    language: html
    content: |
      <section class="daily-stage" data-live="false" aria-label="REMANENCE かたちの余韻">
        <header class="rm-top"><div class="rm-mark"><i aria-hidden="true"></i> REMANENCE / MATERIAL OFFICE</div><span>062 — 365 · 2026.12.03</span></header>
        <div class="rm-intro">
          <div><p class="rm-kicker">STUDIES IN RESIDUAL FORM / NO. 062</p><h1 data-id="title">REMANENCE</h1><p class="rm-subtitle">かたちの余韻。</p></div>
          <p class="rm-lead">線を引く。形を残す。原画と見比べる。<br>触れた方向だけが、静かな版画に記憶される。<br>時間と変形を観察する、素材の実験室。</p>
        </div>
        <div class="rm-workspace">
          <div class="rm-plate">
            <div class="rm-surface" role="group" aria-label="生成版画の変形エリア" tabindex="-1">
              <div class="rm-fallback" aria-hidden="true">
                <svg viewBox="0 0 1400 1000" preserveAspectRatio="xMidYMid slice"><rect width="1400" height="1000" fill="#dfe2d3"/><g fill="none" stroke="#29494a" transform="translate(700 500) rotate(-14)"><ellipse rx="450" ry="290"/><ellipse rx="430" ry="275"/><ellipse rx="410" ry="260"/><ellipse rx="390" ry="245"/><ellipse rx="370" ry="230"/><ellipse rx="350" ry="215"/><ellipse rx="330" ry="200"/><ellipse rx="310" ry="185"/><ellipse rx="290" ry="170"/><ellipse rx="270" ry="155"/><ellipse rx="250" ry="140"/><ellipse rx="230" ry="125"/><ellipse rx="210" ry="110"/><ellipse rx="190" ry="95"/></g><g stroke="#6d8479"><path d="M70 500h40M1290 500h40M700 65v40M700 895v40"/></g></svg>
              </div>
              <span class="rm-surface-label" aria-hidden="true">PLATE 01 / CONTOUR MEMORY</span><i class="rm-corner a" aria-hidden="true"></i><i class="rm-corner b" aria-hidden="true"></i>
            </div>
            <div class="rm-caption"><span data-id="art">01 — 偏心する輪郭 / 生成版画</span><span>INK · FIELD · PAPER</span></div>
            <p class="rm-sr-only" data-id="description">淡い紙の上に、深緑の細い輪郭線が幾重にも重なり、斜めに傾いた環状の帯をつくる版画。帯の中心には余白があり、外周は偏心した曲線を描きます。変形操作では、触れた周囲の線が引いた方向へ伸びます。</p>
          </div>
          <aside class="rm-controls" aria-label="素材の操作">
            <div class="rm-control-head"><span>FIELD CONTROL</span><strong>01</strong></div>
            <div><h2>引いて、観察する。</h2><p data-id="help">静止版画を表示しています。</p></div>
            <div class="rm-button-stack"><button type="button" data-action="hold" aria-pressed="false" disabled>変形を保持</button><button type="button" data-action="compare" aria-pressed="false" disabled>原画と比較</button></div>
            <div><div class="rm-range-label"><label data-for="recovery">回復の速さ</label><output data-id="value" data-for="recovery">1.65</output></div><input data-id="recovery" aria-label="回復の速さ" type="range" min="0.7" max="3.2" step="0.05" value="1.65" disabled></div>
            <div class="rm-button-stack"><div class="rm-directions"><button type="button" data-action="left" disabled aria-label="中央を左へ引く">← 左へ</button><button type="button" data-action="right" disabled aria-label="中央を右へ引く">右へ →</button></div><button type="button" data-action="reset" disabled>原状に戻す ↺</button></div>
            <p class="rm-status" role="status" aria-live="polite">静止版画を表示しています。</p>
          </aside>
        </div>
        <footer class="rm-footer"><p class="rm-note">LOCAL DEFORMATION / GENERATED ARTWORK<br>変形は視覚的なスタディであり、実素材の物性を再現するものではありません。</p><p>DRAG TO LEAVE A TRACE.<br>RELEASE TO LET IT GO.</p></footer>
      </section>
  - name: styles.css
    language: css
    content: |
      .daily-stage{--paper:#eeeede;--ink:#172a30;--muted:#495d57;--line:#bac3b5;--acid:#dcf49a;background:var(--paper);color:var(--ink);font-family:Arial,'Noto Sans JP',sans-serif;padding:26px clamp(18px,4vw,64px) 22px;max-width:1800px;margin:auto;box-sizing:border-box}.daily-stage *{box-sizing:border-box}.daily-stage [hidden]{display:none!important}.daily-stage button,.daily-stage input{font:inherit}.daily-stage button{color:inherit}.rm-sr-only{position:absolute!important;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap;border:0}.rm-top,.rm-footer,.rm-caption{display:flex;justify-content:space-between;gap:18px;align-items:center}.rm-top{border-bottom:1px solid var(--line);padding-bottom:20px;font-size:12px;letter-spacing:.09em;flex-wrap:wrap}.rm-mark{display:flex;align-items:center;gap:10px;font-weight:700}.rm-mark i{width:13px;height:13px;border:1px solid currentColor;transform:rotate(45deg);display:block;flex-shrink:0}.rm-intro{display:grid;grid-template-columns:minmax(0,1fr) 300px;gap:40px;padding:38px 0 32px;align-items:end}.rm-kicker{font-size:12px;letter-spacing:.13em;margin:0 0 15px;line-height:1.6}.rm-intro h1{font-size:clamp(42px,7.6vw,116px);font-weight:400;letter-spacing:-.075em;line-height:.95;margin:0 0 17px}.rm-subtitle{font-size:clamp(18px,2vw,25px);font-weight:400;margin:0;letter-spacing:.1em}.rm-lead{font-size:14px;line-height:1.9;margin:0;max-width:34em}.rm-workspace{display:grid;grid-template-columns:minmax(0,1fr) 292px;border:1px solid var(--line);background:#e0e3d6}.rm-plate{min-width:0;padding:13px;position:relative}.rm-surface{position:relative;overflow:hidden;aspect-ratio:1.48;background:#dfe2d3;isolation:isolate;outline-offset:3px}.daily-stage[data-live='true'] .rm-surface{cursor:grab;touch-action:pan-y pinch-zoom}.daily-stage[data-dragging='true'] .rm-surface{cursor:grabbing}.daily-stage[data-comparing='true'] .rm-surface{cursor:default}.rm-fallback,.rm-fallback svg,.rm-fallback canvas,.rm-gpu{position:absolute;inset:0;width:100%;height:100%;display:block}.rm-fallback canvas{object-fit:cover}.rm-corner{position:absolute;z-index:2;pointer-events:none;width:17px;height:17px;border-color:#50645d;border-style:solid;opacity:.6}.rm-corner.a{left:15px;top:15px;border-width:1px 0 0 1px}.rm-corner.b{right:15px;bottom:15px;border-width:0 1px 1px 0}.rm-surface-label{position:absolute;left:28px;top:23px;font-size:11px;letter-spacing:.1em;pointer-events:none;z-index:2}.rm-caption{font-size:12px;letter-spacing:.03em;padding:13px 3px 1px;flex-wrap:wrap;line-height:1.6}.rm-caption span:last-child{color:var(--muted)}.rm-controls{border-left:1px solid var(--line);padding:25px 22px;display:flex;flex-direction:column;gap:20px;background:#e9ecdf;min-width:0}.rm-control-head{display:flex;justify-content:space-between;align-items:start;font-size:12px;letter-spacing:.09em}.rm-control-head strong{font-size:28px;line-height:1;font-weight:400;letter-spacing:-.06em}.rm-controls h2{font-size:18px;font-weight:400;margin:0 0 9px}.rm-controls p{font-size:14px;line-height:1.8;margin:0;color:var(--muted)}.rm-controls button{border:1px solid #8b9c8d;border-radius:0;background:transparent;padding:12px 10px;min-height:46px;font-size:14px;cursor:pointer;transition:background .15s,color .15s}.rm-controls button:hover:not(:disabled){background:#d8dfcb}.rm-controls button[aria-pressed='true']{background:var(--ink);color:var(--acid);border-color:var(--ink)}.rm-controls button:disabled{opacity:.5;cursor:default}.rm-controls button:focus-visible,.rm-controls input:focus-visible,.rm-surface:focus-visible{outline:2px solid #234b37;outline-offset:4px}.rm-button-stack{display:grid;gap:8px}.rm-directions{display:grid;grid-template-columns:1fr 1fr;gap:8px}.rm-range-label{display:flex;justify-content:space-between;gap:10px;font-size:14px;margin-bottom:8px}.rm-controls input{width:100%;accent-color:#253f32;min-height:36px;margin:0}.rm-status{border-top:1px solid var(--line);padding-top:16px;margin-top:auto!important;min-height:68px}.rm-status::before{content:'';display:inline-block;width:6px;height:6px;background:#778473;margin-right:7px;border-radius:50%}.daily-stage[data-live='true'] .rm-status::before{background:#385f3a}.rm-footer{align-items:start;padding-top:20px;font-size:12px;line-height:1.8;color:var(--muted);flex-wrap:wrap}.rm-footer p{margin:0}.rm-footer p:last-child{text-align:right}.rm-note{max-width:44em}@media(max-width:1000px){.rm-intro{grid-template-columns:1fr;gap:24px}.rm-lead{max-width:46em}.rm-workspace{grid-template-columns:1fr}.rm-controls{border-left:0;border-top:1px solid var(--line);display:grid;grid-template-columns:1fr 1fr;gap:22px}.rm-control-head{grid-column:1/-1}.rm-status{grid-column:1/-1;min-height:0}.rm-surface{aspect-ratio:1.2}}@media(max-width:520px){.daily-stage{padding:18px 14px}.rm-top{font-size:11px;letter-spacing:.05em;gap:10px}.rm-intro{padding:30px 0 24px}.rm-intro h1{font-size:clamp(32px,11vw,58px)}.rm-plate{padding:8px}.rm-surface{aspect-ratio:.94}.rm-controls{padding:22px 16px;grid-template-columns:1fr}.rm-control-head,.rm-status{grid-column:auto}.rm-footer{flex-direction:column;gap:12px}.rm-footer p:last-child{text-align:left}.rm-surface-label{left:22px;font-size:11px;letter-spacing:.04em}}@media(prefers-reduced-motion:reduce){.daily-stage *{transition:none!important}}
  - name: experiment.js
    language: javascript
    content: |
      const owners = new WeakMap();
      let idSequence = 0;
      
      // 変位は表示面のUV単位。fixedStepは量子化の時間設計にも関与する。
      const CONFIG = Object.freeze({
        dpr: 1.6, fieldSize: 256, fixedStep: 1 / 60, maxTicks: 6,
        restCheckSteps: 15, radius: 0.105, gain: 0.72, maxShift: 0.085,
        recovery: 1.65, diffusion: 3.2, advection: 0.16,
        maxPasses: 4, queueLimit: 16
      });
      
      function assignIds(root) {
        let prefix;
        do { prefix = `rm-${++idSequence}-`; }
        while ([...root.querySelectorAll('[data-id]')].some(el => document.getElementById(prefix + el.dataset.id)));
        const ids = new Map();
        root.querySelectorAll('[data-id]').forEach(el => {
          el.id = prefix + el.dataset.id;
          ids.set(el.dataset.id, el.id);
        });
        root.querySelectorAll('[data-for]').forEach(el => el.setAttribute('for', ids.get(el.dataset.for)));
        root.setAttribute('aria-labelledby', ids.get('title'));
        root.querySelector('.rm-surface').setAttribute('aria-describedby', ['art', 'description', 'help'].map(k => ids.get(k)).join(' '));
      }
      
      function makeArtwork() {
        const c = document.createElement('canvas');
        c.width = 1400; c.height = 1000;
        c.setAttribute('aria-hidden', 'true');
        const x = c.getContext('2d');
        if (!x) return null;
        x.fillStyle = '#dfe2d3'; x.fillRect(0, 0, 1400, 1000);
        let seed = 62;
        const rand = () => { seed = (1664525 * seed + 1013904223) >>> 0; return seed / 4294967296; };
        x.fillStyle = 'rgba(35,58,48,.05)';
        for (let i = 0; i < 22000; i++) x.fillRect(rand() * 1400, rand() * 1000, 1, 1);
        x.save(); x.translate(700, 500); x.rotate(-0.22);
        const ink = x.createLinearGradient(-450, -280, 460, 300);
        ink.addColorStop(0, '#16383e'); ink.addColorStop(0.45, '#3b6960');
        ink.addColorStop(0.76, '#1d4044'); ink.addColorStop(1, '#8a9569');
        x.strokeStyle = ink; x.lineWidth = 1.7;
        for (let j = 0; j < 150; j++) {
          const r = 108 + j * 1.43;
          x.beginPath();
          for (let k = 0; k <= 560; k++) {
            const t = k / 560 * Math.PI * 2;
            const px = Math.cos(t) * r * 1.43 + 29 * Math.sin(3 * t + j * 0.017);
            const py = Math.sin(t) * r * 0.94 + 37 * Math.cos(2 * t + j * 0.024);
            if (!k) x.moveTo(px, py); else x.lineTo(px, py);
          }
          x.closePath(); x.stroke();
        }
        x.restore(); x.strokeStyle = '#789083'; x.lineWidth = 1;
        for (let i = 0; i < 19; i++) {
          const y = 140 + i * 40;
          x.beginPath(); x.moveTo(72, y); x.lineTo(i % 3 ? 78 : 88, y);
          x.moveTo(1328, y); x.lineTo(i % 3 ? 1322 : 1312, y); x.stroke();
        }
        x.fillStyle = '#b77e45'; x.beginPath(); x.arc(700, 500, 5, 0, Math.PI * 2); x.fill();
        return c;
      }
      
      // 公開cleanupは所有者に結び付く。内部の設定変更で交換しない。
      export function mount(root) {
        if (!root) return () => {};
        owners.get(root)?.();
        assignIds(root);
        const media = matchMedia('(prefers-reduced-motion: reduce)');
        const abort = new AbortController();
        let disposed = false;
        let destroyCurrent = () => {};
        let artwork = null;
        try { artwork = makeArtwork(); } catch (error) { console.warn('REMANENCE: artwork fallback', error); }
        const fallback = root.querySelector('.rm-fallback');
        fallback.querySelector('canvas')?.remove();
        fallback.querySelector('svg').hidden = Boolean(artwork);
        if (artwork) fallback.append(artwork);
      
        function rebuild() {
          if (disposed) return;
          destroyCurrent();
          destroyCurrent = createInstance(root, artwork, media.matches);
        }
        function destroy() {
          if (disposed) return;
          disposed = true; abort.abort(); destroyCurrent();
          destroyCurrent = () => {}; artwork = null;
          if (owners.get(root) === destroy) owners.delete(root);
        }
        owners.set(root, destroy);
        media.addEventListener('change', rebuild, { signal: abort.signal });
        window.addEventListener('pagehide', e => { if (!e.persisted) destroy(); }, { signal: abort.signal });
        rebuild();
        return destroy;
      }
      
      function createInstance(root, artwork, reduced) {
        const $ = s => root.querySelector(s);
        const ref = name => $(`[data-id="${name}"]`);
        const surface = $('.rm-surface'), fallback = $('.rm-fallback');
        const status = $('.rm-status'), help = ref('help');
        const buttons = [...root.querySelectorAll('.rm-controls button')];
        const holdButton = $('[data-action="hold"]'), compareButton = $('[data-action="compare"]');
        const range = ref('recovery'), value = ref('value');
        const abort = new AbortController();
        const listen = (el, type, fn, options = {}) => el.addEventListener(type, fn, { ...options, signal: abort.signal });
        let destroyed = false, active = false, paused = false;
        let raf = 0, previous = 0, accumulator = 0;
        let gl = null, gpu = null;
        let programs = [], textures = [], buffers = [], framebuffers = [], targets = [];
        let sourceTexture, fieldProgram, displayProgram;
        let width = 0, height = 0, aspect = 1, fieldW = 1, fieldH = 1, front = 0;
        let resizePending = true, readback = null;
        let held = false, comparing = false, awake = false, checkSteps = 0;
        let recovery = CONFIG.recovery, pointer = null, lastPoint = null;
        const queue = [];
        range.value = String(recovery); value.textContent = recovery.toFixed(2);
      
        function cancelDrag() {
          const id = pointer; pointer = null; lastPoint = null;
          root.dataset.dragging = 'false';
          if (id !== null && surface.hasPointerCapture(id)) surface.releasePointerCapture(id);
        }
        function resetClock() { previous = 0; accumulator = 0; }
        function stop() { cancelAnimationFrame(raf); raf = 0; resetClock(); }
        function schedule() {
          if (!destroyed && active && !raf && !document.hidden && !paused) raf = requestAnimationFrame(frame);
        }
        function onContextLost(event) {
          event.preventDefault();
          staticMode('GPU接続が失われたため、静止版画を表示しています。');
        }
        function releaseGPU() {
          stop(); active = false; cancelDrag(); queue.length = 0; awake = false;
          gpu?.removeEventListener('webglcontextlost', onContextLost);
          if (gl) {
            framebuffers.forEach(f => gl.deleteFramebuffer(f));
            textures.forEach(t => gl.deleteTexture(t));
            buffers.forEach(b => gl.deleteBuffer(b));
            programs.forEach(p => gl.deleteProgram(p));
            if (!gl.isContextLost()) gl.getExtension('WEBGL_lose_context')?.loseContext();
          }
          programs = []; textures = []; buffers = []; framebuffers = []; targets = [];
          readback = null; sourceTexture = null; fieldProgram = null; displayProgram = null;
          gpu?.remove(); gpu = null; gl = null;
        }
        function staticMode(message) {
          releaseGPU();
          root.dataset.live = 'false'; root.dataset.comparing = 'false';
          fallback.hidden = false; surface.tabIndex = -1;
          held = false; comparing = false;
          holdButton.setAttribute('aria-pressed', 'false'); compareButton.setAttribute('aria-pressed', 'false');
          buttons.forEach(b => { b.disabled = true; }); range.disabled = true;
          help.textContent = '静止版画を表示しています。変形操作は停止中です。';
          status.textContent = message;
        }
        function destroy() {
          if (destroyed) return;
          destroyed = true; observer?.disconnect(); abort.abort();
          staticMode('静止版画を表示しています。');
        }
        const observer = typeof ResizeObserver === 'function' ? new ResizeObserver(() => { resizePending = true; schedule(); }) : null;
        observer?.observe(surface);
        listen(document, 'visibilitychange', () => {
          if (document.hidden) { stop(); cancelDrag(); queue.length = 0; }
          else schedule();
        });
        listen(window, 'pagehide', e => {
          if (e.persisted) { paused = true; stop(); cancelDrag(); queue.length = 0; }
        });
        listen(window, 'pageshow', () => { paused = false; resizePending = true; schedule(); });
        listen(window, 'resize', () => { resizePending = true; schedule(); });
        if (reduced || !artwork) {
          staticMode(reduced ? '動作軽減設定により、静止版画を表示しています。' : '静的な図版を表示しています。');
          return destroy;
        }
      
        const vertex = `attribute vec2 position; varying vec2 uv;
          void main(){uv=position*.5+.5;gl_Position=vec4(position,0.,1.);}`;
        const fieldFragment = `
          varying vec2 uv;
          uniform sampler2D field;
          uniform vec2 texel, start, finish, force;
          uniform float dt, recovery, aspect, radius, limit, diffusion, advection;
          vec2 decode(vec4 c){return vec2(c.r-c.g,c.b-c.a)*limit;}
          vec2 sampleField(vec2 p){return decode(texture2D(field,clamp(p,texel*.5,1.-texel*.5)));}
          void main(){
            vec2 d=sampleField(uv);
            if(dt>0.){
              vec2 p=uv-d*advection*dt;
              d=sampleField(p);
              vec2 neighbors=(sampleField(p+vec2(texel.x,0.))+sampleField(p-vec2(texel.x,0.))
                +sampleField(p+vec2(0.,texel.y))+sampleField(p-vec2(0.,texel.y)))*.25;
              d=mix(d,neighbors,1.-exp(-diffusion*dt))*exp(-recovery*dt);
            }
            vec2 metric=vec2(aspect,1.);
            vec2 ab=(finish-start)*metric;
            vec2 ap=(uv-start)*metric;
            float t=clamp(dot(ap,ab)/max(dot(ab,ab),.000001),0.,1.);
            float dist=length(ap-ab*t);
            float falloff=exp(-3.*dist*dist/(radius*radius));
            d+=force*falloff;
            d*=min(1.,limit/max(length(d),.000001));
            vec2 n=d/limit;
            vec4 encoded=vec4(max(n.x,0.),max(-n.x,0.),max(n.y,0.),max(-n.y,0.));
            // 復元時の切り捨ては固定60Hzでのみ行う。描画RAFでは実行しない。
            if(dt>0.) encoded=floor(encoded*255.+.0001)/255.;
            gl_FragColor=encoded;
          }`;
        const displayFragment = `
          varying vec2 uv;
          uniform sampler2D field, image;
          uniform vec2 texel;
          uniform float aspect, limit, comparison;
          vec2 shift(vec2 p){vec4 c=texture2D(field,p);return vec2(c.r-c.g,c.b-c.a)*limit;}
          void main(){
            vec2 d=shift(uv)*(1.-comparison);
            vec2 p=uv-d;
            vec2 cover=vec2(min(aspect/1.4,1.),min(1.4/aspect,1.));
            p=(p-.5)*cover+.5;
            vec3 color=texture2D(image,clamp(p,vec2(.001),vec2(.999))).rgb;
            vec2 dx=shift(uv+vec2(texel.x,0.))-shift(uv-vec2(texel.x,0.));
            vec2 dy=shift(uv+vec2(0.,texel.y))-shift(uv-vec2(0.,texel.y));
            float strain=clamp((dx.x+dy.y)*18.,-.07,.07)*(1.-comparison);
            gl_FragColor=vec4(clamp(color+strain,0.,1.),1.);
          }`;
      
        function compile(type, text) {
          const shader = gl.createShader(type);
          if (!shader) throw Error('Shader allocation');
          gl.shaderSource(shader, text); gl.compileShader(shader);
          if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) {
            const log = gl.getShaderInfoLog(shader); gl.deleteShader(shader);
            throw Error(log || 'Shader compile');
          }
          return shader;
        }
        function program(fragment) {
          const high = gl.getShaderPrecisionFormat(gl.FRAGMENT_SHADER, gl.HIGH_FLOAT)?.precision > 0;
          let v, f, p;
          try {
            v = compile(gl.VERTEX_SHADER, vertex);
            f = compile(gl.FRAGMENT_SHADER, `precision ${high ? 'highp' : 'mediump'} float;\n` + fragment);
            p = gl.createProgram(); if (!p) throw Error('Program allocation');
            programs.push(p); gl.attachShader(p, v); gl.attachShader(p, f); gl.linkProgram(p);
            if (!gl.getProgramParameter(p, gl.LINK_STATUS)) throw Error(gl.getProgramInfoLog(p) || 'Program link');
            return { p, locations: new Map(), position: gl.getAttribLocation(p, 'position') };
          } finally { if (v) gl.deleteShader(v); if (f) gl.deleteShader(f); }
        }
        function location(p, name) {
          if (!p.locations.has(name)) p.locations.set(name, gl.getUniformLocation(p.p, name));
          return p.locations.get(name);
        }
        const f1 = (p, n, a) => gl.uniform1f(location(p, n), a);
        const f2 = (p, n, a, b) => gl.uniform2f(location(p, n), a, b);
        function use(p) {
          gl.useProgram(p.p); gl.bindBuffer(gl.ARRAY_BUFFER, buffers[0]);
          gl.enableVertexAttribArray(p.position); gl.vertexAttribPointer(p.position, 2, gl.FLOAT, false, 0, 0);
        }
        function bind(p, name, texture, unit) {
          gl.activeTexture(gl.TEXTURE0 + unit); gl.bindTexture(gl.TEXTURE_2D, texture);
          gl.uniform1i(location(p, name), unit);
        }
        function texture() {
          const t = gl.createTexture(); if (!t) throw Error('Texture allocation');
          textures.push(t); gl.bindTexture(gl.TEXTURE_2D, t);
          gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
          gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
          gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
          gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
          return t;
        }
        function clearFields() {
          for (const t of targets) {
            gl.bindFramebuffer(gl.FRAMEBUFFER, t.fbo);
            gl.clearColor(0, 0, 0, 0); gl.clear(gl.COLOR_BUFFER_BIT);
          }
          gl.bindFramebuffer(gl.FRAMEBUFFER, null);
          queue.length = 0; awake = false; checkSteps = 0; front = 0; accumulator = 0;
        }
        function resize() {
          resizePending = false;
          const rect = surface.getBoundingClientRect();
          const w = Math.max(1, rect.width), h = Math.max(1, rect.height);
          const cap = Math.min(gl.getParameter(gl.MAX_TEXTURE_SIZE), gl.getParameter(gl.MAX_RENDERBUFFER_SIZE), 2400);
          const dpr = Math.min(devicePixelRatio || 1, CONFIG.dpr, cap / w, cap / h);
          const nw = Math.max(1, Math.round(w * dpr)), nh = Math.max(1, Math.round(h * dpr));
          const nextAspect = w / h;
          if (width === nw && height === nh && Math.abs(aspect - nextAspect) < 0.000001) return;
          width = nw; height = nh; aspect = nextAspect; gpu.width = width; gpu.height = height;
          fieldW = Math.max(16, Math.round(CONFIG.fieldSize * Math.min(aspect, 1)));
          fieldH = Math.max(16, Math.round(CONFIG.fieldSize * Math.min(1 / aspect, 1)));
          readback = new Uint8Array(fieldW * fieldH * 4);
          for (const t of targets) {
            gl.bindTexture(gl.TEXTURE_2D, t.texture);
            gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, fieldW, fieldH, 0, gl.RGBA, gl.UNSIGNED_BYTE, null);
            gl.bindFramebuffer(gl.FRAMEBUFFER, t.fbo);
            gl.framebufferTexture2D(gl.FRAMEBUFFER, gl.COLOR_ATTACHMENT0, gl.TEXTURE_2D, t.texture, 0);
            if (gl.checkFramebufferStatus(gl.FRAMEBUFFER) !== gl.FRAMEBUFFER_COMPLETE) throw Error('Framebuffer incomplete');
          }
          cancelDrag(); clearFields();
          if (active) status.textContent = '表示サイズの変更に合わせて変形を消去しました。';
        }
        function step(dt, input) {
          const p = fieldProgram, target = targets[1 - front];
          gl.bindFramebuffer(gl.FRAMEBUFFER, target.fbo); gl.viewport(0, 0, fieldW, fieldH); use(p);
          bind(p, 'field', targets[front].texture, 0);
          f2(p, 'texel', 1 / fieldW, 1 / fieldH);
          f2(p, 'start', input?.a[0] ?? 0.5, input?.a[1] ?? 0.5);
          f2(p, 'finish', input?.b[0] ?? 0.5, input?.b[1] ?? 0.5);
          f2(p, 'force', input?.force[0] ?? 0, input?.force[1] ?? 0);
          f1(p, 'dt', dt); f1(p, 'recovery', recovery); f1(p, 'aspect', aspect);
          f1(p, 'radius', CONFIG.radius); f1(p, 'limit', CONFIG.maxShift);
          f1(p, 'diffusion', CONFIG.diffusion); f1(p, 'advection', CONFIG.advection);
          gl.drawArrays(gl.TRIANGLES, 0, 3); front = 1 - front;
        }
        function flushInputs(limit = CONFIG.maxPasses) {
          let count = 0;
          while (queue.length && count < limit) {
            step(0, queue.shift()); awake = true; count++;
          }
        }
        function fieldIsZero() {
          gl.bindFramebuffer(gl.FRAMEBUFFER, targets[front].fbo);
          gl.readPixels(0, 0, fieldW, fieldH, gl.RGBA, gl.UNSIGNED_BYTE, readback);
          if (gl.isContextLost() || gl.getError() !== gl.NO_ERROR) throw Error('Field readback failed');
          for (let i = 0; i < readback.length; i++) if (readback[i] !== 0) return false;
          return true;
        }
        function tick() {
          flushInputs();
          if (!held && awake) {
            step(CONFIG.fixedStep);
            checkSteps++;
            if (checkSteps >= CONFIG.restCheckSteps && queue.length === 0) {
              checkSteps = 0;
              if (fieldIsZero()) awake = false;
            }
          }
        }
        function draw() {
          const p = displayProgram;
          gl.bindFramebuffer(gl.FRAMEBUFFER, null); gl.viewport(0, 0, width, height); use(p);
          bind(p, 'field', targets[front].texture, 0); bind(p, 'image', sourceTexture, 1);
          f2(p, 'texel', 1 / fieldW, 1 / fieldH); f1(p, 'aspect', aspect);
          f1(p, 'limit', CONFIG.maxShift); f1(p, 'comparison', comparing ? 1 : 0);
          gl.drawArrays(gl.TRIANGLES, 0, 3);
        }
        function needsTicks() { return !comparing && (queue.length > 0 || (!held && awake)); }
        function fail(error) {
          console.warn('REMANENCE: static fallback', error);
          staticMode('描画を停止し、静止版画に切り替えました。');
        }
        function frame(now) {
          raf = 0;
          if (!active || destroyed) return;
          try {
            if (resizePending) resize();
            const elapsed = previous ? Math.max(0, (now - previous) / 1000) : 0;
            previous = now;
            if (needsTicks()) {
              accumulator += elapsed;
              let ticks = 0;
              while (accumulator + 1e-9 >= CONFIG.fixedStep && ticks < CONFIG.maxTicks && needsTicks()) {
                accumulator = Math.max(0, accumulator - CONFIG.fixedStep);
                tick(); ticks++;
              }
            } else accumulator = 0;
            draw();
            if (needsTicks()) schedule(); else resetClock();
          } catch (error) { fail(error); }
        }
      
        try {
          gpu = document.createElement('canvas'); gpu.className = 'rm-gpu';
          gpu.hidden = true; gpu.setAttribute('aria-hidden', 'true'); surface.append(gpu);
          gl = gpu.getContext('webgl', { alpha: false, antialias: false, depth: false, stencil: false, preserveDrawingBuffer: false });
          if (!gl) throw Error('WebGL unavailable');
          gpu.addEventListener('webglcontextlost', onContextLost);
          fieldProgram = program(fieldFragment); displayProgram = program(displayFragment);
          const buffer = gl.createBuffer(); if (!buffer) throw Error('Buffer allocation');
          buffers.push(buffer); gl.bindBuffer(gl.ARRAY_BUFFER, buffer);
          gl.bufferData(gl.ARRAY_BUFFER, new Float32Array([-1, -1, 3, -1, -1, 3]), gl.STATIC_DRAW);
          sourceTexture = texture(); gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, true);
          gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, artwork);
          gl.pixelStorei(gl.UNPACK_FLIP_Y_WEBGL, false);
          for (let i = 0; i < 2; i++) {
            const tex = texture(), fbo = gl.createFramebuffer();
            if (!fbo) throw Error('Framebuffer allocation');
            framebuffers.push(fbo); targets.push({ texture: tex, fbo });
          }
          gl.disable(gl.DEPTH_TEST); gl.disable(gl.BLEND); gl.disable(gl.DITHER);
          resize(); draw();
          if (gl.getError() !== gl.NO_ERROR || gl.isContextLost()) throw Error('Initial rendering failed');
          active = true; gpu.hidden = false; fallback.hidden = true;
          root.dataset.live = 'true'; root.dataset.comparing = 'false'; surface.tabIndex = 0;
          holdButton.setAttribute('aria-pressed', 'false'); compareButton.setAttribute('aria-pressed', 'false');
          buttons.forEach(b => { b.disabled = false; }); range.disabled = false;
          help.textContent = '押して引くと変形します。タッチでは横へ。図版上の矢印キーでも操作できます。Escapeで消去。';
          status.textContent = '入力待機中。離すと、ゆっくり原画へ戻ります。';
        } catch (error) {
          console.warn('REMANENCE: initialization fallback', error);
          staticMode('WebGLを開始できないため、静止版画を表示しています。');
          return destroy;
        }
      
        function announce() {
          status.textContent = comparing ? '原画を表示中。変位場は一時停止しています。'
            : held ? '保持中。追加で引くか、保持を解除して回復できます。'
            : '回復モード。離すと、ゆっくり原画へ戻ります。';
        }
        function enqueue(a, b) {
          if (!active || comparing) return;
          let dx = (b[0] - a[0]) * CONFIG.gain, dy = (b[1] - a[1]) * CONFIG.gain;
          const length = Math.hypot(dx, dy); if (length < 0.00001) return;
          const scale = Math.min(1, CONFIG.maxShift * 0.65 / length); dx *= scale; dy *= scale;
          if (queue.length >= CONFIG.queueLimit) queue.shift();
          queue.push({ a, b, force: [dx, dy] }); schedule();
        }
        function point(e) {
          const r = surface.getBoundingClientRect();
          return [Math.max(0, Math.min(1, (e.clientX - r.left) / Math.max(1, r.width))),
            Math.max(0, Math.min(1, 1 - (e.clientY - r.top) / Math.max(1, r.height)))];
        }
        listen(surface, 'pointerdown', e => {
          if (!active || comparing || pointer !== null || !e.isPrimary || e.button !== 0) return;
          pointer = e.pointerId; lastPoint = point(e); surface.setPointerCapture(pointer);
          root.dataset.dragging = 'true'; surface.focus({ preventScroll: true });
        });
        listen(surface, 'pointermove', e => {
          if (!active || e.pointerId !== pointer || !lastPoint) return;
          const next = point(e); enqueue(lastPoint, next); lastPoint = next;
        });
        listen(surface, 'pointerup', e => {
          if (e.pointerId !== pointer) return;
          if (lastPoint) enqueue(lastPoint, point(e)); cancelDrag();
        });
        listen(surface, 'pointercancel', e => { if (e.pointerId === pointer) cancelDrag(); });
        listen(surface, 'lostpointercapture', e => { if (e.pointerId === pointer) cancelDrag(); });
        listen(window, 'blur', cancelDrag);
        function nudge(dx, dy) {
          if (!active || comparing) return;
          enqueue([0.5 - dx * 0.5, 0.5 - dy * 0.5], [0.5 + dx * 0.5, 0.5 + dy * 0.5]);
        }
        function reset() {
          if (!active) return;
          try {
            cancelDrag(); clearFields(); resetClock(); schedule();
            status.textContent = comparing ? '原画を表示中。保存していた変形を消去しました。' : '変形を消去しました。';
          } catch (error) { fail(error); }
        }
        listen(surface, 'keydown', e => {
          if (!active || e.target !== surface) return;
          const directions = { ArrowLeft: [-0.12, 0], ArrowRight: [0.12, 0], ArrowUp: [0, 0.12], ArrowDown: [0, -0.12] };
          if (directions[e.key] && !comparing) { e.preventDefault(); nudge(...directions[e.key]); }
          else if (e.key === 'Escape') { e.preventDefault(); reset(); }
        });
        listen(holdButton, 'click', () => {
          if (!active) return;
          try {
            if (!comparing) flushInputs(CONFIG.queueLimit);
            held = !held; holdButton.setAttribute('aria-pressed', String(held));
            resetClock(); announce(); schedule();
          } catch (error) { fail(error); }
        });
        listen(compareButton, 'click', () => {
          if (!active) return;
          try {
            if (!comparing) flushInputs(CONFIG.queueLimit);
            comparing = !comparing; cancelDrag(); resetClock();
            compareButton.setAttribute('aria-pressed', String(comparing));
            root.dataset.comparing = String(comparing);
            for (const name of ['left', 'right']) $(`[data-action="${name}"]`).disabled = comparing;
            announce(); schedule();
          } catch (error) { fail(error); }
        });
        listen($('[data-action="left"]'), 'click', () => nudge(-0.12, 0));
        listen($('[data-action="right"]'), 'click', () => nudge(0.12, 0));
        listen($('[data-action="reset"]'), 'click', reset);
        listen(range, 'input', () => {
          recovery = Number(range.value); value.textContent = recovery.toFixed(2); schedule();
        });
        return destroy;
      }
      
      // 自動配置用。SPAで手動mountする場合も、その戻り値をアンマウント時に呼ぶ。
      const initialCleanups = [...document.querySelectorAll('.daily-stage')].map(root => mount(root));
      export function cleanup() { initialCleanups.splice(0).forEach(dispose => dispose()); }
      
---

# Day 062 — GLSLで作る、引いた形を残して比べるドラッグ・ディストーション

> **Reference study:** [Nod Marketing — WebGL fluid distortion](https://www.cssdesignawards.com/sites/nod-marketing/49785/) / CSS Design Awards  
> **主軸:** GLSL / **品質レビュー:** 87/100

提供されたCSS Design Awardsの掲載情報から、局所的な流体変形と回復の原理を参照。押下ドラッグや具体的な時間設計は参考元で確認済みではなく、本作独自の適応です。生成版画、保持・原画比較UI、紙色の構成を新規設計し、ブランド・画像・寺院的な構図は使用していません。

# Day 062 / 365 — REMANENCE

公開日：2026-12-03  
主軸技術：GLSL / Drag Distortion

## 参考にした表現

参考は **Nod Marketing — WebGL fluid distortion**。CSS Design Awardsの掲載情報として提供された、流体的な変形を研究の起点にしています。

抽出した原理は、入力方向に沿う変位、接触周辺だけへの影響、入力後の段階的な回復です。一方、掲載情報からは押下ドラッグというトリガーや、変形強度・回復時間の具体値までは確認できません。本作のドラッグ、保持、原画比較は独自の設計であり、参考作品の挙動やソースコードの再現ではありません。

ブランド、文章、画像、寺院的な構図は使用していません。また、受賞歴や審査スコアを、性能・アクセシビリティの保証として扱っていません。

## 完成形

**REMANENCE／かたちの余韻。** は、生成版画を引き、残った形を観察する素材実験室です。

深緑の細い輪郭線が局所的に伸び、離すと原画へ戻ります。「変形を保持」は回復を止めたまま追加加工できる状態。「原画と比較」は変位場を停止し、原画だけを表示する状態です。比較から戻すと、比較前の形が残っています。

図版はCanvas 2Dで生成します。WebGL表示と静的フォールバックは同じ画像を使用し、JavaScript無効時にはHTMLの簡略SVGを表示します。図版の詳細な代替説明は、GPU表示時にも隠れないDOMに置いています。

前版の紙色・深緑・細い罫線・大きなタイトルは維持し、補助文字を主に12px、操作・説明を14pxへ調整しました。

## 実装設計

HTMLとCSSを配置し、JavaScriptは `type="module"` で読み込んでください。外部ライブラリや画像の取得はありません。

### 操作と状態

押下中の移動区間を線分として記録し、その周辺へ方向を持った変位を注入します。ポインターキャプチャーを利用し、`pointercancel`、キャプチャー喪失、ウィンドウのフォーカス喪失でもドラッグを解除します。

タッチ操作には `touch-action: pan-y pinch-zoom` を使用します。横方向の操作を中心にし、縦スクロールとピンチズームはブラウザーへ残します。ボタンと図版上の矢印キーでも変形でき、Escapeで消去できます。

比較を開始するときは、処理待ちの入力を反映してから変位場を停止します。章・本文の自動切り替えやHistory APIは使用しません。

### 安定したcleanup契約

公開する `mount(root)` は、GPUインスタンスではなく**所有コントローラー**を作成します。動作軽減設定が変わった場合、コントローラーが内部インスタンスだけを交換します。

SPA側に返すcleanupは交換されません。そのcleanupを呼ぶと、現在稼働している内部インスタンス、設定監視、ページイベントを破棄します。同じルートへ明示的に再mountした場合は、旧コントローラーを破棄します。旧cleanupが、別途mountされた新しい所有者を誤って破棄することもありません。

### 複数配置

mount時にコンポーネント内のIDを一意化し、`aria-labelledby`、`aria-describedby`、`for`をまとめて設定します。JavaScriptの参照もルート内に限定します。HTMLには固定IDを置かないため、複数のHTMLを配置した直後にもIDが重複しません。

## シェーダー/レンダリング

### 符号を分けたRGBA8変位場

低解像度テクスチャを2枚用意し、読み取り元と書き込み先を交換します。変位は `R−G` と `B−A` で表現します。全チャンネルが0なら正確な無変位になり、浮動小数点レンダーターゲットは不要です。

更新は、弱い移流、近傍との混合、指数減衰、線分への局所注入で構成します。非圧縮性流体の圧力解法ではなく、演出向けの軽量な変位場です。

表示パスでは変位場でUVを曲げ、cover座標へ変換して生成版画をサンプリングします。局所的な伸縮には小さな明暗差を加えます。色はグラフィックの表示値として処理しており、物理ベースのリニア照明ではありません。

### 描画頻度と復元更新を分離

前版の問題は、毎RAFの切り捨て量子化でした。指数減衰が秒単位でも、その後の `floor()` が描画回数だけ実行されると、120Hzでは30Hzより多く量子化誤差が積み重なります。

今回は復元を **1/60秒の固定ステップ**で実行します。RAFの経過時間を蓄積し、必要な固定ステップだけ進めます。1回のRAFで実行するステップ数には上限がありますが、通常の処理遅延による未処理時間は持ち越します。描画はその後に1回だけ行います。

入力注入は減衰なしのパス、復元は固定時間のパスに分けました。RGBA8保存時のディザリングも無効化しています。

これにより、**同じ固定ステップ入力列に対する量子化の回数を、画面のリフレッシュレートから分離**します。ただし、ポインターイベントの取得頻度、キュー上限、GPUの精度差まで含めた完全な端末間一致を保証するものではありません。非表示タブやBFCache待機中の時間は進めません。

### 実際のゼロを確認して停止

停止判定に固定TTLは使いません。復元15ステップごとに、処理待ち入力がない場合だけ、現在の低解像度変位場を `readPixels()` で確認します。

全テクセルのRGBA値がすべて0の場合にだけ回復完了とします。これは「見えないほど小さい」閾値ではなく、符号分離方式のゼロを直接確認する保守的な判定です。読み取りエラーは静的表示への退避対象です。無入力のままゼロへ到達すると、最大約0.25秒のシミュレーション時間内に検出してRAFを止めます。

読み戻しにはGPUとCPUの同期コストがあります。通常は最大でシミュレーション時間あたり毎秒4回、長辺256px以下の場に限定します。高負荷案件では、GPU上でゼロ判定を縮約して少量を読む方式への置き換えを検討してください。

## 実務での使いどころ

- 紙、繊維、樹脂などの素材紹介で、触れ方と見え方を結びつけるHero
- 印刷加工やアートディレクションを検討する比較プレート
- ユーザーがキービジュアルを一時的に加工できるキャンペーン

主要な文章と操作はDOMに残しています。生成版画を権利処理済み画像へ置き換える場合も、表示と静的フォールバックで同じ構図・説明を維持してください。実素材の物性を説明する用途には、実測に基づく別のモデルが必要です。

## 調整パラメータ

| パラメータ | 初期値 | 用途 |
|---|---:|---|
| `dpr` | 1.6 | 描画密度の上限 |
| `fieldSize` | 256 | 変位場の長辺解像度 |
| `fixedStep` | 1/60秒 | 復元と入力処理の時間刻み |
| `maxTicks` | 6 | 1回のRAFで処理する固定ステップ上限 |
| `restCheckSteps` | 15 | ゼロ判定の間隔 |
| `radius` | 0.105 | 表示面の高さに対する影響半径 |
| `gain` | 0.72 | 移動量から変位への倍率 |
| `maxShift` | 0.085 | UV変位の上限 |
| `recovery` | 1.65 | 復元係数 |
| `diffusion` | 3.2 | 近傍混合の強さ |
| `advection` | 0.16 | 軌跡の流れ方 |
| `maxPasses` | 4 | 1固定ステップの入力処理上限 |

`fixedStep` は量子化回数にも関わるため、単なる品質設定ではありません。変更すると回復の見え方も変わります。端末向けの品質調整は、先にDPRと表示面積を検討してください。

リサイズで描画座標系が変わった場合は、変位を消去して原画へ戻します。

## パフォーマンスとアクセシビリティ

描画は操作、リサイズ、回復中に限定します。保持中、比較中、実際にゼロを確認した後は停止します。非表示タブでは時計を停止し、復帰後に待機時間分のシミュレーションをまとめて実行しません。

`prefers-reduced-motion` ではWebGLを起動しません。設定変更時も同じ公開cleanupから破棄できる所有関係を維持します。WebGL作成失敗、シェーダー失敗、フレームバッファー不備、読み戻しエラー、コンテキスト喪失では静的表示へ退避し、操作UIを無効化します。

cleanupはRAF、イベント、ResizeObserver、GPUリソースを解放します。GPUキャンバスを取り除き、生成版画は静的フォールバックとして残します。`hidden` のCSS規則を明示し、フォールバックの誤表示を防ぎます。

**ブラウザー・実機・性能検証は未実施です。** 組み込み時は次を確認してください。

1. 動作軽減設定を複数回変更した後、最初に受け取ったcleanupで現行インスタンスまで停止すること。
2. 同一文書に2個以上配置し、ID、ラベル、読み上げ説明がそれぞれ対応すること。
3. 同じ固定ステップ入力を与え、30／60／120Hz相当の描画スケジュールで復元結果を比較すること。
4. iOS Safari・Android Chromeで横ドラッグ、縦スクロール、ピンチズームを確認すること。
5. GPU表示中にも図版の詳細説明を支援技術から参照できること。
6. 200%文字拡大、細線のエイリアシング、RGBA8の段階感、readPixelsの同期負荷を確認すること。
7. コンテキスト喪失、BFCache復帰、連続mount／cleanupで表示と操作状態が整合すること。

参考サイト自体の操作特性や時間設計も、別途実機で確認する研究項目です。
