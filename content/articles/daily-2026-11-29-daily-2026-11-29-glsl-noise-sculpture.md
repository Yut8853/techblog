---
title: "GLSLで作る、ノイズを輪郭へ変える生成彫刻Hero"
description: "ノイズの起伏・粒度・流速を操作し、赤土色の生成彫刻を形づくるGLSL製Hero。変位後の法線再構成、正投影に整合する反射、段階的なメッシュ品質、SVGとの排他的表示まで設計します。"
category: "GLSLマテリアルコントローラー"
categorySlug: "glsl-material-controller"
categoryDescription: "GLSLによる形状・質感の変化を、実際のパラメータ操作に結びつけるインタラクティブな素材探索UI。"
tags:
  - "GLSL"
  - "Noise Displacement"
  - "Three.js"
  - "生成彫刻"
  - "マテリアルUI"
  - "アクセシビリティ"
  - "Daily Lab"
date: "2026年11月29日"
publishedAt: "2026-11-29"
readTime: "10分"
viewer: playground
thumbnail: runtime
layout: tutorial
dailyLab: true
day: 58
focus: "GLSL"
concept: "ノイズを表面模様ではなく輪郭を編集する道具として扱う、素材研究室のインタラクティブHero。起伏・粒度・流速を通じて、生成彫刻の形と時間を直接設計する。"
referenceTitle: "Blob Mixer — Noise generator / 14islands"
referenceUrl: "https://www.awwwards.com/inspiration/blob-mixer-noise-generator"
referencePlatform: "Awwwards — curated Elements showcase"
qualityScore: 88
files:
  - name: index.html
    language: html
    content: |
      <section class="daily-stage" aria-labelledby="nf-title">
        <header class="nf-top"><strong>FIELD MATTER / FORM RESEARCH</strong><span>STUDY 058 — 2026.11.29</span></header>
        <div class="nf-layout">
          <div class="nf-intro">
            <p class="nf-kicker">PROCEDURAL SCULPTURE / SERIES 01</p>
            <h1 id="nf-title"><span>Noise</span> <span>as <em>form.</em></span></h1>
            <p class="nf-description">不規則さに、輪郭を与える。<br>起伏と粒度を変えながら、まだ名前のない形を探すための、小さな素材研究室。</p>
            <div class="nf-index">01 / TERRACOTTA FIELD</div>
          </div>
          <figure class="nf-figure" aria-label="ノイズ変位による赤土色の生成彫刻">
            <div class="nf-view">
              <span class="nf-coordinate top">OBJECT / 058<br>NOISE → VOLUME</span>
              <svg class="nf-fallback" viewBox="0 0 600 560" aria-hidden="true">
                <defs><linearGradient id="nf58-clay" x1="0" y1="0" x2="1" y2=".8"><stop stop-color="#f7ba87"/><stop offset=".42" stop-color="#b65c3b"/><stop offset=".78" stop-color="#633a2d"/><stop offset="1" stop-color="#adc0a5"/></linearGradient></defs>
                <path d="M300 89C352 60 392 110 400 151C458 155 483 211 456 253C494 308 448 337 426 354C429 420 362 447 323 420C274 465 222 425 217 393C151 397 130 343 150 299C112 248 147 194 193 186C192 129 239 95 271 111Z" fill="url(#nf58-clay)"/>
                <g fill="none" stroke="#f4d4aa" stroke-opacity=".23"><path d="M186 211C259 152 355 238 423 194"/><path d="M167 257C264 200 342 285 450 249"/><path d="M166 304C273 263 343 331 433 302"/><path d="M192 354C284 322 352 377 410 354"/></g>
              </svg>
              <span class="nf-coordinate bottom">GENERATIVE MATTER<br>FIELD / 01</span>
            </div>
            <figcaption><span>PLATE 01 — A STUDY IN DISPLACEMENT</span><span>NO IMAGE ASSETS</span></figcaption>
          </figure>
        </div>
        <div class="nf-console">
          <div class="nf-console-heading">SHAPE THE FIELD<span>スライダー、または矢印キーで形を調整</span></div>
          <fieldset class="nf-controls" disabled>
            <legend class="nf-sr">造形パラメータ</legend>
            <div class="nf-control"><label for="nf-amp">起伏 <output for="nf-amp" data-output="amp">0.38</output></label><small>01 / AMPLITUDE</small><input id="nf-amp" data-param="amp" type="range" min="0.08" max="0.62" step="0.01" value="0.38"></div>
            <div class="nf-control"><label for="nf-freq">粒度 <output for="nf-freq" data-output="freq">1.60</output></label><small>02 / FREQUENCY</small><input id="nf-freq" data-param="freq" type="range" min="0.65" max="3.80" step="0.01" value="1.60"></div>
            <div class="nf-control"><label for="nf-speed">流速 <output for="nf-speed" data-output="speed">0.18</output></label><small>03 / EVOLUTION</small><input id="nf-speed" data-param="speed" type="range" min="0" max="0.70" step="0.01" value="0.18"></div>
          </fieldset>
        </div>
        <footer class="nf-footer">
          <p class="nf-status" role="status" aria-live="polite">静止参考図を表示中。3D表示を準備しています。</p>
          <div class="nf-actions"><button type="button" data-action="pause" disabled>動きを停止</button><button type="button" data-action="reset" disabled>初期値に戻す</button></div>
        </footer>
      </section>
  - name: styles.css
    language: css
    content: |
      .daily-stage{--paper:#e8ebe2;--ink:#25342f;--muted:#59665f;--line:#b8c2b6;--accent:#a43e25;box-sizing:border-box;background:var(--paper);color:var(--ink);padding:26px clamp(20px,4vw,64px) 22px;font-family:Arial,'Noto Sans JP',sans-serif;overflow:hidden}.daily-stage *{box-sizing:border-box}.daily-stage [hidden]{display:none!important}.daily-stage button,.daily-stage input{font:inherit}.nf-top{display:flex;justify-content:space-between;gap:20px;flex-wrap:wrap;padding-bottom:20px;border-bottom:1px solid var(--line);font:11px/1.5 monospace;letter-spacing:.12em}.nf-top strong{font-weight:600}.nf-layout{display:grid;grid-template-columns:minmax(250px,.8fr) minmax(0,1.4fr);align-items:center;gap:16px;padding:25px 0 12px}.nf-intro{position:relative;z-index:2;padding:30px 0}.nf-kicker{font:11px/1.6 monospace;letter-spacing:.12em;color:var(--muted)}.nf-intro h1{font-size:clamp(66px,8.8vw,142px);line-height:.87;font-weight:500;letter-spacing:-.075em;margin:30px 0}.nf-intro h1 span{display:block}.nf-intro h1 em{font-family:Georgia,serif;font-weight:400;letter-spacing:-.085em}.nf-description{max-width:28em;font-size:13px;line-height:1.95;margin:30px 0}.nf-index{display:flex;align-items:center;gap:12px;font:11px monospace;color:var(--muted)}.nf-index:before{content:'';display:block;width:28px;height:1px;background:var(--accent)}.nf-figure{margin:0;min-width:0}.nf-view{position:relative;height:clamp(410px,43vw,620px);isolation:isolate;background-image:radial-gradient(#adb8a744 .8px,transparent .8px);background-size:19px 19px;border:1px solid #c2cabc80}.nf-view:before{content:'';position:absolute;z-index:0;left:20%;right:20%;bottom:12%;height:6%;border-radius:50%;background:#3e4f343b;filter:blur(18px)}.nf-view:after{content:'';position:absolute;z-index:0;left:12%;right:12%;bottom:9%;height:15%;border:1px solid #8e9e8566;border-radius:50%;transform:rotate(-8deg)}.nf-canvas,.nf-fallback{position:absolute;inset:0;width:100%;height:100%;display:block;z-index:1}.nf-coordinate{position:absolute;z-index:2;font:10px/1.5 monospace;letter-spacing:.08em;color:var(--muted);pointer-events:none}.nf-coordinate.top{top:18px;left:18px}.nf-coordinate.bottom{right:18px;bottom:18px;text-align:right}.nf-figure figcaption{display:flex;justify-content:space-between;gap:12px;font:10px/1.6 monospace;letter-spacing:.06em;color:var(--muted);padding:12px 0}.nf-console{border-top:1px solid var(--line);border-bottom:1px solid var(--line);padding:24px 0;display:grid;grid-template-columns:.8fr 2.2fr;gap:28px}.nf-console-heading{font:12px/1.6 monospace;letter-spacing:.08em}.nf-console-heading span{display:block;font:11px/1.7 Arial,sans-serif;letter-spacing:0;color:var(--muted);margin-top:8px}.nf-controls{border:0;padding:0;margin:0;min-width:0;display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:24px}.nf-control label{display:flex;align-items:baseline;justify-content:space-between;gap:8px;font-size:12px}.nf-control output{font:17px/1 monospace;color:var(--accent)}.nf-control small{display:block;font:10px/1.6 monospace;letter-spacing:.08em;color:var(--muted);margin:8px 0 2px}.nf-control input{display:block;width:100%;height:34px;margin:0;accent-color:var(--accent);cursor:pointer}.nf-controls:disabled{opacity:.5}.nf-control input:disabled{cursor:not-allowed}.nf-footer{display:flex;justify-content:space-between;align-items:center;gap:20px;padding-top:18px}.nf-status{font:11px/1.8 Arial,sans-serif;color:var(--muted);margin:0;max-width:45em}.nf-actions{display:flex;gap:8px;flex-shrink:0;flex-wrap:wrap}.nf-actions button{border:1px solid var(--line);border-radius:0;min-height:44px;background:transparent;color:var(--ink);padding:10px 16px;font-size:11px;cursor:pointer;transition:background .2s,color .2s}.nf-actions button:first-child{background:var(--ink);color:var(--paper);border-color:var(--ink)}.nf-actions button:hover:not(:disabled){background:#d5dcd0;color:var(--ink)}.nf-actions button:disabled{opacity:.45;cursor:not-allowed}.daily-stage :focus-visible{outline:2px solid var(--accent);outline-offset:5px}.nf-sr{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap;border:0}@media(min-width:1500px){.daily-stage{padding-inline:max(64px,calc((100vw - 1420px)/2))}}@media(max-width:760px){.nf-layout{grid-template-columns:1fr;padding-top:6px;gap:0}.nf-intro{padding:20px 0 12px}.nf-intro h1{font-size:clamp(68px,16vw,112px);margin:20px 0}.nf-intro h1 span{display:inline}.nf-description{max-width:38em;margin:20px 0}.nf-index{margin-bottom:12px}.nf-view{height:390px}.nf-console{grid-template-columns:1fr;gap:20px}.nf-console-heading span{display:inline;margin-left:10px}.nf-controls{gap:16px}.nf-footer{align-items:flex-start;flex-direction:column}.nf-actions{width:100%}.nf-actions button{flex:1}}@media(max-width:480px){.nf-view{height:350px}.nf-controls{grid-template-columns:1fr;gap:14px}.nf-control{display:grid;grid-template-columns:1fr 1.15fr;column-gap:20px;align-items:center}.nf-control label{grid-column:1;grid-row:1}.nf-control small{grid-column:1;grid-row:2;margin:4px 0 0}.nf-control input{grid-column:2;grid-row:1/3}.nf-top{font-size:10px;gap:8px}.nf-figure figcaption{font-size:9px}.nf-console-heading span{display:block;margin:6px 0 0}}@media(prefers-reduced-motion:reduce){.daily-stage *{transition:none!important}}
  - name: experiment.js
    language: javascript
    content: |
      const stage = document.querySelector('.daily-stage');
      if (stage) {
        stage.destroyNoiseStudy?.();
        const CONFIG = {
          defaults: { amp: 0.38, freq: 1.60, speed: 0.18 },
          response: 9,
          dpr: { low: 1.35, high: 1.75 },
          segments: { low: [96, 64], high: [176, 120] },
          framing: 2.15
        };
        const view = stage.querySelector('.nf-view');
        const fallback = stage.querySelector('.nf-fallback');
        const controls = stage.querySelector('.nf-controls');
        const status = stage.querySelector('.nf-status');
        const pause = stage.querySelector('[data-action="pause"]');
        const reset = stage.querySelector('[data-action="reset"]');
        const inputs = [...stage.querySelectorAll('[data-param]')];
        const motion = matchMedia('(prefers-reduced-motion: reduce)');
        const coarse = matchMedia('(pointer: coarse)');
        const target = { ...CONFIG.defaults };
        const current = { ...target };
        const removers = [];
        let THREE, renderer, scene, camera, geometry, material, mesh;
        let dead = false, failed = false, live = false, shaderFailed = false;
        let raf = 0, last = 0, clock = 0, tier = '', resizePending = true;
        let visible = true, suspended = false, userPaused = false;
        let ro, io;
      
        // SVGではHTMLElement.hiddenの属性反映に依存せず、属性を直接操作する。
        // 初期表示・GPU成功・失敗・破棄の全経路でこの関数を使用する。
        function setFallbackVisible(visible) {
          fallback.toggleAttribute('hidden', !visible);
        }
        function listen(el, event, handler, options) {
          el.addEventListener(event, handler, options);
          removers.push(() => el.removeEventListener(event, handler, options));
        }
        function syncInputs() {
          inputs.forEach(input => {
            const key = input.dataset.param;
            input.value = String(target[key]);
            input.setAttribute('aria-valuetext', target[key].toFixed(2));
            stage.querySelector(`[data-output="${key}"]`).value = target[key].toFixed(2);
          });
        }
        function syncUI() {
          controls.disabled = !live;
          reset.disabled = !live;
          pause.disabled = !live || motion.matches;
          inputs.find(input => input.dataset.param === 'speed').disabled = motion.matches;
          pause.textContent = motion.matches ? '自動モーションなし' : userPaused ? '動きを再開' : '動きを停止';
          if (live) status.textContent = motion.matches
            ? '動きを減らす設定：自動変形なし。起伏と粒度は操作できます。'
            : userPaused ? '時間を停止中。起伏と粒度は引き続き調整できます。' : 'LIVE SCULPTURE — 起伏は輪郭を、粒度は膨らみの大きさを変えます。';
        }
        function stop() {
          cancelAnimationFrame(raf);
          raf = 0;
          last = 0;
        }
        function eligible() {
          return live && !dead && !failed && visible && !suspended && !document.hidden;
        }
        function request() {
          if (!raf && eligible()) raf = requestAnimationFrame(frame);
        }
        function releaseGPU() {
          geometry?.dispose();
          material?.dispose();
          if (mesh) scene?.remove(mesh);
          if (renderer) {
            const old = renderer;
            renderer = null;
            old.domElement.remove();
            old.dispose();
            old.forceContextLoss();
          }
          geometry = material = mesh = scene = camera = null;
        }
        function fail(message) {
          if (dead || failed) return;
          failed = true;
          live = false;
          stop();
          releaseGPU();
          setFallbackVisible(true);
          syncUI();
          status.textContent = message;
        }
        function destroy() {
          if (dead) return;
          dead = true;
          live = false;
          stop();
          ro?.disconnect();
          io?.disconnect();
          removers.splice(0).forEach(remove => remove());
          releaseGPU();
          setFallbackVisible(true);
          syncUI();
          status.textContent = '静止参考図を表示中。3D操作は停止しています。';
          if (stage.destroyNoiseStudy === destroy) delete stage.destroyNoiseStudy;
        }
        stage.destroyNoiseStudy = destroy;
        syncInputs();
        syncUI();
        setFallbackVisible(true);
        status.textContent = '静止参考図を表示中。3D表示を準備しています。';
      
        inputs.forEach(input => listen(input, 'input', () => {
          target[input.dataset.param] = Number(input.value);
          syncInputs();
          request();
        }));
        listen(pause, 'click', () => {
          userPaused = !userPaused;
          syncUI();
          request();
        });
        listen(reset, 'click', () => {
          // パラメータだけを戻し、時刻と一時停止状態は保持する。
          Object.assign(target, CONFIG.defaults);
          syncInputs();
          request();
        });
        listen(motion, 'change', () => { syncUI(); request(); });
        listen(coarse, 'change', () => { resizePending = true; request(); });
        listen(document, 'visibilitychange', () => {
          if (document.hidden) stop(); else request();
        });
        listen(window, 'pagehide', event => {
          if (event.persisted) { suspended = true; stop(); } else destroy();
        });
        listen(window, 'pageshow', () => {
          suspended = false;
          resizePending = true;
          request();
        });
        listen(window, 'resize', () => { resizePending = true; request(); });
        if ('ResizeObserver' in window) {
          ro = new ResizeObserver(() => { resizePending = true; request(); });
          ro.observe(view);
        }
        if ('IntersectionObserver' in window) {
          io = new IntersectionObserver(entries => {
            visible = entries[0].isIntersecting;
            if (visible) request(); else stop();
          });
          io.observe(view);
        }
      
        const vertexShader = `
          uniform float uTime;
          uniform float uAmp;
          uniform float uFreq;
          varying vec3 vView;
          varying vec3 vShape;
          varying float vField;
          float hash31(vec3 p) {
            p = fract(p * 0.1031);
            p += dot(p, p.yzx + 33.33);
            return fract((p.x + p.y) * p.z);
          }
          float noise3(vec3 p) {
            vec3 i = floor(p), f = fract(p);
            f = f*f*f*(f*(f*6.0-15.0)+10.0);
            return mix(
              mix(mix(hash31(i), hash31(i+vec3(1,0,0)), f.x),
                  mix(hash31(i+vec3(0,1,0)), hash31(i+vec3(1,1,0)), f.x), f.y),
              mix(mix(hash31(i+vec3(0,0,1)), hash31(i+vec3(1,0,1)), f.x),
                  mix(hash31(i+vec3(0,1,1)), hash31(i+vec3(1,1,1)), f.x), f.y), f.z) * 2.0 - 1.0;
          }
          void main() {
            vec3 n = normalize(position);
            vec3 drift = vec3(uTime * 0.19, -uTime * 0.14, uTime * 0.11);
            vec3 domain = n * uFreq + vec3(3.2, 7.1, 1.4) + drift;
            float field = 0.78 * noise3(domain) + 0.22 * noise3(domain * 2.07 + 5.2);
            float radius = 1.0 + uAmp * (0.18 + field * 0.95) + 0.075 * n.y;
            vec3 p = n * radius;
            p *= vec3(1.08, 1.18, 0.94);
            p.x += 0.08 * p.y * p.y;
            vShape = p;
            vField = field;
            vec4 mv = modelViewMatrix * vec4(p, 1.0);
            vView = mv.xyz;
            gl_Position = projectionMatrix * mv;
          }
        `;
        const fragmentShader = `
          uniform vec3 uClay;
          uniform vec3 uRim;
          varying vec3 vView;
          varying vec3 vShape;
          varying float vField;
          void main() {
            vec3 N = normalize(cross(dFdx(vView), dFdy(vView)));
            if (!gl_FrontFacing) N = -N;
            // OrthographicCamera: surface-to-viewer direction is constant in view space.
            vec3 V = vec3(0.0, 0.0, 1.0);
            vec3 L = normalize(vec3(-0.65, 0.85, 1.4));
            vec3 R = normalize(vec3(0.85, 0.25, -0.4));
            float diffuse = max(dot(N, L), 0.0);
            float edge = pow(1.0 - max(dot(N, V), 0.0), 3.0);
            float broad = pow(max(dot(N, normalize(L + V)), 0.0), 18.0);
            float glint = pow(max(dot(N, normalize(vec3(-1.4, 1.8, 2.7) + V)), 0.0), 95.0);
            float contour = 0.5 + 0.5 * sin(vShape.y * 34.0 + vField * 7.0);
            vec3 clay = uClay * mix(0.92, 1.06, contour);
            clay *= mix(0.87, 1.14, clamp(vField * 0.5 + 0.5, 0.0, 1.0));
            vec3 color = clay * (0.23 + diffuse * 1.05);
            color += vec3(1.0, 0.72, 0.46) * broad * 0.38;
            color += vec3(1.0, 0.9, 0.72) * glint * 0.45;
            color += uRim * (max(dot(N, R), 0.0) * 0.18 + edge * 0.32);
            gl_FragColor = vec4(color, 1.0);
            #include <tonemapping_fragment>
            #include <colorspace_fragment>
          }
        `;
      
        function resize() {
          resizePending = false;
          const rect = view.getBoundingClientRect();
          const width = Math.max(1, rect.width);
          const height = Math.max(1, rect.height);
          const low = width < 520 || coarse.matches || (navigator.hardwareConcurrency || 8) <= 4;
          const nextTier = low ? 'low' : 'high';
          if (nextTier !== tier) {
            tier = nextTier;
            const old = geometry;
            const [w, h] = CONFIG.segments[tier];
            geometry = new THREE.SphereGeometry(1, w, h);
            mesh.geometry = geometry;
            old?.dispose();
          }
          renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, CONFIG.dpr[tier]));
          renderer.setSize(width, height, false);
          const aspect = width / height;
          const half = CONFIG.framing / Math.min(1, aspect);
          camera.left = -half * aspect;
          camera.right = half * aspect;
          camera.top = half;
          camera.bottom = -half;
          camera.updateProjectionMatrix();
        }
        function frame(now) {
          raf = 0;
          if (!eligible()) return;
          const dt = last ? Math.min((now - last) / 1000, 0.05) : 1 / 60;
          last = now;
          try {
            if (resizePending) resize();
            let settling = false;
            const k = motion.matches ? 1 : 1 - Math.exp(-CONFIG.response * dt);
            for (const key of Object.keys(current)) {
              current[key] += (target[key] - current[key]) * k;
              if (Math.abs(target[key] - current[key]) < 0.0001) current[key] = target[key];
              else settling = true;
            }
            const evolving = !motion.matches && !userPaused && current.speed > 0;
            if (evolving) clock += dt * current.speed;
            material.uniforms.uTime.value = clock;
            material.uniforms.uAmp.value = current.amp;
            material.uniforms.uFreq.value = current.freq;
            renderer.render(scene, camera);
            if (shaderFailed) throw new Error('Shader compilation failed');
            if (evolving || settling) request(); else last = 0;
          } catch (error) {
            console.warn('Noise study rendering unavailable:', error);
            fail('3D表示を停止しました。静止参考図を表示しています。');
          }
        }
      
        async function init() {
          try {
            THREE = await import('three');
            if (dead) return;
            renderer = new THREE.WebGLRenderer({ alpha: true, antialias: true, powerPreference: 'low-power' });
            renderer.setClearColor(0x000000, 0);
            renderer.outputColorSpace = THREE.SRGBColorSpace;
            renderer.toneMapping = THREE.ACESFilmicToneMapping;
            renderer.toneMappingExposure = 1.15;
            renderer.debug.checkShaderErrors = true;
            renderer.debug.onShaderError = () => { shaderFailed = true; };
            const canvas = renderer.domElement;
            canvas.className = 'nf-canvas';
            canvas.setAttribute('aria-hidden', 'true');
            canvas.style.visibility = 'hidden';
            view.append(canvas);
            listen(canvas, 'webglcontextlost', event => {
              event.preventDefault();
              fail('3Dの描画接続が失われました。静止参考図を表示しています。');
            });
            scene = new THREE.Scene();
            camera = new THREE.OrthographicCamera(-3, 3, 3, -3, 0.1, 20);
            camera.position.set(0, 0.05, 6);
            camera.lookAt(0, 0.05, 0);
            material = new THREE.ShaderMaterial({
              vertexShader, fragmentShader,
              uniforms: {
                uTime: { value: 0 },
                uAmp: { value: current.amp },
                uFreq: { value: current.freq },
                uClay: { value: new THREE.Color('#b9613e') },
                uRim: { value: new THREE.Color('#b7cfb5') }
              }
            });
            geometry = new THREE.SphereGeometry(1, 8, 6);
            mesh = new THREE.Mesh(geometry, material);
            mesh.rotation.set(0.14, -0.35, -0.16);
            mesh.frustumCulled = false;
            scene.add(mesh);
            resize();
            renderer.compile(scene, camera);
            renderer.render(scene, camera);
            if (shaderFailed || renderer.getContext().isContextLost()) throw new Error('GPU startup failed');
            live = true;
            // 同じタスク内でSVGを非表示にしてからCanvasを表示する。
            setFallbackVisible(false);
            canvas.style.visibility = 'visible';
            syncUI();
            request();
          } catch (error) {
            if (dead) return;
            console.warn('Noise study initialization unavailable:', error);
            fail('この環境では3Dを表示できません。静止参考図を表示しています。');
          }
        }
        init();
      }
