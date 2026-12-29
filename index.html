/* ══════════════════════════════════════════════════
   1. GALAXY STARFIELD
══════════════════════════════════════════════════ */
(function () {
  const canvas = document.getElementById('stars');
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  let stars = [];

  function resize() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }

  function createStars(n) {
    stars = [];
    for (let i = 0; i < n; i++) {
      const isBright = Math.random() < 0.1;
      const isBlue = Math.random() < 0.4;
      stars.push({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: isBright ? Math.random() * 1.6 + 0.7 : Math.random() * 0.8 + 0.1,
        baseAlpha: isBright ? Math.random() * 0.6 + 0.4 : Math.random() * 0.4 + 0.15,
        speed: Math.random() * 0.002 + 0.0008,
        phase: Math.random() * Math.PI * 2,
        vx: (Math.random() - 0.5) * 0.015,
        vy: (Math.random() - 0.5) * 0.008,
        hue: isBright
          ? (isBlue ? 'blue-bright' : 'white')
          : (isBlue ? 'blue' : Math.random() < 0.3 ? 'warm' : 'white')
      });
    }
  }

  function draw(t) {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    const gc = ctx.createRadialGradient(
      canvas.width * 0.65, canvas.height * 0.4, 0,
      canvas.width * 0.65, canvas.height * 0.4, canvas.width * 0.55
    );
    gc.addColorStop(0, 'rgba(40,80,200,0.10)');
    gc.addColorStop(0.4, 'rgba(30,60,160,0.05)');
    gc.addColorStop(1, 'transparent');
    ctx.fillStyle = gc;
    ctx.fillRect(0, 0, canvas.width, canvas.height);

    stars.forEach(s => {
      s.x += s.vx;
      s.y += s.vy;
      if (s.x < 0) s.x = canvas.width;
      if (s.x > canvas.width) s.x = 0;
      if (s.y < 0) s.y = canvas.height;
      if (s.y > canvas.height) s.y = 0;

      const alpha = s.baseAlpha * (0.5 + 0.5 * Math.sin(t * s.speed + s.phase));
      let color;
      if (s.hue === 'blue-bright') color = `rgba(137,207,255,${alpha})`;
      else if (s.hue === 'blue') color = `rgba(100,170,255,${alpha})`;
      else if (s.hue === 'warm') color = `rgba(255,240,200,${alpha})`;
      else color = `rgba(235,230,255,${alpha})`;

      ctx.beginPath();
      ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
      ctx.fillStyle = color;
      ctx.fill();

      if (s.r > 1.1) {
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r * 2.8, 0, Math.PI * 2);
        ctx.fillStyle = s.hue === 'warm'
          ? `rgba(255,220,150,${alpha * 0.10})`
          : `rgba(140,190,255,${alpha * 0.13})`;
        ctx.fill();
      }
    });

    requestAnimationFrame(draw);
  }

  resize();
  createStars(280);
  window.addEventListener('resize', () => {
    resize();
    createStars(280);
  });
  requestAnimationFrame(draw);
})();

