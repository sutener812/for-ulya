# for-ulya
lovelovelove
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>bloom.py — 3D volumetric red heart</title>
  <style>
    /* Reset and full-viewport dark canvas layout */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      width: 100%;
      height: 100%;
      background: #050508;
      overflow: hidden;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
      cursor: pointer;
      user-select: none;
      -webkit-tap-highlight-color: transparent;
    }

    canvas {
      display: block;
      width: 100vw;
      height: 100vh;
    }

    /* Compact non-interactive macOS-style floating code card */
    .code-card {
      position: fixed;
      left: 50%;
      bottom: 18px;
      transform: translateX(-50%);
      width: min(500px, calc(100vw - 28px));
      background: rgba(14, 12, 18, 0.88);
      border: 1px solid rgba(255, 70, 95, 0.2);
      border-radius: 12px;
      box-shadow: 0 18px 48px rgba(0, 0, 0, 0.72), 0 0 24px rgba(200, 16, 46, 0.14);
      backdrop-filter: blur(10px);
      -webkit-backdrop-filter: blur(10px);
      pointer-events: none;
      overflow: hidden;
    }

    .code-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 8px 14px;
      background: rgba(255, 255, 255, 0.03);
      border-bottom: 1px solid rgba(255, 70, 95, 0.12);
      font-size: 11px;
      color: rgba(255, 200, 210, 0.68);
    }

    .dots {
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
    }

    .dot.red { background: #ff5f56; }
    .dot.yellow { background: #ffbd2e; }
    .dot.green { background: #27c93f; }

    .hint {
      color: rgba(255, 130, 150, 0.75);
      letter-spacing: 0.03em;
    }

    pre {
      padding: 11px 16px 13px;
      font-size: 11.5px;
      line-height: 1.5;
      color: #f3dce0;
      white-space: pre-wrap;
      word-break: break-word;
    }

    .kw { color: #ff3b5c; font-weight: 600; }
    .fn { color: #ff7a90; }
    .num { color: #ffb3bf; }
    .str { color: #ffe0e6; }
    .cm { color: rgba(255, 145, 165, 0.48); }
  </style>
</head>
<body>
  <canvas id="scene"></canvas>

  <div class="code-card" aria-hidden="true">
    <div class="code-header">
      <div class="dots">
        <span class="dot red"></span>
        <span class="dot yellow"></span>
        <span class="dot green"></span>
        <span style="margin-left: 6px;">bloom.py — main()</span>
      </div>
      <span class="hint">клик для повтора</span>
    </div>
    <pre><span class="kw">def</span> <span class="fn">render_heart</span>(t, yaw, hit):
    <span class="kw">if</span> hit: <span class="kw">return</span> <span class="fn">explode_3d</span>(bits=<span class="str">"01"</span>, drag=<span class="num">0.35</span>)
    <span class="fn">shed</span>(rate=<span class="num">1..7</span>) <span class="cm"># falling crimson digits</span>
    <span class="fn">glow</span>(mode=<span class="str">"screen"</span>, blur=<span class="num">11</span>)</pre>
  </div>

  <script>
    (function () {
      "use strict";

      const canvas = document.getElementById("scene");
      const ctx = canvas.getContext("2d");

      // Downscaled offscreen canvas for soft red neon bloom
      const glowCanvas = document.createElement("canvas");
      const glowCtx = glowCanvas.getContext("2d");

      let W = 0;
      let H = 0;
      let dpr = 1;
      const GLOW_SCALE = 3;

      function resize() {
        dpr = Math.min(window.devicePixelRatio || 1, 2);
        W = window.innerWidth;
        H = window.innerHeight;

        canvas.width = Math.max(1, Math.floor(W * dpr));
        canvas.height = Math.max(1, Math.floor(H * dpr));
        ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

        glowCanvas.width = Math.max(1, Math.floor(W / GLOW_SCALE));
        glowCanvas.height = Math.max(1, Math.floor(H / GLOW_SCALE));
        glowCtx.setTransform(1 / GLOW_SCALE, 0, 0, 1 / GLOW_SCALE, 0, 0);
      }

      window.addEventListener("resize", resize);
      resize();

      // Timeline constants (seconds)
      const T_ARROW_START = 6.5;
      const T_HIT = 8.6;       // 2.1s smooth diagonal arrow flight
      const T_LOOP = 14.0;     // Full cycle duration

      // Key light direction (normalized)
      const L = (function () {
        const lx = -0.45, ly = -0.58, lz = 0.68;
        const len = Math.hypot(lx, ly, lz);
        return { x: lx / len, y: ly / len, z: lz / len };
      })();

      // Parametric 3D volumetric heart geometry
      const heartPoints = [];
      function buildHeartPoints() {
        heartPoints.length = 0;
        const uSteps = 56;
        const vSteps = 26;
        const layers = [
          { scale: 1.0, uStep: 1, vStep: 1, isOuter: true },
          { scale: 0.76, uStep: 2, vStep: 2, isOuter: false }
        ];

        for (const layer of layers) {
          for (let iu = 0; iu < uSteps; iu += layer.uStep) {
            const u = (iu / uSteps) * Math.PI * 2;
            const sinU = Math.sin(u);
            const cosU = Math.cos(u);

            const hx = 16 * Math.pow(sinU, 3);
            const hy = -(
              13 * cosU -
              5 * Math.cos(2 * u) -
              2 * Math.cos(3 * u) -
              Math.cos(4 * u)
            );

            for (let iv = 1; iv < vSteps; iv += layer.vStep) {
              const v = (iv / vSteps) * Math.PI;
              const sinV = Math.sin(v);
              const cosV = Math.cos(v);

              const zThickness = 6.8 * Math.pow(sinV, 0.92);
              const x = hx * sinV * layer.scale;
              const y = hy * sinV * layer.scale;
              const z = zThickness * cosV * layer.scale;

              // Outward surface normal approximation
              const nxRaw = x * 0.09;
              const nyRaw = y * 0.09;
              const nzRaw = cosV * 1.15;
              const nLen = Math.hypot(nxRaw, nyRaw, nzRaw) || 1;

              heartPoints.push({
                x,
                y,
                z,
                nx: nxRaw / nLen,
                ny: nyRaw / nLen,
                nz: nzRaw / nLen,
                bit: Math.random() > 0.45 ? "1" : "0",
                isOuter: layer.isOuter,
                phase: Math.random() * Math.PI * 2,
                u,
                v,
                detached: false
              });
            }
          }
        }
      }
      buildHeartPoints();

      // Subtle floating crimson background digits
      const bgBits = [];
      function buildBgBits() {
        bgBits.length = 0;
        for (let i = 0; i < 40; i++) {
          bgBits.push({
            x: Math.random() * W,
            y: Math.random() * H,
            speed: 12 + Math.random() * 24,
            bit: Math.random() > 0.5 ? "1" : "0",
            alpha: 0.03 + Math.random() * 0.07
          });
        }
      }
      buildBgBits();
      window.addEventListener("resize", buildBgBits);

      // 3D rotation helper (Y-axis yaw + subtle X-axis tilt)
      function rotate3D(px, py, pz, yaw, tilt) {
        const cy = Math.cos(yaw);
        const sy = Math.sin(yaw);
        const x1 = px * cy + pz * sy;
        const z1 = -px * sy + pz * cy;

        const cx = Math.cos(tilt);
        const sx = Math.sin(tilt);
        const y2 = py * cx - z1 * sx;
        const z2 = py * sx + z1 * cx;

        return { x: x1, y: y2, z: z2 };
      }

      // Rich crimson/ruby/scarlet shading with fiery white-red highlights
      function getCrimsonColor(bit, diffuse, rim, spec, wave, depthNorm, t) {
        const isOne = bit === "1";
        // Stay strictly inside ruby/carmine/scarlet red hue band (348..8 deg)
        const baseHue = isOne ? 357 : 349;
        const hueShift = Math.sin(t * 1.4 + wave * 2.1) * 7 + spec * 9;
        const hue = (baseHue + hueShift + 360) % 360;

        // Higher highlights desaturate slightly toward fiery white-red
        const sat = isOne
          ? Math.max(38, 96 - spec * 58)
          : Math.max(55, 92 - spec * 38);

        const baseLight = isOne ? 25 : 15;
        const light = Math.min(
          97,
          baseLight +
            diffuse * (isOne ? 34 : 25) +
            rim * 30 +
            spec * 50 +
            wave * 11 +
            depthNorm * 8
        );

        return `hsl(${hue.toFixed(1)}, ${sat.toFixed(1)}%, ${light.toFixed(1)}%)`;
      }

      // Animation state
      let startTime = performance.now();
      let lastTime = startTime;
      let prevCycleT = 0;

      let exploded = false;
      let shock = 0;
      let flash = 0;
      let shedAccumulator = 0;
      let currentShedRate = 1 + Math.random() * 6; // 1..7 digits per second
      let fallingParticles = [];
      let explosionParticles = [];

      // Strict clean reset for replay click and loop wrap
      function resetState() {
        exploded = false;
        shock = 0;
        flash = 0;
        shedAccumulator = 0;
        currentShedRate = 1 + Math.random() * 6;
        fallingParticles.length = 0;
        explosionParticles.length = 0;

        for (let i = 0; i < heartPoints.length; i++) {
          heartPoints[i].detached = false;
        }
      }

      // Detach one random active digit from the rotating 3D heart
      function detachOneDigit(yaw, tilt, pulse, cx, cy, baseScale, fov) {
        const candidates = [];
        for (let i = 0; i < heartPoints.length; i++) {
          if (!heartPoints[i].detached) {
            candidates.push(i);
          }
        }
        if (candidates.length === 0) return;

        const chosenIndex = candidates[Math.floor(Math.random() * candidates.length)];
        const pt = heartPoints[chosenIndex];
        pt.detached = true;

        const rp = rotate3D(pt.x * pulse, pt.y * pulse, pt.z * pulse, yaw, tilt);
        fallingParticles.push({
          x: rp.x,
          y: rp.y,
          z: rp.z,
          vx: (Math.random() - 0.5) * 4.2,
          vy: 1.6 + Math.random() * 2.4,
          vz: (Math.random() - 0.5) * 2.8,
          bit: pt.bit,
          alpha: 1,
          life: 2.0 + Math.random() * 1.5,
          phase: pt.phase,
          cx,
          cy,
          baseScale,
          fov
        });
      }

      // Explode all remaining non-detached digits in 3D space
      function triggerExplosion(yaw, tilt, pulse, cx, cy, baseScale, fov) {
        explosionParticles.length = 0;
        for (let i = 0; i < heartPoints.length; i++) {
          const pt = heartPoints[i];
          if (pt.detached) continue;

          const rp = rotate3D(pt.x * pulse, pt.y * pulse, pt.z * pulse, yaw, tilt);
          const len = Math.hypot(rp.x, rp.y, rp.z) || 1;
          const speed = 10 + Math.random() * 25;

          explosionParticles.push({
            x: rp.x,
            y: rp.y,
            z: rp.z,
            vx: (rp.x / len) * speed + (Math.random() - 0.5) * 11,
            vy: (rp.y / len) * speed - (3.5 + Math.random() * 7.5),
            vz: (rp.z / len) * speed + (Math.random() - 0.5) * 13,
            bit: pt.bit,
            alpha: 1,
            life: 1.6 + Math.random() * 1.7,
            phase: pt.phase,
            cx,
            cy,
            baseScale,
            fov
          });
        }
      }

      // Draw sleek glowing red/white diagonal arrow
      function drawArrow(target, x, y, angle, alpha) {
        if (alpha <= 0.01) return;
        target.save();
        target.translate(x, y);
        target.rotate(angle);
        target.globalAlpha = alpha;

        // Luminous trailing streak
        const trail = target.createLinearGradient(-155, 0, 12, 0);
        trail.addColorStop(0, "rgba(255, 24, 52, 0)");
        trail.addColorStop(0.65, "rgba(255, 52, 78, 0.55)");
        trail.addColorStop(1, "rgba(255, 238, 240, 0.98)");
        target.strokeStyle = trail;
        target.lineWidth = 3.5;
        target.beginPath();
        target.moveTo(-155, 0);
        target.lineTo(12, 0);
        target.stroke();

        // White-hot core shaft
        target.strokeStyle = "#fff5f6";
        target.lineWidth = 2.4;
        target.beginPath();
        target.moveTo(-64, 0);
        target.lineTo(12, 0);
        target.stroke();

        // Crisp scarlet arrowhead
        target.fillStyle = "#ff1f3b";
        target.beginPath();
        target.moveTo(30, 0);
        target.lineTo(7, -10);
        target.lineTo(12, 0);
        target.lineTo(7, 10);
        target.closePath();
        target.fill();

        // Glowing fletching
        target.fillStyle = "#ff5c72";
        target.beginPath();
        target.moveTo(-64, 0);
        target.lineTo(-82, -10);
        target.lineTo(-56, 0);
        target.lineTo(-82, 10);
        target.closePath();
        target.fill();

        target.restore();
      }

      // Main 60fps animation loop
      function frame(now) {
        try {
          const dt = Math.min(0.05, Math.max(0.001, (now - lastTime) / 1000));
          lastTime = now;

          const elapsed = (now - startTime) / 1000;
          const t = elapsed % T_LOOP;

          // Strictly reset all state when loop wraps back to 0
          if (t < prevCycleT) {
            resetState();
          }
          prevCycleT = t;

          // Clear main and bloom canvases
          ctx.fillStyle = "#050508";
          ctx.fillRect(0, 0, W, H);
          glowCtx.clearRect(0, 0, W, H);

          // Draw subtle floating crimson background bits
          ctx.save();
          ctx.font = "11px monospace";
          for (let i = 0; i < bgBits.length; i++) {
            const b = bgBits[i];
            b.y -= b.speed * dt;
            if (b.y < -16) {
              b.y = H + 16;
              b.x = Math.random() * W;
            }
            ctx.fillStyle = `rgba(225, 28, 56, ${b.alpha})`;
            ctx.fillText(b.bit, b.x, b.y);
          }
          ctx.restore();

          const cx = W * 0.5;
          const cy = H * 0.43;
          const baseScale = Math.min(W, H) * 0.0175;
          const fov = 560;

          // Smooth Y-axis rotation, subtle tilt, and heartbeat pulse
          const yaw = t * 1.12;
          const tilt = Math.sin(t * 0.78) * 0.16 - 0.08;
          const pulse = 1 + Math.pow(Math.max(0, Math.sin(t * 3.5)), 6) * 0.055;
          const appear = Math.min(1, t / 1.2);

          // 1) Rotating 3D volumetric heart & surface shedding before arrow impact
          if (!exploded) {
            if (appear >= 0.85 && t < T_HIT) {
              shedAccumulator += dt * currentShedRate;
              while (shedAccumulator >= 1) {
                shedAccumulator -= 1;
                detachOneDigit(yaw, tilt, pulse, cx, cy, baseScale, fov);
                currentShedRate = 1 + Math.random() * 6;
              }
            }

            const projected = [];
            for (let i = 0; i < heartPoints.length; i++) {
              const pt = heartPoints[i];
              if (pt.detached) continue;

              const rp = rotate3D(pt.x * pulse, pt.y * pulse, pt.z * pulse, yaw, tilt);
              const rn = rotate3D(pt.nx, pt.ny, pt.nz, yaw, tilt);

              const denom = Math.max(120, fov - rp.z * baseScale * 0.9);
              const persp = fov / denom;
              const sx = cx + rp.x * baseScale * persp;
              const sy = cy + rp.y * baseScale * persp;

              // Diffuse + rim + Blinn-Phong specular highlight
              const diffuse = Math.max(0, rn.x * L.x + rn.y * L.y + rn.z * L.z);
              const rim = Math.pow(1 - Math.max(0, rn.z), 2.3);
              const hx = L.x;
              const hy = L.y;
              const hz = L.z + 1;
              const hLen = Math.hypot(hx, hy, hz) || 1;
              const specDot = Math.max(0, (rn.x * hx + rn.y * hy + rn.z * hz) / hLen);
              const spec = Math.pow(specDot, 10);

              const wave = Math.max(0, Math.sin(pt.u * 2 + pt.v * 1.6 - t * 4.2));
              const depthNorm = Math.max(0, Math.min(1, (rp.z + 10) / 20));

              projected.push({
                sx,
                sy,
                z: rp.z,
                persp,
                bit: pt.bit,
                isOuter: pt.isOuter,
                phase: pt.phase,
                diffuse,
                rim,
                spec,
                wave,
                depthNorm,
                appearIdx: i / heartPoints.length
              });
            }

            // Back-to-front Z-depth sort
            projected.sort((a, b) => a.z - b.z);

            ctx.save();
            glowCtx.save();
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            glowCtx.textAlign = "center";
            glowCtx.textBaseline = "middle";

            for (let i = 0; i < projected.length; i++) {
              const p = projected[i];
              if (appear < p.appearIdx * 0.85) continue;

              const flip = Math.sin(t * 7.2 + p.phase) > 0.84;
              const ch = flip ? (p.bit === "1" ? "0" : "1") : p.bit;
              const color = getCrimsonColor(
                ch,
                p.diffuse,
                p.rim,
                p.spec,
                p.wave,
                p.depthNorm,
                t
              );

              const fontSize = Math.max(8, Math.round((p.isOuter ? 11.5 : 9.5) * p.persp));
              const alpha = Math.min(
                1,
                (0.3 + p.depthNorm * 0.7) * Math.max(0, (appear - p.appearIdx * 0.85) * 6)
              );

              ctx.font = `700 ${fontSize}px monospace`;
              ctx.fillStyle = color;
              ctx.globalAlpha = alpha;
              ctx.fillText(ch, p.sx, p.sy);

              if (p.depthNorm > 0.32 || p.spec > 0.14 || p.rim > 0.42) {
                glowCtx.font = `700 ${fontSize}px monospace`;
                glowCtx.fillStyle = color;
                glowCtx.globalAlpha = alpha * (0.45 + p.spec * 0.55);
                glowCtx.fillText(ch, p.sx, p.sy);
              }
            }

            ctx.restore();
            glowCtx.restore();
          }

          // 2) Slow diagonal arrow flight from bottom-left to heart center
          if (t >= T_ARROW_START && !exploded) {
            const p = Math.min(1, (t - T_ARROW_START) / (T_HIT - T_ARROW_START));
            const ease = p * p * (3 - 2 * p);
            const startX = -100;
            const startY = H * 0.84;
            const ax = startX + (cx - startX) * ease;
            const ay = startY + (cy - startY) * ease;
            const angle = Math.atan2(cy - startY, cx - startX);

            drawArrow(ctx, ax, ay, angle, 1);
            drawArrow(glowCtx, ax, ay, angle, 0.95);

            if (p >= 1) {
              exploded = true;
              shock = 1;
              flash = 1;
              triggerExplosion(yaw, tilt, pulse, cx, cy, baseScale, fov);
            }
          }

          // 3) Falling detached digits (shed before arrow impact)
          if (fallingParticles.length > 0) {
            ctx.save();
            glowCtx.save();
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            glowCtx.textAlign = "center";
            glowCtx.textBaseline = "middle";

            for (let i = fallingParticles.length - 1; i >= 0; i--) {
              const p = fallingParticles[i];
              p.x += (p.vx + Math.sin(t * 2.6 + p.phase) * 1.4) * dt;
              p.y += p.vy * dt;
              p.z += p.vz * dt;
              p.vy += 4.5 * dt; // Gentle gravity
              p.alpha = Math.max(0, p.alpha - dt / p.life);

              if (p.alpha <= 0.02) {
                fallingParticles.splice(i, 1);
                continue;
              }

              const denom = Math.max(120, p.fov - p.z * p.baseScale * 0.9);
              const persp = Math.max(0.25, p.fov / denom);
              const sx = p.cx + p.x * p.baseScale * persp;
              const sy = p.cy + p.y * p.baseScale * persp;
              const fontSize = Math.max(7, Math.round(10.5 * persp));

              const color =
                p.bit === "1"
                  ? `hsl(${(356 + Math.sin(t * 3 + p.phase) * 7 + 360) % 360}, 95%, ${30 + p.alpha * 58}%)`
                  : `hsl(${(348 + Math.cos(t * 3 + p.phase) * 6 + 360) % 360}, 92%, ${20 + p.alpha * 44}%)`;

              ctx.font = `700 ${fontSize}px monospace`;
              ctx.globalAlpha = p.alpha;
              ctx.fillStyle = color;
              ctx.fillText(p.bit, sx, sy);

              glowCtx.font = `700 ${fontSize}px monospace`;
              glowCtx.globalAlpha = p.alpha * 0.65;
              glowCtx.fillStyle = "#ff1f3b";
              glowCtx.fillText(p.bit, sx, sy);
            }

            ctx.restore();
            glowCtx.restore();
          }

          // 4) Brief fiery impact flash
          if (flash > 0.01) {
            ctx.save();
            const r = Math.min(W, H) * 0.38;
            const g = ctx.createRadialGradient(cx, cy, 4, cx, cy, r);
            g.addColorStop(0, `rgba(255, 232, 236, ${flash * 0.8})`);
            g.addColorStop(0.45, `rgba(255, 28, 56, ${flash * 0.32})`);
            g.addColorStop(1, "rgba(180, 0, 28, 0)");
            ctx.fillStyle = g;
            ctx.fillRect(0, 0, W, H);
            ctx.restore();
            flash *= Math.pow(0.015, dt);
          }

          // 5) Expanding crimson shockwave ring
          if (shock > 0.01) {
            const radius = (1 - shock) * Math.min(W, H) * 0.5 + 18;
            ctx.save();
            ctx.strokeStyle = `rgba(255, 64, 88, ${shock * 0.92})`;
            ctx.lineWidth = 3.5;
            ctx.beginPath();
            ctx.arc(cx, cy, radius, 0, Math.PI * 2);
            ctx.stroke();
            ctx.restore();

            glowCtx.save();
            glowCtx.strokeStyle = `rgba(255, 32, 60, ${shock * 0.8})`;
            glowCtx.lineWidth = 4;
            glowCtx.beginPath();
            glowCtx.arc(cx, cy, radius, 0, Math.PI * 2);
            glowCtx.stroke();
            glowCtx.restore();

            shock *= Math.pow(0.05, dt);
          }

          // 6) 3D explosion particles with gravity, drag, and fading red glow
          if (explosionParticles.length > 0) {
            ctx.save();
            glowCtx.save();
            ctx.textAlign = "center";
            ctx.textBaseline = "middle";
            glowCtx.textAlign = "center";
            glowCtx.textBaseline = "middle";

            const dragFactor = Math.pow(0.35, dt);
            for (let i = explosionParticles.length - 1; i >= 0; i--) {
              const p = explosionParticles[i];
              p.x += p.vx * dt;
              p.y += p.vy * dt;
              p.z += p.vz * dt;
              p.vy += 12.5 * dt; // Gravity
              p.vx *= dragFactor;
              p.vz *= dragFactor;
              p.alpha = Math.max(0, p.alpha - dt / p.life);

              if (p.alpha <= 0.02) {
                explosionParticles.splice(i, 1);
                continue;
              }

              const denom = Math.max(120, p.fov - p.z * p.baseScale * 0.9);
              const persp = Math.max(0.2, p.fov / denom);
              const sx = p.cx + p.x * p.baseScale * persp;
              const sy = p.cy + p.y * p.baseScale * persp;
              const fontSize = Math.max(7, Math.round(11 * persp));

              const color =
                p.bit === "1"
                  ? `hsl(${(356 + Math.sin(t * 4 + p.phase) * 8 + 360) % 360}, 95%, ${28 + p.alpha * 64}%)`
                  : `hsl(${(348 + Math.cos(t * 4 + p.phase) * 6 + 360) % 360}, 92%, ${20 + p.alpha * 48}%)`;

              ctx.font = `700 ${fontSize}px monospace`;
              ctx.globalAlpha = p.alpha;
              ctx.fillStyle = color;
              ctx.fillText(p.bit, sx, sy);

              glowCtx.font = `700 ${fontSize}px monospace`;
              glowCtx.globalAlpha = p.alpha * 0.7;
              glowCtx.fillStyle = "#ff1f3b";
              glowCtx.fillText(p.bit, sx, sy);
            }

            ctx.restore();
            glowCtx.restore();
          }

          // 7) Composite downscaled red neon bloom layer using screen + blur
          ctx.save();
          ctx.globalCompositeOperation = "screen";
          ctx.filter = "blur(11px)";
          ctx.globalAlpha = 0.68;
          ctx.drawImage(glowCanvas, 0, 0, W, H);
          ctx.restore();
        } catch (err) {
          console.error("Render loop error:", err);
        }

        requestAnimationFrame(frame);
      }

      // Click/tap anywhere to replay cleanly
      canvas.addEventListener("click", () => {
        startTime = performance.now();
        lastTime = startTime;
        prevCycleT = 0;
        resetState();
      });

      window.onload = function () {
        startTime = performance.now();
        lastTime = startTime;
        prevCycleT = 0;
        requestAnimationFrame(frame);
      };
    })();
  </script>
</body>
</html>