---

# Day 058 — GLSLで作る、ノイズを輪郭へ変える生成彫刻Hero

> **Reference study:** [Blob Mixer — Noise generator / 14islands](https://www.awwwards.com/inspiration/blob-mixer-noise-generator) / Awwwards — curated Elements showcase  
> **主軸:** GLSL / **品質レビュー:** 88/100

ノイズのスケールと変位量を、表面模様ではなくシルエットの編集へつなげる原理を参考にした。独自の赤土色マテリアル、非対称形状、エディトリアルな組版と標準range操作へ再構成。数値の即応・形状の追従・時間停止中の編集は本作の設計であり、シェーダーも元コードの確認結果ではなく実装仮説に基づく。

# Noise as form — ノイズを、輪郭の設計道具にする

2026年11月29日公開 · Day 058 / 365 · GLSL / Noise Displacement

## 参考にした表現

参考は、14islandsによる **Blob Mixer — Noise generator**。Awwwardsの[Elements紹介](https://www.awwwards.com/inspiration/blob-mixer-noise-generator)で提示されている、ノイズを操作して立体の形を探索する体験です。

研究の中心は、**ノイズの周波数と変位量を、輪郭の違いとして理解できる操作設計**です。確認されたThree.js / React Three Fiberという技術スタックと、今回の実装仮説は区別します。本作のvalue noise、法線変位、照明は、参考サイトのソースコードを確認したものではなく、独自の再構成です。

今回の操作フィードバックは「数値は即応し、形状は短く追従する」「時間を止めても形を編集できる」という二つの方針で設計しました。これらは本作側の設計判断であり、参考元の減衰係数や停止仕様を再現したという意味ではありません。参考元の操作遷移について実測したとは主張しません。

ブランド、作品、プリセット、画面構成は使用していません。VR、共有、ダウンロード機能も今回の実装範囲には含めません。

## 完成形

架空の素材研究室を想定した「FIELD MATTER」。白緑の紙面に、焼き物と金属の中間のような生成彫刻を置きます。左側のエディトリアルな見出しと、右側の大きな造形、その下に続く操作帯で構成しています。

- **起伏**：面に模様を足すのではなく、シルエットそのものを変える。
- **粒度**：大きな膨らみから、細かな起伏へ変化させる。
- **流速**：形が移り変わる時間の速度を調整する。
- **動きを停止**：好きな瞬間を保持し、その状態で形状を調整する。

操作には標準のrange入力を使用します。ポインター、タッチ、キーボードで同じパラメータを操作でき、キャンバスのドラッグを必須にしていません。初期値に戻す操作は三つのパラメータを戻し、観察している時刻と一時停止状態は保持します。

## 実装設計

HTML、CSSを配置し、JavaScriptをES moduleとして読み込みます。依存は `three` のみです。Three.js r170を基準とした設計で、利用環境のパッケージ解決またはimport mapで `three` を解決してください。外部画像やモデルは不要です。

入力値は目標値として保持し、通常時は指数減衰でuniformへ反映します。表示値は目標値を即座に示し、形状だけが追従します。読み上げを毎フレーム更新せず、rangeの表示値と `aria-valuetext` は入力時に更新します。本文や章の切り替え、History APIはありません。

SVGとGPU表示の切り替えは `setFallbackVisible(visible)` に集約しています。この関数で `fallback.toggleAttribute('hidden', !visible)` を呼び、SVGにも確実に属性を付け外しします。SVGに対する `.hidden` プロパティ代入には依存しません。CSSの `.daily-stage [hidden] { display: none !important; }` と組み合わせ、初期表示・初回描画成功・失敗・破棄の全経路で同じ表示規則を使います。

`stage.destroyNoiseStudy()` が明示的な破棄口です。SPAのアンマウント時に呼び出してください。同じ要素へ再実行した場合も、以前のインスタンスを破棄します。非同期importの完了前に破棄された場合は、GPU初期化へ進みません。

## シェーダー/レンダリング

頂点シェーダーでは、球面上の座標に二つの周波数の3D value noiseを評価します。ノイズの参照空間を時間とともに移動し、球面法線方向へ頂点を押し出します。

`p′ = normal × (1 + amplitude × field)`

実装では小さな上下非対称と楕円体変換も加え、均質な球から少し離れた形にしています。変位の主因はあくまでノイズです。

フラグメントシェーダーは、**変位後のview-space座標の微分**から幾何法線を再構成します。元の球面法線を照明へ流用しないため、膨らみとハイライトが対応します。これは変位面を有限差分で再評価する方式ではなく、三角形面の法線を求める方式です。曲面の滑らかさはメッシュ密度に依存します。

カメラは正投影です。反射計算の視線方向もview-spaceの一定方向 `vec3(0.0, 0.0, 1.0)` とし、面の位置によって視線が広がる透視投影用の近似は使いません。照明はアートディレクション用の独自モデルですが、投影と視線方向は整合させています。

幅の広いキーライト、細い反射、青緑のリムを合成し、形を読ませます。薄い等高線状の色差は補助的なディテールであり、輪郭変化の代替ではありません。最後にトーンマッピングと出力色空間変換を行います。

## 実務での使いどころ

- 素材開発や工芸ブランドのHeroで、研究姿勢を操作として伝える。
- キャンペーンのキービジュアルで、静止状態をアートディレクションする。
- 生成作品の展示で、振幅と周波数の違いを比較する。

製品の正確な形状を示す用途より、素材の性格や生成過程を語る用途に適しています。案件ではパラメータの範囲を狭め、ブランドの造形言語から外れない範囲へ調整してください。

## 調整パラメータ

| 項目 | 実装箇所 | 意図 |
| --- | --- | --- |
| 起伏・粒度・流速の範囲 | HTMLのrange属性 | 操作可能な造形領域 |
| 初期状態 | `CONFIG.defaults` | 最初に見せる輪郭 |
| 追従速度 | `CONFIG.response` | 入力の手応え |
| DPR上限 | `CONFIG.dpr` | 輪郭品質とGPU負荷 |
| 分割数 | `CONFIG.segments` | 変位面と法線の精度 |
| 画角の余白 | `CONFIG.framing` | 最大変位時の収まり |
| マテリアル色 | `uClay`、`uRim` | 素材の印象 |
| ノイズ配合 | 頂点シェーダーの `field` | 大きな起伏と細部の比率 |

幅が狭い場合、coarse pointer環境、論理プロセッサ数が少ない環境では低密度メッシュを選択します。幅の変化で品質段階が変わる場合は、古いgeometryを破棄して交換します。これは事前条件による段階選択であり、実測フレーム時間による自動最適化ではありません。

## パフォーマンスとアクセシビリティ

DPRを制限し、画面外・非表示タブ・BFCache退避中は描画ループを止めます。停止中は、操作値が収束するまでだけ描画します。`prefers-reduced-motion` では時間進行と補間を止め、入力変更時の静的な再描画に切り替えます。流速操作は無効にし、起伏と粒度の編集は残します。

初期表示には独自SVGを置き、初回GPU描画と起動時のエラー判定を通過してから、SVGへhidden属性を付けてCanvasを表示します。非対応、シェーダーエラー、context lossではCanvasを撤去し、同じ共通関数からSVGのhidden属性を外して、3D専用操作を無効にします。SVGは現在の3D形状を再現する画像ではないため、画面にも「静止参考図」と明示します。context loss後の自動再生成は行わず、再マウントを復帰手段としています。

破棄時にはrequestAnimationFrame、DOMイベント、メディアクエリー監視、ResizeObserver、IntersectionObserver、geometry、material、rendererを解放します。

**ブラウザ、実機、性能検証は未実施です。** 組み込み時は以下を確認してください。

1. Three.js r170を解決できる構成で起動し、シェーダーコンパイルと出力色を確認する。
2. 起動成功後にSVGのhidden属性が存在し、computed styleのdisplayがnoneになることを確認する。Canvasの透明部分にSVGが露出していないことも確認する。
3. WebGL無効化、context loss、明示的破棄でCanvasがなくなり、SVGのhidden属性が外れることを確認する。import完了前の破棄と再マウントも試す。
4. iOS Safari、Android Chrome、デスクトップ各ブラウザで、最大起伏・最大粒度の輪郭、面分割、余白、各品質段階の負荷を確認する。
5. 320px幅、文字200%拡大、キーボードのみの操作で、ラベルとボタンが欠けないことを確認する。タッチでの追従速度と、起伏・粒度の違いが伝わるかも評価する。
6. OSの動きを減らす設定を起動前後で変更し、自動変形の停止と手動操作、支援技術での状態通知を確認する。
7. タブ移動、画面外へのスクロール、ブラウザの戻る操作によるBFCache復帰時に、時間が飛ばず、描画ループが重複しないことを確認する。