/* ══════════════════════════════════════════════════
   2. NAVIGATION, MOBILE SIDEBAR & PRESENTER MODE
══════════════════════════════════════════════════ */
(function () {
  const sidebar = document.getElementById('sidebar');
  const backdrop = document.getElementById('sidebar-backdrop');
  const page = document.getElementById('page');
  const toggle = document.getElementById('nav-toggle');
  const progressBar = document.getElementById('progress-bar');
  const navIndicator = document.getElementById('nav-indicator');
  const sideLinks = document.querySelectorAll('#sidebar-links a');
  const sections = Array.from(document.querySelectorAll('section[id]'));

  const isMobile = () => window.innerWidth <= 768;
  let desktopOpen = true;
  let mobileOpen = false;

  function syncSidebar() {
    if (isMobile()) {
      sidebar.classList.remove('closed');
      sidebar.classList.toggle('open', mobileOpen);
      backdrop.classList.toggle('show', mobileOpen);
      page.classList.remove('expanded');
    } else {
      sidebar.classList.remove('open');
      backdrop.classList.remove('show');
      sidebar.classList.toggle('closed', !desktopOpen);
      page.classList.toggle('expanded', !desktopOpen);
    }
  }

  toggle.addEventListener('click', () => {
    if (isMobile()) mobileOpen = !mobileOpen;
    else desktopOpen = !desktopOpen;
    syncSidebar();
  });

  backdrop.addEventListener('click', () => {
    mobileOpen = false;
    syncSidebar();
  });

  sideLinks.forEach(a => {
    a.addEventListener('click', () => {
      if (isMobile()) {
        mobileOpen = false;
        syncSidebar();
      }
    });
  });

  window.addEventListener('resize', syncSidebar);
  syncSidebar();

  let currentIdx = -1;
  function onScroll() {
    const scrollTop = window.scrollY;
    const docH = document.documentElement.scrollHeight - window.innerHeight;
    progressBar.style.width = docH > 0 ? `${(scrollTop / docH) * 100}%` : '0%';

    let activeId = '';
    currentIdx = -1;
    sections.forEach((s, idx) => {
      if (scrollTop >= s.offsetTop - 160) {
        activeId = s.id;
        currentIdx = idx;
      }
    });

    sideLinks.forEach(a => {
      a.classList.toggle('active', a.getAttribute('href') === '#' + activeId);
    });

    navIndicator.textContent = currentIdx >= 0
      ? (sections[currentIdx].dataset.title || 'The 4th Dimension')
      : 'The 4th Dimension';
  }

  window.addEventListener('scroll', onScroll, { passive: true });
  onScroll();

  function jumpChapter(dir) {
    let target = currentIdx + dir;
    if (target < 0) {
      window.scrollTo({ top: 0, behavior: 'smooth' });
      return;
    }
    if (target >= sections.length) target = sections.length - 1;
    sections[target].scrollIntoView({ behavior: 'smooth' });
  }

  const prevBtn = document.getElementById('prev-sec');
  const nextBtn = document.getElementById('next-sec');
  if (prevBtn) prevBtn.addEventListener('click', () => jumpChapter(-1));
  if (nextBtn) nextBtn.addEventListener('click', () => jumpChapter(1));

  function toggleFullscreen() {
    if (!document.fullscreenElement) document.documentElement.requestFullscreen();
    else document.exitFullscreen();
  }
  const fsBtn = document.getElementById('fs-btn');
  if (fsBtn) fsBtn.addEventListener('click', toggleFullscreen);

  window.addEventListener('keydown', (e) => {
    if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') return;
    if (e.key === 'ArrowRight' || e.key.toLowerCase() === 'n') jumpChapter(1);
    else if (e.key === 'ArrowLeft' || e.key.toLowerCase() === 'p') jumpChapter(-1);
    else if (e.key.toLowerCase() === 'f') toggleFullscreen();
  });

  // Scroll Reveal Observer
  const revealObserver = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) e.target.classList.add('visible');
    });
  }, { threshold: 0.06 });

  document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));
})();

