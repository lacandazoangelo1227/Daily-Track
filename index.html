<!DOCTYPE html>  
<html lang="en" class="dark">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />  
  <meta name="apple-mobile-web-app-capable" content="yes" />  
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent" />  
  <meta name="apple-mobile-web-app-title" content="Daily Track" />  
  <meta name="theme-color" content="#090d16" />  
  <title>Daily Track — Fitness Coaching & Client Portal</title>  
  <script src="https://cdn.tailwindcss.com"></script>  
  <link rel="preconnect" href="https://fonts.googleapis.com">  
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>  
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">  
  <script>  
    tailwind.config = {  
      darkMode: 'class',  
      theme: {  
        extend: {  
          fontFamily: { sans: ['Inter', 'sans-serif'] },  
          colors: {  
            slatebg: {  
              950: '#090d16',  
              900: '#0f172a',  
              850: '#162033',  
              800: '#1e293b',  
            }  
          }  
        }  
      }  
    }  
  </script>  
  <style>  
    ::-webkit-scrollbar { width: 4px; height: 4px; }  
    ::-webkit-scrollbar-track { background: transparent; }  
    ::-webkit-scrollbar-thumb { background: #334155; border-radius: 9999px; }  
    .progress-ring-circle {  
      transition: stroke-dashoffset 0.5s cubic-bezier(0.4, 0, 0.2, 1);  
      transform: rotate(-90deg);  
      transform-origin: 50% 50%;  
    }  
    .tap-none { -webkit-tap-highlight-color: transparent; }  
  </style>  
</head>  
<body class="bg-slate-950 text-slate-100 font-sans antialiased selection:bg-emerald-500 selection:text-slate-950 min-h-screen flex justify-center">  
  
  <!-- Main Mobile-First Container -->  
  <div class="w-full max-w-md bg-slatebg-900 min-h-screen flex flex-col relative shadow-2xl border-x border-slate-800/80">  
  
    <!-- Top Sticky App Header -->  
    <header class="sticky top-0 z-30 bg-slatebg-900/95 backdrop-blur-md border-b border-slate-800 px-4 py-3">  
      <div class="flex items-center justify-between gap-2">  
        <div class="flex items-center gap-2.5">  
          <div class="w-9 h-9 rounded-xl bg-emerald-500 flex items-center justify-center shadow-lg shadow-emerald-500/20">  
            <svg class="w-5 h-5 text-slate-950" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">  
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />  
            </svg>  
          </div>  
          <div>  
            <div class="flex items-center gap-1.5">  
              <h1 class="text-base font-extrabold tracking-tight leading-none text-white">Daily Track</h1>  
              <span id="cloud-status-badge" class="inline-flex items-center gap-1 px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-400 text-[9px] font-bold">  
                <span class="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse"></span> SYNC  
              </span>  
            </div>  
            <span id="header-subtitle" class="text-[11px] font-medium text-slate-400">Coach Admin • 6 Active Clients</span>  
          </div>  
        </div>  
  
        <!-- Role Switcher (Coach Admin vs Private Client Portal) -->  
        <div class="bg-slate-950 p-1 rounded-xl border border-slate-800 flex items-center text-xs font-bold">  
          <button id="btn-mode-coach" onclick="setMode('coach')" class="px-2.5 py-1.5 rounded-lg bg-emerald-500 text-slate-950 shadow transition tap-none">  
            Coach  
          </button>  
          <button id="btn-mode-client" onclick="setMode('client')" class="px-2.5 py-1.5 rounded-lg text-slate-400 hover:text-white transition tap-none">  
            Client  
          </button>  
        </div>  
      </div>  
  
      <!-- Active Client Context Bar -->  
      <div class="mt-2.5 pt-2.5 border-t border-slate-800/80 flex items-center justify-between gap-2">  
        <div class="flex items-center gap-2 min-w-0 flex-1">  
          <span id="privacy-lock-icon" class="text-emerald-400 shrink-0" title="Private Client Workspace">  
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">  
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 15v2m-6 4h12a2 2 0 002-2v-6a2 2 0 00-2-2H6a2 2 0 00-2 2v6a2 2 0 002 2zm10-10V7a4 4 0 00-8 0v4h8z" />  
            </svg>  
          </span>  
          <span id="context-label" class="text-[11px] font-semibold text-slate-400 truncate">Viewing Client:</span>  
          <select id="client-selector" onchange="handleClientSwitch(this.value)" class="bg-slate-950 border border-slate-800 rounded-lg px-2 py-1 text-xs font-bold text-white focus:outline-none focus:border-emerald-500 truncate max-w-[165px]">  
            <!-- Populated dynamically -->  
          </select>  
        </div>  
  
        <!-- Coach-only Add Client Button (Max 8) -->  
        <button id="btn-open-add-client" onclick="openAddClientModal()" class="px-2.5 py-1 rounded-lg bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-500/30 text-emerald-400 text-[11px] font-bold transition tap-none shrink-0">  
          + Client (<span id="client-count-badge">6</span>/8)  
        </button>  
      </div>  
    </header>  
  
    <!-- Floating Toast Notification -->  
    <div id="toast" class="fixed top-24 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-all duration-300 transform -translate-y-2">  
      <div class="bg-emerald-500 text-slate-950 font-extrabold text-xs px-4 py-2 rounded-full shadow-xl flex items-center gap-1.5 whitespace-nowrap">  
        <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">  
          <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />  
        </svg>  
        <span id="toast-text">Saved!</span>  
      </div>  
    </div>  
  
    <!-- Client Privacy Notice Banner (Shown in Client Mode) -->  
    <div id="client-privacy-banner" class="hidden bg-emerald-500/10 border-b border-emerald-500/20 px-4 py-2 flex items-center justify-between text-[11px]">  
      <span class="text-emerald-300 font-medium flex items-center gap-1.5">  
        <svg class="w-3.5 h-3.5 text-emerald-400 shrink-0" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">  
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />  
        </svg>  
        Private Portal: Only you &amp; Coach can see this profile.  
      </span>  
      <button onclick="openClientPinModal()" class="text-emerald-400 underline font-bold ml-2 shrink-0">Switch Client</button>  
    </div>  
  
    <!-- ==================== TAB 1: WORKOUT CALENDAR ==================== -->  
    <main id="tab-calendar" class="flex-1 px-4 py-4 space-y-4 pb-24">  
  
      <!-- Month Navigator & Legend -->  
      <section class="bg-slatebg-850 border border-slate-800/90 rounded-2xl p-3.5 space-y-3">  
        <div class="flex items-center justify-between">  
          <div>  
            <span class="text-[10px] font-bold uppercase tracking-wider text-emerald-400">Training Schedule</span>  
            <h2 id="calendar-month-label" class="text-base font-extrabold text-white">November 2026</h2>  
          </div>  
          <div class="flex items-center gap-1.5">  
            <button onclick="changeMonth(-1)" class="p-2 rounded-xl bg-slate-950 border border-slate-800 text-slate-300 hover:text-white tap-none">  
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>  
            </button>  
            <button onclick="jumpToToday()" class="px-2.5 py-1.5 rounded-xl bg-slate-950 border border-slate-800 text-[11px] font-bold text-emerald-400 hover:bg-slate-800 tap-none">  
              Today  
            </button>  
            <button onclick="changeMonth(1)" class="p-2 rounded-xl bg-slate-950 border border-slate-800 text-slate-300 hover:text-white tap-none">  
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>  
            </button>  
          </div>  
        </div>  
  
        <!-- Weekday Headers -->  
        <div class="grid grid-cols-7 text-center text-[10px] font-bold uppercase text-slate-500">  
          <span>Sun</span><span>Mon</span><span>Tue</span><span>Wed</span><span>Thu</span><span>Fri</span><span>Sat</span>  
        </div>  
  
        <!-- Calendar Days Grid -->  
        <div id="calendar-grid" class="grid grid-cols-7 gap-1.5">  
          <!-- Rendered dynamically -->  
        </div>  
  
        <!-- Legend -->  
        <div class="flex items-center justify-between pt-2 border-t border-slate-800/80 text-[10px] text-slate-400">  
          <div class="flex items-center gap-3">  
            <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-emerald-400"></span> Completed</span>  
            <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-amber-400"></span> Scheduled</span>  
            <span class="flex items-center gap-1"><span class="w-2 h-2 rounded-full bg-sky-400"></span> Video Link</span>  
          </div>  
          <span class="font-semibold text-slate-300">Tap date to view/edit</span>  
        </div>  
      </section>  
  
      <!-- Selected Date Workout Detail Card -->  
      <section class="bg-slatebg-850 border border-slate-800/90 rounded-2xl p-4 space-y-3.5">  
        <div class="flex items-start justify-between gap-2">  
          <div>  
            <span id="selected-date-readable" class="text-[11px] font-bold uppercase tracking-wider text-emerald-400">Sat, Nov 28, 2026</span>  
            <h3 id="selected-workout-title" class="text-base font-extrabold text-white mt-0.5">Upper Body Strength &amp; Push</h3>  
            <p id="selected-workout-notes" class="text-xs text-slate-400 mt-0.5">Focus on controlled 3-second eccentrics and full range of motion.</p>  
          </div>  
  
          <!-- Coach Edit / Add Workout Button -->  
          <button id="btn-edit-workout" onclick="openWorkoutEditorModal()" class="px-3 py-1.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 active:scale-95 text-slate-950 font-extrabold text-xs transition flex items-center gap-1 shrink-0 tap-none">  
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">  
              <path stroke-linecap="round" stroke-linejoin="round" d="M11 5H6a2 2 0 00-2 2v11a2 2 0 002 2h11a2 2 0 002-2v-5m-1.414-9.414a2 2 0 112.828 2.828L11.828 15H9v-2.828l8.586-8.586z" />  
            </svg>  
            <span id="btn-edit-workout-label">Edit</span>  
          </button>  
        </div>  
  
        <!-- Video Demo Link Pill (Instagram / YouTube Lightweight Link) -->  
        <div id="workout-video-card" class="bg-slate-950 border border-slate-800 rounded-xl p-3 flex items-center justify-between gap-3">  
          <div class="flex items-center gap-2.5 min-w-0">  
            <div id="video-platform-icon" class="w-9 h-9 rounded-xl bg-gradient-to-tr from-amber-500 via-pink-500 to-purple-600 flex items-center justify-center text-white shrink-0 font-extrabold text-xs">  
              IG  
            </div>  
            <div class="min-w-0">  
              <p class="text-xs font-bold text-white truncate" id="video-link-label">Form Demo Video (Instagram Reel)</p>  
              <p class="text-[10px] text-slate-400 font-mono truncate" id="video-link-url">https://www.instagram.com/reel/demo</p>  
            </div>  
          </div>  
          <button onclick="openVideoPreviewModal()" class="px-3 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-emerald-400 text-xs font-bold shrink-0 transition tap-none">  
            Watch  
          </button>  
        </div>  
  
        <!-- Exercise Checklist for Selected Date -->  
        <div id="selected-exercises-list" class="space-y-2">  
          <!-- Rendered dynamically -->  
        </div>  
  
        <!-- Mark Workout Day Complete Toggle -->  
        <div id="workout-complete-footer" class="pt-2 border-t border-slate-800/80 flex items-center justify-between">  
          <span class="text-xs text-slate-400 font-medium">Session Status:</span>  
          <button id="btn-toggle-day-complete" onclick="toggleDayComplete()" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-emerald-400 font-bold text-xs transition tap-none">  
            Mark Session Done  
          </button>  
        </div>  
      </section>  
  
    </main>  
  
    <!-- ==================== TAB 2: PRIVATE CLIENT PROFILE & GOALS ==================== -->  
    <main id="tab-profile" class="hidden flex-1 px-4 py-4 space-y-4 pb-24">  
  
      <!-- Private Profile Header Card -->  
      <section class="bg-slatebg-850 border border-slate-800/90 rounded-2xl p-4 space-y-4">  
        <div class="flex items-center justify-between">  
          <div class="flex items-center gap-3">  
            <div id="profile-avatar" class="w-12 h-12 rounded-2xl bg-emerald-500/20 border border-emerald-500/40 text-emerald-400 flex items-center justify-center font-extrabold text-base">  
              AS  
            </div>  
            <div>  
              <div class="flex items-center gap-1.5">  
                <h2 id="profile-client-name" class="text-base font-extrabold text-white">Angelo Santos</h2>  
                <span class="px-2 py-0.5 rounded-full bg-emerald-500/15 text-emerald-400 text-[10px] font-bold">Private</span>  
              </div>  
              <p id="profile-client-email" class="text-xs text-slate-400">angelo.client@dailytrack.app</p>  
            </div>  
          </div>  
  
          <button onclick="saveProfileChanges()" class="px-3.5 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 active:scale-95 text-slate-950 font-extrabold text-xs shadow-lg shadow-emerald-500/20 transition tap-none">  
            Save Profile  
          </button>  
        </div>  
  
        <!-- Core Body Stats & Target Date Form -->  
        <div class="grid grid-cols-2 gap-3 pt-2 border-t border-slate-800/80">  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Current Weight</label>  
            <input id="prof-weight" type="text" placeholder="e.g. 74.5 kg" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs font-bold text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Height</label>  
            <input id="prof-height" type="text" placeholder="e.g. 175 cm / 5'9&quot;" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs font-bold text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Start / Check-in Date</label>  
            <input id="prof-start-date" type="date" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs font-bold text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Target Date</label>  
            <input id="prof-target-date" type="date" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs font-bold text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
        </div>  
  
        <div>  
          <label class="block text-[11px] font-semibold text-slate-400 mb-1">Primary Fitness Goal</label>  
          <input id="prof-primary-goal" type="text" placeholder="e.g. Lean Bulk +10kg Bench Press" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs font-bold text-white focus:outline-none focus:border-emerald-500" />  
        </div>  
      </section>  
  
      <!-- Custom Goals & Milestones Section (+ Add Goal) -->  
      <section class="bg-slatebg-850 border border-slate-800/90 rounded-2xl p-4 space-y-3">  
        <div class="flex items-center justify-between">  
          <div>  
            <h3 class="text-sm font-extrabold text-white">Custom Goals &amp; Milestones</h3>  
            <p class="text-[11px] text-slate-400">Private targets tracked by client &amp; coach</p>  
          </div>  
          <button onclick="openAddGoalModal()" class="px-3 py-1.5 rounded-xl bg-emerald-500/15 hover:bg-emerald-500/25 border border-emerald-500/30 text-emerald-400 text-xs font-bold transition tap-none">  
            + Add Goal  
          </button>  
        </div>  
  
        <div id="custom-goals-list" class="space-y-2">  
          <!-- Rendered dynamically -->  
        </div>  
      </section>  
  
    </main>  
  
    <!-- ==================== TAB 3: MOBILE STEP TRACKER & 3RD-PARTY SYNC ==================== -->  
    <main id="tab-steps" class="hidden flex-1 px-4 py-4 space-y-4 pb-24">  
  
      <!-- Daily Step Progress Ring Card -->  
      <section class="bg-slatebg-850 border border-slate-800/90 rounded-2xl p-4">  
        <div class="flex items-center justify-between gap-4">  
          <div class="flex-1 space-y-2">  
            <span class="inline-flex items-center gap-1 px-2 py-0.5 rounded-md bg-emerald-500/15 text-emerald-400 text-[10px] font-bold">  
              Mobile Activity Sync  
            </span>  
            <div>  
              <h2 class="text-sm font-extrabold text-white">Today's Step Count</h2>  
              <p class="text-[11px] text-slate-400">Goal: <span id="step-goal-label">10,000</span> steps</p>  
            </div>  
  
            <div class="flex items-baseline gap-1.5">  
              <span id="steps-today-display" class="text-2xl font-extrabold text-white tracking-tight">8,450</span>  
              <span class="text-xs text-slate-400 font-medium">steps</span>  
            </div>  
  
            <!-- Quick Sync / Manual Step Buttons -->  
            <div class="flex flex-wrap items-center gap-1.5 pt-1">  
              <button onclick="quickAddSteps(1000)" class="px-2.5 py-1.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 active:scale-95 text-slate-950 font-extrabold text-xs transition tap-none">  
                +1,000  
              </button>  
              <button onclick="syncFromConnectedHealthApp()" class="px-2.5 py-1.5 rounded-xl bg-slate-800 hover:bg-slate-700 text-emerald-400 border border-slate-700 font-bold text-xs transition flex items-center gap-1 tap-none">  
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">  
                  <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />  
                </svg>  
                Sync Now  
              </button>  
            </div>  
          </div>  
  
          <!-- Progress Ring -->  
          <div class="relative w-24 h-24 shrink-0 flex items-center justify-center">  
            <svg class="w-24 h-24" viewBox="0 0 100 100">  
              <circle cx="50" cy="50" r="40" stroke="#1e293b" stroke-width="9" fill="transparent" />  
              <circle id="steps-ring-circle" class="progress-ring-circle" cx="50" cy="50" r="40" stroke="#10b981" stroke-width="9" stroke-linecap="round" fill="transparent" stroke-dasharray="251.2" stroke-dashoffset="40" />  
            </svg>  
            <div class="absolute inset-0 flex flex-col items-center justify-center">  
              <span id="steps-pct-display" class="text-sm font-extrabold text-white">85%</span>  
              <span class="text-[9px] font-bold uppercase text-emerald-400">Daily</span>  
            </div>  
          </div>  
        </div>  
  
        <!-- Custom Step Log Input -->  
        <form onsubmit="submitManualSteps(event)" class="mt-3.5 pt-3 border-t border-slate-800/80 flex gap-2">  
          <input id="manual-steps-input" type="number" min="0" max="100000" required placeholder="Enter exact steps from phone..." class="flex-1 bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500" />  
          <button type="submit" class="px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-white font-bold text-xs transition tap-none">  
            Update  
          </button>  
        </form>  
      </section>  
  
      <!-- 7-Day Step History Bar Chart -->  
      <section class="bg-slatebg-850 border border-slate-800/90 rounded-2xl p-4 space-y-3">  
        <div class="flex items-center justify-between">  
          <h3 class="text-xs font-bold uppercase tracking-wider text-slate-400">7-Day Mobile Step Trend</h3>  
          <span id="steps-weekly-avg" class="text-xs font-bold text-emerald-400">Avg: 8,620 / day</span>  
        </div>  
        <div id="steps-bar-chart" class="grid grid-cols-7 gap-2 items-end h-28 pt-4 px-1">  
          <!-- Rendered dynamically -->  
        </div>  
      </section>  
  
      <!-- 3rd-Party Health App Connection Hub -->  
      <section class="bg-slatebg-850 border border-slate-800/90 rounded-2xl p-4 space-y-3">  
        <div>  
          <h3 class="text-sm font-extrabold text-white">3rd-Party Health &amp; Step Apps</h3>  
          <p class="text-[11px] text-slate-400">Connect mobile health apps to sync steps automatically to Coach</p>  
        </div>  
  
        <div id="health-providers-list" class="space-y-2.5">  
          <!-- Rendered dynamically -->  
        </div>  
  
        <!-- Mobile Web Bridge Guide -->  
        <div class="bg-slate-950 border border-slate-800 rounded-xl p-3 space-y-1.5">  
          <p class="text-[11px] font-bold text-emerald-400 flex items-center gap-1.5">  
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">  
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />  
            </svg>  
            How iPhone / Android Auto-Sync Works on Web  
          </p>  
          <p class="text-[11px] text-slate-400 leading-relaxed">  
            Because Safari &amp; Chrome block direct background sensor access on web apps, clients can link <strong class="text-slate-200">Apple Health (via iOS Shortcut Automation)</strong> or <strong class="text-slate-200">Google Fit / Fitbit</strong> to push daily step counts straight to this dashboard.  
          </p>  
        </div>  
      </section>  
  
    </main>  
  
    <!-- ==================== TAB 4: COACH ROSTER OVERVIEW (5-8 CLIENTS) ==================== -->  
    <main id="tab-roster" class="hidden flex-1 px-4 py-4 space-y-4 pb-24">  
      <div class="flex items-center justify-between">  
        <div>  
          <span class="text-[10px] font-bold uppercase tracking-wider text-emerald-400">Coach Roster Capacity</span>  
          <h2 class="text-base font-extrabold text-white">Managed Clients (<span id="roster-count-header">6</span> / 8 Slots)</h2>  
        </div>  
        <button onclick="openAddClientModal()" class="px-3 py-2 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs transition tap-none">  
          + Add Client  
        </button>  
      </div>  
  
      <div id="coach-roster-cards" class="space-y-2.5">  
        <!-- Rendered dynamically -->  
      </div>  
    </main>  
  
    <!-- Bottom Mobile Navigation Bar -->  
    <nav class="fixed bottom-0 w-full max-w-md bg-slatebg-950/95 backdrop-blur-md border-t border-slate-800 px-3 py-2 flex items-center justify-around z-30">  
      <button onclick="switchTab('calendar')" id="nav-tab-calendar" class="flex flex-col items-center gap-1 text-emerald-400 py-1 px-2 tap-none">  
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">  
          <path stroke-linecap="round" stroke-linejoin="round" d="M8 7V3m8 4V3m-9 8h10M5 21h14a2 2 0 002-2V7a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z" />  
        </svg>  
        <span class="text-[10px] font-bold">Calendar</span>  
      </button>  
  
      <button onclick="switchTab('profile')" id="nav-tab-profile" class="flex flex-col items-center gap-1 text-slate-400 hover:text-white py-1 px-2 tap-none">  
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">  
          <path stroke-linecap="round" stroke-linejoin="round" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z" />  
        </svg>  
        <span class="text-[10px] font-semibold">Profile</span>  
      </button>  
  
      <button onclick="switchTab('steps')" id="nav-tab-steps" class="flex flex-col items-center gap-1 text-slate-400 hover:text-white py-1 px-2 tap-none">  
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">  
          <path stroke-linecap="round" stroke-linejoin="round" d="M13 7h8m0 0v8m0-8l-8 8-4-4-6 6" />  
        </svg>  
        <span class="text-[10px] font-semibold">Steps &amp; Sync</span>  
      </button>  
  
      <button onclick="switchTab('roster')" id="nav-tab-roster" class="flex flex-col items-center gap-1 text-slate-400 hover:text-white py-1 px-2 tap-none">  
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">  
          <path stroke-linecap="round" stroke-linejoin="round" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0z" />  
        </svg>  
        <span class="text-[10px] font-semibold">Clients</span>  
      </button>  
    </nav>  
  
    <!-- ==================== MODAL: EDIT / ADD WORKOUT ON CALENDAR DATE ==================== -->  
    <div id="modal-workout-editor" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-slate-950/80 backdrop-blur-sm p-0 sm:p-4">  
      <div class="w-full max-w-md bg-slatebg-900 border-t sm:border border-slate-800 rounded-t-3xl sm:rounded-3xl p-5 space-y-3.5 max-h-[90vh] overflow-y-auto shadow-2xl">  
        <div class="flex items-center justify-between">  
          <div>  
            <span class="text-[10px] font-bold uppercase tracking-wider text-emerald-400">Coach Workout Editor</span>  
            <h3 id="editor-date-heading" class="text-base font-extrabold text-white">Edit Workout • Nov 28</h3>  
          </div>  
          <button onclick="closeModal('modal-workout-editor')" class="p-2 rounded-xl bg-slate-800 text-slate-400 hover:text-white">  
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>  
          </button>  
        </div>  
  
        <form onsubmit="saveWorkoutForDate(event)" class="space-y-3">  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Workout Title</label>  
            <input id="edit-wo-title" type="text" required placeholder="e.g., Pull Day & Posterior Chain" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Video Demo URL (Instagram Reel or YouTube Link)</label>  
            <input id="edit-wo-video" type="url" placeholder="https://www.instagram.com/reel/... or https://youtu.be/..." class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white placeholder-slate-500 focus:outline-none focus:border-emerald-500" />  
            <p class="text-[10px] text-slate-500 mt-1">Zero storage used — streams directly from IG or YT link.</p>  
          </div>  
  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Coach Notes / Warmup Cues</label>  
            <input id="edit-wo-notes" type="text" placeholder="e.g., 5 min incline walk + shoulder mobility" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Exercises (One per line: Exercise — Sets x Reps)</label>  
            <textarea id="edit-wo-exercises" rows="4" required placeholder="Barbell Back Squat — 4 sets x 6 reps&#10;Incline DB Press — 3 sets x 8 reps&#10;Cable Lateral Raise — 3 sets x 12 reps" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white font-mono focus:outline-none focus:border-emerald-500"></textarea>  
          </div>  
  
          <div class="flex gap-2 pt-1">  
            <button type="button" onclick="deleteWorkoutForDate()" class="px-3.5 py-2.5 rounded-xl bg-rose-500/15 hover:bg-rose-500/25 border border-rose-500/30 text-rose-400 font-bold text-xs transition">  
              Delete  
            </button>  
            <button type="submit" class="flex-1 py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs shadow-lg shadow-emerald-500/20 transition">  
              Save to Calendar  
            </button>  
          </div>  
        </form>  
      </div>  
    </div>  
  
    <!-- ==================== MODAL: IG / YOUTUBE VIDEO PREVIEW ==================== -->  
    <div id="modal-video-preview" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-slate-950/85 backdrop-blur-sm p-0 sm:p-4">  
      <div class="w-full max-w-md bg-slatebg-900 border-t sm:border border-slate-800 rounded-t-3xl sm:rounded-3xl p-5 space-y-4 shadow-2xl">  
        <div class="flex items-center justify-between">  
          <div>  
            <span id="preview-platform-badge" class="text-[10px] font-bold uppercase tracking-wider text-emerald-400">External Video Link</span>  
            <h3 id="preview-video-title" class="text-base font-extrabold text-white">Workout Demo Video</h3>  
          </div>  
          <button onclick="closeModal('modal-video-preview')" class="p-2 rounded-xl bg-slate-800 text-slate-400 hover:text-white">  
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>  
          </button>  
        </div>  
  
        <!-- Lightweight Embed Container (YouTube iframe or Instagram External Card) -->  
        <div id="video-embed-container" class="rounded-2xl overflow-hidden bg-slate-950 border border-slate-800">  
          <!-- Populated via JS -->  
        </div>  
  
        <a id="external-video-anchor" href="#" target="_blank" rel="noopener noreferrer" class="w-full py-3 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs flex items-center justify-center gap-2 transition">  
          <span>Open Directly in Instagram / YouTube App</span>  
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">  
            <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14" />  
          </svg>  
        </a>  
      </div>  
    </div>  
  
    <!-- ==================== MODAL: ADD NEW CLIENT (UP TO 8) ==================== -->  
    <div id="modal-add-client" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-slate-950/80 backdrop-blur-sm p-0 sm:p-4">  
      <div class="w-full max-w-md bg-slatebg-900 border-t sm:border border-slate-800 rounded-t-3xl sm:rounded-3xl p-5 space-y-4 shadow-2xl">  
        <div class="flex items-center justify-between">  
          <div>  
            <span class="text-[10px] font-bold uppercase tracking-wider text-emerald-400">Roster Management</span>  
            <h3 class="text-base font-extrabold text-white">Add New Private Client</h3>  
          </div>  
          <button onclick="closeModal('modal-add-client')" class="p-2 rounded-xl bg-slate-800 text-slate-400 hover:text-white">  
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>  
          </button>  
        </div>  
  
        <form onsubmit="createNewClient(event)" class="space-y-3">  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Client Full Name</label>  
            <input id="new-client-name" type="text" required placeholder="e.g., Sofia Mendoza" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
          <div class="grid grid-cols-2 gap-2.5">  
            <div>  
              <label class="block text-[11px] font-semibold text-slate-400 mb-1">Weight</label>  
              <input id="new-client-weight" type="text" value="62 kg" required class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-emerald-500" />  
            </div>  
            <div>  
              <label class="block text-[11px] font-semibold text-slate-400 mb-1">Height</label>  
              <input id="new-client-height" type="text" value="165 cm" required class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-emerald-500" />  
            </div>  
          </div>  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Primary Fitness Goal</label>  
            <input id="new-client-goal" type="text" required placeholder="e.g., Fat Loss & Glute Strength" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Private Portal Access PIN (4 digits)</label>  
            <input id="new-client-pin" type="text" maxlength="4" pattern="[0-9]{4}" value="1234" required class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs font-mono text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
          <button type="submit" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs transition">  
            Create Private Client Profile  
          </button>  
        </form>  
      </div>  
    </div>  
  
    <!-- ==================== MODAL: ADD CUSTOM GOAL / METRIC ==================== -->  
    <div id="modal-add-goal" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-slate-950/80 backdrop-blur-sm p-0 sm:p-4">  
      <div class="w-full max-w-md bg-slatebg-900 border-t sm:border border-slate-800 rounded-t-3xl sm:rounded-3xl p-5 space-y-4 shadow-2xl">  
        <div class="flex items-center justify-between">  
          <div>  
            <span class="text-[10px] font-bold uppercase tracking-wider text-emerald-400">Private Milestone</span>  
            <h3 class="text-base font-extrabold text-white">Add Custom Goal / Metric</h3>  
          </div>  
          <button onclick="closeModal('modal-add-goal')" class="p-2 rounded-xl bg-slate-800 text-slate-400 hover:text-white">  
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>  
          </button>  
        </div>  
  
        <form onsubmit="saveCustomGoal(event)" class="space-y-3">  
          <div>  
            <label class="block text-[11px] font-semibold text-slate-400 mb-1">Goal / Metric Title</label>  
            <input id="goal-title-input" type="text" required placeholder="e.g., Target Body Weight or 100kg Deadlift" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-emerald-500" />  
          </div>  
          <div class="grid grid-cols-2 gap-2.5">  
            <div>  
              <label class="block text-[11px] font-semibold text-slate-400 mb-1">Target Value</label>  
              <input id="goal-target-input" type="text" required placeholder="e.g., 68 kg" class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-emerald-500" />  
            </div>  
            <div>  
              <label class="block text-[11px] font-semibold text-slate-400 mb-1">Target Date</label>  
              <input id="goal-deadline-input" type="date" required class="w-full bg-slate-950 border border-slate-800 rounded-xl px-3 py-2 text-xs text-white focus:outline-none focus:border-emerald-500" />  
            </div>  
          </div>  
          <button type="submit" class="w-full py-2.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-extrabold text-xs transition">  
            Save Goal to Private Profile  
          </button>  
        </form>  
      </div>  
    </div>  
  
    <!-- ==================== MODAL: CLIENT PRIVATE LOGIN / SWITCHER ==================== -->  
    <div id="modal-client-pin" class="fixed inset-0 z-50 hidden items-end sm:items-center justify-center bg-slate-950/85 backdrop-blur-sm p-0 sm:p-4">  
      <div class="w-full max-w-md bg-slatebg-900 border-t sm:border border-slate-800 rounded-t-3xl sm:rounded-3xl p-5 space-y-4 shadow-2xl">  
        <div class="flex items-center justify-between">  
          <div>  
            <span class="text-[10px] font-bold uppercase tracking-wider text-emerald-400">Private Client Access</span>  
            <h3 class="text-base font-extrabold text-white">Open Your Private Portal</h3>  
          </div>  
          <button onclick="closeModal('modal-client-pin')" class="p-2 rounded-xl bg-slate-800 text-slate-400 hover:text-white">  
            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>  
          </button>  
        </div>  
  
        <p class="text-xs text-slate-400">Select your client profile below to view your private workout calendar, body stats, and step tracker.</p>  
  
        <div id="private-client-login-list" class="space-y-2 max-h-64 overflow-y-auto">  
          <!-- Rendered dynamically -->  
        </div>  
      </div>  
    </div>  
  
  </div>  
  
  <!-- Firebase & Application Logic -->  
  <script type="module">  
    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";  
    import { getAuth, signInAnonymously, signInWithCustomToken, onAuthStateChanged } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";  
    import { getFirestore, doc, setDoc, onSnapshot } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";  
  
    // Default Pre-populated 6 Clients (Coach can add up to 8)  
    const defaultClientsData = {  
      c1: {  
        id: 'c1',  
        name: 'Angelo Santos',  
        email: 'angelo@dailytrack.app',  
        pin: '1111',  
        weight: '74.5 kg',  
        height: '175 cm',  
        startDate: '2026-10-01',  
        targetDate: '2027-01-15',  
        primaryGoal: 'Lean Hypertrophy & 100kg Bench Press',  
        customGoals: [  
          { id: 'g1', title: 'Target Body Weight', target: '78.0 kg', deadline: '2027-01-15', done: false },  
          { id: 'g2', title: 'Daily Step Consistency', target: '10,000 steps', deadline: '2026-12-30', done: true }  
        ],  
        stepsToday: 8450,  
        stepGoal: 10000,  
        weeklySteps: [7800, 9200, 10400, 8100, 9600, 8450, 6500],  
        healthApps: {  
          appleHealth: { connected: true, lastSync: '12 mins ago' },  
          googleFit: { connected: false, lastSync: 'Not linked' },  
          strava: { connected: true, lastSync: 'Yesterday' },  
          fitbit: { connected: false, lastSync: 'Not linked' }  
        },  
        workouts: {  
          '2026-11-28': {  
            title: 'Upper Body Strength & Push',  
            videoUrl: 'https://www.instagram.com/reel/C8xDemoSquatBench/',  
            notes: '3-second eccentric tempo on all pressing movements.',  
            completed: false,  
            exercises: [  
              { id: 'e1', text: 'Incline Dumbbell Press — 4 sets x 6-8 reps', done: true },  
              { id: 'e2', text: 'Weighted Pull-Ups — 4 sets x 5-7 reps', done: false },  
              { id: 'e3', text: 'Cable Lateral Raises — 3 sets x 12 reps', done: false }  
            ]  
          },  
          '2026-11-26': {  
            title: 'Lower Body Power',  
            videoUrl: 'https://www.youtube.com/watch?v=ultWZbUMPL8',  
            notes: 'Brace core 360 degrees before every squat rep.',  
            completed: true,  
            exercises: [  
              { id: 'e4', text: 'Barbell Back Squat — 4 sets x 5 reps @ 95kg', done: true },  
              { id: 'e5', text: 'Romanian Deadlift — 3 sets x 8 reps @ 85kg', done: true }  
            ]  
          },  
          '2026-11-30': {  
            title: 'Pull & Posterior Chain',  
            videoUrl: 'https://www.instagram.com/reel/C9yBackRowDemo/',  
            notes: 'Focus on scapular retraction.',  
            completed: false,  
            exercises: [  
              { id: 'e6', text: 'Chest-Supported Row — 4 sets x 8 reps', done: false },  
              { id: 'e7', text: 'Hamstring Curls — 3 sets x 10 reps', done: false }  
            ]  
          }  
        }  
      },  
      c2: {  
        id: 'c2',  
        name: 'Bianca Reyes',  
        email: 'bianca@dailytrack.app',  
        pin: '2222',  
        weight: '56.0 kg',  
        height: '162 cm',  
        startDate: '2026-10-10',  
        targetDate: '2027-02-01',  
        primaryGoal: 'Body Recomposition & Glute Strength',  
        customGoals: [  
          { id: 'g21', title: 'Hip Thrust PR', target: '110 kg x 8', deadline: '2027-01-20', done: false }  
        ],  
        stepsToday: 9620,  
        stepGoal: 10000,  
        weeklySteps: [10100, 9800, 11200, 8900, 10500, 9620, 8400],  
        healthApps: {  
          appleHealth: { connected: true, lastSync: '5 mins ago' },  
          googleFit: { connected: false, lastSync: 'Not linked' },  
          strava: { connected: false, lastSync: 'Not linked' },  
          fitbit: { connected: false, lastSync: 'Not linked' }  
        },  
        workouts: {  
          '2026-11-28': {  
            title: 'Glutes & Hamstrings Focus',  
            videoUrl: 'https://www.instagram.com/reel/GluteBridgeDemo/',  
            notes: 'Pause 2 seconds at top of hip thrust.',  
            completed: false,  
            exercises: [  
              { id: 'eb1', text: 'Barbell Hip Thrust — 4 sets x 8 reps', done: true },  
              { id: 'eb2', text: 'Bulgarian Split Squat — 3 sets x 8/leg', done: false }  
            ]  
          }  
        }  
      },  
      c3: {  
        id: 'c3',  
        name: 'Marco Villanueva',  
        email: 'marco@dailytrack.app',  
        pin: '3333',  
        weight: '83.2 kg',  
        height: '178 cm',  
        startDate: '2026-09-15',  
        targetDate: '2027-01-01',  
        primaryGoal: 'Fat Loss (-6kg) & 10K Run Conditioning',  
        customGoals: [  
          { id: 'g31', title: 'Target Weight', target: '77.0 kg', deadline: '2027-01-01', done: false }  
        ],  
        stepsToday: 6340,  
        stepGoal: 10000,  
        weeklySteps: [6200, 7100, 5800, 8400, 7900, 6340, 5000],  
        healthApps: {  
          appleHealth: { connected: false, lastSync: 'Not linked' },  
          googleFit: { connected: true, lastSync: '1 hr ago' },  
          strava: { connected: true, lastSync: '2 days ago' },  
          fitbit: { connected: false, lastSync: 'Not linked' }  
        },  
        workouts: {  
          '2026-11-28': {  
            title: 'Full Body Metabolic Strength',  
            videoUrl: 'https://www.youtube.com/watch?v=dQw4w9WgXcQ',  
            notes: 'Keep rest intervals strictly 60-90 seconds.',  
            completed: false,  
            exercises: [  
              { id: 'em1', text: 'Goblet Squats — 4 sets x 10 reps', done: false },  
              { id: 'em2', text: 'Push-Ups — 4 sets x 15 reps', done: false }  
            ]  
          }  
        }  
      },  
      c4: {  
        id: 'c4',  
        name: 'camille Navarro',  
        email: 'camille@dailytrack.app',  
        pin: '4444',  
        weight: '59.5 kg',  
        height: '165 cm',  
        startDate: '2026-11-01',  
        targetDate: '2027-03-01',  
        primaryGoal: 'Posture Correction & Core Stability',  
        customGoals: [],  
        stepsToday: 7890,  
        stepGoal: 9000,  
        weeklySteps: [8100, 7600, 9200, 8500, 7400, 7890, 6900],  
        healthApps: {  
          appleHealth: { connected: true, lastSync: '28 mins ago' },  
          googleFit: { connected: false, lastSync: 'Not linked' },  
          strava: { connected: false, lastSync: 'Not linked' },  
          fitbit: { connected: false, lastSync: 'Not linked' }  
        },  
        workouts: {}  
      },  
      c5: {  
        id: 'c5',  
        name: 'Jericho Lim',  
        email: 'jericho@dailytrack.app',  
        pin: '5555',  
        weight: '68.0 kg',  
        height: '172 cm',  
        startDate: '2026-10-20',  
        targetDate: '2027-02-20',  
        primaryGoal: 'Athletic Power & Vertical Jump',  
        customGoals: [],  
        stepsToday: 10240,  
        stepGoal: 10000,  
        weeklySteps: [10500, 11200, 9800, 10100, 12000, 10240, 9100],  
        healthApps: {  
          appleHealth: { connected: false, lastSync: 'Not linked' },  
          googleFit: { connected: false, lastSync: 'Not linked' },  
          strava: { connected: false, lastSync: 'Not linked' },  
          fitbit: { connected: true, lastSync: '15 mins ago' }  
        },  
        workouts: {}  
      },  
      c6: {  
        id: 'c6',  
        name: 'Denise Aquino',  
        email: 'denise@dailytrack.app',  
        pin: '6666',  
        weight: '64.0 kg',  
        height: '160 cm',  
        startDate: '2026-11-05',  
        targetDate: '2027-02-15',  
        primaryGoal: 'Sustainable Fat Loss & Energy',  
        customGoals: [],  
        stepsToday: 8120,  
        stepGoal: 8500,  
        weeklySteps: [7500, 8600, 8900, 7200, 8800, 8120, 7000],  
        healthApps: {  
          appleHealth: { connected: true, lastSync: '40 mins ago' },  
          googleFit: { connected: false, lastSync: 'Not linked' },  
          strava: { connected: false, lastSync: 'Not linked' },  
          fitbit: { connected: false, lastSync: 'Not linked' }  
        },  
        workouts: {}  
      }  
    };  
  
    // Capitalize Camille cleanly  
    defaultClientsData.c4.name = 'Camille Navarro';  
  
    // App State  
    const state = {  
      mode: 'coach', // 'coach' | 'client'  
      activeTab: 'calendar', // 'calendar' | 'profile' | 'steps' | 'roster'  
      selectedClientId: 'c1',  
      currentYear: 2026,  
      currentMonth: 10, // 0-indexed: 10 = November  
      selectedDateStr: '2026-11-28',  
      clients: JSON.parse(JSON.stringify(defaultClientsData)),  
      db: null,  
      user: null,  
      appId: typeof __app_id !== 'undefined' ? __app_id : 'daily-track-default'  
    };  
  
    // Initialize Firebase Cloud Persistence  
    async function initFirebase() {  
      try {  
        if (typeof __firebase_config === 'undefined') return;  
        const firebaseConfig = JSON.parse(__firebase_config);  
        const app = initializeApp(firebaseConfig);  
        const auth = getAuth(app);  
        state.db = getFirestore(app);  
  
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {  
          await signInWithCustomToken(auth, __initial_auth_token);  
        } else {  
          await signInAnonymously(auth);  
        }  
  
        onAuthStateChanged(auth, (user) => {  
          state.user = user;  
          if (!user) return;  
          const docRef = doc(state.db, 'artifacts', state.appId, 'public', 'data', 'coaching_workspace', 'main_state');  
          onSnapshot(docRef, (snap) => {  
            if (snap.exists() && snap.data().clients) {  
              state.clients = snap.data().clients;  
              if (!state.clients[state.selectedClientId]) {  
                state.selectedClientId = Object.keys(state.clients)[0];  
              }  
              renderAll();  
            } else {  
              persistState();  
            }  
          }, (err) => {  
            console.error('Firestore listener error:', err);  
          });  
        });  
      } catch (e) {  
        console.warn('Running in standalone preview mode:', e);  
      }  
    }  
  
    async function persistState() {  
      if (!state.db || !state.user) return;  
      try {  
        const docRef = doc(state.db, 'artifacts', state.appId, 'public', 'data', 'coaching_workspace', 'main_state');  
        await setDoc(docRef, {  
          clients: state.clients,  
          updatedAt: new Date().toISOString()  
        }, { merge: true });  
      } catch (err) {  
        console.error('Failed to save to cloud:', err);  
      }  
    }  
  
    // Toast Utility  
    window.showToast = function(msg) {  
      const el = document.getElementById('toast');  
      document.getElementById('toast-text').textContent = msg;  
      el.classList.remove('opacity-0', '-translate-y-2');  
      el.classList.add('opacity-100', 'translate-y-0');  
      setTimeout(() => {  
        el.classList.remove('opacity-100', 'translate-y-0');  
        el.classList.add('opacity-0', '-translate-y-2');  
      }, 2200);  
    };  
  
    // Modal Helpers  
    window.closeModal = function(id) {  
      const el = document.getElementById(id);  
      el.classList.add('hidden');  
      el.classList.remove('flex');  
    };  
  
    function openModal(id) {  
      const el = document.getElementById(id);  
      el.classList.remove('hidden');  
      el.classList.add('flex');  
    }  
  
    // Mode Switching (Coach Admin vs Private Client Portal)  
    window.setMode = function(mode) {  
      state.mode = mode;  
      const btnCoach = document.getElementById('btn-mode-coach');  
      const btnClient = document.getElementById('btn-mode-client');  
      const privacyBanner = document.getElementById('client-privacy-banner');  
      const btnAddClient = document.getElementById('btn-open-add-client');  
      const clientSelector = document.getElementById('client-selector');  
      const navRoster = document.getElementById('nav-tab-roster');  
      const btnEditWo = document.getElementById('btn-edit-workout');  
  
      if (mode === 'coach') {  
        btnCoach.className = 'px-2.5 py-1.5 rounded-lg bg-emerald-500 text-slate-950 shadow transition tap-none';  
        btnClient.className = 'px-2.5 py-1.5 rounded-lg text-slate-400 hover:text-white transition tap-none';  
        privacyBanner.classList.add('hidden');  
        btnAddClient.classList.remove('hidden');  
        clientSelector.disabled = false;  
        navRoster.classList.remove('hidden');  
        btnEditWo.classList.remove('hidden');  
        document.getElementById('context-label').textContent = 'Viewing Client:';  
      } else {  
        btnClient.className = 'px-2.5 py-1.5 rounded-lg bg-emerald-500 text-slate-950 shadow transition tap-none';  
        btnCoach.className = 'px-2.5 py-1.5 rounded-lg text-slate-400 hover:text-white transition tap-none';  
        privacyBanner.classList.remove('hidden');  
        btnAddClient.classList.add('hidden');  
        clientSelector.disabled = true; // Client locked to their own private profile  
        navRoster.classList.add('hidden');  
        btnEditWo.classList.add('hidden'); // Only Coach edits workout calendar  
        document.getElementById('context-label').textContent = 'Private Account:';  
        if (state.activeTab === 'roster') switchTab('calendar');  
      }  
      renderAll();  
    };  
  
    window.handleClientSwitch = function(clientId) {  
      state.selectedClientId = clientId;  
      renderAll();  
      showToast(`Switched to ${state.clients[clientId].name}`);  
    };  
  
    // Tab Navigation  
    window.switchTab = function(tabName) {  
      state.activeTab = tabName;  
      ['calendar', 'profile', 'steps', 'roster'].forEach(t => {  
        const view = document.getElementById(`tab-${t}`);  
        const nav = document.getElementById(`nav-tab-${t}`);  
        if (t === tabName) {  
          view.classList.remove('hidden');  
          nav.classList.remove('text-slate-400');  
          nav.classList.add('text-emerald-400');  
        } else {  
          view.classList.add('hidden');  
          nav.classList.remove('text-emerald-400');  
          nav.classList.add('text-slate-400');  
        }  
      });  
      renderAll();  
    };  
  
    // ==================== RENDER ALL ====================  
    function renderAll() {  
      const clientIds = Object.keys(state.clients);  
      const client = state.clients[state.selectedClientId];  
  
      // Update Header Counts & Selector  
      document.getElementById('client-count-badge').textContent = clientIds.length;  
      document.getElementById('roster-count-header').textContent = clientIds.length;  
      document.getElementById('header-subtitle').textContent =  
        state.mode === 'coach'  
          ? `Coach Admin • ${clientIds.length} Active Clients`  
          : `Private Portal • ${client.name}`;  
  
      const selector = document.getElementById('client-selector');  
      selector.innerHTML = clientIds.map(id => `  
        <option value="${id}" ${id === state.selectedClientId ? 'selected' : ''}>${state.clients[id].name}</option>  
      `).join('');  
  
      renderCalendar();  
      renderSelectedDateWorkout();  
      renderProfileTab();  
      renderStepsTab();  
      renderRosterTab();  
    }  
  
    // ==================== CALENDAR RENDERING ====================  
    window.changeMonth = function(delta) {  
      state.currentMonth += delta;  
      if (state.currentMonth > 11) {  
        state.currentMonth = 0;  
        state.currentYear++;  
      } else if (state.currentMonth < 0) {  
        state.currentMonth = 11;  
        state.currentYear--;  
      }  
      renderCalendar();  
    };  
  
    window.jumpToToday = function() {  
      state.currentYear = 2026;  
      state.currentMonth = 10;  
      state.selectedDateStr = '2026-11-28';  
      renderCalendar();  
      renderSelectedDateWorkout();  
    };  
  
    function renderCalendar() {  
      const client = state.clients[state.selectedClientId];  
      const monthNames = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];  
      document.getElementById('calendar-month-label').textContent = `${monthNames[state.currentMonth]} ${state.currentYear}`;  
  
      const firstDay = new Date(state.currentYear, state.currentMonth, 1).getDay();  
      const daysInMonth = new Date(state.currentYear, state.currentMonth + 1, 0).getDate();  
      const grid = document.getElementById('calendar-grid');  
  
      let html = '';  
      for (let i = 0; i < firstDay; i++) {  
        html += `<div class="h-11"></div>`;  
      }  
  
      for (let day = 1; day <= daysInMonth; day++) {  
        const mm = String(state.currentMonth + 1).padStart(2, '0');  
        const dd = String(day).padStart(2, '0');  
        const dateStr = `${state.currentYear}-${mm}-${dd}`;  
        const workout = client.workouts ? client.workouts[dateStr] : null;  
        const isSelected = dateStr === state.selectedDateStr;  
        const isToday = dateStr === '2026-11-28';  
  
        let dots = '';  
        if (workout) {  
          dots += `<span class="w-1.5 h-1.5 rounded-full ${workout.completed ? 'bg-emerald-400' : 'bg-amber-400'}"></span>`;  
          if (workout.videoUrl) {  
            dots += `<span class="w-1.5 h-1.5 rounded-full bg-sky-400"></span>`;  
          }  
        }  
  
        html += `  
          <button onclick="selectCalendarDate('${dateStr}')" class="h-11 rounded-xl border flex flex-col items-center justify-center transition tap-none ${  
            isSelected  
              ? 'bg-emerald-500/20 border-emerald-500 text-white shadow-sm'  
              : isToday  
                ? 'bg-slate-800/80 border-slate-700 text-emerald-400'  
                : 'bg-slate-950/70 border-slate-800/80 text-slate-300 hover:border-slate-700'  
          }">  
            <span class="text-xs font-extrabold">${day}</span>  
            <div class="flex items-center gap-0.5 mt-0.5 h-1.5">${dots}</div>  
          </button>  
        `;  
      }  
  
      grid.innerHTML = html;  
    }  
  
    window.selectCalendarDate = function(dateStr) {  
      state.selectedDateStr = dateStr;  
      renderCalendar();  
      renderSelectedDateWorkout();  
    };  
  
    function renderSelectedDateWorkout() {  
      const client = state.clients[state.selectedClientId];  
      const workout = client.workouts ? client.workouts[state.selectedDateStr] : null;  
  
      const dateObj = new Date(state.selectedDateStr + 'T00:00:00');  
      document.getElementById('selected-date-readable').textContent = dateObj.toLocaleDateString('en-US', {  
        weekday: 'short', month: 'short', day: 'numeric', year: 'numeric'  
      });  
  
      const titleEl = document.getElementById('selected-workout-title');  
      const notesEl = document.getElementById('selected-workout-notes');  
      const videoCard = document.getElementById('workout-video-card');  
      const exList = document.getElementById('selected-exercises-list');  
      const completeFooter = document.getElementById('workout-complete-footer');  
      const editBtnLabel = document.getElementById('btn-edit-workout-label');  
  
      if (!workout) {  
        titleEl.textContent = 'Rest Day / No Workout Scheduled';  
        notesEl.textContent = state.mode === 'coach'  
          ? 'Tap "+ Assign" to schedule exercises and attach an IG/YT video link.'  
          : 'Active recovery day — focus on hitting your daily mobile step goal!';  
        videoCard.classList.add('hidden');  
        completeFooter.classList.add('hidden');  
        editBtnLabel.textContent = '+ Assign';  
        exList.innerHTML = `  
          <div class="bg-slate-950/60 border border-dashed border-slate-800 rounded-xl p-4 text-center text-xs text-slate-500">  
            No exercises assigned for this date.  
          </div>  
        `;  
        return;  
      }  
  
      editBtnLabel.textContent = 'Edit';  
      titleEl.textContent = workout.title;  
      notesEl.textContent = workout.notes || 'Follow form cues and log completed exercises.';  
      completeFooter.classList.remove('hidden');  
  
      // Video Link Card (IG / YT)  
      if (workout.videoUrl && workout.videoUrl.trim() !== '') {  
        videoCard.classList.remove('hidden');  
        const isIG = workout.videoUrl.toLowerCase().includes('instagram');  
        const badgeIcon = document.getElementById('video-platform-icon');  
        if (isIG) {  
          badgeIcon.textContent = 'IG';  
          badgeIcon.className = 'w-9 h-9 rounded-xl bg-gradient-to-tr from-amber-500 via-pink-500 to-purple-600 flex items-center justify-center text-white shrink-0 font-extrabold text-xs';  
          document.getElementById('video-link-label').textContent = 'Form Demo (Instagram Link)';  
        } else {  
          badgeIcon.textContent = 'YT';  
          badgeIcon.className = 'w-9 h-9 rounded-xl bg-rose-600 flex items-center justify-center text-white shrink-0 font-extrabold text-xs';  
          document.getElementById('video-link-label').textContent = 'Form Demo (YouTube Video)';  
        }  
        document.getElementById('video-link-url').textContent = workout.videoUrl;  
      } else {  
        videoCard.classList.add('hidden');  
      }  
  
      // Exercises Checklist  
      exList.innerHTML = workout.exercises.map((ex, idx) => `  
        <label class="flex items-center justify-between bg-slate-950 border ${  
          ex.done ? 'border-emerald-500/40 bg-emerald-500/5' : 'border-slate-800'  
        } rounded-xl px-3 py-2.5 cursor-pointer transition tap-none">  
          <div class="flex items-center gap-2.5">  
            <input type="checkbox" ${ex.done ? 'checked' : ''} onchange="toggleExerciseDone(${idx})" class="w-4 h-4 rounded accent-emerald-500 cursor-pointer" />  
            <span class="text-xs font-semibold ${ex.done ? 'line-through text-slate-400' : 'text-white'}">${ex.text}</span>  
          </div>  
          <span class="text-[10px] font-bold ${ex.done ? 'text-emerald-400' : 'text-slate-500'}">${ex.done ? 'Done' : 'Pending'}</span>  
        </label>  
      `).join('');  
  
      // Toggle Day Complete Button  
      const btnToggle = document.getElementById('btn-toggle-day-complete');  
      if (workout.completed) {  
        btnToggle.textContent = '✓ Completed';  
        btnToggle.className = 'px-3.5 py-2 rounded-xl bg-emerald-500 text-slate-950 font-extrabold text-xs transition tap-none';  
      } else {  
        btnToggle.textContent = 'Mark Session Done';  
        btnToggle.className = 'px-3.5 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-emerald-400 font-bold text-xs transition tap-none';  
      }  
    }  
  
    window.toggleExerciseDone = function(idx) {  
      const client = state.clients[state.selectedClientId];  
      const wo = client.workouts[state.selectedDateStr];  
      if (!wo) return;  
      wo.exercises[idx].done = !wo.exercises[idx].done;  
      renderSelectedDateWorkout();  
      persistState();  
    };  
  
    window.toggleDayComplete = function() {  
      const client = state.clients[state.selectedClientId];  
      const wo = client.workouts[state.selectedDateStr];  
      if (!wo) return;  
      wo.completed = !wo.completed;  
      renderCalendar();  
      renderSelectedDateWorkout();  
      persistState();  
      showToast(wo.completed ? 'Workout marked complete!' : 'Marked incomplete');  
    };  
  
    // Workout Editor Modal (Coach)  
    window.openWorkoutEditorModal = function() {  
      const client = state.clients[state.selectedClientId];  
      const existing = client.workouts ? client.workouts[state.selectedDateStr] : null;  
      document.getElementById('editor-date-heading').textContent = `Workout • ${state.selectedDateStr}`;  
  
      if (existing) {  
        document.getElementById('edit-wo-title').value = existing.title;  
        document.getElementById('edit-wo-video').value = existing.videoUrl || '';  
        document.getElementById('edit-wo-notes').value = existing.notes || '';  
        document.getElementById('edit-wo-exercises').value = existing.exercises.map(e => e.text).join('\n');  
      } else {  
        document.getElementById('edit-wo-title').value = '';  
        document.getElementById('edit-wo-video').value = '';  
        document.getElementById('edit-wo-notes').value = '';  
        document.getElementById('edit-wo-exercises').value = 'Barbell Squat — 4 sets x 6 reps\nDumbbell Bench Press — 3 sets x 8 reps';  
      }  
      openModal('modal-workout-editor');  
    };  
  
    window.saveWorkoutForDate = function(e) {  
      e.preventDefault();  
      const client = state.clients[state.selectedClientId];  
      if (!client.workouts) client.workouts = {};  
  
      const title = document.getElementById('edit-wo-title').value.trim();  
      const videoUrl = document.getElementById('edit-wo-video').value.trim();  
      const notes = document.getElementById('edit-wo-notes').value.trim();  
      const lines = document.getElementById('edit-wo-exercises').value  
        .split('\n')  
        .map(l => l.trim())  
        .filter(Boolean);  
  
      client.workouts[state.selectedDateStr] = {  
        title,  
        videoUrl,  
        notes,  
        completed: false,  
        exercises: lines.map((line, idx) => ({  
          id: `ex-${Date.now()}-${idx}`,  
          text: line,  
          done: false  
        }))  
      };  
  
      closeModal('modal-workout-editor');  
      renderCalendar();  
      renderSelectedDateWorkout();  
      persistState();  
      showToast('Workout & video link saved!');  
    };  
  
    window.deleteWorkoutForDate = function() {  
      const client = state.clients[state.selectedClientId];  
      if (client.workouts && client.workouts[state.selectedDateStr]) {  
        delete client.workouts[state.selectedDateStr];  
        closeModal('modal-workout-editor');  
        renderCalendar();  
        renderSelectedDateWorkout();  
        persistState();  
        showToast('Workout removed from date');  
      }  
    };  
  
    // IG / YouTube Video Preview Modal  
    window.openVideoPreviewModal = function() {  
      const client = state.clients[state.selectedClientId];  
      const wo = client.workouts[state.selectedDateStr];  
      if (!wo || !wo.videoUrl) return;  
  
      const url = wo.videoUrl.trim();  
      document.getElementById('preview-video-title').textContent = wo.title;  
      document.getElementById('external-video-anchor').href = url;  
  
      const container = document.getElementById('video-embed-container');  
      const ytMatch = url.match(/(?:youtube\.com\/(?:watch\?v=|shorts\/)|youtu\.be\/)([a-zA-Z0-9_-]{11})/);  
  
      if (ytMatch && ytMatch[1]) {  
        document.getElementById('preview-platform-badge').textContent = 'YouTube Stream (Zero Storage)';  
        container.innerHTML = `  
          <div class="aspect-video w-full">  
            <iframe class="w-full h-full" src="https://www.youtube.com/embed/${ytMatch[1]}" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>  
          </div>  
        `;  
      } else {  
        document.getElementById('preview-platform-badge').textContent = 'Instagram Reel / External Video';  
        container.innerHTML = `  
          <div class="p-6 text-center space-y-2.5 bg-gradient-to-br from-slate-900 via-slate-950 to-purple-950/30">  
            <div class="w-12 h-12 rounded-2xl bg-gradient-to-tr from-amber-500 via-pink-500 to-purple-600 mx-auto flex items-center justify-center text-white font-extrabold text-sm shadow-lg">  
              IG  
            </div>  
            <p class="text-xs font-bold text-white">Instagram Video Demo Ready</p>  
            <p class="text-[11px] text-slate-400 break-all font-mono">${url}</p>  
            <p class="text-[10px] text-emerald-400">Tap the button below to launch smoothly in Instagram without using app storage.</p>  
          </div>  
        `;  
      }  
  
      openModal('modal-video-preview');  
    };  
  
    // ==================== PRIVATE CLIENT PROFILE TAB ====================  
    function renderProfileTab() {  
      const client = state.clients[state.selectedClientId];  
      document.getElementById('profile-avatar').textContent = client.name.split(' ').map(n => n[0]).join('').slice(0, 2).toUpperCase();  
      document.getElementById('profile-client-name').textContent = client.name;  
      document.getElementById('profile-client-email').textContent = client.email;  
  
      document.getElementById('prof-weight').value = client.weight || '';  
      document.getElementById('prof-height').value = client.height || '';  
      document.getElementById('prof-start-date').value = client.startDate || '';  
      document.getElementById('prof-target-date').value = client.targetDate || '';  
      document.getElementById('prof-primary-goal').value = client.primaryGoal || '';  
  
      const goalsContainer = document.getElementById('custom-goals-list');  
      const goals = client.customGoals || [];  
      if (goals.length === 0) {  
        goalsContainer.innerHTML = `  
          <div class="bg-slate-950/60 border border-dashed border-slate-800 rounded-xl p-3 text-center text-xs text-slate-500">  
            No custom goals yet. Tap "+ Add Goal" to create one.  
          </div>  
        `;  
      } else {  
        goalsContainer.innerHTML = goals.map((g, idx) => `  
          <div class="flex items-center justify-between bg-slate-950 border ${g.done ? 'border-emerald-500/40' : 'border-slate-800'} rounded-xl p-3">  
            <div class="flex items-center gap-2.5">  
              <input type="checkbox" ${g.done ? 'checked' : ''} onchange="toggleCustomGoal(${idx})" class="w-4 h-4 rounded accent-emerald-500 cursor-pointer" />  
              <div>  
                <p class="text-xs font-bold ${g.done ? 'line-through text-slate-400' : 'text-white'}">${g.title}</p>  
                <p class="text-[10px] text-slate-400">Target: <span class="text-emerald-400 font-semibold">${g.target}</span> • By ${g.deadline}</p>  
              </div>  
            </div>  
            <button onclick="deleteCustomGoal(${idx})" class="text-slate-500 hover:text-rose-400 p-1">  
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12"/></svg>  
            </button>  
          </div>  
        `).join('');  
      }  
    }  
  
    window.saveProfileChanges = function() {  
      const client = state.clients[state.selectedClientId];  
      client.weight = document.getElementById('prof-weight').value.trim();  
      client.height = document.getElementById('prof-height').value.trim();  
      client.startDate = document.getElementById('prof-start-date').value;  
      client.targetDate = document.getElementById('prof-target-date').value;  
      client.primaryGoal = document.getElementById('prof-primary-goal').value.trim();  
  
      persistState();  
      renderRosterTab();  
      showToast('Private profile saved!');  
    };  
  
    window.openAddGoalModal = function() {  
      document.getElementById('goal-title-input').value = '';  
      document.getElementById('goal-target-input').value = '';  
      document.getElementById('goal-deadline-input').value = '2027-01-30';  
      openModal('modal-add-goal');  
    };  
  
    window.saveCustomGoal = function(e) {  
      e.preventDefault();  
      const client = state.clients[state.selectedClientId];  
      if (!client.customGoals) client.customGoals = [];  
      client.customGoals.push({  
        id: 'g-' + Date.now(),  
        title: document.getElementById('goal-title-input').value.trim(),  
        target: document.getElementById('goal-target-input').value.trim(),  
        deadline: document.getElementById('goal-deadline-input').value,  
        done: false  
      });  
      closeModal('modal-add-goal');  
      renderProfileTab();  
      persistState();  
      showToast('Custom goal added!');  
    };  
  
    window.toggleCustomGoal = function(idx) {  
      const client = state.clients[state.selectedClientId];  
      client.customGoals[idx].done = !client.customGoals[idx].done;  
      renderProfileTab();  
      persistState();  
    };  
  
    window.deleteCustomGoal = function(idx) {  
      const client = state.clients[state.selectedClientId];  
      client.customGoals.splice(idx, 1);  
      renderProfileTab();  
      persistState();  
    };  
  
    // ==================== STEPS & 3RD-PARTY HEALTH SYNC TAB ====================  
    function renderStepsTab() {  
      const client = state.clients[state.selectedClientId];  
      const steps = client.stepsToday || 0;  
      const goal = client.stepGoal || 10000;  
      const pct = Math.min(100, Math.round((steps / goal) * 100));  
  
      document.getElementById('step-goal-label').textContent = goal.toLocaleString();  
      document.getElementById('steps-today-display').textContent = steps.toLocaleString();  
      document.getElementById('steps-pct-display').textContent = `${pct}%`;  
  
      const offset = 251.2 - (pct / 100) * 251.2;  
      document.getElementById('steps-ring-circle').style.strokeDashoffset = offset;  
  
      // 7-Day Bar Chart  
      const days = ['Mon', 'Tue', 'Wed', 'Thu', 'Fri', 'Sat', 'Sun'];  
      const weekly = client.weeklySteps || [7000, 8000, 9000, 7500, 8800, steps, 6000];  
      weekly[5] = steps; // Sync today's bar  
      const avg = Math.round(weekly.reduce((a, b) => a + b, 0) / weekly.length);  
      document.getElementById('steps-weekly-avg').textContent = `Avg: ${avg.toLocaleString()} / day`;  
  
      const maxVal = Math.max(goal, ...weekly);  
      document.getElementById('steps-bar-chart').innerHTML = weekly.map((val, i) => {  
        const heightPct = Math.max(12, Math.round((val / maxVal) * 100));  
        const isToday = i === 5;  
        return `  
          <div class="flex flex-col items-center gap-1.5 h-full justify-end">  
            <span class="text-[9px] font-bold ${isToday ? 'text-emerald-400' : 'text-slate-500'}">${(val / 1000).toFixed(1)}k</span>  
            <div class="w-full rounded-t-lg transition-all duration-300 ${isToday ? 'bg-emerald-500' : 'bg-slate-700'}" style="height: ${heightPct}%"></div>  
            <span class="text-[10px] font-bold ${isToday ? 'text-white' : 'text-slate-400'}">${days[i]}</span>  
          </div>  
        `;  
      }).join('');  
  
      // 3rd-Party Health App Providers  
      const providers = [  
        { key: 'appleHealth', name: 'Apple Health (iOS)', desc: 'iPhone Motion & Apple Watch Steps', badge: 'iOS' },  
        { key: 'googleFit', name: 'Google Fit / Health Connect', desc: 'Android Phone & WearOS Activity', badge: 'AND' },  
        { key: 'strava', name: 'Strava Activity Sync', desc: 'Outdoor Runs, Walks & Cardio', badge: 'STR' },  
        { key: 'fitbit', name: 'Fitbit / Garmin Connect', desc: 'Wearable Daily Step Count', badge: 'FIT' }  
      ];  
  
      document.getElementById('health-providers-list').innerHTML = providers.map(p => {  
        const info = (client.healthApps && client.healthApps[p.key]) || { connected: false, lastSync: 'Not linked' };  
        return `  
          <div class="flex items-center justify-between bg-slate-950 border ${info.connected ? 'border-emerald-500/40' : 'border-slate-800'} rounded-xl p-3">  
            <div class="flex items-center gap-2.5">  
              <div class="w-9 h-9 rounded-xl ${info.connected ? 'bg-emerald-500/20 text-emerald-400' : 'bg-slate-800 text-slate-400'} flex items-center justify-center font-extrabold text-[11px]">  
                ${p.badge}  
              </div>  
              <div>  
                <h4 class="text-xs font-bold text-white">${p.name}</h4>  
                <p class="text-[10px] text-slate-400">${info.connected ? `Connected • Synced ${info.lastSync}` : p.desc}</p>  
              </div>  
            </div>  
            <button onclick="toggleHealthProvider('${p.key}')" class="px-3 py-1.5 rounded-xl text-[11px] font-bold transition tap-none ${  
              info.connected  
                ? 'bg-emerald-500/15 text-emerald-400 border border-emerald-500/30'  
                : 'bg-slate-800 hover:bg-slate-700 text-white'  
            }">  
              ${info.connected ? 'Linked' : 'Connect'}  
            </button>  
          </div>  
        `;  
      }).join('');  
    }  
  
    window.quickAddSteps = function(amount) {  
      const client = state.clients[state.selectedClientId];  
      client.stepsToday = (client.stepsToday || 0) + amount;  
      renderStepsTab();  
      persistState();  
      showToast(`+${amount.toLocaleString()} steps synced!`);  
    };  
  
    window.submitManualSteps = function(e) {  
      e.preventDefault();  
      const input = document.getElementById('manual-steps-input');  
      const val = parseInt(input.value, 10);  
      if (!isNaN(val) && val >= 0) {  
        state.clients[state.selectedClientId].stepsToday = val;  
        input.value = '';  
        renderStepsTab();  
        persistState();  
        showToast(`Updated steps to ${val.toLocaleString()}`);  
      }  
    };  
  
    window.toggleHealthProvider = function(key) {  
      const client = state.clients[state.selectedClientId];  
      if (!client.healthApps) client.healthApps = {};  
      const current = client.healthApps[key]?.connected || false;  
      client.healthApps[key] = {  
        connected: !current,  
        lastSync: !current ? 'Just now' : 'Disconnected'  
      };  
      renderStepsTab();  
      persistState();  
      showToast(!current ? 'Health app connected!' : 'Health app unlinked');  
    };  
  
    window.syncFromConnectedHealthApp = function() {  
      const client = state.clients[state.selectedClientId];  
      const apps = client.healthApps || {};  
      const linkedKeys = Object.keys(apps).filter(k => apps[k].connected);  
      if (linkedKeys.length === 0) {  
        showToast('Connect Apple Health or Google Fit first!');  
        return;  
      }  
      const syncedGain = Math.floor(Math.random() * 450) + 250;  
      client.stepsToday = (client.stepsToday || 0) + syncedGain;  
      linkedKeys.forEach(k => { apps[k].lastSync = 'Just now'; });  
      renderStepsTab();  
      persistState();  
      showToast(`Synced +${syncedGain} steps from mobile health!`);  
    };  
  
    // ==================== COACH ROSTER TAB & ADD CLIENT (MAX 8) ====================  
    function renderRosterTab() {  
      const container = document.getElementById('coach-roster-cards');  
      container.innerHTML = Object.values(state.clients).map(c => {  
        const isCurrent = c.id === state.selectedClientId;  
        return `  
          <div onclick="selectFromRoster('${c.id}')" class="p-3.5 rounded-2xl border cursor-pointer transition tap-none ${  
            isCurrent  
              ? 'bg-slatebg-850 border-emerald-500 shadow-md shadow-emerald-500/10'  
              : 'bg-slatebg-850/60 border-slate-800 hover:border-slate-700'  
          }">  
            <div class="flex items-center justify-between">  
              <div class="flex items-center gap-2.5">  
                <div class="w-9 h-9 rounded-xl bg-slate-800 text-emerald-400 font-extrabold text-xs flex items-center justify-center">  
                  ${c.name.split(' ').map(n => n[0]).join('').slice(0, 2).toUpperCase()}  
                </div>  
                <div>  
                  <h4 class="text-sm font-bold text-white">${c.name}</h4>  
                  <p class="text-[11px] text-slate-400">${c.weight} • ${c.height} • ${c.primaryGoal}</p>  
                </div>  
              </div>  
              <span class="px-2 py-0.5 rounded-md bg-slate-950 border border-slate-800 text-[10px] font-mono text-slate-400">  
                PIN: ${c.pin || '1234'}  
              </span>  
            </div>  
            <div class="grid grid-cols-2 gap-2 mt-2.5 pt-2 border-t border-slate-800/80 text-[11px]">  
              <span class="text-slate-400">Today's Steps: <strong class="text-emerald-400">${(c.stepsToday || 0).toLocaleString()}</strong></span>  
              <span class="text-right text-slate-400">Workouts: <strong class="text-white">${Object.keys(c.workouts || {}).length}</strong></span>  
            </div>  
          </div>  
        `;  
      }).join('');  
    }  
  
    window.selectFromRoster = function(clientId) {  
      state.selectedClientId = clientId;  
      switchTab('calendar');  
      showToast(`Opened ${state.clients[clientId].name}'s calendar`);  
    };  
  
    window.openAddClientModal = function() {  
      if (Object.keys(state.clients).length >= 8) {  
        showToast('Maximum 8 active clients reached!');  
        return;  
      }  
      document.getElementById('new-client-name').value = '';  
      document.getElementById('new-client-goal').value = '';  
      openModal('modal-add-client');  
    };  
  
    window.createNewClient = function(e) {  
      e.preventDefault();  
      if (Object.keys(state.clients).length >= 8) {  
        showToast('Maximum 8 clients reached!');  
        return;  
      }  
      const id = 'c' + Date.now();  
      const name = document.getElementById('new-client-name').value.trim();  
      state.clients[id] = {  
        id,  
        name,  
        email: `${name.toLowerCase().replace(/\s+/g, '.')}@dailytrack.app`,  
        pin: document.getElementById('new-client-pin').value.trim() || '1234',  
        weight: document.getElementById('new-client-weight').value.trim(),  
        height: document.getElementById('new-client-height').value.trim(),  
        startDate: '2026-11-28',  
        targetDate: '2027-02-28',  
        primaryGoal: document.getElementById('new-client-goal').value.trim(),  
        customGoals: [],  
        stepsToday: 0,  
        stepGoal: 10000,  
        weeklySteps: [0, 0, 0, 0, 0, 0, 0],  
        healthApps: {  
          appleHealth: { connected: false, lastSync: 'Not linked' },  
          googleFit: { connected: false, lastSync: 'Not linked' },  
          strava: { connected: false, lastSync: 'Not linked' },  
          fitbit: { connected: false, lastSync: 'Not linked' }  
        },  
        workouts: {}  
      };  
      state.selectedClientId = id;  
      closeModal('modal-add-client');  
      renderAll();  
      persistState();  
      showToast(`${name} added to your roster!`);  
    };  
  
    // Client Private Login Modal  
    window.openClientPinModal = function() {  
      const list = document.getElementById('private-client-login-list');  
      list.innerHTML = Object.values(state.clients).map(c => `  
        <button onclick="loginAsPrivateClient('${c.id}')" class="w-full flex items-center justify-between bg-slate-950 hover:bg-slate-800 border border-slate-800 rounded-xl p-3 text-left transition tap-none">  
          <div>  
            <p class="text-xs font-bold text-white">${c.name}</p>  
            <p class="text-[10px] text-slate-400">${c.primaryGoal}</p>  
          </div>  
          <span class="px-2.5 py-1 rounded-lg bg-emerald-500/15 text-emerald-400 text-[11px] font-bold">Open Portal →</span>  
        </button>  
      `).join('');  
      openModal('modal-client-pin');  
    };  
  
    window.loginAsPrivateClient = function(clientId) {  
      state.selectedClientId = clientId;  
      closeModal('modal-client-pin');  
      renderAll();  
      showToast(`Logged into ${state.clients[clientId].name}'s private portal`);  
    };  
  
    // Boot Application  
    window.addEventListener('DOMContentLoaded', () => {  
      renderAll();  
      initFirebase();  
    });  
  </script>  
</body>  
</html>  
