```html
<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>MOBILE BD PLUS - অনলাইন লাইভ স্টক বট</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Hind+Siliguri:wght@400;500;600;700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['"Hind Siliguri"', '"Inter"', 'sans-serif']
          },
          colors: {
            brandNavy: '#0B1F3A',
            brandCyan: '#00AEEF'
          }
        }
      }
    };
  </script>
  <style>
    * {
      -webkit-tap-highlight-color: transparent;
    }
    html, body {
      height: 100%;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
    }
    .chat-wallpaper {
      background-color: #f3f6fa;
      background-image: radial-gradient(#cbd5e1 1px, transparent 1px);
      background-size: 18px 18px;
    }
    .dark .chat-wallpaper {
      background-color: #09111e;
      background-image: radial-gradient(#1e293b 1px, transparent 1px);
      background-size: 18px 18px;
    }
    .custom-scroll::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    .custom-scroll::-webkit-scrollbar-thumb {
      background: rgba(100, 116, 139, 0.35);
      border-radius: 9999px;
    }
    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(8px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }
    .msg-anim {
      animation: fadeSlideUp 0.2s ease-out forwards;
    }
  </style>
</head>
<body class="bg-slate-100 dark:bg-slate-950 text-slate-900 dark:text-slate-100 antialiased selection:bg-brandCyan/20">
  <!-- Main App Shell -->
  <div id="appRoot" class="w-full h-full min-h-screen flex flex-col max-w-2xl mx-auto bg-white dark:bg-slate-900 shadow-2xl sm:my-0 border-x border-slate-200/80 dark:border-slate-800">

    <!-- Top Brand Header -->
    <header class="bg-[#0B1F3A] text-white px-3 sm:px-4 py-3 flex items-center justify-between gap-2 shrink-0 border-b border-slate-800/80">
      <div class="flex items-center gap-2.5 min-w-0">
        <!-- MOBILE BD PLUS Logo Mark (Navy + Cyan Smartphone Signal + Plus) -->
        <div class="w-11 h-11 rounded-2xl bg-white flex items-center justify-center shadow-md shrink-0 border border-cyan-400/30">
          <svg viewBox="0 0 64 64" class="w-9 h-9" fill="none" xmlns="http://www.w3.org/2000/svg" aria-label="MOBILE BD PLUS Logo">
            <rect x="15" y="6" width="34" height="52" rx="7" stroke="#0B1F3A" stroke-width="4.5" fill="#FFFFFF" />
            <path d="M27 11.5H37" stroke="#0B1F3A" stroke-width="3" stroke-linecap="round" />
            <rect x="23" y="34" width="4" height="10" rx="1.5" fill="#00AEEF" />
            <rect x="29.5" y="28" width="4" height="16" rx="1.5" fill="#00AEEF" />
            <rect x="36" y="22" width="4" height="22" rx="1.5" fill="#00AEEF" />
            <circle cx="46" cy="46" r="10" fill="#0B1F3A" />
            <path d="M46 41.5V50.5M41.5 46H50.5" stroke="#00AEEF" stroke-width="3.2" stroke-linecap="round" />
          </svg>
        </div>

        <div class="min-w-0">
          <div class="flex items-center gap-1.5">
            <h1 class="font-bold text-sm sm:text-base tracking-tight truncate text-white">MOBILE BD PLUS</h1>
            <span class="hidden xs:inline-block px-1.5 py-0.5 text-[10px] font-semibold rounded bg-[#00AEEF]/20 text-[#5ce1ff] border border-[#00AEEF]/40">
              লাইভ
            </span>
          </div>
          <p id="roleSubtext" class="text-[11px] sm:text-xs text-cyan-200/90 truncate">
            🔒 ভিউ মোড • শুধুমাত্র দাম ও স্টক দেখা যাবে
          </p>
        </div>
      </div>

      <!-- Header Action Buttons -->
      <div class="flex items-center gap-1.5 shrink-0">
        <button
          id="roleToggleBtn"
          type="button"
          onclick="handleRoleButtonClick()"
          class="px-2.5 py-1.5 rounded-xl text-xs font-bold transition flex items-center gap-1 bg-amber-400/15 hover:bg-amber-400/25 text-amber-200 border border-amber-300/35"
          title="অ্যাডমিন পিন দিয়ে আনলক করুন"
        >
          <span id="roleBtnIcon">🔒</span>
          <span id="roleBtnLabel">Admin</span>
        </button>

        <button
          id="quickAddHeaderBtn"
          type="button"
          onclick="openProductModal()"
          class="hidden w-9 h-9 rounded-xl bg-[#00AEEF] hover:bg-[#0099d6] text-[#0B1F3A] font-extrabold text-lg items-center justify-center shadow transition"
          title="নতুন পণ্য যোগ করুন"
        >
          +
        </button>

        <button
          type="button"
          onclick="toggleThemeMode()"
          class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/20 text-white flex items-center justify-center transition"
          title="থিম পরিবর্তন"
        >
          <span id="themeIcon">🌙</span>
        </button>

        <button
          type="button"
          onclick="openSettingsModal()"
          class="w-9 h-9 rounded-xl bg-white/10 hover:bg-white/20 text-white flex items-center justify-center transition"
          title="সেটিংস ও লাইভ সিঙ্ক"
        >
          ⚙️
        </button>
      </div>
    </header>

    <!-- Stock Summary & Online Live Status Bar -->
    <div class="bg-slate-50 dark:bg-slate-800/95 px-3 sm:px-4 py-2 border-b border-slate-200 dark:border-slate-700/80 flex items-center justify-between gap-2 text-xs shrink-0">
      <div class="flex items-center gap-2 flex-wrap min-w-0">
        <span class="font-medium text-slate-700 dark:text-slate-300">
          আইটেম: <strong id="summaryItems" class="text-[#0B1F3A] dark:text-[#00AEEF]">০টি</strong>
        </span>
        <span class="text-slate-300 dark:text-slate-600">|</span>
        <span class="font-medium text-slate-700 dark:text-slate-300">
          স্টক: <strong id="summaryStock" class="text-[#0B1F3A] dark:text-[#00AEEF]">০ পিস</strong>
        </span>
        <span id="liveStatusPill" class="px-2 py-0.5 rounded-full text-[11px] font-semibold bg-amber-100 text-amber-800 dark:bg-amber-950/70 dark:text-amber-300 border border-amber-200 dark:border-amber-800/60">
          🔄 সংযোগ যাচাই হচ্ছে...
        </span>
      </div>

      <button
        type="button"
        onclick="runQuickCommand('সব প্রোডাক্ট দেখাও')"
        class="text-teal-700 dark:text-teal-400 hover:underline font-bold shrink-0"
      >
        সব তালিকা
      </button>
    </div>

    <!-- Offline / Network Notice Banner -->
    <div id="networkOfflineBanner" class="hidden bg-rose-600 text-white px-3.5 py-2 text-xs font-semibold flex items-center justify-between gap-2 shrink-0">
      <span>🔴 নেটওয়ার্ক সংযোগ নেই — লাইভ স্টক সিঙ্কের জন্য ইন্টারনেট চালু করুন।</span>
      <button
        type="button"
        onclick="forceLiveSyncNow(true)"
        class="px-2.5 py-1 rounded-lg bg-white/20 hover:bg-white/30 text-white text-[11px] font-bold shrink-0"
      >
        পুনরায় চেষ্টা
      </button>
    </div>

    <!-- Chat Messages Area -->
    <main id="chatContainer" class="flex-1 overflow-y-auto custom-scroll chat-wallpaper p-3 sm:p-4 space-y-3.5"></main>

    <!-- Quick Action Chips -->
    <div id="quickChipsBar" class="bg-white/95 dark:bg-slate-900/95 backdrop-blur px-3 py-2 border-t border-slate-200/80 dark:border-slate-800 flex items-center gap-2 overflow-x-auto custom-scroll shrink-0"></div>

    <!-- Chat Input Bar -->
    <form onsubmit="handleChatSubmit(event)" class="bg-white dark:bg-slate-900 px-3 py-2.5 border-t border-slate-200 dark:border-slate-800 flex items-center gap-2 shrink-0">
      <input
        id="chatInput"
        type="text"
        autocomplete="off"
        placeholder="প্রোডাক্টের নাম লিখুন (যেমন: রাউটার, ONU, ডিসপ্লে)..."
        class="flex-1 min-w-0 px-3.5 py-2.5 rounded-2xl bg-slate-100 dark:bg-slate-800 text-slate-900 dark:text-slate-100 placeholder-slate-400 dark:placeholder-slate-500 text-sm focus:outline-none focus:ring-2 focus:ring-[#00AEEF]"
      />
      <button
        type="submit"
        class="w-11 h-11 rounded-2xl bg-teal-600 hover:bg-teal-700 active:scale-95 text-white font-bold flex items-center justify-center shadow transition shrink-0"
        aria-label="মেসেজ পাঠান"
      >
        ➤
      </button>
    </form>
  </div>

  <!-- Toast Notification -->
  <div id="toastBox" class="fixed bottom-20 left-1/2 -translate-x-1/2 z-50 pointer-events-none opacity-0 transition-all duration-200 px-4 py-2 rounded-2xl bg-[#0B1F3A] text-white text-xs sm:text-sm font-semibold shadow-xl border border-cyan-400/30 max-w-[90vw] text-center"></div>

  <!-- Admin PIN Modal -->
  <div id="pinModal" class="hidden fixed inset-0 z-40 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="w-full max-w-sm rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-5 space-y-4 msg-anim">
      <div class="flex items-center justify-between">
        <h2 class="font-bold text-base text-[#0B1F3A] dark:text-white">🛡️ অ্যাডমিন পিন লগইন</h2>
        <button type="button" onclick="closePinModal()" class="w-8 h-8 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 font-bold">✕</button>
      </div>
      <p class="text-xs text-slate-600 dark:text-slate-400 leading-relaxed">
        নতুন পণ্য যোগ, দাম/স্টক পরিবর্তন বা মুছতে অ্যাডমিন পিন দিন। (ডিফল্ট পিন: <strong class="text-[#0B1F3A] dark:text-[#00AEEF]">1234</strong>)
      </p>
      <form onsubmit="submitPinLogin(event)" class="space-y-3">
        <input
          id="pinInput"
          type="password"
          inputmode="numeric"
          maxlength="12"
          required
          placeholder="অ্যাডমিন পিন লিখুন"
          class="w-full px-3.5 py-2.5 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm font-semibold tracking-widest focus:outline-none focus:ring-2 focus:ring-[#00AEEF]"
        />
        <p id="pinErrorMsg" class="hidden text-xs font-semibold text-rose-600 dark:text-rose-400"></p>
        <div class="flex items-center justify-end gap-2 pt-1">
          <button type="button" onclick="closePinModal()" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold text-slate-700 dark:text-slate-300">
            বাতিল
          </button>
          <button type="submit" class="px-4 py-2 rounded-xl bg-[#0B1F3A] hover:bg-[#13325c] text-white text-xs font-bold">
            আনলক করুন
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Add / Edit Product Modal (Admin Only) -->
  <div id="productModal" class="hidden fixed inset-0 z-40 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="w-full max-w-md rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-5 space-y-4 msg-anim">
      <div class="flex items-center justify-between">
        <h2 id="productModalTitle" class="font-bold text-base text-[#0B1F3A] dark:text-white">➕ নতুন পণ্য যোগ করুন</h2>
        <button type="button" onclick="closeProductModal()" class="w-8 h-8 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 font-bold">✕</button>
      </div>

      <form onsubmit="submitProductForm(event)" class="space-y-3">
        <input id="editProductId" type="hidden" />
        <div>
          <label class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1">পণ্যের নাম *</label>
          <input
            id="prodNameInput"
            type="text"
            required
            placeholder="যেমন: Redmi Note 13 Display"
            class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-[#00AEEF]"
          />
        </div>

        <div class="grid grid-cols-3 gap-2.5">
          <div>
            <label class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1">কেনা দাম (৳) *</label>
            <input
              id="prodBuyInput"
              type="text"
              inputmode="numeric"
              required
              placeholder="1200"
              class="w-full px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-[#00AEEF]"
            />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1">বিক্রি দাম (৳) *</label>
            <input
              id="prodSellInput"
              type="text"
              inputmode="numeric"
              required
              placeholder="1500"
              class="w-full px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-[#00AEEF]"
            />
          </div>
          <div>
            <label class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1">স্টক (পিস) *</label>
            <input
              id="prodStockInput"
              type="text"
              inputmode="numeric"
              required
              placeholder="10"
              class="w-full px-3 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-[#00AEEF]"
            />
          </div>
        </div>

        <div>
          <label class="block text-xs font-semibold text-slate-700 dark:text-slate-300 mb-1">নোট / ভ্যারিয়েন্ট (ঐচ্ছিক)</label>
          <input
            id="prodNoteInput"
            type="text"
            placeholder="যেমন: অরিজিনাল / ৩ মাস ওয়ারেন্টি"
            class="w-full px-3.5 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm focus:outline-none focus:ring-2 focus:ring-[#00AEEF]"
          />
        </div>

        <div class="flex items-center justify-end gap-2 pt-2">
          <button type="button" onclick="closeProductModal()" class="px-4 py-2 rounded-xl bg-slate-100 dark:bg-slate-800 text-xs font-bold text-slate-700 dark:text-slate-300">
            বাতিল
          </button>
          <button type="submit" class="px-4 py-2 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-xs font-bold shadow">
            সেভ ও লাইভ আপডেট
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- Settings & Live Sync Modal -->
  <div id="settingsModal" class="hidden fixed inset-0 z-40 bg-slate-950/60 backdrop-blur-xs flex items-center justify-center p-4">
    <div class="w-full max-w-lg max-h-[88vh] overflow-y-auto custom-scroll rounded-3xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-800 shadow-2xl p-5 space-y-4 msg-anim">
      <div class="flex items-center justify-between border-b border-slate-200 dark:border-slate-800 pb-3">
        <h2 class="font-bold text-base text-[#0B1F3A] dark:text-white">⚙️ সেটিংস ও অনলাইন লাইভ সিঙ্ক</h2>
        <button type="button" onclick="closeSettingsModal()" class="w-8 h-8 rounded-xl bg-slate-100 dark:bg-slate-800 text-slate-600 dark:text-slate-300 font-bold">✕</button>
      </div>

      <!-- Live Status Summary -->
      <div class="p-3 rounded-2xl bg-slate-100 dark:bg-slate-800/80 text-xs space-y-1">
        <div class="font-bold text-[#0B1F3A] dark:text-[#00AEEF]" id="syncDetailStatus">🔄 লাইভ ক্লাউড সংযোগ যাচাই হচ্ছে...</div>
        <div class="text-slate-600 dark:text-slate-400" id="syncRoomDisplay">রুম আইডি: mobile-bd-plus-live-shop</div>
      </div>

      <!-- Share View-Only Link -->
      <div class="p-3.5 rounded-2xl bg-sky-50 dark:bg-sky-950/35 border border-sky-200 dark:border-sky-800/60 space-y-2">
        <h3 class="font-bold text-xs sm:text-sm text-sky-900 dark:text-sky-300">🔗 স্টাফদের জন্য ভিউ-অনলি লাইভ লিংক</h3>
        <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">
          এই লিংকটি স্টাফ বা অন্যদের দিলে তারা <strong>ভিউ মোডে</strong> খুলবে। আপনি অ্যাডমিন প্যানেল থেকে আপডেট করলে তাদের ফোনে লাইভ স্টক আপডেট হয়ে যাবে।
        </p>
        <div class="flex items-center gap-2 flex-wrap pt-1">
          <button type="button" onclick="copyStaffShareLink()" class="px-3.5 py-2 rounded-xl bg-[#0B1F3A] hover:bg-[#13325c] text-white text-xs font-bold">
            📋 ভিউ লিংক কপি করুন
          </button>
          <button type="button" onclick="forceLiveSyncNow(true)" class="px-3.5 py-2 rounded-xl bg-white dark:bg-slate-800 border border-sky-300 dark:border-sky-700 text-sky-800 dark:text-sky-300 text-xs font-bold">
            🔄 এখনই সিঙ্ক করুন
          </button>
        </div>
      </div>

      <!-- Cloud Sync Room & Optional Firebase Config -->
      <div class="p-3.5 rounded-2xl bg-emerald-50/80 dark:bg-emerald-950/30 border border-emerald-200 dark:border-emerald-800/60 space-y-2.5">
        <h3 class="font-bold text-xs sm:text-sm text-emerald-900 dark:text-emerald-300">🌐 লাইভ ক্লাউড রুম ও Firebase সেটআপ</h3>
        <p class="text-xs text-slate-600 dark:text-slate-300 leading-relaxed">
          ডিফল্টভাবে পাবলিক লাইভ ক্লাউড রুম সক্রিয় থাকে। চাইলে নিজের <strong>Firebase Realtime Database URL</strong> এবং একটি ইউনিক <strong>Shop Room ID</strong> সেট করতে পারেন।
        </p>
        <form onsubmit="saveCloudSettings(event)" class="space-y-2.5">
          <div>
            <label class="block text-[11px] font-semibold text-slate-700 dark:text-slate-300 mb-1">Shop Live Room ID *</label>
            <input
              id="settingsRoomInput"
              type="text"
              required
              placeholder="mobile-bd-plus-live-shop"
              class="w-full px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs font-medium"
            />
          </div>
          <div>
            <label class="block text-[11px] font-semibold text-slate-700 dark:text-slate-300 mb-1">Firebase Realtime Database URL (ঐচ্ছিক)</label>
            <input
              id="settingsFirebaseUrlInput"
              type="url"
              placeholder="https://your-project-default-rtdb.firebaseio.com"
              class="w-full px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs"
            />
          </div>
          <div class="flex items-center gap-2 flex-wrap pt-1">
            <button type="submit" class="px-3.5 py-2 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white text-xs font-bold">
              সেভ ও কানেক্ট
            </button>
            <button type="button" onclick="restoreDefaultCloudRoom()" class="px-3 py-2 rounded-xl bg-slate-200/80 dark:bg-slate-800 text-slate-800 dark:text-slate-200 text-xs font-bold">
              ডিফল্ট রুমে ফিরুন
            </button>
          </div>
        </form>
      </div>

      <!-- Admin PIN Management -->
      <div id="adminPinSection" class="p-3.5 rounded-2xl bg-amber-50/80 dark:bg-amber-950/25 border border-amber-200 dark:border-amber-800/50 space-y-2.5">
        <div class="flex items-center justify-between">
          <h3 class="font-bold text-xs sm:text-sm text-amber-950 dark:text-amber-200">🔑 অ্যাডমিন পিন নিয়ন্ত্রণ</h3>
          <span id="roleBadgeInModal" class="text-[11px] font-bold px-2 py-0.5 rounded-full bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300">
            ভিউ মোড
          </span>
        </div>

        <div id="adminUnlockedControls" class="hidden space-y-2.5">
          <form onsubmit="changeAdminPin(event)" class="flex items-center gap-2">
            <input
              id="newAdminPinInput"
              type="password"
              inputmode="numeric"
              minlength="4"
              maxlength="12"
              required
              placeholder="নতুন পিন (কমপক্ষে ৪ সংখ্যা)"
              class="flex-1 min-w-0 px-3 py-2 rounded-xl bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-xs"
            />
            <button type="submit" class="px-3.5 py-2 rounded-xl bg-amber-600 hover:bg-amber-700 text-white text-xs font-bold shrink-0">
              পিন বদলান
            </button>
          </form>

          <div class="flex items-center justify-between gap-2 pt-1 flex-wrap">
            <button type="button" onclick="lockToViewMode()" class="px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-900 text-white text-xs font-bold">
              🔒 ভিউ মোডে লক করুন
            </button>
            <button id="resetDemoBtn" type="button" onclick="resetCatalogToDefault()" class="px-3 py-2 rounded-xl bg-rose-100 hover:bg-rose-200 dark:bg-rose-950/60 text-rose-700 dark:text-rose-300 text-xs font-bold">
              ♻️ ডেমো ডাটা রিসেট
            </button>
          </div>
        </div>

        <div id="adminLockedNotice" class="flex items-center justify-between gap-2">
          <p class="text-xs text-slate-600 dark:text-slate-400">
            পিন বদলাতে বা রিসেট করতে আগে অ্যাডমিন আনলক করুন।
          </p>
          <button type="button" onclick="closeSettingsModal(); openPinModal();" class="px-3 py-1.5 rounded-xl bg-[#0B1F3A] text-white text-xs font-bold shrink-0">
            আনলক
          </button>
        </div>
      </div>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      // =========================================================================
      // 1. Constants & Application State
      // =========================================================================
      const STORAGE_KEYS = {
        PRODUCTS: 'mbp_live_products_v1',
        PIN: 'mbp_live_admin_pin_v1',
        ROOM_ID: 'mbp_live_room_id_v1',
        FIREBASE_URL: 'mbp_live_firebase_url_v1',
        THEME: 'mbp_live_theme_v1'
      };

      const DEFAULT_ADMIN_PIN = '1234';
      const DEFAULT_ROOM_ID = 'mobile-bd-plus-live-shop';
      // Public JSONBin / KV endpoint fallback for instant multi-device sync without manual backend setup
      const DEFAULT_KV_BASE = 'https://kvdb.io/A8x9K2mP4nQ7vR3tY6wZ1b/';

      const INITIAL_PRODUCTS = [
        {
          id: 'item_router',
          name: 'রাউটার',
          buyPrice: 1200,
          sellPrice: 1500,
          stock: 10,
          note: 'Dual Band Wi-Fi',
          updatedAt: Date.now()
        },
        {
          id: 'item_onu',
          name: 'ONU',
          buyPrice: 1100,
          sellPrice: 1400,
          stock: 6,
          note: 'XPON Gigabit',
          updatedAt: Date.now()
        },
        {
          id: 'item_display',
          name: 'ডিসপ্লে',
          buyPrice: 2600,
          sellPrice: 3200,
          stock: 3,
          note: 'AMOLED Service',
          updatedAt: Date.now()
        }
      ];

      let products = cloneProducts(INITIAL_PRODUCTS);
      let chatMessages = [];
      let isAdmin = false;
      let isOnline = typeof navigator !== 'undefined' ? Boolean(navigator.onLine) : true;
      let syncStatus = 'syncing'; // 'live' | 'syncing' | 'offline' | 'error'
      let lastRemoteVersion = 0;
      let lastCatalogSignature = '';
      let pollIntervalId = null;
      let resetConfirmArmed = false;

      // =========================================================================
      // 2. Safe Storage & Number Helpers
      // =========================================================================
      function cloneProducts(arr) {
        return arr.map((p) => ({ ...p }));
      }

      function safeGetItem(key) {
        try {
          return window.localStorage.getItem(key);
        } catch (err) {
          return null;
        }
      }

      function safeSetItem(key, value) {
        try {
          window.localStorage.setItem(key, String(value));
          return true;
        } catch (err) {
          return false;
        }
      }

      function bnToEnDigits(str) {
        const map = { '০': '0', '১': '1', '২': '2', '৩': '3', '৪': '4', '৫': '5', '৬': '6', '৭': '7', '৮': '8', '৯': '9' };
        return String(str || '').replace(/[০-৯]/g, (d) => map[d] || d);
      }

      function enToBnDigits(num) {
        const map = { '0': '০', '1': '১', '2': '২', '3': '৩', '4': '৪', '5': '৫', '6': '৬', '7': '৭', '8': '৮', '9': '৯' };
        return String(num ?? 0).replace(/[0-9]/g, (d) => map[d] || d);
      }

      function formatTk(amount) {
        const n = Math.round(Number(amount) || 0);
        return '৳' + enToBnDigits(n.toLocaleString('en-US'));
      }

      function formatPcs(qty) {
        const n = Math.max(0, Math.round(Number(qty) || 0));
        return enToBnDigits(n) + ' পিস';
      }

      function parseNum(val) {
        const clean = bnToEnDigits(String(val ?? '')).replace(/[^0-9.-]/g, '');
        const n = Number(clean);
        return Number.isFinite(n) ? n : 0;
      }

      function getNowTimeText() {
        try {
          return new Date().toLocaleTimeString('bn-BD', { hour: '2-digit', minute: '2-digit' });
        } catch (err) {
          return '';
        }
      }

      function showToast(msg) {
        const box = document.getElementById('toastBox');
        if (!box) return;
        box.textContent = msg;
        box.classList.remove('opacity-0', 'pointer-events-none');
        box.classList.add('opacity-100');
        clearTimeout(showToast._timer);
        showToast._timer = setTimeout(() => {
          box.classList.remove('opacity-100');
          box.classList.add('opacity-0', 'pointer-events-none');
        }, 2600);
      }

      function normalizeProducts(rawList) {
        if (!Array.isArray(rawList)) return [];
        return rawList
          .map((item, index) => ({
            id: String(item.id || 'prod_' + index + '_' + Date.now()),
            name: String(item.name || '').trim(),
            buyPrice: Math.max(0, Math.round(parseNum(item.buyPrice))),
            sellPrice: Math.max(0, Math.round(parseNum(item.sellPrice))),
            stock: Math.max(0, Math.round(parseNum(item.stock))),
            note: String(item.note || '').trim(),
            updatedAt: Number(item.updatedAt) || Date.now()
          }))
          .filter((p) => p.name.length > 0);
      }

      function getCatalogSig(list) {
        return JSON.stringify(list.map((p) => [p.id, p.name, p.buyPrice, p.sellPrice, p.stock, p.note || '']));
      }

      // =========================================================================
      // 3. Online Cloud Sync Engine (Default KV Broker + Optional Firebase RTDB)
      // =========================================================================
      function getSyncConfig() {
        const roomRaw = safeGetItem(STORAGE_KEYS.ROOM_ID) || DEFAULT_ROOM_ID;
        const fbRaw = safeGetItem(STORAGE_KEYS.FIREBASE_URL) || '';
        const roomId = roomRaw.trim().replace(/[^a-zA-Z0-9_-]/g, '-') || DEFAULT_ROOM_ID;
        const firebaseUrl = fbRaw.trim().replace(/\/+$/, '');
        return { roomId, firebaseUrl };
      }

      function getCloudEndpoint() {
        const cfg = getSyncConfig();
        if (cfg.firebaseUrl) {
          return {
            provider: 'Firebase RTDB',
            roomId: cfg.roomId,
            url: `${cfg.firebaseUrl}/mobile_bd_plus/${encodeURIComponent(cfg.roomId)}.json`
          };
        }
        return {
          provider: 'লাইভ ক্লাউড রুম',
          roomId: cfg.roomId,
          url: `${DEFAULT_KV_BASE}mbp_live_${encodeURIComponent(cfg.roomId)}`
        };
      }

      function updateNetworkBanner(online) {
        isOnline = Boolean(online);
        const banner = document.getElementById('networkOfflineBanner');
        if (banner) {
          banner.classList.toggle('hidden', isOnline);
        }
        if (!isOnline) {
          setSyncStatus('offline');
        } else if (syncStatus === 'offline') {
          setSyncStatus('syncing');
          pullFromCloud(false, false);
        }
      }

      function setSyncStatus(nextStatus) {
        syncStatus = nextStatus;
        const pill = document.getElementById('liveStatusPill');
        const detail = document.getElementById('syncDetailStatus');
        const roomDisp = document.getElementById('syncRoomDisplay');
        const cfg = getSyncConfig();

        if (roomDisp) {
          roomDisp.textContent = `রুম আইডি: ${cfg.roomId} • মাধ্যম: ${cfg.firebaseUrl ? 'Firebase RTDB' : 'ডিফল্ট লাইভ ক্লাউড'}`;
        }

        if (!pill) return;

        if (!isOnline || nextStatus === 'offline') {
          pill.textContent = '🔴 অফলাইন';
          pill.className = 'px-2 py-0.5 rounded-full text-[11px] font-semibold bg-rose-100 text-rose-800 dark:bg-rose-950/70 dark:text-rose-300 border border-rose-200 dark:border-rose-800/60';
          if (detail) detail.textContent = '🔴 ইন্টারনেট সংযোগ বিচ্ছিন্ন — নেটওয়ার্ক চালু করুন';
        } else if (nextStatus === 'syncing') {
          pill.textContent = '🔄 সিঙ্ক হচ্ছে...';
          pill.className = 'px-2 py-0.5 rounded-full text-[11px] font-semibold bg-amber-100 text-amber-800 dark:bg-amber-950/70 dark:text-amber-300 border border-amber-200 dark:border-amber-800/60';
          if (detail) detail.textContent = '🔄 অনলাইন ক্লাউডের সাথে সিঙ্ক হচ্ছে...';
        } else if (nextStatus === 'error') {
          pill.textContent = '⚠️ পুনরায় চেষ্টা';
          pill.className = 'px-2 py-0.5 rounded-full text-[11px] font-semibold bg-amber-100 text-amber-900 dark:bg-amber-950/70 dark:text-amber-200 border border-amber-300 dark:border-amber-800/60';
          if (detail) detail.textContent = '⚠️ সার্ভার সংযোগ যাচাই করা হচ্ছে...';
        } else {
          pill.textContent = '🟢 লাইভ অনলাইন';
          pill.className = 'px-2 py-0.5 rounded-full text-[11px] font-semibold bg-emerald-100 text-emerald-800 dark:bg-emerald-950/70 dark:text-emerald-300 border border-emerald-200 dark:border-emerald-800/60';
          if (detail) detail.textContent = '🟢 অনলাইন লাইভ সিঙ্ক সক্রিয় — সব ডিভাইসে আপডেট শেয়ার হচ্ছে';
        }
      }

      async function verifyLiveConnectivity() {
        if (typeof navigator !== 'undefined' && navigator.onLine === false) {
          updateNetworkBanner(false);
          return false;
        }
        try {
          const endpoint = getCloudEndpoint();
          const controller = typeof AbortController !== 'undefined' ? new AbortController() : null;
          const timer = controller ? setTimeout(() => controller.abort(), 5000) : null;
          const res = await fetch(endpoint.url, {
            cache: 'no-store',
            signal: controller ? controller.signal : undefined
          });
          if (timer) clearTimeout(timer);
          updateNetworkBanner(true);
          return res.ok || res.status === 404;
        } catch (err) {
          if (typeof navigator !== 'undefined' && navigator.onLine === false) {
            updateNetworkBanner(false);
          } else {
            setSyncStatus('error');
          }
          return false;
        }
      }

      async function pushToCloud(versionStamp) {
        const ts = versionStamp || Date.now();
        safeSetItem(STORAGE_KEYS.PRODUCTS, JSON.stringify(products));

        if (!isOnline || (typeof navigator !== 'undefined' && navigator.onLine === false)) {
          updateNetworkBanner(false);
          return false;
        }

        try {
          setSyncStatus('syncing');
          const endpoint = getCloudEndpoint();
          const payload = {
            version: ts,
            updatedAt: new Date(ts).toISOString(),
            products
          };

          const res = await fetch(endpoint.url, {
            method: 'PUT',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(payload),
            cache: 'no-store'
          });

          if (!res.ok) {
            throw new Error('HTTP ' + res.status);
          }

          lastRemoteVersion = ts;
          lastCatalogSignature = getCatalogSig(products);
          updateNetworkBanner(true);
          setSyncStatus('live');
          return true;
        } catch (err) {
          if (typeof navigator !== 'undefined' && navigator.onLine === false) {
            updateNetworkBanner(false);
          } else {
            setSyncStatus('error');
          }
          return false;
        }
      }

      async function pullFromCloud(forceRender, notifyStaff) {
        if (typeof navigator !== 'undefined' && navigator.onLine === false) {
          updateNetworkBanner(false);
          return false;
        }

        try {
          const endpoint = getCloudEndpoint();
          const res = await fetch(endpoint.url, { cache: 'no-store' });

          if (!res.ok) {
            if (res.status === 404) {
              updateNetworkBanner(true);
              setSyncStatus('live');
              if (products.length > 0 && lastRemoteVersion === 0) {
                await pushToCloud(Date.now());
              }
              return true;
            }
            throw new Error('HTTP ' + res.status);
          }

          updateNetworkBanner(true);
          const json = await res.json();

          if (!json) {
            setSyncStatus('live');
            if (products.length > 0 && lastRemoteVersion === 0) {
              await pushToCloud(Date.now());
            }
            return true;
          }

          const remoteVer = Number(json.version || 0);
          const remoteList = normalizeProducts(json.products);
          const remoteSig = getCatalogSig(remoteList);

          if (forceRender || remoteVer > lastRemoteVersion || remoteSig !== lastCatalogSignature) {
            const hadOldCatalog = lastCatalogSignature !== '';
            lastRemoteVersion = remoteVer || Date.now();
            products = remoteList;
            lastCatalogSignature = remoteSig;
            safeSetItem(STORAGE_KEYS.PRODUCTS, JSON.stringify(products));
            updateSummaryBar();
            renderChatMessages();

            if (notifyStaff && hadOldCatalog && !isAdmin) {
              showToast('🟢 লাইভ স্টক আপডেট হয়েছে!');
            }
          }

          setSyncStatus('live');
          return true;
        } catch (err) {
          if (typeof navigator !== 'undefined' && navigator.onLine === false) {
            updateNetworkBanner(false);
          } else {
            setSyncStatus('error');
          }
          return false;
        }
      }

      function startLivePolling() {
        if (pollIntervalId) {
          clearInterval(pollIntervalId);
        }
        pullFromCloud(true, false);
        pollIntervalId = setInterval(() => {
          if (document.visibilityState === 'visible' && navigator.onLine !== false) {
            pullFromCloud(false, true);
          }
        }, 2500);
      }

      window.forceLiveSyncNow = async function (showMessage) {
        setSyncStatus('syncing');
        await verifyLiveConnectivity();
        const ok = await pullFromCloud(true, false);
        if (showMessage) {
          showToast(ok ? '🟢 অনলাইন লাইভ সিঙ্ক সম্পন্ন হয়েছে!' : '🔴 অনলাইন সংযোগ পাওয়া যায়নি');
        }
      };

      // =========================================================================
      // 4. Role & PIN Management (Default Locked View-Only Mode)
      // =========================================================================
      function getStoredAdminPin() {
        const saved = safeGetItem(STORAGE_KEYS.PIN);
        return saved && saved.trim().length >= 4 ? saved.trim() : DEFAULT_ADMIN_PIN;
      }

      function applyRoleState() {
        const subtext = document.getElementById('roleSubtext');
        const btnIcon = document.getElementById('roleBtnIcon');
        const btnLabel = document.getElementById('roleBtnLabel');
        const quickAdd = document.getElementById('quickAddHeaderBtn');
        const input = document.getElementById('chatInput');
        const roleBadgeModal = document.getElementById('roleBadgeInModal');
        const unlockedControls = document.getElementById('adminUnlockedControls');
        const lockedNotice = document.getElementById('adminLockedNotice');

        if (isAdmin) {
          if (subtext) subtext.textContent = '🛡️ অ্যাডমিন মোড • পণ্য যোগ, এডিট ও স্টক লাইভ আপডেট চালু';
          if (btnIcon) btnIcon.textContent = '🔓';
          if (btnLabel) btnLabel.textContent = 'Lock';
          if (quickAdd) {
            quickAdd.classList.remove('hidden');
            quickAdd.classList.add('flex');
          }
          if (input) input.placeholder = 'প্রোডাক্ট খুঁজুন বা লিখুন: রাউটার কেনা ১২০০ বিক্রি ১৫০০ স্টক ১০';
          if (roleBadgeModal) roleBadgeModal.textContent = '🛡️ অ্যাডমিন মোড';
          if (unlockedControls) unlockedControls.classList.remove('hidden');
          if (lockedNotice) lockedNotice.classList.add('hidden');
        } else {
          if (subtext) subtext.textContent = '🔒 ভিউ মোড • শুধুমাত্র দাম ও স্টক দেখা যাবে';
          if (btnIcon) btnIcon.textContent = '🔒';
          if (btnLabel) btnLabel.textContent = 'Admin';
          if (quickAdd) {
            quickAdd.classList.add('hidden');
            quickAdd.classList.remove('flex');
          }
          if (input) input.placeholder = 'প্রোডাক্টের নাম লিখুন (যেমন: রাউটার, ONU, ডিসপ্লে)...';
          if (roleBadgeModal) roleBadgeModal.textContent = '🔒 ভিউ মোড';
          if (unlockedControls) unlockedControls.classList.add('hidden');
          if (lockedNotice) lockedNotice.classList.remove('hidden');
        }

        renderQuickChips();
        renderChatMessages();
      }

      window.handleRoleButtonClick = function () {
        if (isAdmin) {
          lockToViewMode();
        } else {
          openPinModal();
        }
      };

      window.lockToViewMode = function () {
        isAdmin = false;
        resetConfirmArmed = false;
        applyRoleState();
        showToast('🔒 ভিউ-অনলি মোডে লক করা হয়েছে');
      };

      window.openPinModal = function () {
        const modal = document.getElementById('pinModal');
        const input = document.getElementById('pinInput');
        const err = document.getElementById('pinErrorMsg');
        if (err) {
          err.textContent = '';
          err.classList.add('hidden');
        }
        if (input) input.value = '';
        if (modal) modal.classList.remove('hidden');
        setTimeout(() => input && input.focus(), 60);
      };

      window.closePinModal = function () {
        const modal = document.getElementById('pinModal');
        if (modal) modal.classList.add('hidden');
      };

      window.submitPinLogin = function (e) {
        e.preventDefault();
        const input = document.getElementById('pinInput');
        const err = document.getElementById('pinErrorMsg');
        const entered = bnToEnDigits((input ? input.value : '')).trim();
        const correct = getStoredAdminPin();

        if (entered === correct) {
          isAdmin = true;
          closePinModal();
          applyRoleState();
          showToast('🛡️ অ্যাডমিন মোড আনলক হয়েছে!');
        } else if (err) {
          err.textContent = '❌ ভুল পিন! সঠিক অ্যাডমিন পিন দিন।';
          err.classList.remove('hidden');
        }
      };

      window.changeAdminPin = function (e) {
        e.preventDefault();
        if (!isAdmin) return;
        const input = document.getElementById('newAdminPinInput');
        const nextPin = bnToEnDigits((input ? input.value : '')).trim();
        if (nextPin.length < 4) {
          showToast('⚠️ পিন কমপক্ষে ৪ সংখ্যার হতে হবে');
          return;
        }
        safeSetItem(STORAGE_KEYS.PIN, nextPin);
        if (input) input.value = '';
        showToast('✅ নতুন অ্যাডমিন পিন সেভ হয়েছে!');
      };

      // =========================================================================
      // 5. Summary Bar, Theme, Modals & Cloud Settings
      // =========================================================================
      function updateSummaryBar() {
        const itemsEl = document.getElementById('summaryItems');
        const stockEl = document.getElementById('summaryStock');
        const totalUnits = products.reduce((sum, p) => sum + (Number(p.stock) || 0), 0);
        if (itemsEl) itemsEl.textContent = enToBnDigits(products.length) + 'টি';
        if (stockEl) stockEl.textContent = enToBnDigits(totalUnits) + ' পিস';
      }

      window.toggleThemeMode = function () {
        const html = document.documentElement;
        const willBeDark = !html.classList.contains('dark');
        html.classList.toggle('dark', willBeDark);
        safeSetItem(STORAGE_KEYS.THEME, willBeDark ? 'dark' : 'light');
        updateThemeIcon();
      };

      function updateThemeIcon() {
        const icon = document.getElementById('themeIcon');
        if (!icon) return;
        icon.textContent = document.documentElement.classList.contains('dark') ? '☀️' : '🌙';
      }

      window.openProductModal = function (productId) {
        if (!isAdmin) {
          showToast('🔒 পণ্য যোগ বা এডিট করতে অ্যাডমিন পিন দিন');
          openPinModal();
          return;
        }

        const modal = document.getElementById('productModal');
        const title = document.getElementById('productModalTitle');
        const idField = document.getElementById('editProductId');
        const nameField = document.getElementById('prodNameInput');
        const buyField = document.getElementById('prodBuyInput');
        const sellField = document.getElementById('prodSellInput');
        const stockField = document.getElementById('prodStockInput');
        const noteField = document.getElementById('prodNoteInput');

        if (productId) {
          const found = products.find((p) => p.id === productId);
          if (!found) return;
          if (title) title.textContent = '✏️ পণ্য এডিট করুন';
          if (idField) idField.value = found.id;
          if (nameField) nameField.value = found.name;
          if (buyField) buyField.value = String(found.buyPrice);
          if (sellField) sellField.value = String(found.sellPrice);
          if (stockField) stockField.value = String(found.stock);
          if (noteField) noteField.value = found.note || '';
        } else {
          if (title) title.textContent = '➕ নতুন পণ্য যোগ করুন';
          if (idField) idField.value = '';
          if (nameField) nameField.value = '';
          if (buyField) buyField.value = '';
          if (sellField) sellField.value = '';
          if (stockField) stockField.value = '';
          if (noteField) noteField.value = '';
        }

        if (modal) modal.classList.remove('hidden');
        setTimeout(() => nameField && nameField.focus(), 60);
      };

      window.closeProductModal = function () {
        const modal = document.getElementById('productModal');
        if (modal) modal.classList.add('hidden');
      };

      window.submitProductForm = async function (e) {
        e.preventDefault();
        if (!isAdmin) {
          showToast('🔒 শুধুমাত্র অ্যাডমিন পণ্য সংরক্ষণ করতে পারবেন');
          return;
        }

        const idVal = document.getElementById('editProductId').value.trim();
        const nameVal = document.getElementById('prodNameInput').value.trim();
        const buyVal = Math.max(0, Math.round(parseNum(document.getElementById('prodBuyInput').value)));
        const sellVal = Math.max(0, Math.round(parseNum(document.getElementById('prodSellInput').value)));
        const stockVal = Math.max(0, Math.round(parseNum(document.getElementById('prodStockInput').value)));
        const noteVal = document.getElementById('prodNoteInput').value.trim();

        if (!nameVal) {
          showToast('⚠️ পণ্যের নাম লিখুন');
          return;
        }

        const nowTs = Date.now();
        let targetItem;

        if (idVal) {
          const idx = products.findIndex((p) => p.id === idVal);
          if (idx > -1) {
            products[idx] = {
              ...products[idx],
              name: nameVal,
              buyPrice: buyVal,
              sellPrice: sellVal,
              stock: stockVal,
              note: noteVal,
              updatedAt: nowTs
            };
            targetItem = products[idx];
          }
        } else {
          const existingIdx = products.findIndex((p) => p.name.toLowerCase() === nameVal.toLowerCase());
          if (existingIdx > -1) {
            products[existingIdx] = {
              ...products[existingIdx],
              name: nameVal,
              buyPrice: buyVal,
              sellPrice: sellVal,
              stock: stockVal,
              note: noteVal || products[existingIdx].note,
              updatedAt: nowTs
            };
            targetItem = products[existingIdx];
          } else {
            targetItem = {
              id: 'prod_' + nowTs + '_' + Math.random().toString(36).slice(2, 6),
              name: nameVal,
              buyPrice: buyVal,
              sellPrice: sellVal,
              stock: stockVal,
              note: noteVal,
              updatedAt: nowTs
            };
            products.unshift(targetItem);
          }
        }

        closeProductModal();
        updateSummaryBar();
        const synced = await pushToCloud(nowTs);
        pushBotMessage({
          type: 'product_card',
          productId: targetItem.id,
          caption: synced
            ? '🟢 পণ্য সেভ ও লাইভ ক্লাউডে আপডেট হয়েছে:'
            : '⚠️ পণ্য সেভ হয়েছে (ইন্টারনেট সংযোগ যাচাই করুন):'
        });
        showToast(synced ? '🟢 লাইভ স্টক আপডেট হয়েছে!' : '⚠️ নেটওয়ার্ক সংযোগ যাচাই করুন');
      };

      window.adjustStockQuick = async function (productId, delta) {
        if (!isAdmin) {
          showToast('🔒 স্টক পরিবর্তন করতে অ্যাডমিন পিন দিন');
          openPinModal();
          return;
        }
        const idx = products.findIndex((p) => p.id === productId);
        if (idx === -1) return;

        const nextStock = Math.max(0, (Number(products[idx].stock) || 0) + Number(delta));
        const nowTs = Date.now();
        products[idx] = {
          ...products[idx],
          stock: nextStock,
          updatedAt: nowTs
        };

        updateSummaryBar();
        renderChatMessages();
        const synced = await pushToCloud(nowTs);
        showToast(
          synced
            ? `🟢 ${products[idx].name} স্টক এখন ${formatPcs(nextStock)} (লাইভ আপডেট)`
            : '⚠️ অনলাইন সিঙ্ক পুনরায় চেষ্টা করা হচ্ছে...'
        );
      };

      window.deleteProductItem = async function (productId) {
        if (!isAdmin) {
          showToast('🔒 পণ্য মুছতে অ্যাডমিন পিন দিন');
          openPinModal();
          return;
        }
        const idx = products.findIndex((p) => p.id === productId);
        if (idx === -1) return;

        const removedName = products[idx].name;
        products.splice(idx, 1);
        const nowTs = Date.now();

        updateSummaryBar();
        renderChatMessages();
        const synced = await pushToCloud(nowTs);
        pushBotMessage({
          type: 'text',
          text: synced
            ? `🗑️ "${removedName}" তালিকা থেকে মুছে ফেলা হয়েছে এবং সব ডিভাইসে লাইভ আপডেট পাঠানো হয়েছে।`
            : `🗑️ "${removedName}" তালিকা থেকে মুছে ফেলা হয়েছে (ইন্টারনেট সংযোগ যাচাই করুন)।`
        });
      };

      window.resetCatalogToDefault = async function () {
        if (!isAdmin) return;
        const btn = document.getElementById('resetDemoBtn');
        if (!resetConfirmArmed) {
          resetConfirmArmed = true;
          if (btn) btn.textContent = '⚠️ আবার চাপলে রিসেট হবে';
          showToast('⚠️ নিশ্চিত করতে রিসেট বাটনে আবার চাপুন');
          return;
        }
        resetConfirmArmed = false;
        if (btn) btn.textContent = '♻️ ডেমো ডাটা রিসেট';
        products = cloneProducts(INITIAL_PRODUCTS);
        updateSummaryBar();
        renderChatMessages();
        await pushToCloud(Date.now());
        showToast('♻️ ডেমো পণ্য তালিকা লাইভ সিঙ্ক হয়েছে');
      };

      window.openSettingsModal = function () {
        const modal = document.getElementById('settingsModal');
        const cfg = getSyncConfig();
        const roomInput = document.getElementById('settingsRoomInput');
        const fbInput = document.getElementById('settingsFirebaseUrlInput');
        if (roomInput) roomInput.value = cfg.roomId;
        if (fbInput) fbInput.value = cfg.firebaseUrl;
        setSyncStatus(syncStatus);
        applyRoleState();
        if (modal) modal.classList.remove('hidden');
      };

      window.closeSettingsModal = function () {
        const modal = document.getElementById('settingsModal');
        if (modal) modal.classList.add('hidden');
      };

      window.saveCloudSettings = async function (e) {
        e.preventDefault();
        const roomInput = document.getElementById('settingsRoomInput');
        const fbInput = document.getElementById('settingsFirebaseUrlInput');
        const cleanRoom = (roomInput ? roomInput.value : '').trim().replace(/[^a-zA-Z0-9_-]/g, '-') || DEFAULT_ROOM_ID;
        const cleanFb = (fbInput ? fbInput.value : '').trim().replace(/\/+$/, '');

        if (cleanFb && !/^https:\/\/[a-zA-Z0-9.-]+(\/.*)?$/i.test(cleanFb)) {
          showToast('⚠️ সঠিক https:// Firebase URL দিন');
          return;
        }

        safeSetItem(STORAGE_KEYS.ROOM_ID, cleanRoom);
        safeSetItem(STORAGE_KEYS.FIREBASE_URL, cleanFb);
        lastRemoteVersion = 0;
        lastCatalogSignature = '';
        setSyncStatus('syncing');

        await pullFromCloud(true, false);
        if (isAdmin) {
          await pushToCloud(Date.now());
        }
        showToast('🌐 লাইভ ক্লাউড রুম আপডেট হয়েছে!');
      };

      window.restoreDefaultCloudRoom = async function () {
        safeSetItem(STORAGE_KEYS.ROOM_ID, DEFAULT_ROOM_ID);
        safeSetItem(STORAGE_KEYS.FIREBASE_URL, '');
        const roomInput = document.getElementById('settingsRoomInput');
        const fbInput = document.getElementById('settingsFirebaseUrlInput');
        if (roomInput) roomInput.value = DEFAULT_ROOM_ID;
        if (fbInput) fbInput.value = '';
        lastRemoteVersion = 0;
        lastCatalogSignature = '';
        setSyncStatus('syncing');
        await pullFromCloud(true, false);
        showToast('🌐 ডিফল্ট লাইভ রুম চালু হয়েছে');
      };

      window.copyStaffShareLink = function () {
        const cfg = getSyncConfig();
        const baseUrl = window.location.href.split('#')[0].split('?')[0];
        const params = new URLSearchParams();
        params.set('mode', 'user');
        params.set('room', cfg.roomId);
        if (cfg.firebaseUrl) {
          params.set('fb', cfg.firebaseUrl);
        }
        const shareUrl = `${baseUrl}#${params.toString()}`;

        const done = () => showToast('📋 স্টাফ ভিউ-অনলি লাইভ লিংক কপি হয়েছে!');
        if (navigator.clipboard && typeof navigator.clipboard.writeText === 'function') {
          navigator.clipboard.writeText(shareUrl).then(done).catch(() => copyFallback(shareUrl, done));
        } else {
          copyFallback(shareUrl, done);
        }
      };

      function copyFallback(text, onSuccess) {
        try {
          const ta = document.createElement('textarea');
          ta.value = text;
          ta.setAttribute('readonly', '');
          ta.style.position = 'fixed';
          ta.style.left = '-9999px';
          document.body.appendChild(ta);
          ta.select();
          document.execCommand('copy');
          document.body.removeChild(ta);
          onSuccess();
        } catch (err) {
          showToast('⚠️ লিংক কপি করা যায়নি');
        }
      }

      // =========================================================================
      // 6. Natural Bengali & Banglish Command Engine
      // =========================================================================
      function pushUserMessage(text) {
        chatMessages.push({
          id: 'u_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
          sender: 'user',
          type: 'text',
          text: String(text || '').trim(),
          time: getNowTimeText()
        });
      }

      function pushBotMessage(payload) {
        chatMessages.push({
          id: 'b_' + Date.now() + '_' + Math.random().toString(36).slice(2, 6),
          sender: 'bot',
          time: getNowTimeText(),
          ...payload
        });
        renderChatMessages();
      }

      function findMatchingProducts(queryText) {
        const q = bnToEnDigits(String(queryText || '')).toLowerCase().trim();
        if (!q) return [];
        const cleaned = q
          .replace(/(দাম কত|কত টাকা|স্টক কত|কয় পিস|মাল আছে|আছে কি|price|stock|dam|koto)/gi, ' ')
          .trim() || q;

        const exact = products.filter((p) => p.name.toLowerCase() === cleaned);
        if (exact.length > 0) return exact;

        return products.filter(
          (p) =>
            p.name.toLowerCase().includes(cleaned) ||
            (p.note && p.note.toLowerCase().includes(cleaned))
        );
      }

      async function processUserCommand(rawText) {
        const text = String(rawText || '').trim();
        if (!text) return;

        pushUserMessage(text);
        renderChatMessages();

        const normalized = bnToEnDigits(text).toLowerCase();

        // Admin inline add/update command: "<name> কেনা <buy> বিক্রি <sell> স্টক <qty>"
        const addMatch = bnToEnDigits(text).match(
          /^(.+?)\s+(?:কেনা|buy)\s*[:=]?\s*(\d+)\s+(?:বিক্রি|sell)\s*[:=]?\s*(\d+)\s+(?:স্টক|stock|পিস)\s*[:=]?\s*(\d+)(?:\s+(.+))?$/i
        );
        if (addMatch) {
          if (!isAdmin) {
            pushBotMessage({
              type: 'text',
              text: '🔒 নতুন পণ্য যোগ বা আপডেট করতে উপরের **Admin** বাটনে চাপ দিয়ে পিন (`1234`) দিয়ে আনলক করুন।'
            });
            return;
          }
          const pName = addMatch[1].trim();
          const buyP = parseNum(addMatch[2]);
          const sellP = parseNum(addMatch[3]);
          const stk = Math.max(0, Math.round(parseNum(addMatch[4])));
          const noteTxt = (addMatch[5] || '').trim();
          const nowTs = Date.now();

          const existingIdx = products.findIndex((p) => p.name.toLowerCase() === pName.toLowerCase());
          let itemObj;
          if (existingIdx > -1) {
            products[existingIdx] = {
              ...products[existingIdx],
              name: pName,
              buyPrice: buyP,
              sellPrice: sellP,
              stock: stk,
              note: noteTxt || products[existingIdx].note,
              updatedAt: nowTs
            };
            itemObj = products[existingIdx];
          } else {
            itemObj = {
              id: 'prod_' + nowTs + '_' + Math.random().toString(36).slice(2, 6),
              name: pName,
              buyPrice: buyP,
              sellPrice: sellP,
              stock: stk,
              note: noteTxt,
              updatedAt: nowTs
            };
            products.unshift(itemObj);
          }

          updateSummaryBar();
          const ok = await pushToCloud(nowTs);
          pushBotMessage({
            type: 'product_card',
            productId: itemObj.id,
            caption: ok
              ? '🟢 পণ্য আপডেট ও সব ফোনে লাইভ সিঙ্ক হয়েছে:'
              : '⚠️ পণ্য সেভ হয়েছে (ইন্টারনেট সংযোগ যাচাই করুন):'
          });
          return;
        }

        // All products list
        if (
          normalized.includes('সব প্রোডাক্ট') ||
          normalized.includes('সব তালিকা') ||
          normalized.includes('সব মাল') ||
          normalized.includes('all product')
        ) {
          pushBotMessage({
            type: 'product_list',
            title: `📦 সব প্রোডাক্ট (${enToBnDigits(products.length)}টি)`,
            items: products.map((p) => p.id)
          });
          return;
        }

        // Low stock list
        if (
          normalized.includes('কম স্টক') ||
          normalized.includes('শেষের দিকে') ||
          normalized.includes('low stock')
        ) {
          const lowItems = products.filter((p) => Number(p.stock) <= 3);
          pushBotMessage({
            type: 'product_list',
            title: `⚠️ কম স্টকের পণ্য (${enToBnDigits(lowItems.length)}টি)`,
            items: lowItems.map((p) => p.id),
            emptyText: '✅ বর্তমানে কোনো প্রোডাক্টের স্টক ৩ পিসের নিচে নেই।'
          });
          return;
        }

        // Total valuation summary
        if (
          normalized.includes('মোট হিসাব') ||
          normalized.includes('মোট স্টক') ||
          normalized.includes('valuation') ||
          normalized.includes('total')
        ) {
          const totalItems = products.length;
          const totalPcs = products.reduce((s, p) => s + (Number(p.stock) || 0), 0);
          const totalBuyVal = products.reduce((s, p) => s + (Number(p.buyPrice) || 0) * (Number(p.stock) || 0), 0);
          const totalSellVal = products.reduce((s, p) => s + (Number(p.sellPrice) || 0) * (Number(p.stock) || 0), 0);
          const estProfit = totalSellVal - totalBuyVal;

          pushBotMessage({
            type: 'summary_card',
            stats: { totalItems, totalPcs, totalBuyVal, totalSellVal, estProfit }
          });
          return;
        }

        // Help / Guide
        if (
          normalized.includes('কিভাবে') ||
          normalized.includes('সাহায্য') ||
          normalized.includes('help')
        ) {
          pushBotMessage({
            type: 'help_card'
          });
          return;
        }

        // Product search
        const matches = findMatchingProducts(text);
        if (matches.length === 1) {
          pushBotMessage({
            type: 'product_card',
            productId: matches[0].id,
            caption: '📋 প্রোডাক্টের বিস্তারিত তথ্য:'
          });
          return;
        }

        if (matches.length > 1) {
          pushBotMessage({
            type: 'product_list',
            title: `🔎 মিলে যাওয়া প্রোডাক্ট (${enToBnDigits(matches.length)}টি)`,
            items: matches.map((p) => p.id)
          });
          return;
        }

        pushBotMessage({
          type: 'text',
          text: `😕 "${text}" নামে কোনো প্রোডাক্ট খুঁজে পাওয়া যায়নি। "সব প্রোডাক্ট দেখাও" লিখে তালিকা দেখতে পারেন।`
        });
      }

      window.handleChatSubmit = function (e) {
        e.preventDefault();
        const input = document.getElementById('chatInput');
        if (!input) return;
        const val = input.value.trim();
        if (!val) return;
        input.value = '';
        processUserCommand(val);
      };

      window.runQuickCommand = function (cmdText) {
        processUserCommand(cmdText);
      };

      // =========================================================================
      // 7. Chat & Card Rendering
      // =========================================================================
      function renderQuickChips() {
        const bar = document.getElementById('quickChipsBar');
        if (!bar) return;

        const chips = isAdmin
          ? [
              { label: '+ নতুন পণ্য', cmd: '__MODAL_ADD__' },
              { label: '📦 সব প্রোডাক্ট', cmd: 'সব প্রোডাক্ট দেখাও' },
              { label: '💰 মোট হিসাব', cmd: 'মোট হিসাব দেখাও' },
              { label: '⚠️ কম স্টক', cmd: 'কম স্টক দেখাও' },
              { label: '❓ কীভাবে লিখব', cmd: 'কিভাবে লিখব' }
            ]
          : [
              { label: '📦 সব প্রোডাক্ট', cmd: 'সব প্রোডাক্ট দেখাও' },
              { label: '💰 মোট হিসাব', cmd: 'মোট হিসাব দেখাও' },
              { label: '⚠️ কম স্টক', cmd: 'কম স্টক দেখাও' },
              { label: '❓ কীভাবে লিখব', cmd: 'কিভাবে লিখব' }
            ];

        bar.innerHTML = '';
        chips.forEach((chip) => {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.textContent = chip.label;
          btn.className =
            'px-3 py-1.5 rounded-full text-xs font-bold whitespace-nowrap transition shrink-0 ' +
            (chip.cmd === '__MODAL_ADD__'
              ? 'bg-teal-600 hover:bg-teal-700 text-white shadow-xs'
              : 'bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 border border-slate-200/80 dark:border-slate-700');
          btn.onclick = () => {
            if (chip.cmd === '__MODAL_ADD__') {
              openProductModal();
            } else {
              processUserCommand(chip.cmd);
            }
          };
          bar.appendChild(btn);
        });
      }

      function buildSingleProductCardEl(product, compact) {
        const card = document.createElement('div');
        card.className =
          'rounded-2xl bg-slate-50 dark:bg-slate-800/90 border border-slate-200/90 dark:border-slate-700 p-3 space-y-2.5';

        const topRow = document.createElement('div');
        topRow.className = 'flex items-start justify-between gap-2';

        const leftInfo = document.createElement('div');
        leftInfo.className = 'min-w-0';

        const nameEl = document.createElement('div');
        nameEl.className = 'font-bold text-sm sm:text-base text-[#0B1F3A] dark:text-white truncate';
        nameEl.textContent = product.name;
        leftInfo.appendChild(nameEl);

        if (product.note) {
          const noteEl = document.createElement('div');
          noteEl.className = 'text-[11px] text-slate-500 dark:text-slate-400 truncate';
          noteEl.textContent = product.note;
          leftInfo.appendChild(noteEl);
        }

        const stockQty = Number(product.stock) || 0;
        const badge = document.createElement('span');
        badge.textContent = formatPcs(stockQty);
        badge.className =
          'px-2.5 py-1 rounded-xl text-xs font-bold shrink-0 ' +
          (stockQty <= 3
            ? 'bg-rose-100 text-rose-700 dark:bg-rose-950/70 dark:text-rose-300'
            : 'bg-emerald-100 text-emerald-800 dark:bg-emerald-950/70 dark:text-emerald-300');

        topRow.appendChild(leftInfo);
        topRow.appendChild(badge);
        card.appendChild(topRow);

        const priceGrid = document.createElement('div');
        priceGrid.className = 'grid grid-cols-2 gap-2 text-xs';

        const buyBox = document.createElement('div');
        buyBox.className = 'rounded-xl bg-white dark:bg-slate-900/80 px-2.5 py-1.5 border border-slate-200/70 dark:border-slate-700/70';
        buyBox.innerHTML = `<span class="text-slate-500 dark:text-slate-400 block text-[11px]">কেনা দাম</span><strong class="text-slate-800 dark:text-slate-100 text-sm">${formatTk(product.buyPrice)}</strong>`;

        const sellBox = document.createElement('div');
        sellBox.className = 'rounded-xl bg-white dark:bg-slate-900/80 px-2.5 py-1.5 border border-slate-200/70 dark:border-slate-700/70';
        sellBox.innerHTML = `<span class="text-slate-500 dark:text-slate-400 block text-[11px]">বিক্রি দাম</span><strong class="text-teal-700 dark:text-teal-400 text-sm">${formatTk(product.sellPrice)}</strong>`;

        priceGrid.appendChild(buyBox);
        priceGrid.appendChild(sellBox);
        card.appendChild(priceGrid);

        if (isAdmin && !compact) {
          const actionsRow = document.createElement('div');
          actionsRow.className = 'flex items-center justify-between gap-1.5 pt-1 border-t border-slate-200/70 dark:border-slate-700/70 flex-wrap';

          const stockBtns = document.createElement('div');
          stockBtns.className = 'flex items-center gap-1.5';

          const minusBtn = document.createElement('button');
          minusBtn.type = 'button';
          minusBtn.textContent = '-১ বিক্রি';
          minusBtn.className = 'px-2.5 py-1 rounded-lg bg-amber-100 hover:bg-amber-200 dark:bg-amber-950/60 text-amber-900 dark:text-amber-200 text-xs font-bold';
          minusBtn.onclick = () => adjustStockQuick(product.id, -1);

          const plusBtn = document.createElement('button');
          plusBtn.type = 'button';
          plusBtn.textContent = '+১ যোগ';
          plusBtn.className = 'px-2.5 py-1 rounded-lg bg-emerald-100 hover:bg-emerald-200 dark:bg-emerald-950/60 text-emerald-900 dark:text-emerald-200 text-xs font-bold';
          plusBtn.onclick = () => adjustStockQuick(product.id, 1);

          stockBtns.appendChild(minusBtn);
          stockBtns.appendChild(plusBtn);

          const crudBtns = document.createElement('div');
          crudBtns.className = 'flex items-center gap-1.5';

          const editBtn = document.createElement('button');
          editBtn.type = 'button';
          editBtn.textContent = '✏️ এডিট';
          editBtn.className = 'px-2.5 py-1 rounded-lg bg-sky-100 hover:bg-sky-200 dark:bg-sky-950/60 text-sky-900 dark:text-sky-200 text-xs font-bold';
          editBtn.onclick = () => openProductModal(product.id);

          const delBtn = document.createElement('button');
          delBtn.type = 'button';
          delBtn.textContent = '🗑️ মুছুন';
          delBtn.className = 'px-2.5 py-1 rounded-lg bg-rose-100 hover:bg-rose-200 dark:bg-rose-950/60 text-rose-800 dark:text-rose-200 text-xs font-bold';
          delBtn.onclick = () => deleteProductItem(product.id);

          crudBtns.appendChild(editBtn);
          crudBtns.appendChild(delBtn);

          actionsRow.appendChild(stockBtns);
          actionsRow.appendChild(crudBtns);
          card.appendChild(actionsRow);
        }

        return card;
      }

      function renderChatMessages() {
        const container = document.getElementById('chatContainer');
        if (!container) return;

        container.innerHTML = '';

        chatMessages.forEach((msg) => {
          const wrapper = document.createElement('div');
          wrapper.className = 'flex flex-col msg-anim ' + (msg.sender === 'user' ? 'items-end' : 'items-start');

          if (msg.sender === 'user') {
            const bubble = document.createElement('div');
            bubble.className =
              'max-w-[82%] rounded-2xl rounded-tr-sm bg-teal-600 text-white px-3.5 py-2.5 text-sm shadow-sm break-words';
            bubble.textContent = msg.text;
            wrapper.appendChild(bubble);
          } else {
            const bubble = document.createElement('div');
            bubble.className =
              'w-full max-w-[94%] sm:max-w-[86%] rounded-2xl rounded-tl-sm bg-white dark:bg-slate-900 text-slate-800 dark:text-slate-100 px-3.5 py-3 shadow-sm border border-slate-200/80 dark:border-slate-800 space-y-2.5';

            if (msg.type === 'welcome') {
              bubble.innerHTML = `
                <div class="flex items-center gap-2 font-bold text-sm sm:text-base text-[#0B1F3A] dark:text-white">
                  <span>🤖 MOBILE BD PLUS লাইভ স্টক বট</span>
                </div>
                <p class="text-xs sm:text-sm text-slate-600 dark:text-slate-300 leading-relaxed">
                  যেকোনো প্রোডাক্টের নাম লিখুন—সাথে সাথে <strong>কেনা দাম</strong>, <strong>বিক্রি দাম</strong> ও <strong>স্টক</strong> দেখতে পাবেন। অনলাইন লাইভ সিঙ্ক চালু থাকায় অ্যাডমিন আপডেট করলে সব ডিভাইসে স্বয়ংক্রিয়ভাবে আপডেট হয়।
                </p>
                <div class="flex flex-wrap gap-1.5 pt-1">
                  <button type="button" onclick="runQuickCommand('রাউটার')" class="px-2.5 py-1 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 text-xs font-semibold text-slate-700 dark:text-slate-200">
                    "রাউটার"
                  </button>
                  <button type="button" onclick="runQuickCommand('ONU দাম কত')" class="px-2.5 py-1 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 text-xs font-semibold text-slate-700 dark:text-slate-200">
                    "ONU দাম কত"
                  </button>
                  <button type="button" onclick="runQuickCommand('সব প্রোডাক্ট দেখাও')" class="px-2.5 py-1 rounded-xl bg-slate-100 hover:bg-slate-200 dark:bg-slate-800 text-xs font-semibold text-slate-700 dark:text-slate-200">
                    "সব প্রোডাক্ট দেখাও"
                  </button>
                </div>
              `;
            } else if (msg.type === 'text') {
              const p = document.createElement('p');
              p.className = 'text-xs sm:text-sm leading-relaxed whitespace-pre-line';
              p.textContent = msg.text;
              bubble.appendChild(p);
            } else if (msg.type === 'product_card') {
              if (msg.caption) {
                const cap = document.createElement('div');
                cap.className = 'text-xs font-bold text-slate-600 dark:text-slate-300';
                cap.textContent = msg.caption;
                bubble.appendChild(cap);
              }
              const prod = products.find((p) => p.id === msg.productId);
              if (prod) {
                bubble.appendChild(buildSingleProductCardEl(prod, false));
              } else {
                const missing = document.createElement('p');
                missing.className = 'text-xs text-slate-500';
                missing.textContent = 'এই প্রোডাক্টটি আপডেট বা মুছে ফেলা হয়েছে।';
                bubble.appendChild(missing);
              }
            } else if (msg.type === 'product_list') {
              const header = document.createElement('div');
              header.className = 'font-bold text-xs sm:text-sm text-[#0B1F3A] dark:text-white';
              header.textContent = msg.title || 'প্রোডাক্ট তালিকা';
              bubble.appendChild(header);

              const listIds = Array.isArray(msg.items) ? msg.items : [];
              const matched = listIds.map((id) => products.find((p) => p.id === id)).filter(Boolean);

              if (matched.length === 0) {
                const empty = document.createElement('p');
                empty.className = 'text-xs text-slate-500 dark:text-slate-400';
                empty.textContent = msg.emptyText || 'কোনো প্রোডাক্ট পাওয়া যায়নি।';
                bubble.appendChild(empty);
              } else {
                const stack = document.createElement('div');
                stack.className = 'space-y-2';
                matched.forEach((prod) => {
                  stack.appendChild(buildSingleProductCardEl(prod, false));
                });
                bubble.appendChild(stack);
              }
            } else if (msg.type === 'summary_card') {
              const s = msg.stats || {};
              bubble.innerHTML = `
                <div class="font-bold text-xs sm:text-sm text-[#0B1F3A] dark:text-white">💰 মোট স্টক ও হিসাবের সারসংক্ষেপ</div>
                <div class="grid grid-cols-2 gap-2 text-xs">
                  <div class="p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200/70 dark:border-slate-700">
                    <span class="text-slate-500 block text-[11px]">মোট প্রোডাক্ট</span>
                    <strong class="text-sm">${enToBnDigits(s.totalItems || 0)}টি (${formatPcs(s.totalPcs || 0)})</strong>
                  </div>
                  <div class="p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200/70 dark:border-slate-700">
                    <span class="text-slate-500 block text-[11px]">সম্ভাব্য লাভ</span>
                    <strong class="text-sm text-emerald-700 dark:text-emerald-400">${formatTk(s.estProfit || 0)}</strong>
                  </div>
                  <div class="p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200/70 dark:border-slate-700">
                    <span class="text-slate-500 block text-[11px]">মোট কেনা মূল্য</span>
                    <strong class="text-sm">${formatTk(s.totalBuyVal || 0)}</strong>
                  </div>
                  <div class="p-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200/70 dark:border-slate-700">
                    <span class="text-slate-500 block text-[11px]">মোট বিক্রি মূল্য</span>
                    <strong class="text-sm text-teal-700 dark:text-teal-400">${formatTk(s.totalSellVal || 0)}</strong>
                  </div>
                </div>
              `;
            } else if (msg.type === 'help_card') {
              bubble.innerHTML = `
                <div class="font-bold text-xs sm:text-sm text-[#0B1F3A] dark:text-white">❓ বট ব্যবহারের নিয়ম</div>
                <ul class="text-xs text-slate-600 dark:text-slate-300 space-y-1.5 list-disc pl-4 leading-relaxed">
                  <li><strong>দাম ও স্টক জানতে:</strong> শুধু নাম লিখুন, যেমন— <code class="px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800">রাউটার</code> বা <code class="px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800">ONU দাম কত</code></li>
                  <li><strong>তালিকা দেখতে:</strong> <code class="px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800">সব প্রোডাক্ট দেখাও</code>, <code class="px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800">কম স্টক</code> বা <code class="px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800">মোট হিসাব</code></li>
                  <li><strong>অ্যাডমিন আপডেট (পিন 1234):</strong> <code class="px-1.5 py-0.5 rounded bg-slate-100 dark:bg-slate-800">রাউটার কেনা ১২০০ বিক্রি ১৫০০ স্টক ১০</code></li>
                </ul>
              `;
            }

            wrapper.appendChild(bubble);
          }

          if (msg.time) {
            const timeEl = document.createElement('span');
            timeEl.className = 'text-[10px] text-slate-400 mt-1 px-1';
            timeEl.textContent = msg.time;
            wrapper.appendChild(timeEl);
          }

          container.appendChild(wrapper);
        });

        container.scrollTop = container.scrollHeight;
      }

      // =========================================================================
      // 8. Initialization & Lifecycle
      // =========================================================================
      function resetWelcomeChat() {
        chatMessages = [
          {
            id: 'welcome_' + Date.now(),
            sender: 'bot',
            type: 'welcome',
            time: getNowTimeText()
          }
        ];
        renderChatMessages();
      }

      function initApp() {
        const savedTheme = safeGetItem(STORAGE_KEYS.THEME);
        if (savedTheme === 'dark') {
          document.documentElement.classList.add('dark');
        } else if (savedTheme === 'light') {
          document.documentElement.classList.remove('dark');
        }
        updateThemeIcon();

        // Parse optional room/firebase hash parameters (#mode=user&room=...&fb=...)
        try {
          const rawHash = String(window.location.hash || '').replace(/^#/, '');
          if (rawHash) {
            const hashParams = new URLSearchParams(rawHash);
            const roomParam = hashParams.get('room');
            const fbParam = hashParams.get('fb');
            if (roomParam) {
              safeSetItem(STORAGE_KEYS.ROOM_ID, roomParam.trim().replace(/[^a-zA-Z0-9_-]/g, '-') || DEFAULT_ROOM_ID);
            }
            if (fbParam !== null) {
              safeSetItem(STORAGE_KEYS.FIREBASE_URL, fbParam.trim().replace(/\/+$/, ''));
            }
          }
        } catch (err) {}

        const cachedProducts = safeGetItem(STORAGE_KEYS.PRODUCTS);
        if (cachedProducts) {
          try {
            const parsed = JSON.parse(cachedProducts);
            const normalized = normalizeProducts(parsed);
            if (normalized.length > 0) {
              products = normalized;
            }
          } catch (err) {}
        }

        // Always start in locked View-Only mode on load/refresh
        isAdmin = false;
        updateNetworkBanner(typeof navigator !== 'undefined' ? Boolean(navigator.onLine) : true);
        updateSummaryBar();
        applyRoleState();
        resetWelcomeChat();
        startLivePolling();
      }

      window.addEventListener('online', () => {
        updateNetworkBanner(true);
        pullFromCloud(false, true);
        showToast('🟢 ইন্টারনেট সংযোগ সক্রিয় হয়েছে!');
      });

      window.addEventListener('offline', () => {
        updateNetworkBanner(false);
        showToast('🔴 ইন্টারনেট সংযোগ বিচ্ছিন্ন হয়েছে');
      });

      document.addEventListener('visibilitychange', () => {
        if (document.visibilityState === 'hidden') {
          resetWelcomeChat();
        } else if (document.visibilityState === 'visible') {
          updateNetworkBanner(typeof navigator !== 'undefined' ? Boolean(navigator.onLine) : true);
          pullFromCloud(false, true);
        }
      });

      window.addEventListener('pagehide', () => {
        resetWelcomeChat();
      });

      if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', initApp);
      } else {
        initApp();
      }
    })();
  </script>
</body>
</html>
```