/* ══════════════════════════════════════════════════
   3. DIAGRAM A: INTERACTIVE LIGHT CLOCK (CH 05)
══════════════════════════════════════════════════ */
(function () {
  const c = document.getElementById('light-clock-canvas');
  if (!c) return;
  const ctx = c.getContext('2d');
  const slider = document.getElementById('vel-slider');
  const velReadout = document.getElementById('vel-readout');
  const gammaReadout = document.getElementById('gamma-readout');

  const W = c.width, H = c.height;
  const topY = 68, botY = 232, h = botY - topY;
  const baseSpeed = 2.6;

  let vFrac = slider ? parseFloat(slider.value) : 0.72;
  let distS = 0;
  let distM = 0;

  function updateReadouts() {
    const gamma = 1 / Math.sqrt(1 - vFrac * vFrac);
    if (velReadout) velReadout.textContent = `${vFrac.toFixed(2)}c`;
    if (gammaReadout) gammaReadout.textContent = `γ = ${gamma.toFixed(2)}× slower`;
  }

  if (slider) {
    slider.addEventListener('input', () => {
      vFrac = parseFloat(slider.value);
      updateReadouts();
    });
  }
  updateReadouts();

  function draw() {
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = '#060614';
    ctx.fillRect(0, 0, W, H);

    const gamma = 1 / Math.sqrt(1 - vFrac * vFrac);
    distS += baseSpeed;
    distM += baseSpeed / gamma;

    // Divider
    ctx.strokeStyle = 'rgba(106,186,255,0.18)';
    ctx.setLineDash([4, 5]);
    ctx.beginPath();
    ctx.moveTo(132, 22);
    ctx.lineTo(132, H - 18);
    ctx.stroke();
    ctx.setLineDash([]);

    // LEFT: Stationary Clock
    const sx = 66;
    const cycleS = distS % (h * 2);
    const pyS = cycleS <= h ? botY - cycleS : topY + (cycleS - h);

    ctx.fillStyle = '#89cfff';
    ctx.font = '600 10px Poppins, sans-serif';
    ctx.textAlign = 'center';
    ctx.fillText('AT REST (0.00c)', sx, 36);

    ctx.fillStyle = '#6abaff';
    ctx.fillRect(sx - 26, topY - 4, 52, 4);
    ctx.fillRect(sx - 26, botY, 52, 4);

    ctx.strokeStyle = 'rgba(245,197,24,0.3)';
    ctx.lineWidth = 2;
    ctx.beginPath(); ctx.moveTo(sx, topY); ctx.lineTo(sx, botY); ctx.stroke();

    const gs = ctx.createRadialGradient(sx, pyS, 0, sx, pyS, 14);
    gs.addColorStop(0, 'rgba(245,197,24,0.9)');
    gs.addColorStop(1, 'transparent');
    ctx.fillStyle = gs;
    ctx.beginPath(); ctx.arc(sx, pyS, 14, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = '#f5c518';
    ctx.beginPath(); ctx.arc(sx, pyS, 5.2, 0, Math.PI * 2); ctx.fill();

    ctx.fillStyle = '#a0aac8';
    ctx.font = '500 11px Poppins, sans-serif';
    ctx.fillText(`Ticks: ${Math.floor(distS / h)}`, sx, 270);

    // RIGHT: Moving Clock
    const cycleM = distM % (h * 2);
    const fracM = cycleM / (h * 2);
    const span = 185 * vFrac;
    const midX = 266;
    const mxStart = midX - span / 2;
    const mxEnd = midX + span / 2;
    const mx = mxStart + fracM * span;
    const pyM = cycleM <= h ? botY - cycleM : topY + (cycleM - h);

    ctx.fillStyle = '#89cfff';
    ctx.font = '600 10px Poppins, sans-serif';
    ctx.fillText(`MOVING CLOCK (${vFrac.toFixed(2)}c)`, midX, 36);

    // Diagonal light path
    ctx.strokeStyle = 'rgba(245,197,24,0.35)';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.moveTo(mxStart, botY);
    ctx.lineTo(midX, topY);
    ctx.lineTo(mxEnd, botY);
    ctx.stroke();

    // Moving mirrors
    ctx.fillStyle = '#9b7fff';
    ctx.fillRect(mx - 24, topY - 4, 48, 4);
    ctx.fillRect(mx - 24, botY, 48, 4);

    // Photon M
    const gm = ctx.createRadialGradient(mx, pyM, 0, mx, pyM, 14);
    gm.addColorStop(0, 'rgba(245,197,24,0.9)');
    gm.addColorStop(1, 'transparent');
    ctx.fillStyle = gm;
    ctx.beginPath(); ctx.arc(mx, pyM, 14, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = '#f5c518';
    ctx.beginPath(); ctx.arc(mx, pyM, 5.2, 0, Math.PI * 2); ctx.fill();

    ctx.fillStyle = vFrac > 0.05 ? '#f5c518' : '#a0aac8';
    ctx.font = '500 11px Poppins, sans-serif';
    ctx.fillText(`Ticks: ${Math.floor(distM / h)}`, midX, 270);

    requestAnimationFrame(draw);
  }
  draw();
})();

/* ══════════════════════════════════════════════════
   4. DIAGRAM B: MINKOWSKI LIGHT CONE (CH 06)
══════════════════════════════════════════════════ */
(function () {
  const c = document.getElementById('light-cone-canvas');
  if (!c) return;
  const ctx = c.getContext('2d');
  const W = c.width, H = c.height;
  const cx = W / 2, cy = H / 2 + 6;
  let f = 0;

  function draw() {
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = '#060614';
    ctx.fillRect(0, 0, W, H);

    // Present hypersurface plane
    ctx.fillStyle = 'rgba(106,186,255,0.08)';
    ctx.strokeStyle = 'rgba(106,186,255,0.35)';
    ctx.lineWidth = 1;
    ctx.beginPath();
    ctx.moveTo(cx - 140, cy + 16);
    ctx.lineTo(cx - 60, cy - 22);
    ctx.lineTo(cx + 140, cy - 16);
    ctx.lineTo(cx + 60, cy + 22);
    ctx.closePath();
    ctx.fill();
    ctx.stroke();

    const coneH = 112, coneR = 96;

    // Future cone fill
    const fg = ctx.createLinearGradient(cx, cy, cx, cy - coneH);
    fg.addColorStop(0, 'rgba(245,197,24,0.28)');
    fg.addColorStop(1, 'rgba(106,186,255,0.06)');
    ctx.fillStyle = fg;
    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.lineTo(cx - coneR, cy - coneH);
    ctx.ellipse(cx, cy - coneH, coneR, 22, 0, Math.PI, 0, true);
    ctx.closePath();
    ctx.fill();

    // Past cone fill
    const pg = ctx.createLinearGradient(cx, cy, cx, cy + coneH);
    pg.addColorStop(0, 'rgba(155,127,255,0.24)');
    pg.addColorStop(1, 'rgba(155,127,255,0.05)');
    ctx.fillStyle = pg;
    ctx.beginPath();
    ctx.moveTo(cx, cy);
    ctx.lineTo(cx - coneR, cy + coneH);
    ctx.ellipse(cx, cy + coneH, coneR, 22, 0, Math.PI, 0, false);
    ctx.closePath();
    ctx.fill();

    // 45-degree light boundaries
    ctx.strokeStyle = '#f5c518';
    ctx.lineWidth = 1.6;
    ctx.beginPath();
    ctx.moveTo(cx - coneR, cy - coneH); ctx.lineTo(cx + coneR, cy + coneH);
    ctx.moveTo(cx + coneR, cy - coneH); ctx.lineTo(cx - coneR, cy + coneH);
    ctx.stroke();

    ctx.strokeStyle = 'rgba(245,197,24,0.5)';
    ctx.lineWidth = 1.2;
    ctx.beginPath(); ctx.ellipse(cx, cy - coneH, coneR, 22, 0, 0, Math.PI * 2); ctx.stroke();

    ctx.strokeStyle = 'rgba(155,127,255,0.45)';
    ctx.beginPath(); ctx.ellipse(cx, cy + coneH, coneR, 22, 0, 0, Math.PI * 2); ctx.stroke();

    // Time axis
    ctx.strokeStyle = 'rgba(255,255,255,0.45)';
    ctx.setLineDash([4, 4]);
    ctx.beginPath();
    ctx.moveTo(cx, cy + coneH + 26);
    ctx.lineTo(cx, cy - coneH - 30);
    ctx.stroke();
    ctx.setLineDash([]);

    // Expanding light pulse ring
    const pulse = (f * 0.012) % 1;
    const py = cy - pulse * coneH;
    const pr = pulse * coneR;
    ctx.strokeStyle = `rgba(245,197,24,${(1 - pulse) * 0.85})`;
    ctx.lineWidth = 1.8;
    ctx.beginPath();
    ctx.ellipse(cx, py, pr, pr * 0.23, 0, 0, Math.PI * 2);
    ctx.stroke();

    // Observer worldline inside cone
    ctx.strokeStyle = '#6abaff';
    ctx.lineWidth = 2.2;
    ctx.beginPath();
    for (let y = coneH; y >= -coneH; y -= 4) {
      const wob = Math.sin(y * 0.04 + f * 0.03) * (Math.abs(y) * 0.22);
      if (y === coneH) ctx.moveTo(cx + wob, cy + y);
      else ctx.lineTo(cx + wob, cy + y);
    }
    ctx.stroke();

    // Present origin dot
    ctx.fillStyle = '#ffffff';
    ctx.beginPath(); ctx.arc(cx, cy, 4.5, 0, Math.PI * 2); ctx.fill();

    // Labels
    ctx.font = '600 10px Poppins, sans-serif';
    ctx.textAlign = 'center';
    ctx.fillStyle = '#89cfff'; ctx.fillText('FUTURE LIGHT CONE', cx, 24);
    ctx.fillStyle = '#b9a6ff'; ctx.fillText('PAST LIGHT CONE', cx, H - 12);
    ctx.fillStyle = '#ffffff'; ctx.fillText('NOW', cx + 24, cy + 4);
    ctx.fillStyle = 'rgba(255,91,110,0.88)';
    ctx.fillText('ELSEWHERE', 52, cy - 28);
    ctx.fillText('(unreachable)', 52, cy - 14);

    f++;
    requestAnimationFrame(draw);
  }
  draw();
})();

/* ══════════════════════════════════════════════════
   5. DIAGRAM C: SPACETIME GRAVITY WELL (CH 07)
══════════════════════════════════════════════════ */
(function () {
  const c = document.getElementById('gravity-canvas');
  if (!c) return;
  const ctx = c.getContext('2d');
  const W = c.width, H = c.height;
  let f = 0;

  function proj(x, y, z) {
    return {
      sx: W / 2 + (x - y) * 0.85,
      sy: H / 2 - 22 + (x + y) * 0.42 + z
    };
  }

  function wellDepth(x, y) {
    const d = Math.hypot(x, y);
    return 112 * Math.exp(-(d * d) / 4200);
  }

  function draw() {
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = '#060614';
    ctx.fillRect(0, 0, W, H);

    const N = 12, span = 140, step = (span * 2) / N;
    ctx.lineWidth = 1;

    for (let i = 0; i <= N; i++) {
      const v = -span + i * step;
      ctx.strokeStyle = 'rgba(106,186,255,0.28)';

      ctx.beginPath();
      for (let j = 0; j <= 36; j++) {
        const u = -span + (j / 36) * span * 2;
        const p = proj(u, v, wellDepth(u, v));
        if (j === 0) ctx.moveTo(p.sx, p.sy);
        else ctx.lineTo(p.sx, p.sy);
      }
      ctx.stroke();

      ctx.beginPath();
      for (let j = 0; j <= 36; j++) {
        const u = -span + (j / 36) * span * 2;
        const p = proj(v, u, wellDepth(v, u));
        if (j === 0) ctx.moveTo(p.sx, p.sy);
        else ctx.lineTo(p.sx, p.sy);
      }
      ctx.stroke();
    }

    // Bent light ray passing near gravity well
    ctx.strokeStyle = 'rgba(245,197,24,0.85)';
    ctx.lineWidth = 1.9;
    ctx.beginPath();
    for (let j = 0; j <= 40; j++) {
      const u = -span + (j / 40) * span * 2;
      const bend = -48 + 26 * Math.exp(-(u * u) / 4800);
      const p = proj(u, bend, wellDepth(u, bend) - 4);
      if (j === 0) ctx.moveTo(p.sx, p.sy);
      else ctx.lineTo(p.sx, p.sy);
    }
    ctx.stroke();

    // Central star inside well
    const starP = proj(0, 0, 56);
    const sg = ctx.createRadialGradient(starP.sx, starP.sy, 4, starP.sx, starP.sy, 38);
    sg.addColorStop(0, '#fff4b8');
    sg.addColorStop(0.35, 'rgba(245,197,24,0.85)');
    sg.addColorStop(1, 'transparent');
    ctx.fillStyle = sg;
    ctx.beginPath(); ctx.arc(starP.sx, starP.sy, 38, 0, Math.PI * 2); ctx.fill();
    ctx.fillStyle = '#f5c518';
    ctx.beginPath(); ctx.arc(starP.sx, starP.sy, 15, 0, Math.PI * 2); ctx.fill();

    // Orbiting planet on geodesic
    const ang = f * 0.024;
    const orbR = 88;
    const ox = Math.cos(ang) * orbR;
    const oy = Math.sin(ang) * orbR;
    const pp = proj(ox, oy, wellDepth(ox, oy) - 5);

    ctx.fillStyle = '#6abaff';
    ctx.beginPath(); ctx.arc(pp.sx, pp.sy, 6.5, 0, Math.PI * 2); ctx.fill();
    ctx.strokeStyle = 'rgba(137,207,255,0.6)';
    ctx.beginPath(); ctx.arc(pp.sx, pp.sy, 11, 0, Math.PI * 2); ctx.stroke();

    ctx.font = '600 10px Poppins, sans-serif';
    ctx.textAlign = 'left';
    ctx.fillStyle = '#f5c518'; ctx.fillText('● Bent Light Ray', 14, 24);
    ctx.fillStyle = '#89cfff'; ctx.fillText('● Geodesic Orbit', 14, 42);

    f++;
    requestAnimationFrame(draw);
  }
  draw();
})();

/* ══════════════════════════════════════════════════
   6. DIAGRAM D: DOUBLE-SLIT QUANTUM WAVE (CH 09)
══════════════════════════════════════════════════ */
(function () {
  const c = document.getElementById('quantum-canvas');
  if (!c) return;
  const ctx = c.getContext('2d');
  const W = c.width, H = c.height;
  let f = 0;

  function draw() {
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = '#060614';
    ctx.fillRect(0, 0, W, H);

    const wallX = 95, screenX = 335;
    const slit1Y = H / 2 - 36, slit2Y = H / 2 + 36;

    // Incoming plane wave
    ctx.strokeStyle = 'rgba(106,186,255,0.35)';
    ctx.lineWidth = 1.6;
    for (let i = 0; i < 6; i++) {
      const x = (f * 1.1 + i * 18) % wallX;
      ctx.beginPath(); ctx.moveTo(x, 28); ctx.lineTo(x, H - 28); ctx.stroke();
    }

    // Interference ripples from both slits
    for (let r = 0; r < 14; r++) {
      const rad = (f * 1.1 + r * 20) % 260;
      const alpha = Math.max(0, 1 - rad / 260) * 0.55;

      ctx.strokeStyle = `rgba(106,186,255,${alpha})`;
      ctx.lineWidth = 1.4;
      ctx.beginPath(); ctx.arc(wallX, slit1Y, rad, -Math.PI / 2, Math.PI / 2); ctx.stroke();

      ctx.strokeStyle = `rgba(155,127,255,${alpha})`;
      ctx.beginPath(); ctx.arc(wallX, slit2Y, rad, -Math.PI / 2, Math.PI / 2); ctx.stroke();
    }

    // Mask behind detector screen
    ctx.fillStyle = '#060614';
    ctx.fillRect(screenX, 0, W - screenX, H);

    // Double-slit barrier
    ctx.fillStyle = '#1e2c52';
    ctx.fillRect(wallX - 4, 20, 8, slit1Y - 30);
    ctx.fillRect(wallX - 4, slit1Y + 10, 8, (slit2Y - 10) - (slit1Y + 10));
    ctx.fillRect(wallX - 4, slit2Y + 10, 8, H - 20 - (slit2Y + 10));

    // Detector screen + probability bands
    ctx.strokeStyle = 'rgba(255,255,255,0.3)';
    ctx.beginPath(); ctx.moveTo(screenX, 20); ctx.lineTo(screenX, H - 20); ctx.stroke();

    ctx.beginPath();
    ctx.strokeStyle = '#f5c518';
    ctx.lineWidth = 2;
    for (let y = 24; y <= H - 24; y += 2) {
      const d1 = Math.hypot(screenX - wallX, y - slit1Y);
      const d2 = Math.hypot(screenX - wallX, y - slit2Y);
      const phase = ((d1 - d2) / 20) * Math.PI * 2;
      const env = Math.exp(-Math.pow((y - H / 2) / 95, 2));
      const intensity = Math.pow(Math.cos(phase / 2), 2) * env;

      ctx.fillStyle = `rgba(245,197,24,${intensity * 0.9})`;
      ctx.fillRect(screenX - 2, y, 5, 2);

      const gx = screenX + 8 + intensity * 42;
      if (y === 24) ctx.moveTo(gx, y);
      else ctx.lineTo(gx, y);
    }
    ctx.stroke();

    ctx.font = '600 9.5px Poppins, sans-serif';
    ctx.textAlign = 'left';
    ctx.fillStyle = '#89cfff'; ctx.fillText('2 SLITS', wallX - 20, 14);
    ctx.fillStyle = '#f5c518'; ctx.fillText('PROBABILITY', screenX - 10, 14);

    f++;
    requestAnimationFrame(draw);
  }
  draw();
})();

/* ══════════════════════════════════════════════════
   7. DIAGRAM E: 4D TESSERACT PROJECTION (CH 11)
══════════════════════════════════════════════════ */
(function () {
  const c = document.getElementById('tesseract-canvas');
  if (!c) return;
  const ctx = c.getContext('2d');
  const W = c.width, H = c.height;
  let a = 0;

  const verts = [];
  for (let i = 0; i < 16; i++) {
    verts.push([
      (i & 1) ? 1 : -1,
      (i & 2) ? 1 : -1,
      (i & 4) ? 1 : -1,
      (i & 8) ? 1 : -1
    ]);
  }

  const edges = [];
  for (let i = 0; i < 16; i++) {
    for (let j = i + 1; j < 16; j++) {
      const diff = i ^ j;
      if (diff && (diff & (diff - 1)) === 0) edges.push([i, j]);
    }
  }

  function draw() {
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = '#060614';
    ctx.fillRect(0, 0, W, H);

    const cosA = Math.cos(a), sinA = Math.sin(a);
    const cosB = Math.cos(a * 0.65), sinB = Math.sin(a * 0.65);

    const projected = verts.map(([x, y, z, w]) => {
      // Rotate through 4th-dimensional XW plane
      const x1 = x * cosA - w * sinA;
      const w1 = x * sinA + w * cosA;
      // Rotate YZ plane
      const y1 = y * cosB - z * sinB;
      const z1 = y * sinB + z * cosB;
      // Tilt XZ plane
      const x2 = x1 * Math.cos(0.45) - z1 * Math.sin(0.45);
      const z2 = x1 * Math.sin(0.45) + z1 * Math.cos(0.45);

      const d4 = 2.8 / (3.4 - w1);
      const x3 = x2 * d4, y3 = y1 * d4, z3 = z2 * d4;

      const d3 = 220 / (3.8 - z3);
      return { sx: W / 2 + x3 * d3, sy: H / 2 + y3 * d3, w: w1 };
    });

    edges.forEach(([i, j]) => {
      const p1 = projected[i], p2 = projected[j];
      const avgW = (p1.w + p2.w) / 2;
      const isOuter = avgW > 0;
      ctx.strokeStyle = isOuter
        ? `rgba(106,186,255,${0.45 + avgW * 0.4})`
        : `rgba(155,127,255,${0.32 + (avgW + 1) * 0.25})`;
      ctx.lineWidth = isOuter ? 1.9 : 1.1;
      ctx.beginPath();
      ctx.moveTo(p1.sx, p1.sy);
      ctx.lineTo(p2.sx, p2.sy);
      ctx.stroke();
    });

    projected.forEach(p => {
      const r = p.w > 0 ? 3.5 : 2.3;
      ctx.fillStyle = p.w > 0 ? '#f5c518' : '#89cfff';
      ctx.beginPath(); ctx.arc(p.sx, p.sy, r, 0, Math.PI * 2); ctx.fill();
    });

    a += 0.014;
    requestAnimationFrame(draw);
  }
  draw();
})();
