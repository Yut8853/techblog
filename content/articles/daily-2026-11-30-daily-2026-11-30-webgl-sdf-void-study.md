---
title: "WebGLで作る、余白を彫り込むSDFコンポジションHero"
description: "球・角丸ボックス・八面体を合成し、静置・観察・穿孔をつなぐWebGL Hero。偏心と合成膨張を含む包囲球、最大倍率を考慮した画角フィット、オンデマンド描画と静的SVGへの退避まで設計します。"
category: "WebGL SDF彫刻Hero"
categorySlug: "webgl-sdf-sculpture-hero"
categoryDescription: "符号付き距離場の合成・切削・補間を、ブランドHeroや造形比較の操作体験へ接続するWebGL表現。"
tags:
  - "WebGL"
  - "SDF"
  - "GLSL"
  - "レイマーチング"
  - "Hero"
  - "インタラクション"
  - "Daily Lab"
date: "2026年11月30日"
publishedAt: "2026-11-30"
readTime: "10分"
viewer: playground
thumbnail: runtime
layout: tutorial
dailyLab: true
day: 59
focus: "WebGL"
concept: "足して輪郭をつくり、引いて内側を見せる。形状から導出した包囲球と安全な画角の中で、静置・観察・穿孔をつなぐブランド向けSDF造形観察室。"
referenceTitle: "The New WebGL Award Moniker — CSSDA & Tool."
referenceUrl: "https://www.cssdesignawards.com/blog/the-new-webgl-award-moniker-by-cssda-and-tool/282/"
referencePlatform: "CSS Design Awards — editorial feature"
qualityScore: 88
files:
  - name: index.html
    language: html
    content: |
      <section class="daily-stage" data-mode="0" data-pending="false" aria-label="INTERVAL 造形観察室">
        <header class="iv-header">
          <div class="iv-mark"><span class="iv-symbol" aria-hidden="true"></span>INTERVAL</div>
          <time datetime="2026-11-30">2026.11.30 / 059</time>
        </header>
        <div class="iv-heading">
          <div><p class="iv-eyebrow">FORM STUDY — 059</p><h1>余白を、彫る。</h1></div>
          <p class="iv-intro">輪郭をつくる。内側をひらく。<br>三つの状態から、ひとつの形が持つ<br>異なる表情を観察する。</p>
        </div>
        <div class="iv-workspace">
          <div class="iv-view">
            <div class="iv-view-top"><span>VOID STUDY</span><span data-renderer>静的図版 / 概念図</span></div>
            <div class="iv-window" role="img" aria-label="球と角丸ボックスと八面体をつなぎ、球状の空間を彫り込む造形スタディ">
              <svg class="iv-fallback" viewBox="0 0 700 560" aria-hidden="true">
                <ellipse cx="350" cy="449" rx="146" ry="21" fill="#08171c" opacity=".6"/>
                <g class="iv-object">
                  <g class="iv-closed">
                    <path d="M240 158 Q280 129 374 142 L455 192 Q482 216 472 300 L439 376 Q418 400 329 401 L248 367 Q219 351 215 280 L218 196 Q219 172 240 158Z" fill="#a0b8af"/>
                    <path d="M240 158 Q290 132 374 142 L419 195 Q438 222 412 291 L353 347 Q319 366 248 344 Q222 321 218 267 L218 196 Q219 172 240 158Z" fill="#e2e5d4"/>
                    <path d="M374 142 L455 192 Q481 220 472 300 L412 291 Q438 222 419 195Z" fill="#bdcdc0"/>
                    <path d="M248 344 Q319 366 353 347 L412 291 L472 300 L439 376 Q418 400 329 401 L248 367Z" fill="#779990"/>
                    <path d="M241 170 Q297 148 360 153" fill="none" stroke="#faf4dd" stroke-width="2" opacity=".75"/>
                  </g>
                  <g class="iv-open">
                    <path fill-rule="evenodd" d="M240 158 Q280 129 374 142 L455 192 Q482 216 472 300 L439 376 Q418 400 329 401 L248 367 Q219 351 215 280 L218 196 Q219 172 240 158Z M278 203 Q258 239 271 290 Q288 335 338 343 Q384 337 409 295 Q433 246 404 211 Q360 176 311 183 Q291 188 278 203Z" fill="#b8cfc0"/>
                    <path d="M278 203 Q258 239 271 290 Q288 335 338 343 Q384 337 409 295 Q433 246 404 211 Q360 176 311 183 Q291 188 278 203Z" fill="#183c3b"/>
                    <path d="M278 203 Q274 248 302 280 Q337 315 391 309 Q370 338 338 343 Q288 335 271 290 Q258 239 278 203Z" fill="#658e80"/>
                    <path d="M240 158 Q280 129 374 142 L455 192 L404 211 Q360 176 311 183 Q291 188 278 203 L218 196 Q219 172 240 158Z" fill="#e3e7d6"/>
                    <path d="M248 367 L329 401 Q418 400 439 376 L472 300 L409 295 Q384 337 338 343Z" fill="#87a89a"/>
                    <path d="M278 203 Q291 188 311 183 Q360 176 404 211" fill="none" stroke="#faf5dd" stroke-width="2"/>
                  </g>
                </g>
              </svg>
            </div>
            <div class="iv-view-bottom"><span data-view-label>01 — 静置</span><span>ひとつの場、三つの表情。</span></div>
          </div>
          <aside class="iv-panel" aria-label="彫刻の操作">
            <div class="iv-panel-head"><span><i class="iv-dot" aria-hidden="true"></i>状態を選ぶ</span><span>01—03</span></div>
            <div class="iv-modes" role="group" aria-label="表示する状態">
              <button class="iv-mode" type="button" data-state="0" aria-pressed="true" disabled><small>01</small><strong>静置</strong><em aria-hidden="true">↗</em></button>
              <button class="iv-mode" type="button" data-state="1" aria-pressed="false" disabled><small>02</small><strong>観察</strong><em aria-hidden="true">↗</em></button>
              <button class="iv-mode" type="button" data-state="2" aria-pressed="false" disabled><small>03</small><strong>穿孔</strong><em aria-hidden="true">↗</em></button>
            </div>
            <div class="iv-copy" data-copy><h2 data-title>閉じた輪郭。</h2><p data-description>球と角丸の面をつなぎ、八面体の稜線を残す。ひとつの塊として静置する。</p></div>
            <div class="iv-controls">
              <label class="iv-control"><span>水平角 <output data-yaw-output>−20°</output></span><input data-yaw type="range" min="-65" max="65" value="-20" step="1" aria-label="彫刻の水平角" disabled></label>
              <label class="iv-control"><span>垂直角 <output data-tilt-output>12°</output></span><input data-tilt type="range" min="-28" max="38" value="12" step="1" aria-label="彫刻の垂直角" disabled></label>
              <button class="iv-motion" type="button" data-motion aria-pressed="false" disabled>自動揺動を停止</button>
              <p class="iv-help" data-help>静的な概念図を表示しています。</p>
            </div>
            <p class="iv-sr" role="status" aria-live="polite" aria-atomic="true" data-live></p>
          </aside>
        </div>
        <footer class="iv-footer"><span>球 × 角丸ボックス × 八面体</span><span>SDF COMPOSITION / 059 OF 365</span></footer>
      </section>
  - name: styles.css
    language: css
    content: |
      .daily-stage{--paper:#eeeae1;--ink:#17292c;--muted:#526360;--line:#bcc5bc;--accent:#d9f297;background:var(--paper);color:var(--ink);font-family:Arial,'Noto Sans JP',sans-serif;padding:clamp(20px,4vw,58px);max-width:1600px;margin:auto;box-sizing:border-box}.daily-stage *{box-sizing:border-box}.daily-stage [hidden]{display:none!important}.daily-stage button,.daily-stage input{font:inherit}.daily-stage button{color:inherit}.daily-stage button:focus-visible,.daily-stage input:focus-visible{outline:3px solid #758d32;outline-offset:5px}.daily-stage .iv-header{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:14px;padding-bottom:22px;border-bottom:1px solid var(--line);font-size:12px;letter-spacing:.08em}.daily-stage .iv-mark{display:flex;align-items:center;gap:12px;font-weight:700;letter-spacing:.22em}.daily-stage .iv-symbol{width:24px;height:24px;border:1px solid currentColor;border-radius:50%;position:relative}.daily-stage .iv-symbol:after{content:'';position:absolute;inset:5px -5px;border-top:1px solid currentColor;transform:rotate(-40deg)}.daily-stage .iv-heading{display:grid;grid-template-columns:1fr auto;align-items:end;gap:24px;padding:38px 0 32px}.daily-stage .iv-eyebrow{font-size:12px;letter-spacing:.13em;margin:0 0 18px}.daily-stage h1{font-size:clamp(38px,6vw,88px);font-weight:500;letter-spacing:-.065em;line-height:1.13;margin:0}.daily-stage .iv-intro{max-width:290px;font-size:14px;line-height:1.95;margin:0 0 4px;color:var(--muted)}.daily-stage .iv-workspace{display:grid;grid-template-columns:minmax(0,1fr) 320px;border:1px solid var(--line)}.daily-stage .iv-view{display:flex;flex-direction:column;min-width:0;background:#14242a;color:#d2ddd7;isolation:isolate}.daily-stage .iv-window{position:relative;min-height:390px;flex:1;overflow:hidden;background:#14242a}.daily-stage .iv-canvas,.daily-stage .iv-fallback{position:absolute;inset:0;width:100%;height:100%;display:block}.daily-stage .iv-canvas{z-index:1}.daily-stage .iv-fallback{z-index:0;background:radial-gradient(ellipse at 50% 42%,#2c4448,#14242a 76%)}.daily-stage .iv-view-top,.daily-stage .iv-view-bottom{position:relative;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px 20px;padding:22px 24px;font-size:12px;line-height:1.7;letter-spacing:.06em}.daily-stage .iv-view-top{border-bottom:1px solid #ffffff12}.daily-stage .iv-view-top span:last-child{color:#abc2b7}.daily-stage .iv-view-bottom{border-top:1px solid #ffffff12}.daily-stage .iv-view-bottom span:first-child{font-size:14px;color:#e7eddf}.daily-stage .iv-view-bottom span:last-child{color:#a6bbb1}.daily-stage .iv-panel{padding:28px 24px;display:flex;flex-direction:column;background:#e6e5db;min-width:0}.daily-stage .iv-panel-head{display:flex;justify-content:space-between;font-size:12px;letter-spacing:.1em;margin-bottom:24px}.daily-stage .iv-dot{height:7px;width:7px;border-radius:50%;background:#647554;display:inline-block;margin-right:8px}.daily-stage .iv-modes{display:grid;border-top:1px solid var(--line)}.daily-stage .iv-mode{display:grid;grid-template-columns:30px 1fr 20px;align-items:center;text-align:left;gap:12px;min-height:65px;border:0;border-bottom:1px solid var(--line);background:transparent;padding:12px;cursor:pointer;transition:background .2s}.daily-stage .iv-mode small{font-size:12px;color:var(--muted);font-variant-numeric:tabular-nums}.daily-stage .iv-mode strong{font-size:16px;font-weight:500}.daily-stage .iv-mode em{font-style:normal;font-size:18px;opacity:0}.daily-stage .iv-mode[aria-pressed='true']{background:var(--ink);color:var(--paper)}.daily-stage .iv-mode[aria-pressed='true'] small{color:#b8c9bd}.daily-stage .iv-mode[aria-pressed='true'] em{opacity:1;color:var(--accent)}.daily-stage .iv-mode:hover:not(:disabled):not([aria-pressed='true']){background:#d9ddcf}.daily-stage button:disabled{cursor:default}.daily-stage .iv-copy{padding:26px 0;min-height:172px;transition:opacity .22s}.daily-stage[data-pending='true'] .iv-copy{opacity:.4}.daily-stage .iv-copy h2{font-size:20px;font-weight:500;margin:0 0 12px;letter-spacing:-.025em}.daily-stage .iv-copy p{font-size:14px;line-height:1.85;margin:0;color:var(--muted)}.daily-stage .iv-controls{margin-top:auto;padding-top:8px;border-top:1px solid var(--line)}.daily-stage .iv-control{display:block;margin:15px 0}.daily-stage .iv-control>span{display:flex;justify-content:space-between;gap:12px;font-size:14px;margin-bottom:7px}.daily-stage output{font-variant-numeric:tabular-nums;color:var(--muted)}.daily-stage input[type='range']{width:100%;height:36px;margin:0;accent-color:#325b53;cursor:pointer}.daily-stage input:disabled{opacity:.32;cursor:default}.daily-stage .iv-motion{border:1px solid #9caa9b;background:transparent;min-height:44px;width:100%;font-size:14px;line-height:1.6;padding:8px;cursor:pointer;margin-top:7px}.daily-stage .iv-motion:disabled{opacity:.5}.daily-stage .iv-help{font-size:14px;line-height:1.8;color:var(--muted);margin:14px 0 0}.daily-stage .iv-footer{display:flex;justify-content:space-between;flex-wrap:wrap;gap:12px 24px;padding-top:18px;font-size:12px;line-height:1.8;color:var(--muted)}.daily-stage .iv-closed{display:block}.daily-stage .iv-open{display:none}.daily-stage[data-mode='2'] .iv-closed{display:none}.daily-stage[data-mode='2'] .iv-open{display:block}.daily-stage[data-mode='1'] .iv-fallback .iv-object{transform:translate(350px,280px) scale(1.12) translate(-350px,-280px)}.daily-stage .iv-sr{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip-path:inset(50%);white-space:nowrap;border:0}@media(max-width:900px){.daily-stage .iv-workspace{grid-template-columns:minmax(0,1fr)}.daily-stage .iv-window{min-height:380px}.daily-stage .iv-panel{padding:24px}.daily-stage .iv-panel-head{margin-bottom:18px}.daily-stage .iv-modes{grid-template-columns:repeat(3,minmax(0,1fr));gap:6px;border-top:0}.daily-stage .iv-mode{grid-template-columns:1fr;gap:7px;min-height:80px;border:1px solid var(--line);padding:12px}.daily-stage .iv-mode em{display:none}.daily-stage .iv-copy{min-height:0;padding:24px 0}.daily-stage .iv-controls{display:grid;grid-template-columns:1fr 1fr;gap:0 24px}.daily-stage .iv-motion,.daily-stage .iv-help{grid-column:1/-1}.daily-stage .iv-heading{grid-template-columns:1fr}.daily-stage .iv-intro{max-width:460px}}@media(max-width:420px){.daily-stage{padding:18px}.daily-stage .iv-window{min-height:310px}.daily-stage .iv-view-top,.daily-stage .iv-view-bottom{padding:16px}.daily-stage .iv-panel{padding:18px}.daily-stage .iv-controls{grid-template-columns:1fr;gap:0}.daily-stage .iv-control{margin:12px 0}.daily-stage .iv-heading{padding:28px 0}.daily-stage .iv-header time{letter-spacing:0}.daily-stage .iv-eyebrow{letter-spacing:.05em}}@media(prefers-reduced-motion:reduce){.daily-stage *{transition:none!important}}
  - name: experiment.js
    language: javascript
    content: |
      const CONFIG = Object.freeze({
        dpr: 1.5, mobileDpr: 1.25, maxPixels: 1100000,
        steps: 112, mobileSteps: 88,
        easeSeconds: 0.18, idleAmplitude: 0.065, idleSpeed: 0.24,
        hitEpsilon: 0.0018, stepSafety: 0.72,
        boundMargin: 0.025, framePadding: 24, focal: 2.8
      });
      
      // Geometry and bound calculation share these parameters.
      const SHAPE = Object.freeze({
        boxHalf: Object.freeze([0.62, 0.64, 0.58]), round: 0.22,
        sphereCenter: Object.freeze([-0.24, 0.13, 0.02]), sphereRadius: 0.82,
        octCenter: Object.freeze([0.24, 0.18, -0.08]), octAngle: 0.22, octSize: 1.64,
        unionWidth: 0.26, facetUnionWidth: 0.13,
        cavityCenter: Object.freeze([0.05, 0.11, 0.47]), cavityMin: 0.04, cavityMax: 0.93
      });
      
      const MODES = Object.freeze([
        { label: '01 — 静置', title: '閉じた輪郭。', text: '球と角丸の面をつなぎ、八面体の稜線を残す。ひとつの塊として静置する。', morph: 0, zoom: 1.00 },
        { label: '02 — 観察', title: '稜線を読む。', text: '揺動を収め、少し近づく。角度を変えながら、丸みと平面の境界を確かめる。', morph: 0, zoom: 1.15 },
        { label: '03 — 穿孔', title: '内側が、現れる。', text: '球状の空間を差し引く。外側の輪郭を残したまま、光を受ける内壁と開口を観察する。', morph: 1, zoom: 1.08 }
      ]);
      
      function deriveBound() {
        const box = Math.hypot(...SHAPE.boxHalf) + SHAPE.round;
        const sphere = Math.hypot(...SHAPE.sphereCenter) + SHAPE.sphereRadius;
        const firstUnion = Math.max(box, sphere) + SHAPE.unionWidth / 4;
        const octahedron = Math.hypot(...SHAPE.octCenter) + SHAPE.octSize;
        // Outside max(firstUnion, octahedron), both fields have a radial
        // lower bound with slope >= 1/sqrt(3). Polynomial smin lowers the
        // minimum by at most k/4, hence sqrt(3)*k/4 radial expansion.
        // Rotations preserve this bound; subtraction cannot enlarge it.
        return Math.max(firstUnion, octahedron)
          + Math.sqrt(3) * SHAPE.facetUnionWidth / 4 + CONFIG.boundMargin;
      }
      const BOUND_RADIUS = deriveBound();
      const MAX_ZOOM = Math.max(...MODES.map(mode => mode.zoom));
      const f = value => Number(value).toFixed(9);
      const v3 = values => `vec3(${values.map(f).join(',')})`;
      
      const VERTEX = `#version 300 es
      precision highp float;
      void main(){
        vec2 p=vec2(float((gl_VertexID<<1)&2),float(gl_VertexID&2));
        gl_Position=vec4(p*2.0-1.0,0.0,1.0);
      }`;
      
      const FRAGMENT = `#version 300 es
      precision highp float;
      out vec4 outColor;
      uniform vec2 uResolution;
      uniform float uMorph, uYaw, uTilt, uZoom, uCameraDistance;
      #define STEPS __STEPS__
      const float EPS=${f(CONFIG.hitEpsilon)};
      const float SAFETY=${f(CONFIG.stepSafety)};
      const float BOUND=${f(BOUND_RADIUS)};
      const float FOCAL=${f(CONFIG.focal)};
      const vec3 CAVITY_CENTER=${v3(SHAPE.cavityCenter)};
      mat2 rot(float a){float s=sin(a),c=cos(a);return mat2(c,-s,s,c);}
      vec3 localPoint(vec3 p){p.xz=rot(uYaw)*p.xz;p.yz=rot(uTilt)*p.yz;return p;}
      float roundedBox(vec3 p,vec3 b,float r){vec3 q=abs(p)-b;return length(max(q,0.0))+min(max(q.x,max(q.y,q.z)),0.0)-r;}
      float smoothUnion(float a,float b,float k){float h=clamp(.5+.5*(b-a)/k,0.0,1.0);return mix(b,a,h)-k*h*(1.0-h);}
      float cavityRadius(){return mix(${f(SHAPE.cavityMin)},${f(SHAPE.cavityMax)},uMorph);}
      float scene(vec3 p){
        vec3 q=localPoint(p);
        float box=roundedBox(q,${v3(SHAPE.boxHalf)},${f(SHAPE.round)});
        float sphere=length(q-${v3(SHAPE.sphereCenter)})-${f(SHAPE.sphereRadius)};
        float body=smoothUnion(box,sphere,${f(SHAPE.unionWidth)});
        vec3 o=q-${v3(SHAPE.octCenter)};
        o.xy=rot(${f(SHAPE.octAngle)})*o.xy;
        float octa=(dot(abs(o),vec3(1.0))-${f(SHAPE.octSize)})/sqrt(3.0);
        body=smoothUnion(body,octa,${f(SHAPE.facetUnionWidth)});
        float cavity=length(q-CAVITY_CENTER)-cavityRadius();
        return max(body,-cavity);
      }
      vec3 normalAt(vec3 p){
        vec2 e=vec2(EPS*.8,0.0);
        vec3 n=vec3(scene(p+e.xyy)-scene(p-e.xyy),scene(p+e.yxy)-scene(p-e.yxy),scene(p+e.yyx)-scene(p-e.yyx));
        return n/max(length(n),.000001);
      }
      float occlusion(vec3 p,vec3 n){
        float a=0.0,w=1.0;
        for(int i=1;i<=3;i++){float h=.055*float(i);a+=max(0.0,h-scene(p+n*h))*w;w*=.55;}
        return clamp(1.0-a*3.7,.38,1.0);
      }
      float hash(vec2 p){return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5453);}
      void main(){
        vec2 uv=(gl_FragCoord.xy*2.0-uResolution)/min(uResolution.x,uResolution.y);
        vec3 ro=vec3(0.0,0.0,uCameraDistance);
        vec3 rd=normalize(vec3(uv/uZoom,-FOCAL));
        float halo=exp(-dot(uv-vec2(0.0,.1),uv-vec2(0.0,.1))*.8);
        vec3 color=mix(vec3(.006,.013,.018),vec3(.024,.047,.052),halo*.8);
        float projectedBound=FOCAL*uZoom*BOUND/sqrt(uCameraDistance*uCameraDistance-BOUND*BOUND);
        vec2 shadowUV=uv/max(projectedBound,.01);
        float shadow=exp(-pow(shadowUV.x/.48,2.0)-pow((shadowUV.y+.75)/.065,2.0));
        color*=1.0-.48*shadow;
        // BOUND is derived from all primitives, offsets, and union widths.
        float b=dot(ro,rd),c=dot(ro,ro)-BOUND*BOUND;
        float disc=b*b-c;
        if(disc>0.0){
          float entry=max(0.0,-b-sqrt(disc)),exitT=-b+sqrt(disc);
          float t=entry,lastT=entry;
          bool hit=false;
          for(int i=0;i<STEPS;i++){
            if(t>exitT)break;
            float d=scene(ro+rd*t);
            if(abs(d)<EPS){hit=true;break;}
            if(d<0.0){
              // Defensive recovery from a numerical crossing, not a hit
              // on an arbitrary negative-distance sample at sphere entry.
              if(i==0)break;
              float lo=lastT,hi=t;
              for(int j=0;j<8;j++){
                float mid=.5*(lo+hi);
                if(scene(ro+rd*mid)>0.0)lo=mid;else hi=mid;
              }
              t=.5*(lo+hi);hit=true;break;
            }
            lastT=t;
            t+=d*SAFETY;
          }
          if(hit){
            vec3 p=ro+rd*t,n=normalAt(p),v=-rd;
            vec3 light=normalize(vec3(-.6,.95,1.2));
            vec3 fill=normalize(vec3(.8,.1,.35));
            float diffuse=max(dot(n,light),0.0);
            float rim=pow(1.0-max(dot(n,v),0.0),3.2);
            float spec=pow(max(dot(n,normalize(light+v)),0.0),48.0);
            float ao=occlusion(p,n);
            vec3 q=localPoint(p);
            float inner=(1.0-smoothstep(.006,.04,abs(length(q-CAVITY_CENTER)-cavityRadius())))*smoothstep(.15,.8,uMorph);
            vec3 albedo=mix(vec3(.66,.76,.61),vec3(.16,.37,.29),inner*.6);
            float strata=.5+.5*sin(q.y*34.0+q.x*4.0);
            albedo*=.975+.025*strata;
            color=albedo*(.18+.82*diffuse+.13*max(dot(n,fill),0.0))*ao;
            color+=vec3(.95,.92,.73)*spec*.55;
            color+=vec3(.15,.32,.27)*rim*.4*ao;
          }
        }
        color=color/(1.0+color);
        color=pow(max(color,vec3(0.0)),vec3(1.0/2.2));
        color+=(hash(gl_FragCoord.xy)-.5)/255.0;
        outColor=vec4(color,1.0);
      }`;
      
      export function mountSDF(root) {
        root.__intervalCleanup?.();
        const $ = selector => root.querySelector(selector);
        const view = $('.iv-window'), fallback = $('.iv-fallback');
        const buttons = [...root.querySelectorAll('[data-state]')];
        const yaw = $('[data-yaw]'), tilt = $('[data-tilt]');
        const motion = $('[data-motion]'), help = $('[data-help]');
        const copy = $('[data-copy]'), live = $('[data-live]');
        const reduced = matchMedia('(prefers-reduced-motion: reduce)');
        const compact = matchMedia('(max-width: 700px)').matches;
        const events = new AbortController();
        const on = (target, name, fn) => target.addEventListener(name, fn, { signal: events.signal });
        let disposed = false, gpu = false, failed = false;
        let selected = 0, committed = -1, paused = false;
        let inView = true, suspended = false, raf = 0, previous = 0, clock = 0;
        let gl = null, canvas = null, program = null, vao = null;
        let shaders = [], uniforms = {}, resizeObserver = null, intersectionObserver = null;
        let sway = 0, cameraDistance = BOUND_RADIUS * 6;
        const current = { morph: MODES[0].morph, zoom: MODES[0].zoom, yaw: -20 * Math.PI / 180, tilt: 12 * Math.PI / 180 };
        yaw.value = '-20'; tilt.value = '12';
        root.dataset.mode = '0'; root.dataset.pending = 'false';
        fallback.hidden = false;
      
        function commit(index, announce = true) {
          committed = index;
          const mode = MODES[index];
          $('[data-title]').textContent = mode.title;
          $('[data-description]').textContent = mode.text;
          $('[data-view-label]').textContent = mode.label;
          view.setAttribute('aria-label', mode.label + '。' + mode.text + (gpu ? '' : ' 静的な概念図。'));
          root.dataset.pending = 'false';
          copy.setAttribute('aria-busy', 'false');
          if (announce) live.textContent = mode.label + '。' + (gpu ? mode.title : '静的な概念図を表示しています。');
        }
      
        function controls() {
          buttons.forEach((button, index) => {
            button.disabled = false;
            button.setAttribute('aria-pressed', String(index === selected));
          });
          yaw.disabled = tilt.disabled = !gpu || selected === 0;
          motion.disabled = !gpu || selected !== 0 || reduced.matches;
          motion.setAttribute('aria-pressed', String(paused));
          motion.textContent = reduced.matches ? '動きを抑える設定を適用中' : paused ? '自動揺動を再開' : '自動揺動を停止';
          $('[data-yaw-output]').textContent = Number(yaw.value) + '°';
          $('[data-tilt-output]').textContent = Number(tilt.value) + '°';
          yaw.setAttribute('aria-valuetext', Number(yaw.value) + '度');
          tilt.setAttribute('aria-valuetext', Number(tilt.value) + '度');
          $('[data-renderer]').textContent = gpu ? 'LIVE / SDF' : '静的図版 / 概念図';
          help.textContent = !gpu ? '静的な概念図です。状態の比較のみ利用できます。' : selected === 0 ? '「観察」で角度を操作できます。自動揺動は停止可能です。' : 'スライダーで回転。フォーカス後は矢印キーでも操作できます。';
        }
      
        function cancel() {
          if (raf) cancelAnimationFrame(raf);
          raf = 0; previous = 0;
        }
        function wake() {
          if (!disposed && gpu && inView && !suspended && !document.hidden && !raf) raf = requestAnimationFrame(frame);
        }
        function targetValues() {
          return {
            morph: MODES[selected].morph, zoom: MODES[selected].zoom,
            yaw: (selected === 0 ? -20 : Number(yaw.value)) * Math.PI / 180,
            tilt: (selected === 0 ? 12 : Number(tilt.value)) * Math.PI / 180
          };
        }
        function choose(index) {
          selected = index;
          root.dataset.mode = String(index);
          controls();
          if (!gpu) { commit(index); return; }
          const pending = index !== committed;
          root.dataset.pending = String(pending);
          copy.setAttribute('aria-busy', String(pending));
          wake();
        }
      
        function releaseGPU() {
          const ctx = gl;
          gl = null;
          if (ctx) {
            shaders.forEach(shader => ctx.deleteShader(shader));
            if (vao) ctx.deleteVertexArray(vao);
            if (program) ctx.deleteProgram(program);
            if (!ctx.isContextLost()) ctx.getExtension('WEBGL_lose_context')?.loseContext();
          }
          shaders = []; program = null; vao = null; uniforms = {};
          canvas?.remove(); canvas = null;
        }
        function useFallback(error) {
          if (disposed || failed) return;
          failed = true; gpu = false; cancel();
          resizeObserver?.disconnect(); intersectionObserver?.disconnect();
          releaseGPU(); fallback.hidden = false;
          controls(); commit(selected);
          if (error) console.warn('INTERVAL: 静的表示へ切り替えました。', error);
        }
      
        function resize() {
          if (!gl || !canvas || disposed) return;
          const box = view.getBoundingClientRect();
          const w = Math.max(1, box.width), h = Math.max(1, box.height);
          const cap = compact ? CONFIG.mobileDpr : CONFIG.dpr;
          const ratio = Math.min(window.devicePixelRatio || 1, cap, Math.sqrt(CONFIG.maxPixels / (w * h)));
          const width = Math.max(1, Math.floor(w * ratio));
          const height = Math.max(1, Math.floor(h * ratio));
          if (canvas.width !== width || canvas.height !== height) {
            canvas.width = width; canvas.height = height;
          }
          const shortBuffer = Math.min(width, height);
          const padX = Math.min(CONFIG.framePadding, w * 0.12);
          const padY = Math.min(CONFIG.framePadding, h * 0.12);
          // Match the shader's actual buffer aspect ratio while expressing
          // the reserved margin in CSS pixels. Labels are outside this view.
          const safeX = (width / shortBuffer) * (1 - 2 * padX / w);
          const safeY = (height / shortBuffer) * (1 - 2 * padY / h);
          const safeExtent = Math.min(safeX, safeY);
          // Perspective tangent radius of a sphere:
          // f*z*R/sqrt(D*D-R*R). Fit MAX_ZOOM, not only the idle state.
          cameraDistance = BOUND_RADIUS * Math.sqrt(1 + (CONFIG.focal * MAX_ZOOM / safeExtent) ** 2);
          gl.viewport(0, 0, width, height);
          wake();
        }
      
        function draw() {
          gl.useProgram(program); gl.bindVertexArray(vao);
          gl.uniform2f(uniforms.uResolution, canvas.width, canvas.height);
          gl.uniform1f(uniforms.uMorph, current.morph);
          gl.uniform1f(uniforms.uZoom, current.zoom);
          gl.uniform1f(uniforms.uCameraDistance, cameraDistance);
          gl.uniform1f(uniforms.uYaw, current.yaw + Math.sin(clock) * sway);
          gl.uniform1f(uniforms.uTilt, current.tilt + Math.sin(clock * .73) * sway * .4);
          gl.drawArrays(gl.TRIANGLES, 0, 3);
        }
      
        function frame(now) {
          raf = 0;
          if (disposed || !gpu || !inView || suspended || document.hidden) { previous = 0; return; }
          if (!root.isConnected) { cleanup(); return; }
          const dt = previous ? Math.min((now - previous) / 1000, .05) : 1 / 60;
          previous = now;
          const auto = selected === 0 && !paused && !reduced.matches;
          if (auto) clock += dt * CONFIG.idleSpeed;
          const k = reduced.matches ? 1 : 1 - Math.exp(-dt / CONFIG.easeSeconds);
          const target = targetValues();
          let unsettled = false;
          for (const key of Object.keys(current)) {
            current[key] += (target[key] - current[key]) * k;
            if (Math.abs(target[key] - current[key]) < .0006) current[key] = target[key];
            else unsettled = true;
          }
          const targetSway = auto ? CONFIG.idleAmplitude : 0;
          sway += (targetSway - sway) * k;
          if (Math.abs(targetSway - sway) < .0003) sway = targetSway;
          try { draw(); } catch (error) { useFallback(error); return; }
          // Ongoing angle input must not indefinitely postpone state copy.
          const compositionSettled = current.morph === target.morph && current.zoom === target.zoom;
          if (compositionSettled && committed !== selected) commit(selected);
          if (auto || unsettled || sway !== targetSway) wake(); else previous = 0;
        }
      
        function compile(type, source) {
          const shader = gl.createShader(type);
          if (!shader) throw new Error('Shader allocation failed');
          shaders.push(shader);
          gl.shaderSource(shader, source); gl.compileShader(shader);
          if (!gl.getShaderParameter(shader, gl.COMPILE_STATUS)) throw new Error(gl.getShaderInfoLog(shader) || 'Shader compilation failed');
          return shader;
        }
      
        function cleanup() {
          if (disposed) return;
          disposed = true; gpu = false; cancel();
          events.abort(); resizeObserver?.disconnect(); intersectionObserver?.disconnect();
          releaseGPU(); fallback.hidden = false;
          selected = 0; paused = false; yaw.value = '-20'; tilt.value = '12';
          root.dataset.mode = '0';
          controls(); commit(0, false); live.textContent = '';
          buttons.forEach(button => { button.disabled = true; });
          if (root.__intervalCleanup === cleanup) delete root.__intervalCleanup;
        }
      
        root.__intervalCleanup = cleanup;
        buttons.forEach((button, index) => on(button, 'click', () => choose(index)));
        [yaw, tilt].forEach(input => on(input, 'input', () => { controls(); wake(); }));
        on(motion, 'click', () => { paused = !paused; controls(); wake(); });
        on(reduced, 'change', () => { controls(); wake(); });
        on(document, 'visibilitychange', () => {
          if (document.hidden) cancel(); else { resize(); wake(); }
        });
        on(window, 'resize', resize);
        on(window, 'pagehide', event => {
          if (event.persisted) { suspended = true; cancel(); } else cleanup();
        });
        on(window, 'pageshow', event => {
          if (event.persisted) { suspended = false; resize(); wake(); }
        });
        controls(); commit(0, false);
      
        try {
          if (!(CONFIG.boundMargin / Math.sqrt(3) > CONFIG.hitEpsilon * 2)) {
            throw new Error('Boundary margin is too small for the hit tolerance');
          }
          canvas = document.createElement('canvas');
          canvas.className = 'iv-canvas'; canvas.hidden = true;
          canvas.setAttribute('aria-hidden', 'true');
          view.prepend(canvas);
          on(canvas, 'webglcontextlost', event => {
            event.preventDefault(); useFallback(new Error('WebGL context lost'));
          });
          gl = canvas.getContext('webgl2', {
            alpha: false, antialias: false, depth: false, stencil: false,
            preserveDrawingBuffer: false, powerPreference: 'low-power'
          });
          if (!gl) throw new Error('WebGL 2 unavailable');
          const fragment = FRAGMENT.replace('__STEPS__', String(compact ? CONFIG.mobileSteps : CONFIG.steps));
          const vs = compile(gl.VERTEX_SHADER, VERTEX);
          const fs = compile(gl.FRAGMENT_SHADER, fragment);
          program = gl.createProgram();
          if (!program) throw new Error('Program allocation failed');
          gl.attachShader(program, vs); gl.attachShader(program, fs); gl.linkProgram(program);
          if (!gl.getProgramParameter(program, gl.LINK_STATUS)) throw new Error(gl.getProgramInfoLog(program) || 'Program link failed');
          shaders.forEach(shader => { gl.detachShader(program, shader); gl.deleteShader(shader); });
          shaders = [];
          vao = gl.createVertexArray();
          if (!vao) throw new Error('VAO allocation failed');
          for (const name of ['uResolution', 'uMorph', 'uYaw', 'uTilt', 'uZoom', 'uCameraDistance']) {
            uniforms[name] = gl.getUniformLocation(program, name);
            if (uniforms[name] === null) throw new Error('Missing uniform: ' + name);
          }
          gl.disable(gl.DEPTH_TEST); gl.disable(gl.BLEND);
          resize(); draw();
          if (gl.isContextLost() || gl.getError() !== gl.NO_ERROR) throw new Error('Initial draw failed');
          gpu = true; canvas.hidden = false; fallback.hidden = true;
          controls(); commit(0, false);
          if ('ResizeObserver' in window) {
            resizeObserver = new ResizeObserver(resize); resizeObserver.observe(view);
          }
          if ('IntersectionObserver' in window) {
            intersectionObserver = new IntersectionObserver(entries => {
              inView = entries[0].isIntersecting;
              if (inView) wake(); else cancel();
            }, { threshold: 0 });
            intersectionObserver.observe(view);
          }
          wake();
        } catch (error) { useFallback(error); }
        return cleanup;
      }
      
      const stage = document.querySelector('.daily-stage');
      if (stage) mountSDF(stage);
      
---

# Day 059 — WebGLで作る、余白を彫り込むSDFコンポジションHero

> **Reference study:** [The New WebGL Award Moniker — CSSDA & Tool.](https://www.cssdesignawards.com/blog/the-new-webgl-award-moniker-by-cssda-and-tool/282/) / CSS Design Awards — editorial feature  
> **主軸:** WebGL / **品質レビュー:** 88/100

静かな待機から観察・明示的な変化へ進む強弱と、他サイトへの組み込みを意識した設計を参考にしています。原作のSDF採用は未確認です。本作では独自の角丸立体と球状切削をWebGL 2の距離場で構築し、保守的な包囲球と最大倍率を含む画角フィットを実装。ブランド・バッジ・素材・レイアウトは複製していません。

# Day 059 / 365 — WebGL / SDF composition

公開日：2026-11-30

## 参考にした表現

参考元はCSS Design Awardsの編集記事「The New WebGL Award Moniker — CSSDA & Tool.」です。2016年5月26日掲載のWebGLエレメント紹介であり、バッジ自体の受賞を意味するものではありません。

研究対象は、静かな待機から観察、意図的な変化へ進むインタラクションの強弱です。他サイトへの組み込み、軽量配信、控えめな動作という設計姿勢も参考にしました。記事内の性能説明を、本実装の実測値として扱うことはしません。

原作のSDF採用は確認されていません。本作では独自の実装として距離場の合成とレイマーチングを選び、ブランド、バッジ形状、コピー、画像、レイアウトは複製していません。

## 完成形

**INTERVAL / 余白を、彫る。** は、一つの彫刻を三つの状態で読み解く造形観察室です。

- **静置**：球、角丸ボックス、八面体をつないだ形が、ごく小さく揺動する。
- **観察**：揺動を収め、安全な画角の中で拡大。水平角・垂直角を操作する。
- **穿孔**：球状の空間を差し引き、外形と内壁の関係を見せる。

状態選択は、形状、相対倍率、説明文に接続しています。主役のWebGLは装飾ではなく、選んだ状態を理解するための表示です。

情報階層は「造形」「状態と操作」「補足」の三段階に整理しました。操作案内と本文は14px、補足は原則12px。画面内ラベルはCanvasに重ねず、展示面の上下に通常フローで配置しています。文字拡大でラベルが折り返されても、描画領域と重ならない構成です。

## 実装設計

依存ライブラリを使わないWebGL 2とES moduleです。HTMLとCSSを配置し、JavaScriptを`type="module"`で読み込んでください。末尾の自動マウントを使う場合はHTMLの後に配置します。SPAでは`mountSDF(root)`が返すcleanup関数をアンマウント時に実行してください。

状態変更は明示的なボタン操作だけで発生します。選択表示は即時更新し、形状と倍率の補間が収束した段階で説明文を確定します。角度スライダーを操作し続けても説明確定を妨げないよう、造形の収束と視点の収束を分けています。連続選択は現在値から新しい目標へ向かうため、途中状態から跳ね戻りません。History APIやスクロール境界による切り替えは使用しません。

視点操作には標準のrange inputを使用します。ポインターに加え、フォーカス後の矢印キーでも操作できます。Canvas上のドラッグを要求せず、ページスクロールや標準のピンチズームを妨げません。

### 包囲球を形状から計算する

以前の固定半径では、偏心した八面体の頂点とsmooth unionの膨張を包含できませんでした。今回は形状パラメータを`SHAPE`へ集約し、GLSL定数とCPU側の境界計算を同じ値から生成します。

角丸ボックスの包囲半径は`length(boxHalf) + round`、球は`length(sphereCenter) + sphereRadius`です。最初のsmooth unionは最小値から最大`k₁ / 4`だけ距離を下げるため、第一合成の半径は次になります。

`R₁ = max(Rbox, Rsphere) + k₁ / 4`

八面体の距離境界は`(L1(o) − size) / √3`です。回転は長さを保存するため、偏心を含む半径は`Roct = length(octCenter) + octSize`で保守的に囲めます。ただし、この場の半径方向の下界勾配は`1 / √3`なので、第二smooth unionの膨張を単純な`k₂ / 4`として扱ってはいけません。

`R = max(R₁, Roct) + √3 × k₂ / 4 + boundMargin`

初期値では約**2.032**です。球の差分は形状を増やさないため、切削後も同じ境界を使えます。全体の水平・垂直回転も原点まわりの剛体回転なので、この包囲球は全操作角度で共通です。将来、ドメイン変形や追加プリミティブを導入する場合は、この導出も更新してください。

### 最大倍率を含めて画角をフィットする

描画領域のCSS寸法から、左右・上下の安全余白を引いた短辺基準の表示範囲`s`を求めます。包囲球の投影半径は、焦点係数`f`、相対倍率`z`、カメラ距離`D`に対して次の値です。

`projectedRadius = f × z × R / sqrt(D² − R²)`

三状態の最大相対倍率`zmax`を使って、カメラ距離を計算します。

`D = R × sqrt(1 + (f × zmax / s)²)`

このため、観察状態の1.15倍も安全な基準に対する相対値です。Canvasが縦長になっても、横長になっても、全操作角度で包囲球が予約した表示範囲に入る設計です。ラベルは描画領域の外側にあり、この内部余白とは別に高さを確保します。GPU解像度の丸めについても、実際の描画バッファ比率を計算へ反映しています。

## シェーダー/レンダリング

全面三角形のフラグメントシェーダーで以下を実行します。

1. 角丸ボックスと偏心した球をsmooth unionで接続。
2. 回転・偏心させた八面体の距離境界をさらに合成。
3. 球の差分で開口と内壁を形成。
4. 導出した包囲球とレイが交差する区間だけを探索。
5. 距離場の中心差分から法線を推定。
6. 拡散光、控えめな鏡面光、縁の反射、3サンプルの遮蔽を合成。

八面体は厳密なユークリッド距離ではなく、保守的な距離境界です。マーチには安全係数を掛け、数値誤差などで負側へ跨いだ場合は直前の正側との区間を二分して表面を求めます。負の距離をそのまま包囲球上の表面として扱う実装にはしていません。

素材の細い帯は解析的な色変化です。床付近の影もスクリーン空間の楕円による接地表現であり、レイトレースした床影ではありません。外部画像、動画、3Dモデルは不要です。

## 実務での使いどころ

素材研究のHero、加工前後の比較、ブランドの「足す／引く」を伝えるキャンペーン、製造工程の導入に転用できます。

実在製品の寸法精度を伝える用途では、この抽象彫刻をそのまま製品モデルの代わりにしないでください。三状態を情報階層へ転用する場合も、形の変化だけに意味を依存させず、状態名と説明を併置します。

## 調整パラメータ

| パラメータ | 役割 |
| --- | --- |
| `SHAPE` | プリミティブの寸法、偏心、合成幅、切削位置。GLSLと包囲球の共通入力 |
| `CONFIG.boundMargin` | 境界の追加余裕。初期値0.025 |
| `CONFIG.framePadding` | 描画領域内の余白。初期値24 CSS px。極小領域では辺の12%を上限とする |
| `CONFIG.focal` | 投影の焦点係数。初期値2.8 |
| `MODES[].zoom` | 安全なカメラ配置に対する相対倍率。1.00 / 1.15 / 1.08 |
| `CONFIG.dpr` / `mobileDpr` | 描画密度の上限。1.5 / 1.25 |
| `CONFIG.maxPixels` | 描画バッファ上限。1,100,000ピクセル |
| `CONFIG.steps` / `mobileSteps` | 最大探索回数。112 / 88 |
| `CONFIG.easeSeconds` | 指数追従の時定数。0.18秒。遷移全体の固定所要時間ではない |
| `CONFIG.idleAmplitude` / `idleSpeed` | 待機揺動の幅と速度 |
| `CONFIG.hitEpsilon` / `stepSafety` | 到達判定と安全係数。0.0018 / 0.72 |

モバイル品質プリセットは起動時に選択します。その後のリサイズでは、プリセットを維持したまま描画寸法とカメラ距離を再計算します。包囲球の安全余裕が到達判定に対して不足する設定は、起動時に静的表示へ退避させます。

## パフォーマンスとアクセシビリティ

観察・穿孔では補間が収束するとRAFを停止します。静置の自動揺動には停止ボタンを設けています。画面外、非表示タブ、BFCache退避中も描画を止め、復帰時の時間差を制限します。

`prefers-reduced-motion`では自動揺動と時間補間を無効にし、明示操作の結果を即時描画します。実行中の設定変更にも追従します。

WebGL 2非対応、コンパイル・リンク失敗、初回描画エラー、コンテキスト喪失ではSVGの概念図へ退避します。GPU画像と同一の静止画ではないことを明記し、利用できない角度操作は無効にします。状態比較は静的表示でも利用できます。`hidden`には強制非表示ルールを指定し、CanvasとSVGの二重表示を防ぎます。

cleanupではRAF、イベント、ResizeObserver、IntersectionObserver、プログラム、シェーダー、VAO、Canvasを破棄します。再マウントは前のインスタンスを破棄し、状態を初期化します。

ブラウザ・実機・性能検証は未実施です。境界と画角は数式で設計していますが、実描画の確認に代わるものではありません。組み込み前に以下を確認してください。

- Safari / Chrome / Firefoxでのコンパイルと、88／112ステップでの稜線・内壁の収束品質。
- 全状態で水平角・垂直角を両端まで操作し、縦長・横長の双方で形状と余白が維持されること。
- iOS / Android実機でのフレーム時間、発熱、輪郭のエイリアシング。
- 320px幅、文字200%拡大、キーボードのみでの操作と読み上げ。
- 連続した状態選択時の補間速度、説明確定、角度操作との併用。
- reduced-motionの実行中変更、タブ復帰、BFCache復帰。
- WebGL無効化・コンテキスト喪失時の排他的表示と操作案内。
- SPAでの反復マウント・破棄後にRAF、イベント、GPUリソースが残留しないこと。
