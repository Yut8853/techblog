---
title: "WebGPUで作る、三つのランドマークを巡る空間ナビゲーション"
description: "三つの建築的ランドマークを巡るWebGPU空間ナビゲーション。HTMLの現在地更新とGPU描画を分離し、軽量構成では各章に固有の静的図を配置。標準スクロールと章リンクを保ちながら、空間の進行を情報への導線に変えます。"
category: "WebGPU没入型ナビゲーション"
categorySlug: "webgpu-immersive-navigation"
categoryDescription: "ネイティブスクロールと章リンクをWebGPU空間のチェックポイントへ接続し、ランドマークによる方向感覚、HTMLの現在地管理、章ごとの軽量図版を両立する没入型ナビゲーション。"
tags:
  - "WebGPU"
  - "WGSL"
  - "没入型ナビゲーション"
  - "スクロール連動"
  - "プロシージャル"
  - "アクセシビリティ"
  - "Daily Lab"
date: "2026年12月1日"
publishedAt: "2026-12-01"
readTime: "10分"
viewer: playground
thumbnail: runtime
layout: tutorial
dailyLab: true
day: 60
focus: "WebGPU"
concept: "縦長の門、密な円形アイリス、横長の開口を三章の到着点にした空間インデックス。スクロールをWebGPUの視点移動へ変えつつ、HTMLの現在地管理は描画の可視性から独立させる。軽量構成では各章の通常フロー内に固有の静的空間図を配置する。"
referenceTitle: "Arthur Engel — Portfolio"
referenceUrl: "https://www.cssdesignawards.com/sites/arthur-engel/50316/"
referencePlatform: "CSS Design Awards"
qualityScore: 86
files:
  - name: index.html
    language: html
    content: |
      <main class="daily-stage" aria-label="INTERVAL 空間インデックス">
        <a class="skip" href="#interval-threshold">本文へ移動</a>
        <header class="masthead">
          <a class="wordmark" href="#interval-threshold">INTERVAL</a>
          <div class="edition">SPATIAL EDITIONS / 060<br>DEC 01, 2026 — INDEPENDENT STUDY</div>
        </header>
        <div class="journey">
          <div class="viewport">
            <canvas hidden aria-hidden="true"></canvas>
            <div class="fallback" aria-hidden="true">
              <svg viewBox="0 0 1440 900" preserveAspectRatio="xMidYMid slice" xmlns="http://www.w3.org/2000/svg">
                <rect width="1440" height="900" fill="#091820"/>
                <g fill="none" stroke="#304651"><path d="M0 900 950 450 1440 900M350 900 950 450 1200 900M700 900 950 450 1000 900M0 760H1440M0 840H1440M380 660H1440"/></g>
                <path d="M920 900 940 720 950 450" fill="none" stroke="#f2b47b" stroke-width="2"/>
                <g data-view="0" fill="none" stroke="#ccd0c2">
                  <path d="M640 850V95H1220V850" stroke-width="35" opacity=".55"/>
                  <path d="M720 770V190H1150V770" stroke-width="23" opacity=".65"/>
                  <path d="M785 700V270H1090V700" stroke-width="16" opacity=".75"/>
                  <path d="M835 638V330H1045V638" stroke-width="10"/>
                  <path d="M875 580V380H1015V580" stroke-width="6"/>
                  <path d="M898 545V408H996V545" stroke-width="4"/>
                  <circle cx="945" cy="465" r="30" stroke-width="2" stroke="#f2b47b"/>
                </g>
                <g data-view="1" hidden fill="none" stroke="#ccd0c2">
                  <circle cx="950" cy="450" r="350" stroke-width="30" stroke-dasharray="165 18" opacity=".45"/>
                  <circle cx="950" cy="450" r="285" stroke-width="20" stroke-dasharray="135 14" opacity=".55"/>
                  <circle cx="950" cy="450" r="225" stroke-width="16" stroke-dasharray="107 11" opacity=".65"/>
                  <circle cx="950" cy="450" r="175" stroke-width="12" stroke-dasharray="83 9" opacity=".75"/>
                  <circle cx="950" cy="450" r="140" stroke-width="9" stroke-dasharray="66 7"/>
                  <circle cx="950" cy="450" r="115" stroke-width="7" stroke-dasharray="55 6"/>
                  <circle cx="950" cy="450" r="95" stroke-width="6" stroke-dasharray="45 5"/>
                  <circle cx="950" cy="450" r="79" stroke-width="5" stroke-dasharray="37 4"/>
                  <circle cx="950" cy="450" r="66" stroke-width="4" stroke-dasharray="31 3"/>
                  <circle cx="950" cy="450" r="55" stroke-width="3" stroke-dasharray="26 3"/>
                  <ellipse cx="950" cy="450" rx="38" ry="14" stroke="#f2b47b" stroke-width="2"/>
                </g>
                <g data-view="2" hidden fill="none" stroke="#ccd0c2">
                  <ellipse cx="950" cy="450" rx="440" ry="185" stroke-width="28" opacity=".55"/>
                  <ellipse cx="950" cy="450" rx="310" ry="130" stroke-width="18" opacity=".7"/>
                  <ellipse cx="950" cy="450" rx="205" ry="86" stroke-width="10" opacity=".85"/>
                  <ellipse cx="950" cy="450" rx="125" ry="52" stroke-width="6"/>
                  <path d="M905 450H995" stroke="#f2b47b" stroke-width="2"/>
                </g>
              </svg>
            </div>
            <div class="shade" aria-hidden="true"></div>
          </div>
          <div class="hud">
            <div class="hud-top">
              <nav class="route-nav" aria-label="空間の章">
                <span class="route-label">THREE DISTANCES<br>ONE CONTINUOUS PATH</span>
                <ol>
                  <li><a href="#interval-threshold" aria-current="location"><span>01</span>入口</a></li>
                  <li><a href="#interval-resonance"><span>02</span>反響</a></li>
                  <li><a href="#interval-horizon"><span>03</span>余白</a></li>
                </ol>
              </nav>
            </div>
            <div class="hud-bottom">
              <div class="telemetry">
                <span class="mode">静的ビュー · リンクで移動</span>
                <div class="track" aria-hidden="true"><i class="is-current"></i><i></i><i></i></div>
                <span class="coordinate" aria-hidden="true">DEPTH 00.00 / 20.00</span>
              </div>
            </div>
          </div>
          <div class="chapters">
            <section class="chapter" id="interval-threshold" tabindex="-1" aria-labelledby="interval-title-1">
              <figure class="chapter-map" aria-hidden="true">
                <svg viewBox="230 0 1440 900" xmlns="http://www.w3.org/2000/svg">
                  <g fill="none" stroke="#304651"><path d="M230 900 950 450 1670 900M550 900 950 450 1350 900M800 900 950 450 1100 900M230 760H1670M230 840H1670M440 660H1460"/></g>
                  <path d="M920 900 940 720 950 450" fill="none" stroke="#f2b47b" stroke-width="2"/>
                  <g fill="none" stroke="#ccd0c2">
                    <path d="M640 850V95H1220V850" stroke-width="35" opacity=".55"/>
                    <path d="M720 770V190H1150V770" stroke-width="23" opacity=".65"/>
                    <path d="M785 700V270H1090V700" stroke-width="16" opacity=".75"/>
                    <path d="M835 638V330H1045V638" stroke-width="10"/>
                    <path d="M875 580V380H1015V580" stroke-width="6"/>
                    <path d="M898 545V408H996V545" stroke-width="4"/>
                    <circle cx="945" cy="465" r="30" stroke="#f2b47b" stroke-width="2"/>
                  </g>
                </svg>
                <figcaption>01 / VERTICAL GATE — 06 FRAMES</figcaption>
              </figure>
              <div class="copy">
                <p class="eyebrow">01 / THRESHOLD</p>
                <h1 id="interval-title-1">空間を読む、<br>三つの距離。</h1>
                <p class="intro">境界を一つ越えるたびに、見え方が変わる。縦長の門をくぐり、反響を抜け、その先の余白へ。場所と感覚の関係をたどる空間編集。</p>
                <div class="chapter-meta"><strong>入口</strong><span>06 FRAMES / VERTICAL GATE</span></div>
                <a class="chapter-link" href="#interval-resonance">反響へ進む <span aria-hidden="true">↗</span></a>
              </div>
            </section>
            <section class="chapter" id="interval-resonance" tabindex="-1" aria-labelledby="interval-title-2">
              <figure class="chapter-map" aria-hidden="true">
                <svg viewBox="230 0 1440 900" xmlns="http://www.w3.org/2000/svg">
                  <g fill="none" stroke="#304651"><path d="M230 900 950 450 1670 900M550 900 950 450 1350 900M800 900 950 450 1100 900M230 760H1670M230 840H1670M440 660H1460"/></g>
                  <path d="M920 900 940 720 950 450" fill="none" stroke="#f2b47b" stroke-width="2"/>
                  <g fill="none" stroke="#ccd0c2">
                    <circle cx="950" cy="450" r="350" stroke-width="30" stroke-dasharray="165 18" opacity=".45"/>
                    <circle cx="950" cy="450" r="285" stroke-width="20" stroke-dasharray="135 14" opacity=".55"/>
                    <circle cx="950" cy="450" r="225" stroke-width="16" stroke-dasharray="107 11" opacity=".65"/>
                    <circle cx="950" cy="450" r="175" stroke-width="12" stroke-dasharray="83 9" opacity=".75"/>
                    <circle cx="950" cy="450" r="140" stroke-width="9" stroke-dasharray="66 7"/>
                    <circle cx="950" cy="450" r="115" stroke-width="7" stroke-dasharray="55 6"/>
                    <circle cx="950" cy="450" r="95" stroke-width="6" stroke-dasharray="45 5"/>
                    <circle cx="950" cy="450" r="79" stroke-width="5" stroke-dasharray="37 4"/>
                    <circle cx="950" cy="450" r="66" stroke-width="4" stroke-dasharray="31 3"/>
                    <circle cx="950" cy="450" r="55" stroke-width="3" stroke-dasharray="26 3"/>
                    <ellipse cx="950" cy="450" rx="38" ry="14" stroke="#f2b47b" stroke-width="2"/>
                  </g>
                </svg>
                <figcaption>02 / RADIAL IRIS — 10 FRAMES</figcaption>
              </figure>
              <div class="copy">
                <p class="eyebrow">02 / RESONANCE</p>
                <h2 id="interval-title-2">繰り返しが、<br>リズムになる。</h2>
                <p class="intro">輪郭が丸くなり、間隔が詰まる。近くは速く、遠くはゆっくりと。密に重なる十の環が、進んできた距離を浮かび上がらせる。</p>
                <div class="chapter-meta"><strong>反響</strong><span>10 FRAMES / RADIAL IRIS</span></div>
                <a class="chapter-link" href="#interval-horizon">余白を見つける <span aria-hidden="true">↗</span></a>
              </div>
            </section>
            <section class="chapter" id="interval-horizon" tabindex="-1" aria-labelledby="interval-title-3">
              <figure class="chapter-map" aria-hidden="true">
                <svg viewBox="230 0 1440 900" xmlns="http://www.w3.org/2000/svg">
                  <g fill="none" stroke="#304651"><path d="M230 900 950 450 1670 900M550 900 950 450 1350 900M800 900 950 450 1100 900M230 760H1670M230 840H1670M440 660H1460"/></g>
                  <path d="M920 900 940 720 950 450" fill="none" stroke="#f2b47b" stroke-width="2"/>
                  <g fill="none" stroke="#ccd0c2">
                    <ellipse cx="950" cy="450" rx="440" ry="185" stroke-width="28" opacity=".55"/>
                    <ellipse cx="950" cy="450" rx="310" ry="130" stroke-width="18" opacity=".7"/>
                    <ellipse cx="950" cy="450" rx="205" ry="86" stroke-width="10" opacity=".85"/>
                    <ellipse cx="950" cy="450" rx="125" ry="52" stroke-width="6"/>
                    <path d="M905 450H995" stroke="#f2b47b" stroke-width="2"/>
                  </g>
                </svg>
                <figcaption>03 / OPEN HORIZON — 04 FRAMES</figcaption>
              </figure>
              <div class="copy">
                <p class="eyebrow">03 / HORIZON</p>
                <h2 id="interval-title-3">その先を、<br>想像する。</h2>
                <p class="intro">輪郭が左右へ開き、反復がほどけていく。すべてを埋めず、行き先を残す。四つの開口の向こうに、次の動きを受け止める場所がある。</p>
                <div class="chapter-meta"><strong>余白</strong><span>04 FRAMES / OPEN HORIZON</span></div>
                <a class="chapter-link" href="#interval-threshold">入口に戻る <span aria-hidden="true">↗</span></a>
              </div>
            </section>
          </div>
        </div>
        <footer class="endnote"><p>INTERVAL — An independent spatial study.</p><p>060 / 365 · GENERATED GEOMETRY · NO EXTERNAL ASSETS</p></footer>
      </main>
  - name: styles.css
    language: css
    content: |
      .daily-stage{--ink:#edeee6;--muted:#acbdc1;--accent:#f2b47b;--hud-top:100px;--hud-bottom:72px;background:#091820;color:var(--ink);font-family:system-ui,-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;isolation:isolate;overflow:clip}.daily-stage *{box-sizing:border-box}.daily-stage [hidden]{display:none!important}.daily-stage a{color:inherit}.daily-stage a:focus-visible{outline:2px solid var(--accent);outline-offset:4px}.daily-stage .masthead{padding:26px 5vw;display:flex;justify-content:space-between;align-items:center;gap:24px;border-bottom:1px solid #ffffff25}.daily-stage .wordmark{font-size:19px;font-weight:600;letter-spacing:.25em;text-decoration:none}.daily-stage .edition{font:10px/1.8 ui-monospace,monospace;letter-spacing:.1em;text-align:right;color:var(--muted)}.daily-stage .journey{display:grid;position:relative;isolation:isolate}.daily-stage .viewport,.daily-stage .hud,.daily-stage .chapters{grid-area:1/1;min-width:0}.daily-stage .viewport,.daily-stage .hud{position:sticky;top:0;align-self:start;height:100vh;height:100dvh}.daily-stage .viewport{z-index:0;overflow:hidden;background:#091820}.daily-stage canvas,.daily-stage .fallback,.daily-stage .shade{position:absolute;inset:0;width:100%;height:100%}.daily-stage canvas{display:block}.daily-stage .fallback svg{width:100%;height:100%;display:block}.daily-stage .shade{background:linear-gradient(90deg,#091820f7 0%,#091820db 27%,#09182035 57%,transparent 78%);pointer-events:none}.daily-stage .hud{z-index:5;pointer-events:none;display:flex;flex-direction:column;justify-content:space-between}.daily-stage .hud-top,.daily-stage .hud-bottom{position:relative;flex:none;background:#091820;pointer-events:auto}.daily-stage .hud-top{padding:18px 5vw}.daily-stage .hud-top:after{content:'';position:absolute;left:0;right:0;top:100%;height:28px;background:linear-gradient(#091820,transparent);pointer-events:none}.daily-stage .hud-bottom{padding:18px 5vw}.daily-stage .hud-bottom:before{content:'';position:absolute;left:0;right:0;bottom:100%;height:28px;background:linear-gradient(transparent,#091820);pointer-events:none}.daily-stage .route-nav{display:flex;align-items:center;justify-content:space-between;gap:20px}.daily-stage .route-label{font:10px/1.6 ui-monospace,monospace;letter-spacing:.14em;color:var(--muted)}.daily-stage .route-nav ol{list-style:none;display:flex;gap:8px;padding:0;margin:0}.daily-stage .route-nav a{display:flex;align-items:center;gap:12px;padding:10px 16px;min-height:44px;text-decoration:none;border:1px solid #ffffff35;font-size:12px;transition:color .2s,border-color .2s,background .2s}.daily-stage .route-nav a span{font:10px ui-monospace,monospace;color:var(--muted)}.daily-stage .route-nav a[aria-current]{color:var(--accent);border-color:#f2b47b90;background:#253032}.daily-stage .route-nav a:hover{border-color:var(--accent)}.daily-stage .telemetry{display:grid;grid-template-columns:minmax(0,1fr) minmax(90px,260px) auto;gap:24px;align-items:center;font:10px/1.6 ui-monospace,monospace;color:var(--muted);letter-spacing:.06em}.daily-stage .track{height:2px;background:#ffffff25;position:relative}.daily-stage .track:before{content:'';position:absolute;inset:0;background:var(--accent);transform:scaleX(var(--progress,0));transform-origin:left}.daily-stage .track i{position:absolute;top:-3px;width:8px;height:8px;border:1px solid #82979d;border-radius:50%;background:#091820;transform:translateX(-50%);transition:background .2s,border-color .2s}.daily-stage .track i:nth-child(1){left:0}.daily-stage .track i:nth-child(2){left:50%}.daily-stage .track i:nth-child(3){left:100%}.daily-stage .track i.is-current{background:var(--accent);border-color:var(--accent)}.daily-stage .chapters{z-index:2;position:relative;pointer-events:none}.daily-stage .chapter{min-height:100vh;min-height:100dvh;padding:calc(var(--hud-top) + 48px) 6vw calc(var(--hud-bottom) + 48px);display:flex;align-items:center;scroll-margin-top:0}.daily-stage .chapter-map{display:none}.daily-stage .copy{width:min(440px,44%);pointer-events:auto}.daily-stage .eyebrow{margin:0 0 28px;display:flex;align-items:center;gap:16px;font:10px/1.6 ui-monospace,monospace;letter-spacing:.17em;color:var(--accent)}.daily-stage .eyebrow:before{content:'';width:30px;height:1px;background:currentColor}.daily-stage h1,.daily-stage h2{font-weight:450;font-size:clamp(36px,4.8vw,74px);line-height:1.2;letter-spacing:-.055em;margin:0 0 28px}.daily-stage .intro{font-size:14px;line-height:2.1;letter-spacing:.025em;color:#c0ccce;margin:0 0 28px;max-width:32em}.daily-stage .chapter-meta{display:flex;flex-wrap:wrap;gap:12px 18px;padding-top:18px;border-top:1px solid #ffffff30;font:10px/1.7 ui-monospace,monospace;letter-spacing:.08em;color:var(--muted)}.daily-stage .chapter-meta strong{font-weight:400;color:var(--ink)}.daily-stage .chapter-link{display:inline-flex;gap:32px;align-items:center;min-height:44px;margin-top:20px;font-size:12px;text-decoration:none;border-bottom:1px solid #f2b47b80}.daily-stage .endnote{display:flex;justify-content:space-between;gap:24px;padding:34px 5vw;border-top:1px solid #ffffff25;color:var(--muted);font:10px/1.8 ui-monospace,monospace}.daily-stage .endnote p{margin:0}.daily-stage .skip{position:absolute;left:16px;top:12px;z-index:20;background:var(--ink);color:#091820;padding:12px;transform:translateY(-180%)}.daily-stage .skip:focus{transform:none}@media(max-width:760px),(max-height:260px),(prefers-reduced-motion:reduce){.daily-stage .journey{display:flex;flex-direction:column}.daily-stage .hud{position:relative;order:0;height:auto;gap:14px}.daily-stage .viewport{display:none}.daily-stage .chapters{order:1}.daily-stage .hud-top:after,.daily-stage .hud-bottom:before{display:none}.daily-stage .hud-top{padding:22px 6vw 0}.daily-stage .hud-bottom{padding:0 6vw 20px;border-bottom:1px solid #ffffff25}.daily-stage .route-nav{display:block}.daily-stage .route-label{display:block;margin-bottom:16px}.daily-stage .route-nav ol{display:grid;grid-template-columns:repeat(3,minmax(0,1fr))}.daily-stage .route-nav a{justify-content:center;padding:10px 5px;gap:8px}.daily-stage .telemetry{grid-template-columns:1fr auto;gap:12px}.daily-stage .track{grid-row:2;grid-column:1/-1;margin:4px}.daily-stage .chapter{display:block;min-height:0;padding:36px 7vw 54px;border-top:1px solid #ffffff25;scroll-margin-top:16px}.daily-stage .chapter-map{display:block;position:relative;aspect-ratio:16/10;max-width:760px;margin:0 0 36px;border:1px solid #ffffff25;background:#0c1d26;overflow:hidden}.daily-stage .chapter-map svg{display:block;width:100%;height:100%}.daily-stage .chapter-map figcaption{position:absolute;left:14px;bottom:12px;font:9px/1.5 ui-monospace,monospace;letter-spacing:.12em;color:var(--muted);padding:4px 6px;background:#091820e6}.daily-stage .copy{width:100%;max-width:650px}.daily-stage h1,.daily-stage h2{font-size:clamp(36px,8vw,64px)}.daily-stage .masthead{flex-wrap:wrap;gap:12px}.daily-stage .edition{text-align:left;font-size:9px}.daily-stage .wordmark{font-size:16px}.daily-stage .endnote{flex-direction:column}}@media(prefers-reduced-motion:reduce){.daily-stage *{transition:none!important;scroll-behavior:auto!important}}
  - name: experiment.js
    language: javascript
    content: |
      const CONFIG = Object.freeze({ damping:7.5, hysteresisPx:28, readInset:48, dprCap:1.5, maxPixels:1200000, maxDimension:2048, travel:10 });
      
      const shader = /* wgsl */ `
      struct Uniforms { v: vec4<f32>, }
      @group(0) @binding(0) var<uniform> u: Uniforms;
      @vertex fn vs(@builtin(vertex_index) i:u32) -> @builtin(position) vec4<f32> {
        let p = array<vec2<f32>,3>(vec2<f32>(-1.0,-1.0),vec2<f32>(3.0,-1.0),vec2<f32>(-1.0,3.0));
        return vec4<f32>(p[i],0.0,1.0);
      }
      fn hash(p:vec2<f32>) -> f32 { return fract(sin(dot(p,vec2<f32>(127.1,311.7)))*43758.5453); }
      @fragment fn fs(@builtin(position) pixel:vec4<f32>) -> @location(0) vec4<f32> {
        let size = u.v.xy;
        let progress = u.v.z;
        let travel = u.v.w;
        let uv = vec2<f32>(pixel.x/size.x,1.0-pixel.y/size.y)*2.0-1.0;
        // Integer checkpoints share a precise sightline.
        let ro = vec3<f32>(0.12*sin(progress*3.14159265),0.0,progress*travel);
        let rd = normalize(vec3<f32>((uv.x-0.34)*size.x/size.y,uv.y,1.65));
        let dark = vec3<f32>(0.035,0.09,0.12);
        let amber = vec3<f32>(0.95,0.65,0.37);
        var color = dark + vec3<f32>(0.02,0.04,0.045)*exp(-length(vec2<f32>(uv.x-0.34,uv.y))*2.0);
        color += amber*exp(-length(vec2<f32>((uv.x-0.34)*size.x/size.y,uv.y))*45.0)*0.5;
        if (rd.y < -0.001) {
          let t = (-2.22-ro.y)/rd.y;
          let world = ro+rd*t;
          let aa = max(0.002,t/size.y*1.8);
          let path = 1.0-smoothstep(0.012,0.012+aa,abs(world.x));
          let grid = 1.0-smoothstep(0.006,0.006+aa,abs(fract(world.z*0.5)-0.5)*2.0);
          let fog = exp(-t*0.055);
          color = mix(dark,vec3<f32>(0.065,0.13,0.16),fog);
          color += amber*path*fog*0.8+vec3<f32>(0.08,0.12,0.14)*grid*fog*0.35;
        }
        // Six gates, ten iris frames, four horizon apertures: back to front.
        for (var k=0u; k<20u; k=k+1u) {
          let index = 19u-k;
          var station = 0u;
          var j = index;
          var spacing = 0.90;
          var axes = vec2<f32>(1.48,2.02);
          if (index >= 16u) {
            station=2u; j=index-16u; spacing=1.10; axes=vec2<f32>(2.65,1.04);
          } else if (index >= 6u) {
            station=1u; j=index-6u; spacing=0.48; axes=vec2<f32>(1.78,1.78);
          }
          let z = 4.0+f32(station)*travel+f32(j)*spacing;
          let t = (z-ro.z)/rd.z;
          if (t <= 0.08) { continue; }
          let q = (ro+rd*t).xy/axes;
          var metric = max(abs(q.x),abs(q.y));
          if (station != 0u) { metric=length(q); }
          let aa = max(0.001,t/size.y*1.7/min(axes.x,axes.y));
          let thickness = select(0.07,0.14,j==0u);
          let inner = 1.0-thickness;
          // Empty pixels skip angle, grain and bevel calculations.
          if (metric < inner-aa || metric > 1.0+aa) { continue; }
          var coverage = smoothstep(inner-aa,inner+aa,metric)*(1.0-smoothstep(1.0-aa,1.0+aa,metric));
          if (station == 1u) {
            let angle = atan2(q.y,q.x)+f32(j)*0.045;
            let slots = smoothstep(0.955,0.995,sin(angle*10.0));
            coverage *= 1.0-slots;
            if (coverage < 0.001) { continue; }
          }
          let radial = clamp((metric-inner)/thickness,0.0,1.0);
          let direction = q/max(length(q),0.001);
          let lighting = 0.62+0.22*dot(direction,normalize(vec2<f32>(-0.5,0.85)));
          let bevel = 0.66+0.34*sin(radial*3.14159265);
          let grain = hash(floor(q*axes*95.0)+vec2<f32>(f32(index)));
          let groove = 1.0-smoothstep(0.018,0.06,abs(radial-0.74));
          var material = vec3<f32>(0.8,0.82,0.75)*lighting*bevel*(0.94+grain*0.06)*(1.0-groove*0.24);
          let rim = 1.0-smoothstep(aa,aa*2.5,abs(metric-inner));
          material += amber*rim*select(0.12,0.45,j==0u);
          material = mix(dark,material,exp(-t*0.038));
          color = mix(color,material,coverage);
        }
        let vignette = 1.0-0.15*clamp(dot(uv,uv)*0.35,0.0,1.0);
        return vec4<f32>(clamp(color*vignette,vec3<f32>(0.0),vec3<f32>(1.0)),1.0);
      }`;
      
      export function mountInterval(root) {
        root.intervalCleanup?.();
        const canvas = root.querySelector('canvas');
        const fallback = root.querySelector('.fallback');
        const viewport = root.querySelector('.viewport');
        const hud = root.querySelector('.hud');
        const topBand = root.querySelector('.hud-top');
        const bottomBand = root.querySelector('.hud-bottom');
        const sections = [...root.querySelectorAll('.chapter')];
        const links = [...root.querySelectorAll('.route-nav a')];
        // Only the desktop fallback is switched. Chapter figures are permanent HTML.
        const views = [...fallback.querySelectorAll('[data-view]')];
        const dots = [...root.querySelectorAll('.track i')];
        const mode = root.querySelector('.mode');
        const coordinate = root.querySelector('.coordinate');
        const abort = new AbortController();
        const liteQuery = matchMedia('(max-width:760px), (max-height:260px), (prefers-reduced-motion:reduce)');
        const values = new Float32Array(4);
        let disposed=false, suspended=false, visible=false, raf=0, epoch=0;
        let gpu=null, current=0, active=-1, last=0, initialized=false;
        let drawDirty=true, measureDirty=true, sizeDirty=true, offsets=[];
        let topHeight=100, bottomHeight=72;
        const clamp = (v,a,b) => Math.max(a,Math.min(b,v));
        const on = (node,type,fn,options={}) => node.addEventListener(type,fn,{...options,signal:abort.signal});
      
        function stopFrame() { cancelAnimationFrame(raf); raf=0; last=0; }
        // DOM state must remain schedulable when the GPU surface is offscreen or hidden.
        function wake() {
          if (!disposed && !suspended && !document.hidden && !raf) raf=requestAnimationFrame(frame);
        }
        function releaseGPU() {
          epoch++;
          const old=gpu;
          gpu=null;
          canvas.hidden=true;
          fallback.hidden=false;
          if (old) {
            old.events.abort();
            try { old.context?.unconfigure(); } catch {}
            old.buffer?.destroy();
            old.device.destroy();
          }
          drawDirty=true;
        }
        function staticMode(message) {
          releaseGPU();
          mode.textContent=message;
          initialized=false;
          wake();
        }
        function measure() {
          offsets=sections.map(section => section.getBoundingClientRect().top+window.scrollY);
          measureDirty=false;
        }
        function readTarget() {
          const y=window.scrollY;
          if (y<=offsets[0]) return 0;
          if (y>=offsets[2]) return 2;
          const i=y<offsets[1]?0:1;
          return i+clamp((y-offsets[i])/Math.max(1,offsets[i+1]-offsets[i]),0,1);
        }
        function updateUI() {
          const anchor=window.scrollY+(liteQuery.matches?CONFIG.readInset:topHeight+CONFIG.readInset);
          const h=Math.min(CONFIG.hysteresisPx,window.innerHeight*0.04);
          let next=active;
          if (next<0) {
            next=0;
            while (next<2 && anchor>=offsets[next+1]) next++;
          } else {
            while (next<2 && anchor>=offsets[next+1]+h) next++;
            while (next>0 && anchor<offsets[next]-h) next--;
          }
          if (next!==active) {
            active=next;
            links.forEach((link,i) => {
              if (i===active) link.setAttribute('aria-current','location');
              else link.removeAttribute('aria-current');
            });
            views.forEach((view,i) => view.toggleAttribute('hidden',i!==active));
            dots.forEach((dot,i) => dot.classList.toggle('is-current',i===active));
          }
          const progress=String(current/2);
          if (hud.style.getPropertyValue('--progress')!==progress) hud.style.setProperty('--progress',progress);
          const depth=(current*CONFIG.travel).toFixed(2).padStart(5,'0');
          const text=`DEPTH ${depth} / ${(2*CONFIG.travel).toFixed(2)}`;
          if (coordinate.textContent!==text) coordinate.textContent=text;
        }
        function resizeGPU(g) {
          const width=Math.max(1,viewport.clientWidth);
          const height=Math.max(1,viewport.clientHeight);
          const limit=Math.min(CONFIG.maxDimension,g.device.limits.maxTextureDimension2D);
          const scale=Math.min(window.devicePixelRatio||1,CONFIG.dprCap,limit/width,limit/height,Math.sqrt(CONFIG.maxPixels/(width*height)));
          const w=Math.max(1,Math.floor(width*scale));
          const h=Math.max(1,Math.floor(height*scale));
          if (!g.configured || canvas.width!==w || canvas.height!==h) {
            canvas.width=w; canvas.height=h;
            g.context.configure({device:g.device,format:g.format,alphaMode:'opaque'});
            g.configured=true;
            drawDirty=true;
          }
          sizeDirty=false;
        }
        function render(g) {
          const first=!g.submitted;
          if (first) g.device.pushErrorScope('validation');
          try {
            values.set([canvas.width,canvas.height,current,CONFIG.travel]);
            g.device.queue.writeBuffer(g.buffer,0,values);
            const encoder=g.device.createCommandEncoder();
            const pass=encoder.beginRenderPass({colorAttachments:[{view:g.context.getCurrentTexture().createView(),loadOp:'clear',storeOp:'store',clearValue:{r:0.035,g:0.09,b:0.12,a:1}}]});
            pass.setPipeline(g.pipeline);
            pass.setBindGroup(0,g.bind);
            pass.draw(3);
            pass.end();
            g.device.queue.submit([encoder.finish()]);
            drawDirty=false;
            if (first) {
              g.submitted=true;
              Promise.all([g.device.popErrorScope(),g.device.queue.onSubmittedWorkDone()]).then(([error]) => {
                if (disposed || gpu!==g) return;
                if (error) { staticMode('静的ビュー · GPU描画を停止しました'); return; }
                canvas.hidden=false;
                fallback.hidden=true;
                mode.textContent='WebGPU · スクロールで進む';
              }).catch(() => {
                if (!disposed && gpu===g) staticMode('静的ビュー · GPU描画を停止しました');
              });
            }
          } catch {
            if (first && !g.submitted) g.device.popErrorScope().catch(() => {});
            if (gpu===g) staticMode('静的ビュー · リンクで移動');
          }
        }
        function frame(time) {
          raf=0;
          if (disposed || suspended || document.hidden) return;
      
          // Semantic state: run for all layouts, independent of background visibility.
          if (measureDirty) measure();
          const target=readTarget();
          const g=gpu;
          const canRender=!!(g?.ready && visible && !liteQuery.matches);
          const previous=current;
          if (!canRender || !initialized) {
            current=target;
            last=0;
          } else {
            const dt=last?Math.min((time-last)/1000,0.05):1/60;
            current+=(target-current)*(1-Math.exp(-CONFIG.damping*dt));
          }
          initialized=true;
          if (Math.abs(target-current)<0.0004) current=target;
          if (current!==previous) drawDirty=true;
          updateUI();
      
          // GPU state: no resize/configure, buffer writes, or draw while offscreen.
          if (canRender) {
            try {
              if (sizeDirty) resizeGPU(g);
              if (drawDirty) render(g);
            } catch { if (gpu===g) staticMode('静的ビュー · リンクで移動'); }
          }
          // Only visible camera interpolation needs consecutive animation frames.
          if (canRender && gpu===g && current!==target) {
            last=time;
            wake();
          } else last=0;
        }
        function syncNavigation() {
          initialized=false;
          active=-1;
          measureDirty=true;
          wake();
        }
        async function startGPU() {
          releaseGPU();
          initialized=false;
          active=-1;
          measureDirty=true;
          sizeDirty=true;
          wake();
          if (liteQuery.matches) { mode.textContent='軽量ビュー · 各章の図と本文を読む'; return; }
          if (!navigator.gpu || !window.isSecureContext) { mode.textContent='静的ビュー · リンクで移動'; return; }
          mode.textContent='静的ビュー · 空間を準備中';
          const ticket=epoch;
          try {
            const adapter=await navigator.gpu.requestAdapter({powerPreference:'low-power'});
            if (disposed || ticket!==epoch) return;
            if (!adapter) throw new Error('No adapter');
            const device=await adapter.requestDevice();
            if (disposed || ticket!==epoch) { device.destroy(); return; }
            const g={device,context:null,buffer:null,events:new AbortController(),ready:false,configured:false,submitted:false};
            gpu=g;
            device.lost.then(() => {
              if (!disposed && gpu===g) staticMode('静的ビュー · GPU接続が終了しました');
            });
            device.addEventListener('uncapturederror',() => {
              if (!disposed && gpu===g) staticMode('静的ビュー · GPU描画を停止しました');
            },{signal:g.events.signal});
            g.context=canvas.getContext('webgpu');
            if (!g.context) throw new Error('No context');
            g.format=navigator.gpu.getPreferredCanvasFormat();
            const module=device.createShaderModule({code:shader});
            const diagnostics=await module.getCompilationInfo();
            if (disposed || ticket!==epoch) return;
            if (diagnostics.messages.some(message => message.type==='error')) throw new Error('WGSL compilation failed');
            device.pushErrorScope('validation');
            let pipelineError;
            try {
              g.pipeline=await device.createRenderPipelineAsync({layout:'auto',vertex:{module,entryPoint:'vs'},fragment:{module,entryPoint:'fs',targets:[{format:g.format}]},primitive:{topology:'triangle-list'}});
            } catch (error) { pipelineError=error; }
            const validation=await device.popErrorScope();
            if (disposed || ticket!==epoch) return;
            if (pipelineError || validation) throw new Error('Pipeline validation failed');
            g.buffer=device.createBuffer({size:16,usage:GPUBufferUsage.UNIFORM|GPUBufferUsage.COPY_DST});
            g.bind=device.createBindGroup({layout:g.pipeline.getBindGroupLayout(0),entries:[{binding:0,resource:{buffer:g.buffer}}]});
            g.ready=true;
            sizeDirty=true;
            drawDirty=true;
            wake();
          } catch {
            if (!disposed && ticket===epoch) staticMode('静的ビュー · リンクで移動');
          }
        }
      
        const layoutObserver=new ResizeObserver(() => {
          measureDirty=true;
          sizeDirty=true;
          wake();
        });
        layoutObserver.observe(root);
        layoutObserver.observe(viewport);
        sections.forEach(section => layoutObserver.observe(section));
        const bandObserver=new ResizeObserver(() => {
          const top=Math.ceil(topBand.getBoundingClientRect().height);
          const bottom=Math.ceil(bottomBand.getBoundingClientRect().height);
          if (top!==topHeight) { topHeight=top; root.style.setProperty('--hud-top',`${top}px`); }
          if (bottom!==bottomHeight) { bottomHeight=bottom; root.style.setProperty('--hud-bottom',`${bottom}px`); }
          measureDirty=true;
          wake();
        });
        bandObserver.observe(topBand);
        bandObserver.observe(bottomBand);
        const intersection=new IntersectionObserver(entries => {
          const next=entries[0].isIntersecting && entries[0].intersectionRatio>0;
          if (next!==visible) {
            visible=next;
            initialized=false;
            last=0;
            measureDirty=true;
            if (visible) sizeDirty=true;
          }
          // Never cancel a DOM-state frame because the drawing surface disappeared.
          wake();
        },{threshold:0});
        intersection.observe(viewport);
      
        on(window,'scroll',wake,{passive:true});
        on(window,'resize',() => { measureDirty=true; sizeDirty=true; wake(); },{passive:true});
        on(window,'hashchange',syncNavigation);
        on(window,'popstate',syncNavigation);
        on(window,'load',syncNavigation);
        on(root,'click',event => {
          if (event.defaultPrevented || event.button!==0 || event.metaKey || event.ctrlKey || event.shiftKey || event.altKey) return;
          const link=event.target instanceof Element?event.target.closest('a[href^="#"]'):null;
          if (!link || !root.contains(link)) return;
          if (sections.some(section => link.getAttribute('href')===`#${section.id}`)) {
            // Includes same-fragment reselection; the browser still owns scroll/focus/history.
            syncNavigation();
          }
        });
        on(liteQuery,'change',startGPU);
        on(document,'visibilitychange',() => {
          if (document.hidden) stopFrame();
          else { initialized=false; measureDirty=true; sizeDirty=true; wake(); }
        });
        on(window,'pagehide',event => {
          if (!event.persisted) cleanup();
          else { suspended=true; stopFrame(); }
        });
        on(window,'pageshow',() => {
          suspended=false; initialized=false; active=-1; measureDirty=true; sizeDirty=true; wake();
        });
        document.fonts?.ready.then(() => {
          if (!disposed) { measureDirty=true; wake(); }
        });
      
        function cleanup() {
          if (disposed) return;
          disposed=true;
          stopFrame();
          abort.abort();
          layoutObserver.disconnect();
          bandObserver.disconnect();
          intersection.disconnect();
          releaseGPU();
          canvas.width=canvas.height=1;
          mode.textContent='静的ビュー · リンクで移動';
          root.style.removeProperty('--hud-top');
          root.style.removeProperty('--hud-bottom');
          if (root.intervalCleanup===cleanup) delete root.intervalCleanup;
        }
        root.intervalCleanup=cleanup;
        startGPU();
        return cleanup;
      }
      
      const stage=document.querySelector('.daily-stage');
      if (stage) mountInterval(stage);
      
---

# Day 060 — WebGPUで作る、三つのランドマークを巡る空間ナビゲーション

> **Reference study:** [Arthur Engel — Portfolio](https://www.cssdesignawards.com/sites/arthur-engel/50316/) / CSS Design Awards  
> **主軸:** WebGPU / **品質レビュー:** 86/100

提供リサーチのスクロール駆動WebGPU体験とlite版の考え方を参照。固有素材や構図は使わず、三種類の建築的ランドマークへ再構築した。軽量構成は各章に図を持つ通常フローとし、HTMLの現在地更新をGPU可視性から分離。参考元のカメラ／シェーダー構造は未確認。

# Day 060 / 365 — WebGPU × Immersive Navigation

公開日：2026-12-01

## 参考にした表現

参考元は **Arthur Engel — Portfolio**。掲載先は [CSS Design Awards](https://www.cssdesignawards.com/sites/arthur-engel/50316/) です。提供されたリサーチでは、2026年11月4日のWebsite of the Day、スコア8.48/10として紹介されています。本稿では掲載内容の再確認や、参考サイトの実装解析は行っていません。

研究対象は、スクロールを単なる文書移動ではなく「環境内の進行」へ変えること、そして軽量な閲覧方法を別に設けることです。参考元のカメラ経路やシェーダー構成は未確認です。以下は、そのインタラクション原理から設計した独自実装であり、固有の素材や空間構成を再現するものではありません。

## 完成形

**INTERVAL / 空間を読む、三つの距離。**

青黒い空間に、輪郭と密度の異なる三つのランドマークを置きます。

- **入口**：縦長の矩形門。六枚のフレームで方向を定める。
- **反響**：切れ目を持つ円形アイリス。十枚を密に配置して反復を強調する。
- **余白**：横長の開口。四枚だけを残し、空間が左右へ解ける。

各章の先頭では、対応するランドマークの最前面がカメラから4単位先に現れます。次のランドマークは開口の向こうに見え、進む方向を示します。色だけでなく、開口の縦横比、輪郭、枚数、奥行き間隔で章を区別します。

本文と章リンクは常にHTMLです。wheelやtouchは捕捉せず、通常のスクロール、章リンク、Tab／Enterをそのまま使用します。

### 軽量構成は、図と本文を章単位で組み直す

幅760px以下、高さ260px以下、またはreduced-motionではGPUを要求しません。この構成では、冒頭の背景レイヤーをレイアウトから外し、**各section内の静的空間図 → 見出し → 本文 → 次章リンク**という順序にします。

三つの図はHTMLに直接含めます。JavaScriptが動かなくても、それぞれの章で矩形門、円形アイリス、横長開口を確認できます。第二・第三章の図を見るために冒頭へ戻る必要はありません。図は装飾として`aria-hidden`を付け、内容の意味は見出しと本文に持たせます。

広い画面では章内図を`display:none`にして、重複した余白を作りません。WebGPU非対応でも広い画面では背景の静的図を使い、軽量メディア条件では章内図を使います。これは端末種別の判定ではなく、表示条件による構成の選択です。

## 実装設計

### HTMLの現在地とGPUの描画を分離する

今回の重要な設計点は、**背景が見えるかどうかでHTMLの更新を止めないこと**です。

`wake()`は背景の可視性を条件にしません。スクロール、フラグメント変更、レイアウト変更があれば、次のrAFで章位置を計測し、`aria-current`、マーカー、深度表示を更新します。初期URLが第二・第三章を指している場合も、背景が画面外であることを理由に更新を省きません。

一方、カメラの減衰補間とGPU描画は`canRender`で制限します。背景が画面外なら、進捗値だけを現在のスクロール位置へ合わせ、GPUへの書き込みや描画は行いません。補間用の連続rAFも継続しません。HTMLはイベントに応じた単発のrAFで更新されます。

IntersectionObserverはGPUの可視性を伝えるだけです。退出時にもHTML更新用のrAFをキャンセルしません。復帰時はスクロール位置とサイズを読み直し、必要な場合だけ描画します。

### 背景・本文・HUDは兄弟レイヤー

`journey`をGridとし、背景、本文、HUDを同じセルへ重ねます。背景とHUDだけをstickyにし、重なり順を0、2、5に固定します。HUDを背景の内側に閉じ込めないため、本文より前に表示できます。

上下のHUDには不透明な帯と短い遮蔽グラデーションを設けます。帯の実測高さを各章の上下余白にも反映し、本文とナビゲーションが重なる領域を抑えます。

固定レイヤーは`100dvh`で、600pxなどの最小高さは設けません。本文は内容に応じて伸びます。極端に低い画面では軽量構成へ切り替えます。

### フラグメントの到着と空間を合わせる

各sectionの実測先頭位置をチェックポイント0、1、2に割り当て、区間内を線形補間します。カメラのZ位置は進捗の10倍、各ランドマークの先頭はZ=4、14、24です。

通常スクロールには時間ベースの指数減衰を適用します。章リンクの明示的な選択、`hashchange`、`popstate`では補間状態をリセットします。同一フラグメントの再選択も、リンクのclickイベントから再計測を予約します。標準リンクの動作はキャンセルしません。

History APIを直接更新する処理はありません。URLと履歴は標準のフラグメントリンクに任せ、戻る／進む後は実際のスクロール位置から表示を再構築します。

### 現在地の安定化

現在地ラベルは進捗の四捨五入ではなく、読書基準線で決めます。広い画面では上部HUDの下48px、軽量構成では画面上端から48pxが基準です。

境界には最大28pxのヒステリシスを設け、細かな往復による切り替えを抑えます。本文は差し替えません。ナビゲーションの色とマーカーだけを短いCSSトランジションで更新します。明示的な章移動時は現在地判定も初期化し、以前の境界状態を持ち越さない設計です。

## シェーダー/レンダリング

外部ライブラリを使わず、ネイティブWebGPUとWGSLで描画します。素材画像、動画、モデルの取得はありません。

フルスクリーン三角形の一パスで、奥から手前へ20枚の解析的な面を合成します。矩形門には最大ノルム、アイリスには円の距離、横長の開口には楕円の距離を使います。

各面で視線と平面の交点を求め、輪郭から十分離れたピクセルを早期除外します。円形の切れ目に必要な角度、材質の粒、溝、縁の陰影は寄与するピクセルに限って計算します。床の線と中央のアンバーの軸は、進行距離を読むための基準です。

厚いメッシュを用いた建築レンダリングではなく、平面の輪郭、擬似ベベル、床、空気遠近法による2.5D表現です。一パスであることを軽量さの保証とはせず、画素数と面数も制限します。

`drawDirty`を使い、初回、カメラ位置の変化、実際のCanvasサイズ変更だけを描画要求にします。進捗が0や2で固定されたスクロールや、同じ寸法への再計測ではGPUを再描画しません。画面外でもDOMの現在地は更新されますが、GPU描画は再開しません。

## 実務での使いどころ

- 建築・文化施設のサイトで、導入／体験／展望を異なる空間として提示する。
- ブランドの三つの価値を、輪郭と距離の違いへ置き換える。
- Campaignの短い物語に、章ごとの到着感を与える。

情報量の多い一覧や長文記事では、空間移動を全ページへ強制しない方が適切です。導入の三章に限定し、詳細は通常のページへ接続する使い方を想定しています。軽量構成は単なる代替画像ではなく、各章に図を持つ編集レイアウトとして利用できます。

## 調整パラメータ

| パラメータ | 初期値 | 用途 |
| --- | --- | --- |
| `CONFIG.damping` | 7.5 | カメラの追従速度 |
| `CONFIG.hysteresisPx` | 28 | 現在地の往復抑制幅の上限 |
| `CONFIG.readInset` | 48 | 読書基準線の位置 |
| `CONFIG.dprCap` | 1.5 | DPR上限 |
| `CONFIG.maxPixels` | 1200000 | 描画面積上限 |
| `CONFIG.maxDimension` | 2048 | Canvas片辺上限 |
| `CONFIG.travel` | 10 | 一章あたりの移動距離 |
| WGSLのフレーム数 | 6 / 10 / 4 | 空間ごとの密度 |
| WGSLの`spacing` | 0.90 / 0.48 / 1.10 | 奥行き間隔 |
| `.chapter-map`の`aspect-ratio` | 16 / 10 | 軽量版の図版比率 |

`travel`を短くする場合は、前の空間の最終面が次の到着点に残りすぎないよう、フレーム数と間隔も合わせて調整します。ランドマークを変更するときは、背景用SVGと章内SVGも同じ造形方針へ更新してください。

## パフォーマンスとアクセシビリティ

- GPUを使わなくても、全本文と通常の章リンクを利用できます。
- 軽量構成では各章の図を静的HTMLに含め、スクリプトによる複製や差し替えを必要としません。
- CanvasとSVGは装飾です。読み上げ対象の内容と操作はHTMLへ集約します。
- wheelやtouchをキャンセルせず、標準スクロールとピンチズームを残します。
- 背景の可視性はGPU処理だけを制限し、`aria-current`の更新を妨げません。
- 初期化中は静的図を表示し、最初の描画の検証とキュー完了を待ってCanvasへ切り替えます。
- `hidden`の表示抑止をCSSで保証します。
- 検証エラー、初期化失敗、デバイスロストでは静的表示へ退避します。
- 世代番号で古い非同期初期化を無効化します。
- cleanupでrAF、イベント、二つのResizeObserver、IntersectionObserver、GPUバッファ、Canvas設定、GPUデバイスを解放します。
- BFCache退避中と非表示タブでは更新を停止し、復帰時に位置とサイズを再計測します。

### 組み込みと未検証項目

HTMLとCSSを配置し、JavaScriptは`type="module"`で実行してください。WebGPUには対応ブラウザとHTTPSまたはlocalhostが必要です。SPAでは`mountInterval()`の返す関数をアンマウント時に呼びます。

ブラウザ・実機・性能検証は未実施です。公開前に次を確認してください。

1. 狭幅・低高さ・reduced-motionのそれぞれで、三章すべての図を対応する本文と一緒に閲覧できること。
2. 第二・第三章を指すURLで初期表示し、背景が非表示でも正しい`aria-current`になること。
3. 軽量構成で第二・第三章までスクロールした後、DOM上の現在地とマーカーが追従していること。
4. 連続した章リンク操作、同一フラグメント再選択、戻る／進む、到着後のTab操作とカメラ位置。
5. 章境界での細かな往復に対する安定性と、読書位置との認知的一致。
6. 幅761px以上・高さ400px、320px幅、200%文字拡大で、HUDと本文が欠けないこと。
7. WGSLコンパイル、到着点での形状の識別性、暗幕との明暗バランス、輪郭・溝・床線のエイリアシング。
8. GPUプロファイラで、静止中・進捗固定区間・画面外に追加描画がないことと、移動中のGPU時間。HTML更新用の単発rAFとは区別して確認すること。
9. 初期化途中の離脱、設定変更、デバイスロスト、BFCache復帰後の表示とリソース。
10. 参考サイトの実際の操作特性との比較。ここで説明したカメラとシェーダーは独自設計であり、参考元の実装を検証したものではありません。
