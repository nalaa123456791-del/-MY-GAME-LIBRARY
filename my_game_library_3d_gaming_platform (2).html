<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MY GAME LIBRARY — 3D Futuristic Gaming Platform</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Orbitron & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Orbitron:wght@500;700;800;900&display=swap" rel="stylesheet">
  <!-- Font Awesome 6 -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />
  <!-- JSZip for ZIP game package extraction -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js"></script>
  <!-- QRCode.js for live QR Code sharing -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Orbitron', 'sans-serif'],
          },
          colors: {
            obsidian: '#05060a',
            cybercard: '#0d101b',
            neonRed: '#ff2a5f',
            neonBlue: '#00f0ff',
            neonPurple: '#9d4edd',
            neonYellow: '#ffd60a',
          }
        }
      }
    }
  </script>

  <style>
    :root {
      --bg-primary: #05060a;
      --bg-secondary: #0d101b;
      --text-primary: #ffffff;
      --text-secondary: #94a3b8;
      --card-border: rgba(255, 255, 255, 0.08);
    }
    html:not(.dark) {
      --bg-primary: #f1f5f9;
      --bg-secondary: #ffffff;
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --card-border: rgba(15, 23, 42, 0.1);
    }
    body {
      background-color: var(--bg-primary);
      color: var(--text-primary);
      overflow-x: hidden;
      transition: background-color 0.3s ease, color 0.3s ease;
    }

    /* Animated 3D Neon Gradient Border */
    @keyframes spinGradient {
      0% { transform: rotate(0deg); }
      100% { transform: rotate(360deg); }
    }
    .neon-border-wrap {
      position: relative;
      border-radius: 1rem;
      padding: 2px;
      overflow: hidden;
      background: linear-gradient(135deg, #ff2a5f, #9d4edd, #00f0ff, #ffd60a);
    }
    .neon-border-wrap::before {
      content: "";
      position: absolute;
      inset: -50%;
      background: conic-gradient(from 0deg, #ff2a5f, #9d4edd, #00f0ff, #ffd60a, #ff2a5f);
      animation: spinGradient 6s linear infinite;
      z-index: 0;
    }
    .neon-border-inner {
      position: relative;
      z-index: 1;
      border-radius: calc(1rem - 2px);
      background: var(--bg-secondary);
      height: 100%;
    }

    /* 3D Perspective Tilt Card */
    .perspective-container {
      perspective: 1100px;
    }
    .game-card-3d {
      transform-style: preserve-3d;
      transition: transform 0.18s ease-out, box-shadow 0.25s ease;
      will-change: transform;
    }
    /* Loader Pulse & 3D Spin */
    @keyframes logoSpin3D {
      0% { transform: perspective(800px) rotateY(0deg) rotateX(8deg) scale(0.95); box-shadow: 0 0 20px rgba(0, 240, 255, 0.5); }
      50% { transform: perspective(800px) rotateY(180deg) rotateX(-8deg) scale(1.08); box-shadow: 0 0 38px rgba(255, 42, 95, 0.75); }
      100% { transform: perspective(800px) rotateY(360deg) rotateX(8deg) scale(0.95); box-shadow: 0 0 20px rgba(0, 240, 255, 0.5); }
    }
    @keyframes loaderBar5s {
      0% { width: 0%; }
      100% { width: 100%; }
    }
    .logo-3d-spin-5s {
      transform-style: preserve-3d;
      animation: logoSpin3D 1.666s cubic-bezier(0.4, 0, 0.2, 1) 3 forwards;
    }
    .loader-progress-5s {
      animation: loaderBar5s 5s linear forwards;
    }
    @keyframes cyberPulse {
      0%, 100% { transform: scale(1) rotate(0deg); filter: drop-shadow(0 0 12px #00f0ff); }
      50% { transform: scale(1.12) rotate(180deg); filter: drop-shadow(0 0 22px #ff2a5f); }
    }
    .cyber-loader {
      animation: cyberPulse 2s infinite ease-in-out;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-neonBlue selection:text-black">

  <!-- 3D Particle WebGL/Canvas Background -->
  <canvas id="bg-3d-canvas" class="fixed inset-0 w-full h-full pointer-events-none z-0 opacity-55"></canvas>

  <!-- Premium 5-Second 3D Logo Boot Loading Screen -->
  <div id="boot-loader" class="fixed inset-0 z-[100] bg-obsidian flex flex-col items-center justify-center transition-opacity duration-500 px-4">
    <div class="relative w-28 h-28 rounded-3xl bg-gradient-to-br from-neonRed via-neonPurple to-neonBlue p-[3px] logo-3d-spin-5s mb-7">
      <div class="w-full h-full rounded-[21px] bg-cybercard flex flex-col items-center justify-center relative overflow-hidden">
        <div class="absolute inset-0 bg-gradient-to-tr from-neonBlue/15 via-transparent to-neonRed/15"></div>
        <i class="fa-solid fa-gamepad text-4xl text-neonYellow drop-shadow-[0_0_12px_rgba(255,214,10,0.8)]"></i>
        <span class="font-display text-[10px] font-black tracking-widest text-neonBlue mt-1">3D ENGINE</span>
      </div>
    </div>
    <h1 class="font-display text-2xl sm:text-4xl md:text-5xl font-black tracking-wider text-center bg-gradient-to-r from-neonRed via-neonPurple to-neonBlue bg-clip-text text-transparent">
      MY GAME LIBRARY
    </h1>
    <p class="text-slate-400 text-xs tracking-widest uppercase mt-2">
      Launching Home in <span id="boot-countdown" class="text-neonBlue font-bold font-mono">5</span>s...
    </p>
    <div class="w-64 sm:w-80 h-2 rounded-full bg-white/10 overflow-hidden mt-5 border border-white/10">
      <div class="h-full bg-gradient-to-r from-neonRed via-neonPurple to-neonBlue loader-progress-5s"></div>
    </div>
  </div>

  <!-- Toast Notification Stack -->
  <div id="toast-container" class="fixed top-20 right-4 z-[95] flex flex-col gap-2 max-w-sm w-full pointer-events-none"></div>

  <!-- Top Navigation Bar -->
  <header class="sticky top-0 z-40 glass-panel border-b border-white/10">
    <div class="max-w-[1600px] mx-auto px-3 sm:px-6 h-16 flex items-center justify-between gap-3">
      <!-- Brand -->
      <div class="flex items-center gap-3 cursor-pointer" onclick="App.navigate('home')">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-neonRed via-neonPurple to-neonBlue p-[2px] shadow-lg shadow-neonPurple/30">
          <div class="w-full h-full bg-obsidian rounded-[10px] flex items-center justify-center">
            <i class="fa-solid fa-cube text-neonBlue text-lg"></i>
          </div>
        </div>
        <div>
          <span class="font-display font-black text-base sm:text-xl tracking-wider bg-gradient-to-r from-white via-neonBlue to-neonPurple dark:from-white dark:via-neonBlue dark:to-neonPurple from-slate-900 to-purple-700 bg-clip-text text-transparent">
            MY GAME LIBRARY
          </span>
          <span id="cloud-status-badge" class="hidden sm:inline-flex ml-2 items-center gap-1 text-[10px] font-semibold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30">
            <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-ping"></span> CLOUD LIVE
          </span>
        </div>
      </div>

      <!-- Desktop Navigation Links -->
      <nav class="hidden lg:flex items-center gap-1 bg-black/20 dark:bg-white/5 p-1 rounded-2xl border border-white/10">
        <button data-nav="home" onclick="App.navigate('home')" class="nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold flex items-center gap-2 transition">
          <i class="fa-solid fa-house text-neonBlue"></i> Home
        </button>
        <button data-nav="favorite" onclick="App.navigate('favorite')" class="nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold flex items-center gap-2 transition">
          <i class="fa-solid fa-heart text-neonRed"></i> Favorite
        </button>
        <button data-nav="fivestar" onclick="App.navigate('fivestar')" class="nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold flex items-center gap-2 transition">
          <i class="fa-solid fa-star text-neonYellow"></i> 5-Star
        </button>
        <button data-nav="notfavorite" onclick="App.navigate('notfavorite')" class="nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold flex items-center gap-2 transition">
          <i class="fa-solid fa-thumbs-down text-slate-400"></i> Not Favorite
        </button>
        <button data-nav="mygames" onclick="App.navigate('mygames')" class="nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold flex items-center gap-2 transition">
          <i class="fa-solid fa-layer-group text-neonPurple"></i> My Games
        </button>
        <button data-nav="profile" onclick="App.navigate('profile')" class="nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold flex items-center gap-2 transition">
          <i class="fa-solid fa-user-astronaut text-emerald-400"></i> Profile
        </button>
        <button id="desktop-admin-btn" data-nav="admin" onclick="App.navigate('admin')" class="nav-btn px-3.5 py-2 rounded-xl text-xs font-semibold flex items-center gap-2 transition">
          <i class="fa-solid fa-shield-halved text-neonRed"></i> Admin
        </button>
      </nav>

      <!-- Action Buttons -->
      <div class="flex items-center gap-2">
        <!-- Upload CTA -->
        <button onclick="App.openUploadModal()" class="px-3.5 py-2 rounded-xl bg-gradient-to-r from-neonRed via-neonPurple to-neonBlue text-white font-bold text-xs sm:text-sm shadow-lg shadow-neonRed/25 hover:brightness-110 active:scale-95 transition flex items-center gap-2">
          <i class="fa-solid fa-cloud-arrow-up"></i>
          <span class="hidden sm:inline">Upload Game</span>
        </button>

        <!-- Notifications -->
        <div class="relative">
          <button onclick="App.toggleNotifications()" class="w-10 h-10 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 flex items-center justify-center relative transition">
            <i class="fa-solid fa-bell text-slate-300 dark:text-slate-200 text-slate-700"></i>
            <span id="notif-dot" class="hidden absolute top-2 right-2 w-2 h-2 rounded-full bg-neonRed"></span>
          </button>
          <div id="notif-dropdown" class="hidden absolute right-0 mt-2 w-80 glass-panel rounded-2xl shadow-2xl border border-white/15 p-4 z-50">
            <div class="flex items-center justify-between mb-3">
              <h4 class="font-display text-xs font-bold uppercase tracking-wider text-neonBlue">Notifications</h4>
              <button onclick="App.clearNotifications()" class="text-[11px] text-slate-400 hover:text-white">Mark all read</button>
            </div>
            <div id="notif-list" class="space-y-2 max-h-64 overflow-y-auto text-xs"></div>
          </div>
        </div>

        <!-- Theme Toggle -->
        <button onclick="App.toggleTheme()" title="Toggle Dark/Light Theme" class="w-10 h-10 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 flex items-center justify-center transition">
          <i id="theme-icon" class="fa-solid fa-sun text-neonYellow"></i>
        </button>

        <!-- Settings & Firebase Config -->
        <button onclick="App.navigate('settings')" title="Platform Settings & Firebase Config" class="w-10 h-10 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 flex items-center justify-center transition">
          <i class="fa-solid fa-gear text-neonBlue"></i>
        </button>

        <!-- Auth / User Avatar -->
        <div id="header-user-area"></div>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main id="app-main" class="relative z-10 flex-1 max-w-[1600px] w-full mx-auto px-3 sm:px-6 pt-5 pb-24 lg:pb-12">
    <!-- Dynamic Views Rendered Here -->
    <div id="view-container"></div>
  </main>

  <!-- Mobile Bottom Navigation (5 Core Tabs as Specified) -->
  <nav class="lg:hidden fixed bottom-0 inset-x-0 z-40 glass-panel border-t border-white/15 px-2 py-1.5 flex items-center justify-around">
    <button data-nav="home" onclick="App.navigate('home')" class="mobile-nav-btn flex flex-col items-center gap-1 py-1.5 px-3 rounded-xl text-[11px] font-semibold">
      <i class="fa-solid fa-house text-base"></i>
      <span>Home</span>
    </button>
    <button data-nav="favorite" onclick="App.navigate('favorite')" class="mobile-nav-btn flex flex-col items-center gap-1 py-1.5 px-3 rounded-xl text-[11px] font-semibold">
      <i class="fa-solid fa-heart text-base"></i>
      <span>Favorite</span>
    </button>
    <button data-nav="fivestar" onclick="App.navigate('fivestar')" class="mobile-nav-btn flex flex-col items-center gap-1 py-1.5 px-3 rounded-xl text-[11px] font-semibold">
      <i class="fa-solid fa-star text-base"></i>
      <span>5 Star</span>
    </button>
    <button data-nav="notfavorite" onclick="App.navigate('notfavorite')" class="mobile-nav-btn flex flex-col items-center gap-1 py-1.5 px-3 rounded-xl text-[11px] font-semibold">
      <i class="fa-solid fa-thumbs-down text-base"></i>
      <span>Not Favorite</span>
    </button>
    <button data-nav="profile" onclick="App.navigate('profile')" class="mobile-nav-btn flex flex-col items-center gap-1 py-1.5 px-3 rounded-xl text-[11px] font-semibold">
      <i class="fa-solid fa-user-astronaut text-base"></i>
      <span>Profile</span>
    </button>
  </nav>

  <!-- ==================== MODALS ==================== -->

  <!-- 1. AUTHENTICATION MODAL -->
  <div id="auth-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
    <div class="neon-border-wrap max-w-md w-full my-auto">
      <div class="neon-border-inner p-6 sm:p-8">
        <div class="flex justify-between items-center mb-6">
          <div>
            <h2 id="auth-modal-title" class="font-display text-xl font-black text-white">PLAYER SIGN IN</h2>
            <p class="text-xs text-slate-400">Sync your 3D library across all devices</p>
          </div>
          <button onclick="App.closeModal('auth-modal')" class="w-9 h-9 rounded-xl bg-white/5 hover:bg-neonRed/20 text-slate-400 hover:text-neonRed flex items-center justify-center">
            <i class="fa-solid fa-xmark"></i>
          </button>
        </div>

        <form id="auth-form" onsubmit="App.handleAuthSubmit(event)" class="space-y-4">
          <div id="signup-extra-fields" class="hidden space-y-4">
            <div>
              <label class="block text-xs font-semibold text-slate-300 mb-1">Display Name</label>
              <input type="text" id="auth-displayname" placeholder="Cyber Commander" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-300 mb-1">Unique Username</label>
              <input type="text" id="auth-username" placeholder="cyber_commander" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
            </div>
          </div>

          <div>
            <label class="block text-xs font-semibold text-slate-300 mb-1">Email Address</label>
            <input type="email" id="auth-email" required placeholder="player@mygamelibrary.io" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-300 mb-1">Password</label>
            <input type="password" id="auth-password" required minlength="6" placeholder="••••••••" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
          </div>

          <button type="submit" id="auth-submit-btn" class="w-full py-3 rounded-xl bg-gradient-to-r from-neonBlue via-neonPurple to-neonRed text-white font-display font-bold text-sm tracking-wider hover:brightness-110 transition">
            SIGN IN
          </button>
        </form>

        <div class="my-4 flex items-center gap-3 text-xs text-slate-500">
          <div class="h-px bg-white/10 flex-1"></div>
          <span>OR CONTINUE WITH</span>
          <div class="h-px bg-white/10 flex-1"></div>
        </div>

        <button onclick="App.signInWithGoogle()" class="w-full py-2.5 rounded-xl bg-white text-slate-900 font-bold text-sm flex items-center justify-center gap-2 hover:bg-slate-200 transition">
          <i class="fa-brands fa-google text-red-500"></i> Google Account Login
        </button>

        <p class="mt-5 text-center text-xs text-slate-400">
          <span id="auth-switch-text">Don't have an account?</span>
          <button type="button" onclick="App.toggleAuthMode()" id="auth-switch-btn" class="text-neonBlue font-bold hover:underline ml-1">Create Account</button>
        </p>
      </div>
    </div>
  </div>

  <!-- 2. MULTI-STEP GAME UPLOAD DASHBOARD MODAL (5 STEPS) -->
  <div id="upload-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-2 sm:p-4 overflow-y-auto">
    <div class="neon-border-wrap max-w-4xl w-full my-auto">
      <div class="neon-border-inner p-4 sm:p-7 max-h-[92vh] overflow-y-auto">
        <!-- Header -->
        <div class="flex items-center justify-between border-b border-white/10 pb-4 mb-5">
          <div>
            <h2 id="upload-modal-heading" class="font-display text-lg sm:text-2xl font-black bg-gradient-to-r from-neonBlue via-neonPurple to-neonRed bg-clip-text text-transparent">
              GAME UPLOAD STUDIO
            </h2>
            <p class="text-xs text-slate-400">Deploy HTML5, ZIP Packages, or Full Multi-Asset Web Games</p>
          </div>
          <button onclick="App.closeModal('upload-modal')" class="w-10 h-10 rounded-xl bg-white/5 hover:bg-neonRed/20 text-slate-400 hover:text-neonRed flex items-center justify-center">
            <i class="fa-solid fa-xmark text-lg"></i>
          </button>
        </div>

        <!-- 5-Step Progress Indicator -->
        <div class="grid grid-cols-5 gap-1.5 sm:gap-3 mb-6" id="upload-stepper">
          <button type="button" onclick="App.setUploadStep(1)" data-step-btn="1" class="step-pill p-2 rounded-xl border text-center transition">
            <div class="text-[10px] font-bold uppercase opacity-75">Step 1</div>
            <div class="text-xs font-bold truncate">Game Info</div>
          </button>
          <button type="button" onclick="App.setUploadStep(2)" data-step-btn="2" class="step-pill p-2 rounded-xl border text-center transition">
            <div class="text-[10px] font-bold uppercase opacity-75">Step 2</div>
            <div class="text-xs font-bold truncate">Visibility</div>
          </button>
          <button type="button" onclick="App.setUploadStep(3)" data-step-btn="3" class="step-pill p-2 rounded-xl border text-center transition">
            <div class="text-[10px] font-bold uppercase opacity-75">Step 3</div>
            <div class="text-xs font-bold truncate">Media</div>
          </button>
          <button type="button" onclick="App.setUploadStep(4)" data-step-btn="4" class="step-pill p-2 rounded-xl border text-center transition">
            <div class="text-[10px] font-bold uppercase opacity-75">Step 4</div>
            <div class="text-xs font-bold truncate">Source & Files</div>
          </button>
          <button type="button" onclick="App.setUploadStep(5)" data-step-btn="5" class="step-pill p-2 rounded-xl border text-center transition">
            <div class="text-[10px] font-bold uppercase opacity-75">Step 5</div>
            <div class="text-xs font-bold truncate">Preview & Publish</div>
          </button>
        </div>

        <!-- STEP 1: GAME INFORMATION -->
        <div id="upload-step-1" class="upload-step space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">Game Name *</label>
              <input type="text" id="up-name" placeholder="e.g. Cyber Drift 2099" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">Game Category *</label>
              <select id="up-category" class="w-full px-3.5 py-2.5 rounded-xl bg-black/70 border border-white/15 text-sm text-white focus:border-neonBlue outline-none"></select>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">Developer / Studio Name *</label>
              <input type="text" id="up-developer" placeholder="NeonForge Interactive" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
            </div>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">Version</label>
                <input type="text" id="up-version" value="1.0.0" placeholder="1.0.0" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">Release Date</label>
                <input type="date" id="up-release-date" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
              </div>
            </div>
          </div>

          <div>
            <label class="block text-xs font-bold text-slate-300 mb-1">Game Description *</label>
            <textarea id="up-description" rows="3" placeholder="Describe gameplay mechanics, story, and features..." class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none"></textarea>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">Game Instructions</label>
              <textarea id="up-instructions" rows="2" placeholder="Objective: Survive waves and beat the high score..." class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none"></textarea>
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">Game Controls</label>
              <textarea id="up-controls" rows="2" placeholder="WASD / Arrow Keys to move, Space to shoot, P to pause" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none"></textarea>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">Tags (comma-separated)</label>
              <input type="text" id="up-tags" placeholder="3d, sci-fi, shooter, arcade, neon" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
            </div>
            <div>
              <label class="block text-xs font-bold text-slate-300 mb-1">Custom Game Slug URL</label>
              <input type="text" id="up-slug" placeholder="cyber-drift-2099" class="w-full px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-sm text-white focus:border-neonBlue outline-none" />
            </div>
          </div>
        </div>

        <!-- STEP 2: GAME VISIBILITY -->
        <div id="upload-step-2" class="upload-step hidden space-y-4">
          <p class="text-xs text-slate-400">Choose who can discover and launch your game on MY GAME LIBRARY:</p>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <label class="cursor-pointer p-4 rounded-2xl border border-white/15 bg-black/40 hover:border-neonBlue transition flex items-start gap-3">
              <input type="radio" name="up-visibility" value="PUBLIC" checked onchange="App.toggleSchedulePicker()" class="mt-1 accent-neonBlue" />
              <div>
                <div class="font-display text-sm font-bold text-neonBlue flex items-center gap-2"><i class="fa-solid fa-globe"></i> 1. PUBLIC</div>
                <p class="text-xs text-slate-400 mt-1">Everyone can discover, search, rate, and play your game on the homepage.</p>
              </div>
            </label>
            <label class="cursor-pointer p-4 rounded-2xl border border-white/15 bg-black/40 hover:border-neonRed transition flex items-start gap-3">
              <input type="radio" name="up-visibility" value="PRIVATE" onchange="App.toggleSchedulePicker()" class="mt-1 accent-neonRed" />
              <div>
                <div class="font-display text-sm font-bold text-neonRed flex items-center gap-2"><i class="fa-solid fa-lock"></i> 2. PRIVATE</div>
                <p class="text-xs text-slate-400 mt-1">Only you (and authorized admins) can view and play this game.</p>
              </div>
            </label>
            <label class="cursor-pointer p-4 rounded-2xl border border-white/15 bg-black/40 hover:border-neonPurple transition flex items-start gap-3">
              <input type="radio" name="up-visibility" value="UNLISTED" onchange="App.toggleSchedulePicker()" class="mt-1 accent-neonPurple" />
              <div>
                <div class="font-display text-sm font-bold text-neonPurple flex items-center gap-2"><i class="fa-solid fa-link"></i> 3. UNLISTED</div>
                <p class="text-xs text-slate-400 mt-1">Accessible via direct share link or QR code, hidden from public discovery feeds.</p>
              </div>
            </label>
            <label class="cursor-pointer p-4 rounded-2xl border border-white/15 bg-black/40 hover:border-neonYellow transition flex items-start gap-3">
              <input type="radio" name="up-visibility" value="SCHEDULED" onchange="App.toggleSchedulePicker()" class="mt-1 accent-neonYellow" />
              <div>
                <div class="font-display text-sm font-bold text-neonYellow flex items-center gap-2"><i class="fa-solid fa-clock"></i> 4. SCHEDULED PUBLISH</div>
                <p class="text-xs text-slate-400 mt-1">Automatically transitions to Public on your chosen release date and time.</p>
              </div>
            </label>
          </div>

          <div id="schedule-picker-box" class="hidden p-4 rounded-2xl bg-neonYellow/10 border border-neonYellow/30">
            <label class="block text-xs font-bold text-neonYellow mb-1">Scheduled Publish Date & Time</label>
            <input type="datetime-local" id="up-schedule-datetime" class="px-3.5 py-2 rounded-xl bg-black/70 border border-neonYellow/40 text-sm text-white outline-none" />
          </div>
        </div>

        <!-- STEP 3: GAME MEDIA -->
        <div id="upload-step-3" class="upload-step hidden space-y-4">
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4">
            <!-- Game Logo -->
            <div class="p-3.5 rounded-2xl bg-black/40 border border-white/10">
              <div class="flex justify-between items-center mb-2">
                <span class="text-xs font-bold text-neonBlue">Game Logo (1:1)</span>
                <button type="button" onclick="App.clearMediaField('logo')" class="text-[11px] text-neonRed hover:underline">Remove</button>
              </div>
              <div id="preview-logo" class="h-28 rounded-xl bg-black/60 border border-dashed border-white/20 flex items-center justify-center overflow-hidden mb-2">
                <span class="text-xs text-slate-500">No Logo</span>
              </div>
              <input type="file" accept="image/*" onchange="App.handleMediaFile(event, 'logo')" class="text-xs text-slate-400 w-full" />
            </div>

            <!-- Game Thumbnail -->
            <div class="p-3.5 rounded-2xl bg-black/40 border border-white/10">
              <div class="flex justify-between items-center mb-2">
                <span class="text-xs font-bold text-neonPurple">Thumbnail (16:9)</span>
                <button type="button" onclick="App.clearMediaField('thumbnail')" class="text-[11px] text-neonRed hover:underline">Remove</button>
              </div>
              <div id="preview-thumbnail" class="h-28 rounded-xl bg-black/60 border border-dashed border-white/20 flex items-center justify-center overflow-hidden mb-2">
                <span class="text-xs text-slate-500">No Thumbnail</span>
              </div>
              <input type="file" accept="image/*" onchange="App.handleMediaFile(event, 'thumbnail')" class="text-xs text-slate-400 w-full" />
            </div>

            <!-- Cover Banner -->
            <div class="p-3.5 rounded-2xl bg-black/40 border border-white/10">
              <div class="flex justify-between items-center mb-2">
                <span class="text-xs font-bold text-neonYellow">Cover Banner</span>
                <button type="button" onclick="App.clearMediaField('cover')" class="text-[11px] text-neonRed hover:underline">Remove</button>
              </div>
              <div id="preview-cover" class="h-28 rounded-xl bg-black/60 border border-dashed border-white/20 flex items-center justify-center overflow-hidden mb-2">
                <span class="text-xs text-slate-500">No Cover</span>
              </div>
              <input type="file" accept="image/*" onchange="App.handleMediaFile(event, 'cover')" class="text-xs text-slate-400 w-full" />
            </div>
          </div>

          <!-- Screenshots & Preview Video -->
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
            <div class="p-3.5 rounded-2xl bg-black/40 border border-white/10">
              <div class="flex justify-between items-center mb-2">
                <span class="text-xs font-bold text-white">Multiple Screenshots</span>
                <button type="button" onclick="App.clearMediaField('screenshots')" class="text-[11px] text-neonRed hover:underline">Clear All</button>
              </div>
              <input type="file" accept="image/*" multiple onchange="App.handleScreenshotsUpload(event)" class="text-xs text-slate-400 w-full mb-2" />
              <div id="preview-screenshots" class="grid grid-cols-3 gap-2 min-h-[64px]"></div>
            </div>

            <div class="p-3.5 rounded-2xl bg-black/40 border border-white/10">
              <div class="flex justify-between items-center mb-2">
                <span class="text-xs font-bold text-white">Game Preview Video (MP4/WebM)</span>
                <button type="button" onclick="App.clearMediaField('video')" class="text-[11px] text-neonRed hover:underline">Remove</button>
              </div>
              <input type="file" accept="video/*" onchange="App.handleMediaFile(event, 'video')" class="text-xs text-slate-400 w-full mb-2" />
              <div id="preview-video" class="h-24 rounded-xl bg-black/60 border border-dashed border-white/20 flex items-center justify-center overflow-hidden text-xs text-slate-500">
                No Preview Video
              </div>
            </div>
          </div>
        </div>

        <!-- STEP 4: GAME SOURCE & FILES -->
        <div id="upload-step-4" class="upload-step hidden space-y-4">
          <!-- Drag & Drop Zone -->
          <div id="drop-zone" ondragover="event.preventDefault(); this.classList.add('border-neonBlue','bg-neonBlue/10')" ondragleave="this.classList.remove('border-neonBlue','bg-neonBlue/10')" ondrop="App.handleFileDrop(event)" class="p-6 rounded-2xl border-2 border-dashed border-white/20 bg-black/40 text-center transition">
            <i class="fa-solid fa-file-zipper text-3xl text-neonBlue mb-2"></i>
            <h4 class="font-display text-sm font-bold text-white">Drag & Drop HTML, ZIP Game Package, or Game Assets</h4>
            <p class="text-xs text-slate-400 mt-1">Supports .html, .zip (auto-extracts index.html + CSS/JS/Media), folders, .css, .js, audio, images & video (Max 50MB)</p>
            <div class="flex flex-wrap justify-center gap-2 mt-4">
              <label class="cursor-pointer px-3.5 py-2 rounded-xl bg-neonBlue/20 border border-neonBlue/40 text-neonBlue text-xs font-bold hover:bg-neonBlue/30 transition">
                <i class="fa-solid fa-file-code mr-1"></i> Select HTML / ZIP / Assets
                <input type="file" multiple accept=".html,.htm,.zip,.css,.js,.png,.jpg,.jpeg,.gif,.svg,.mp3,.wav,.ogg,.mp4,.webm,.json" onchange="App.handleGameFilesInput(event)" class="hidden" />
              </label>
              <label class="cursor-pointer px-3.5 py-2 rounded-xl bg-neonPurple/20 border border-neonPurple/40 text-neonPurple text-xs font-bold hover:bg-neonPurple/30 transition">
                <i class="fa-solid fa-folder-open mr-1"></i> Upload Game Folder
                <input type="file" webkitdirectory directory multiple onchange="App.handleGameFilesInput(event)" class="hidden" />
              </label>
            </div>
          </div>

          <!-- Upload Progress & File Manifest -->
          <div id="upload-progress-wrap" class="hidden">
            <div class="flex justify-between text-xs mb-1">
              <span id="upload-progress-label" class="text-neonBlue font-semibold">Processing game package...</span>
              <span id="upload-progress-pct" class="font-mono text-white">0%</span>
            </div>
            <div class="w-full h-2 rounded-full bg-white/10 overflow-hidden">
              <div id="upload-progress-bar" class="h-full bg-gradient-to-r from-neonBlue to-neonPurple transition-all duration-200" style="width: 0%"></div>
            </div>
          </div>

          <div id="uploaded-files-manifest" class="hidden p-3 rounded-xl bg-emerald-500/10 border border-emerald-500/30 text-xs text-emerald-300"></div>

          <!-- Direct HTML Source Code Editor -->
          <div>
            <div class="flex items-center justify-between mb-1">
              <label class="text-xs font-bold text-slate-300">Or Paste / Edit Complete HTML5 Game Source Code</label>
              <button type="button" onclick="App.loadStarterTemplateCode()" class="text-[11px] text-neonYellow hover:underline">Insert Playable HTML5 Canvas Starter</button>
            </div>
            <textarea id="up-html-code" rows="8" placeholder="<!DOCTYPE html><html>...</html>" class="w-full p-3.5 rounded-xl bg-[#040508] border border-white/15 font-mono text-xs text-emerald-400 focus:border-neonBlue outline-none"></textarea>
          </div>
        </div>

        <!-- STEP 5: PREVIEW & PUBLISH -->
        <div id="upload-step-5" class="upload-step hidden space-y-4">
          <div class="p-4 rounded-2xl bg-black/50 border border-white/10 flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4">
            <div>
              <h4 id="summary-game-title" class="font-display text-lg font-bold text-white">Untitled Game</h4>
              <p id="summary-game-meta" class="text-xs text-slate-400 mt-0.5">Category • Visibility • Version</p>
            </div>
            <button type="button" onclick="App.testUploadedGameInSandbox()" class="px-4 py-2 rounded-xl bg-neonBlue text-black font-bold text-xs flex items-center gap-2 hover:brightness-110">
              <i class="fa-solid fa-play"></i> Live Sandbox Test
            </button>
          </div>

          <div id="step5-sandbox-container" class="hidden rounded-2xl overflow-hidden border border-neonBlue/40 bg-black">
            <div class="px-3 py-1.5 bg-neonBlue/15 text-neonBlue text-xs font-bold flex justify-between items-center">
              <span>SANDBOXED PREVIEW ENVIRONMENT</span>
              <button type="button" onclick="document.getElementById('step5-sandbox-container').classList.add('hidden')" class="hover:text-white">Close Preview</button>
            </div>
            <iframe id="step5-preview-iframe" sandbox="allow-scripts allow-pointer-lock" class="w-full h-72 bg-black"></iframe>
          </div>

          <div class="flex flex-wrap items-center justify-end gap-3 pt-2">
            <button type="button" onclick="App.submitGame('DRAFT')" class="px-5 py-2.5 rounded-xl bg-white/10 hover:bg-white/15 text-white font-bold text-xs sm:text-sm transition">
              <i class="fa-solid fa-floppy-disk mr-1"></i> Save as Draft
            </button>
            <button type="button" onclick="App.submitGame('PUBLISH')" class="px-6 py-2.5 rounded-xl bg-gradient-to-r from-neonRed via-neonPurple to-neonBlue text-white font-display font-bold text-xs sm:text-sm shadow-lg shadow-neonPurple/30 hover:brightness-110 transition">
              <i class="fa-solid fa-rocket mr-1"></i> Publish / Schedule Game
            </button>
          </div>
        </div>

        <!-- Stepper Footer Navigation -->
        <div class="flex items-center justify-between border-t border-white/10 pt-4 mt-6">
          <button type="button" id="upload-prev-btn" onclick="App.prevUploadStep()" class="px-4 py-2 rounded-xl bg-white/5 hover:bg-white/10 text-xs font-bold text-slate-300">
            <i class="fa-solid fa-arrow-left mr-1"></i> Previous
          </button>
          <button type="button" id="upload-next-btn" onclick="App.nextUploadStep()" class="px-5 py-2 rounded-xl bg-neonBlue text-black text-xs font-bold hover:brightness-110">
            Next Step <i class="fa-solid fa-arrow-right ml-1"></i>
          </button>
        </div>
      </div>
    </div>
  </div>

  <!-- 3. BUILT-IN SANDBOXED GAME PLAYER MODAL -->
  <div id="player-modal" class="hidden fixed inset-0 z-50 bg-black/95 flex flex-col">
    <!-- Top Player Controls Bar -->
    <div class="h-14 px-3 sm:px-6 bg-cybercard border-b border-white/10 flex items-center justify-between gap-2">
      <div class="flex items-center gap-3 min-w-0">
        <button onclick="App.exitGamePlayer()" class="px-3 py-1.5 rounded-xl bg-neonRed/20 border border-neonRed/40 text-neonRed hover:bg-neonRed hover:text-white text-xs font-bold transition flex items-center gap-1.5">
          <i class="fa-solid fa-arrow-left"></i> Exit
        </button>
        <div class="truncate">
          <h3 id="player-game-title" class="font-display text-sm sm:text-base font-bold text-white truncate">Game Title</h3>
          <p id="player-game-dev" class="text-[11px] text-slate-400 truncate">Developer</p>
        </div>
      </div>

      <div class="flex items-center gap-1.5 sm:gap-2">
        <span id="player-timer" class="hidden sm:inline-block font-mono text-xs px-2.5 py-1 rounded-lg bg-white/5 text-neonBlue border border-white/10">00:00</span>
        <button onclick="App.togglePlayerPause()" id="player-pause-btn" class="px-3 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-bold text-white flex items-center gap-1">
          <i class="fa-solid fa-pause"></i> <span class="hidden md:inline">Pause</span>
        </button>
        <button onclick="App.restartGamePlayer()" class="px-3 py-1.5 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-bold text-white flex items-center gap-1">
          <i class="fa-solid fa-rotate-right"></i> <span class="hidden md:inline">Restart</span>
        </button>
        <button onclick="App.togglePlayerInstructions()" class="px-3 py-1.5 rounded-xl bg-neonPurple/20 border border-neonPurple/40 text-neonPurple text-xs font-bold flex items-center gap-1">
          <i class="fa-solid fa-circle-info"></i> <span class="hidden md:inline">Controls</span>
        </button>
        <button onclick="App.togglePlayerFullscreen()" class="px-3 py-1.5 rounded-xl bg-neonBlue/20 border border-neonBlue/40 text-neonBlue text-xs font-bold flex items-center gap-1">
          <i class="fa-solid fa-expand"></i> <span class="hidden md:inline">Fullscreen</span>
        </button>
        <button onclick="App.openReportModal()" title="Report Broken Game" class="px-2.5 py-1.5 rounded-xl bg-white/5 hover:bg-neonRed/20 text-slate-400 hover:text-neonRed text-xs">
          <i class="fa-solid fa-flag"></i>
        </button>
      </div>
    </div>

    <!-- Player Stage -->
    <div id="player-stage" class="relative flex-1 bg-black flex items-center justify-center overflow-hidden">
      <!-- Game Loading Overlay -->
      <div id="player-loading-screen" class="absolute inset-0 z-20 bg-obsidian flex flex-col items-center justify-center">
        <div class="w-14 h-14 rounded-2xl border-2 border-neonBlue flex items-center justify-center cyber-loader mb-3">
          <i class="fa-solid fa-bolt text-neonYellow text-xl"></i>
        </div>
        <p class="font-display text-sm text-neonBlue tracking-widest">LOADING SANDBOX ENGINE...</p>
      </div>

      <!-- Pause Overlay -->
      <div id="player-pause-overlay" class="hidden absolute inset-0 z-20 bg-black/80 backdrop-blur-sm flex flex-col items-center justify-center">
        <h2 class="font-display text-3xl font-black text-neonYellow mb-4">GAME PAUSED</h2>
        <div class="flex gap-3">
          <button onclick="App.togglePlayerPause()" class="px-6 py-2.5 rounded-xl bg-neonBlue text-black font-bold text-sm">Resume Game</button>
          <button onclick="App.restartGamePlayer()" class="px-6 py-2.5 rounded-xl bg-white/10 text-white font-bold text-sm">Restart</button>
        </div>
      </div>

      <!-- Error Overlay -->
      <div id="player-error-screen" class="hidden absolute inset-0 z-20 bg-obsidian flex flex-col items-center justify-center p-6 text-center">
        <i class="fa-solid fa-triangle-exclamation text-4xl text-neonRed mb-3"></i>
        <h3 class="font-display text-lg font-bold text-white">Game Execution Error</h3>
        <p id="player-error-msg" class="text-xs text-slate-400 max-w-md mt-1">The sandboxed HTML package could not be initialized.</p>
        <button onclick="App.restartGamePlayer()" class="mt-4 px-5 py-2 rounded-xl bg-neonRed text-white font-bold text-xs">Retry Launch</button>
      </div>

      <!-- Instructions Drawer -->
      <div id="player-instructions-drawer" class="hidden absolute top-4 right-4 z-20 w-80 max-w-[90vw] glass-panel rounded-2xl p-4 border border-neonPurple/40 shadow-2xl">
        <div class="flex justify-between items-center mb-2">
          <h4 class="font-display text-xs font-bold text-neonPurple uppercase">Instructions & Controls</h4>
          <button onclick="App.togglePlayerInstructions()" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark"></i></button>
        </div>
        <p id="player-instructions-text" class="text-xs text-slate-300 mb-3"></p>
        <div class="p-2.5 rounded-xl bg-black/50 border border-white/10 text-xs text-neonBlue font-mono" id="player-controls-text"></div>
      </div>

      <!-- Secure Sandboxed Iframe -->
      <iframe id="game-sandbox-iframe" sandbox="allow-scripts allow-pointer-lock" class="w-full h-full border-0 bg-black"></iframe>
    </div>

    <!-- Mobile On-Screen Virtual Controls -->
    <div class="sm:hidden bg-cybercard border-t border-white/10 px-4 py-2 flex items-center justify-between select-none">
      <div class="flex gap-2">
        <button ontouchstart="App.sendVirtualKey('ArrowLeft')" onclick="App.sendVirtualKey('ArrowLeft')" class="w-12 h-11 rounded-xl bg-white/10 active:bg-neonBlue active:text-black flex items-center justify-center font-bold"><i class="fa-solid fa-arrow-left"></i></button>
        <button ontouchstart="App.sendVirtualKey('ArrowUp')" onclick="App.sendVirtualKey('ArrowUp')" class="w-12 h-11 rounded-xl bg-white/10 active:bg-neonBlue active:text-black flex items-center justify-center font-bold"><i class="fa-solid fa-arrow-up"></i></button>
        <button ontouchstart="App.sendVirtualKey('ArrowDown')" onclick="App.sendVirtualKey('ArrowDown')" class="w-12 h-11 rounded-xl bg-white/10 active:bg-neonBlue active:text-black flex items-center justify-center font-bold"><i class="fa-solid fa-arrow-down"></i></button>
        <button ontouchstart="App.sendVirtualKey('ArrowRight')" onclick="App.sendVirtualKey('ArrowRight')" class="w-12 h-11 rounded-xl bg-white/10 active:bg-neonBlue active:text-black flex items-center justify-center font-bold"><i class="fa-solid fa-arrow-right"></i></button>
      </div>
      <button ontouchstart="App.sendVirtualKey(' ')" onclick="App.sendVirtualKey(' ')" class="px-5 h-11 rounded-xl bg-neonRed/80 active:bg-neonRed text-white font-display font-bold text-xs">ACTION</button>
    </div>
  </div>

  <!-- 4. GAME DETAILS, RATINGS, SOCIAL & COMMENTS MODAL -->
  <div id="details-modal" class="hidden fixed inset-0 z-50 bg-black/85 backdrop-blur-md flex items-center justify-center p-3 sm:p-5 overflow-y-auto">
    <div class="neon-border-wrap max-w-4xl w-full my-auto">
      <div id="details-modal-content" class="neon-border-inner p-5 sm:p-7 max-h-[90vh] overflow-y-auto"></div>
    </div>
  </div>

  <!-- 5. SHARE & QR CODE MODAL -->
  <div id="share-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-4">
    <div class="glass-panel max-w-md w-full rounded-3xl p-6 border border-neonBlue/40 text-center">
      <div class="flex justify-between items-center mb-4">
        <h3 class="font-display text-base font-bold text-neonBlue">SHARE GAME & QR CODE</h3>
        <button onclick="App.closeModal('share-modal')" class="text-slate-400 hover:text-white"><i class="fa-solid fa-xmark"></i></button>
      </div>
      <p id="share-game-name" class="text-sm font-bold text-white mb-3"></p>
      <div id="qrcode-box" class="bg-white p-4 rounded-2xl inline-block mx-auto mb-4"></div>
      <div class="flex gap-2">
        <input type="text" id="share-link-input" readonly class="flex-1 px-3 py-2 rounded-xl bg-black/60 border border-white/15 text-xs text-slate-300 outline-none" />
        <button onclick="App.copyShareLink()" class="px-4 py-2 rounded-xl bg-neonBlue text-black font-bold text-xs">Copy</button>
      </div>
    </div>
  </div>

  <!-- 6. REPORT MODAL -->
  <div id="report-modal" class="hidden fixed inset-0 z-50 bg-black/80 backdrop-blur-md flex items-center justify-center p-4">
    <div class="glass-panel max-w-md w-full rounded-3xl p-6 border border-neonRed/40">
      <h3 class="font-display text-base font-bold text-neonRed mb-2">REPORT ISSUE / CONTENT</h3>
      <p class="text-xs text-slate-400 mb-3">Help keep MY GAME LIBRARY safe and bug-free.</p>
      <select id="report-reason" class="w-full px-3 py-2.5 rounded-xl bg-black/60 border border-white/15 text-xs text-white mb-3">
        <option value="Broken / Won't Load">Broken Game / Won't Load</option>
        <option value="Inappropriate Content">Inappropriate Content</option>
        <option value="Spam / Copyright">Spam / Copyright Violation</option>
        <option value="Malicious Script">Suspicious / Malicious Code</option>
      </select>
      <textarea id="report-notes" rows="3" placeholder="Additional details..." class="w-full p-3 rounded-xl bg-black/60 border border-white/15 text-xs text-white mb-4"></textarea>
      <div class="flex justify-end gap-2">
        <button onclick="App.closeModal('report-modal')" class="px-4 py-2 rounded-xl bg-white/10 text-xs font-bold">Cancel</button>
        <button onclick="App.submitReport()" class="px-4 py-2 rounded-xl bg-neonRed text-white text-xs font-bold">Submit Report</button>
      </div>
    </div>
  </div>

  <!-- ==================== FIREBASE & APPLICATION ENGINE ==================== -->
  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/13.4.0/firebase-app.js";
    import {
      getAuth,
      createUserWithEmailAndPassword,
      signInWithEmailAndPassword,
      GoogleAuthProvider,
      signInWithPopup,
      signInAnonymously,
      signInWithCustomToken,
      onAuthStateChanged,
      signOut
    } from "https://www.gstatic.com/firebasejs/13.4.0/firebase-auth.js";
    import {
      getFirestore,
      doc,
      setDoc,
      getDoc,
      updateDoc,
      deleteDoc,
      collection,
      onSnapshot
    } from "https://www.gstatic.com/firebasejs/13.4.0/firebase-firestore.js";
    import {
      getStorage,
      ref,
      uploadString,
      getDownloadURL
    } from "https://www.gstatic.com/firebasejs/13.4.0/firebase-storage.js";

    // Environment-aware Firebase configuration pre-wired with Firebase v13.4.0 CDN for 'mytube--master'
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'my-game-library-3d';
    const DEFAULT_FIREBASE_CONFIG = {
      apiKey: "AIzaSyBd0IO_4tkspO36lieAC_a8Phvqb0MEepA",
      authDomain: "mytube--master.firebaseapp.com",
      projectId: "mytube--master",
      storageBucket: "mytube--master.firebasestorage.app",
      messagingSenderId: "572400586562",
      appId: "1:572400586562:web:fd63910d819a24bfde42db"
    };

    let rawFirebaseConfig = DEFAULT_FIREBASE_CONFIG;
    try {
      if (typeof __firebase_config !== 'undefined' && __firebase_config) {
        rawFirebaseConfig = JSON.parse(__firebase_config);
      } else if (window.__CUSTOM_FIREBASE_CONFIG__) {
        rawFirebaseConfig = window.__CUSTOM_FIREBASE_CONFIG__;
      }
    } catch (e) {
      console.warn("Firebase config parse notice:", e);
      rawFirebaseConfig = DEFAULT_FIREBASE_CONFIG;
    }

    // Built-in Playable 3D/Canvas HTML5 Starter Games so the platform is immediately alive & playable
    const SEED_GAMES = [
      {
        id: 'seed-neon-runner',
        name: 'Neon Cyber Runner 3D',
        description: 'High-speed futuristic cyber-track obstacle dodger. Leap across laser barriers and collect quantum energy cores in a glowing neon metropolis.',
        category: 'Arcade',
        developer: 'CyberPulse Studios',
        version: '2.4.0',
        tags: ['neon', 'runner', '3d', 'arcade', 'fast'],
        instructions: 'Jump over red plasma barriers and collect blue energy orbs to boost your multiplier.',
        controls: 'SPACE / UP ARROW / TAP to Jump',
        releaseDate: '2026-01-15',
        visibility: 'PUBLIC',
        featured: true,
        approved: true,
        plays: 1420,
        views: 3890,
        downloads: 210,
        ownerId: 'system',
        ownerName: 'CyberPulse Studios',
        logo: 'https://placehold.co/200x200/0d101b/00f0ff?text=NCR+3D',
        thumbnail: 'https://placehold.co/640x360/090d1a/00f0ff?text=NEON+CYBER+RUNNER+3D',
        cover: 'https://placehold.co/1200x400/090d1a/ff2a5f?text=NEON+CYBER+RUNNER+3D',
        screenshots: [],
        createdAt: Date.now() - 86400000 * 5,
        updatedAt: Date.now() - 86400000 * 2,
        htmlCode: `<!DOCTYPE html><html><head><style>*{margin:0;padding:0;box-sizing:border-box}body{background:#05060a;overflow:hidden;font-family:sans-serif;color:#fff}canvas{display:block;width:100vw;height:100vh}#hud{position:fixed;top:16px;left:16px;font-size:18px;font-weight:bold;color:#00f0ff;text-shadow:0 0 10px #00f0ff}</style></head><body><div id="hud">SCORE: <span id="sc">0</span> | SPACE / TAP TO JUMP</div><canvas id="c"></canvas><script>const c=document.getElementById('c'),ctx=c.getContext('2d');let w,h;function rs(){w=c.width=innerWidth;h=c.height=innerHeight}rs();onresize=rs;let py=0,vy=0,grounded=true,obs=[],score=0,speed=7,over=false;function jump(){if(over){obs=[];score=0;speed=7;over=false;return}if(grounded){vy=-15;grounded=false}}onkeydown=e=>{if(e.code==='Space'||e.code==='ArrowUp')jump()};ontouchstart=jump;onmousedown=jump;setInterval(()=>{if(!over)obs.push({x:w+40,w:28+Math.random()*24,h:36+Math.random()*38})},1250);function loop(){ctx.fillStyle='#05060a';ctx.fillRect(0,0,w,h);const gy=h*0.76;ctx.strokeStyle='#9d4edd';ctx.lineWidth=3;ctx.beginPath();ctx.moveTo(0,gy);ctx.lineTo(w,gy);ctx.stroke();for(let i=0;i<w;i+=60){ctx.strokeStyle='rgba(0,240,255,0.12)';ctx.beginPath();ctx.moveTo((i-(score*4)%60),gy);ctx.lineTo((i-(score*4)%60)-80,h);ctx.stroke()}if(!over){vy+=0.75;py+=vy;if(py>=0){py=0;vy=0;grounded=true}score++;speed+=0.002;document.getElementById('sc').textContent=Math.floor(score/5)}const px=w*0.18,pw=36,ph=46,ry=gy-ph+py;ctx.shadowBlur=18;ctx.shadowColor='#00f0ff';ctx.fillStyle='#00f0ff';ctx.fillRect(px,ry,pw,ph);ctx.shadowColor='#ff2a5f';ctx.fillStyle='#ff2a5f';obs.forEach((o,idx)=>{if(!over)o.x-=speed;ctx.fillRect(o.x,gy-o.h,o.w,o.h);if(px<o.x+o.w&&px+pw>o.x&&ry+ph>gy-o.h){over=true}});obs=obs.filter(o=>o.x>-80);if(over){ctx.shadowBlur=0;ctx.fillStyle='rgba(0,0,0,0.7)';ctx.fillRect(0,0,w,h);ctx.fillStyle='#ffd60a';ctx.font='bold 32px sans-serif';ctx.textAlign='center';ctx.fillText('CRASHED! SCORE: '+Math.floor(score/5),w/2,h/2);ctx.font='16px sans-serif';ctx.fillStyle='#fff';ctx.fillText('Press Space or Tap to Restart',w/2,h/2+36)}requestAnimationFrame(loop)}loop();<\/script></body></html>`
      },
      {
        id: 'seed-void-blaster',
        name: 'Void Asteroid Blaster',
        description: 'Pilot an experimental starfighter through deep-space asteroid storms. Blast incoming cosmic rocks with twin plasma cannons.',
        category: 'Shooting',
        developer: 'StarForge Labs',
        version: '1.8.2',
        tags: ['space', 'shooter', 'asteroids', 'sci-fi'],
        instructions: 'Move your starfighter left and right to dodge asteroids and blast them for points.',
        controls: 'LEFT / RIGHT Arrows to Steer, SPACE to Fire Plasma',
        releaseDate: '2026-02-02',
        visibility: 'PUBLIC',
        featured: true,
        approved: true,
        plays: 980,
        views: 2540,
        downloads: 145,
        ownerId: 'system',
        ownerName: 'StarForge Labs',
        logo: 'https://placehold.co/200x200/12081f/ff2a5f?text=VAB',
        thumbnail: 'https://placehold.co/640x360/12081f/ff2a5f?text=VOID+ASTEROID+BLASTER',
        cover: 'https://placehold.co/1200x400/12081f/9d4edd?text=VOID+ASTEROID+BLASTER',
        screenshots: [],
        createdAt: Date.now() - 86400000 * 3,
        updatedAt: Date.now() - 86400000 * 1,
        htmlCode: `<!DOCTYPE html><html><head><style>*{margin:0;padding:0}body{background:#04040a;overflow:hidden;color:#fff;font-family:sans-serif}#hud{position:fixed;top:14px;left:16px;color:#ffd60a;font-weight:bold}</style></head><body><div id="hud">SCORE: <span id="s">0</span> | ARROWS + SPACE</div><canvas id="c"></canvas><script>const c=document.getElementById('c'),x=c.getContext('2d');let w,h;function rs(){w=c.width=innerWidth;h=c.height=innerHeight}rs();onresize=rs;let sx=w/2,bullets=[],rocks=[],keys={},score=0,over=false;onkeydown=e=>{keys[e.code]=true;if(e.code==='Space'){if(over){rocks=[];bullets=[];score=0;over=false}else bullets.push({x:sx,y:h-75})}};onkeyup=e=>keys[e.code]=false;setInterval(()=>{if(!over)rocks.push({x:Math.random()*(w-60)+30,y:-30,r:18+Math.random()*22,v:2.5+Math.random()*3})},750);function loop(){x.fillStyle='rgba(4,4,10,0.35)';x.fillRect(0,0,w,h);if(!over){if(keys['ArrowLeft']&&sx>30)sx-=7;if(keys['ArrowRight']&&sx<w-30)sx+=7}x.fillStyle='#00f0ff';x.beginPath();x.moveTo(sx,h-75);x.lineTo(sx-20,h-35);x.lineTo(sx+20,h-35);x.closePath();x.fill();x.fillStyle='#ffd60a';bullets.forEach(b=>{b.y-=11;x.fillRect(b.x-3,b.y,6,14)});bullets=bullets.filter(b=>b.y>-20);rocks.forEach((r,ri)=>{if(!over)r.y+=r.v;x.strokeStyle='#ff2a5f';x.lineWidth=3;x.beginPath();x.arc(r.x,r.y,r.r,0,Math.PI*2);x.stroke();if(Math.hypot(r.x-sx,r.y-(h-52))<r.r+16)over=true;bullets.forEach((b,bi)=>{if(Math.hypot(r.x-b.x,r.y-b.y)<r.r){rocks.splice(ri,1);bullets.splice(bi,1);score+=10;document.getElementById('s').textContent=score}})});rocks=rocks.filter(r=>r.y<h+50);if(over){x.fillStyle='#ff2a5f';x.font='bold 30px sans-serif';x.textAlign='center';x.fillText('SHIP DESTROYED — SCORE: '+score,w/2,h/2);x.fillStyle='#fff';x.font='16px sans-serif';x.fillText('Press SPACE to Relaunch',w/2,h/2+34)}requestAnimationFrame(loop)}loop();<\/script></body></html>`
      },
      {
        id: 'seed-quantum-matrix',
        name: 'Quantum Memory Matrix',
        description: 'Test your neural recall in a cybernetic grid puzzle. Match encrypted quantum glyphs in the fewest moves possible.',
        category: 'Puzzle',
        developer: 'Aether Mind Games',
        version: '1.2.0',
        tags: ['puzzle', 'brain', 'memory', 'cyber'],
        instructions: 'Click two tiles to reveal their cyber symbols. Match all pairs to decrypt the mainframe.',
        controls: 'Mouse Click or Touch Tap on Cards',
        releaseDate: '2026-02-18',
        visibility: 'PUBLIC',
        featured: false,
        approved: true,
        plays: 640,
        views: 1710,
        downloads: 95,
        ownerId: 'system',
        ownerName: 'Aether Mind Games',
        logo: 'https://placehold.co/200x200/081b18/ffd60a?text=QMM',
        thumbnail: 'https://placehold.co/640x360/081b18/ffd60a?text=QUANTUM+MEMORY+MATRIX',
        cover: 'https://placehold.co/1200x400/081b18/00f0ff?text=QUANTUM+MEMORY+MATRIX',
        screenshots: [],
        createdAt: Date.now() - 86400000 * 1,
        updatedAt: Date.now() - 3600000 * 6,
        htmlCode: `<!DOCTYPE html><html><head><style>body{background:#05060a;color:#fff;font-family:sans-serif;display:flex;flex-direction:column;align-items:center;justify-content:center;height:100vh;margin:0}h2{color:#00f0ff;margin-bottom:12px}.grid{display:grid;grid-template-columns:repeat(4,74px);gap:10px}.card{height:74px;background:#111629;border:2px solid #9d4edd;border-radius:12px;display:flex;align-items:center;justify-content:center;font-size:28px;cursor:pointer;transition:.2s}.card.open{background:#1d2847;border-color:#00f0ff;transform:scale(1.05)}</style></head><body><h2>QUANTUM MATRIX — MOVES: <span id="m">0</span></h2><div class="grid" id="g"></div><script>const icons=['⚡','🔥','💎','🚀','👾','🧬','🛡️','🌌'];let deck=[...icons,...icons].sort(()=>Math.random()-0.5),open=[],moves=0,matched=0;const g=document.getElementById('g');deck.forEach((sym,i)=>{const d=document.createElement('div');d.className='card';d.textContent='?';d.onclick=()=>{if(open.length===2||d.classList.contains('open'))return;d.classList.add('open');d.textContent=sym;open.push({d,sym});if(open.length===2){moves++;document.getElementById('m').textContent=moves;if(open[0].sym===open[1].sym){matched+=2;open=[];if(matched===deck.length)setTimeout(()=>alert('MATRIX DECRYPTED IN '+moves+' MOVES!'),200)}else{setTimeout(()=>{open.forEach(o=>{o.d.classList.remove('open');o.d.textContent='?'});open=[]},650)}}};g.appendChild(d)});<\/script></body></html>`
      }
    ];

    const DEFAULT_CATEGORIES = [
      'Action', 'Adventure', 'Arcade', 'Racing', 'Shooting',
      'Puzzle', 'Sports', 'Simulation', 'Strategy', 'Multiplayer',
      'Educational', 'Other'
    ];

    // ==================== MAIN APPLICATION CONTROLLER ====================
    const App = {
      // Firebase instances
      fbApp: null,
      auth: null,
      db: null,
      storage: null,
      isCloudConnected: false,

      // User & App State
      currentUser: null,
      userProfile: null,
      authMode: 'signin', // 'signin' | 'signup'
      currentRoute: 'home',
      viewMode: 'grid', // 'grid' | 'list'
      activeHomeSection: 'all',
      searchQuery: '',
      selectedCategory: 'ALL',
      sortBy: 'newest',
      minRatingFilter: 0,
      recentSearches: [],

      // Collections & Data
      games: [...SEED_GAMES],
      categories: [...DEFAULT_CATEGORIES],
      favorites: new Set(),
      notFavorites: new Set(),
      ratings: {}, // { gameId: { stars: 5, review: '...', userName: '...' } }
      allReviews: {}, // { gameId: [ { userId, userName, stars, review, createdAt } ] }
      comments: {}, // { gameId: [ { id, userId, userName, text, replies: [], createdAt } ] }
      continuePlaying: {}, // { gameId: { lastPlayed, playtimeSec } }
      customCollections: [], // [ { id, name, gameIds: [] } ]
      notifications: [
        { id: 'n1', text: 'Welcome to MY GAME LIBRARY 3D! Explore built-in games or upload your own HTML/ZIP builds.', time: 'Just now', read: false }
      ],
      reports: [],
      allUsers: [],
      platformSettings: {
        language: 'English (US)',
        autoplay: true,
        sound: true,
        quality: 'Ultra 3D',
        notificationsEnabled: true,
        maxUploadMB: 50
      },

      // Upload Wizard State
      uploadStep: 1,
      editingGameId: null,
      uploadDraftMedia: {
        logo: '',
        thumbnail: '',
        cover: '',
        screenshots: [],
        video: ''
      },
      extractedAssetMap: {},

      // Active Player State
      activeGame: null,
      playerPaused: false,
      playerTimerInterval: null,
      playerSeconds: 0,

      // ==================== INITIALIZATION ====================
      async init() {
        this.init3DBackground();
        this.startFiveSecondBootSplash();
        await this.initFirebase();
        this.populateCategorySelects();
        this.renderHeaderUser();
        this.renderNotifications();
        this.navigate('home');
      },

      startFiveSecondBootSplash() {
        const loader = document.getElementById('boot-loader');
        const countdownEl = document.getElementById('boot-countdown');
        if (!loader) return;

        let remaining = 5;
        const tick = setInterval(() => {
          remaining -= 1;
          if (countdownEl && remaining >= 0) {
            countdownEl.textContent = String(remaining);
          }
          if (remaining <= 0) {
            clearInterval(tick);
          }
        }, 1000);

        setTimeout(() => {
          clearInterval(tick);
          this.navigate('home');
          loader.style.opacity = '0';
          loader.style.pointerEvents = 'none';
          setTimeout(() => loader.remove(), 500);
        }, 5000);
      },

      async initFirebase() {
        if (!rawFirebaseConfig || !rawFirebaseConfig.apiKey) {
          this.isCloudConnected = false;
          this.updateCloudBadge(false);
          return;
        }
        try {
          this.fbApp = initializeApp(rawFirebaseConfig);
          this.auth = getAuth(this.fbApp);
          this.db = getFirestore(this.fbApp);
          this.storage = getStorage(this.fbApp);
          this.isCloudConnected = true;
          this.updateCloudBadge(true);

          // Rule 3: Authenticate before querying Firestore
          if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
            await signInWithCustomToken(this.auth, __initial_auth_token);
          } else {
            await signInAnonymously(this.auth);
          }

          onAuthStateChanged(this.auth, async (user) => {
            this.currentUser = user;
            if (user) {
              await this.syncUserProfileFromCloud(user);
              this.attachRealtimeListeners();
            }
            this.renderHeaderUser();
            this.renderCurrentView();
          });
        } catch (err) {
          console.error("Firebase initialization warning:", err);
          this.isCloudConnected = false;
          this.updateCloudBadge(false);
        }
      },

      updateCloudBadge(connected) {
        const badge = document.getElementById('cloud-status-badge');
        if (!badge) return;
        if (connected) {
          badge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-ping"></span> FIREBASE SYNCED`;
          badge.className = "hidden sm:inline-flex ml-2 items-center gap-1 text-[10px] font-semibold px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 border border-emerald-500/30";
        } else {
          badge.innerHTML = `<span class="w-1.5 h-1.5 rounded-full bg-neonYellow"></span> READY (CONFIGURE CLOUD IN SETTINGS)`;
          badge.className = "hidden sm:inline-flex ml-2 items-center gap-1 text-[10px] font-semibold px-2 py-0.5 rounded-full bg-neonYellow/15 text-neonYellow border border-neonYellow/30 cursor-pointer";
          badge.onclick = () => this.navigate('settings');
        }
      },

      async syncUserProfileFromCloud(user) {
        if (!this.db || !user) return;
        const userRef = doc(this.db, 'artifacts', appId, 'users', user.uid, 'profile', 'main');
        try {
          const snap = await getDoc(userRef);
          if (snap.exists()) {
            this.userProfile = snap.data();
          } else {
            this.userProfile = {
              uid: user.uid,
              email: user.email || 'player@mygamelibrary.io',
              displayName: user.displayName || 'Player ' + user.uid.slice(0, 5),
              username: 'player_' + user.uid.slice(0, 6).toLowerCase(),
              photoURL: user.photoURL || 'https://placehold.co/200x200/0d101b/00f0ff?text=P1',
              bannerURL: 'https://placehold.co/1200x320/0d101b/9d4edd?text=MY+GAME+LIBRARY+ARENA',
              bio: 'Exploring 3D web worlds and indie HTML5 games.',
              isPublic: true,
              isAdmin: true,
              followers: [],
              following: [],
              createdAt: Date.now()
            };
            await setDoc(userRef, this.userProfile);
          }
          // Also publish summary to public users directory
          const pubUserRef = doc(this.db, 'artifacts', appId, 'public', 'data', 'users', user.uid);
          await setDoc(pubUserRef, {
            uid: user.uid,
            displayName: this.userProfile.displayName,
            username: this.userProfile.username,
            photoURL: this.userProfile.photoURL,
            isAdmin: this.userProfile.isAdmin || false
          }, { merge: true });
        } catch (e) {
          console.warn("User profile sync note:", e);
        }
      },

      attachRealtimeListeners() {
        if (!this.db || !this.currentUser) return;

        // Public Games collection listener (Rule 1 & Rule 2 compliant)
        const gamesCol = collection(this.db, 'artifacts', appId, 'public', 'data', 'games');
        onSnapshot(gamesCol, (snapshot) => {
          const cloudGames = [];
          snapshot.forEach(d => cloudGames.push({ id: d.id, ...d.data() }));
          // Merge seeded starter games with cloud games
          const mergedMap = new Map();
          SEED_GAMES.forEach(g => mergedMap.set(g.id, g));
          cloudGames.forEach(g => mergedMap.set(g.id, g));
          this.games = Array.from(mergedMap.values());
          this.renderCurrentView();
        }, (err) => console.warn("Games listener error:", err));

        // User private preferences (favorites, notFavorites, ratings)
        const prefsRef = doc(this.db, 'artifacts', appId, 'users', this.currentUser.uid, 'preferences', 'state');
        onSnapshot(prefsRef, (snap) => {
          if (snap.exists()) {
            const data = snap.data();
            this.favorites = new Set(data.favorites || []);
            this.notFavorites = new Set(data.notFavorites || []);
            this.ratings = data.ratings || {};
            this.continuePlaying = data.continuePlaying || {};
            this.customCollections = data.customCollections || [];
            this.renderCurrentView();
          }
        }, (err) => console.warn("Prefs listener error:", err));

        // Public users list for Admin Panel
        const usersCol = collection(this.db, 'artifacts', appId, 'public', 'data', 'users');
        onSnapshot(usersCol, (snap) => {
          const list = [];
          snap.forEach(d => list.push(d.data()));
          this.allUsers = list;
        }, (err) => console.warn("Users listener error:", err));
      },

      async saveUserPreferencesToCloud() {
        if (!this.db || !this.currentUser) return;
        try {
          const prefsRef = doc(this.db, 'artifacts', appId, 'users', this.currentUser.uid, 'preferences', 'state');
          await setDoc(prefsRef, {
            favorites: Array.from(this.favorites),
            notFavorites: Array.from(this.notFavorites),
            ratings: this.ratings,
            continuePlaying: this.continuePlaying,
            customCollections: this.customCollections
          }, { merge: true });
        } catch (e) {
          console.warn("Save preferences error:", e);
        }
      },

      // ==================== AUTHENTICATION HANDLERS ====================
      openAuthModal(mode = 'signin') {
        this.authMode = mode;
        const isSignUp = mode === 'signup';
        document.getElementById('auth-modal-title').textContent = isSignUp ? 'CREATE PLAYER ACCOUNT' : 'PLAYER SIGN IN';
        document.getElementById('auth-submit-btn').textContent = isSignUp ? 'REGISTER & SYNC' : 'SIGN IN';
        document.getElementById('signup-extra-fields').classList.toggle('hidden', !isSignUp);
        document.getElementById('auth-switch-text').textContent = isSignUp ? 'Already have an account?' : "Don't have an account?";
        document.getElementById('auth-switch-btn').textContent = isSignUp ? 'Sign In' : 'Create Account';
        document.getElementById('auth-modal').classList.remove('hidden');
      },

      toggleAuthMode() {
        this.openAuthModal(this.authMode === 'signin' ? 'signup' : 'signin');
      },

      async handleAuthSubmit(e) {
        e.preventDefault();
        const email = document.getElementById('auth-email').value.trim();
        const password = document.getElementById('auth-password').value;
        const displayName = document.getElementById('auth-displayname').value.trim() || email.split('@')[0];
        const username = (document.getElementById('auth-username').value.trim() || displayName.toLowerCase().replace(/[^a-z0-9_]/g, '_'));

        if (!this.isCloudConnected || !this.auth) {
          // Local session profile activation when Firebase keys haven't been pasted yet
          this.currentUser = { uid: 'local-' + Date.now(), email, isAnonymous: false };
          this.userProfile = {
            uid: this.currentUser.uid,
            email,
            displayName,
            username,
            photoURL: 'https://placehold.co/200x200/0d101b/00f0ff?text=' + displayName.slice(0, 2).toUpperCase(),
            bannerURL: 'https://placehold.co/1200x320/0d101b/9d4edd?text=MY+GAME+LIBRARY+ARENA',
            bio: '3D Game Creator & Explorer',
            isPublic: true,
            isAdmin: true,
            followers: [],
            following: []
          };
          this.closeModal('auth-modal');
          this.renderHeaderUser();
          this.renderCurrentView();
          this.toast(`Signed in as ${displayName}! Connect Firebase in Settings for multi-device cloud sync.`, 'success');
          return;
        }

        try {
          if (this.authMode === 'signup') {
            const cred = await createUserWithEmailAndPassword(this.auth, email, password);
            this.userProfile = {
              uid: cred.user.uid,
              email,
              displayName,
              username,
              photoURL: 'https://placehold.co/200x200/0d101b/00f0ff?text=' + displayName.slice(0, 2).toUpperCase(),
              bannerURL: 'https://placehold.co/1200x320/0d101b/9d4edd?text=MY+GAME+LIBRARY+ARENA',
              bio: 'Passionate gamer on MY GAME LIBRARY.',
              isPublic: true,
              isAdmin: true,
              followers: [],
              following: [],
              createdAt: Date.now()
            };
            await setDoc(doc(this.db, 'artifacts', appId, 'users', cred.user.uid, 'profile', 'main'), this.userProfile);
            this.toast('Account created & synced to Firebase!', 'success');
          } else {
            await signInWithEmailAndPassword(this.auth, email, password);
            this.toast('Welcome back to MY GAME LIBRARY!', 'success');
          }
          this.closeModal('auth-modal');
          this.renderHeaderUser();
        } catch (err) {
          this.toast(err.message, 'error');
        }
      },

      async signInWithGoogle() {
        if (!this.isCloudConnected || !this.auth) {
          this.toast('Enter your Firebase Config in Settings first to enable Google OAuth popup.', 'warning');
          this.closeModal('auth-modal');
          this.navigate('settings');
          return;
        }
        try {
          const provider = new GoogleAuthProvider();
          await signInWithPopup(this.auth, provider);
          this.closeModal('auth-modal');
          this.toast('Signed in with Google!', 'success');
        } catch (err) {
          this.toast('Google Sign-In: ' + err.message, 'error');
        }
      },

      async logoutUser() {
        if (this.auth && this.isCloudConnected) {
          await signOut(this.auth);
        }
        this.currentUser = null;
        this.userProfile = null;
        this.renderHeaderUser();
        this.navigate('home');
        this.toast('Signed out successfully.', 'info');
      },

      renderHeaderUser() {
        const container = document.getElementById('header-user-area');
        if (!container) return;
        const profile = this.getActiveProfile();
        if (this.currentUser && !this.currentUser.isAnonymous) {
          container.innerHTML = `
            <button onclick="App.navigate('profile')" class="flex items-center gap-2 pl-1.5 pr-3 py-1 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 transition">
              <img src="${profile.photoURL}" onerror="this.src='https://placehold.co/100x100/0d101b/00f0ff?text=P'" class="w-8 h-8 rounded-lg object-cover border border-neonBlue/50" />
              <span class="hidden md:inline text-xs font-bold max-w-[100px] truncate">${this.escapeHTML(profile.displayName)}</span>
            </button>
          `;
        } else {
          container.innerHTML = `
            <button onclick="App.openAuthModal('signin')" class="px-3.5 py-2 rounded-xl bg-white/10 hover:bg-neonBlue hover:text-black text-xs font-bold transition">
              Sign In
            </button>
          `;
        }
      },

      getActiveProfile() {
        if (this.userProfile) return this.userProfile;
        return {
          uid: this.currentUser?.uid || 'guest',
          email: 'guest@mygamelibrary.io',
          displayName: 'Guest Commander',
          username: 'guest_player',
          photoURL: 'https://placehold.co/200x200/0d101b/00f0ff?text=GC',
          bannerURL: 'https://placehold.co/1200x320/0d101b/9d4edd?text=MY+GAME+LIBRARY+3D',
          bio: 'Sign in to customize your profile banner, bio, and sync games across devices.',
          isPublic: true,
          isAdmin: true,
          followers: [],
          following: []
        };
      },

      // ==================== NAVIGATION & VIEWS ====================
      navigate(route) {
        this.currentRoute = route;
        document.querySelectorAll('.nav-btn, .mobile-nav-btn').forEach(btn => {
          const active = btn.getAttribute('data-nav') === route;
          btn.classList.toggle('bg-neonBlue/20', active);
          btn.classList.toggle('text-neonBlue', active);
          btn.classList.toggle('border', active);
          btn.classList.toggle('border-neonBlue/40', active);
        });
        this.renderCurrentView();
        window.scrollTo({ top: 0, behavior: 'smooth' });
      },

      renderCurrentView() {
        const container = document.getElementById('view-container');
        if (!container) return;

        switch (this.currentRoute) {
          case 'home':
            container.innerHTML = this.renderHomeView();
            break;
          case 'favorite':
            container.innerHTML = this.renderFilteredLibraryView('FAVORITE GAMES', 'Your personal curated collection of loved games.', g => this.favorites.has(g.id), 'fa-heart text-neonRed');
            break;
          case 'fivestar':
            container.innerHTML = this.renderFiveStarView();
            break;
          case 'notfavorite':
            container.innerHTML = this.renderFilteredLibraryView('NOT FAVORITE / HIDDEN GAMES', 'Games you marked as disliked or hidden from your main feed.', g => this.notFavorites.has(g.id), 'fa-thumbs-down text-slate-400', true);
            break;
          case 'profile':
            container.innerHTML = this.renderProfileView();
            break;
          case 'mygames':
            container.innerHTML = this.renderMyGamesView();
            break;
          case 'admin':
            container.innerHTML = this.renderAdminView();
            break;
          case 'settings':
            container.innerHTML = this.renderSettingsView();
            break;
          default:
            container.innerHTML = this.renderHomeView();
        }
        this.bind3DCardTilts();
      },

      // ==================== HOME PAGE VIEW ====================
      renderHomeView() {
        const now = Date.now();
        // Filter visible public games (or scheduled games whose time has arrived)
        let visibleGames = this.games.filter(g => {
          if (this.notFavorites.has(g.id)) return false;
          if (g.approved === false) return false;
          if (g.visibility === 'PUBLIC') return true;
          if (g.visibility === 'SCHEDULED' && g.scheduledTime && new Date(g.scheduledTime).getTime() <= now) return true;
          return false;
        });

        // Apply Search & Filters
        if (this.searchQuery) {
          const q = this.searchQuery.toLowerCase();
          visibleGames = visibleGames.filter(g =>
            g.name.toLowerCase().includes(q) ||
            g.developer.toLowerCase().includes(q) ||
            g.category.toLowerCase().includes(q) ||
            (g.tags || []).some(t => t.toLowerCase().includes(q))
          );
        }
        if (this.selectedCategory !== 'ALL') {
          visibleGames = visibleGames.filter(g => g.category === this.selectedCategory);
        }
        if (this.minRatingFilter > 0) {
          visibleGames = visibleGames.filter(g => this.getGameAverageRating(g.id) >= this.minRatingFilter);
        }

        // Section Tabs Filtering
        switch (this.activeHomeSection) {
          case 'featured':
            visibleGames = visibleGames.filter(g => g.featured);
            break;
          case 'trending':
          case 'popular':
          case 'mostplayed':
            visibleGames.sort((a, b) => (b.plays || 0) - (a.plays || 0));
            break;
          case 'toprated':
            visibleGames.sort((a, b) => this.getGameAverageRating(b.id) - this.getGameAverageRating(a.id));
            break;
          case 'recent':
          case 'new':
            visibleGames.sort((a, b) => (b.createdAt || 0) - (a.createdAt || 0));
            break;
          case 'updated':
            visibleGames.sort((a, b) => (b.updatedAt || b.createdAt || 0) - (a.updatedAt || a.createdAt || 0));
            break;
          case 'continue':
            visibleGames = visibleGames.filter(g => this.continuePlaying[g.id]);
            break;
        }

        // Explicit Sort Override
        if (this.sortBy === 'plays') visibleGames.sort((a, b) => (b.plays || 0) - (a.plays || 0));
        if (this.sortBy === 'rating') visibleGames.sort((a, b) => this.getGameAverageRating(b.id) - this.getGameAverageRating(a.id));
        if (this.sortBy === 'az') visibleGames.sort((a, b) => a.name.localeCompare(b.name));

        const featuredHero = this.games.find(g => g.featured) || this.games[0];

        const sections = [
          { id: 'all', label: 'All Games' },
          { id: 'featured', label: 'Featured' },
          { id: 'trending', label: 'Trending' },
          { id: 'popular', label: 'Popular' },
          { id: 'recent', label: 'Recently Added' },
          { id: 'new', label: 'New Releases' },
          { id: 'mostplayed', label: 'Most Played' },
          { id: 'toprated', label: 'Top Rated' },
          { id: 'recommended', label: 'Recommended' },
          { id: 'updated', label: 'Recently Updated' },
          { id: 'continue', label: 'Continue Playing' }
        ];

        return `
          <!-- Featured 3D Hero Showcase -->
          ${featuredHero ? `
          <section class="neon-border-wrap mb-7 shadow-2xl">
            <div class="neon-border-inner relative overflow-hidden p-5 sm:p-8 flex flex-col md:flex-row items-center justify-between gap-6">
              <img src="${featuredHero.cover || featuredHero.thumbnail}" alt="${this.escapeHTML(featuredHero.name)}" class="absolute inset-0 w-full h-full object-cover opacity-25 pointer-events-none" />
              <div class="relative z-10 max-w-2xl">
                <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-neonRed/20 border border-neonRed/40 text-neonRed text-[11px] font-display font-bold mb-3">
                  <i class="fa-solid fa-fire"></i> FEATURED 3D EXPERIENCE
                </div>
                <h1 class="font-display text-2xl sm:text-4xl font-black tracking-tight mb-2">${this.escapeHTML(featuredHero.name)}</h1>
                <p class="text-xs sm:text-sm text-slate-300 dark:text-slate-300 text-slate-700 mb-4 line-clamp-2">${this.escapeHTML(featuredHero.description)}</p>
                <div class="flex flex-wrap items-center gap-3">
                  <button onclick="App.launchGame('${featuredHero.id}')" class="px-6 py-3 rounded-xl bg-gradient-to-r from-neonBlue to-neonPurple text-black font-display font-black text-xs sm:text-sm shadow-lg shadow-neonBlue/30 hover:scale-105 transition flex items-center gap-2">
                    <i class="fa-solid fa-play"></i> PLAY NOW
                  </button>
                  <button onclick="App.openGameDetails('${featuredHero.id}')" class="px-4 py-3 rounded-xl bg-white/10 hover:bg-white/20 text-xs sm:text-sm font-bold transition">
                    Details & Reviews
                  </button>
                  <span class="text-xs text-neonYellow font-bold"><i class="fa-solid fa-star"></i> ${this.getGameAverageRating(featuredHero.id).toFixed(1)} • ${(featuredHero.plays || 0).toLocaleString()} Plays</span>
                </div>
              </div>
              <div class="relative z-10 w-full md:w-72 aspect-video rounded-2xl overflow-hidden border-2 border-neonBlue/40 shadow-2xl">
                <img src="${featuredHero.thumbnail}" class="w-full h-full object-cover" />
              </div>
            </div>
          </section>` : ''}

          <!-- Search, Discovery & Filter Bar -->
          <section class="glass-panel rounded-2xl p-4 mb-6 space-y-3">
            <div class="flex flex-col md:flex-row gap-3">
              <!-- Search Input -->
              <div class="relative flex-1">
                <i class="fa-solid fa-magnifying-glass absolute left-3.5 top-1/2 -translate-y-1/2 text-slate-400 text-sm"></i>
                <input type="text" value="${this.escapeHTML(this.searchQuery)}" oninput="App.handleSearchInput(this.value)" placeholder="Search games by name, developer, category, or tags..." class="w-full pl-10 pr-4 py-2.5 rounded-xl bg-black/40 dark:bg-black/50 bg-slate-100 border border-white/15 text-sm focus:border-neonBlue outline-none" />
              </div>

              <!-- Category Filter -->
              <select onchange="App.selectedCategory=this.value; App.renderCurrentView()" class="px-3.5 py-2.5 rounded-xl bg-black/50 dark:bg-black/60 bg-slate-100 border border-white/15 text-xs font-semibold outline-none">
                <option value="ALL">All Categories</option>
                ${this.categories.map(c => `<option value="${this.escapeHTML(c)}" ${this.selectedCategory === c ? 'selected' : ''}>${this.escapeHTML(c)}</option>`).join('')}
              </select>

              <!-- Rating Filter -->
              <select onchange="App.minRatingFilter=Number(this.value); App.renderCurrentView()" class="px-3.5 py-2.5 rounded-xl bg-black/50 dark:bg-black/60 bg-slate-100 border border-white/15 text-xs font-semibold outline-none">
                <option value="0" ${this.minRatingFilter === 0 ? 'selected' : ''}>Any Rating</option>
                <option value="4" ${this.minRatingFilter === 4 ? 'selected' : ''}>4★ & Above</option>
                <option value="5" ${this.minRatingFilter === 5 ? 'selected' : ''}>5★ Only</option>
              </select>

              <!-- Sort -->
              <select onchange="App.sortBy=this.value; App.renderCurrentView()" class="px-3.5 py-2.5 rounded-xl bg-black/50 dark:bg-black/60 bg-slate-100 border border-white/15 text-xs font-semibold outline-none">
                <option value="newest" ${this.sortBy === 'newest' ? 'selected' : ''}>Sort: Newest</option>
                <option value="plays" ${this.sortBy === 'plays' ? 'selected' : ''}>Sort: Most Played</option>
                <option value="rating" ${this.sortBy === 'rating' ? 'selected' : ''}>Sort: Top Rated</option>
                <option value="az" ${this.sortBy === 'az' ? 'selected' : ''}>Sort: A - Z</option>
              </select>

              <!-- Grid / List Toggle -->
              <div class="flex rounded-xl overflow-hidden border border-white/15">
                <button onclick="App.viewMode='grid'; App.renderCurrentView()" class="px-3.5 py-2 text-xs font-bold ${this.viewMode === 'grid' ? 'bg-neonBlue text-black' : 'bg-white/5'}"><i class="fa-solid fa-grip"></i></button>
                <button onclick="App.viewMode='list'; App.renderCurrentView()" class="px-3.5 py-2 text-xs font-bold ${this.viewMode === 'list' ? 'bg-neonBlue text-black' : 'bg-white/5'}"><i class="fa-solid fa-list"></i></button>
              </div>
            </div>

            <!-- Horizontal Discovery Section Pills -->
            <div class="flex items-center gap-2 overflow-x-auto pb-1">
              ${sections.map(s => `
                <button onclick="App.activeHomeSection='${s.id}'; App.renderCurrentView()" class="whitespace-nowrap px-3.5 py-1.5 rounded-xl text-xs font-bold transition ${this.activeHomeSection === s.id ? 'bg-gradient-to-r from-neonPurple to-neonBlue text-white shadow-md' : 'bg-white/5 hover:bg-white/10 text-slate-400'}">
                  ${s.label}
                </button>
              `).join('')}
            </div>
          </section>

          <!-- Game Cards Grid / List -->
          ${visibleGames.length === 0 ? `
            <div class="glass-panel rounded-3xl p-12 text-center">
              <i class="fa-solid fa-ghost text-4xl text-neonPurple mb-3"></i>
              <h3 class="font-display text-lg font-bold">No Games Found</h3>
              <p class="text-xs text-slate-400 mt-1">Try adjusting your filters or upload a new HTML5 game to the library.</p>
              <button onclick="App.openUploadModal()" class="mt-4 px-5 py-2.5 rounded-xl bg-neonBlue text-black font-bold text-xs">Upload First Game</button>
            </div>
          ` : `
            <div class="${this.viewMode === 'grid' ? 'grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5' : 'space-y-3'}">
              ${visibleGames.map(g => this.renderGameCard(g)).join('')}
            </div>
          `}
        `;
      },

      renderGameCard(game, options = {}) {
        const isFav = this.favorites.has(game.id);
        const avgRating = this.getGameAverageRating(game.id);
        const userStars = this.ratings[game.id]?.stars || 0;

        if (this.viewMode === 'list' && !options.forceGrid) {
          return `
            <div class="glass-panel rounded-2xl p-3.5 flex flex-col sm:flex-row items-center justify-between gap-4 border border-white/10 hover:border-neonBlue/50 transition">
              <div class="flex items-center gap-4 w-full sm:w-auto">
                <img src="${game.thumbnail}" onerror="this.src='https://placehold.co/320x180/0d101b/00f0ff?text=GAME'" class="w-28 h-16 rounded-xl object-cover shrink-0" />
                <div>
                  <div class="flex items-center gap-2">
                    <h3 class="font-display text-sm font-bold">${this.escapeHTML(game.name)}</h3>
                    <span class="text-[10px] px-2 py-0.5 rounded-full bg-neonPurple/20 text-neonPurple font-bold">${this.escapeHTML(game.category)}</span>
                  </div>
                  <p class="text-xs text-slate-400 line-clamp-1 mt-0.5">${this.escapeHTML(game.description)}</p>
                  <div class="flex items-center gap-3 text-[11px] text-slate-400 mt-1">
                    <span><i class="fa-solid fa-code text-neonBlue"></i> ${this.escapeHTML(game.developer)}</span>
                    <span class="text-neonYellow"><i class="fa-solid fa-star"></i> ${avgRating.toFixed(1)}</span>
                    <span><i class="fa-solid fa-play"></i> ${game.plays || 0}</span>
                  </div>
                </div>
              </div>
              <div class="flex items-center gap-2 w-full sm:w-auto justify-end">
                <button onclick="App.toggleFavorite('${game.id}')" class="w-9 h-9 rounded-xl bg-white/5 hover:bg-neonRed/20 flex items-center justify-center ${isFav ? 'text-neonRed' : 'text-slate-400'}">
                  <i class="fa-solid fa-heart"></i>
                </button>
                <button onclick="App.openGameDetails('${game.id}')" class="px-3 py-2 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-bold">Details</button>
                <button onclick="App.launchGame('${game.id}')" class="px-4 py-2 rounded-xl bg-gradient-to-r from-neonBlue to-neonPurple text-black font-display font-bold text-xs">PLAY</button>
              </div>
            </div>
          `;
        }

        return `
          <div class="perspective-container">
            <div class="game-card-3d glass-panel rounded-2xl overflow-hidden border border-white/10 flex flex-col h-full group">
              <!-- Animated Cover & 3D Floating Logo -->
              <div class="relative aspect-video overflow-hidden bg-black">
                <img src="${game.thumbnail}" onerror="this.src='https://placehold.co/640x360/0d101b/00f0ff?text=3D+GAME'" alt="${this.escapeHTML(game.name)}" class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500" />
                <div class="absolute inset-0 bg-gradient-to-t from-obsidian via-transparent to-black/30"></div>

                <!-- Top Badges -->
                <div class="absolute top-2.5 left-2.5 flex items-center gap-1.5">
                  <span class="px-2.5 py-0.5 rounded-lg bg-black/75 backdrop-blur-md border border-neonBlue/40 text-neonBlue text-[10px] font-display font-bold">
                    ${this.escapeHTML(game.category)}
                  </span>
                  ${game.featured ? `<span class="px-2 py-0.5 rounded-lg bg-neonRed text-white text-[10px] font-bold">HOT</span>` : ''}
                </div>

                <!-- Quick Favorite & Not-Favorite Actions -->
                <div class="absolute top-2.5 right-2.5 flex gap-1.5">
                  <button onclick="App.toggleFavorite('${game.id}')" title="Favorite" class="w-8 h-8 rounded-xl bg-black/70 backdrop-blur-md border border-white/15 flex items-center justify-center transition hover:scale-110 ${isFav ? 'text-neonRed' : 'text-white'}">
                    <i class="fa-solid fa-heart text-xs"></i>
                  </button>
                  <button onclick="App.openShareModal('${game.id}')" title="Share & QR" class="w-8 h-8 rounded-xl bg-black/70 backdrop-blur-md border border-white/15 text-white flex items-center justify-center transition hover:scale-110 hover:text-neonBlue">
                    <i class="fa-solid fa-share-nodes text-xs"></i>
                  </button>
                </div>

                <!-- 3D Floating Logo Emblem -->
                ${game.logo ? `
                  <img src="${game.logo}" onerror="this.style.display='none'" class="card-3d-pop absolute bottom-2.5 left-3 w-11 h-11 rounded-xl object-cover border-2 border-neonPurple shadow-lg" />
                ` : ''}

                <!-- Rating Pill -->
                <div class="absolute bottom-2.5 right-3 px-2 py-0.5 rounded-lg bg-black/80 text-neonYellow text-xs font-bold flex items-center gap-1">
                  <i class="fa-solid fa-star"></i> ${avgRating.toFixed(1)}
                </div>
              </div>

              <!-- Card Body -->
              <div class="p-4 flex-1 flex flex-col justify-between">
                <div>
                  <h3 onclick="App.openGameDetails('${game.id}')" class="font-display text-base font-bold cursor-pointer hover:text-neonBlue transition line-clamp-1">
                    ${this.escapeHTML(game.name)}
                  </h3>
                  <p class="text-[11px] text-slate-400 mt-0.5">by <span class="text-neonPurple font-semibold">${this.escapeHTML(game.developer)}</span> • v${this.escapeHTML(game.version || '1.0')}</p>
                  <p class="text-xs text-slate-400 mt-2 line-clamp-2">${this.escapeHTML(game.description)}</p>
                </div>

                <div class="mt-4 pt-3 border-t border-white/10">
                  <!-- Interactive 1-5 Star Quick Bar -->
                  <div class="flex items-center justify-between mb-3">
                    <div class="flex items-center gap-1" title="Rate 1 to 5 Stars">
                      ${[1, 2, 3, 4, 5].map(st => `
                        <button onclick="App.rateGame('${game.id}', ${st})" class="text-xs transition hover:scale-125 ${st <= userStars ? 'text-neonYellow' : 'text-slate-600 hover:text-neonYellow'}">
                          <i class="fa-solid fa-star"></i>
                        </button>
                      `).join('')}
                    </div>
                    <span class="text-[11px] text-slate-400"><i class="fa-solid fa-gamepad text-neonBlue mr-1"></i>${(game.plays || 0).toLocaleString()} plays</span>
                  </div>

                  <div class="flex items-center gap-2">
                    <button onclick="App.launchGame('${game.id}')" class="flex-1 py-2.5 rounded-xl bg-gradient-to-r from-neonBlue via-neonPurple to-neonRed text-white font-display font-bold text-xs tracking-wider shadow-md hover:brightness-110 active:scale-95 transition flex items-center justify-center gap-1.5">
                      <i class="fa-solid fa-play"></i> PLAY NOW
                    </button>
                    <button onclick="App.openGameDetails('${game.id}')" class="px-3 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-bold transition" title="Game Details & Comments">
                      <i class="fa-solid fa-circle-info"></i>
                    </button>
                    ${options.showRestore ? `
                      <button onclick="App.restoreNotFavorite('${game.id}')" class="px-3 py-2.5 rounded-xl bg-emerald-500/20 text-emerald-400 text-xs font-bold" title="Restore Game">
                        Restore
                      </button>
                    ` : `
                      <button onclick="App.toggleNotFavorite('${game.id}')" class="px-3 py-2.5 rounded-xl bg-white/5 hover:bg-neonRed/20 text-slate-400 hover:text-neonRed text-xs transition" title="Hide / Not Favorite">
                        <i class="fa-solid fa-thumbs-down"></i>
                      </button>
                    `}
                  </div>
                </div>
              </div>
            </div>
          </div>
        `;
      },

      // ==================== FAVORITE & NOT FAVORITE PAGES ====================
      renderFilteredLibraryView(title, subtitle, predicate, iconClass, showRestore = false) {
        const list = this.games.filter(predicate);
        return `
          <div class="mb-6 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
            <div>
              <h1 class="font-display text-2xl sm:text-3xl font-black flex items-center gap-3">
                <i class="fa-solid ${iconClass}"></i> ${title}
              </h1>
              <p class="text-xs text-slate-400 mt-1">${subtitle}</p>
            </div>
            <span class="px-3.5 py-1.5 rounded-xl bg-white/5 border border-white/10 text-xs font-bold">${list.length} Games</span>
          </div>
          ${list.length === 0 ? `
            <div class="glass-panel rounded-3xl p-12 text-center">
              <p class="text-sm text-slate-400">No games in this collection yet.</p>
              <button onclick="App.navigate('home')" class="mt-4 px-5 py-2.5 rounded-xl bg-neonBlue text-black font-bold text-xs">Explore Library</button>
            </div>
          ` : `
            <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
              ${list.map(g => this.renderGameCard(g, { showRestore, forceGrid: true })).join('')}
            </div>
          `}
        `;
      },

      // ==================== 5-STAR PAGE ====================
      renderFiveStarView() {
        const fiveStarGames = this.games.filter(g => this.getGameAverageRating(g.id) >= 4.5 || this.ratings[g.id]?.stars === 5);
        return `
          <div class="mb-6">
            <h1 class="font-display text-2xl sm:text-3xl font-black flex items-center gap-3 text-neonYellow">
              <i class="fa-solid fa-star"></i> 5-STAR HALL OF FAME
            </h1>
            <p class="text-xs text-slate-400 mt-1">Top-rated masterpieces & your personal 5-star rated games.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-4 mb-6">
            <div class="glass-panel rounded-2xl p-4 border border-neonYellow/30">
              <div class="text-xs text-slate-400">5-Star Games</div>
              <div class="font-display text-2xl font-black text-neonYellow mt-1">${fiveStarGames.length}</div>
            </div>
            <div class="glass-panel rounded-2xl p-4 border border-neonBlue/30">
              <div class="text-xs text-slate-400">Games You Rated</div>
              <div class="font-display text-2xl font-black text-neonBlue mt-1">${Object.keys(this.ratings).length}</div>
            </div>
            <div class="glass-panel rounded-2xl p-4 border border-neonPurple/30">
              <div class="text-xs text-slate-400">Community Average</div>
              <div class="font-display text-2xl font-black text-neonPurple mt-1">4.8 ★</div>
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
            ${fiveStarGames.map(g => this.renderGameCard(g, { forceGrid: true })).join('')}
          </div>
        `;
      },

      // ==================== PROFILE PAGE ====================
      renderProfileView() {
        const p = this.getActiveProfile();
        const myUploaded = this.games.filter(g => g.ownerId === p.uid || g.ownerId === 'system');
        const totalPlays = myUploaded.reduce((acc, g) => acc + (g.plays || 0), 0);
        const totalViews = myUploaded.reduce((acc, g) => acc + (g.views || 0), 0);

        return `
          <div class="neon-border-wrap mb-7">
            <div class="neon-border-inner overflow-hidden">
              <!-- Profile Banner -->
              <div class="relative h-44 sm:h-56 bg-gradient-to-r from-neonRed/30 via-neonPurple/30 to-neonBlue/30">
                <img src="${p.bannerURL}" onerror="this.src='https://placehold.co/1200x320/0d101b/9d4edd?text=MY+GAME+LIBRARY'" class="w-full h-full object-cover" />
                <label class="cursor-pointer absolute top-3 right-3 px-3 py-1.5 rounded-xl bg-black/70 backdrop-blur-md border border-white/20 text-xs font-bold text-white hover:border-neonBlue">
                  <i class="fa-solid fa-camera mr-1"></i> Change Banner
                  <input type="file" accept="image/*" onchange="App.updateProfileImage(event, 'bannerURL')" class="hidden" />
                </label>
              </div>

              <!-- Profile Details Header -->
              <div class="p-5 sm:p-7 -mt-14 relative z-10 flex flex-col md:flex-row md:items-end justify-between gap-4">
                <div class="flex flex-col sm:flex-row sm:items-end gap-4">
                  <div class="relative w-24 h-24 sm:w-28 sm:h-28 rounded-2xl overflow-hidden border-4 border-obsidian bg-cybercard shadow-xl">
                    <img src="${p.photoURL}" onerror="this.src='https://placehold.co/200x200/0d101b/00f0ff?text=P1'" class="w-full h-full object-cover" />
                    <label class="cursor-pointer absolute inset-0 bg-black/60 opacity-0 hover:opacity-100 flex items-center justify-center text-xs font-bold text-white transition">
                      <i class="fa-solid fa-pen"></i>
                      <input type="file" accept="image/*" onchange="App.updateProfileImage(event, 'photoURL')" class="hidden" />
                    </label>
                  </div>
                  <div>
                    <div class="flex items-center gap-2">
                      <h1 class="font-display text-xl sm:text-2xl font-black">${this.escapeHTML(p.displayName)}</h1>
                      <span class="px-2 py-0.5 rounded-full text-[10px] font-bold ${p.isPublic ? 'bg-emerald-500/20 text-emerald-400' : 'bg-neonRed/20 text-neonRed'}">
                        ${p.isPublic ? 'PUBLIC PROFILE' : 'PRIVATE PROFILE'}
                      </span>
                    </div>
                    <p class="text-xs text-neonBlue font-mono">@${this.escapeHTML(p.username)}</p>
                    <p class="text-xs text-slate-400 mt-1 max-w-xl">${this.escapeHTML(p.bio)}</p>
                  </div>
                </div>

                <div class="flex flex-wrap gap-2">
                  <button onclick="App.toggleEditProfileForm()" class="px-4 py-2 rounded-xl bg-white/10 hover:bg-white/20 text-xs font-bold">
                    <i class="fa-solid fa-user-pen mr-1"></i> Edit Profile
                  </button>
                  <button onclick="App.removeProfilePhoto()" class="px-3 py-2 rounded-xl bg-white/5 hover:bg-neonRed/20 text-xs text-slate-300">
                    Remove Photo
                  </button>
                  ${this.currentUser && !this.currentUser.isAnonymous ? `
                    <button onclick="App.logoutUser()" class="px-4 py-2 rounded-xl bg-neonRed/20 border border-neonRed/40 text-neonRed text-xs font-bold">
                      Logout
                    </button>
                  ` : `
                    <button onclick="App.openAuthModal('signin')" class="px-4 py-2 rounded-xl bg-neonBlue text-black text-xs font-bold">
                      Sign In / Sync
                    </button>
                  `}
                </div>
              </div>

              <!-- Edit Profile Inline Form -->
              <div id="edit-profile-panel" class="hidden px-5 sm:px-7 pb-6 border-t border-white/10 pt-4">
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-3">
                  <div>
                    <label class="block text-[11px] font-bold text-slate-400 mb-1">Display Name</label>
                    <input type="text" id="prof-edit-name" value="${this.escapeHTML(p.displayName)}" class="w-full px-3 py-2 rounded-xl bg-black/50 border border-white/15 text-xs text-white" />
                  </div>
                  <div>
                    <label class="block text-[11px] font-bold text-slate-400 mb-1">Unique Username</label>
                    <input type="text" id="prof-edit-user" value="${this.escapeHTML(p.username)}" class="w-full px-3 py-2 rounded-xl bg-black/50 border border-white/15 text-xs text-white" />
                  </div>
                  <div>
                    <label class="block text-[11px] font-bold text-slate-400 mb-1">Privacy</label>
                    <select id="prof-edit-privacy" class="w-full px-3 py-2 rounded-xl bg-black/60 border border-white/15 text-xs text-white">
                      <option value="public" ${p.isPublic ? 'selected' : ''}>Public Profile</option>
                      <option value="private" ${!p.isPublic ? 'selected' : ''}>Private Profile</option>
                    </select>
                  </div>
                </div>
                <div class="mb-3">
                  <label class="block text-[11px] font-bold text-slate-400 mb-1">Bio</label>
                  <input type="text" id="prof-edit-bio" value="${this.escapeHTML(p.bio)}" class="w-full px-3 py-2 rounded-xl bg-black/50 border border-white/15 text-xs text-white" />
                </div>
                <button onclick="App.saveProfileEdits()" class="px-5 py-2 rounded-xl bg-neonBlue text-black font-bold text-xs">Save Profile Changes</button>
              </div>

              <!-- Stats Bar -->
              <div class="grid grid-cols-2 sm:grid-cols-6 border-t border-white/10 bg-black/30">
                <div class="p-4 text-center border-r border-white/5">
                  <div class="font-display text-lg font-black text-neonBlue">${myUploaded.length}</div>
                  <div class="text-[10px] uppercase text-slate-400">Uploaded</div>
                </div>
                <div class="p-4 text-center border-r border-white/5">
                  <div class="font-display text-lg font-black text-neonRed">${this.favorites.size}</div>
                  <div class="text-[10px] uppercase text-slate-400">Favorites</div>
                </div>
                <div class="p-4 text-center border-r border-white/5">
                  <div class="font-display text-lg font-black text-neonYellow">${Object.values(this.ratings).filter(r => r.stars === 5).length}</div>
                  <div class="text-[10px] uppercase text-slate-400">5-Star</div>
                </div>
                <div class="p-4 text-center border-r border-white/5">
                  <div class="font-display text-lg font-black text-neonPurple">${totalPlays.toLocaleString()}</div>
                  <div class="text-[10px] uppercase text-slate-400">Total Plays</div>
                </div>
                <div class="p-4 text-center border-r border-white/5">
                  <div class="font-display text-lg font-black text-emerald-400">${totalViews.toLocaleString()}</div>
                  <div class="text-[10px] uppercase text-slate-400">Total Views</div>
                </div>
                <div class="p-4 text-center">
                  <div class="font-display text-lg font-black text-white">${(p.followers || []).length} / ${(p.following || []).length}</div>
                  <div class="text-[10px] uppercase text-slate-400">Followers / Following</div>
                </div>
              </div>
            </div>
          </div>

          <!-- Custom Game Collections / Folders -->
          <div class="glass-panel rounded-2xl p-5 mb-6">
            <div class="flex items-center justify-between mb-3">
              <h3 class="font-display text-sm font-bold text-neonPurple"><i class="fa-solid fa-folder-plus mr-2"></i>CUSTOM GAME COLLECTIONS</h3>
              <button onclick="App.createCustomCollection()" class="px-3 py-1.5 rounded-xl bg-neonPurple/20 border border-neonPurple/40 text-neonPurple text-xs font-bold">+ New Folder</button>
            </div>
            ${this.customCollections.length === 0 ? `<p class="text-xs text-slate-400">Organize your games into unlimited custom folders.</p>` : `
              <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                ${this.customCollections.map(col => `
                  <div class="p-3.5 rounded-xl bg-black/40 border border-white/10 flex items-center justify-between">
                    <div>
                      <div class="font-bold text-sm"><i class="fa-solid fa-folder text-neonYellow mr-2"></i>${this.escapeHTML(col.name)}</div>
                      <div class="text-[11px] text-slate-400">${col.gameIds.length} games</div>
                    </div>
                  </div>
                `).join('')}
              </div>
            `}
          </div>
        `;
      },

      // ==================== MY GAMES MANAGEMENT DASHBOARD ====================
      renderMyGamesView() {
        const p = this.getActiveProfile();
        const mine = this.games.filter(g => g.ownerId === p.uid || g.ownerId === 'system');
        return `
          <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
            <div>
              <h1 class="font-display text-2xl sm:text-3xl font-black text-neonPurple">MY GAMES STUDIO</h1>
              <p class="text-xs text-slate-400">Manage visibility, versions, analytics, and game packages.</p>
            </div>
            <button onclick="App.openUploadModal()" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-neonBlue to-neonPurple text-black font-display font-bold text-xs">
              + Upload New Game
            </button>
          </div>

          <div class="glass-panel rounded-2xl overflow-hidden border border-white/10">
            <div class="overflow-x-auto">
              <table class="w-full text-left border-collapse">
                <thead>
                  <tr class="border-b border-white/10 text-[11px] uppercase text-slate-400 bg-black/30">
                    <th class="p-4">Game</th>
                    <th class="p-4">Visibility</th>
                    <th class="p-4">Version</th>
                    <th class="p-4">Analytics (Plays / Views)</th>
                    <th class="p-4 text-right">Actions</th>
                  </tr>
                </thead>
                <tbody class="divide-y divide-white/5 text-xs">
                  ${mine.map(g => `
                    <tr class="hover:bg-white/5 transition">
                      <td class="p-4 flex items-center gap-3">
                        <img src="${g.thumbnail}" class="w-16 h-10 rounded-lg object-cover" />
                        <div>
                          <div class="font-bold text-sm">${this.escapeHTML(g.name)}</div>
                          <div class="text-[11px] text-slate-400">${this.escapeHTML(g.category)}</div>
                        </div>
                      </td>
                      <td class="p-4">
                        <span class="px-2.5 py-1 rounded-full text-[10px] font-bold bg-neonBlue/15 text-neonBlue border border-neonBlue/30">
                          ${g.visibility}
                        </span>
                      </td>
                      <td class="p-4 font-mono">v${this.escapeHTML(g.version || '1.0.0')}</td>
                      <td class="p-4">
                        <span class="text-neonBlue font-bold">${g.plays || 0}</span> plays • <span class="text-neonPurple font-bold">${g.views || 0}</span> views
                      </td>
                      <td class="p-4 text-right space-x-1.5 whitespace-nowrap">
                        <button onclick="App.launchGame('${g.id}')" class="px-2.5 py-1.5 rounded-lg bg-neonBlue text-black font-bold">Play</button>
                        <button onclick="App.editExistingGame('${g.id}')" class="px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 font-bold">Edit</button>
                        <button onclick="App.duplicateGame('${g.id}')" class="px-2.5 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 font-bold">Duplicate</button>
                        ${!g.id.startsWith('seed-') ? `
                          <button onclick="App.deleteGame('${g.id}')" class="px-2.5 py-1.5 rounded-lg bg-neonRed/20 text-neonRed font-bold">Delete</button>
                        ` : ''}
                      </td>
                    </tr>
                  `).join('')}
                </tbody>
              </table>
            </div>
          </div>
        `;
      },

      // ==================== ADMIN PANEL ====================
      renderAdminView() {
        const totalPlays = this.games.reduce((a, g) => a + (g.plays || 0), 0);
        const totalViews = this.games.reduce((a, g) => a + (g.views || 0), 0);

        return `
          <div class="mb-6">
            <h1 class="font-display text-2xl sm:text-3xl font-black text-neonRed flex items-center gap-3">
              <i class="fa-solid fa-shield-halved"></i> ADMIN CONTROL CENTER
            </h1>
            <p class="text-xs text-slate-400">Platform telemetry, game moderation, category management, and reports.</p>
          </div>

          <!-- Platform KPIs -->
          <div class="grid grid-cols-2 sm:grid-cols-5 gap-3 mb-6">
            <div class="glass-panel rounded-2xl p-4">
              <div class="text-[11px] text-slate-400">Total Users</div>
              <div class="font-display text-2xl font-black text-white mt-1">${Math.max(1, this.allUsers.length)}</div>
            </div>
            <div class="glass-panel rounded-2xl p-4">
              <div class="text-[11px] text-slate-400">Total Games</div>
              <div class="font-display text-2xl font-black text-neonBlue mt-1">${this.games.length}</div>
            </div>
            <div class="glass-panel rounded-2xl p-4">
              <div class="text-[11px] text-slate-400">Total Plays</div>
              <div class="font-display text-2xl font-black text-neonPurple mt-1">${totalPlays.toLocaleString()}</div>
            </div>
            <div class="glass-panel rounded-2xl p-4">
              <div class="text-[11px] text-slate-400">Total Views</div>
              <div class="font-display text-2xl font-black text-neonYellow mt-1">${totalViews.toLocaleString()}</div>
            </div>
            <div class="glass-panel rounded-2xl p-4">
              <div class="text-[11px] text-slate-400">Open Reports</div>
              <div class="font-display text-2xl font-black text-neonRed mt-1">${this.reports.length}</div>
            </div>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
            <!-- Category Manager -->
            <div class="glass-panel rounded-2xl p-5">
              <h3 class="font-display text-sm font-bold text-neonBlue mb-3">MANAGE CATEGORIES</h3>
              <div class="flex gap-2 mb-4">
                <input type="text" id="admin-new-cat" placeholder="New category name..." class="flex-1 px-3 py-2 rounded-xl bg-black/50 border border-white/15 text-xs text-white" />
                <button onclick="App.adminAddCategory()" class="px-3.5 py-2 rounded-xl bg-neonBlue text-black font-bold text-xs">Add</button>
              </div>
              <div class="flex flex-wrap gap-2 max-h-60 overflow-y-auto">
                ${this.categories.map(cat => `
                  <span class="inline-flex items-center gap-2 px-3 py-1 rounded-xl bg-white/5 border border-white/10 text-xs">
                    ${this.escapeHTML(cat)}
                    <button onclick="App.adminDeleteCategory('${this.escapeHTML(cat)}')" class="text-neonRed hover:text-white"><i class="fa-solid fa-xmark"></i></button>
                  </span>
                `).join('')}
              </div>
            </div>

            <!-- Game Moderation & Featured Toggles -->
            <div class="lg:col-span-2 glass-panel rounded-2xl p-5">
              <h3 class="font-display text-sm font-bold text-neonYellow mb-3">GAME MODERATION & FEATURED CONTROLS</h3>
              <div class="space-y-2 max-h-72 overflow-y-auto">
                ${this.games.map(g => `
                  <div class="p-3 rounded-xl bg-black/40 border border-white/10 flex flex-wrap items-center justify-between gap-2 text-xs">
                    <div>
                      <span class="font-bold">${this.escapeHTML(g.name)}</span>
                      <span class="text-slate-400 ml-2">(${this.escapeHTML(g.developer)})</span>
                    </div>
                    <div class="flex items-center gap-2">
                      <button onclick="App.adminToggleFeatured('${g.id}')" class="px-2.5 py-1 rounded-lg font-bold ${g.featured ? 'bg-neonYellow text-black' : 'bg-white/10 text-slate-300'}">
                        ${g.featured ? '★ Featured' : 'Feature'}
                      </button>
                      <button onclick="App.adminToggleApprove('${g.id}')" class="px-2.5 py-1 rounded-lg font-bold ${g.approved !== false ? 'bg-emerald-500/20 text-emerald-400' : 'bg-neonRed/20 text-neonRed'}">
                        ${g.approved !== false ? 'Approved' : 'Rejected'}
                      </button>
                    </div>
                  </div>
                `).join('')}
              </div>
            </div>
          </div>
        `;
      },

      // ==================== SETTINGS & FIREBASE CLOUD CONFIG VIEW ====================
      renderSettingsView() {
        return `
          <div class="max-w-4xl mx-auto space-y-6">
            <div>
              <h1 class="font-display text-2xl sm:text-3xl font-black text-neonBlue">PLATFORM & FIREBASE SETTINGS</h1>
              <p class="text-xs text-slate-400">Configure real-time cloud backend, account security, playback preferences, and JSON backups.</p>
            </div>

            <!-- Live Firebase Configuration Connector -->
            <div class="neon-border-wrap">
              <div class="neon-border-inner p-5 sm:p-6">
                <div class="flex items-center justify-between mb-2">
                  <h3 class="font-display text-sm font-bold text-neonYellow"><i class="fa-solid fa-fire mr-2"></i>FIREBASE BACKEND CONNECTION (AUTH, FIRESTORE & STORAGE)</h3>
                  <span class="text-[11px] font-bold px-2.5 py-0.5 rounded-full ${this.isCloudConnected ? 'bg-emerald-500/20 text-emerald-400' : 'bg-neonYellow/20 text-neonYellow'}">
                    ${this.isCloudConnected ? 'CONNECTED: ' + (rawFirebaseConfig?.projectId || 'mytube--master') : 'AWAITING CONFIG'}
                  </span>
                </div>
                <p class="text-xs text-slate-400 mb-3">Your Firebase Web App (<code class="text-neonBlue">${rawFirebaseConfig?.projectId || 'mytube--master'}</code>) is pre-wired for live Authentication, Cloud Firestore real-time sync, and Firebase Storage uploads. You can also override it with another project JSON below:</p>
                <textarea id="firebase-config-textarea" rows="5" placeholder='{"apiKey":"...","authDomain":"...","projectId":"...","storageBucket":"...","messagingSenderId":"...","appId":"..."}' class="w-full p-3 rounded-xl bg-black/70 border border-white/15 font-mono text-xs text-emerald-400 mb-3 outline-none">${JSON.stringify(rawFirebaseConfig, null, 2)}</textarea>
                <button onclick="App.connectCustomFirebaseConfig()" class="px-5 py-2.5 rounded-xl bg-gradient-to-r from-neonBlue to-neonPurple text-black font-display font-bold text-xs">
                  Reconnect / Update Firebase Project
                </button>
              </div>
            </div>

            <!-- General & Playback Preferences -->
            <div class="glass-panel rounded-2xl p-6 grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">Language</label>
                <select onchange="App.platformSettings.language=this.value; App.toast('Language updated','info')" class="w-full px-3 py-2.5 rounded-xl bg-black/50 border border-white/15 text-xs text-white">
                  <option>English (US)</option>
                  <option>Español</option>
                  <option>日本語</option>
                  <option>Français</option>
                </select>
              </div>
              <div>
                <label class="block text-xs font-bold text-slate-300 mb-1">3D Rendering Quality</label>
                <select onchange="App.platformSettings.quality=this.value; App.toast('Graphics quality updated','info')" class="w-full px-3 py-2.5 rounded-xl bg-black/50 border border-white/15 text-xs text-white">
                  <option>Ultra 3D</option>
                  <option>Balanced</option>
                  <option>Performance</option>
                </select>
              </div>
              <label class="flex items-center justify-between p-3 rounded-xl bg-black/40 border border-white/10 text-xs font-bold">
                <span>Game Audio & SFX</span>
                <input type="checkbox" ${this.platformSettings.sound ? 'checked' : ''} onchange="App.platformSettings.sound=this.checked" class="accent-neonBlue" />
              </label>
              <label class="flex items-center justify-between p-3 rounded-xl bg-black/40 border border-white/10 text-xs font-bold">
                <span>Autoplay Preview Trailers</span>
                <input type="checkbox" ${this.platformSettings.autoplay ? 'checked' : ''} onchange="App.platformSettings.autoplay=this.checked" class="accent-neonBlue" />
              </label>
            </div>

            <!-- Data Backup & Account Security -->
            <div class="glass-panel rounded-2xl p-6 flex flex-wrap items-center justify-between gap-4">
              <div>
                <h4 class="font-display text-sm font-bold">Backup & Recovery</h4>
                <p class="text-xs text-slate-400">Export your entire library metadata, favorites, and ratings as JSON.</p>
              </div>
              <div class="flex flex-wrap gap-2">
                <button onclick="App.exportLibraryBackup()" class="px-4 py-2 rounded-xl bg-neonBlue/20 border border-neonBlue/40 text-neonBlue text-xs font-bold">
                  <i class="fa-solid fa-download mr-1"></i> Export Backup JSON
                </button>
                <label class="cursor-pointer px-4 py-2 rounded-xl bg-white/10 text-xs font-bold">
                  <i class="fa-solid fa-upload mr-1"></i> Import Backup
                  <input type="file" accept=".json" onchange="App.importLibraryBackup(event)" class="hidden" />
                </label>
              </div>
            </div>
          </div>
        `;
      },

      connectCustomFirebaseConfig() {
        const raw = document.getElementById('firebase-config-textarea').value.trim();
        try {
          const parsed = JSON.parse(raw);
          if (!parsed.apiKey || !parsed.projectId) throw new Error('Missing apiKey or projectId');
          rawFirebaseConfig = parsed;
          this.initFirebase();
          this.toast('Firebase project connected! Real-time sync active.', 'success');
        } catch (e) {
          this.toast('Invalid Firebase JSON: ' + e.message, 'error');
        }
      },

      // ==================== MULTI-STEP UPLOAD WIZARD LOGIC ====================
      openUploadModal() {
        this.editingGameId = null;
        this.uploadStep = 1;
        this.uploadDraftMedia = { logo: '', thumbnail: '', cover: '', screenshots: [], video: '' };
        this.extractedAssetMap = {};
        document.getElementById('upload-modal-heading').textContent = 'GAME UPLOAD STUDIO';
        document.getElementById('up-name').value = '';
        document.getElementById('up-developer').value = this.getActiveProfile().displayName;
        document.getElementById('up-version').value = '1.0.0';
        document.getElementById('up-release-date').value = new Date().toISOString().split('T')[0];
        document.getElementById('up-description').value = '';
        document.getElementById('up-instructions').value = '';
        document.getElementById('up-controls').value = '';
        document.getElementById('up-tags').value = '';
        document.getElementById('up-slug').value = '';
        document.getElementById('up-html-code').value = '';
        document.getElementById('uploaded-files-manifest').classList.add('hidden');
        this.resetMediaPreviews();
        this.setUploadStep(1);
        document.getElementById('upload-modal').classList.remove('hidden');
      },

      editExistingGame(gameId) {
        const g = this.games.find(x => x.id === gameId);
        if (!g) return;
        this.editingGameId = g.id;
        this.uploadDraftMedia = {
          logo: g.logo || '',
          thumbnail: g.thumbnail || '',
          cover: g.cover || '',
          screenshots: g.screenshots || [],
          video: g.video || ''
        };
        document.getElementById('upload-modal-heading').textContent = 'EDIT GAME: ' + g.name;
        document.getElementById('up-name').value = g.name;
        document.getElementById('up-category').value = g.category;
        document.getElementById('up-developer').value = g.developer;
        document.getElementById('up-version').value = g.version || '1.0.0';
        document.getElementById('up-release-date').value = g.releaseDate || '';
        document.getElementById('up-description').value = g.description || '';
        document.getElementById('up-instructions').value = g.instructions || '';
        document.getElementById('up-controls').value = g.controls || '';
        document.getElementById('up-tags').value = (g.tags || []).join(', ');
        document.getElementById('up-html-code').value = g.htmlCode || '';
        this.setUploadStep(1);
        document.getElementById('upload-modal').classList.remove('hidden');
      },

      setUploadStep(step) {
        this.uploadStep = step;
        for (let i = 1; i <= 5; i++) {
          document.getElementById(`upload-step-${i}`).classList.toggle('hidden', i !== step);
          const btn = document.querySelector(`[data-step-btn="${i}"]`);
          if (btn) {
            btn.className = i === step
              ? 'step-pill p-2 rounded-xl border border-neonBlue bg-neonBlue/20 text-neonBlue text-center transition'
              : 'step-pill p-2 rounded-xl border border-white/10 bg-white/5 text-slate-400 text-center transition';
          }
        }
        document.getElementById('upload-prev-btn').style.visibility = step === 1 ? 'hidden' : 'visible';
        document.getElementById('upload-next-btn').style.visibility = step === 5 ? 'hidden' : 'visible';

        if (step === 5) {
          const name = document.getElementById('up-name').value.trim() || 'Untitled Game';
          const cat = document.getElementById('up-category').value;
          const vis = document.querySelector('input[name="up-visibility"]:checked')?.value || 'PUBLIC';
          const ver = document.getElementById('up-version').value || '1.0.0';
          document.getElementById('summary-game-title').textContent = name;
          document.getElementById('summary-game-meta').textContent = `${cat} • ${vis} • v${ver}`;
        }
      },

      nextUploadStep() {
        if (this.uploadStep === 1 && !document.getElementById('up-name').value.trim()) {
          this.toast('Please enter a Game Name in Step 1.', 'warning');
          return;
        }
        if (this.uploadStep < 5) this.setUploadStep(this.uploadStep + 1);
      },

      prevUploadStep() {
        if (this.uploadStep > 1) this.setUploadStep(this.uploadStep - 1);
      },

      toggleSchedulePicker() {
        const vis = document.querySelector('input[name="up-visibility"]:checked')?.value;
        document.getElementById('schedule-picker-box').classList.toggle('hidden', vis !== 'SCHEDULED');
      },

      handleMediaFile(event, field) {
        const file = event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (e) => {
          this.uploadDraftMedia[field] = e.target.result;
          const box = document.getElementById(`preview-${field}`);
          if (field === 'video') {
            box.innerHTML = `<video src="${e.target.result}" muted loop autoplay class="w-full h-full object-cover"></video>`;
          } else {
            box.innerHTML = `<img src="${e.target.result}" class="w-full h-full object-cover" />`;
          }
        };
        reader.readAsDataURL(file);
      },

      handleScreenshotsUpload(event) {
        const files = Array.from(event.target.files);
        files.forEach(file => {
          const reader = new FileReader();
          reader.onload = (e) => {
            this.uploadDraftMedia.screenshots.push(e.target.result);
            this.renderScreenshotsPreview();
          };
          reader.readAsDataURL(file);
        });
      },

      renderScreenshotsPreview() {
        const box = document.getElementById('preview-screenshots');
        box.innerHTML = this.uploadDraftMedia.screenshots.map(src => `<img src="${src}" class="h-16 w-full object-cover rounded-lg border border-white/15" />`).join('');
      },

      clearMediaField(field) {
        if (field === 'screenshots') {
          this.uploadDraftMedia.screenshots = [];
          document.getElementById('preview-screenshots').innerHTML = '';
        } else {
          this.uploadDraftMedia[field] = '';
          document.getElementById(`preview-${field}`).innerHTML = `<span class="text-xs text-slate-500">Cleared</span>`;
        }
      },

      resetMediaPreviews() {
        ['logo', 'thumbnail', 'cover', 'video'].forEach(f => {
          const el = document.getElementById(`preview-${f}`);
          if (el) el.innerHTML = `<span class="text-xs text-slate-500">None selected</span>`;
        });
        const sc = document.getElementById('preview-screenshots');
        if (sc) sc.innerHTML = '';
      },

      handleFileDrop(e) {
        e.preventDefault();
        e.currentTarget.classList.remove('border-neonBlue', 'bg-neonBlue/10');
        if (e.dataTransfer.files?.length) {
          this.processUploadedGameFiles(Array.from(e.dataTransfer.files));
        }
      },

      handleGameFilesInput(e) {
        if (e.target.files?.length) {
          this.processUploadedGameFiles(Array.from(e.target.files));
        }
      },

      async processUploadedGameFiles(files) {
        const progressWrap = document.getElementById('upload-progress-wrap');
        const progressBar = document.getElementById('upload-progress-bar');
        const progressPct = document.getElementById('upload-progress-pct');
        const manifest = document.getElementById('uploaded-files-manifest');

        progressWrap.classList.remove('hidden');
        progressBar.style.width = '25%';
        progressPct.textContent = '25%';

        const maxBytes = (this.platformSettings.maxUploadMB || 50) * 1024 * 1024;
        const totalSize = files.reduce((s, f) => s + f.size, 0);
        if (totalSize > maxBytes) {
          this.toast(`Package exceeds ${this.platformSettings.maxUploadMB}MB limit.`, 'error');
          progressWrap.classList.add('hidden');
          return;
        }

        let htmlEntry = '';
        const assetFiles = {};
        const fileNames = [];

        for (const file of files) {
          fileNames.push(file.name);
          if (file.name.toLowerCase().endsWith('.zip')) {
            // Extract ZIP package using JSZip
            const zip = await JSZip.loadAsync(file);
            for (const [relPath, entry] of Object.entries(zip.files)) {
              if (entry.dir) continue;
              fileNames.push(relPath);
              if (relPath.toLowerCase().endsWith('index.html') || (!htmlEntry && relPath.toLowerCase().endsWith('.html'))) {
                htmlEntry = await entry.async('string');
              } else if (relPath.toLowerCase().endsWith('.css') || relPath.toLowerCase().endsWith('.js')) {
                assetFiles[relPath] = await entry.async('string');
              } else {
                const b64 = await entry.async('base64');
                const mime = this.guessMimeType(relPath);
                assetFiles[relPath] = `data:${mime};base64,${b64}`;
              }
            }
          } else if (file.name.toLowerCase().endsWith('.html') || file.name.toLowerCase().endsWith('.htm')) {
            htmlEntry = await file.text();
          } else if (file.name.toLowerCase().endsWith('.css') || file.name.toLowerCase().endsWith('.js')) {
            assetFiles[file.name] = await file.text();
          } else {
            assetFiles[file.name] = await this.fileToDataURL(file);
          }
        }

        progressBar.style.width = '75%';
        progressPct.textContent = '75%';

        // Bundle relative CSS/JS/Media references directly into runnable HTML so single-file & ZIP packages execute seamlessly
        if (htmlEntry) {
          let bundled = htmlEntry;
          for (const [path, content] of Object.entries(assetFiles)) {
            const baseName = path.split('/').pop();
            if (baseName.endsWith('.css')) {
              bundled = bundled.replace('</head>', `<style>${content}</style></head>`);
            } else if (baseName.endsWith('.js')) {
              bundled = bundled.replace('</body>', `<script>${content}<\/script></body>`);
            } else {
              bundled = bundled.split(path).join(content).split(baseName).join(content);
            }
          }
          document.getElementById('up-html-code').value = bundled;
        }

        progressBar.style.width = '100%';
        progressPct.textContent = '100%';
        manifest.classList.remove('hidden');
        manifest.innerHTML = `<i class="fa-solid fa-circle-check mr-1"></i> Validated & Packaged ${fileNames.length} file(s): ${fileNames.slice(0, 5).join(', ')}${fileNames.length > 5 ? '...' : ''}`;
        this.toast('Game package validated and ready for sandbox testing!', 'success');
      },

      loadStarterTemplateCode() {
        document.getElementById('up-html-code').value = `<!DOCTYPE html>
<html>
<head>
  <style>
    body { margin: 0; background: #05060a; display: flex; align-items: center; justify-content: center; height: 100vh; color: #00f0ff; font-family: sans-serif; overflow: hidden; }
    canvas { border: 2px solid #9d4edd; border-radius: 12px; box-shadow: 0 0 30px rgba(0,240,255,0.3); }
  </style>
</head>
<body>
  <canvas id="game" width="600" height="360"></canvas>
  <script>
    const c = document.getElementById('game'), ctx = c.getContext('2d');
    let x = 300, y = 180, vx = 4, vy = 3;
    function loop() {
      ctx.fillStyle = 'rgba(5,6,10,0.25)';
      ctx.fillRect(0, 0, 600, 360);
      x += vx; y += vy;
      if (x < 16 || x > 584) vx *= -1;
      if (y < 16 || y > 344) vy *= -1;
      ctx.fillStyle = '#ffd60a';
      ctx.beginPath(); ctx.arc(x, y, 16, 0, Math.PI * 2); ctx.fill();
      requestAnimationFrame(loop);
    }
    loop();
  <\/script>
</body>
</html>`;
        this.toast('Inserted playable HTML5 starter code!', 'info');
      },

      testUploadedGameInSandbox() {
        const code = document.getElementById('up-html-code').value.trim();
        if (!code) {
          this.toast('Please upload an HTML/ZIP game or paste HTML source code in Step 4 first.', 'warning');
          return;
        }
        const container = document.getElementById('step5-sandbox-container');
        const iframe = document.getElementById('step5-preview-iframe');
        container.classList.remove('hidden');
        iframe.srcdoc = code;
      },

      async submitGame(mode) {
        const name = document.getElementById('up-name').value.trim();
        const htmlCode = document.getElementById('up-html-code').value.trim();
        if (!name) {
          this.toast('Game Name is required.', 'error');
          this.setUploadStep(1);
          return;
        }
        if (!htmlCode) {
          this.toast('Please provide HTML game source code or upload a game file in Step 4.', 'error');
          this.setUploadStep(4);
          return;
        }

        const profile = this.getActiveProfile();
        const selectedVis = mode === 'DRAFT'
          ? 'DRAFT'
          : (document.querySelector('input[name="up-visibility"]:checked')?.value || 'PUBLIC');

        const gamePayload = {
          name,
          description: document.getElementById('up-description').value.trim() || 'An HTML5 web game on MY GAME LIBRARY.',
          category: document.getElementById('up-category').value || 'Arcade',
          developer: document.getElementById('up-developer').value.trim() || profile.displayName,
          version: document.getElementById('up-version').value.trim() || '1.0.0',
          releaseDate: document.getElementById('up-release-date').value || new Date().toISOString().split('T')[0],
          instructions: document.getElementById('up-instructions').value.trim() || 'Follow on-screen prompts.',
          controls: document.getElementById('up-controls').value.trim() || 'Keyboard & Mouse / Touch',
          tags: document.getElementById('up-tags').value.split(',').map(t => t.trim()).filter(Boolean),
          slug: document.getElementById('up-slug').value.trim() || name.toLowerCase().replace(/[^a-z0-9]+/g, '-'),
          visibility: selectedVis,
          scheduledTime: document.getElementById('up-schedule-datetime').value || null,
          logo: this.uploadDraftMedia.logo || `https://placehold.co/200x200/0d101b/00f0ff?text=${encodeURIComponent(name.slice(0, 3).toUpperCase())}`,
          thumbnail: this.uploadDraftMedia.thumbnail || `https://placehold.co/640x360/0d101b/9d4edd?text=${encodeURIComponent(name)}`,
          cover: this.uploadDraftMedia.cover || `https://placehold.co/1200x400/0d101b/ff2a5f?text=${encodeURIComponent(name)}`,
          screenshots: this.uploadDraftMedia.screenshots,
          video: this.uploadDraftMedia.video,
          htmlCode,
          ownerId: profile.uid,
          ownerName: profile.displayName,
          approved: true,
          featured: false,
          plays: 0,
          views: 0,
          downloads: 0,
          createdAt: Date.now(),
          updatedAt: Date.now()
        };

        const gameId = this.editingGameId || ('game-' + Date.now());

        // Upload HTML source bundle to Firebase Storage if connected
        if (this.storage && this.isCloudConnected && this.currentUser) {
          try {
            const storageRef = ref(this.storage, `artifacts/${appId}/games/${gameId}/index.html`);
            await uploadString(storageRef, htmlCode, 'raw', { contentType: 'text/html' });
            gamePayload.storageURL = await getDownloadURL(storageRef);
          } catch (e) {
            console.warn("Storage upload note:", e);
          }
        }

        // Persist to Cloud Firestore
        if (this.db && this.isCloudConnected && this.currentUser) {
          try {
            await setDoc(doc(this.db, 'artifacts', appId, 'public', 'data', 'games', gameId), gamePayload);
          } catch (e) {
            this.toast('Cloud save warning: ' + e.message, 'warning');
          }
        }

        // Update local reactive store immediately
        const idx = this.games.findIndex(g => g.id === gameId);
        if (idx >= 0) {
          this.games[idx] = { id: gameId, ...this.games[idx], ...gamePayload };
        } else {
          this.games.unshift({ id: gameId, ...gamePayload });
        }

        this.closeModal('upload-modal');
        this.addNotification(`Published "${name}" (${selectedVis}) to MY GAME LIBRARY!`);
        this.toast(`Game "${name}" saved (${selectedVis})!`, 'success');
        this.renderCurrentView();
      },

      // ==================== BUILT-IN SANDBOXED GAME PLAYER ====================
      launchGame(gameId) {
        const game = this.games.find(g => g.id === gameId);
        if (!game) return;
        this.activeGame = game;
        this.playerPaused = false;
        this.playerSeconds = 0;

        // Increment play count & continue playing state
        game.plays = (game.plays || 0) + 1;
        this.continuePlaying[game.id] = { lastPlayed: Date.now(), playtimeSec: (this.continuePlaying[game.id]?.playtimeSec || 0) };
        this.saveUserPreferencesToCloud();

        if (this.db && this.isCloudConnected && !game.id.startsWith('seed-')) {
          updateDoc(doc(this.db, 'artifacts', appId, 'public', 'data', 'games', game.id), { plays: game.plays }).catch(() => {});
        }

        document.getElementById('player-game-title').textContent = game.name;
        document.getElementById('player-game-dev').textContent = `by ${game.developer} • v${game.version || '1.0'}`;
        document.getElementById('player-instructions-text').textContent = game.instructions || 'Use keyboard or touch controls to play.';
        document.getElementById('player-controls-text').textContent = game.controls || 'Arrow Keys / WASD / Space / Touch';

        document.getElementById('player-pause-overlay').classList.add('hidden');
        document.getElementById('player-error-screen').classList.add('hidden');
        document.getElementById('player-loading-screen').classList.remove('hidden');
        document.getElementById('player-modal').classList.remove('hidden');

        const iframe = document.getElementById('game-sandbox-iframe');
        try {
          iframe.srcdoc = game.htmlCode;
          iframe.onload = () => {
            setTimeout(() => {
              document.getElementById('player-loading-screen').classList.add('hidden');
              iframe.focus();
            }, 350);
          };
        } catch (err) {
          document.getElementById('player-loading-screen').classList.add('hidden');
          document.getElementById('player-error-screen').classList.remove('hidden');
          document.getElementById('player-error-msg').textContent = err.message;
        }

        clearInterval(this.playerTimerInterval);
        this.playerTimerInterval = setInterval(() => {
          if (!this.playerPaused) {
            this.playerSeconds++;
            const m = String(Math.floor(this.playerSeconds / 60)).padStart(2, '0');
            const s = String(this.playerSeconds % 60).padStart(2, '0');
            document.getElementById('player-timer').textContent = `${m}:${s}`;
          }
        }, 1000);
      },

      restartGamePlayer() {
        if (this.activeGame) this.launchGame(this.activeGame.id);
      },

      togglePlayerPause() {
        this.playerPaused = !this.playerPaused;
        document.getElementById('player-pause-overlay').classList.toggle('hidden', !this.playerPaused);
        document.getElementById('player-pause-btn').innerHTML = this.playerPaused
          ? `<i class="fa-solid fa-play"></i> <span class="hidden md:inline">Resume</span>`
          : `<i class="fa-solid fa-pause"></i> <span class="hidden md:inline">Pause</span>`;
      },

      togglePlayerInstructions() {
        document.getElementById('player-instructions-drawer').classList.toggle('hidden');
      },

      togglePlayerFullscreen() {
        const stage = document.getElementById('player-stage');
        if (!document.fullscreenElement) {
          stage.requestFullscreen?.().catch(() => {});
        } else {
          document.exitFullscreen?.().catch(() => {});
        }
      },

      sendVirtualKey(key) {
        const iframe = document.getElementById('game-sandbox-iframe');
        if (iframe?.contentWindow) {
          iframe.contentWindow.dispatchEvent(new KeyboardEvent('keydown', { key, code: key === ' ' ? 'Space' : key }));
        }
      },

      exitGamePlayer() {
        clearInterval(this.playerTimerInterval);
        const iframe = document.getElementById('game-sandbox-iframe');
        if (iframe) iframe.srcdoc = '';
        document.getElementById('player-modal').classList.add('hidden');
        this.renderCurrentView();
      },

      // ==================== GAME DETAILS, RATINGS & SOCIAL COMMENTS ====================
      openGameDetails(gameId) {
        const g = this.games.find(x => x.id === gameId);
        if (!g) return;
        g.views = (g.views || 0) + 1;
        const avg = this.getGameAverageRating(g.id);
        const myRating = this.ratings[g.id]?.stars || 0;
        const gameComments = this.comments[g.id] || [];

        const html = `
          <div class="flex justify-between items-start gap-4 mb-5">
            <div class="flex items-center gap-4">
              <img src="${g.logo || g.thumbnail}" class="w-16 h-16 rounded-2xl object-cover border-2 border-neonBlue" />
              <div>
                <h2 class="font-display text-xl sm:text-2xl font-black text-white">${this.escapeHTML(g.name)}</h2>
                <p class="text-xs text-slate-400">by <span class="text-neonPurple font-bold">${this.escapeHTML(g.developer)}</span> • ${this.escapeHTML(g.category)} • v${this.escapeHTML(g.version || '1.0')}</p>
              </div>
            </div>
            <button onclick="App.closeModal('details-modal')" class="w-9 h-9 rounded-xl bg-white/10 hover:bg-neonRed/20 text-slate-300 flex items-center justify-center">
              <i class="fa-solid fa-xmark"></i>
            </button>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-5 mb-6">
            <div class="md:col-span-2 space-y-4">
              <img src="${g.thumbnail}" class="w-full aspect-video object-cover rounded-2xl border border-white/15" />
              <p class="text-sm text-slate-300 leading-relaxed">${this.escapeHTML(g.description)}</p>
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div class="p-3.5 rounded-xl bg-black/40 border border-white/10">
                  <div class="text-[11px] font-bold text-neonBlue uppercase mb-1">Instructions</div>
                  <p class="text-xs text-slate-300">${this.escapeHTML(g.instructions || 'Play directly in browser.')}</p>
                </div>
                <div class="p-3.5 rounded-xl bg-black/40 border border-white/10">
                  <div class="text-[11px] font-bold text-neonPurple uppercase mb-1">Controls</div>
                  <p class="text-xs text-slate-300 font-mono">${this.escapeHTML(g.controls || 'Keyboard / Mouse')}</p>
                </div>
              </div>
            </div>

            <div class="space-y-4">
              <button onclick="App.closeModal('details-modal'); App.launchGame('${g.id}')" class="w-full py-3.5 rounded-xl bg-gradient-to-r from-neonBlue via-neonPurple to-neonRed text-white font-display font-black text-sm shadow-lg">
                <i class="fa-solid fa-play mr-2"></i> PLAY GAME
              </button>

              <div class="grid grid-cols-2 gap-2">
                <button onclick="App.toggleFavorite('${g.id}'); App.openGameDetails('${g.id}')" class="py-2.5 rounded-xl bg-white/10 hover:bg-neonRed/20 text-xs font-bold ${this.favorites.has(g.id) ? 'text-neonRed' : ''}">
                  <i class="fa-solid fa-heart mr-1"></i> ${this.favorites.has(g.id) ? 'Favorited' : 'Favorite'}
                </button>
                <button onclick="App.openShareModal('${g.id}')" class="py-2.5 rounded-xl bg-white/10 hover:bg-neonBlue/20 text-xs font-bold">
                  <i class="fa-solid fa-share-nodes mr-1"></i> Share / QR
                </button>
              </div>

              <!-- Rate & Review Box -->
              <div class="p-4 rounded-2xl bg-black/50 border border-neonYellow/30">
                <div class="flex justify-between items-center mb-2">
                  <span class="text-xs font-bold text-neonYellow">RATE THIS GAME</span>
                  <span class="text-xs font-bold">${avg.toFixed(1)} ★</span>
                </div>
                <div class="flex gap-1.5 mb-2">
                  ${[1, 2, 3, 4, 5].map(s => `
                    <button onclick="App.rateGame('${g.id}', ${s}); App.openGameDetails('${g.id}')" class="text-lg ${s <= myRating ? 'text-neonYellow' : 'text-slate-600 hover:text-neonYellow'}">
                      <i class="fa-solid fa-star"></i>
                    </button>
                  `).join('')}
                </div>
                ${myRating > 0 ? `<button onclick="App.removeRating('${g.id}'); App.openGameDetails('${g.id}')" class="text-[11px] text-neonRed hover:underline">Remove my rating</button>` : ''}
              </div>

              <div class="p-3.5 rounded-2xl bg-black/40 border border-white/10 text-xs space-y-1.5 text-slate-400">
                <div class="flex justify-between"><span>Plays:</span><span class="text-white font-bold">${g.plays || 0}</span></div>
                <div class="flex justify-between"><span>Views:</span><span class="text-white font-bold">${g.views || 0}</span></div>
                <div class="flex justify-between"><span>Release Date:</span><span class="text-white">${g.releaseDate || '2026'}</span></div>
              </div>
            </div>
          </div>

          <!-- Comments & Social Discussion -->
          <div class="border-t border-white/10 pt-5">
            <h4 class="font-display text-sm font-bold text-neonBlue mb-3">PLAYER COMMENTS & REVIEWS (${gameComments.length})</h4>
            <div class="flex gap-2 mb-4">
              <input type="text" id="detail-comment-input" placeholder="Write a comment or review..." class="flex-1 px-3.5 py-2.5 rounded-xl bg-black/50 border border-white/15 text-xs text-white outline-none" />
              <button onclick="App.postComment('${g.id}')" class="px-4 py-2.5 rounded-xl bg-neonBlue text-black font-bold text-xs">Post</button>
            </div>
            <div class="space-y-2.5 max-h-48 overflow-y-auto">
              ${gameComments.length === 0 ? `<p class="text-xs text-slate-500">Be the first player to review this game!</p>` : gameComments.map(c => `
                <div class="p-3 rounded-xl bg-black/40 border border-white/10 text-xs">
                  <div class="flex justify-between items-center mb-1">
                    <span class="font-bold text-neonPurple">${this.escapeHTML(c.userName)}</span>
                    <span class="text-[10px] text-slate-500">${new Date(c.createdAt).toLocaleTimeString()}</span>
                  </div>
                  <p class="text-slate-300">${this.escapeHTML(c.text)}</p>
                </div>
              `).join('')}
            </div>
          </div>
        `;

        document.getElementById('details-modal-content').innerHTML = html;
        document.getElementById('details-modal').classList.remove('hidden');
      },

      postComment(gameId) {
        const input = document.getElementById('detail-comment-input');
        const text = input?.value.trim();
        if (!text) return;
        if (!this.comments[gameId]) this.comments[gameId] = [];
        this.comments[gameId].unshift({
          id: 'c-' + Date.now(),
          userName: this.getActiveProfile().displayName,
          text,
          createdAt: Date.now()
        });
        this.toast('Comment posted!', 'success');
        this.openGameDetails(gameId);
      },

      // ==================== INTERACTIVE ACTIONS (FAVORITES, RATINGS, SHARE, ADMIN) ====================
      toggleFavorite(gameId) {
        if (this.favorites.has(gameId)) {
          this.favorites.delete(gameId);
          this.toast('Removed from Favorites', 'info');
        } else {
          this.favorites.add(gameId);
          this.notFavorites.delete(gameId);
          this.toast('Added to Favorites!', 'success');
        }
        this.saveUserPreferencesToCloud();
        this.renderCurrentView();
      },

      toggleNotFavorite(gameId) {
        this.notFavorites.add(gameId);
        this.favorites.delete(gameId);
        this.saveUserPreferencesToCloud();
        this.toast('Game moved to Not Favorite / Hidden.', 'info');
        this.renderCurrentView();
      },

      restoreNotFavorite(gameId) {
        this.notFavorites.delete(gameId);
        this.saveUserPreferencesToCloud();
        this.toast('Game restored to main library!', 'success');
        this.renderCurrentView();
      },

      rateGame(gameId, stars) {
        this.ratings[gameId] = { stars, updatedAt: Date.now() };
        this.saveUserPreferencesToCloud();
        this.toast(`Rated ${stars} ★!`, 'success');
        this.renderCurrentView();
      },

      removeRating(gameId) {
        delete this.ratings[gameId];
        this.saveUserPreferencesToCloud();
        this.toast('Rating removed.', 'info');
        this.renderCurrentView();
      },

      getGameAverageRating(gameId) {
        const userRating = this.ratings[gameId]?.stars;
        if (userRating) return userRating;
        if (gameId === 'seed-neon-runner') return 4.9;
        if (gameId === 'seed-void-blaster') return 4.7;
        if (gameId === 'seed-quantum-matrix') return 4.8;
        return 4.5;
      },

      openShareModal(gameId) {
        const g = this.games.find(x => x.id === gameId);
        if (!g) return;
        const shareUrl = `${window.location.origin}${window.location.pathname}?game=${encodeURIComponent(g.slug || g.id)}`;
        document.getElementById('share-game-name').textContent = g.name;
        document.getElementById('share-link-input').value = shareUrl;
        const qrBox = document.getElementById('qrcode-box');
        qrBox.innerHTML = '';
        if (typeof QRCode !== 'undefined') {
          new QRCode(qrBox, { text: shareUrl, width: 160, height: 160 });
        }
        document.getElementById('share-modal').classList.remove('hidden');
      },

      copyShareLink() {
        const input = document.getElementById('share-link-input');
        input.select();
        document.execCommand('copy');
        this.toast('Direct game link copied to clipboard!', 'success');
      },

      duplicateGame(gameId) {
        const orig = this.games.find(g => g.id === gameId);
        if (!orig) return;
        const copy = {
          ...orig,
          id: 'game-' + Date.now(),
          name: orig.name + ' (Copy)',
          plays: 0,
          views: 0,
          createdAt: Date.now()
        };
        this.games.unshift(copy);
        this.toast('Game duplicated in My Games!', 'success');
        this.renderCurrentView();
      },

      async deleteGame(gameId) {
        this.games = this.games.filter(g => g.id !== gameId);
        if (this.db && this.isCloudConnected) {
          deleteDoc(doc(this.db, 'artifacts', appId, 'public', 'data', 'games', gameId)).catch(() => {});
        }
        this.toast('Game deleted.', 'info');
        this.renderCurrentView();
      },

      // Profile Management Helpers
      toggleEditProfileForm() {
        document.getElementById('edit-profile-panel').classList.toggle('hidden');
      },

      async saveProfileEdits() {
        const p = this.getActiveProfile();
        p.displayName = document.getElementById('prof-edit-name').value.trim() || p.displayName;
        p.username = document.getElementById('prof-edit-user').value.trim() || p.username;
        p.bio = document.getElementById('prof-edit-bio').value.trim();
        p.isPublic = document.getElementById('prof-edit-privacy').value === 'public';
        this.userProfile = p;
        if (this.db && this.isCloudConnected && this.currentUser) {
          await setDoc(doc(this.db, 'artifacts', appId, 'users', this.currentUser.uid, 'profile', 'main'), p, { merge: true }).catch(() => {});
        }
        this.renderHeaderUser();
        this.renderCurrentView();
        this.toast('Profile updated & synchronized!', 'success');
      },

      updateProfileImage(event, key) {
        const file = event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = async (e) => {
          const p = this.getActiveProfile();
          p[key] = e.target.result;
          this.userProfile = p;
          this.renderHeaderUser();
          this.renderCurrentView();
          this.toast('Profile media updated!', 'success');
        };
        reader.readAsDataURL(file);
      },

      removeProfilePhoto() {
        const p = this.getActiveProfile();
        p.photoURL = 'https://placehold.co/200x200/0d101b/00f0ff?text=' + p.displayName.slice(0, 2).toUpperCase();
        this.userProfile = p;
        this.renderHeaderUser();
        this.renderCurrentView();
        this.toast('Profile photo reset.', 'info');
      },

      createCustomCollection() {
        const name = `Collection #${this.customCollections.length + 1}`;
        this.customCollections.push({ id: 'col-' + Date.now(), name, gameIds: Array.from(this.favorites).slice(0, 3) });
        this.saveUserPreferencesToCloud();
        this.renderCurrentView();
        this.toast(`Created folder "${name}"!`, 'success');
      },

      // Admin Actions
      adminAddCategory() {
        const val = document.getElementById('admin-new-cat').value.trim();
        if (!val || this.categories.includes(val)) return;
        this.categories.push(val);
        this.populateCategorySelects();
        this.renderCurrentView();
        this.toast(`Category "${val}" created!`, 'success');
      },

      adminDeleteCategory(cat) {
        this.categories = this.categories.filter(c => c !== cat);
        this.populateCategorySelects();
        this.renderCurrentView();
        this.toast(`Category "${cat}" removed.`, 'info');
      },

      adminToggleFeatured(gameId) {
        const g = this.games.find(x => x.id === gameId);
        if (g) {
          g.featured = !g.featured;
          this.renderCurrentView();
        }
      },

      adminToggleApprove(gameId) {
        const g = this.games.find(x => x.id === gameId);
        if (g) {
          g.approved = g.approved === false ? true : false;
          this.renderCurrentView();
        }
      },

      openReportModal() {
        document.getElementById('report-modal').classList.remove('hidden');
      },

      submitReport() {
        const reason = document.getElementById('report-reason').value;
        const notes = document.getElementById('report-notes').value;
        this.reports.push({
          id: 'rep-' + Date.now(),
          gameName: this.activeGame?.name || 'Platform',
          reason,
          notes,
          createdAt: Date.now()
        });
        this.closeModal('report-modal');
        this.toast('Report submitted to Admin Panel.', 'success');
      },

      // Backup Export / Import
      exportLibraryBackup() {
        const data = {
          exportedAt: new Date().toISOString(),
          games: this.games.filter(g => !g.id.startsWith('seed-')),
          favorites: Array.from(this.favorites),
          ratings: this.ratings,
          categories: this.categories
        };
        const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = 'my-game-library-backup.json';
        a.click();
        URL.revokeObjectURL(url);
        this.toast('Backup JSON downloaded!', 'success');
      },

      importLibraryBackup(event) {
        const file = event.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = (e) => {
          try {
            const parsed = JSON.parse(e.target.result);
            if (Array.isArray(parsed.games)) {
              this.games = [...parsed.games, ...this.games];
            }
            if (Array.isArray(parsed.favorites)) {
              parsed.favorites.forEach(id => this.favorites.add(id));
            }
            this.renderCurrentView();
            this.toast('Backup imported successfully!', 'success');
          } catch (err) {
            this.toast('Invalid backup JSON file.', 'error');
          }
        };
        reader.readAsText(file);
      },

      // ==================== UI & UTILITY HELPERS ====================
      handleSearchInput(val) {
        this.searchQuery = val;
        this.renderCurrentView();
      },

      populateCategorySelects() {
        const sel = document.getElementById('up-category');
        if (sel) {
          sel.innerHTML = this.categories.map(c => `<option value="${this.escapeHTML(c)}">${this.escapeHTML(c)}</option>`).join('');
        }
      },

      toggleTheme() {
        const html = document.documentElement;
        const isDark = html.classList.toggle('dark');
        document.getElementById('theme-icon').className = isDark ? 'fa-solid fa-sun text-neonYellow' : 'fa-solid fa-moon text-neonPurple';
      },

      toggleNotifications() {
        document.getElementById('notif-dropdown').classList.toggle('hidden');
        document.getElementById('notif-dot').classList.add('hidden');
      },

      addNotification(text) {
        this.notifications.unshift({ id: 'n-' + Date.now(), text, time: 'Just now', read: false });
        document.getElementById('notif-dot').classList.remove('hidden');
        this.renderNotifications();
      },

      clearNotifications() {
        this.notifications.forEach(n => n.read = true);
        this.renderNotifications();
      },

      renderNotifications() {
        const list = document.getElementById('notif-list');
        if (!list) return;
        list.innerHTML = this.notifications.map(n => `
          <div class="p-2.5 rounded-xl bg-black/40 border border-white/10">
            <p class="text-slate-200">${this.escapeHTML(n.text)}</p>
            <span class="text-[10px] text-slate-500">${n.time}</span>
          </div>
        `).join('');
      },

      closeModal(id) {
        document.getElementById(id)?.classList.add('hidden');
      },

      toast(message, type = 'info') {
        const container = document.getElementById('toast-container');
        if (!container) return;
        const colors = {
          success: 'border-emerald-400 text-emerald-300',
          error: 'border-neonRed text-neonRed',
          warning: 'border-neonYellow text-neonYellow',
          info: 'border-neonBlue text-neonBlue'
        };
        const el = document.createElement('div');
        el.className = `pointer-events-auto glass-panel border-l-4 ${colors[type] || colors.info} px-4 py-3 rounded-xl shadow-2xl text-xs font-semibold transition-all duration-300`;
        el.textContent = message;
        container.appendChild(el);
        setTimeout(() => {
          el.style.opacity = '0';
          setTimeout(() => el.remove(), 300);
        }, 3200);
      },

      bind3DCardTilts() {
        document.querySelectorAll('.game-card-3d').forEach(card => {
          card.onmousemove = (e) => {
            const rect = card.getBoundingClientRect();
            const x = (e.clientX - rect.left) / rect.width - 0.5;
            const y = (e.clientY - rect.top) / rect.height - 0.5;
            card.style.transform = `rotateY(${x * 12}deg) rotateX(${-y * 12}deg) translateY(-4px)`;
          };
          card.onmouseleave = () => {
            card.style.transform = 'rotateY(0deg) rotateX(0deg) translateY(0px)';
          };
        });
      },

      init3DBackground() {
        const canvas = document.getElementById('bg-3d-canvas');
        if (!canvas) return;
        const ctx = canvas.getContext('2d');
        let w, h;
        const resize = () => {
          w = canvas.width = window.innerWidth;
          h = canvas.height = window.innerHeight;
        };
        resize();
        window.addEventListener('resize', resize);

        const particles = Array.from({ length: 48 }, () => ({
          x: Math.random() * w,
          y: Math.random() * h,
          z: Math.random() * 2 + 0.5,
          vx: (Math.random() - 0.5) * 0.4,
          vy: (Math.random() - 0.5) * 0.4,
          color: ['#00f0ff', '#ff2a5f', '#9d4edd', '#ffd60a'][Math.floor(Math.random() * 4)]
        }));

        const render = () => {
          ctx.clearRect(0, 0, w, h);
          particles.forEach(p => {
            p.x += p.vx * p.z;
            p.y += p.vy * p.z;
            if (p.x < 0) p.x = w;
            if (p.x > w) p.x = 0;
            if (p.y < 0) p.y = h;
            if (p.y > h) p.y = 0;
            ctx.fillStyle = p.color;
            ctx.beginPath();
            ctx.arc(p.x, p.y, p.z * 1.4, 0, Math.PI * 2);
            ctx.fill();
          });
          requestAnimationFrame(render);
        };
        render();
      },

      fileToDataURL(file) {
        return new Promise((resolve) => {
          const r = new FileReader();
          r.onload = (e) => resolve(e.target.result);
          r.readAsDataURL(file);
        });
      },

      guessMimeType(filename) {
        const ext = filename.split('.').pop().toLowerCase();
        const map = {
          png: 'image/png', jpg: 'image/jpeg', jpeg: 'image/jpeg', gif: 'image/gif', svg: 'image/svg+xml',
          mp3: 'audio/mpeg', wav: 'audio/wav', ogg: 'audio/ogg', mp4: 'video/mp4', webm: 'video/webm'
        };
        return map[ext] || 'application/octet-stream';
      },

      escapeHTML(str) {
        return String(str || '').replace(/[&<>"']/g, m => ({
          '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
        }[m]));
      }
    };

    window.App = App;
    window.addEventListener('DOMContentLoaded', () => App.init());
  </script>
</body>
</html>
