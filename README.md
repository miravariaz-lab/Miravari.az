<!DOCTYPE html>
<html lang="az">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>MIRAVARI — Jewellery & Pearls | Haute Joaillerie & Fərdi Konstruktor</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <!-- Curated Luxury Fonts with Full Azerbaijani (ə, ı, ö, ü, ğ, ç, ş) Support -->
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400&family=Inter:wght@300;400;500;600;700&family=Lora:ital,wght@0,400;0,600;0,700;1,400&family=Montserrat:wght@300;400;500;600;700&family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg-primary: #faf7f2;
      --bg-secondary: #f2ece1;
      --bg-card: #ffffff;
      --accent-navy: #0f192b;
      --accent-gold: #c8a45d;
      --accent-gold-light: #e5c886;
      --accent-gold-dark: #8f6e2d;
      --text-primary: #141c2b;
      --text-muted: #586375;
      --surface-subtle: rgba(15, 25, 43, 0.045);
      --border-gold: rgba(200, 164, 93, 0.35);
      --font-heading: 'Cormorant Garamond', Georgia, serif;
      --font-body: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
    }

    body {
      background-color: var(--bg-primary);
      color: var(--text-primary);
      font-family: var(--font-body);
      transition: background-color 0.35s ease, color 0.35s ease;
      overflow-x: hidden;
    }

    .font-serif-lux {
      font-family: var(--font-heading);
    }

    .lux-card {
      background: var(--bg-card);
      border: 1px solid var(--border-gold);
      box-shadow: 0 14px 36px -12px rgba(15, 25, 43, 0.09);
      transition: border-color 0.25s ease, box-shadow 0.25s ease;
    }

    .lux-subtle {
      background: var(--surface-subtle);
      border: 1px solid var(--border-gold);
    }

    .lux-glass {
      background: rgba(250, 247, 242, 0.9);
      backdrop-filter: blur(16px);
      border-bottom: 1px solid var(--border-gold);
    }

    .dark-theme .lux-glass {
      background: rgba(15, 25, 43, 0.92);
    }

    .gold-gradient-text {
      background: linear-gradient(135deg, var(--accent-gold-dark) 0%, var(--accent-gold) 50%, var(--accent-gold-dark) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .dark-theme .gold-gradient-text {
      background: linear-gradient(135deg, var(--accent-gold-light) 0%, var(--accent-gold) 55%, var(--accent-gold-dark) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .navy-gold-btn {
      background: linear-gradient(135deg, #0f192b 0%, #1b2c4a 100%);
      color: #f6e7c6;
      border: 1px solid rgba(212, 180, 117, 0.55);
      font-weight: 600;
      transition: all 0.25s ease;
      box-shadow: 0 8px 20px -6px rgba(15, 25, 43, 0.35);
    }

    .navy-gold-btn:hover {
      transform: translateY(-1px);
      box-shadow: 0 12px 26px -6px rgba(15, 25, 43, 0.45);
      border-color: #d4b475;
    }

    .gold-btn {
      background: linear-gradient(135deg, #e5c886 0%, #c8a45d 52%, #9d7a36 100%);
      color: #0f192b;
      font-weight: 700;
      transition: all 0.25s ease;
      box-shadow: 0 6px 18px rgba(200, 164, 93, 0.3);
    }

    .gold-btn:hover {
      transform: translateY(-1px);
      box-shadow: 0 10px 24px rgba(200, 164, 93, 0.45);
      filter: brightness(1.03);
    }

    .gold-outline-btn {
      border: 1px solid var(--border-gold);
      color: var(--text-primary);
      background: var(--bg-card);
      transition: all 0.22s ease;
    }

    .gold-outline-btn:hover {
      border-color: var(--accent-gold);
      background: rgba(200, 164, 93, 0.12);
    }

    .filigree-divider {
      height: 1px;
      background: linear-gradient(90deg, transparent 0%, var(--accent-gold) 50%, transparent 100%);
      opacity: 0.45;
    }

    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: var(--bg-secondary);
    }
    ::-webkit-scrollbar-thumb {
      background: var(--accent-gold);
      border-radius: 9999px;
    }

    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-[#c8a45d] selection:text-white">

  <!-- Toast Notification Banner -->
  <div id="toast-container" class="fixed bottom-5 right-5 z-[150] flex flex-col gap-2 pointer-events-none"></div>

  <!-- Top Royal Navy Couture Announcement & Utility Bar -->
  <div class="w-full py-2 px-4 text-xs tracking-wide bg-[#0f192b] text-[#f3e4c3] border-b border-[#d4b475]/30">
    <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
      <div class="flex items-center gap-2">
        <span class="text-[#d4b475]">✦</span>
        <span>Haute Joaillerie Atelyesi: <strong>100% Təbii Mirvari, 585 Qızıl & 925 İtalyan Gümüşü</strong></span>
      </div>
      <div class="flex items-center gap-3">
        <span class="hidden md:inline opacity-80">Bakı & Sumqayıt üzrə sürətli çatdırılma</span>
        <a id="top-wa-link" href="https://wa.me/994998325060" target="_blank" class="text-[#edd39c] underline font-semibold hover:text-white">WhatsApp: +994 99 832 50 60</a>
      </div>
    </div>
  </div>

  <!-- Glassmorphic Sticky Header -->
  <header class="sticky top-0 z-50 lux-glass">
    <div class="max-w-7xl mx-auto px-3 sm:px-6 lg:px-8 h-20 flex items-center justify-between gap-2">
      <!-- Brand Emblem & Wordmark -->
      <a href="#top" onclick="switchTab('constructor')" class="flex items-center gap-3 group shrink-0">
        <div id="header-logo-container" class="w-12 h-12 rounded-2xl overflow-hidden flex items-center justify-center border border-[#c8a45d]/50 bg-[#0f192b] shadow-md"></div>
        <div>
          <div id="brand-name-display" class="font-serif-lux text-lg sm:text-2xl font-bold tracking-[0.18em] gold-gradient-text leading-none">MIRAVARI</div>
          <div id="brand-sub-display" class="text-[9px] sm:text-[10px] tracking-[0.26em] uppercase mt-1 font-semibold opacity-75">JEWELLERY & PEARLS</div>
        </div>
      </a>

      <!-- Desktop Primary Navigation -->
      <nav class="hidden xl:flex items-center gap-1 p-1.5 rounded-2xl lux-subtle">
        <button onclick="switchTab('constructor')" data-nav="constructor" class="nav-btn px-3 py-2 rounded-xl text-xs font-semibold transition">✨ Fərdi Konstruktor</button>
        <button onclick="switchTab('collection')" data-nav="collection" class="nav-btn px-3 py-2 rounded-xl text-xs font-semibold transition">💎 Hazır Kolleksiya</button>
        <button onclick="switchTab('zodiac')" data-nav="zodiac" class="nav-btn px-3 py-2 rounded-xl text-xs font-semibold transition">♈ Bürclər</button>
        <button onclick="switchTab('encyclopedia')" data-nav="encyclopedia" class="nav-btn px-3 py-2 rounded-xl text-xs font-semibold transition">📖 Daşlar Ensiklopediyası</button>
        <button onclick="switchTab('social')" data-nav="social" class="nav-btn px-3 py-2 rounded-xl text-xs font-semibold transition">🎁 Sosial Hədiyyə</button>
        <button onclick="switchTab('about')" data-nav="about" class="nav-btn px-3 py-2 rounded-xl text-xs font-semibold transition">🏛 Haqqımızda</button>
      </nav>

      <!-- Utility Controls: Account, Cart, Admin -->
      <div class="flex items-center gap-2">
        <button onclick="openUserModal()" class="px-3 py-2 rounded-xl gold-outline-btn text-xs flex items-center gap-1.5 font-semibold">
          <span>👤</span>
          <span id="header-user-label" class="hidden sm:inline">Kabinet</span>
        </button>

        <button onclick="openCartDrawer()" class="relative px-3 py-2 rounded-xl gold-outline-btn flex items-center gap-1.5 text-xs font-semibold">
          <span>🛍️</span>
          <span class="hidden sm:inline">Səbət</span>
          <span id="cart-badge" class="px-1.5 py-0.5 text-[10px] font-bold rounded-full bg-[#0f192b] text-[#edd39c]">0</span>
        </button>

        <button onclick="handleAdminTrigger()" class="px-3.5 py-2 rounded-xl navy-gold-btn text-xs flex items-center gap-1.5">
          <span id="admin-lock-icon">🔒</span>
          <span>Admin</span>
        </button>
      </div>
    </div>

    <!-- Mobile / Tablet Navigation Bar -->
    <div class="xl:hidden flex overflow-x-auto gap-1.5 px-4 py-2 border-t border-[#c8a45d]/25 no-scrollbar">
      <button onclick="switchTab('constructor')" data-nav="constructor" class="nav-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-semibold">✨ Konstruktor</button>
      <button onclick="switchTab('collection')" data-nav="collection" class="nav-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-semibold">💎 Kolleksiya</button>
      <button onclick="switchTab('zodiac')" data-nav="zodiac" class="nav-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-semibold">♈ Bürclər</button>
      <button onclick="switchTab('encyclopedia')" data-nav="encyclopedia" class="nav-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-semibold">📖 Ensiklopediya</button>
      <button onclick="switchTab('social')" data-nav="social" class="nav-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-semibold">🎁 Sosial Hədiyyə</button>
      <button onclick="switchTab('about')" data-nav="about" class="nav-btn shrink-0 px-3 py-1.5 rounded-xl text-xs font-semibold">🏛 Haqqımızda</button>
    </div>
  </header>

  <!-- Main Content Container -->
  <main id="top" class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8 space-y-6">

    <!-- Compact Haute Joaillerie Hero Banner -->
    <div class="lux-card rounded-3xl p-5 sm:p-8 relative overflow-hidden">
      <div class="absolute right-0 top-0 w-80 h-80 rounded-full opacity-15 pointer-events-none" style="background: radial-gradient(circle, var(--accent-gold), transparent 70%);"></div>
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
        <div class="max-w-2xl space-y-2.5">
          <div class="flex flex-wrap items-center gap-2">
            <span class="px-3 py-1 rounded-full text-[11px] font-bold uppercase tracking-widest bg-[#0f192b] text-[#edd39c]">
              ✦ MIRAVARI HAUTE JOAILLERIE
            </span>
            <span class="text-[11px] px-2.5 py-1 rounded-full lux-subtle font-medium">100% Təbii & Sertifikatlı</span>
            <span class="text-[11px] px-2.5 py-1 rounded-full bg-[#c8a45d]/20 text-[#8f6e2d] font-semibold">🎁 Sosial Hədiyyələşmə</span>
          </div>
          <h1 class="font-serif-lux text-2xl sm:text-4xl lg:text-[42px] font-bold leading-tight">
            Təbii Mirvari & Daşlarla <span class="gold-gradient-text">Fərdi Zərgərlik Sənəti</span>
          </h1>
          <p class="text-xs sm:text-sm leading-relaxed" style="color: var(--text-muted);">
            Öz bilək və ya boyun ölçünüzə uyğun təbii mirvari, qiymətli daş və çarmları canlı seçin, özəl gününüzə seçdiyiniz zinət əşyasını profilinizə əlavə edin və yaxınlarınızın sizə hədiyyə etməsini asanlaşdırın.
          </p>
        </div>

        <!-- Quick Hero Action Buttons -->
        <div class="flex flex-wrap sm:flex-nowrap lg:flex-col gap-2.5 shrink-0">
          <button onclick="switchTab('constructor')" class="px-5 py-3 rounded-2xl navy-gold-btn text-xs sm:text-sm flex items-center justify-center gap-2">
            <span>✨</span> Fərdi Zərgərlik Yığ
          </button>
          <div class="flex gap-2">
            <button onclick="switchTab('social')" class="flex-1 px-4 py-2.5 rounded-2xl gold-outline-btn text-xs font-semibold">
              🎁 Özəl Günlər
            </button>
            <button onclick="switchTab('collection')" class="flex-1 px-4 py-2.5 rounded-2xl gold-outline-btn text-xs font-semibold">
              💎 Kolleksiya
            </button>
          </div>
        </div>
      </div>

      <!-- Trust Badges Bar -->
      <div class="filigree-divider my-5"></div>
      <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 text-xs">
        <div class="flex items-center gap-2.5 p-2.5 rounded-2xl lux-subtle">
          <span class="text-lg">🦪</span>
          <div>
            <div class="font-bold">100% Təbii Mirvari & Daşlar</div>
            <div class="text-[11px] opacity-75">Seçilmiş AAA sinif minerallar</div>
          </div>
        </div>
        <div class="flex items-center gap-2.5 p-2.5 rounded-2xl lux-subtle">
          <span class="text-lg">🏅</span>
          <div>
            <div class="font-bold">925 Gümüş & 585 Qızıl</div>
            <div class="text-[11px] opacity-75">Rəsmi əyarlı bağlanc və detallar</div>
          </div>
        </div>
        <div class="flex items-center gap-2.5 p-2.5 rounded-2xl lux-subtle">
          <span class="text-lg">🎁</span>
          <div>
            <div class="font-bold">Özəl Gün Arzu Profilləri</div>
            <div class="text-[11px] opacity-75">Seçilmiş hədiyyəni paylaş & rezerv et</div>
          </div>
        </div>
        <div class="flex items-center gap-2.5 p-2.5 rounded-2xl lux-subtle">
          <span class="text-lg">🚚</span>
          <div>
            <div class="font-bold">Bakı & Sumqayıt Çatdırılma</div>
            <div class="text-[11px] opacity-75">Xüsusi hədiyyə qablaşdırması</div>
          </div>
        </div>
      </div>
    </div>

    <!-- ==================== TAB 1: SPLIT-SCREEN STICKY CUSTOM CONSTRUCTOR ==================== -->
    <section id="tab-constructor" class="tab-section">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-start">

        <!-- LEFT COLUMN (5 Cols): STICKY INTERACTIVE ATELIER STAGE & SUMMARY -->
        <div class="lg:col-span-5 lg:sticky lg:top-24 space-y-4">
          <div class="lux-card rounded-3xl p-4 sm:p-6 flex flex-col items-center relative">
            <!-- Top Capacity Progress & Undo/Redo Toolbar -->
            <div class="w-full space-y-2 mb-2">
              <div class="flex flex-wrap items-center justify-between gap-2">
                <div class="flex items-center gap-1.5">
                  <span class="text-xs font-bold px-2.5 py-1 rounded-full bg-[#0f192b] text-[#edd39c]">
                    Yuvacıq #<span id="active-slot-label">1</span> / <span id="total-slots-label">21</span>
                  </span>
                  <span id="capacity-progress-text" class="text-[11px] font-semibold opacity-80">21 / 21 daş • 17.0 sm tamamlanır</span>
                </div>
                <div class="flex items-center gap-1">
                  <button onclick="undoConstructor()" title="Geri Al (Undo)" class="p-1.5 rounded-lg gold-outline-btn text-xs">↩️</button>
                  <button onclick="redoConstructor()" title="İrəli (Redo)" class="p-1.5 rounded-lg gold-outline-btn text-xs">↪️</button>
                  <button onclick="removeLastFilledBead()" title="Sonuncunu Sil" class="px-2 py-1.5 rounded-lg gold-outline-btn text-[11px] font-medium">⌫</button>
                  <button onclick="clearAllSlots()" title="Hamısını Təmizlə" class="px-2 py-1.5 rounded-lg bg-red-500/10 text-red-600 border border-red-400/30 text-[11px] font-semibold">Təmizlə</button>
                </div>
              </div>

              <!-- Visual Fill Progress Bar -->
              <div class="w-full h-1.5 rounded-full overflow-hidden lux-subtle">
                <div id="capacity-progress-bar" class="h-full rounded-full transition-all duration-300" style="width: 100%; background: linear-gradient(90deg, #0f192b, #c8a45d);"></div>
              </div>
            </div>

            <!-- Interactive Hover Tooltip -->
            <div id="slot-hover-tooltip" class="min-h-[20px] text-[11px] text-center font-medium opacity-80">
              İpucu: Yuvacığa klikləyin və ya daşları sürüşdürərək yerini dəyişin
            </div>

            <!-- Circular Jewelry Stage with Clean Center Logo (No Ring or Background Box) -->
            <div class="relative w-full max-w-[375px] aspect-square flex items-center justify-center my-1">
              <svg id="jewelry-svg" viewBox="0 0 420 420" class="w-full h-full select-none">
                <defs>
                  <radialGradient id="stageAura" cx="50%" cy="50%" r="50%">
                    <stop offset="0%" stop-color="#c8a45d" stop-opacity="0.14" />
                    <stop offset="72%" stop-color="#0f192b" stop-opacity="0.03" />
                    <stop offset="100%" stop-color="#0f192b" stop-opacity="0" />
                  </radialGradient>
                </defs>
                <circle cx="210" cy="210" r="196" fill="url(#stageAura)" />
                <circle cx="210" cy="210" r="154" fill="none" stroke="rgba(200,164,93,0.32)" stroke-width="1.2" stroke-dasharray="4 4" />
                <circle id="wire-circle" cx="210" cy="210" r="154" fill="none" stroke="#c8a45d" stroke-width="3" opacity="0.75" />
                <g id="clasp-visual-group"></g>
                <g id="beads-layer"></g>
              </svg>

              <!-- Clean Logo Only in Center (No Frame, No Border, No Background Box) -->
              <div class="absolute inset-0 flex items-center justify-center pointer-events-none">
                <div id="centerpiece-logo-slot" class="w-24 h-24 sm:w-28 sm:h-28 flex items-center justify-center overflow-hidden"></div>
              </div>
            </div>

            <!-- Smart One-Click Design Assistants -->
            <div class="w-full grid grid-cols-3 gap-1.5 mt-1">
              <button onclick="placeCenterFocalStone()" class="py-2 px-2 rounded-xl gold-outline-btn text-[11px] font-semibold text-center">
                💠 Mərkəzə Qoy
              </button>
              <button onclick="fillRemainingWithSelectedStone()" class="py-2 px-2 rounded-xl gold-outline-btn text-[11px] font-semibold text-center">
                ✨ Boşları Doldur
              </button>
              <button onclick="fillAllWithSelectedStone()" class="py-2 px-2 rounded-xl gold-outline-btn text-[11px] font-semibold text-center">
                📿 Tam Doldur
              </button>
              <button onclick="fillAlternatingPattern()" class="py-2 px-2 rounded-xl gold-outline-btn text-[11px] font-semibold text-center">
                🔁 A-B-A-B Naxış
              </button>
              <button onclick="mirrorLeftToRight()" class="py-2 px-2 rounded-xl gold-outline-btn text-[11px] font-semibold text-center">
                🪞 Güzgü Simmetriya
              </button>
              <button onclick="generateRandomLuxuryDesign()" class="py-2 px-2 rounded-xl gold-outline-btn text-[11px] font-semibold text-center">
                🎲 Zərif Kombinasiya
              </button>
            </div>

            <!-- Live Stone Energy & Compatibility Analyzer Bar -->
            <div id="energy-compatibility-box" class="w-full mt-3 p-3 rounded-2xl lux-subtle space-y-1.5 text-xs"></div>

            <!-- Itemized Price Breakdown & Primary Actions -->
            <div class="w-full mt-3 p-4 rounded-2xl bg-[#0f192b] text-[#f8f6f0] border border-[#d4b475]/40 space-y-2">
              <div class="flex justify-between text-xs text-[#b6c0d1]">
                <span>Daşlar & Mirvarilər (<span id="summary-bead-num">21</span> ədəd):</span>
                <span id="summary-beads-cost" class="font-semibold text-white">0.00 ₼</span>
              </div>
              <div class="flex justify-between text-xs text-[#b6c0d1]">
                <span>Bağlanc / Kilid (<span id="summary-clasp-short">Rezin</span>):</span>
                <span id="summary-clasp-cost" class="font-semibold text-white">0.00 ₼</span>
              </div>
              <div class="flex justify-between text-xs text-[#b6c0d1]">
                <span>Hədiyyə Qutusu:</span>
                <span id="summary-box-cost" class="font-semibold text-white">0.00 ₼</span>
              </div>
              <div class="pt-2 border-t border-[#d4b475]/25 flex items-center justify-between">
                <span class="text-sm font-medium text-[#edd39c]">Yekun Məbləğ:</span>
                <span id="summary-total-price" class="font-serif-lux text-2xl sm:text-3xl font-bold text-[#edd39c]">0.00 ₼</span>
              </div>

              <!-- Direct WhatsApp Order & Social Occasion Link Buttons -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 pt-2">
                <button onclick="orderCustomViaWhatsApp()" class="py-3 px-3 rounded-xl gold-btn text-xs flex items-center justify-center gap-1.5">
                  <span>💬</span> WhatsApp Sifariş
                </button>
                <button onclick="setCurrentDesignAsOccasionGift()" class="py-3 px-3 rounded-xl bg-white/10 hover:bg-white/15 border border-[#d4b475]/45 text-[#edd39c] text-xs font-bold flex items-center justify-center gap-1.5 transition">
                  <span>🎁</span> Özəl Günümdə İstə
                </button>
              </div>
              <div class="grid grid-cols-2 gap-2">
                <button onclick="addCustomDesignToCart()" class="py-2 rounded-xl bg-white/10 hover:bg-white/15 text-[11px] font-semibold transition">
                  🛍️ Səbətə Əlavə Et
                </button>
                <button onclick="saveCurrentDesignToUser()" class="py-2 rounded-xl bg-white/10 hover:bg-white/15 text-[11px] font-semibold transition">
                  ❤️ Favorilərə Saxla
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- RIGHT COLUMN (7 Cols): STEP-BY-STEP GUIDED ATELIER CONTROLS -->
        <div class="lg:col-span-7 space-y-5">

          <!-- STEP 1: TYPE, STANDARD SIZES & BEAD DIAMETER -->
          <div class="lux-card rounded-3xl p-5 sm:p-6 space-y-4">
            <div class="flex items-center justify-between">
              <h2 class="font-serif-lux text-xl font-bold flex items-center gap-2.5">
                <span class="w-7 h-7 rounded-full bg-[#0f192b] text-[#edd39c] text-xs font-bold flex items-center justify-center">1</span>
                Zinət Əşyasının Növü, Standart Ölçüsü & Daş Diametri
              </h2>
              <span id="fit-guide-badge" class="text-xs font-bold px-3 py-1 rounded-full bg-[#c8a45d]/20 text-[#8f6e2d]">17 sm • M-Standart</span>
            </div>

            <!-- Type Selector -->
            <div class="grid grid-cols-2 gap-3">
              <button id="type-bracelet" onclick="setJewelryType('bracelet')" class="py-3 px-4 rounded-2xl font-bold text-sm border transition flex items-center justify-center gap-2">
                <span>📿</span> Biləklik (Qolbaq)
              </button>
              <button id="type-necklace" onclick="setJewelryType('necklace')" class="py-3 px-4 rounded-2xl font-bold text-sm border transition flex items-center justify-center gap-2">
                <span>📿</span> Boyunbağı
              </button>
            </div>

            <!-- Standard Lengths Grid -->
            <div>
              <label class="block text-xs uppercase tracking-wider font-semibold opacity-75 mb-2">Beynəlxalq Standart Uzunluq Seçimi</label>
              <div id="length-options" class="grid grid-cols-2 sm:grid-cols-4 gap-2"></div>
            </div>

            <!-- Bead Diameter (mm) -->
            <div>
              <div class="flex items-center justify-between mb-2">
                <label class="text-xs uppercase tracking-wider font-semibold opacity-75">Daş / Mirvari Diametri (mm)</label>
                <span id="calculated-capacity-badge" class="text-xs font-semibold opacity-80">Avtomatik tutum: 21 ədəd</span>
              </div>
              <div id="mm-options" class="grid grid-cols-5 gap-2"></div>
            </div>
          </div>

          <!-- STEP 2: CLASP / ELASTIC SELECTION -->
          <div class="lux-card rounded-3xl p-5 sm:p-6 space-y-3.5">
            <h2 class="font-serif-lux text-xl font-bold flex items-center gap-2.5">
              <span class="w-7 h-7 rounded-full bg-[#0f192b] text-[#edd39c] text-xs font-bold flex items-center justify-center">2</span>
              Bağlanc / Kilid və ya Elastik Rezin Seçimi
            </h2>
            <div id="clasp-options" class="grid grid-cols-1 sm:grid-cols-2 gap-2"></div>
          </div>

          <!-- STEP 3: MATERIAL CATALOG -->
          <div class="lux-card rounded-3xl p-5 sm:p-6 space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h2 class="font-serif-lux text-xl font-bold flex items-center gap-2.5">
                <span class="w-7 h-7 rounded-full bg-[#0f192b] text-[#edd39c] text-xs font-bold flex items-center justify-center">3</span>
                Təbii Mirvarilər, Daşlar & Çarmlar Kataloqu
              </h2>
              <span id="stone-count-badge" class="text-xs font-bold px-3 py-1 rounded-full lux-subtle">38 çeşid</span>
            </div>

            <!-- Active Brush Inspector Card -->
            <div class="p-3.5 rounded-2xl lux-subtle flex items-center justify-between gap-3">
              <div class="flex items-center gap-3 min-w-0">
                <div id="brush-swatch" class="w-11 h-11 rounded-full shrink-0 shadow-md"></div>
                <div class="min-w-0">
                  <div class="text-[10px] uppercase tracking-wider opacity-70">Seçilmiş Material:</div>
                  <div id="brush-name" class="text-sm font-bold truncate">Ağ Şirin Su Mirvarisi (AAA)</div>
                  <div id="brush-meta" class="text-xs opacity-80">2.50 ₼ / ədəd (8mm)</div>
                </div>
              </div>
              <div class="flex items-center gap-2 shrink-0">
                <button onclick="openStoneDetailById(state.selectedStoneId)" class="px-3 py-2 rounded-xl gold-outline-btn text-xs font-semibold">📖 Haqqında</button>
                <button onclick="addToNextSlot()" class="px-3.5 py-2 rounded-xl navy-gold-btn text-xs">+ Əlavə Et</button>
              </div>
            </div>

            <!-- Search & Zodiac Filter Row -->
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2.5">
              <input id="palette-search" oninput="renderStonePalette()" type="text" placeholder="🔍 Daş, mirvari və ya çarm axtar..." class="sm:col-span-2 px-3.5 py-2.5 rounded-xl lux-subtle text-xs focus:outline-none focus:border-[#c8a45d]" />
              <select id="palette-zodiac-filter" onchange="renderStonePalette()" class="px-3 py-2.5 rounded-xl lux-subtle text-xs font-medium focus:outline-none">
                <option value="all">♈ Bütün Bürclər</option>
              </select>
            </div>

            <!-- Category Filter Pills -->
            <div class="flex flex-wrap gap-1.5">
              <button onclick="setPaletteCategory('all')" data-pcat="all" class="pcat-btn px-3 py-1.5 rounded-xl text-xs font-semibold navy-gold-btn">Hamısı</button>
              <button onclick="setPaletteCategory('pearl')" data-pcat="pearl" class="pcat-btn px-3 py-1.5 rounded-xl text-xs font-semibold gold-outline-btn">🤍 Təbii Mirvarilər</button>
              <button onclick="setPaletteCategory('gemstone')" data-pcat="gemstone" class="pcat-btn px-3 py-1.5 rounded-xl text-xs font-semibold gold-outline-btn">💎 Təbii Daşlar</button>
              <button onclick="setPaletteCategory('charm')" data-pcat="charm" class="pcat-btn px-3 py-1.5 rounded-xl text-xs font-semibold gold-outline-btn">✨ Çarmlar & Ara Detallar</button>
            </div>

            <!-- Color Filter Chips -->
            <div class="flex items-center gap-1.5 overflow-x-auto pb-1 no-scrollbar">
              <span class="text-[11px] opacity-70 shrink-0 mr-1">Rəng:</span>
              <button onclick="setPaletteColor('all')" data-pcol="all" class="pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-[#0f192b] text-[#edd39c]">Hamısı</button>
              <button onclick="setPaletteColor('white')" data-pcol="white" class="pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] gold-outline-btn flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-[#f7f3ea] border border-gray-400"></span> Ağ/Krem</button>
              <button onclick="setPaletteColor('pink')" data-pcol="pink" class="pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] gold-outline-btn flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-[#f49cb2]"></span> Çəhrayı</button>
              <button onclick="setPaletteColor('green')" data-pcol="green" class="pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] gold-outline-btn flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-[#10b981]"></span> Yaşıl</button>
              <button onclick="setPaletteColor('blue')" data-pcol="blue" class="pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] gold-outline-btn flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-[#2563eb]"></span> Mavi</button>
              <button onclick="setPaletteColor('purple')" data-pcol="purple" class="pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] gold-outline-btn flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-[#9b59b6]"></span> Bənövşəyi</button>
              <button onclick="setPaletteColor('gold')" data-pcol="gold" class="pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] gold-outline-btn flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-[#eab308]"></span> Qızılı/Qəhvəyi</button>
              <button onclick="setPaletteColor('black')" data-pcol="black" class="pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] gold-outline-btn flex items-center gap-1"><span class="w-2.5 h-2.5 rounded-full bg-[#1e242b]"></span> Qara/Boz</button>
            </div>

            <!-- Material Grid -->
            <div id="stone-palette-grid" class="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-5 gap-2.5 max-h-[460px] overflow-y-auto pr-1"></div>
          </div>

          <!-- STEP 4: GIFT BOX & PERSONAL GIFT NOTE -->
          <div class="lux-card rounded-3xl p-5 sm:p-6 space-y-4">
            <h2 class="font-serif-lux text-xl font-bold flex items-center gap-2.5">
              <span class="w-7 h-7 rounded-full bg-[#0f192b] text-[#edd39c] text-xs font-bold flex items-center justify-center">4</span>
              Hədiyyəlik Qutu & Şəxsi Hədiyyə Qeydi
            </h2>
            <div id="giftbox-options" class="space-y-2"></div>
            <div>
              <label class="block text-xs font-semibold opacity-80 mb-1">💌 Hədiyyə Kartı Üçün Ürək Sözləriniz (İstəyə bağlı)</label>
              <input id="custom-gift-note" oninput="state.giftNote = this.value" type="text" placeholder="Məs: Ad günün mübarək, əzizim! Hər zaman parla..." class="w-full px-3.5 py-2.5 rounded-xl lux-subtle text-xs focus:outline-none focus:border-[#c8a45d]" />
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== TAB 2: READY-MADE COLLECTION ==================== -->
    <section id="tab-collection" class="tab-section hidden space-y-6">
      <div class="lux-card rounded-3xl p-6 sm:p-8 flex flex-col md:flex-row md:items-center justify-between gap-4">
        <div>
          <span class="text-xs uppercase tracking-[0.24em] font-bold gold-gradient-text">MIRAVARI SIGNATURE COLLECTION</span>
          <h2 class="font-serif-lux text-2xl sm:text-4xl font-bold mt-1">Hazır Zərgərlik Kolleksiyası</h2>
          <p class="text-xs sm:text-sm opacity-80 mt-1" style="color: var(--text-muted);">
            Hazır modelləri səbətə əlavə edə, birbaşa sifariş verə, özəl gününüzə seçə və ya <strong>"Konstruktorda Bənzərini Yığ"</strong> düyməsi ilə dəyişə bilərsiniz.
          </p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button onclick="filterCollection('all')" data-cfilter="all" class="cfilter-btn px-3.5 py-2 rounded-xl text-xs font-semibold navy-gold-btn">Hamısı</button>
          <button onclick="filterCollection('Tək')" data-cfilter="Tək" class="cfilter-btn px-3.5 py-2 rounded-xl text-xs font-semibold gold-outline-btn">Tək Məhsul</button>
          <button onclick="filterCollection('Dəst')" data-cfilter="Dəst" class="cfilter-btn px-3.5 py-2 rounded-xl text-xs font-semibold gold-outline-btn">Dəst (Set)</button>
          <button onclick="filterCollection('Mirvari')" data-cfilter="Mirvari" class="cfilter-btn px-3.5 py-2 rounded-xl text-xs font-semibold gold-outline-btn">🤍 Mirvari Seriyası</button>
        </div>
      </div>
      <div id="collection-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6"></div>
    </section>

    <!-- ==================== TAB 3: ZODIAC BRACELET BUILDER ==================== -->
    <section id="tab-zodiac" class="tab-section hidden space-y-6">
      <div class="lux-card rounded-3xl p-6 sm:p-8 text-center max-w-3xl mx-auto space-y-2">
        <span class="text-xs uppercase tracking-[0.24em] font-bold gold-gradient-text">ASTROLOJİ & ENERJİ HARMONİYASI</span>
        <h2 class="font-serif-lux text-2xl sm:text-4xl font-bold">Bürclərə Görə Təbii Daş Seçimi</h2>
        <p class="text-xs sm:text-sm" style="color: var(--text-muted);">
          Bürcünüzü seçin, planetar uyğunluğa əsasən sizə ən uyğun təbii daşları və mirvariləri kəşf edin və bir kliklə konstruktorda yığın.
        </p>
      </div>
      <div id="zodiac-grid" class="grid grid-cols-3 sm:grid-cols-4 md:grid-cols-6 lg:grid-cols-12 gap-2.5"></div>
      <div id="zodiac-detail-panel" class="lux-card rounded-3xl p-6 sm:p-8"></div>
    </section>

    <!-- ==================== TAB 4: SYNCHRONIZED STONE ENCYCLOPEDIA ==================== -->
    <section id="tab-encyclopedia" class="tab-section hidden space-y-6">
      <div class="lux-card rounded-3xl p-6 sm:p-8 space-y-4">
        <div class="flex flex-col md:flex-row md:items-center justify-between gap-4">
          <div>
            <span class="text-xs uppercase tracking-[0.24em] font-bold gold-gradient-text">MİNERALOGİYA & LİTOTERAPİYA</span>
            <h2 class="font-serif-lux text-2xl sm:text-4xl font-bold">Təbii Daşlar & Mirvarilər Ensiklopediyası</h2>
            <p class="text-xs sm:text-sm mt-1" style="color: var(--text-muted);">
              Kataloqdakı bütün <strong id="encyc-total-count">38</strong> təbii daş, mirvari və çarmın mənşəyi, uyğun bürcləri, faydaları, əks-göstərişləri və uyğunluq qaydaları.
            </p>
          </div>
          <div class="w-full md:w-80">
            <input id="encyc-search" oninput="renderEncyclopedia()" type="text" placeholder="🔍 Daş adı, bürc, xəstəlik və ya fayda..." class="w-full px-4 py-3 rounded-2xl lux-subtle text-sm focus:outline-none focus:border-[#c8a45d]" />
          </div>
        </div>
      </div>
      <div id="encyclopedia-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
    </section>

    <!-- ==================== TAB 5: SOCIAL GIFTING & SPECIAL OCCASIONS ==================== -->
    <section id="tab-social" class="tab-section hidden space-y-6">
      <div class="lux-card rounded-3xl p-6 sm:p-8 space-y-5">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-4">
          <div>
            <span class="text-xs uppercase tracking-[0.24em] font-bold gold-gradient-text">MIRAVARI SOCIAL GIFTING</span>
            <h2 class="font-serif-lux text-2xl sm:text-4xl font-bold mt-1">Sosial Hədiyyə & Özəl Gün Profilləri</h2>
            <p class="text-xs sm:text-sm mt-1" style="color: var(--text-muted);">
              İstifadəçilər özəl günlərini qeyd edir, konstruktorda yığdıqları və ya hazır kolleksiyadan seçdikləri zinət əşyasını profillərinə bağlayır — digər istifadəçilər isə görüb hədiyyə edə bilirlər.
            </p>
          </div>
          <div class="flex flex-wrap gap-2 shrink-0">
            <button onclick="openUserModal()" class="px-4 py-2.5 rounded-xl navy-gold-btn text-xs flex items-center gap-1.5">
              <span>🎁</span> Özəl Günümü & Hədiyyəmi Seç
            </button>
            <button onclick="copyShareableProfileLink()" class="px-4 py-2.5 rounded-xl gold-outline-btn text-xs font-bold flex items-center gap-1.5">
              <span>🔗</span> Profil Linkimi Kopyala
            </button>
          </div>
        </div>

        <!-- Filters & Search for Social Profiles -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 pt-2 border-t border-[#c8a45d]/25">
          <input id="social-search" oninput="renderSocialSection()" type="text" placeholder="🔍 Ad, özəl gün və ya hədiyyə axtar..." class="px-3.5 py-2.5 rounded-xl lux-subtle text-xs focus:outline-none focus:border-[#c8a45d]" />
          <select id="social-occasion-filter" onchange="renderSocialSection()" class="px-3.5 py-2.5 rounded-xl lux-subtle text-xs font-semibold focus:outline-none">
            <option value="all">🎉 Bütün Özəl Günlər</option>
            <option value="Ad günü">🎂 Ad günü</option>
            <option value="İldönümü">💍 İldönümü</option>
            <option value="Məzuniyyət / Uğur">🎓 Məzuniyyət / Uğur</option>
            <option value="Özəl gün">✨ Digər Özəl Gün</option>
          </select>
          <select id="social-zodiac-filter" onchange="renderSocialSection()" class="px-3.5 py-2.5 rounded-xl lux-subtle text-xs font-semibold focus:outline-none">
            <option value="all">♈ Bütün Bürclər</option>
          </select>
          <button onclick="resetSocialFilters()" class="px-3.5 py-2.5 rounded-xl gold-outline-btn text-xs font-bold">
            ↻ Süzgəcləri Sıfırla
          </button>
        </div>
      </div>

      <!-- Community Member & Special Occasion Cards -->
      <div id="social-profiles-grid" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
    </section>

    <!-- ==================== TAB 6: ABOUT US, YOUTUBE & CONTACT ==================== -->
    <section id="tab-about" class="tab-section hidden space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">
        <div class="lg:col-span-7 lux-card rounded-3xl p-6 sm:p-10 space-y-5">
          <span class="inline-block px-3 py-1 rounded-full text-xs uppercase tracking-widest bg-[#0f192b] text-[#edd39c] font-bold">Brend Hekayəmiz</span>
          <h2 id="about-title-display" class="font-serif-lux text-2xl sm:text-4xl font-bold">MIRAVARI — Təbiətin Nadir İnciləri</h2>
          <p id="about-text-display" class="text-sm sm:text-base leading-relaxed whitespace-pre-line" style="color: var(--text-muted);"></p>
        </div>

        <div class="lg:col-span-5 space-y-6">
          <div class="lux-card rounded-3xl p-6 sm:p-8 space-y-4">
            <h3 class="font-serif-lux text-2xl font-bold">Ünvan & Əlaqə</h3>
            <div class="space-y-3 text-sm">
              <div class="flex items-start gap-3">
                <span class="text-lg">📍</span>
                <div>
                  <div class="text-xs opacity-65">Showroom & Atelye</div>
                  <div id="contact-address-display" class="font-semibold">Bakı şəhəri, Nəsimi rayonu, 28 May küçəsi</div>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <span class="text-lg">📞</span>
                <div>
                  <div class="text-xs opacity-65">WhatsApp & Sifariş Xətti</div>
                  <a id="contact-phone-display" href="https://wa.me/994998325060" target="_blank" class="font-bold gold-gradient-text hover:underline">+994 99 832 50 60</a>
                </div>
              </div>
              <div class="flex items-start gap-3">
                <span class="text-lg">🕒</span>
                <div>
                  <div class="text-xs opacity-65">İş Saatları</div>
                  <div id="contact-hours-display" class="font-semibold">Hər gün: 10:00 – 21:00</div>
                </div>
              </div>
            </div>

            <div class="filigree-divider"></div>
            <div class="grid grid-cols-2 gap-2.5">
              <a id="social-ig-link" href="https://instagram.com" target="_blank" class="py-2.5 px-3 rounded-xl gold-outline-btn text-xs font-bold flex items-center justify-center gap-2">📸 Instagram</a>
              <a id="social-tt-link" href="https://tiktok.com" target="_blank" class="py-2.5 px-3 rounded-xl gold-outline-btn text-xs font-bold flex items-center justify-center gap-2">🎵 TikTok</a>
              <a id="social-wa-link" href="https://wa.me/994998325060" target="_blank" class="py-2.5 px-3 rounded-xl gold-outline-btn text-xs font-bold flex items-center justify-center gap-2">💬 WhatsApp</a>
              <a id="social-yt-link" href="https://youtube.com" target="_blank" class="py-2.5 px-3 rounded-xl bg-red-600 text-white hover:bg-red-700 text-xs font-bold flex items-center justify-center gap-2">▶️ YouTube</a>
            </div>
          </div>

          <div class="lux-card rounded-3xl p-6 space-y-3 border-red-500/30">
            <div class="flex items-center justify-between">
              <div class="flex items-center gap-2.5">
                <span class="w-10 h-10 rounded-2xl bg-red-600 text-white flex items-center justify-center font-bold">▶</span>
                <div>
                  <h4 class="font-serif-lux font-bold text-lg">MIRAVARI YouTube</h4>
                  <p class="text-xs opacity-75">Hazırlanma prosesi & canlı icmallar</p>
                </div>
              </div>
              <a id="yt-cta-btn" href="https://youtube.com" target="_blank" class="px-4 py-2 rounded-xl bg-red-600 hover:bg-red-700 text-white text-xs font-bold transition">Kanala Keç ↗</a>
            </div>
          </div>
        </div>
      </div>
    </section>
  </main>

  <!-- Royal Navy Couture Footer -->
  <footer class="mt-16 bg-[#0f192b] text-[#f8f6f0] border-t border-[#d4b475]/35 py-10 px-4">
    <div class="max-w-7xl mx-auto flex flex-col md:flex-row items-center justify-between gap-6">
      <div class="flex items-center gap-3">
        <div id="footer-logo-container" class="w-12 h-12 rounded-2xl overflow-hidden flex items-center justify-center border border-[#d4b475]/45 bg-[#0b1322]"></div>
        <div>
          <div id="footer-brand-name" class="font-serif-lux text-lg font-bold tracking-[0.2em] text-[#edd39c]">MIRAVARI</div>
          <div class="text-xs text-[#b6c0d1]">Jewellery & Pearls — Bütün hüquqlar qorunur © 2026</div>
        </div>
      </div>
      <div class="flex flex-wrap justify-center gap-5 text-xs text-[#d6deeb]">
        <button onclick="switchTab('constructor')" class="hover:text-[#edd39c]">Konstruktor</button>
        <button onclick="switchTab('collection')" class="hover:text-[#edd39c]">Kolleksiya</button>
        <button onclick="switchTab('zodiac')" class="hover:text-[#edd39c]">Bürclər</button>
        <button onclick="switchTab('encyclopedia')" class="hover:text-[#edd39c]">Ensiklopediya</button>
        <button onclick="switchTab('social')" class="hover:text-[#edd39c]">Sosial Hədiyyə</button>
        <button onclick="openUserModal()" class="hover:text-[#edd39c]">Müştəri Kabineti</button>
        <button onclick="handleAdminTrigger()" class="text-[#edd39c] underline font-semibold">Admin Girişi</button>
      </div>
    </div>
  </footer>

  <!-- ==================== MODAL 1: COLLECTION ZOOMABLE PREVIEW ==================== -->
  <div id="col-preview-modal" class="fixed inset-0 z-[95] hidden bg-black/80 backdrop-blur-md flex items-center justify-center p-4">
    <div id="col-preview-content" class="lux-card rounded-3xl max-w-xl w-full p-6 space-y-4"></div>
  </div>

  <!-- ==================== MODAL 2: STONE DETAIL PASSPORT ==================== -->
  <div id="stone-detail-modal" class="fixed inset-0 z-[95] hidden bg-black/80 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
    <div id="stone-detail-content" class="lux-card rounded-3xl max-w-2xl w-full p-6 sm:p-8 space-y-5 my-auto relative"></div>
  </div>

  <!-- ==================== MODAL 3: SLIDE-OVER SHOPPING CART DRAWER ==================== -->
  <div id="cart-modal" class="fixed inset-0 z-[95] hidden bg-black/75 backdrop-blur-sm flex justify-end">
    <div class="lux-card w-full max-w-md h-full p-6 flex flex-col justify-between overflow-y-auto rounded-none sm:rounded-l-3xl">
      <div class="space-y-4">
        <div class="flex items-center justify-between pb-3 border-b border-[#c8a45d]/25">
          <div>
            <span class="text-[10px] uppercase tracking-widest font-bold gold-gradient-text">MIRAVARI BOUTIQUE</span>
            <h3 class="font-serif-lux text-2xl font-bold">🛍️ Sifariş Səbəti</h3>
          </div>
          <button onclick="closeModal('cart-modal')" class="w-9 h-9 rounded-full lux-subtle flex items-center justify-center font-bold">✕</button>
        </div>
        <div id="cart-items-list" class="space-y-3 max-h-[48vh] overflow-y-auto pr-1"></div>
      </div>

      <div class="space-y-4 pt-4 border-t border-[#c8a45d]/25">
        <div class="p-4 rounded-2xl lux-subtle space-y-3">
          <div>
            <label class="block text-xs font-semibold opacity-80 mb-1">Səbət üçün Hədiyyə Qutusu</label>
            <select id="cart-giftbox-select" onchange="renderCartModal()" class="w-full px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/40 text-xs font-semibold"></select>
          </div>
          <div class="flex justify-between items-center pt-2 border-t border-[#c8a45d]/20">
            <span class="text-sm font-semibold">Cəmi Məbləğ:</span>
            <span id="cart-total-display" class="font-serif-lux text-2xl font-bold gold-gradient-text">0.00 ₼</span>
          </div>
        </div>
        <button onclick="checkoutCartWhatsApp()" class="w-full py-3.5 rounded-2xl navy-gold-btn text-sm">
          💬 Səbəti WhatsApp ilə Sifariş Et
        </button>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 4: CUSTOMER ACCOUNT, SOCIAL PROFILE & SAVED DESIGNS ==================== -->
  <div id="user-modal" class="fixed inset-0 z-[100] hidden bg-black/80 backdrop-blur-md flex items-center justify-center p-4 overflow-y-auto">
    <div class="lux-card rounded-3xl max-w-3xl w-full p-6 sm:p-8 space-y-5 my-auto max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between pb-3 border-b border-[#c8a45d]/25">
        <div>
          <span class="text-xs uppercase tracking-widest font-bold gold-gradient-text">MIRAVARI PRIVÉ & SOSİAL PROFİL</span>
          <h3 id="user-modal-title" class="font-serif-lux text-2xl font-bold">Müştəri Qeydiyyatı & Şəxsi Kabinet</h3>
        </div>
        <button onclick="closeModal('user-modal')" class="w-9 h-9 rounded-full lux-subtle flex items-center justify-center font-bold">✕</button>
      </div>

      <!-- Guest Login / Register -->
      <div id="user-auth-view" class="space-y-4">
        <div class="grid grid-cols-2 gap-2 p-1.5 rounded-2xl lux-subtle">
          <button id="utab-login" onclick="switchUserAuthTab('login')" class="py-2 rounded-xl text-xs font-bold navy-gold-btn">Daxil ol</button>
          <button id="utab-register" onclick="switchUserAuthTab('register')" class="py-2 rounded-xl text-xs font-bold">Yeni Qeydiyyat</button>
        </div>

        <form id="user-login-form" onsubmit="handleUserLogin(event)" class="space-y-3">
          <div>
            <label class="block text-xs font-semibold opacity-75 mb-1">Telefon (WhatsApp) və ya E-poçt</label>
            <input id="login-identifier" required type="text" placeholder="+994 50 123 45 67" class="w-full px-3.5 py-2.5 rounded-xl lux-subtle text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold opacity-75 mb-1">Şifrə</label>
            <div class="relative">
              <input id="login-password" required type="password" placeholder="••••••••" class="w-full pl-3.5 pr-11 py-2.5 rounded-xl lux-subtle text-sm" />
              <button type="button" onclick="togglePasswordVisibility('login-password', this)" title="Şifrəni göstər / gizlət" class="absolute right-2.5 top-1/2 -translate-y-1/2 p-1.5 rounded-lg hover:bg-black/5 text-base leading-none">👁️</button>
            </div>
          </div>
          <button type="submit" class="w-full py-3 rounded-xl navy-gold-btn text-sm">Hesaba Daxil Ol</button>
        </form>

        <form id="user-register-form" onsubmit="handleUserRegister(event)" class="space-y-3 hidden">
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold opacity-75 mb-1">Ad və Soyad *</label>
              <input id="reg-name" required type="text" placeholder="Məs: Aysel Məmmədova" class="w-full px-3.5 py-2.5 rounded-xl lux-subtle text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold opacity-75 mb-1">Telefon / WhatsApp *</label>
              <input id="reg-phone" required type="tel" placeholder="+994 50 000 00 00" class="w-full px-3.5 py-2.5 rounded-xl lux-subtle text-sm" />
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold opacity-75 mb-1">E-poçt</label>
              <input id="reg-email" type="email" placeholder="aysel@example.com" class="w-full px-3.5 py-2.5 rounded-xl lux-subtle text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold opacity-75 mb-1">Bürcünüz</label>
              <select id="reg-zodiac" class="w-full px-3.5 py-2.5 rounded-xl lux-subtle text-sm"></select>
            </div>
          </div>
          <div>
            <label class="block text-xs font-semibold opacity-75 mb-1">Şifrə *</label>
            <div class="relative">
              <input id="reg-password" required type="password" minlength="4" placeholder="Ən azı 4 simvol" class="w-full pl-3.5 pr-11 py-2.5 rounded-xl lux-subtle text-sm" />
              <button type="button" onclick="togglePasswordVisibility('reg-password', this)" title="Şifrəni göstər / gizlət" class="absolute right-2.5 top-1/2 -translate-y-1/2 p-1.5 rounded-lg hover:bg-black/5 text-base leading-none">👁️</button>
            </div>
          </div>
          <button type="submit" class="w-full py-3 rounded-xl navy-gold-btn text-sm">Qeydiyyatı Tamamla ✨</button>
        </form>
      </div>

      <!-- Logged-in Cabinet -->
      <div id="user-cabinet-view" class="hidden space-y-5">
        <div class="p-4 rounded-2xl bg-[#0f192b] text-white flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <div id="cab-avatar-preview" class="w-14 h-14 rounded-full overflow-hidden border-2 border-[#edd39c] bg-[#1b2c4a] flex items-center justify-center text-xl font-bold shrink-0"></div>
            <div>
              <div id="cab-user-name" class="font-serif-lux text-xl font-bold text-[#edd39c]">İstifadəçi</div>
              <div id="cab-user-meta" class="text-xs text-[#b6c0d1]">Telefon • Bürc</div>
            </div>
          </div>
          <div class="flex flex-wrap gap-2">
            <button onclick="applyUserZodiacNow()" class="px-3 py-2 rounded-xl gold-btn text-xs">♈ Bürcümə Uyğun Yığ</button>
            <button onclick="copyShareableProfileLink()" class="px-3 py-2 rounded-xl bg-white/15 text-xs font-semibold">🔗 Linki Kopyala</button>
            <button onclick="logoutUser()" class="px-3 py-2 rounded-xl bg-white/10 text-xs">Çıxış</button>
          </div>
        </div>

        <!-- Public Profile & Special Occasion Gift Editor -->
        <div class="p-4 sm:p-5 rounded-2xl lux-subtle space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <h4 class="font-serif-lux font-bold text-lg">🎁 İctimai Profilim, Özəl Günüm & İstədiyim Hədiyyə</h4>
            <label class="flex items-center gap-2 text-xs font-semibold cursor-pointer">
              <input id="cab-is-public" type="checkbox" checked class="accent-[#c8a45d]" />
              <span>Profilim Sosial Hədiyyə bölməsində görünür</span>
            </label>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 items-center">
            <label class="px-3.5 py-2.5 rounded-xl navy-gold-btn text-xs cursor-pointer text-center">
              📷 Profil Şəkli Yüklə
              <input type="file" accept="image/*" onchange="handleUserAvatarUpload(event)" class="hidden" />
            </label>
            <div class="sm:col-span-2">
              <input id="cab-bio" type="text" placeholder="Haqqınızda qısa məlumat (məs: Mirvari və sakit enerjili daşları sevirəm)..." class="w-full px-3.5 py-2.5 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div>
              <label class="block text-[11px] font-semibold opacity-75 mb-1">Özəl Günün Növü</label>
              <select id="cab-occasion-type" class="w-full px-3 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs font-semibold">
                <option value="Ad günü">🎂 Ad günü</option>
                <option value="İldönümü">💍 İldönümü</option>
                <option value="Məzuniyyət / Uğur">🎓 Məzuniyyət / Uğur</option>
                <option value="Özəl gün">✨ Özəl gün</option>
              </select>
            </div>
            <div>
              <label class="block text-[11px] font-semibold opacity-75 mb-1">Özəl Gün Tarixi</label>
              <input id="cab-occasion-date" type="date" class="w-full px-3 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs font-semibold" />
            </div>
            <div>
              <label class="block text-[11px] font-semibold opacity-75 mb-1">Özəl Gün Başlığı</label>
              <input id="cab-occasion-title" type="text" placeholder="Məs: 25 Yaşım / Evlilik İldönümü" class="w-full px-3 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            </div>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 items-end">
            <div class="sm:col-span-2">
              <label class="block text-[11px] font-semibold opacity-75 mb-1">Özəl Gün Üçün Seçdiyiniz Hədiyyə (Kolleksiya, Saxlanılan və ya Cari Konstruktor)</label>
              <select id="cab-gift-choice" class="w-full px-3 py-2.5 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs font-semibold"></select>
            </div>
            <button onclick="saveUserSocialProfile()" class="py-2.5 px-4 rounded-xl navy-gold-btn text-xs">
              💾 Profili Yadda Saxla
            </button>
          </div>
        </div>

        <div class="space-y-2">
          <h4 class="font-serif-lux font-bold text-lg">❤️ Saxlanılmış Fərdi Dizaynlarım</h4>
          <div id="cab-saved-designs" class="space-y-2 max-h-44 overflow-y-auto"></div>
        </div>
        <div class="space-y-2">
          <h4 class="font-serif-lux font-bold text-lg">📦 Sifariş Tarixçəm</h4>
          <div id="cab-order-history" class="space-y-2 max-h-36 overflow-y-auto"></div>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== MODAL 5: PASSWORD-PROTECTED ADMIN LOGIN ==================== -->
  <div id="admin-login-modal" class="fixed inset-0 z-[110] hidden bg-black/85 backdrop-blur-md flex items-center justify-center p-4">
    <div class="lux-card rounded-3xl max-w-md w-full p-6 sm:p-8 space-y-5 text-center">
      <div class="w-14 h-14 rounded-2xl bg-[#0f192b] text-[#edd39c] flex items-center justify-center text-2xl mx-auto">🔐</div>
      <div>
        <span class="text-xs uppercase tracking-widest font-bold gold-gradient-text">Məhdud Giriş</span>
        <h3 class="font-serif-lux text-2xl font-bold mt-1">Admin Panel Girişi</h3>
        <p class="text-xs opacity-75 mt-1">İdarəetmə panelinə daxil olmaq üçün admin şifrəsini daxil edin.</p>
      </div>
      <form onsubmit="verifyAdminPassword(event)" class="space-y-3 text-left">
        <div>
          <label class="block text-xs font-semibold opacity-75 mb-1">Admin Şifrəsi</label>
          <div class="relative">
            <input id="admin-pass-input" type="password" required placeholder="Şifrəni daxil edin..." class="w-full pl-4 pr-12 py-3 rounded-xl lux-subtle text-sm" />
            <button type="button" onclick="togglePasswordVisibility('admin-pass-input', this)" title="Şifrəni göstər / gizlət" class="absolute right-2.5 top-1/2 -translate-y-1/2 px-2 py-1.5 rounded-lg hover:bg-black/5 text-base leading-none flex items-center gap-1">
              <span>👁️</span>
            </button>
          </div>
        </div>
        <p class="text-[11px] opacity-65">İlkin şifrə: <strong>miravari2026</strong></p>
        <div class="flex gap-2 pt-2">
          <button type="button" onclick="closeModal('admin-login-modal')" class="flex-1 py-3 rounded-xl gold-outline-btn text-xs font-semibold">Ləğv et</button>
          <button type="submit" class="flex-1 py-3 rounded-xl navy-gold-btn text-xs">Daxil Ol 🔓</button>
        </div>
      </form>
    </div>
  </div>

  <!-- ==================== MODAL 6: FULL OWNER ADMIN PANEL ==================== -->
  <div id="admin-modal" class="fixed inset-0 z-[105] hidden bg-black/85 backdrop-blur-md flex items-center justify-center p-3 sm:p-5 overflow-y-auto">
    <div class="lux-card rounded-3xl max-w-6xl w-full p-5 sm:p-8 space-y-6 my-auto max-h-[92vh] overflow-y-auto">
      <div class="flex flex-wrap items-center justify-between gap-4 pb-4 border-b border-[#c8a45d]/25">
        <div>
          <div class="flex flex-wrap items-center gap-2">
            <span class="text-xs uppercase tracking-widest font-bold gold-gradient-text">MIRAVARI İDARƏETMƏ MƏRKƏZİ</span>
            <span id="memory-status-badge" class="px-2.5 py-0.5 rounded-full text-[10px] font-bold bg-emerald-600/15 text-emerald-700 border border-emerald-500/30">💾 Daimi Yaddaş Aktivdir</span>
          </div>
          <h2 class="font-serif-lux text-xl sm:text-2xl font-bold mt-1">Qiymətlər, Daşlar, Çarmlar, Şrift, Ton & Dizayn İdarəetməsi</h2>
        </div>
        <div class="flex flex-wrap items-center gap-2">
          <button onclick="exportBackupJSON()" class="px-3 py-2 rounded-xl gold-outline-btn text-xs font-semibold">⬇️ Yedək (JSON)</button>
          <label class="px-3 py-2 rounded-xl gold-outline-btn text-xs font-semibold cursor-pointer">
            ⬆️ Bərpa Et
            <input type="file" accept=".json" onchange="importBackupJSON(event)" class="hidden" />
          </label>
          <button onclick="logoutAdmin()" class="px-3 py-2 rounded-xl bg-red-600/15 text-red-600 border border-red-400/30 text-xs font-semibold">🔒 Kilidlə</button>
          <button onclick="closeModal('admin-modal')" class="w-9 h-9 rounded-full lux-subtle flex items-center justify-center font-bold">✕</button>
        </div>
      </div>

      <div class="flex flex-wrap gap-2">
        <button onclick="switchAdminTab('stones')" data-atab="stones" class="atab-btn px-3.5 py-2 rounded-xl text-xs font-semibold navy-gold-btn">💎 Daşlar, Mirvari & Çarmlar</button>
        <button onclick="switchAdminTab('collection')" data-atab="collection" class="atab-btn px-3.5 py-2 rounded-xl text-xs font-semibold gold-outline-btn">🛍️ Hazır Kolleksiya</button>
        <button onclick="switchAdminTab('clasps')" data-atab="clasps" class="atab-btn px-3.5 py-2 rounded-xl text-xs font-semibold gold-outline-btn">🔗 Bağlanclar & Qutular</button>
        <button onclick="switchAdminTab('brand')" data-atab="brand" class="atab-btn px-3.5 py-2 rounded-xl text-xs font-semibold gold-outline-btn">🎨 Şrift, Ton, Loqo & Haqqımızda</button>
        <button onclick="switchAdminTab('users')" data-atab="users" class="atab-btn px-3.5 py-2 rounded-xl text-xs font-semibold gold-outline-btn">👥 İstifadəçilər & Təhlükəsizlik</button>
      </div>

      <!-- Admin Tab 1: Stones, Pearls & Custom Charms -->
      <div id="admin-tab-stones" class="admin-panel-section space-y-5">
        <div class="p-4 rounded-2xl lux-subtle space-y-3">
          <h3 class="font-serif-lux font-bold text-lg">+ Yeni Təbii Daş, Mirvari və ya Çarm / Ara Detal Əlavə Et</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3">
            <input id="new-stone-name" type="text" placeholder="Adı (məs: Qızılı Kəpənək Çarm)" class="px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            <select id="new-stone-cat" class="px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs">
              <option value="charm">✨ Çarm / Ara Detal</option>
              <option value="gemstone">💎 Təbii Daş</option>
              <option value="pearl">🤍 Təbii Mirvari</option>
            </select>
            <input id="new-stone-price" type="number" step="0.1" placeholder="Qiymət (8mm AZN)" class="px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            <label class="px-3 py-2 rounded-xl bg-[#0f192b] text-[#edd39c] text-xs cursor-pointer flex items-center justify-between font-semibold">
              <span id="new-stone-photo-label">📷 Real Şəkil Yüklə</span>
              <input type="file" accept="image/*" onchange="handleNewStonePhoto(event)" class="hidden" />
            </label>
            <div class="flex items-center gap-2">
              <input id="new-stone-color1" type="color" value="#d4b475" class="w-9 h-9 rounded cursor-pointer" />
              <input id="new-stone-color2" type="color" value="#7a5c22" class="w-9 h-9 rounded cursor-pointer" />
              <select id="new-stone-colorGroup" class="flex-1 px-2 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs">
                <option value="gold">Qızılı</option>
                <option value="white">Ağ/Krem</option>
                <option value="pink">Çəhrayı</option>
                <option value="green">Yaşıl</option>
                <option value="blue">Mavi</option>
                <option value="purple">Bənövşəyi</option>
                <option value="black">Qara/Boz</option>
              </select>
            </div>
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <input id="new-stone-zodiacs" type="text" placeholder="Bürclər (məs: Bütün Bürclər)" class="px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            <input id="new-stone-origin" type="text" placeholder="Mənşəyi / Material" class="px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            <input id="new-stone-benefits" type="text" placeholder="Faydaları / Təsviri" class="px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
          </div>
          <button onclick="addNewStoneAdmin()" class="px-5 py-2.5 rounded-xl navy-gold-btn text-xs">+ Kataloqa və Konstruktora Əlavə Et</button>
        </div>

        <div class="flex flex-wrap items-center justify-between gap-2">
          <h4 class="font-bold text-sm">Mövcud Daşlar, Mirvarilər & Çarmların Redaktəsi</h4>
          <input id="admin-stone-search" oninput="renderAdminStonesList()" type="text" placeholder="Axtar..." class="px-3 py-1.5 rounded-xl lux-subtle text-xs" />
        </div>
        <div id="admin-stones-list" class="space-y-2.5 max-h-[400px] overflow-y-auto pr-1"></div>
      </div>

      <!-- Admin Tab 2: Ready Collection -->
      <div id="admin-tab-collection" class="admin-panel-section hidden space-y-5">
        <div class="p-4 rounded-2xl lux-subtle space-y-3">
          <h3 class="font-serif-lux font-bold text-lg">+ Hazır Kolleksiyaya Yeni Məhsul Əlavə Et</h3>
          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
            <input id="new-col-title" type="text" placeholder="Məhsulun adı" class="px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            <input id="new-col-price" type="number" step="0.5" placeholder="Qiymət (AZN)" class="px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            <select id="new-col-settype" class="px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs">
              <option value="Tək">Tək Məhsul</option>
              <option value="Dəst">Dəst (Set)</option>
            </select>
            <label class="px-3 py-2 rounded-xl bg-[#0f192b] text-[#edd39c] text-xs cursor-pointer flex items-center justify-between font-semibold">
              <span id="new-col-img-label">📷 Məhsul Şəkli Yüklə</span>
              <input type="file" accept="image/*" onchange="handleNewColImage(event)" class="hidden" />
            </label>
          </div>
          <input id="new-col-desc" type="text" placeholder="Təsvir" class="w-full px-3 py-2 rounded-xl bg-white/80 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
          <button onclick="addNewCollectionItem()" class="px-5 py-2.5 rounded-xl navy-gold-btn text-xs">+ Kolleksiyaya Əlavə Et</button>
        </div>
        <div id="admin-collection-list" class="space-y-3 max-h-[400px] overflow-y-auto pr-1"></div>
      </div>

      <!-- Admin Tab 3: Clasps & Gift Boxes -->
      <div id="admin-tab-clasps" class="admin-panel-section hidden grid grid-cols-1 md:grid-cols-2 gap-6">
        <div class="space-y-3">
          <h3 class="font-serif-lux font-bold text-lg">Bağlanc & Rezin Qiymətləri</h3>
          <div id="admin-clasps-list" class="space-y-2.5"></div>
        </div>
        <div class="space-y-3">
          <h3 class="font-serif-lux font-bold text-lg">Hədiyyəlik Qutular</h3>
          <div id="admin-boxes-list" class="space-y-2.5"></div>
        </div>
      </div>

      <!-- Admin Tab 4: Font, Theme Tone, Logo & About -->
      <div id="admin-tab-brand" class="admin-panel-section hidden grid grid-cols-1 md:grid-cols-2 gap-6">
        <div class="p-4 rounded-2xl lux-subtle space-y-3.5">
          <div class="flex items-center justify-between">
            <h3 class="font-serif-lux font-bold text-lg">✍️ Saytın Şrifti & Loqo</h3>
            <span id="adm-active-font-tag" class="text-[11px] px-2.5 py-0.5 rounded-full bg-[#0f192b] text-[#edd39c] font-semibold">Klassik Lüks</span>
          </div>
          <div>
            <label class="block text-[11px] font-semibold opacity-75 mb-1">Sayt Üzrə Şrift Üslubu Seçimi</label>
            <select id="adm-font-select" onchange="applyFontPreset(this.value, true)" class="w-full px-3 py-2.5 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/40 text-xs font-bold">
              <option value="classic">1. Klassik Lüks (Cormorant Garamond + Plus Jakarta Sans)</option>
              <option value="editorial">2. Zərif Redaksiya (Playfair Display + Montserrat)</option>
              <option value="royal">3. Kral Zərgərlik (Cinzel + Plus Jakarta Sans)</option>
              <option value="modern">4. Müasir Minimalist (Lora + Inter)</option>
            </select>
          </div>
          <div class="flex items-center gap-3">
            <label class="px-4 py-2 rounded-xl navy-gold-btn text-xs cursor-pointer">
              🖼️ Yeni Loqo Yüklə
              <input type="file" accept="image/*" onchange="handleLogoUpload(event)" class="hidden" />
            </label>
            <button onclick="resetDefaultLogo()" class="px-3 py-2 rounded-xl gold-outline-btn text-xs font-semibold">Orijinal Loqo</button>
          </div>
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-[11px] opacity-75 mb-1">Brend Adı</label>
              <input id="adm-brand-name" type="text" class="w-full px-3 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            </div>
            <div>
              <label class="block text-[11px] opacity-75 mb-1">Alt Başlıq</label>
              <input id="adm-brand-sub" type="text" class="w-full px-3 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            </div>
          </div>
          <div class="grid grid-cols-2 gap-2.5">
            <div>
              <label class="block text-[11px] opacity-75 mb-1">WhatsApp Nömrəsi</label>
              <input id="adm-whatsapp" type="text" class="w-full px-3 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            </div>
            <div>
              <label class="block text-[11px] opacity-75 mb-1">Ünvan</label>
              <input id="adm-address" type="text" class="w-full px-3 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            </div>
          </div>
          <div class="grid grid-cols-3 gap-2">
            <input id="adm-ig" type="text" placeholder="Instagram" class="px-2.5 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            <input id="adm-tt" type="text" placeholder="TikTok" class="px-2.5 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            <input id="adm-yt" type="text" placeholder="YouTube Kanalı" class="px-2.5 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
          </div>
        </div>

        <div class="p-4 rounded-2xl lux-subtle space-y-3">
          <div class="flex items-center justify-between">
            <h3 class="font-serif-lux font-bold text-lg">🎨 Atelye Rəng Tonları & Haqqımızda</h3>
            <span id="adm-active-theme-tag" class="text-[11px] px-2.5 py-0.5 rounded-full bg-[#0f192b] text-[#edd39c] font-semibold">Fil Dişi Atelye</span>
          </div>
          <div class="grid grid-cols-2 gap-2">
            <button onclick="applyThemePreset('ivory')" class="px-3 py-2 rounded-xl text-xs font-bold border border-[#c8a45d] bg-[#faf7f2] text-[#0f192b]">🤍 Fil Dişi Atelye</button>
            <button onclick="applyThemePreset('navy')" class="px-3 py-2 rounded-xl text-xs font-bold border border-[#d4b475] bg-[#0f192b] text-[#edd39c]">🌌 Kral Göyü Gecə</button>
            <button onclick="applyThemePreset('emerald')" class="px-3 py-2 rounded-xl text-xs font-bold border border-[#d4b475] bg-[#0b1f1c] text-[#edd39c]">🌿 Zümrüd Məxmər</button>
            <button onclick="applyThemePreset('rose')" class="px-3 py-2 rounded-xl text-xs font-bold border border-[#c8a45d] bg-[#fdf4f5] text-[#2b141c]">🌸 Çəhrayı Mirvari</button>
          </div>
          <div class="grid grid-cols-3 gap-2">
            <div>
              <label class="block text-[11px] opacity-75">Əsas Fon</label>
              <input id="adm-color-bg" type="color" onchange="updateCustomThemeColors()" class="w-full h-9 rounded cursor-pointer" />
            </div>
            <div>
              <label class="block text-[11px] opacity-75">Kart Rəngi</label>
              <input id="adm-color-card" type="color" onchange="updateCustomThemeColors()" class="w-full h-9 rounded cursor-pointer" />
            </div>
            <div>
              <label class="block text-[11px] opacity-75">Qızılı Vurğu</label>
              <input id="adm-color-gold" type="color" onchange="updateCustomThemeColors()" class="w-full h-9 rounded cursor-pointer" />
            </div>
          </div>
          <div>
            <label class="block text-[11px] opacity-75 mb-1">Haqqımızda Mətni</label>
            <textarea id="adm-about-text" rows="4" class="w-full px-3 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs"></textarea>
          </div>
          <button onclick="saveBrandAndSettings()" class="w-full py-2.5 rounded-xl navy-gold-btn text-xs">💾 Bütün Dəyişiklikləri Yadda Saxla</button>
        </div>
      </div>

      <!-- Admin Tab 5: Users & Security -->
      <div id="admin-tab-users" class="admin-panel-section hidden grid grid-cols-1 md:grid-cols-2 gap-6">
        <div class="p-4 rounded-2xl lux-subtle space-y-3">
          <h3 class="font-serif-lux font-bold text-lg">👥 Qeydiyyatdan Keçmiş Müştərilər (<span id="admin-users-count">0</span>)</h3>
          <div id="admin-users-list" class="space-y-2 max-h-72 overflow-y-auto"></div>
        </div>
        <div class="space-y-4">
          <div class="p-4 rounded-2xl lux-subtle space-y-3">
            <h3 class="font-serif-lux font-bold text-lg">🔐 Admin Şifrəsini Dəyiş</h3>
            <div class="flex gap-2">
              <div class="relative flex-1">
                <input id="adm-new-password" type="password" placeholder="Yeni admin şifrəsi (min 4 simvol)" class="w-full pl-3 pr-10 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
                <button type="button" onclick="togglePasswordVisibility('adm-new-password', this)" title="Şifrəni göstər / gizlət" class="absolute right-2 top-1/2 -translate-y-1/2 text-sm">👁️</button>
              </div>
              <button onclick="changeAdminPassword()" class="px-4 py-2 rounded-xl navy-gold-btn text-xs">Yenilə</button>
            </div>
          </div>
          <div class="p-4 rounded-2xl lux-subtle space-y-3">
            <h3 class="font-serif-lux font-bold text-lg">☁️ Bulud Sinxronizasiyası (JSONBin.io)</h3>
            <div class="grid grid-cols-2 gap-2">
              <div class="relative">
                <input id="sync-api-key" type="password" placeholder="X-Master-Key" class="w-full pl-3 pr-9 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
                <button type="button" onclick="togglePasswordVisibility('sync-api-key', this)" title="Göstər / Gizlət" class="absolute right-2 top-1/2 -translate-y-1/2 text-xs">👁️</button>
              </div>
              <input id="sync-bin-id" type="text" placeholder="Bin ID" class="px-3 py-2 rounded-xl bg-white/85 text-[#0f192b] border border-[#c8a45d]/35 text-xs" />
            </div>
            <div class="flex gap-2">
              <button onclick="saveCloudConfigAndPush()" class="px-4 py-2 rounded-xl navy-gold-btn text-xs">Buluda Yüklə</button>
              <button onclick="pullFromCloud()" class="px-4 py-2 rounded-xl gold-outline-btn text-xs font-semibold">Buluddan Çək</button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT APPLICATION LOGIC ==================== -->
  <script>
    const DEFAULT_LOGO_SVG = `
      <svg viewBox="0 0 120 120" class="w-full h-full" xmlns="http://www.w3.org/2000/svg">
        <defs>
          <linearGradient id="mirGold" x1="0%" y1="0%" x2="100%" y2="100%">
            <stop offset="0%" stop-color="#f3dca8"/>
            <stop offset="50%" stop-color="#d4b475"/>
            <stop offset="100%" stop-color="#9b7b3e"/>
          </linearGradient>
          <radialGradient id="mirPearl" cx="35%" cy="30%" r="65%">
            <stop offset="0%" stop-color="#ffffff"/>
            <stop offset="45%" stop-color="#f7f2e7"/>
            <stop offset="85%" stop-color="#d2c6b2"/>
            <stop offset="100%" stop-color="#9e907a"/>
          </radialGradient>
        </defs>
        <path d="M22 92 C28 92 31 87 32 76 L35 33 C35 25 31 22 25 22 L25 19 L42 19 L62 66 L83 19 L96 19 L96 22 C91 22 88 26 89 34 L93 78 C94 87 97 90 102 90 L102 93 L78 93 L78 90 C83 90 85 86 84 78 L81 36 L61 80 L58 80 L39 36 L36 77 C35 86 38 90 44 90 L44 93 L22 93 Z" fill="url(#mirGold)"/>
        <path d="M64 67 C71 60 83 62 88 71 C92 79 88 89 79 92" fill="none" stroke="url(#mirGold)" stroke-width="4.5" stroke-linecap="round"/>
        <circle cx="75" cy="77" r="10.5" fill="url(#mirPearl)"/>
      </svg>
    `;

    const FONT_PRESETS = {
      classic: { id: 'classic', label: 'Klassik Lüks', heading: "'Cormorant Garamond', Georgia, serif", body: "'Plus Jakarta Sans', sans-serif" },
      editorial: { id: 'editorial', label: 'Zərif Redaksiya', heading: "'Playfair Display', Georgia, serif", body: "'Montserrat', sans-serif" },
      royal: { id: 'royal', label: 'Kral Zərgərlik', heading: "'Cinzel', Georgia, serif", body: "'Plus Jakarta Sans', sans-serif" },
      modern: { id: 'modern', label: 'Müasir Minimalist', heading: "'Lora', Georgia, serif", body: "'Inter', sans-serif" }
    };

    const STANDARD_LENGTHS = {
      bracelet: [
        { cm: 14, fit: 'XS (Çox incə)' },
        { cm: 15, fit: 'S (İncə)' },
        { cm: 16, fit: 'S-M' },
        { cm: 17, fit: 'M-Standart' },
        { cm: 18, fit: 'M-L' },
        { cm: 19, fit: 'L (Standart kişi)' },
        { cm: 20, fit: 'XL' },
        { cm: 21, fit: 'XXL (Geniş)' }
      ],
      necklace: [
        { cm: 38, fit: 'Choker' },
        { cm: 40, fit: 'Qısa' },
        { cm: 42, fit: 'Klassik' },
        { cm: 45, fit: 'Princess' },
        { cm: 50, fit: 'Matinee' },
        { cm: 55, fit: 'Uzun' },
        { cm: 60, fit: 'Opera' }
      ]
    };

    const MM_OPTIONS = [
      { mm: 4, multiplier: 0.65 },
      { mm: 6, multiplier: 0.85 },
      { mm: 8, multiplier: 1.0 },
      { mm: 10, multiplier: 1.35 },
      { mm: 12, multiplier: 1.75 }
    ];

    // 38 Natural Pearls, Gemstones & Charms
    const DEFAULT_STONES = [
      { id: 'pearl-white-aaa', name: 'Ağ Şirin Su Mirvarisi (AAA)', category: 'pearl', colorGroup: 'white', basePrice: 2.5, inStock: true, color1: '#fcfaf5', color2: '#cfc5b4', pattern: 'pearl', energyTag: 'Hüzur & Saf Sevgi', incompatibleWith: ['tiger-eye'], zodiacs: ['Xərçəng', 'Balıqlar', 'Əkizlər', 'Buğa'], origin: 'Çin (Zhejiang gölləri) və Yaponiya şirin su hövzələri; təbii sedef qatlarının illərlə toplanması ilə yaranır.', benefits: 'Daxili hüzur, emosional tarazlıq, qadın enerjisinin güclənməsi və yuxu keyfiyyəti üçün klassik daşdır.', contraindications: 'Həddindən artıq melanxolik əhvalda olanlar enerjili daşlarla (məs. Sitrin) birlikdə taxmalıdır.', pairings: 'Uyğundur: Ay Daşı, Çəhrayı Kvars, Akvamarin, 585 Qızıl. Uyğun deyil: Pələng Gözü ilə.', cleaning: 'Ətir və kimyəvi maddələrdən qoruyun. Nəm yumşaq pambıq parça ilə silin.' },
      { id: 'pearl-pink', name: 'Çəhrayı Şirin Su Mirvarisi', category: 'pearl', colorGroup: 'pink', basePrice: 2.8, inStock: true, color1: '#f7d6dc', color2: '#c98e9b', pattern: 'pearl', energyTag: 'Sevgi & Zəriflik', incompatibleWith: [], zodiacs: ['Tərəzi', 'Buğa', 'Xərçəng', 'Balıqlar'], origin: 'Asiya şirin su mirvari fermalarında təbii mineral tərkibli sularda yetişdirilir.', benefits: 'Sevgi, şəfqət, ürək çakrasının açılması və münasibətlərdə harmoniya yaradır.', contraindications: 'Xüsusi əks-göstərişi yoxdur.', pairings: 'Uyğundur: Çəhrayı Kvars, Rodonit, Ağ Mirvari.', cleaning: 'İlıq su və yumşaq mikrofiber parça ilə silin.' },
      { id: 'pearl-tahiti', name: 'Qara Taiti Dəniz Mirvarisi', category: 'pearl', colorGroup: 'black', basePrice: 6.5, inStock: true, color1: '#3b4854', color2: '#121820', pattern: 'pearl', energyTag: 'Qoruma & Nüfuz', incompatibleWith: [], zodiacs: ['Oğlaq', 'Əqrəb', 'Dolça'], origin: 'Fransız Polineziyası (Taiti adaları) — Pinctada margaritifera qara dodaqlı istiridyələrindən.', benefits: 'Mənfi enerjidən qoruyur, özünəinamı artırır, liderlik və zənginlik enerjisi cəlb edir.', contraindications: 'Çox yüksək təzyiq problemi olanlar uzun müddət fasiləsiz taxmamalıdır.', pairings: 'Uyğundur: Labradorit, Dağ Bülluru, 925 Gümüş.', cleaning: 'Ayda bir dəfə təmiz su ilə yuyub qurudun.' },
      { id: 'pearl-golden-south', name: 'Qızılı Cənub Dənizi Mirvarisi', category: 'pearl', colorGroup: 'gold', basePrice: 7.0, inStock: true, color1: '#f2cf7e', color2: '#a67b24', pattern: 'pearl', energyTag: 'Bolluq & Günəş Enerjisi', incompatibleWith: [], zodiacs: ['Şir', 'Qoç', 'Oxatan'], origin: 'Avstraliya, İndoneziya və Filippin sularında yaşayan qızıl dodaqlı istiridyələrdən.', benefits: 'Bolluq, karyera yüksəlişi, günəş enerjisi və həyat sevinci gətirir.', contraindications: 'Həddindən artıq səbirsiz xarakterli şəxslər axşam saatlarında çıxarmalıdır.', pairings: 'Uyğundur: Sitrin, Günəş Daşı, 585 Qızıl.', cleaning: 'Yumşaq nəm parça ilə silin.' },
      { id: 'pearl-baroque', name: 'Barokko (Formasız) Mirvari', category: 'pearl', colorGroup: 'white', basePrice: 3.5, inStock: true, color1: '#f9f5eb', color2: '#bfb5a4', pattern: 'pearl', energyTag: 'Yaradıcılıq & Orijinallıq', incompatibleWith: [], zodiacs: ['Dolça', 'Əkizlər', 'Balıqlar', 'Tərəzi'], origin: 'Təbiətdə heç bir iki dənəsi eyni olmayan unikal relyefli təbii mirvarilər.', benefits: 'Yaradıcılıq ilhamı, orijinallıq və azad düşüncəni dəstəkləyir.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Akvamarin, Amazonit.', cleaning: 'Kimyəvi təmizləyicilərdən uzaq tutun.' },
      { id: 'pearl-lavender', name: 'Lavanda Mirvarisi', category: 'pearl', colorGroup: 'purple', basePrice: 3.2, inStock: true, color1: '#decce8', color2: '#957aa6', pattern: 'pearl', energyTag: 'İntuisiya & Sakitlik', incompatibleWith: [], zodiacs: ['Balıqlar', 'Dolça', 'Qız'], origin: 'Xüsusi mineral balanslı şirin su hövzələrində yetişən lavanda çalarlı mirvari.', benefits: 'İntuisiya, stressin azalması və zehni sakitlik verir.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Ametist, Ay Daşı, Çaroit.', cleaning: 'Nəm parça ilə silin və məxmər qutuda saxlayın.' },
      { id: 'pearl-akoya', name: 'Akoya Dəniz Mirvarisi', category: 'pearl', colorGroup: 'white', basePrice: 5.5, inStock: true, color1: '#ffffff', color2: '#d9d4cb', pattern: 'pearl', energyTag: 'Zadəganlıq & Harmoniya', incompatibleWith: [], zodiacs: ['Xərçəng', 'Tərəzi', 'Oğlaq'], origin: 'Yaponiya dəniz sahillərində yetişdirilən güzgü parıltılı klassik mirvari.', benefits: 'Zəriflik, zadəganlıq və emosional sabitlik bəxş edir.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Mavi Topaz, Dağ Bülluru, 585 Qızıl.', cleaning: 'Hər istifadədən sonra yumşaq parça ilə silin.' },
      { id: 'pearl-keshi', name: 'Keşi Mirvarisi', category: 'pearl', colorGroup: 'white', basePrice: 3.8, inStock: true, color1: '#f4efe6', color2: '#b8ae9c', pattern: 'pearl', energyTag: 'Saf Enerji & Yenilənmə', incompatibleWith: [], zodiacs: ['Əkizlər', 'Qız', 'Balıqlar'], origin: '100% saf sedefdən ibarət olan, nüvəsiz formalaşan parlaq təbii mirvari.', benefits: 'Saf enerji, zehni aydınlıq və daxili yenilənmə gətirir.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Labradorit, Ay Daşı.', cleaning: 'Yumşaq nəm parça ilə silin.' },
      { id: 'amethyst', name: 'Ametist (Təbii)', category: 'gemstone', colorGroup: 'purple', basePrice: 1.8, inStock: true, color1: '#9b59b6', color2: '#4a1c6b', pattern: 'crystal', energyTag: 'Sakitlik & Yuxu Balansı', incompatibleWith: ['carnelian'], zodiacs: ['Balıqlar', 'Dolça', 'Qız', 'Oxatan'], origin: 'Braziliya, Uruqvay və Zambiyanın vulkanik geodalarında kristallaşan bənövşəyi kvars.', benefits: 'Stress və yuxusuzluğu aradan qaldırır, baş ağrılarını yüngülləşdirir və intuisiyanı gücləndirir.', contraindications: 'Ağır psixiatrik pozuntuları olan şəxslərə tövsiyə edilmir.', pairings: 'Uyğundur: Dağ Bülluru, Çəhrayı Kvars, Lavanda Mirvari.', cleaning: 'Axar su altında yuyun və ay işığında enerji yığın.' },
      { id: 'rose-quartz', name: 'Çəhrayı Kvars', category: 'gemstone', colorGroup: 'pink', basePrice: 1.6, inStock: true, color1: '#f5b7c6', color2: '#c97a8e', pattern: 'crystal', energyTag: 'Sevgi & Ürək Çakrası', incompatibleWith: [], zodiacs: ['Buğa', 'Tərəzi', 'Xərçəng'], origin: 'Madaqaskar və Braziliya pegmatit yataqlarından çıxarılır.', benefits: 'Qeyd-şərtsiz sevgi, özünü sevmə və ürək-damar sağlamlığı üçün ən güclü daşdır.', contraindications: 'Həddindən artıq sadəlövh insanlar Qara Oniks ilə birlikdə taxmalıdır.', pairings: 'Uyğundur: Ağ və Çəhrayı Mirvari, Ametist.', cleaning: 'İlıq sabunlu su ilə yuyun, günəş altında çox saxlamayın.' },
      { id: 'rock-crystal', name: 'Dağ Bülluru (Saf Kvars)', category: 'gemstone', colorGroup: 'white', basePrice: 1.7, inStock: true, color1: '#eef6fa', color2: '#9cb3c2', pattern: 'crystal', energyTag: 'Enerji Təmizliyi & Fokus', incompatibleWith: [], zodiacs: ['Qoç', 'Şir', 'Oğlaq', 'Əkizlər'], origin: 'Alp dağları, Braziliya və Ural dağlarının kristal mağaralarından.', benefits: 'Bütün çakraları təmizləyir, diqqəti gücləndirir, digər daşların təsirini artırır.', contraindications: 'Əks-göstərişi yoxdur — bütün bürclərə uyğundur.', pairings: 'Uyğundur: Bütün daşlar və mirvarilərlə.', cleaning: 'Axar su və ay işığı ilə rahatlıqla təmizlənir.' },
      { id: 'citrine', name: 'Sitrin (Təbii)', category: 'gemstone', colorGroup: 'gold', basePrice: 2.4, inStock: true, color1: '#f5c749', color2: '#b37412', pattern: 'crystal', energyTag: 'Maliyyə & Bolluq', incompatibleWith: [], zodiacs: ['Şir', 'Əkizlər', 'Qız', 'Qoç'], origin: 'Braziliya (Minas Gerais) və İspaniyada təbii dəmir oksidi tərkibli kvars yataqlarından.', benefits: '"Tacir daşı": maliyyə bolluğu, biznes uğuru və pozitiv enerji gətirir.', contraindications: 'Yüksək sinir oyanıqlığı olan şəxslər gecə yatarkən çıxarmalıdır.', pairings: 'Uyğundur: Pələng Gözü, Pirita, Qızılı Mirvari.', cleaning: 'Özünü təmizləyən daşdır; ayda bir dəfə ilıq su ilə yumaq kifayətdir.' },
      { id: 'tiger-eye', name: 'Pələng Gözü', category: 'gemstone', colorGroup: 'gold', basePrice: 1.9, inStock: true, color1: '#d98a2b', color2: '#3b2109', pattern: 'banded', energyTag: 'Cəsarət & Bədnəzər Qoruması', incompatibleWith: ['pearl-white-aaa'], zodiacs: ['Şir', 'Oğlaq', 'Əkizlər', 'Qoç'], origin: 'Cənubi Afrika və Qərbi Avstraliyada krosidolit liflərinin kvarsla əvəzlənməsi ilə yaranır.', benefits: 'Bədnəzərdən qoruyur, cəsarət, qətiyyət və maliyyə intizamı verir.', contraindications: 'Passiv xarakterli insanlara ağırlıq verə bilər.', pairings: 'Uyğundur: Sitrin, Qara Oniks, Hematit.', cleaning: 'Axar su altında yuyun və səhər günəşində 1 saat enerji yığın.' },
      { id: 'lapis-lazuli', name: 'Lapis Lazuli (Lacivərd)', category: 'gemstone', colorGroup: 'blue', basePrice: 2.3, inStock: true, color1: '#1d4ed8', color2: '#0f1e4a', pattern: 'sparkle', energyTag: 'Hikmət & Natiqlik', incompatibleWith: [], zodiacs: ['Oxatan', 'Dolça', 'Tərəzi', 'Qız'], origin: 'Əfqanıstanın Bədəxşan dağlarında hasil edilən, qızılı pirita zərrəcikli kral daşı.', benefits: 'Natiqlik qabiliyyətini, hikməti və həqiqəti görməyi gücləndirir.', contraindications: 'Aşağı təzyiqi olanlar diqqətli olmalıdır.', pairings: 'Uyğundur: Firuzə, Qızılı Mirvari, 585 Qızıl.', cleaning: 'Quru parça və ya adaçayı tüstüsü ilə təmizləyin.' },
      { id: 'turquoise', name: 'Firuzə (Təbii)', category: 'gemstone', colorGroup: 'blue', basePrice: 2.9, inStock: true, color1: '#2dd4bf', color2: '#0f5c54', pattern: 'marble', energyTag: 'Uğur & Göz-Nəzər Qalxanı', incompatibleWith: [], zodiacs: ['Oxatan', 'Buğa', 'Balıqlar', 'Əqrəb'], origin: 'İran (Nişapur), Arizona (ABŞ) və Tibet yataqlarından çıxarılır.', benefits: 'Uğur və qələbə daşı; səyahətdə qoruyur, göz-nəzəri özünə çəkir.', contraindications: 'Sabun və yağdan uzaq tutulmalıdır.', pairings: 'Uyğundur: Lapis Lazuli, 925 Gümüş, Ağ Mirvari.', cleaning: 'Yalnız quru yumşaq parça ilə təmizləyin.' },
      { id: 'malachite', name: 'Malaxit (Təbii)', category: 'gemstone', colorGroup: 'green', basePrice: 2.7, inStock: true, color1: '#10b981', color2: '#043b29', pattern: 'banded', energyTag: 'Transformasiya & Ürək Sağlamlığı', incompatibleWith: [], zodiacs: ['Buğa', 'Tərəzi', 'Əqrəb', 'Oğlaq'], origin: 'Konqo (Katanga) və Ural dağlarının mis yataqlarından çıxarılır.', benefits: 'Mənfi enerjini özünə çəkir, ürək ağrılarını və revmatizmi yüngülləşdirir.', contraindications: 'Dərin depressiya dövründə olanlar fasilə ilə taxmalıdır.', pairings: 'Uyğundur: Çəhrayı Kvars, Qızılı detallar.', cleaning: 'Suya həssasdır; quru parça və Dağ Bülluru üzərində təmizləyin.' },
      { id: 'black-onyx', name: 'Qara Oniks (Aqata)', category: 'gemstone', colorGroup: 'black', basePrice: 1.6, inStock: true, color1: '#2d3138', color2: '#090a0d', pattern: 'marble', energyTag: 'Güclü Qoruma & İradə', incompatibleWith: [], zodiacs: ['Oğlaq', 'Şir', 'Əqrəb', 'Qoç'], origin: 'Braziliya, Hindistan və Madaqaskardan çıxarılır.', benefits: 'Güclü qoruyucu qalxan daşıdır; stressi azaldır, iradəni möhkəmləndirir.', contraindications: 'Uzun müddət fasiləsiz taxıldıqda ciddiyyət hissi yarada bilər.', pairings: 'Uyğundur: Pələng Gözü, Hematit, Ağ Mirvari.', cleaning: 'Axar soyuq su altında yuyun.' },
      { id: 'green-aventurine', name: 'Yaşıl Aventurin', category: 'gemstone', colorGroup: 'green', basePrice: 1.6, inStock: true, color1: '#34d399', color2: '#135e44', pattern: 'sparkle', energyTag: 'Şans & Yeni Fürsətlər', incompatibleWith: [], zodiacs: ['Buğa', 'Qız', 'Tərəzi', 'Xərçəng'], origin: 'Hindistan və Braziliyada xrom-fuksit parıltılı kvarsit daşı.', benefits: '"Şans və fürsət daşı": yeni işlərdə uğur və ürək sağlamlığı gətirir.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Sitrin, Çəhrayı Kvars, Ağ Mirvari.', cleaning: 'İlıq su ilə yuyub günəş işığında qurudun.' },
      { id: 'red-jasper', name: 'Qırmızı Yəşəm (Jasper)', category: 'gemstone', colorGroup: 'pink', basePrice: 1.7, inStock: true, color1: '#dc2626', color2: '#5e1111', pattern: 'marble', energyTag: 'Həyat Enerjisi & Dözümlülük', incompatibleWith: [], zodiacs: ['Qoç', 'Əqrəb', 'Şir', 'Oğlaq'], origin: 'Hindistan, Cənubi Afrika və Rusiyadan çıxarılır.', benefits: 'Fiziki dözümlülük, qan dövranı və həyat enerjisi verir.', contraindications: 'Yüksək qan təzyiqi zamanı az istifadə olunmalıdır.', pairings: 'Uyğundur: Qara Oniks, Karneol, Hematit.', cleaning: 'Axar su altında yuyun.' },
      { id: 'moonstone', name: 'Ay Daşı (Adular)', category: 'gemstone', colorGroup: 'white', basePrice: 2.6, inStock: true, color1: '#e2ecfa', color2: '#7a94b8', pattern: 'pearl', energyTag: 'Qadın Harmoniyası & İntuisiya', incompatibleWith: [], zodiacs: ['Xərçəng', 'Balıqlar', 'Tərəzi', 'Əqrəb'], origin: 'Şri-Lanka və Hindistanın qədim mədənlərindən çıxarılır.', benefits: 'Qadın hormon balansı, intuisiya və emosional sakitlik bəxş edir.', contraindications: 'Dolunay gecələrində həssas insanlarda yuxusuzluq yarada bilər.', pairings: 'Uyğundur: Ağ Mirvari, Labradorit, Çəhrayı Kvars.', cleaning: 'Dolunay gecəsi ay işığı altında saxlayın.' },
      { id: 'sunstone', name: 'Günəş Daşı', category: 'gemstone', colorGroup: 'gold', basePrice: 2.4, inStock: true, color1: '#fb923c', color2: '#9a3412', pattern: 'sparkle', energyTag: 'Nikbinlik & Liderlik', incompatibleWith: [], zodiacs: ['Şir', 'Qoç', 'Tərəzi'], origin: 'Norveç, Hindistan və Oreqon (ABŞ) yataqlarından.', benefits: 'Depressiya və yorğunluğu aradan qaldırır, nikbinlik və liderlik verir.', contraindications: 'Yüksək təzyiqi olanlar ehtiyatla taxmalıdır.', pairings: 'Uyğundur: Ay Daşı, Sitrin, Qızılı Mirvari.', cleaning: 'Səhər günəşi altında 30 dəqiqə saxlayın.' },
      { id: 'labradorite', name: 'Labradorit', category: 'gemstone', colorGroup: 'blue', basePrice: 2.5, inStock: true, color1: '#3b82f6', color2: '#1e293b', pattern: 'sparkle', energyTag: 'Aura Qoruması & Sezgi', incompatibleWith: [], zodiacs: ['Dolça', 'Əqrəb', 'Şir', 'Oxatan'], origin: 'Kanada (Labrador) və Madaqaskardan çıxarılır.', benefits: 'Auranı neqativ təsirlərdən qoruyur, intuisiyanı oyadır.', contraindications: 'Torpaqlayıcı daşlarla birlikdə taxmaq tövsiyə olunur.', pairings: 'Uyğundur: Ay Daşı, Qara Taiti Mirvarisi, 925 Gümüş.', cleaning: 'Ay işığı və ya adaçayı tüstüsü ilə təmizləyin.' },
      { id: 'garnet', name: 'Qranat (Nar Daşı)', category: 'gemstone', colorGroup: 'pink', basePrice: 2.3, inStock: true, color1: '#9f1239', color2: '#3b0714', pattern: 'crystal', energyTag: 'Ehtiras & Cəsarət', incompatibleWith: [], zodiacs: ['Qoç', 'Əqrəb', 'Oğlaq', 'Şir'], origin: 'Hindistan, Mozambik və Çexiya yataqlarından.', benefits: 'Ehtiras, sevgi enerjisi, qan dövranı və cəsarət gətirir.', contraindications: 'Çox sakit təbiətli insanları yora bilər.', pairings: 'Uyğundur: Dağ Bülluru, Qara Oniks, 585 Qızıl.', cleaning: 'Axar ilıq su ilə yuyub qurudun.' },
      { id: 'aquamarine', name: 'Akvamarin', category: 'gemstone', colorGroup: 'blue', basePrice: 3.1, inStock: true, color1: '#7dd3fc', color2: '#0369a1', pattern: 'crystal', energyTag: 'Sakitlik & Aydın Ünsiyyət', incompatibleWith: [], zodiacs: ['Balıqlar', 'Dolça', 'Əkizlər', 'Tərəzi'], origin: 'Braziliya, Pakistan və Madaqaskardan çıxarılır.', benefits: 'Sakitlik, ünsiyyət qorxusunun aradan qalxması və boğaz sağlamlığı üçün idealdır.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Ağ Mirvari, Ay Daşı, Mavi Topaz.', cleaning: 'Təmiz su ilə yuyun.' },
      { id: 'blue-topaz', name: 'Mavi Topaz', category: 'gemstone', colorGroup: 'blue', basePrice: 3.4, inStock: true, color1: '#38bdf8', color2: '#0284c7', pattern: 'crystal', energyTag: 'Zehni Aydınlıq & Yaradıcılıq', incompatibleWith: [], zodiacs: ['Oxatan', 'Dolça', 'Əkizlər', 'Qız'], origin: 'Braziliya, Şri-Lanka və Rusiyadan əldə edilir.', benefits: 'Zehni aydınlıq, konsentrasiya və yaradıcılıq gətirir.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Akoya Mirvarisi, Dağ Bülluru, 925 Gümüş.', cleaning: 'İlıq sabunlu su ilə təmizləyin.' },
      { id: 'peridot', name: 'Peridot (Xrizolit)', category: 'gemstone', colorGroup: 'green', basePrice: 2.8, inStock: true, color1: '#a3e635', color2: '#3f6212', pattern: 'crystal', energyTag: 'Yenilənmə & Pozitivlik', incompatibleWith: [], zodiacs: ['Qız', 'Şir', 'Tərəzi', 'Əkizlər'], origin: 'Misir, Pakistan və ABŞ-dan çıxarılır.', benefits: 'Qısqanclığı azaldır, qaraciyər və həzm sistemini dəstəkləyir.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Sitrin, Ağ Mirvari, 585 Qızıl.', cleaning: 'İlıq su ilə yuyun.' },
      { id: 'rhodonite', name: 'Rodonit', category: 'gemstone', colorGroup: 'pink', basePrice: 1.9, inStock: true, color1: '#f472b6', color2: '#3f1d2e', pattern: 'marble', energyTag: 'Emosional Tarazlıq', incompatibleWith: [], zodiacs: ['Buğa', 'Tərəzi', 'Qoç'], origin: 'Rusiya (Ural), Avstraliya və Braziliyadan.', benefits: 'Emosional yaraları sağaldır, gizli istedadları üzə çıxarır.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Çəhrayı Kvars, Çəhrayı Mirvari.', cleaning: 'Axar su ilə yuyub ay işığında saxlayın.' },
      { id: 'sodalite', name: 'Sodalit', category: 'gemstone', colorGroup: 'blue', basePrice: 1.7, inStock: true, color1: '#2563eb', color2: '#172554', pattern: 'marble', energyTag: 'Məntiq & Sakitlik', incompatibleWith: [], zodiacs: ['Oxatan', 'Qız', 'Dolça'], origin: 'Braziliya, Kanada və Namibiyadan çıxarılır.', benefits: 'Məntiq, obyektiv düşüncə və panik atakların sakitləşməsi üçün faydalıdır.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Lapis Lazuli, Dağ Bülluru, Ağ Mirvari.', cleaning: 'Axar su altında yuyun.' },
      { id: 'chalcedony', name: 'Mavi Kalsedon', category: 'gemstone', colorGroup: 'blue', basePrice: 2.0, inStock: true, color1: '#bae6fd', color2: '#64748b', pattern: 'pearl', energyTag: 'Diplomatiya & Yumşaqlıq', incompatibleWith: [], zodiacs: ['Xərçəng', 'Əkizlər', 'Oxatan'], origin: 'Türkiyə (Anadolu), Namibiya və Braziliyadan.', benefits: 'Natiqlik və diplomatiya daşıdır; əsəb gərginliyini azaldır.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Akvamarin, Ağ Mirvari, Ay Daşı.', cleaning: 'İlıq su ilə yuyun.' },
      { id: 'carnelian', name: 'Karneol (Qırmızı Əqiq)', category: 'gemstone', colorGroup: 'gold', basePrice: 1.7, inStock: true, color1: '#ea580c', color2: '#7c2d12', pattern: 'crystal', energyTag: 'Motivasiya & Yaradıcılıq', incompatibleWith: ['amethyst'], zodiacs: ['Qoç', 'Şir', 'Qız', 'Əkizlər'], origin: 'Hindistan, Braziliya və Yəməndən çıxarılır.', benefits: 'Motivasiya, yaradıcılıq, cəsarət və həyat sevinci verir.', contraindications: 'Çox yüksək təzyiq zamanı fasilə verilməlidir.', pairings: 'Uyğundur: Sitrin, Qırmızı Yəşəm, Pələng Gözü.', cleaning: 'Axar su və səhər günəşi ilə təmizlənir.' },
      { id: 'snowflake-obsidian', name: 'Qar Dənəciyi Obsidiyanı', category: 'gemstone', colorGroup: 'black', basePrice: 1.6, inStock: true, color1: '#334155', color2: '#090d16', pattern: 'marble', energyTag: 'Zehni Təmizlik & Qoruma', incompatibleWith: [], zodiacs: ['Oğlaq', 'Əqrəb', 'Qız'], origin: 'Meksika və ABŞ-dan çıxarılır.', benefits: 'Zehni təmizlik, neqativ düşüncələrdən azad olma və qorunma verir.', contraindications: 'Yoxdur.', pairings: 'Uyğundur: Dağ Bülluru, Hematit, Ağ Mirvari.', cleaning: 'Axar su və adaçayı tüstüsü ilə təmizləyin.' },
      { id: 'hematite', name: 'Hematit', category: 'gemstone', colorGroup: 'black', basePrice: 1.5, inStock: true, color1: '#94a3b8', color2: '#1e293b', pattern: 'pearl', energyTag: 'Torpaqlanma & Diqqət', incompatibleWith: [], zodiacs: ['Qoç', 'Oğlaq', 'Əqrəb'], origin: 'Braziliya və İngiltərədən çıxarılır.', benefits: 'Güclü torpaqlanma, diqqət toplama və qan dövranı dəstəyi.', contraindications: 'Kardiostimulyator olan şəxslər maqnitli hematit taxmamalıdır.', pairings: 'Uyğundur: Qara Oniks, Pələng Gözü.', cleaning: 'Quru parça ilə silin.' },
      { id: 'amazonite', name: 'Amazonit', category: 'gemstone', colorGroup: 'green', basePrice: 2.0, inStock: true, color1: '#5eead4', color2: '#115e59', pattern: 'marble', energyTag: 'Sinir Sakitliyi & Ümid', incompatibleWith: [], zodiacs: ['Qız', 'Dolça', 'Balıqlar', 'Tərəzi'], origin: 'Braziliya, Rusiya və Efiopiyadan.', benefits: 'Sinir sistemini sakitləşdirir, ümid və səmimiyyət gətirir.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Ağ Mirvari, Çəhrayı Kvars, Akvamarin.', cleaning: 'İlıq su ilə yuyub ay işığında enerji yığın.' },
      { id: 'charoite', name: 'Çaroit (Sibir Daşı)', category: 'gemstone', colorGroup: 'purple', basePrice: 3.6, inStock: true, color1: '#a855f7', color2: '#3b0764', pattern: 'marble', energyTag: 'Dərin Yuxu & Rahatlıq', incompatibleWith: [], zodiacs: ['Əqrəb', 'Oxatan', 'Balıqlar', 'Dolça'], origin: 'Rusiyanın Saxa (Yakutiya) bölgəsindən çıxarılan nadir mineral.', benefits: 'Qorxu və narahatlığı aradan qaldırır, dərin yuxu bəxş edir.', contraindications: 'Əks-göstərişi yoxdur.', pairings: 'Uyğundur: Ametist, Lavanda Mirvari, Dağ Bülluru.', cleaning: 'Yumşaq nəm parça ilə silin.' },
      { id: 'pyrite', name: 'Pirita (Bolluq Daşı)', category: 'gemstone', colorGroup: 'gold', basePrice: 2.1, inStock: true, color1: '#eab308', color2: '#713f12', pattern: 'sparkle', energyTag: 'Pul Maqniti & Biznes Uğuru', incompatibleWith: [], zodiacs: ['Şir', 'Qoç', 'Oğlaq'], origin: 'Peru, İspaniya və Rusiyadan çıxarılır.', benefits: 'Pul maqniti, biznes uğuru və energetik qoruma təmin edir.', contraindications: 'Nəmdən qoruyun.', pairings: 'Uyğundur: Sitrin, Pələng Gözü, Qızılı Mirvari.', cleaning: 'Quru yumşaq fırça ilə təmizləyin.' },
      { id: 'pink-opal', name: 'And Çəhrayı Opalı', category: 'gemstone', colorGroup: 'pink', basePrice: 3.3, inStock: true, color1: '#fbcfe8', color2: '#be185d', pattern: 'pearl', energyTag: 'Romantik Harmoniya', incompatibleWith: [], zodiacs: ['Tərəzi', 'Xərçəng', 'Balıqlar'], origin: 'Perunun And dağlarından çıxarılan pastel çəhrayı opal.', benefits: 'Ürək sakitliyi, incəlik və romantik harmoniya gətirir.', contraindications: 'Çox isti mühitdə uzun saxlamayın.', pairings: 'Uyğundur: Çəhrayı Mirvari, Çəhrayı Kvars, Ay Daşı.', cleaning: 'Nəm yumşaq parça ilə silin.' },
      { id: 'charm-gold-rondelle', name: '585 Qızıl Ara Halqa (Rondelle)', category: 'charm', colorGroup: 'gold', basePrice: 8.5, inStock: true, color1: '#f5d78e', color2: '#9c7830', pattern: 'pearl', energyTag: '585 Qızıl Parıltısı', incompatibleWith: [], zodiacs: ['Bütün Bürclər'], origin: '585 əyarlı (14K) təmiz qızıldan hazırlanmış zərif ara detal.', benefits: 'Mirvari və daşların arasında lüks keçid və parıltı yaradır.', contraindications: 'Yoxdur.', pairings: 'Bütün mirvari və daşlarla uyğundur.', cleaning: 'Yumşaq zərgərlik parçası ilə silin.' },
      { id: 'charm-silver-rondelle', name: '925 İtalyan Gümüşü Ara Detal', category: 'charm', colorGroup: 'white', basePrice: 3.0, inStock: true, color1: '#f1f5f9', color2: '#64748b', pattern: 'pearl', energyTag: '925 Gümüş Zərifliyi', incompatibleWith: [], zodiacs: ['Bütün Bürclər'], origin: '925 əyarlı rodium örtüklü İtalyan gümüşü.', benefits: 'Qaralmaya davamlıdır, soyuq tonlu daşlara zəriflik qatır.', contraindications: 'Yoxdur.', pairings: 'Bütün daşlarla uyğundur.', cleaning: 'Gümüş təmizləyici salfet ilə silin.' },
      { id: 'charm-clover', name: 'Qızılı Yonca Çarmı (Uğur)', category: 'charm', colorGroup: 'gold', basePrice: 5.5, inStock: true, color1: '#edd085', color2: '#8a6824', pattern: 'sparkle', energyTag: 'Uğur & Bərəkət Simvolu', incompatibleWith: [], zodiacs: ['Bütün Bürclər'], origin: '18K qızıl örtüklü paslanmaz zərgərlik poladı.', benefits: 'Dörd yarpaqlı yonca — uğur, sevgi, sağlamlıq və bərəkət simvolu.', contraindications: 'Yoxdur.', pairings: 'Mirvari, Malaxit, Qara Oniks və Çəhrayı Kvars ilə əla görünür.', cleaning: 'Quru yumşaq parça ilə silin.' },
      { id: 'charm-evil-eye', name: 'Mina Göz Muncuğu Çarmı', category: 'charm', colorGroup: 'blue', basePrice: 4.5, inStock: true, color1: '#38bdf8', color2: '#1e3a8a', pattern: 'pearl', energyTag: 'Bədnəzərdən Qoruma', incompatibleWith: [], zodiacs: ['Bütün Bürclər'], origin: 'Qızıl örtüklü çərçivədə əl işi mina göz muncuğu.', benefits: 'Bədnəzərdən və mənfi enerjidən qoruyucu klassik talisman.', contraindications: 'Yoxdur.', pairings: 'Ağ Mirvari, Firuzə və Lapis Lazuli ilə idealdır.', cleaning: 'Nəm parça ilə silin.' }
    ];

    const DEFAULT_CLASPS = [
      { id: 'elastic', name: 'Başlıqsız (Sadəcə Elastik Rezin)', price: 0, metalColor: null },
      { id: 'steel-gold', name: 'Paslanmaz Polad Kilid (Qızılı)', price: 4, metalColor: '#d4b475' },
      { id: 'steel-silver', name: 'Paslanmaz Polad Kilid (Gümüşü)', price: 4, metalColor: '#cbd5e1' },
      { id: 'silver-925', name: '925 Əyyar İtalyan Gümüşü Kilid', price: 12, metalColor: '#e2e8f0' },
      { id: 'vermeil-18k', name: 'Qızıl Örtüklü Gümüş Kilid (18K)', price: 18, metalColor: '#e5c173' },
      { id: 'gold-585', name: '585 Əyyar Qızıl Kilid (14K)', price: 65, metalColor: '#f5d076' },
      { id: 'magnetic-gold', name: 'Maqnitli Zərgərlik Kilidi', price: 7, metalColor: '#d4b475' }
    ];

    const DEFAULT_GIFT_BOXES = [
      { id: 'box-standard', name: 'Minimalist Hədiyyə Qutusu & Məxmər Kisə', price: 0 },
      { id: 'box-luxury', name: 'Lüks Məxmər Hədiyyə Dəsti + Sertifikat Pasportu', price: 8 },
      { id: 'box-led', name: 'VIP İşıqlı (LED) Kral Göy Mücrü + Sertifikat', price: 15 }
    ];

    const DEFAULT_COLLECTION = [
      { id: 'col-1', title: 'Kraliça Mirvari Boyunbağı & Qolbaq Dəsti', price: 115, setType: 'Dəst', series: 'Mirvari', desc: '8mm AAA sinif Ağ Şirin Su Mirvarisi, 925 İtalyan gümüşü kilid və sertifikatlı hədiyyə qutusu.', stones: ['pearl-white-aaa', 'charm-silver-rondelle'], image: '' },
      { id: 'col-2', title: 'Taiti Qara Mirvari & 585 Qızıl Qolbaq', price: 145, setType: 'Tək', series: 'Mirvari', desc: 'Nadir Taiti dəniz mirvarisi və 585 əyarlı qızıl ara halqa ilə hazırlanmış unikal qolbaq.', stones: ['pearl-tahiti', 'charm-gold-rondelle'], image: '' },
      { id: 'col-3', title: 'Bolluq & Enerji Dəsti (Sitrin + Pələng Gözü)', price: 68, setType: 'Dəst', series: 'Daş', desc: 'Təbii Braziliya Sitrini və Cənubi Afrika Pələng Gözü daşlarından ibarət cüt qolbaq dəsti.', stones: ['citrine', 'tiger-eye', 'pyrite'], image: '' },
      { id: 'col-4', title: 'Sevgi Harmoniyası Çəhrayı Kvars & Mirvari', price: 54, setType: 'Tək', series: 'Mirvari', desc: 'Çəhrayı Şirin Su Mirvarisi və təbii Madaqaskar Çəhrayı Kvarsı birləşməsi.', stones: ['rose-quartz', 'pearl-pink'], image: '' },
      { id: 'col-5', title: 'Gecə Səması Lapis Lazuli & Qızıl Yonca Dəst', price: 89, setType: 'Dəst', series: 'Daş', desc: 'Əfqanıstan Lapis Lazuli daşları və qızılı yonca çarmı ilə boyunbağı + qolbaq dəsti.', stones: ['lapis-lazuli', 'charm-clover'], image: '' },
      { id: 'col-6', title: 'Ay İşığı & Akvamarin Zərif Qolbaq', price: 62, setType: 'Tək', series: 'Mirvari', desc: 'Şri-Lanka Ay Daşı, təbii Akvamarin və Keşi mirvarisindən əl işi qolbaq.', stones: ['moonstone', 'aquamarine', 'pearl-keshi'], image: '' }
    ];

    const ZODIAC_SIGNS = [
      { id: 'aries', name: 'Qoç', symbol: '♈', dates: '21 Mart – 19 Aprel', element: 'Od', planet: 'Mars', desc: 'Enerjili, lider və cəsur Qoç bürcü üçün həyat enerjisini balanslayan daşlar.', stoneIds: ['garnet', 'carnelian', 'red-jasper', 'rock-crystal'] },
      { id: 'taurus', name: 'Buğa', symbol: '♉', dates: '20 Aprel – 20 May', element: 'Torpaq', planet: 'Venera', desc: 'Estetikaya, sabitliyə və təbiətə bağlı Buğa bürcü üçün sevgi və bolluq daşları.', stoneIds: ['rose-quartz', 'malachite', 'green-aventurine', 'pearl-pink'] },
      { id: 'gemini', name: 'Əkizlər', symbol: '♊', dates: '21 May – 20 İyun', element: 'Hava', planet: 'Merkuri', desc: 'Ünsiyyətcil və zəkalı Əkizlər bürcü üçün zehni aydınlıq və harmoniya daşları.', stoneIds: ['citrine', 'tiger-eye', 'aquamarine', 'pearl-baroque'] },
      { id: 'cancer', name: 'Xərçəng', symbol: '♋', dates: '21 İyun – 22 İyul', element: 'Su', planet: 'Ay', desc: 'Həssas və intuitiv Xərçəng bürcünün əsas talismanı təbii mirvari və ay daşıdır.', stoneIds: ['pearl-white-aaa', 'moonstone', 'chalcedony', 'rose-quartz'] },
      { id: 'leo', name: 'Şir', symbol: '♌', dates: '23 İyul – 22 Avqust', element: 'Od', planet: 'Günəş', desc: 'Parlaq və xarizmatik Şir bürcü üçün günəş enerjili qızılı daşlar və mirvarilər.', stoneIds: ['sunstone', 'citrine', 'pearl-golden-south', 'tiger-eye'] },
      { id: 'virgo', name: 'Qız', symbol: '♍', dates: '23 Avqust – 22 Sentyabr', element: 'Torpaq', planet: 'Merkuri', desc: 'Dəqiq və zərif Qız bürcü üçün sakitlik və sağlamlıq verən daşlar.', stoneIds: ['peridot', 'amazonite', 'green-aventurine', 'sodalite'] },
      { id: 'libra', name: 'Tərəzi', symbol: '♎', dates: '23 Sentyabr – 22 Oktyabr', element: 'Hava', planet: 'Venera', desc: 'Gözəllik və sevgi aşiqi Tərəzi bürcü üçün çəhrayı və mavi harmonik daşlar.', stoneIds: ['pink-opal', 'rose-quartz', 'lapis-lazuli', 'pearl-akoya'] },
      { id: 'scorpio', name: 'Əqrəb', symbol: '♏', dates: '23 Oktyabr – 21 Noyabr', element: 'Su', planet: 'Pluton', desc: 'Güclü və dərin intuisiyalı Əqrəb bürcü üçün qoruyucu daşlar.', stoneIds: ['pearl-tahiti', 'garnet', 'labradorite', 'black-onyx'] },
      { id: 'sagittarius', name: 'Oxatan', symbol: '♐', dates: '22 Noyabr – 21 Dekabr', element: 'Od', planet: 'Yupiter', desc: 'Azadlıqsevər və optimist Oxatan bürcü üçün uğur və hikmət daşları.', stoneIds: ['turquoise', 'lapis-lazuli', 'blue-topaz', 'amethyst'] },
      { id: 'capricorn', name: 'Oğlaq', symbol: '♑', dates: '22 Dekabr – 19 Yanvar', element: 'Torpaq', planet: 'Saturn', desc: 'Məqsədyönlü Oğlaq bürcü üçün karyera və qorunma daşları.', stoneIds: ['black-onyx', 'hematite', 'rock-crystal', 'pearl-tahiti'] },
      { id: 'aquarius', name: 'Dolça', symbol: '♒', dates: '20 Yanvar – 18 Fevral', element: 'Hava', planet: 'Uran', desc: 'Yenilikçi və yaradıcı Dolça bürcü üçün intuisiya və ilham daşları.', stoneIds: ['amethyst', 'labradorite', 'aquamarine', 'pearl-lavender'] },
      { id: 'pisces', name: 'Balıqlar', symbol: '♓', dates: '19 Fevral – 20 Mart', element: 'Su', planet: 'Neptun', desc: 'Romantik Balıqlar bürcü üçün dəniz və su enerjili mirvari və daşlar.', stoneIds: ['aquamarine', 'pearl-white-aaa', 'amethyst', 'moonstone'] }
    ];

    function getUpcomingIsoDate(daysAhead) {
      const d = new Date();
      d.setDate(d.getDate() + daysAhead);
      return d.toISOString().slice(0, 10);
    }

    const DEFAULT_COMMUNITY_USERS = [
      {
        id: 'demo-usr-1',
        name: 'Nigar Əliyeva',
        phone: '+994 50 512 44 10',
        email: 'nigar@example.com',
        zodiacId: 'cancer',
        password: 'demo',
        avatarDataUrl: '',
        bio: 'Təbii mirvari, dəniz enerjisi və zərif klassik zinət əşyalarının pərəstişkarı.',
        occasionType: 'Ad günü',
        occasionDate: getUpcomingIsoDate(9),
        occasionTitle: 'Ad Günü Sürprizim',
        isPublic: true,
        selectedGift: {
          source: 'collection',
          itemId: 'col-1',
          title: 'Kraliça Mirvari Boyunbağı & Qolbaq Dəsti',
          price: 115,
          summary: '8mm AAA Ağ Mirvari & 925 Gümüş Dəst',
          stones: ['pearl-white-aaa', 'charm-silver-rondelle']
        },
        giftReservation: null,
        savedDesigns: [],
        orders: []
      },
      {
        id: 'demo-usr-2',
        name: 'Fidan Rəhimli',
        phone: '+994 55 819 20 33',
        email: 'fidan@example.com',
        zodiacId: 'libra',
        password: 'demo',
        avatarDataUrl: '',
        bio: 'Çəhrayı kvars və barokko mirvarilərlə özəl günlər üçün fərdi dizaynlar yığmağı sevirəm.',
        occasionType: 'İldönümü',
        occasionDate: getUpcomingIsoDate(18),
        occasionTitle: '5 İllik İldönümü',
        isPublic: true,
        selectedGift: {
          source: 'collection',
          itemId: 'col-4',
          title: 'Sevgi Harmoniyası Çəhrayı Kvars & Mirvari',
          price: 54,
          summary: 'Çəhrayı Kvars & Şirin Su Mirvarisi',
          stones: ['rose-quartz', 'pearl-pink']
        },
        giftReservation: null,
        savedDesigns: [],
        orders: []
      },
      {
        id: 'demo-usr-3',
        name: 'Ləman Hüseynova',
        phone: '+994 70 309 77 81',
        email: 'leman@example.com',
        zodiacId: 'leo',
        password: 'demo',
        avatarDataUrl: '',
        bio: 'Günəş enerjisi verən sitrin və qızılı mirvari kombinasiyaları ilə yeni mərhələmə başlayıram.',
        occasionType: 'Məzuniyyət / Uğur',
        occasionDate: getUpcomingIsoDate(27),
        occasionTitle: 'Magistr Məzuniyyəti',
        isPublic: true,
        selectedGift: {
          source: 'collection',
          itemId: 'col-3',
          title: 'Bolluq & Enerji Dəsti (Sitrin + Pələng Gözü)',
          price: 68,
          summary: 'Sitrin, Pələng Gözü & Pirita Dəsti',
          stones: ['citrine', 'tiger-eye', 'pyrite']
        },
        giftReservation: null,
        savedDesigns: [],
        orders: []
      }
    ];

    const STORAGE_KEY = 'miravari_haute_persistent_v5';
    const loadedImageCache = {};
    const proceduralTextureCache = {};

    let state = {
      adminPassword: 'miravari2026',
      isAdminAuthenticated: false,
      fontPresetId: 'classic',
      brand: {
        name: 'MIRAVARI',
        sub: 'JEWELLERY & PEARLS',
        logoDataUrl: '',
        whatsapp: '994998325060',
        address: 'Bakı şəhəri, Nəsimi rayonu, 28 May küçəsi',
        hours: 'Hər gün: 10:00 – 21:00',
        instagram: 'https://instagram.com',
        tiktok: 'https://tiktok.com',
        youtube: 'https://youtube.com',
        aboutText: 'MIRAVARI — təbiətin ən nadir mirvarilərini və sertifikatlı təbii daşlarını yüksək zərgərlik sənəti ilə birləşdirən Haute Joaillerie atelyesidir.\n\nHər bir biləklik və boyunbağı sizin bilək ölçünüzə, bürcünüzə və zövqünüzə uyğun olaraq 585 əyarlı qızıl, 925 əyarlı İtalyan gümüşü və ya elastik zərgərlik ipi üzərində əl işi ilə hazırlanır.'
      },
      theme: {
        preset: 'ivory',
        label: 'Fil Dişi Atelye',
        isDark: false,
        bgPrimary: '#faf7f2',
        bgSecondary: '#f2ece1',
        bgCard: '#ffffff',
        accentGold: '#c8a45d',
        accentGoldLight: '#e5c886',
        accentGoldDark: '#8f6e2d',
        textPrimary: '#141c2b',
        textMuted: '#586375',
        surfaceSubtle: 'rgba(15, 25, 43, 0.045)'
      },
      stones: JSON.parse(JSON.stringify(DEFAULT_STONES)),
      clasps: JSON.parse(JSON.stringify(DEFAULT_CLASPS)),
      giftBoxes: JSON.parse(JSON.stringify(DEFAULT_GIFT_BOXES)),
      collection: JSON.parse(JSON.stringify(DEFAULT_COLLECTION)),
      users: JSON.parse(JSON.stringify(DEFAULT_COMMUNITY_USERS)),
      currentUserId: null,
      cart: [],
      cloud: { apiKey: '', binId: '' },

      jewelryType: 'bracelet',
      lengthCm: 17,
      beadMm: 8,
      claspId: 'elastic',
      giftBoxId: 'box-standard',
      giftNote: '',
      selectedStoneId: 'pearl-white-aaa',
      paletteCategory: 'all',
      paletteColor: 'all',
      collectionFilter: 'all',
      activeZodiacId: 'cancer',
      slots: [],
      activeSlotIndex: 0,
      draggedSlotIndex: null,
      history: [],
      redoStack: []
    };

    function togglePasswordVisibility(inputId, btn) {
      const input = document.getElementById(inputId);
      if (!input) return;
      const isHidden = input.type === 'password';
      input.type = isHidden ? 'text' : 'password';
      if (btn) btn.textContent = isHidden ? '🙈' : '👁️';
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY) || localStorage.getItem('miravari_haute_persistent_v4');
        if (raw) {
          const parsed = JSON.parse(raw);
          state = {
            ...state,
            ...parsed,
            isAdminAuthenticated: sessionStorage.getItem('miravari_admin_auth') === '1',
            brand: { ...state.brand, ...(parsed.brand || {}) },
            theme: { ...state.theme, ...(parsed.theme || {}) },
            users: Array.isArray(parsed.users) && parsed.users.length > 0 ? parsed.users : JSON.parse(JSON.stringify(DEFAULT_COMMUNITY_USERS))
          };
        }
      } catch (e) {
        console.warn(e);
      }
      preloadAllStoneImages();
      recalculateSlots(true);
    }

    function saveState() {
      try {
        const toSave = {
          adminPassword: state.adminPassword,
          fontPresetId: state.fontPresetId,
          brand: state.brand,
          theme: state.theme,
          stones: state.stones,
          clasps: state.clasps,
          giftBoxes: state.giftBoxes,
          collection: state.collection,
          users: state.users,
          currentUserId: state.currentUserId,
          cart: state.cart,
          cloud: state.cloud
        };
        localStorage.setItem(STORAGE_KEY, JSON.stringify(toSave));
      } catch (e) {
        showToast('Yaddaş doludur, şəkil ölçüsünü kiçildin.', 'error');
      }
    }

    function compressUploadedImage(file, maxDim = 256, callback) {
      const reader = new FileReader();
      reader.onload = function (e) {
        const img = new Image();
        img.onload = function () {
          const canvas = document.createElement('canvas');
          let w = img.width, h = img.height;
          if (w > maxDim || h > maxDim) {
            if (w > h) { h = Math.round((h * maxDim) / w); w = maxDim; }
            else { w = Math.round((w * maxDim) / h); h = maxDim; }
          }
          canvas.width = w;
          canvas.height = h;
          canvas.getContext('2d').drawImage(img, 0, 0, w, h);
          callback(canvas.toDataURL('image/png', 0.88));
        };
        img.src = e.target.result;
      };
      reader.readAsDataURL(file);
    }

    // High-Detail Procedural Macro Mineral & Pearl Texture Generator
    function getProceduralStoneTexture(stone) {
      if (stone.customImage) return stone.customImage;
      if (proceduralTextureCache[stone.id]) return proceduralTextureCache[stone.id];

      const size = 160;
      const canvas = document.createElement('canvas');
      canvas.width = size;
      canvas.height = size;
      const ctx = canvas.getContext('2d');
      const cx = size / 2, cy = size / 2, r = size * 0.48;

      let seed = 0;
      for (let i = 0; i < stone.id.length; i++) seed = (seed * 31 + stone.id.charCodeAt(i)) % 9973;
      const rand = () => { seed = (seed * 16807) % 2147483647; return (seed - 1) / 2147483646; };

      ctx.save();
      ctx.beginPath();
      ctx.arc(cx, cy, r, 0, Math.PI * 2);
      ctx.clip();

      if (stone.id === 'charm-evil-eye') {
        const g = ctx.createRadialGradient(cx - 12, cy - 12, 4, cx, cy, r);
        g.addColorStop(0, '#3b82f6');
        g.addColorStop(0.75, '#1e3a8a');
        g.addColorStop(0.92, '#d4b475');
        g.addColorStop(1, '#785616');
        ctx.fillStyle = g;
        ctx.fillRect(0, 0, size, size);

        ctx.fillStyle = '#f8fafc';
        ctx.beginPath(); ctx.arc(cx, cy, r * 0.62, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = '#0ea5e9';
        ctx.beginPath(); ctx.arc(cx, cy, r * 0.40, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = '#090d16';
        ctx.beginPath(); ctx.arc(cx, cy, r * 0.20, 0, Math.PI * 2); ctx.fill();
        ctx.fillStyle = 'rgba(255,255,255,0.85)';
        ctx.beginPath(); ctx.ellipse(cx - 16, cy - 18, 14, 7, -0.5, 0, Math.PI * 2); ctx.fill();
        ctx.restore();
        const url = canvas.toDataURL('image/png');
        proceduralTextureCache[stone.id] = url;
        return url;
      }

      if (stone.category === 'charm') {
        const mGrad = ctx.createLinearGradient(0, 0, size, size);
        mGrad.addColorStop(0, '#fff7dc');
        mGrad.addColorStop(0.28, stone.color1);
        mGrad.addColorStop(0.55, '#ffffff');
        mGrad.addColorStop(0.78, stone.color2);
        mGrad.addColorStop(1, '#2b210e');
        ctx.fillStyle = mGrad;
        ctx.fillRect(0, 0, size, size);

        ctx.strokeStyle = 'rgba(255,255,255,0.65)';
        ctx.lineWidth = 3;
        ctx.beginPath(); ctx.arc(cx, cy, r * 0.72, 0, Math.PI * 2); ctx.stroke();

        if (stone.id === 'charm-clover') {
          ctx.fillStyle = 'rgba(255,250,235,0.88)';
          const offsets = [[-16, -16], [16, -16], [-16, 16], [16, 16]];
          offsets.forEach(([ox, oy]) => {
            ctx.beginPath(); ctx.arc(cx + ox, cy + oy, 16, 0, Math.PI * 2); ctx.fill();
          });
        } else {
          ctx.strokeStyle = 'rgba(0,0,0,0.22)';
          ctx.lineWidth = 2;
          for (let a = 0; a < Math.PI * 2; a += Math.PI / 6) {
            ctx.beginPath();
            ctx.moveTo(cx + Math.cos(a) * r * 0.45, cy + Math.sin(a) * r * 0.45);
            ctx.lineTo(cx + Math.cos(a) * r, cy + Math.sin(a) * r);
            ctx.stroke();
          }
        }
        ctx.restore();
        const url = canvas.toDataURL('image/png');
        proceduralTextureCache[stone.id] = url;
        return url;
      }

      const baseGrad = ctx.createRadialGradient(cx - r * 0.34, cy - r * 0.36, r * 0.05, cx, cy, r);
      if (stone.pattern === 'pearl') {
        baseGrad.addColorStop(0, '#ffffff');
        baseGrad.addColorStop(0.22, stone.color1);
        baseGrad.addColorStop(0.66, stone.color2);
        baseGrad.addColorStop(0.88, '#262932');
        baseGrad.addColorStop(1, stone.color1);
        ctx.fillStyle = baseGrad;
        ctx.fillRect(0, 0, size, size);

        const orient = ctx.createRadialGradient(cx + r * 0.2, cy + r * 0.25, 5, cx, cy, r * 0.9);
        orient.addColorStop(0, 'rgba(255, 224, 238, 0.22)');
        orient.addColorStop(0.5, 'rgba(210, 248, 238, 0.14)');
        orient.addColorStop(1, 'rgba(255, 255, 255, 0)');
        ctx.fillStyle = orient;
        ctx.fillRect(0, 0, size, size);

        ctx.strokeStyle = 'rgba(255,255,255,0.16)';
        ctx.lineWidth = 1.5;
        for (let k = 0; k < 4; k++) {
          ctx.beginPath();
          ctx.ellipse(cx, cy - 10 + k * 14, r * 0.85, r * 0.22, 0.15, 0, Math.PI);
          ctx.stroke();
        }
      } else {
        baseGrad.addColorStop(0, 'rgba(255,255,255,0.85)');
        baseGrad.addColorStop(0.18, stone.color1);
        baseGrad.addColorStop(0.76, stone.color2);
        baseGrad.addColorStop(1, '#070a12');
        ctx.fillStyle = baseGrad;
        ctx.fillRect(0, 0, size, size);

        if (stone.pattern === 'crystal') {
          for (let i = 0; i < 14; i++) {
            ctx.strokeStyle = i % 2 === 0 ? 'rgba(255,255,255,0.24)' : 'rgba(10,15,30,0.22)';
            ctx.lineWidth = 1 + rand() * 1.8;
            ctx.beginPath();
            const x1 = cx + (rand() - 0.5) * r * 1.4;
            const y1 = cy + (rand() - 0.5) * r * 1.4;
            ctx.moveTo(x1, y1);
            ctx.lineTo(x1 + (rand() - 0.5) * 48, y1 + (rand() - 0.5) * 48);
            ctx.lineTo(x1 + (rand() - 0.5) * 55, y1 + (rand() - 0.5) * 55);
            ctx.stroke();
          }
          const innerGlow = ctx.createRadialGradient(cx + 14, cy + 18, 2, cx + 10, cy + 14, r * 0.65);
          innerGlow.addColorStop(0, 'rgba(255,255,255,0.34)');
          innerGlow.addColorStop(1, 'rgba(255,255,255,0)');
          ctx.fillStyle = innerGlow;
          ctx.fillRect(0, 0, size, size);
        } else if (stone.pattern === 'banded') {
          for (let i = -5; i <= 5; i++) {
            ctx.strokeStyle = i % 2 === 0 ? 'rgba(255, 235, 180, 0.34)' : 'rgba(10, 18, 12, 0.35)';
            ctx.lineWidth = 4 + rand() * 3;
            ctx.beginPath();
            ctx.moveTo(0, cy + i * 13);
            ctx.bezierCurveTo(size * 0.35, cy + i * 13 - 14, size * 0.65, cy + i * 13 + 14, size, cy + i * 13);
            ctx.stroke();
          }
        } else if (stone.pattern === 'marble') {
          for (let i = 0; i < 16; i++) {
            ctx.strokeStyle = stone.id === 'snowflake-obsidian'
              ? 'rgba(241, 245, 249, 0.55)'
              : 'rgba(20, 15, 10, 0.32)';
            ctx.lineWidth = stone.id === 'snowflake-obsidian' ? 3.5 : 1.4;
            ctx.beginPath();
            let px = rand() * size, py = rand() * size;
            ctx.moveTo(px, py);
            for (let s = 0; s < 4; s++) {
              px += (rand() - 0.5) * 45;
              py += (rand() - 0.5) * 45;
              ctx.lineTo(px, py);
            }
            ctx.stroke();
          }
        } else if (stone.pattern === 'sparkle') {
          const flash = ctx.createRadialGradient(cx + 10, cy + 8, 4, cx + 10, cy + 8, r * 0.65);
          flash.addColorStop(0, 'rgba(125, 211, 252, 0.42)');
          flash.addColorStop(1, 'rgba(125, 211, 252, 0)');
          ctx.fillStyle = flash;
          ctx.fillRect(0, 0, size, size);

          for (let i = 0; i < 28; i++) {
            const sx = cx + (rand() - 0.5) * r * 1.5;
            const sy = cy + (rand() - 0.5) * r * 1.5;
            ctx.fillStyle = stone.id === 'lapis-lazuli' || stone.id === 'pyrite'
              ? 'rgba(250, 214, 110, 0.85)'
              : 'rgba(255, 255, 255, 0.72)';
            ctx.beginPath();
            ctx.arc(sx, sy, 0.9 + rand() * 1.5, 0, Math.PI * 2);
            ctx.fill();
          }
        }
      }

      ctx.fillStyle = stone.pattern === 'pearl' ? 'rgba(255,255,255,0.92)' : 'rgba(255,255,255,0.78)';
      ctx.beginPath();
      ctx.ellipse(cx - r * 0.36, cy - r * 0.38, r * 0.25, r * 0.14, -0.68, 0, Math.PI * 2);
      ctx.fill();

      ctx.strokeStyle = 'rgba(255,255,255,0.28)';
      ctx.lineWidth = 2.5;
      ctx.beginPath();
      ctx.arc(cx, cy, r * 0.93, 0.2, 1.35);
      ctx.stroke();

      ctx.restore();

      const dataUrl = canvas.toDataURL('image/png');
      proceduralTextureCache[stone.id] = dataUrl;
      const img = new Image();
      img.src = dataUrl;
      loadedImageCache[stone.id] = img;
      return dataUrl;
    }

    function preloadAllStoneImages() {
      state.stones.forEach(s => {
        if (s.customImage) {
          if (!loadedImageCache[s.id]) {
            const img = new Image();
            img.src = s.customImage;
            loadedImageCache[s.id] = img;
          }
        } else {
          getProceduralStoneTexture(s);
        }
      });
    }

    function showToast(msg, type = 'success') {
      const container = document.getElementById('toast-container');
      const el = document.createElement('div');
      el.className = `px-4 py-3 rounded-2xl text-xs sm:text-sm font-semibold shadow-2xl border backdrop-blur-md transition-all duration-300 ${
        type === 'error'
          ? 'bg-red-950/95 text-red-100 border-red-400/50'
          : 'bg-[#0f192b]/95 text-[#edd39c] border-[#d4b475]/60'
      }`;
      el.textContent = msg;
      container.appendChild(el);
      setTimeout(() => { el.style.opacity = '0'; setTimeout(() => el.remove(), 300); }, 3000);
    }

    // Font & Theme Tone Switching
    function applyFontPreset(presetId, notify = false) {
      const preset = FONT_PRESETS[presetId] || FONT_PRESETS.classic;
      state.fontPresetId = preset.id;
      document.documentElement.style.setProperty('--font-heading', preset.heading);
      document.documentElement.style.setProperty('--font-body', preset.body);
      const admSel = document.getElementById('adm-font-select');
      if (admSel) admSel.value = preset.id;
      const admTag = document.getElementById('adm-active-font-tag');
      if (admTag) admTag.textContent = preset.label;
      saveState();
      if (notify) showToast(`Şrift yeniləndi və yadda saxlanıldı: ${preset.label} ✍️`);
    }

    function applyThemeVariables() {
      const r = document.documentElement;
      const t = state.theme;
      r.style.setProperty('--bg-primary', t.bgPrimary);
      r.style.setProperty('--bg-secondary', t.bgSecondary);
      r.style.setProperty('--bg-card', t.bgCard);
      r.style.setProperty('--accent-gold', t.accentGold);
      r.style.setProperty('--accent-gold-light', t.accentGoldLight);
      r.style.setProperty('--accent-gold-dark', t.accentGoldDark);
      r.style.setProperty('--text-primary', t.textPrimary);
      r.style.setProperty('--text-muted', t.textMuted);
      r.style.setProperty('--surface-subtle', t.surfaceSubtle || 'rgba(15, 25, 43, 0.05)');
      document.body.classList.toggle('dark-theme', !!t.isDark);
      const admThemeTag = document.getElementById('adm-active-theme-tag');
      if (admThemeTag) admThemeTag.textContent = t.label || 'Atelye Tonu';
    }

    function applyThemePreset(preset) {
      const presets = {
        ivory: { preset: 'ivory', label: 'Fil Dişi Atelye', isDark: false, bgPrimary: '#faf7f2', bgSecondary: '#f2ece1', bgCard: '#ffffff', accentGold: '#c8a45d', accentGoldLight: '#e5c886', accentGoldDark: '#8f6e2d', textPrimary: '#141c2b', textMuted: '#586375', surfaceSubtle: 'rgba(15, 25, 43, 0.045)' },
        navy: { preset: 'navy', label: 'Kral Göyü Gecə', isDark: true, bgPrimary: '#0f192b', bgSecondary: '#16243d', bgCard: '#1b2c4a', accentGold: '#d4b475', accentGoldLight: '#edd39c', accentGoldDark: '#9e7f43', textPrimary: '#f8f6f0', textMuted: '#b6c0d1', surfaceSubtle: 'rgba(255, 255, 255, 0.06)' },
        emerald: { preset: 'emerald', label: 'Zümrüd Məxmər', isDark: true, bgPrimary: '#0b1f1c', bgSecondary: '#112c27', bgCard: '#163832', accentGold: '#d8b979', accentGoldLight: '#f0d8a3', accentGoldDark: '#9c7e42', textPrimary: '#f7f6f0', textMuted: '#b4ccc6', surfaceSubtle: 'rgba(255, 255, 255, 0.06)' },
        rose: { preset: 'rose', label: 'Çəhrayı Mirvari', isDark: false, bgPrimary: '#fdf6f7', bgSecondary: '#f6eaec', bgCard: '#ffffff', accentGold: '#c28b6b', accentGoldLight: '#e5b89c', accentGoldDark: '#8a593d', textPrimary: '#24141b', textMuted: '#69525c', surfaceSubtle: 'rgba(36, 20, 27, 0.045)' }
      };
      if (presets[preset]) {
        state.theme = presets[preset];
        applyThemeVariables();
        saveState();
        syncAdminInputs();
        showToast(`Atelye tonu dəyişdirildi və yadda saxlanıldı: ${presets[preset].label} ✨`);
      }
    }

    function updateCustomThemeColors() {
      state.theme.bgPrimary = document.getElementById('adm-color-bg').value;
      state.theme.bgSecondary = state.theme.bgPrimary;
      state.theme.bgCard = document.getElementById('adm-color-card').value;
      state.theme.accentGold = document.getElementById('adm-color-gold').value;
      state.theme.label = 'Xüsusi Ton';
      applyThemeVariables();
      saveState();
    }

    function renderBrandIdentity() {
      const b = state.brand;
      const logoHTML = b.logoDataUrl ? `<img src="${b.logoDataUrl}" alt="${b.name}" class="w-full h-full object-contain" />` : DEFAULT_LOGO_SVG;
      document.getElementById('header-logo-container').innerHTML = logoHTML;
      document.getElementById('footer-logo-container').innerHTML = logoHTML;
      document.getElementById('centerpiece-logo-slot').innerHTML = logoHTML;

      document.getElementById('brand-name-display').textContent = b.name;
      document.getElementById('brand-sub-display').textContent = b.sub;
      document.getElementById('footer-brand-name').textContent = b.name;

      document.getElementById('about-title-display').textContent = `${b.name} — Təbiətin Nadir İnciləri`;
      document.getElementById('about-text-display').textContent = b.aboutText;
      document.getElementById('contact-address-display').textContent = b.address;
      document.getElementById('contact-hours-display').textContent = b.hours;

      const formattedPhone = '+' + b.whatsapp.replace(/^(\d{3})(\d{2})(\d{3})(\d{2})(\d{2})$/, '$1 $2 $3 $4 $5');
      const waUrl = `https://wa.me/${b.whatsapp}`;
      document.getElementById('top-wa-link').href = waUrl;
      document.getElementById('top-wa-link').textContent = `WhatsApp: ${formattedPhone}`;
      document.getElementById('contact-phone-display').href = waUrl;
      document.getElementById('contact-phone-display').textContent = formattedPhone;

      document.getElementById('social-ig-link').href = b.instagram;
      document.getElementById('social-tt-link').href = b.tiktok;
      document.getElementById('social-wa-link').href = waUrl;
      document.getElementById('social-yt-link').href = b.youtube;
      document.getElementById('yt-cta-btn').href = b.youtube;

      const currentUser = getCurrentUser();
      document.getElementById('header-user-label').textContent = currentUser ? currentUser.name.split(' ')[0] : 'Kabinet';
      document.getElementById('admin-lock-icon').textContent = state.isAdminAuthenticated ? '🔓' : '🔒';
    }

    function switchTab(tabName) {
      document.querySelectorAll('.tab-section').forEach(sec => sec.classList.add('hidden'));
      const target = document.getElementById(`tab-${tabName}`);
      if (target) target.classList.remove('hidden');

      document.querySelectorAll('.nav-btn').forEach(btn => {
        if (btn.dataset.nav === tabName) {
          btn.classList.add('bg-[#0f192b]', 'text-[#edd39c]');
        } else {
          btn.classList.remove('bg-[#0f192b]', 'text-[#edd39c]');
        }
      });

      if (tabName === 'zodiac') renderZodiacSection();
      if (tabName === 'collection') renderCollectionSection();
      if (tabName === 'encyclopedia') renderEncyclopedia();
      if (tabName === 'social') renderSocialSection();
    }

    function getStoneSwatchStyle(stone) {
      const texUrl = stone.customImage || getProceduralStoneTexture(stone);
      return `background-image: url('${texUrl}'); background-size: cover; background-repeat: no-repeat; background-position: center; box-shadow: 0 4px 10px rgba(0,0,0,0.22);`;
    }

    function getStonePriceForCurrentMm(stone) {
      const mmObj = MM_OPTIONS.find(m => m.mm === state.beadMm) || MM_OPTIONS[2];
      return +(stone.basePrice * mmObj.multiplier).toFixed(2);
    }

    // Constructor Logic with Undo & Redo
    function recalculateSlots(initial = false) {
      const circumferenceMm = state.lengthCm * 10;
      const claspAllowanceMm = state.claspId === 'elastic' ? 0 : 12;
      const effectiveMm = Math.max(80, circumferenceMm - claspAllowanceMm);
      const count = Math.max(10, Math.min(85, Math.floor(effectiveMm / state.beadMm)));

      const oldSlots = [...state.slots];
      const newSlots = new Array(count).fill(null);

      if (initial && oldSlots.length === 0) {
        const mid = Math.floor(count / 2);
        for (let i = 0; i < count; i++) {
          if (i === mid) newSlots[i] = 'charm-clover';
          else if (i === mid - 1 || i === mid + 1) newSlots[i] = 'charm-gold-rondelle';
          else newSlots[i] = 'pearl-white-aaa';
        }
      } else {
        for (let i = 0; i < count; i++) {
          newSlots[i] = oldSlots[i] !== undefined ? oldSlots[i] : null;
        }
      }

      state.slots = newSlots;
      if (state.activeSlotIndex >= count) state.activeSlotIndex = 0;
    }

    function pushHistory() {
      state.history.push([...state.slots]);
      if (state.history.length > 35) state.history.shift();
      state.redoStack = [];
    }

    function undoConstructor() {
      if (state.history.length === 0) { showToast('Geri qaytarılacaq addım yoxdur.'); return; }
      state.redoStack.push([...state.slots]);
      state.slots = state.history.pop();
      saveState();
      renderConstructor();
    }

    function redoConstructor() {
      if (state.redoStack.length === 0) { showToast('İrəli qaytarılacaq addım yoxdur.'); return; }
      state.history.push([...state.slots]);
      state.slots = state.redoStack.pop();
      saveState();
      renderConstructor();
    }

    function removeLastFilledBead() {
      for (let i = state.slots.length - 1; i >= 0; i--) {
        if (state.slots[i]) {
          pushHistory();
          state.slots[i] = null;
          state.activeSlotIndex = i;
          saveState();
          renderConstructor();
          return;
        }
      }
    }

    function setJewelryType(type) {
      state.jewelryType = type;
      state.lengthCm = type === 'bracelet' ? 17 : 45;
      if (type === 'necklace' && state.claspId === 'elastic') state.claspId = 'silver-925';
      recalculateSlots();
      saveState();
      renderConstructor();
    }

    function setLengthCm(cm) { state.lengthCm = cm; recalculateSlots(); saveState(); renderConstructor(); }
    function setBeadMm(mm) { state.beadMm = mm; recalculateSlots(); saveState(); renderConstructor(); }
    function setClasp(claspId) { state.claspId = claspId; recalculateSlots(); saveState(); renderConstructor(); }
    function setGiftBox(boxId) { state.giftBoxId = boxId; saveState(); renderConstructorSummary(); }

    function selectStoneBrush(stoneId) {
      const stone = state.stones.find(s => s.id === stoneId);
      if (!stone) return;
      if (!stone.inStock) { showToast(`"${stone.name}" hazırda anbarda bitib.`, 'error'); return; }
      state.selectedStoneId = stoneId;
      pushHistory();
      state.slots[state.activeSlotIndex] = stoneId;
      state.activeSlotIndex = (state.activeSlotIndex + 1) % state.slots.length;
      saveState();
      renderConstructor();
    }

    function addToNextSlot() {
      const stone = state.stones.find(s => s.id === state.selectedStoneId);
      if (!stone || !stone.inStock) return;
      pushHistory();
      state.slots[state.activeSlotIndex] = stone.id;
      state.activeSlotIndex = (state.activeSlotIndex + 1) % state.slots.length;
      saveState();
      renderConstructor();
    }

    function clickSlot(index) {
      if (state.activeSlotIndex === index && state.slots[index]) {
        pushHistory();
        state.slots[index] = null;
      } else {
        state.activeSlotIndex = index;
        const stone = state.stones.find(s => s.id === state.selectedStoneId);
        if (stone && stone.inStock && !state.slots[index]) {
          pushHistory();
          state.slots[index] = stone.id;
        }
      }
      saveState();
      renderConstructor();
    }

    function handleSlotDragStart(index) { state.draggedSlotIndex = index; }
    function handleSlotDrop(targetIndex) {
      if (state.draggedSlotIndex === null || state.draggedSlotIndex === targetIndex) return;
      pushHistory();
      const temp = state.slots[state.draggedSlotIndex];
      state.slots[state.draggedSlotIndex] = state.slots[targetIndex];
      state.slots[targetIndex] = temp;
      state.activeSlotIndex = targetIndex;
      state.draggedSlotIndex = null;
      saveState();
      renderConstructor();
      showToast('Daşların yeri dəyişdirildi ✨');
    }

    function placeCenterFocalStone() {
      const stone = state.stones.find(s => s.id === state.selectedStoneId);
      if (!stone || !stone.inStock) return;
      pushHistory();
      const mid = Math.floor(state.slots.length / 2);
      state.slots[mid] = stone.id;
      state.activeSlotIndex = mid;
      saveState();
      renderConstructor();
      showToast(`"${stone.name}" mərkəzə yerləşdirildi 💠`);
    }

    function fillRemainingWithSelectedStone() {
      const stone = state.stones.find(s => s.id === state.selectedStoneId);
      if (!stone || !stone.inStock) return;
      pushHistory();
      state.slots = state.slots.map(s => s || stone.id);
      saveState();
      renderConstructor();
      showToast('Bütün boş yerlər tamamlandı ✨');
    }

    function fillAllWithSelectedStone() {
      const stone = state.stones.find(s => s.id === state.selectedStoneId);
      if (!stone || !stone.inStock) return;
      pushHistory();
      state.slots = state.slots.map(() => stone.id);
      saveState();
      renderConstructor();
      showToast(`Tamamilə "${stone.name}" ilə dolduruldu 📿`);
    }

    function fillAlternatingPattern() {
      const selected = state.stones.find(s => s.id === state.selectedStoneId) || state.stones[0];
      const second = state.stones.find(s => s.id !== selected.id && s.inStock) || selected;
      pushHistory();
      state.slots = state.slots.map((_, idx) => (idx % 2 === 0 ? selected.id : second.id));
      saveState();
      renderConstructor();
      showToast('A-B-A-B naxış düzüldü 🔁');
    }

    function mirrorLeftToRight() {
      pushHistory();
      const n = state.slots.length;
      for (let i = 0; i < Math.floor(n / 2); i++) state.slots[n - 1 - i] = state.slots[i];
      saveState();
      renderConstructor();
      showToast('Güzgü simmetriyası tətbiq olundu 🪞');
    }

    function generateRandomLuxuryDesign() {
      const pearls = state.stones.filter(s => s.category === 'pearl' && s.inStock);
      const gems = state.stones.filter(s => s.category === 'gemstone' && s.inStock);
      const charms = state.stones.filter(s => s.category === 'charm' && s.inStock);
      const p1 = pearls[Math.floor(Math.random() * pearls.length)] || state.stones[0];
      const g1 = gems[Math.floor(Math.random() * gems.length)] || p1;
      const c1 = charms[Math.floor(Math.random() * charms.length)] || p1;

      pushHistory();
      const n = state.slots.length, mid = Math.floor(n / 2);
      state.slots = state.slots.map((_, i) => (i === mid ? c1.id : (i === mid - 1 || i === mid + 1) ? g1.id : i % 3 === 0 ? g1.id : p1.id));
      saveState();
      renderConstructor();
      showToast('Yeni zərif kombinasiya yaradıldı 🎲');
    }

    function clearAllSlots() {
      pushHistory();
      state.slots = state.slots.map(() => null);
      state.activeSlotIndex = 0;
      saveState();
      renderConstructor();
    }

    function renderEnergyAndCompatibilityBar() {
      const box = document.getElementById('energy-compatibility-box');
      const uniqueIds = [...new Set(state.slots.filter(Boolean))];
      if (uniqueIds.length === 0) {
        box.innerHTML = `<div class="opacity-70 text-center">Enerji və uyğunluq analizi üçün daş və ya mirvari seçin.</div>`;
        return;
      }

      const stonesUsed = uniqueIds.map(id => state.stones.find(s => s.id === id)).filter(Boolean);
      const energyTags = [...new Set(stonesUsed.map(s => s.energyTag).filter(Boolean))].slice(0, 3);

      let warningMsg = '';
      for (let i = 0; i < stonesUsed.length; i++) {
        for (let j = i + 1; j < stonesUsed.length; j++) {
          const a = stonesUsed[i], b = stonesUsed[j];
          if ((a.incompatibleWith && a.incompatibleWith.includes(b.id)) || (b.incompatibleWith && b.incompatibleWith.includes(a.id))) {
            warningMsg = `⚠️ Diqqət: Litoterapiyaya görə "${a.name}" və "${b.name}" birlikdə taxıldıqda enerjiləri toqquşa bilər.`;
            break;
          }
        }
      }

      box.innerHTML = `
        <div class="flex flex-wrap items-center justify-between gap-1.5">
          <span class="font-bold">✨ Enerji Profili:</span>
          <div class="flex flex-wrap gap-1">
            ${energyTags.map(tag => `<span class="px-2 py-0.5 rounded-full bg-[#c8a45d]/20 font-semibold text-[11px]">${tag}</span>`).join('')}
          </div>
        </div>
        ${
          warningMsg
            ? `<div class="text-amber-600 font-semibold text-[11px] pt-1">${warningMsg}</div>`
            : `<div class="text-emerald-600 font-semibold text-[11px]">✓ Seçilmiş daşların enerjisi bir-biri ilə tam harmoniyadadır.</div>`
        }
      `;
    }

    function renderConstructor() {
      const zSel = document.getElementById('palette-zodiac-filter');
      if (zSel && zSel.options.length === 1) {
        ZODIAC_SIGNS.forEach(z => {
          const opt = document.createElement('option');
          opt.value = z.name;
          opt.textContent = `${z.symbol} ${z.name} bürcü`;
          zSel.appendChild(opt);
        });
      }

      const bBtn = document.getElementById('type-bracelet');
      const nBtn = document.getElementById('type-necklace');
      bBtn.className = `py-3 px-4 rounded-2xl font-bold text-sm border transition flex items-center justify-center gap-2 ${state.jewelryType === 'bracelet' ? 'navy-gold-btn' : 'gold-outline-btn'}`;
      nBtn.className = `py-3 px-4 rounded-2xl font-bold text-sm border transition flex items-center justify-center gap-2 ${state.jewelryType === 'necklace' ? 'navy-gold-btn' : 'gold-outline-btn'}`;

      const stdList = STANDARD_LENGTHS[state.jewelryType];
      const currentStd = stdList.find(x => x.cm === state.lengthCm) || stdList[0];
      document.getElementById('fit-guide-badge').textContent = `${currentStd.cm} sm • ${currentStd.fit}`;

      document.getElementById('length-options').innerHTML = stdList.map(item => `
        <button onclick="setLengthCm(${item.cm})" class="p-2.5 rounded-2xl text-left transition border ${
          state.lengthCm === item.cm ? 'navy-gold-btn' : 'gold-outline-btn'
        }">
          <div class="text-xs font-bold">${item.cm} sm</div>
          <div class="text-[10px] opacity-80 truncate">${item.fit}</div>
        </button>
      `).join('');

      document.getElementById('calculated-capacity-badge').textContent = `Avtomatik tutum: ${state.slots.length} ədəd`;
      document.getElementById('mm-options').innerHTML = MM_OPTIONS.map(m => `
        <button onclick="setBeadMm(${m.mm})" class="py-2.5 rounded-2xl text-xs font-bold transition ${
          state.beadMm === m.mm ? 'navy-gold-btn' : 'gold-outline-btn'
        }">${m.mm} mm</button>
      `).join('');

      document.getElementById('clasp-options').innerHTML = state.clasps.map(c => {
        const active = state.claspId === c.id;
        return `
          <button onclick="setClasp('${c.id}')" class="p-3 rounded-2xl text-left flex items-center justify-between gap-2 transition border ${
            active ? 'navy-gold-btn' : 'gold-outline-btn'
          }">
            <div class="flex items-center gap-2 min-w-0">
              <span class="w-3.5 h-3.5 rounded-full border border-current shrink-0" style="background: ${c.metalColor || 'transparent'}; border-style: ${c.metalColor ? 'solid' : 'dashed'};"></span>
              <span class="text-xs font-semibold truncate">${c.name}</span>
            </div>
            <span class="text-xs font-bold shrink-0">${c.price === 0 ? 'Pulsuz' : '+' + c.price + ' ₼'}</span>
          </button>
        `;
      }).join('');

      document.getElementById('giftbox-options').innerHTML = state.giftBoxes.map(box => {
        const active = state.giftBoxId === box.id;
        return `
          <button onclick="setGiftBox('${box.id}')" class="w-full p-3 rounded-2xl text-left flex items-center justify-between gap-2 transition border ${
            active ? 'navy-gold-btn' : 'gold-outline-btn'
          }">
            <span class="text-xs font-semibold">${box.name}</span>
            <span class="text-xs font-bold shrink-0">${box.price === 0 ? 'Daxildir' : '+' + box.price + ' ₼'}</span>
          </button>
        `;
      }).join('');

      renderCircularSVG();
      renderStonePalette();
      renderEnergyAndCompatibilityBar();
      renderConstructorSummary();
    }

    function updateSlotTooltip(index) {
      const tip = document.getElementById('slot-hover-tooltip');
      const sid = state.slots[index];
      if (!sid) { tip.textContent = `Yuvacıq #${index + 1} — Boş (${state.beadMm}mm)`; return; }
      const st = state.stones.find(s => s.id === sid);
      if (st) tip.textContent = `#${index + 1}: ${st.name} • ${state.beadMm}mm • ${getStonePriceForCurrentMm(st).toFixed(2)} ₼`;
    }

    function renderCircularSVG() {
      const svg = document.getElementById('jewelry-svg');
      const beadsLayer = document.getElementById('beads-layer');
      const claspGroup = document.getElementById('clasp-visual-group');

      svg.querySelectorAll('.dyn-grad').forEach(el => el.remove());

      const n = state.slots.length;
      const cx = 210, cy = 210, radius = 154;
      const hasClasp = state.claspId !== 'elastic';

      const arcPerSlot = (2 * Math.PI * radius) / (hasClasp ? n + 1.5 : n);
      const beadR = Math.max(6, Math.min(20, arcPerSlot * 0.47));

      if (hasClasp) {
        const claspObj = state.clasps.find(c => c.id === state.claspId);
        const mCol = claspObj?.metalColor || '#d4b475';
        claspGroup.innerHTML = `
          <g transform="translate(210, 56)">
            <rect x="-18" y="-8" width="36" height="16" rx="8" fill="${mCol}" stroke="#0f192b" stroke-width="1.2" />
            <circle cx="-11" cy="0" r="4" fill="none" stroke="${mCol}" stroke-width="2.5" />
            <circle cx="11" cy="0" r="4" fill="none" stroke="${mCol}" stroke-width="2.5" />
          </g>
        `;
      } else {
        claspGroup.innerHTML = '';
      }

      let beadsHTML = '';
      const startAngle = hasClasp ? -Math.PI / 2 + 0.16 : -Math.PI / 2;
      const totalSpan = hasClasp ? Math.PI * 2 - 0.32 : Math.PI * 2;

      for (let i = 0; i < n; i++) {
        const angle = startAngle + (i / n) * totalSpan;
        const bx = cx + radius * Math.cos(angle);
        const by = cy + radius * Math.sin(angle);
        const stoneId = state.slots[i];
        const stone = stoneId ? state.stones.find(s => s.id === stoneId) : null;
        const isActive = i === state.activeSlotIndex;

        if (stone) {
          const texUrl = stone.customImage || getProceduralStoneTexture(stone);
          const imgSize = beadR * 2.15;
          beadsHTML += `
            <g onclick="clickSlot(${i})" onmouseenter="updateSlotTooltip(${i})" onmousedown="handleSlotDragStart(${i})" onmouseup="handleSlotDrop(${i})" style="cursor:grab;">
              <circle cx="${bx + 1.5}" cy="${by + 2.5}" r="${beadR * 0.96}" fill="rgba(0,0,0,0.24)" />
              ${isActive ? `<circle cx="${bx}" cy="${by}" r="${beadR * 1.18}" fill="none" stroke="#c8a45d" stroke-width="2.6" />` : ''}
              <image href="${texUrl}" x="${bx - imgSize / 2}" y="${by - imgSize / 2}" width="${imgSize}" height="${imgSize}" preserveAspectRatio="xMidYMid meet" />
            </g>
          `;
        } else {
          beadsHTML += `
            <g onclick="clickSlot(${i})" onmouseenter="updateSlotTooltip(${i})" onmouseup="handleSlotDrop(${i})" style="cursor:pointer;">
              <circle cx="${bx}" cy="${by}" r="${beadR * 0.85}" fill="rgba(200,164,93,0.14)" stroke="${isActive ? '#0f192b' : 'rgba(200,164,93,0.55)'}" stroke-width="${isActive ? '2.2' : '1.2'}" stroke-dasharray="3 2" />
            </g>
          `;
        }
      }

      beadsLayer.innerHTML = beadsHTML;
      document.getElementById('active-slot-label').textContent = state.activeSlotIndex + 1;
      document.getElementById('total-slots-label').textContent = n;
    }

    function setPaletteCategory(cat) {
      state.paletteCategory = cat;
      document.querySelectorAll('.pcat-btn').forEach(btn => {
        btn.className = btn.dataset.pcat === cat
          ? 'pcat-btn px-3 py-1.5 rounded-xl text-xs font-semibold navy-gold-btn'
          : 'pcat-btn px-3 py-1.5 rounded-xl text-xs font-semibold gold-outline-btn';
      });
      renderStonePalette();
    }

    function setPaletteColor(col) {
      state.paletteColor = col;
      document.querySelectorAll('.pcol-btn').forEach(btn => {
        btn.className = btn.dataset.pcol === col
          ? 'pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] font-semibold bg-[#0f192b] text-[#edd39c] flex items-center gap-1'
          : 'pcol-btn shrink-0 px-2.5 py-1 rounded-full text-[11px] gold-outline-btn flex items-center gap-1';
      });
      renderStonePalette();
    }

    function renderStonePalette() {
      const q = (document.getElementById('palette-search')?.value || '').toLowerCase();
      const zFilter = document.getElementById('palette-zodiac-filter')?.value || 'all';

      const filtered = state.stones.filter(s => {
        const matchCat = state.paletteCategory === 'all' || s.category === state.paletteCategory;
        const matchCol = state.paletteColor === 'all' || s.colorGroup === state.paletteColor;
        const matchZodiac = zFilter === 'all' || s.zodiacs.includes(zFilter) || s.zodiacs.includes('Bütün Bürclər');
        const matchQ = s.name.toLowerCase().includes(q) || s.zodiacs.join(',').toLowerCase().includes(q);
        return matchCat && matchCol && matchZodiac && matchQ;
      });

      document.getElementById('stone-count-badge').textContent = `${filtered.length} / ${state.stones.length} çeşid`;

      const brush = state.stones.find(s => s.id === state.selectedStoneId) || state.stones[0];
      if (brush) {
        document.getElementById('brush-swatch').setAttribute('style', getStoneSwatchStyle(brush));
        document.getElementById('brush-name').textContent = brush.name;
        document.getElementById('brush-meta').textContent = `${getStonePriceForCurrentMm(brush).toFixed(2)} ₼ / ədəd (${state.beadMm}mm)`;
      }

      document.getElementById('stone-palette-grid').innerHTML = filtered.map(s => {
        const selected = s.id === state.selectedStoneId;
        const price = getStonePriceForCurrentMm(s);
        return `
          <div onclick="selectStoneBrush('${s.id}')" class="p-2.5 rounded-2xl border text-center cursor-pointer transition relative flex flex-col items-center ${
            !s.inStock
              ? 'opacity-45 bg-gray-200/40 border-gray-300 cursor-not-allowed'
              : selected
              ? 'bg-[#c8a45d]/20 border-[#0f192b] shadow-md'
              : 'gold-outline-btn'
          }">
            ${!s.inStock ? '<span class="absolute top-1 right-1 text-[9px] px-1.5 rounded bg-red-600 text-white font-bold">Bitib</span>' : ''}
            <div class="w-10 h-10 rounded-full mb-1.5" style="${getStoneSwatchStyle(s)}"></div>
            <div class="text-[10px] font-bold leading-tight line-clamp-2">${s.name}</div>
            <div class="text-[10px] font-bold mt-0.5 gold-gradient-text">${price.toFixed(2)} ₼</div>
          </div>
        `;
      }).join('');
    }

    function calculateConstructorPrice() {
      let beadsTotal = 0, filledCount = 0;
      state.slots.forEach(sid => {
        if (sid) {
          const st = state.stones.find(s => s.id === sid);
          if (st) { beadsTotal += getStonePriceForCurrentMm(st); filledCount++; }
        }
      });
      const clasp = state.clasps.find(c => c.id === state.claspId) || state.clasps[0];
      const box = state.giftBoxes.find(b => b.id === state.giftBoxId) || state.giftBoxes[0];
      const total = +(beadsTotal + clasp.price + box.price).toFixed(2);
      return { beadsTotal, filledCount, clasp, box, total };
    }

    function renderConstructorSummary() {
      const { beadsTotal, filledCount, clasp, box, total } = calculateConstructorPrice();
      const totalSlots = state.slots.length;
      const pct = totalSlots > 0 ? Math.round((filledCount / totalSlots) * 100) : 0;

      document.getElementById('capacity-progress-text').textContent = `${filledCount} / ${totalSlots} daş • ${state.lengthCm.toFixed(1)} sm tamamlanır`;
      document.getElementById('capacity-progress-bar').style.width = `${pct}%`;

      document.getElementById('summary-bead-num').textContent = filledCount;
      document.getElementById('summary-beads-cost').textContent = `${beadsTotal.toFixed(2)} ₼`;
      document.getElementById('summary-clasp-short').textContent = clasp.name.split('(')[0].trim();
      document.getElementById('summary-clasp-cost').textContent = clasp.price === 0 ? 'Pulsuz' : `${clasp.price.toFixed(2)} ₼`;
      document.getElementById('summary-box-cost').textContent = box.price === 0 ? 'Pulsuz' : `${box.price.toFixed(2)} ₼`;
      document.getElementById('summary-total-price').textContent = `${total.toFixed(2)} ₼`;
    }

    function orderCustomViaWhatsApp() {
      const { filledCount, clasp, box, total } = calculateConstructorPrice();
      if (filledCount === 0) { showToast('Sifariş üçün daşları seçin.', 'error'); return; }

      const counts = {};
      state.slots.forEach(sid => {
        if (sid) {
          const st = state.stones.find(s => s.id === sid);
          if (st) counts[st.name] = (counts[st.name] || 0) + 1;
        }
      });

      const stoneBreakdown = Object.entries(counts).map(([name, cnt]) => `• ${name}: ${cnt} ədəd`).join('\n');
      const user = getCurrentUser();

      const text = [
        `Salam *${state.brand.name}*! 👋`,
        `Fərdi Konstruktor ilə yeni zinət əşyası hazırladım:`,
        user ? `👤 *Müştəri:* ${user.name} (${user.phone})` : '',
        `💎 *Məhsul növü:* ${state.jewelryType === 'bracelet' ? 'Biləklik (Qolbaq)' : 'Boyunbağı'}`,
        `📏 *Standart Ölçü:* ${state.lengthCm} sm`,
        `⚪ *Daş diametri:* ${state.beadMm} mm`,
        `🔗 *Bağlanc / Rezin:* ${clasp.name}`,
        `🎁 *Hədiyyə qutusu:* ${box.name}`,
        state.giftNote ? `💌 *Hədiyyə qeydi:* "${state.giftNote}"` : '',
        ``,
        `*İstifadə olunan daşlar (${filledCount} ədəd):*`,
        stoneBreakdown,
        ``,
        `💰 *Yekun məbləğ:* ${total.toFixed(2)} AZN`
      ].filter(Boolean).join('\n');

      if (user) {
        user.orders = user.orders || [];
        user.orders.unshift({
          date: new Date().toLocaleDateString('az-AZ'),
          summary: `${state.jewelryType === 'bracelet' ? 'Biləklik' : 'Boyunbağı'} (${state.lengthCm} sm, ${filledCount} daş)`,
          total
        });
        saveState();
      }

      window.open(`https://wa.me/${state.brand.whatsapp}?text=${encodeURIComponent(text)}`, '_blank');
    }

    // Collection + Customize Similar + Zoom Preview
    function filterCollection(f) {
      state.collectionFilter = f;
      document.querySelectorAll('.cfilter-btn').forEach(btn => {
        btn.className = btn.dataset.cfilter === f
          ? 'cfilter-btn px-3.5 py-2 rounded-xl text-xs font-semibold navy-gold-btn'
          : 'cfilter-btn px-3.5 py-2 rounded-xl text-xs font-semibold gold-outline-btn';
      });
      renderCollectionSection();
    }

    function renderCollectionSection() {
      const items = state.collection.filter(item => {
        if (state.collectionFilter === 'all') return true;
        if (state.collectionFilter === 'Mirvari') return item.series === 'Mirvari' || item.title.toLowerCase().includes('mirvari');
        return item.setType === state.collectionFilter;
      });

      document.getElementById('collection-grid').innerHTML = items.map(item => {
        const previewStones = (item.stones || []).map(id => state.stones.find(s => s.id === id)).filter(Boolean);
        return `
          <div class="lux-card rounded-3xl overflow-hidden flex flex-col justify-between group">
            <div>
              <div onclick="openCollectionZoom('${item.id}')" class="h-56 relative overflow-hidden flex items-center justify-center bg-[#0f192b] border-b border-[#c8a45d]/25 cursor-zoom-in">
                ${
                  item.image
                    ? `<img src="${item.image}" alt="${item.title}" class="w-full h-full object-cover group-hover:scale-105 transition duration-500" />`
                    : `<div class="flex items-center gap-3 p-6">${previewStones.map(st => `<div class="w-14 h-14 rounded-full shadow-xl" style="${getStoneSwatchStyle(st)}"></div>`).join('')}</div>`
                }
                <span class="absolute top-3 left-3 px-3 py-1 rounded-full text-xs font-bold ${
                  item.setType === 'Dəst' ? 'gold-btn' : 'bg-[#0f192b]/85 text-[#edd39c] border border-[#d4b475]/45'
                }">${item.setType === 'Dəst' ? '✨ Dəst (Set)' : '💎 Tək Məhsul'}</span>
                <span class="absolute bottom-3 right-3 px-2.5 py-1 rounded-lg bg-black/60 text-white text-[10px]">🔍 Yaxınlaşdır</span>
              </div>
              <div class="p-5 space-y-2">
                <h3 class="font-serif-lux text-xl font-bold">${item.title}</h3>
                <p class="text-xs leading-relaxed" style="color: var(--text-muted);">${item.desc}</p>
              </div>
            </div>
            <div class="p-5 pt-0 space-y-2.5">
              <div class="flex items-center justify-between pt-3 border-t border-[#c8a45d]/25">
                <span class="font-serif-lux text-2xl font-bold gold-gradient-text">${Number(item.price).toFixed(2)} ₼</span>
                <div class="flex gap-1.5">
                  <button onclick="addCollectionToCart('${item.id}')" class="px-3 py-2 rounded-xl gold-outline-btn text-xs font-bold">🛍️ Səbətə</button>
                  <button onclick="orderCollectionWhatsApp('${item.id}')" class="px-3.5 py-2 rounded-xl navy-gold-btn text-xs">💬 Sifariş</button>
                </div>
              </div>
              <div class="grid grid-cols-2 gap-2">
                <button onclick="customizeSimilarFromCollection('${item.id}')" class="py-2 px-2 rounded-xl lux-subtle hover:border-[#c8a45d] text-[11px] font-semibold transition">
                  ✨ Bənzərini Yığ
                </button>
                <button onclick="selectCollectionItemAsOccasionGift('${item.id}')" class="py-2 px-2 rounded-xl lux-subtle hover:border-[#c8a45d] text-[11px] font-semibold transition">
                  🎁 Özəl Günümdə Seç
                </button>
              </div>
            </div>
          </div>
        `;
      }).join('');
    }

    function openCollectionZoom(id) {
      const item = state.collection.find(c => c.id === id);
      if (!item) return;
      const previewStones = (item.stones || []).map(sid => state.stones.find(s => s.id === sid)).filter(Boolean);
      document.getElementById('col-preview-content').innerHTML = `
        <div class="flex items-center justify-between">
          <span class="text-xs font-bold uppercase tracking-widest gold-gradient-text">${item.setType} • MIRAVARI</span>
          <button onclick="closeModal('col-preview-modal')" class="w-8 h-8 rounded-full lux-subtle font-bold">✕</button>
        </div>
        <div class="h-72 rounded-2xl overflow-hidden bg-[#0f192b] flex items-center justify-center">
          ${
            item.image
              ? `<img src="${item.image}" class="w-full h-full object-contain" />`
              : `<div class="flex items-center gap-4">${previewStones.map(st => `<div class="w-20 h-20 rounded-full shadow-2xl" style="${getStoneSwatchStyle(st)}"></div>`).join('')}</div>`
          }
        </div>
        <div>
          <h3 class="font-serif-lux text-2xl font-bold">${item.title}</h3>
          <p class="text-xs sm:text-sm mt-1 opacity-85">${item.desc}</p>
        </div>
        <div class="flex items-center justify-between pt-2">
          <span class="font-serif-lux text-2xl font-bold gold-gradient-text">${Number(item.price).toFixed(2)} ₼</span>
          <div class="flex gap-2">
            <button onclick="closeModal('col-preview-modal'); customizeSimilarFromCollection('${item.id}')" class="px-4 py-2.5 rounded-xl gold-outline-btn text-xs font-bold">✨ Bənzərini Yığ</button>
            <button onclick="closeModal('col-preview-modal'); orderCollectionWhatsApp('${item.id}')" class="px-4 py-2.5 rounded-xl navy-gold-btn text-xs">💬 WhatsApp Sifariş</button>
          </div>
        </div>
      `;
      document.getElementById('col-preview-modal').classList.remove('hidden');
    }

    function customizeSimilarFromCollection(id) {
      const item = state.collection.find(c => c.id === id);
      if (!item) return;
      const ids = (item.stones || []).filter(sid => state.stones.some(s => s.id === sid && s.inStock));
      if (ids.length > 0) {
        pushHistory();
        state.slots = state.slots.map((_, idx) => ids[idx % ids.length]);
        state.selectedStoneId = ids[0];
        saveState();
      }
      switchTab('constructor');
      renderConstructor();
      showToast(`"${item.title}" əsasında konstruktora yükləndi! ✨`);
    }

    function orderCollectionWhatsApp(id) {
      const item = state.collection.find(c => c.id === id);
      if (!item) return;
      const text = `Salam *${state.brand.name}*! 👋\nHazır Kolleksiyadan sifariş etmək istəyirəm:\n\n💎 *Məhsul:* ${item.title}\n📦 *Növ:* ${item.setType}\n💰 *Qiymət:* ${Number(item.price).toFixed(2)} AZN`;
      window.open(`https://wa.me/${state.brand.whatsapp}?text=${encodeURIComponent(text)}`, '_blank');
    }

    // Zodiac & Encyclopedia
    function renderZodiacSection() {
      document.getElementById('zodiac-grid').innerHTML = ZODIAC_SIGNS.map(z => {
        const active = z.id === state.activeZodiacId;
        return `
          <button onclick="selectZodiac('${z.id}')" class="p-3 rounded-2xl border text-center transition ${
            active ? 'navy-gold-btn scale-[1.03]' : 'lux-card hover:border-[#c8a45d]'
          }">
            <div class="text-2xl mb-1">${z.symbol}</div>
            <div class="font-serif-lux font-bold text-xs sm:text-sm">${z.name}</div>
          </button>
        `;
      }).join('');

      const z = ZODIAC_SIGNS.find(item => item.id === state.activeZodiacId) || ZODIAC_SIGNS[0];
      const matchedStones = z.stoneIds.map(id => state.stones.find(s => s.id === id)).filter(Boolean);

      document.getElementById('zodiac-detail-panel').innerHTML = `
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
          <div class="space-y-3 max-w-2xl">
            <div class="flex items-center gap-3">
              <span class="w-14 h-14 rounded-2xl bg-[#0f192b] text-[#edd39c] flex items-center justify-center text-3xl">${z.symbol}</span>
              <div>
                <h3 class="font-serif-lux text-2xl sm:text-3xl font-bold">${z.name} Bürcü — Uğurlu Daşlar</h3>
                <p class="text-xs opacity-75">${z.dates} • Ünsür: <strong>${z.element}</strong> • Planet: <strong>${z.planet}</strong></p>
              </div>
            </div>
            <p class="text-sm" style="color: var(--text-muted);">${z.desc}</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 pt-2">
              ${matchedStones.map(st => `
                <div class="p-3 rounded-2xl lux-subtle flex items-center justify-between gap-3">
                  <div class="flex items-center gap-3">
                    <div class="w-10 h-10 rounded-full shrink-0" style="${getStoneSwatchStyle(st)}"></div>
                    <div>
                      <div class="text-xs font-bold">${st.name}</div>
                      <div class="text-[11px] opacity-75 line-clamp-1">${st.energyTag || st.benefits}</div>
                    </div>
                  </div>
                  <button onclick="openStoneDetailById('${st.id}')" class="text-xs underline font-bold gold-gradient-text shrink-0">Ətraflı</button>
                </div>
              `).join('')}
            </div>
          </div>
          <div class="p-6 rounded-3xl bg-[#0f192b] text-white space-y-3 lg:w-80 shrink-0 text-center">
            <div class="text-4xl">${z.symbol}</div>
            <h4 class="font-serif-lux font-bold text-xl text-[#edd39c]">${z.name} Bürcü Biləkliyi</h4>
            <p class="text-xs text-[#b6c0d1]">Bürcünüzə uyğun 4 təbii daşın harmonik kombinasiyasını bir kliklə konstruktorda yığın.</p>
            <button onclick="buildZodiacBracelet('${z.id}')" class="w-full py-3.5 px-4 rounded-xl gold-btn text-xs sm:text-sm">✨ Konstruktorda Avtomatik Yığ</button>
          </div>
        </div>
      `;
    }

    function selectZodiac(id) { state.activeZodiacId = id; renderZodiacSection(); }

    function buildZodiacBracelet(zodiacId) {
      const z = ZODIAC_SIGNS.find(item => item.id === zodiacId);
      if (!z) return;
      const available = z.stoneIds.map(id => state.stones.find(s => s.id === id && s.inStock)).filter(Boolean);
      if (available.length === 0) return;
      state.jewelryType = 'bracelet';
      recalculateSlots();
      pushHistory();
      state.slots = state.slots.map((_, idx) => available[idx % available.length].id);
      state.selectedStoneId = available[0].id;
      saveState();
      switchTab('constructor');
      renderConstructor();
      showToast(`${z.name} bürcünə özəl biləklik konstruktorda yığıldı! ✨`);
    }

    function renderEncyclopedia() {
      const q = (document.getElementById('encyc-search')?.value || '').toLowerCase();
      document.getElementById('encyc-total-count').textContent = state.stones.length;
      const filtered = state.stones.filter(s =>
        s.name.toLowerCase().includes(q) || s.zodiacs.join(',').toLowerCase().includes(q) || (s.benefits || '').toLowerCase().includes(q)
      );
      document.getElementById('encyclopedia-grid').innerHTML = filtered.map(s => `
        <div class="lux-card rounded-3xl p-5 flex flex-col justify-between space-y-4">
          <div class="space-y-3">
            <div class="flex items-center gap-3.5">
              <div class="w-14 h-14 rounded-full shrink-0 shadow-md" style="${getStoneSwatchStyle(s)}"></div>
              <div>
                <span class="text-[10px] uppercase tracking-wider px-2.5 py-0.5 rounded-full bg-[#0f192b] text-[#edd39c] font-bold">
                  ${s.category === 'pearl' ? 'Təbii Mirvari' : s.category === 'charm' ? 'Çarm / Detal' : 'Təbii Daş'}
                </span>
                <h3 class="font-serif-lux text-xl font-bold mt-1">${s.name}</h3>
              </div>
            </div>
            <div class="flex flex-wrap gap-1">
              ${s.zodiacs.map(z => `<span class="text-[11px] px-2 py-0.5 rounded-full lux-subtle font-semibold">✦ ${z}</span>`).join('')}
            </div>
            <p class="text-xs line-clamp-3" style="color: var(--text-muted);"><strong>Faydaları:</strong> ${s.benefits}</p>
            <p class="text-xs line-clamp-2" style="color: var(--text-muted);"><strong>Mənşəyi:</strong> ${s.origin}</p>
          </div>
          <div class="flex gap-2 pt-2 border-t border-[#c8a45d]/25">
            <button onclick="openStoneDetailById('${s.id}')" class="flex-1 py-2.5 px-3 rounded-xl gold-outline-btn text-xs font-bold">📖 Tam Məlumat</button>
            <button onclick="useStoneInConstructor('${s.id}')" class="py-2.5 px-3 rounded-xl navy-gold-btn text-xs">✨ Konstruktorda</button>
          </div>
        </div>
      `).join('');
    }

    function openStoneDetailById(id) {
      const s = state.stones.find(item => item.id === id);
      if (!s) return;
      document.getElementById('stone-detail-content').innerHTML = `
        <div class="flex items-start justify-between gap-4">
          <div class="flex items-center gap-4">
            <div class="w-16 h-16 rounded-full shrink-0 shadow-xl" style="${getStoneSwatchStyle(s)}"></div>
            <div>
              <span class="text-xs uppercase tracking-widest font-bold gold-gradient-text">Mineraloji & Litoterapiya Pasportu</span>
              <h3 class="font-serif-lux text-2xl sm:text-3xl font-bold">${s.name}</h3>
              <div class="text-xs opacity-80 mt-0.5">Uyğun Bürclər: <strong>${s.zodiacs.join(', ')}</strong></div>
            </div>
          </div>
          <button onclick="closeModal('stone-detail-modal')" class="w-9 h-9 rounded-full lux-subtle font-bold">✕</button>
        </div>
        <div class="grid grid-cols-1 gap-3 text-xs sm:text-sm">
          <div class="p-3.5 rounded-2xl lux-subtle"><div class="font-bold mb-1">🌍 Mənşəyi & Hasilatı:</div><p>${s.origin}</p></div>
          <div class="p-3.5 rounded-2xl lux-subtle"><div class="font-bold mb-1">✨ Sağlamlıq & Enerji Faydaları:</div><p>${s.benefits}</p></div>
          <div class="p-3.5 rounded-2xl bg-red-500/10 border border-red-400/30"><div class="font-bold text-red-700 mb-1">⚠️ Kimlər Taxmamalıdır (Əks-göstərişlər):</div><p>${s.contraindications}</p></div>
          <div class="p-3.5 rounded-2xl lux-subtle"><div class="font-bold mb-1">🔗 Birlikdə İstifadə & Uyğunluq:</div><p>${s.pairings}</p></div>
          <div class="p-3.5 rounded-2xl lux-subtle"><div class="font-bold mb-1">💧 Təmizlənmə & Qulluq:</div><p>${s.cleaning}</p></div>
        </div>
        <div class="flex justify-end gap-3 pt-2">
          <button onclick="closeModal('stone-detail-modal')" class="px-4 py-2.5 rounded-xl gold-outline-btn text-xs font-bold">Bağla</button>
          <button onclick="closeModal('stone-detail-modal'); useStoneInConstructor('${s.id}')" class="px-5 py-2.5 rounded-xl navy-gold-btn text-xs">✨ Konstruktorda Yığ</button>
        </div>
      `;
      document.getElementById('stone-detail-modal').classList.remove('hidden');
    }

    function useStoneInConstructor(stoneId) {
      state.selectedStoneId = stoneId;
      switchTab('constructor');
      fillAllWithSelectedStone();
    }

    // ==================== SOCIAL GIFTING & SPECIAL OCCASIONS LOGIC ====================
    function getOccasionCountdownLabel(isoDateStr) {
      if (!isoDateStr) return 'Tarix qeyd edilməyib';
      const today = new Date();
      today.setHours(0, 0, 0, 0);
      const target = new Date(isoDateStr + 'T00:00:00');
      if (isNaN(target.getTime())) return isoDateStr;

      // Normalize to upcoming occurrence if past date in current year
      const diffDays = Math.round((target - today) / (1000 * 60 * 60 * 24));
      if (diffDays === 0) return '🎉 Bu gün!';
      if (diffDays > 0) return `${diffDays} gün qalıb`;
      return `${Math.abs(diffDays)} gün öncə`;
    }

    function resetSocialFilters() {
      const sInput = document.getElementById('social-search');
      const oSel = document.getElementById('social-occasion-filter');
      const zSel = document.getElementById('social-zodiac-filter');
      if (sInput) sInput.value = '';
      if (oSel) oSel.value = 'all';
      if (zSel) zSel.value = 'all';
      renderSocialSection();
    }

    function renderSocialSection() {
      const zSel = document.getElementById('social-zodiac-filter');
      if (zSel && zSel.options.length === 1) {
        ZODIAC_SIGNS.forEach(z => {
          const opt = document.createElement('option');
          opt.value = z.id;
          opt.textContent = `${z.symbol} ${z.name}`;
          zSel.appendChild(opt);
        });
      }

      const q = (document.getElementById('social-search')?.value || '').toLowerCase().trim();
      const occFilter = document.getElementById('social-occasion-filter')?.value || 'all';
      const zFilter = document.getElementById('social-zodiac-filter')?.value || 'all';

      const publicUsers = state.users.filter(u => {
        if (u.isPublic === false && u.id !== state.currentUserId) return false;
        const zObj = ZODIAC_SIGNS.find(z => z.id === u.zodiacId) || ZODIAC_SIGNS[0];
        const giftTitle = u.selectedGift?.title || '';
        const occType = u.occasionType || 'Özəl gün';
        const occTitle = u.occasionTitle || '';

        const matchOcc = occFilter === 'all' || occType === occFilter;
        const matchZodiac = zFilter === 'all' || u.zodiacId === zFilter;
        const matchQ = !q ||
          u.name.toLowerCase().includes(q) ||
          (u.bio || '').toLowerCase().includes(q) ||
          occType.toLowerCase().includes(q) ||
          occTitle.toLowerCase().includes(q) ||
          giftTitle.toLowerCase().includes(q) ||
          zObj.name.toLowerCase().includes(q);

        return matchOcc && matchZodiac && matchQ;
      });

      const grid = document.getElementById('social-profiles-grid');
      if (!grid) return;

      if (publicUsers.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full lux-card rounded-3xl p-10 text-center space-y-3">
            <div class="text-3xl">🎁</div>
            <h3 class="font-serif-lux text-2xl font-bold">Uyğun İstifadəçi Profili Tapılmadı</h3>
            <p class="text-xs opacity-75">Süzgəcləri dəyişin və ya ilk özəl gün profilinizi yaradın.</p>
            <button onclick="openUserModal()" class="px-5 py-2.5 rounded-xl navy-gold-btn text-xs">Kabinetdə Profil Yarat</button>
          </div>
        `;
        return;
      }

      grid.innerHTML = publicUsers.map(u => {
        const zObj = ZODIAC_SIGNS.find(z => z.id === u.zodiacId) || ZODIAC_SIGNS[0];
        const initials = u.name.split(' ').map(part => part[0]).slice(0, 2).join('').toUpperCase();
        const countdownLabel = getOccasionCountdownLabel(u.occasionDate);
        const gift = u.selectedGift;
        const giftStones = (gift?.stones || []).map(sid => state.stones.find(s => s.id === sid)).filter(Boolean).slice(0, 4);
        const isReserved = !!u.giftReservation;

        return `
          <div class="lux-card rounded-3xl p-5 flex flex-col justify-between space-y-4">
            <div class="space-y-3.5">
              <!-- Member Header -->
              <div class="flex items-start justify-between gap-3">
                <div class="flex items-center gap-3 min-w-0">
                  <div class="w-14 h-14 rounded-full overflow-hidden border-2 border-[#c8a45d] bg-[#0f192b] text-[#edd39c] flex items-center justify-center font-bold text-base shrink-0 shadow-md">
                    ${u.avatarDataUrl ? `<img src="${u.avatarDataUrl}" alt="${u.name}" class="w-full h-full object-cover" />` : initials}
                  </div>
                  <div class="min-w-0">
                    <h3 class="font-serif-lux text-xl font-bold truncate">${u.name}</h3>
                    <div class="flex flex-wrap items-center gap-1.5 mt-0.5">
                      <span class="text-[11px] px-2 py-0.5 rounded-full lux-subtle font-semibold">${zObj.symbol} ${zObj.name}</span>
                      ${u.id === state.currentUserId ? `<span class="text-[10px] px-2 py-0.5 rounded-full bg-[#c8a45d]/20 font-bold">Mənim Profilim</span>` : ''}
                    </div>
                  </div>
                </div>
                <span class="text-[11px] px-2.5 py-1 rounded-full bg-[#0f192b] text-[#edd39c] font-bold shrink-0">${countdownLabel}</span>
              </div>

              <!-- Bio -->
              <p class="text-xs leading-relaxed" style="color: var(--text-muted);">
                ${u.bio || 'Zərif mirvari və təbii daş həvəskarı.'}
              </p>

              <!-- Special Occasion Box -->
              <div class="p-3 rounded-2xl lux-subtle flex items-center justify-between gap-2 text-xs">
                <div>
                  <div class="font-bold">🎉 ${u.occasionType || 'Özəl gün'}${u.occasionTitle ? ` — ${u.occasionTitle}` : ''}</div>
                  <div class="text-[11px] opacity-75">Tarix: ${u.occasionDate || 'Qeyd edilməyib'}</div>
                </div>
              </div>

              <!-- Linked Gift Item -->
              ${
                gift
                  ? `
                    <div class="p-3.5 rounded-2xl bg-[#0f192b] text-[#f8f6f0] border border-[#d4b475]/40 space-y-2">
                      <div class="flex items-center justify-between gap-2">
                        <span class="text-[10px] uppercase tracking-wider text-[#edd39c] font-bold">🎁 Seçilmiş Hədiyyə</span>
                        <span class="font-serif-lux text-lg font-bold text-[#edd39c]">${Number(gift.price || 0).toFixed(2)} ₼</span>
                      </div>
                      <div class="text-xs font-bold text-white">${gift.title}</div>
                      <div class="text-[11px] text-[#b6c0d1]">${gift.summary || ''}</div>
                      ${
                        giftStones.length > 0
                          ? `<div class="flex items-center gap-1.5 pt-1">${giftStones.map(st => `<span class="w-5 h-5 rounded-full inline-block border border-white/30" style="${getStoneSwatchStyle(st)}"></span>`).join('')}</div>`
                          : ''
                      }
                    </div>
                  `
                  : `
                    <div class="p-3.5 rounded-2xl lux-subtle text-xs opacity-75 text-center">
                      Hələ özəl gün üçün hədiyyə seçilməyib.
                    </div>
                  `
              }
            </div>

            <!-- Action Buttons -->
            <div class="space-y-2 pt-2 border-t border-[#c8a45d]/25">
              ${
                gift
                  ? `
                    <div class="grid grid-cols-2 gap-2">
                      <button onclick="giftUserSelectedItem('${u.id}')" class="py-2.5 px-3 rounded-xl navy-gold-btn text-xs flex items-center justify-center gap-1">
                        <span>🎁</span> Hədiyyə Et
                      </button>
                      <button onclick="toggleReserveGiftForUser('${u.id}')" class="py-2.5 px-3 rounded-xl text-xs font-bold border transition ${
                        isReserved
                          ? 'bg-emerald-600 text-white border-emerald-500'
                          : 'gold-outline-btn'
                      }">
                        ${isReserved ? '✓ Rezerv Olunub' : '📌 Rezerv Et'}
                      </button>
                    </div>
                    <button onclick="openUserGiftInConstructor('${u.id}')" class="w-full py-2 rounded-xl lux-subtle hover:border-[#c8a45d] text-[11px] font-semibold transition">
                      ✨ Konstruktorda Aç / Bənzərini Yığ
                    </button>
                  `
                  : u.id === state.currentUserId
                  ? `<button onclick="openUserModal()" class="w-full py-2.5 rounded-xl navy-gold-btn text-xs">+ Özəl Günümə Hədiyyə Seç</button>`
                  : `<div class="text-center text-[11px] opacity-65 py-1">İstifadəçi hədiyyə seçdikdə burada görünəcək</div>`
              }
            </div>
          </div>
        `;
      }).join('');
    }

    function toggleReserveGiftForUser(userId) {
      const targetUser = state.users.find(u => u.id === userId);
      if (!targetUser || !targetUser.selectedGift) return;
      const gifter = getCurrentUser();

      if (targetUser.giftReservation) {
        targetUser.giftReservation = null;
        saveState();
        renderSocialSection();
        showToast(`${targetUser.name} üçün hədiyyə rezervasiyası ləğv edildi.`);
      } else {
        targetUser.giftReservation = {
          reservedAt: new Date().toLocaleDateString('az-AZ'),
          byUserName: gifter ? gifter.name : 'Sürpriz Hədiyyəçi'
        };
        saveState();
        renderSocialSection();
        showToast(`${targetUser.name} üçün hədiyyə rezerv edildi! Təkrarlanmayacaq 📌`);
      }
    }

    function giftUserSelectedItem(userId) {
      const targetUser = state.users.find(u => u.id === userId);
      if (!targetUser || !targetUser.selectedGift) return;
      const gift = targetUser.selectedGift;

      state.cart.push({
        id: 'cart-gift-' + Date.now(),
        title: `Hədiyyə: ${gift.title}`,
        subtitle: `${targetUser.name} (${targetUser.occasionType || 'Özəl gün'}) üçün`,
        price: Number(gift.price || 0)
      });
      saveState();
      updateCartBadge();

      const text = `Salam *${state.brand.name}*! 👋\nSosial Hədiyyə bölməsindən *${targetUser.name}* üçün hədiyyə sifariş etmək istəyirəm:\n\n🎉 *Özəl gün:* ${targetUser.occasionType || 'Özəl gün'} (${targetUser.occasionDate || ''})\n🎁 *Seçilmiş hədiyyə:* ${gift.title}\n💰 *Qiymət:* ${Number(gift.price || 0).toFixed(2)} AZN`;
      showToast(`"${gift.title}" səbətə əlavə olundu! WhatsApp sifariş pəncərəsi açılır... 🎁`);
      window.open(`https://wa.me/${state.brand.whatsapp}?text=${encodeURIComponent(text)}`, '_blank');
    }

    function openUserGiftInConstructor(userId) {
      const targetUser = state.users.find(u => u.id === userId);
      if (!targetUser || !targetUser.selectedGift) return;
      const gift = targetUser.selectedGift;

      if (Array.isArray(gift.slots) && gift.slots.length > 0) {
        if (gift.jewelryType) state.jewelryType = gift.jewelryType;
        if (gift.lengthCm) state.lengthCm = gift.lengthCm;
        if (gift.beadMm) state.beadMm = gift.beadMm;
        if (gift.claspId) state.claspId = gift.claspId;
        recalculateSlots();
        pushHistory();
        state.slots = state.slots.map((_, i) => gift.slots[i % gift.slots.length] || null);
      } else if (Array.isArray(gift.stones) && gift.stones.length > 0) {
        const validIds = gift.stones.filter(sid => state.stones.some(s => s.id === sid && s.inStock));
        if (validIds.length > 0) {
          pushHistory();
          state.slots = state.slots.map((_, i) => validIds[i % validIds.length]);
          state.selectedStoneId = validIds[0];
        }
      }

      saveState();
      switchTab('constructor');
      renderConstructor();
      showToast(`${targetUser.name} seçdiyi dizayn konstruktora yükləndi! ✨`);
    }

    function setCurrentDesignAsOccasionGift() {
      const user = getCurrentUser();
      if (!user) {
        showToast('Özəl gününüzə hədiyyə əlavə etmək üçün əvvəlcə kabinetə daxil olun.');
        openUserModal();
        return;
      }
      const { filledCount, total } = calculateConstructorPrice();
      if (filledCount === 0) {
        showToast('Əvvəlcə konstruktorda daşlar seçin.', 'error');
        return;
      }

      user.selectedGift = {
        source: 'constructor',
        itemId: 'custom-' + Date.now(),
        title: `Fərdi ${state.jewelryType === 'bracelet' ? 'Biləklik' : 'Boyunbağı'} (${state.lengthCm} sm, ${state.beadMm}mm)`,
        price: total,
        summary: `${filledCount} daş • ${state.lengthCm} sm`,
        jewelryType: state.jewelryType,
        lengthCm: state.lengthCm,
        beadMm: state.beadMm,
        claspId: state.claspId,
        slots: [...state.slots],
        stones: [...new Set(state.slots.filter(Boolean))]
      };
      if (!user.occasionDate) user.occasionDate = getUpcomingIsoDate(14);
      if (!user.occasionType) user.occasionType = 'Ad günü';
      user.isPublic = true;

      saveState();
      showToast('Cari konstruktor dizaynınız özəl gün hədiyyəniz kimi profilə əlavə olundu! 🎁');
      switchTab('social');
    }

    function selectCollectionItemAsOccasionGift(colId) {
      const user = getCurrentUser();
      if (!user) {
        showToast('Özəl gününüzə hədiyyə seçmək üçün əvvəlcə kabinetə daxil olun.');
        openUserModal();
        return;
      }
      const item = state.collection.find(c => c.id === colId);
      if (!item) return;

      user.selectedGift = {
        source: 'collection',
        itemId: item.id,
        title: item.title,
        price: Number(item.price),
        summary: `${item.setType} • ${item.desc.slice(0, 60)}`,
        stones: item.stones || []
      };
      if (!user.occasionDate) user.occasionDate = getUpcomingIsoDate(14);
      if (!user.occasionType) user.occasionType = 'Ad günü';
      user.isPublic = true;

      saveState();
      showToast(`"${item.title}" özəl gün hədiyyəniz kimi seçildi! 🎁`);
      switchTab('social');
    }

    function copyShareableProfileLink() {
      const user = getCurrentUser();
      const baseUrl = window.location.href.split('#')[0];
      const shareUrl = user ? `${baseUrl}#profile-${user.id}` : `${baseUrl}#social`;
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(shareUrl).catch(() => {});
      }
      showToast('Sosial hədiyyə profil linki kopyalandı! 🔗');
    }

    // Shopping Cart Drawer
    function addCustomDesignToCart() {
      const { filledCount, clasp, box, total } = calculateConstructorPrice();
      if (filledCount === 0) { showToast('Daşları seçin.', 'error'); return; }
      state.cart.push({
        id: 'cart-' + Date.now(),
        title: `Fərdi ${state.jewelryType === 'bracelet' ? 'Biləklik' : 'Boyunbağı'} (${state.lengthCm}sm, ${state.beadMm}mm)`,
        subtitle: `${filledCount} daş • ${clasp.name} • ${box.name}`,
        price: total
      });
      saveState();
      updateCartBadge();
      showToast('Fərdi dizayn səbətə əlavə olundu! 🛍️');
    }

    function addCollectionToCart(id) {
      const item = state.collection.find(c => c.id === id);
      if (!item) return;
      state.cart.push({ id: 'cart-' + Date.now(), title: item.title, subtitle: `Hazır Kolleksiya (${item.setType})`, price: Number(item.price) });
      saveState();
      updateCartBadge();
      showToast(`"${item.title}" səbətə əlavə olundu! 🛍️`);
    }

    function updateCartBadge() { document.getElementById('cart-badge').textContent = state.cart.length; }

    function openCartDrawer() {
      const sel = document.getElementById('cart-giftbox-select');
      sel.innerHTML = state.giftBoxes.map(b => `<option value="${b.id}">${b.name} (${b.price === 0 ? 'Pulsuz' : '+' + b.price + ' ₼'})</option>`).join('');
      renderCartModal();
      document.getElementById('cart-modal').classList.remove('hidden');
    }

    function renderCartModal() {
      const list = document.getElementById('cart-items-list');
      if (state.cart.length === 0) {
        list.innerHTML = `<div class="text-center py-12 text-sm opacity-70">Səbətiniz hazırda boşdur.</div>`;
        document.getElementById('cart-total-display').textContent = '0.00 ₼';
        return;
      }
      list.innerHTML = state.cart.map((c, idx) => `
        <div class="p-3.5 rounded-2xl lux-subtle flex items-center justify-between gap-3">
          <div>
            <div class="text-xs font-bold">${c.title}</div>
            <div class="text-[11px] opacity-75 mt-0.5">${c.subtitle}</div>
          </div>
          <div class="flex items-center gap-3 shrink-0">
            <span class="font-bold text-sm gold-gradient-text">${c.price.toFixed(2)} ₼</span>
            <button onclick="removeCartItem(${idx})" class="text-red-500 font-bold text-xs">✕</button>
          </div>
        </div>
      `).join('');
      const boxId = document.getElementById('cart-giftbox-select').value;
      const box = state.giftBoxes.find(b => b.id === boxId) || state.giftBoxes[0];
      const sum = state.cart.reduce((acc, i) => acc + i.price, 0) + (box ? box.price : 0);
      document.getElementById('cart-total-display').textContent = `${sum.toFixed(2)} ₼`;
    }

    function removeCartItem(idx) { state.cart.splice(idx, 1); saveState(); updateCartBadge(); renderCartModal(); }

    function checkoutCartWhatsApp() {
      if (state.cart.length === 0) return;
      const boxId = document.getElementById('cart-giftbox-select').value;
      const box = state.giftBoxes.find(b => b.id === boxId) || state.giftBoxes[0];
      const sum = state.cart.reduce((acc, i) => acc + i.price, 0) + (box ? box.price : 0);
      const user = getCurrentUser();
      const lines = state.cart.map((c, i) => `${i + 1}. *${c.title}* (${c.subtitle}) — ${c.price.toFixed(2)} ₼`).join('\n');
      const text = `Salam *${state.brand.name}*! 👋\n${user ? `👤 *Müştəri:* ${user.name} (${user.phone})\n` : ''}Səbətimdəki məhsulları sifariş etmək istəyirəm:\n\n${lines}\n\n🎁 *Hədiyyə qutusu:* ${box.name}\n💰 *Cəmi məbləğ:* ${sum.toFixed(2)} AZN`;
      window.open(`https://wa.me/${state.brand.whatsapp}?text=${encodeURIComponent(text)}`, '_blank');
    }

    // Customer Registration, Login & Personal Cabinet
    function getCurrentUser() { return state.currentUserId ? state.users.find(u => u.id === state.currentUserId) || null : null; }

    function openUserModal() {
      const zSel = document.getElementById('reg-zodiac');
      if (zSel && zSel.options.length === 0) {
        zSel.innerHTML = ZODIAC_SIGNS.map(z => `<option value="${z.id}">${z.symbol} ${z.name}</option>`).join('');
      }
      renderUserModalView();
      document.getElementById('user-modal').classList.remove('hidden');
    }

    function switchUserAuthTab(mode) {
      const isLogin = mode === 'login';
      document.getElementById('user-login-form').classList.toggle('hidden', !isLogin);
      document.getElementById('user-register-form').classList.toggle('hidden', isLogin);
      document.getElementById('utab-login').className = isLogin ? 'py-2 rounded-xl text-xs font-bold navy-gold-btn' : 'py-2 rounded-xl text-xs font-bold';
      document.getElementById('utab-register').className = !isLogin ? 'py-2 rounded-xl text-xs font-bold navy-gold-btn' : 'py-2 rounded-xl text-xs font-bold';
    }

    function handleUserRegister(e) {
      e.preventDefault();
      const name = document.getElementById('reg-name').value.trim();
      const phone = document.getElementById('reg-phone').value.trim();
      const email = document.getElementById('reg-email').value.trim();
      const zodiacId = document.getElementById('reg-zodiac').value;
      const password = document.getElementById('reg-password').value;

      if (state.users.some(u => u.phone === phone || (email && u.email === email))) {
        showToast('Bu telefon və ya e-poçt artıq qeydiyyatdan keçib.', 'error');
        return;
      }
      const newUser = {
        id: 'usr-' + Date.now(),
        name,
        phone,
        email,
        zodiacId,
        password,
        avatarDataUrl: '',
        bio: 'MIRAVARI icmasının üzvü — təbii mirvari və daş həvəskarı.',
        occasionType: 'Ad günü',
        occasionDate: getUpcomingIsoDate(15),
        occasionTitle: 'Ad Günü Arzum',
        isPublic: true,
        selectedGift: {
          source: 'collection',
          itemId: state.collection[0]?.id || 'col-1',
          title: state.collection[0]?.title || 'Kraliça Mirvari Boyunbağı & Qolbaq Dəsti',
          price: Number(state.collection[0]?.price || 115),
          summary: state.collection[0]?.setType || 'Mirvari Kolleksiyası',
          stones: state.collection[0]?.stones || ['pearl-white-aaa']
        },
        giftReservation: null,
        savedDesigns: [],
        orders: []
      };
      state.users.unshift(newUser);
      state.currentUserId = newUser.id;
      saveState();
      renderBrandIdentity();
      renderUserModalView();
      renderSocialSection();
      showToast(`Xoş gəldiniz, ${name}! Sosial hədiyyə profiliniz yaradıldı ✨`);
    }

    function handleUserLogin(e) {
      e.preventDefault();
      const iden = document.getElementById('login-identifier').value.trim().toLowerCase();
      const pass = document.getElementById('login-password').value;
      const user = state.users.find(u => (u.phone.toLowerCase() === iden || (u.email && u.email.toLowerCase() === iden)) && u.password === pass);
      if (!user) { showToast('Telefon/e-poçt və ya şifrə yanlışdır.', 'error'); return; }
      state.currentUserId = user.id;
      saveState();
      renderBrandIdentity();
      renderUserModalView();
      renderSocialSection();
      showToast(`Xoş gəldiniz, ${user.name}! 👋`);
    }

    function logoutUser() {
      state.currentUserId = null;
      saveState();
      renderBrandIdentity();
      renderUserModalView();
      renderSocialSection();
      showToast('Hesabdan çıxış edildi.');
    }

    function handleUserAvatarUpload(e) {
      const f = e.target.files[0];
      const user = getCurrentUser();
      if (!f || !user) return;
      compressUploadedImage(f, 220, dataUrl => {
        user.avatarDataUrl = dataUrl;
        saveState();
        renderUserModalView();
        renderSocialSection();
        showToast('Profil şəkli yeniləndi! 📷');
      });
    }

    function buildGiftChoiceOptionsForUser(user) {
      const options = [];
      const { filledCount, total } = calculateConstructorPrice();
      if (filledCount > 0) {
        options.push({
          key: 'current_constructor',
          label: `✨ Cari Konstruktor Dizaynı (${state.jewelryType === 'bracelet' ? 'Biləklik' : 'Boyunbağı'}, ${state.lengthCm}sm) — ${total.toFixed(2)} ₼`
        });
      }
      (user.savedDesigns || []).forEach((d, idx) => {
        options.push({
          key: `saved_${idx}`,
          label: `❤️ Saxlanılan: ${d.title} — ${Number(d.total || 0).toFixed(2)} ₼`
        });
      });
      state.collection.forEach(item => {
        options.push({
          key: `col_${item.id}`,
          label: `💎 Kolleksiya: ${item.title} — ${Number(item.price).toFixed(2)} ₼`
        });
      });
      return options;
    }

    function saveUserSocialProfile() {
      const user = getCurrentUser();
      if (!user) return;

      user.bio = document.getElementById('cab-bio').value.trim();
      user.occasionType = document.getElementById('cab-occasion-type').value;
      user.occasionDate = document.getElementById('cab-occasion-date').value;
      user.occasionTitle = document.getElementById('cab-occasion-title').value.trim();
      user.isPublic = document.getElementById('cab-is-public').checked;

      const choiceKey = document.getElementById('cab-gift-choice').value;
      if (choiceKey === 'current_constructor') {
        const { filledCount, total } = calculateConstructorPrice();
        user.selectedGift = {
          source: 'constructor',
          itemId: 'custom-' + Date.now(),
          title: `Fərdi ${state.jewelryType === 'bracelet' ? 'Biləklik' : 'Boyunbağı'} (${state.lengthCm} sm, ${state.beadMm}mm)`,
          price: total,
          summary: `${filledCount} daş • ${state.lengthCm} sm`,
          jewelryType: state.jewelryType,
          lengthCm: state.lengthCm,
          beadMm: state.beadMm,
          claspId: state.claspId,
          slots: [...state.slots],
          stones: [...new Set(state.slots.filter(Boolean))]
        };
      } else if (choiceKey && choiceKey.startsWith('saved_')) {
        const idx = parseInt(choiceKey.replace('saved_', ''), 10);
        const saved = (user.savedDesigns || [])[idx];
        if (saved) {
          user.selectedGift = {
            source: 'saved',
            itemId: 'saved-' + idx,
            title: saved.title,
            price: Number(saved.total || 0),
            summary: `Saxlanılmış fərdi dizayn • ${saved.date}`,
            jewelryType: saved.jewelryType,
            lengthCm: saved.lengthCm,
            beadMm: saved.beadMm,
            claspId: saved.claspId,
            slots: saved.slots || [],
            stones: [...new Set((saved.slots || []).filter(Boolean))]
          };
        }
      } else if (choiceKey && choiceKey.startsWith('col_')) {
        const colId = choiceKey.replace('col_', '');
        const colItem = state.collection.find(c => c.id === colId);
        if (colItem) {
          user.selectedGift = {
            source: 'collection',
            itemId: colItem.id,
            title: colItem.title,
            price: Number(colItem.price),
            summary: `${colItem.setType} • Hazır Kolleksiya`,
            stones: colItem.stones || []
          };
        }
      }

      saveState();
      renderSocialSection();
      showToast('Profiliniz, özəl gününüz və seçdiyiniz hədiyyə yadda saxlanıldı! 🎁');
    }

    function renderUserModalView() {
      const user = getCurrentUser();
      const authView = document.getElementById('user-auth-view');
      const cabView = document.getElementById('user-cabinet-view');

      if (!user) {
        authView.classList.remove('hidden');
        cabView.classList.add('hidden');
        document.getElementById('user-modal-title').textContent = 'Müştəri Qeydiyyatı & Giriş';
        return;
      }
      authView.classList.add('hidden');
      cabView.classList.remove('hidden');
      document.getElementById('user-modal-title').textContent = 'Şəxsi Müştəri Kabineti & Sosial Profil';

      const zObj = ZODIAC_SIGNS.find(z => z.id === user.zodiacId) || ZODIAC_SIGNS[0];
      const initials = user.name.split(' ').map(p => p[0]).slice(0, 2).join('').toUpperCase();
      document.getElementById('cab-avatar-preview').innerHTML = user.avatarDataUrl
        ? `<img src="${user.avatarDataUrl}" alt="${user.name}" class="w-full h-full object-cover" />`
        : initials;
      document.getElementById('cab-user-name').textContent = user.name;
      document.getElementById('cab-user-meta').textContent = `${user.phone} ${user.email ? '• ' + user.email : ''} • ${zObj.symbol} ${zObj.name} bürcü`;

      document.getElementById('cab-bio').value = user.bio || '';
      document.getElementById('cab-occasion-type').value = user.occasionType || 'Ad günü';
      document.getElementById('cab-occasion-date').value = user.occasionDate || getUpcomingIsoDate(14);
      document.getElementById('cab-occasion-title').value = user.occasionTitle || '';
      document.getElementById('cab-is-public').checked = user.isPublic !== false;

      const giftSelect = document.getElementById('cab-gift-choice');
      const choices = buildGiftChoiceOptionsForUser(user);
      giftSelect.innerHTML = choices.map(c => `<option value="${c.key}">${c.label}</option>`).join('');
      if (user.selectedGift?.source === 'collection' && user.selectedGift?.itemId) {
        const matchKey = `col_${user.selectedGift.itemId}`;
        if ([...giftSelect.options].some(o => o.value === matchKey)) giftSelect.value = matchKey;
      } else if (user.selectedGift?.source === 'constructor') {
        if ([...giftSelect.options].some(o => o.value === 'current_constructor')) giftSelect.value = 'current_constructor';
      }

      const designsEl = document.getElementById('cab-saved-designs');
      designsEl.innerHTML = (!user.savedDesigns || user.savedDesigns.length === 0)
        ? `<div class="text-xs opacity-65 p-3 rounded-xl lux-subtle">Hələ saxlanılmış fərdi dizaynınız yoxdur.</div>`
        : user.savedDesigns.map((d, idx) => `
            <div class="p-3 rounded-xl lux-subtle flex items-center justify-between gap-2 text-xs">
              <div>
                <div class="font-bold">${d.title}</div>
                <div class="opacity-70">${d.date} • ${Number(d.total).toFixed(2)} ₼</div>
              </div>
              <button onclick="loadSavedDesign(${idx})" class="px-3 py-1.5 rounded-lg navy-gold-btn">Yüklə</button>
            </div>
          `).join('');

      const ordersEl = document.getElementById('cab-order-history');
      ordersEl.innerHTML = (!user.orders || user.orders.length === 0)
        ? `<div class="text-xs opacity-65 p-3 rounded-xl lux-subtle">Sifariş tarixçəsi boşdur.</div>`
        : user.orders.map(o => `
            <div class="p-3 rounded-xl lux-subtle flex items-center justify-between gap-2 text-xs">
              <div><div class="font-bold">${o.summary}</div><div class="opacity-70">${o.date}</div></div>
              <span class="font-bold gold-gradient-text">${Number(o.total).toFixed(2)} ₼</span>
            </div>
          `).join('');
    }

    function saveCurrentDesignToUser() {
      const user = getCurrentUser();
      if (!user) { showToast('Dizaynı yadda saxlamaq üçün əvvəlcə kabinetə daxil olun.'); openUserModal(); return; }
      const { filledCount, total } = calculateConstructorPrice();
      if (filledCount === 0) { showToast('Boş dizayn yadda saxlanılmır.', 'error'); return; }
      user.savedDesigns = user.savedDesigns || [];
      user.savedDesigns.unshift({
        date: new Date().toLocaleDateString('az-AZ'),
        title: `${state.jewelryType === 'bracelet' ? 'Biləklik' : 'Boyunbağı'} (${state.lengthCm}sm, ${filledCount} daş)`,
        jewelryType: state.jewelryType, lengthCm: state.lengthCm, beadMm: state.beadMm, claspId: state.claspId, slots: [...state.slots], total
      });
      saveState();
      showToast('Dizayn şəxsi kabinetinizdə saxlanıldı! ❤️');
    }

    function loadSavedDesign(idx) {
      const user = getCurrentUser();
      const d = user?.savedDesigns?.[idx];
      if (!d) return;
      pushHistory();
      state.jewelryType = d.jewelryType; state.lengthCm = d.lengthCm; state.beadMm = d.beadMm; state.claspId = d.claspId;
      recalculateSlots();
      state.slots = state.slots.map((_, i) => d.slots[i] || null);
      saveState();
      closeModal('user-modal');
      switchTab('constructor');
      renderConstructor();
      showToast('Saxlanılmış dizayn konstruktora yükləndi! ✨');
    }

    function applyUserZodiacNow() {
      const user = getCurrentUser();
      if (!user) return;
      closeModal('user-modal');
      state.activeZodiacId = user.zodiacId;
      buildZodiacBracelet(user.zodiacId);
    }

    // Admin Panel Functions
    function handleAdminTrigger() {
      if (state.isAdminAuthenticated) openAdminPanel();
      else {
        const inp = document.getElementById('admin-pass-input');
        if (inp) { inp.value = ''; inp.type = 'password'; }
        document.getElementById('admin-login-modal').classList.remove('hidden');
      }
    }

    function verifyAdminPassword(e) {
      e.preventDefault();
      const entered = document.getElementById('admin-pass-input').value.trim();
      if (entered === state.adminPassword) {
        state.isAdminAuthenticated = true;
        sessionStorage.setItem('miravari_admin_auth', '1');
        closeModal('admin-login-modal');
        renderBrandIdentity();
        openAdminPanel();
        showToast('Admin panelə xoş gəldiniz! 🔓');
      } else {
        showToast('Admin şifrəsi yanlışdır!', 'error');
      }
    }

    function logoutAdmin() {
      state.isAdminAuthenticated = false;
      sessionStorage.removeItem('miravari_admin_auth');
      closeModal('admin-modal');
      renderBrandIdentity();
      showToast('Admin panel kilidləndi 🔒');
    }

    function changeAdminPassword() {
      const np = document.getElementById('adm-new-password').value.trim();
      if (np.length < 4) { showToast('Yeni şifrə ən azı 4 simvol olmalıdır.', 'error'); return; }
      state.adminPassword = np;
      document.getElementById('adm-new-password').value = '';
      saveState();
      showToast('Admin şifrəsi uğurla yeniləndi! 🔐');
    }

    function openAdminPanel() {
      syncAdminInputs();
      switchAdminTab('stones');
      document.getElementById('admin-modal').classList.remove('hidden');
    }

    function switchAdminTab(tab) {
      document.querySelectorAll('.admin-panel-section').forEach(el => el.classList.add('hidden'));
      document.getElementById(`admin-tab-${tab}`).classList.remove('hidden');
      document.querySelectorAll('.atab-btn').forEach(btn => {
        btn.className = btn.dataset.atab === tab
          ? 'atab-btn px-3.5 py-2 rounded-xl text-xs font-semibold navy-gold-btn'
          : 'atab-btn px-3.5 py-2 rounded-xl text-xs font-semibold gold-outline-btn';
      });
      if (tab === 'stones') renderAdminStonesList();
      if (tab === 'collection') renderAdminCollectionList();
      if (tab === 'clasps') renderAdminClaspsAndBoxes();
      if (tab === 'users') renderAdminUsersList();
    }

    function syncAdminInputs() {
      const fPreset = FONT_PRESETS[state.fontPresetId] || FONT_PRESETS.classic;
      document.getElementById('adm-font-select').value = fPreset.id;
      document.getElementById('adm-active-font-tag').textContent = fPreset.label;
      document.getElementById('adm-active-theme-tag').textContent = state.theme.label || 'Atelye Tonu';

      document.getElementById('adm-brand-name').value = state.brand.name;
      document.getElementById('adm-brand-sub').value = state.brand.sub;
      document.getElementById('adm-whatsapp').value = state.brand.whatsapp;
      document.getElementById('adm-address').value = state.brand.address;
      document.getElementById('adm-ig').value = state.brand.instagram;
      document.getElementById('adm-tt').value = state.brand.tiktok;
      document.getElementById('adm-yt').value = state.brand.youtube;
      document.getElementById('adm-about-text').value = state.brand.aboutText;
      document.getElementById('adm-color-bg').value = state.theme.bgPrimary;
      document.getElementById('adm-color-card').value = state.theme.bgCard;
      document.getElementById('adm-color-gold').value = state.theme.accentGold;
      document.getElementById('sync-api-key').value = state.cloud.apiKey || '';
      document.getElementById('sync-bin-id').value = state.cloud.binId || '';
    }

    let pendingNewStonePhoto = '';
    function handleNewStonePhoto(e) {
      const f = e.target.files[0];
      if (!f) return;
      compressUploadedImage(f, 180, dataUrl => {
        pendingNewStonePhoto = dataUrl;
        document.getElementById('new-stone-photo-label').textContent = '✓ Şəkil Hazırdır';
      });
    }

    function addNewStoneAdmin() {
      const name = document.getElementById('new-stone-name').value.trim();
      const category = document.getElementById('new-stone-cat').value;
      const basePrice = parseFloat(document.getElementById('new-stone-price').value);
      const color1 = document.getElementById('new-stone-color1').value;
      const color2 = document.getElementById('new-stone-color2').value;
      const colorGroup = document.getElementById('new-stone-colorGroup').value;
      const zodiacs = (document.getElementById('new-stone-zodiacs').value.trim() || 'Bütün Bürclər').split(',').map(s => s.trim());
      const origin = document.getElementById('new-stone-origin').value.trim() || 'Təbii zərgərlik materialı';
      const benefits = document.getElementById('new-stone-benefits').value.trim() || 'Xüsusi zərgərlik dizaynı üçün seçilmiş detal.';

      if (!name || isNaN(basePrice) || basePrice <= 0) { showToast('Ad və düzgün qiymət daxil edin.', 'error'); return; }
      const id = 'custom-' + Date.now();
      state.stones.unshift({
        id, name, category, colorGroup, basePrice, inStock: true, color1, color2,
        pattern: category === 'pearl' ? 'pearl' : 'sparkle',
        energyTag: category === 'charm' ? 'Xüsusi Çarm' : 'Təbii Enerji',
        incompatibleWith: [], customImage: pendingNewStonePhoto || '',
        zodiacs, origin, benefits, contraindications: 'Xüsusi əks-göstərişi yoxdur.', pairings: 'Bütün daşlarla uyğundur.', cleaning: 'Yumşaq parça ilə silin.'
      });
      pendingNewStonePhoto = '';
      document.getElementById('new-stone-photo-label').textContent = '📷 Real Şəkil Yüklə';
      document.getElementById('new-stone-name').value = '';
      document.getElementById('new-stone-price').value = '';
      preloadAllStoneImages();
      saveState();
      renderAdminStonesList();
      renderStonePalette();
      showToast(`"${name}" əlavə edildi! ✨`);
    }

    function renderAdminStonesList() {
      const q = (document.getElementById('admin-stone-search')?.value || '').toLowerCase();
      const filtered = state.stones.filter(s => s.name.toLowerCase().includes(q));
      document.getElementById('admin-stones-list').innerHTML = filtered.map(s => `
        <div class="p-3 rounded-2xl lux-subtle flex flex-wrap items-center justify-between gap-3">
          <div class="flex items-center gap-3">
            <div class="w-10 h-10 rounded-full shrink-0" style="${getStoneSwatchStyle(s)}"></div>
            <div>
              <div class="text-xs font-bold">${s.name}</div>
              <div class="text-[10px] opacity-70">${s.category === 'charm' ? 'Çarm/Detal' : s.category === 'pearl' ? 'Mirvari' : 'Daş'}</div>
            </div>
          </div>
          <div class="flex items-center gap-2">
            <label class="px-2.5 py-1.5 rounded-lg gold-outline-btn text-[11px] font-semibold cursor-pointer">
              📷 Şəkil
              <input type="file" accept="image/*" onchange="updateExistingStonePhoto('${s.id}', event)" class="hidden" />
            </label>
            <input type="number" step="0.1" value="${s.basePrice}" onchange="updateStonePrice('${s.id}', this.value)" class="w-20 px-2 py-1.5 rounded-lg bg-white/85 text-[#0f192b] border border-[#c8a45d]/40 text-xs font-bold" />
            <span class="text-xs font-semibold">₼</span>
            <button onclick="toggleStoneStock('${s.id}')" class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold ${
              s.inStock ? 'bg-emerald-600/20 text-emerald-700' : 'bg-red-600/20 text-red-700'
            }">${s.inStock ? 'Stokda var' : 'Bitib'}</button>
            <button onclick="deleteStoneAdmin('${s.id}')" class="px-2 py-1.5 rounded-lg bg-red-600/15 text-red-600 text-xs font-bold">🗑</button>
          </div>
        </div>
      `).join('');
    }

    function updateExistingStonePhoto(id, e) {
      const f = e.target.files[0];
      const st = state.stones.find(s => s.id === id);
      if (!f || !st) return;
      compressUploadedImage(f, 180, dataUrl => {
        st.customImage = dataUrl;
        preloadAllStoneImages();
        saveState();
        renderAdminStonesList();
        renderConstructor();
        showToast(`"${st.name}" şəkli yeniləndi!`);
      });
    }

    function updateStonePrice(id, val) {
      const st = state.stones.find(s => s.id === id);
      const p = parseFloat(val);
      if (st && !isNaN(p) && p >= 0) { st.basePrice = p; saveState(); renderStonePalette(); renderConstructorSummary(); showToast(`"${st.name}" qiyməti ${p.toFixed(2)} ₼ edildi.`); }
    }

    function toggleStoneStock(id) {
      const st = state.stones.find(s => s.id === id);
      if (st) { st.inStock = !st.inStock; saveState(); renderAdminStonesList(); renderStonePalette(); }
    }

    function deleteStoneAdmin(id) {
      if (state.stones.length <= 3) return;
      state.stones = state.stones.filter(s => s.id !== id);
      saveState();
      renderAdminStonesList();
      renderStonePalette();
    }

    let pendingColImg = '';
    function handleNewColImage(e) {
      const f = e.target.files[0];
      if (!f) return;
      compressUploadedImage(f, 450, dataUrl => {
        pendingColImg = dataUrl;
        document.getElementById('new-col-img-label').textContent = '✓ Şəkil Hazırdır';
      });
    }

    function addNewCollectionItem() {
      const title = document.getElementById('new-col-title').value.trim();
      const price = parseFloat(document.getElementById('new-col-price').value);
      const setType = document.getElementById('new-col-settype').value;
      const desc = document.getElementById('new-col-desc').value.trim() || 'MIRAVARI əl işi kolleksiya məhsulu.';
      if (!title || isNaN(price)) { showToast('Məhsul adı və qiymətini daxil edin.', 'error'); return; }
      state.collection.unshift({ id: 'col-' + Date.now(), title, price, setType, series: title.toLowerCase().includes('mirvari') ? 'Mirvari' : 'Daş', desc, stones: ['pearl-white-aaa', 'charm-gold-rondelle'], image: pendingColImg });
      pendingColImg = '';
      document.getElementById('new-col-img-label').textContent = '📷 Məhsul Şəkli Yüklə';
      document.getElementById('new-col-title').value = '';
      document.getElementById('new-col-price').value = '';
      document.getElementById('new-col-desc').value = '';
      saveState();
      renderAdminCollectionList();
      renderCollectionSection();
      showToast('Kolleksiyaya əlavə olundu! 💎');
    }

    function renderAdminCollectionList() {
      document.getElementById('admin-collection-list').innerHTML = state.collection.map(item => `
        <div class="p-3.5 rounded-2xl lux-subtle flex flex-wrap items-center justify-between gap-3">
          <div><div class="text-sm font-bold">${item.title}</div><div class="text-xs opacity-75">${item.setType} • ${item.desc}</div></div>
          <div class="flex items-center gap-2">
            <input type="number" step="1" value="${item.price}" onchange="updateCollectionPrice('${item.id}', this.value)" class="w-24 px-2.5 py-1.5 rounded-lg bg-white/85 text-[#0f192b] border border-[#c8a45d]/40 text-xs font-bold" />
            <span class="text-xs font-bold">₼</span>
            <button onclick="deleteCollectionItem('${item.id}')" class="px-2.5 py-1.5 rounded-lg bg-red-600/15 text-red-600 text-xs font-bold">🗑</button>
          </div>
        </div>
      `).join('');
    }

    function updateCollectionPrice(id, val) {
      const it = state.collection.find(c => c.id === id);
      const p = parseFloat(val);
      if (it && !isNaN(p)) { it.price = p; saveState(); renderCollectionSection(); showToast('Kolleksiya qiyməti yeniləndi.'); }
    }

    function deleteCollectionItem(id) {
      state.collection = state.collection.filter(c => c.id !== id);
      saveState();
      renderAdminCollectionList();
      renderCollectionSection();
    }

    function renderAdminClaspsAndBoxes() {
      document.getElementById('admin-clasps-list').innerHTML = state.clasps.map(c => `
        <div class="p-3 rounded-2xl lux-subtle flex items-center justify-between gap-2">
          <span class="text-xs font-semibold">${c.name}</span>
          <input type="number" step="1" value="${c.price}" onchange="updateClaspPrice('${c.id}', this.value)" class="w-20 px-2 py-1 rounded-lg bg-white/85 text-[#0f192b] border border-[#c8a45d]/40 text-xs font-bold" />
        </div>
      `).join('');
      document.getElementById('admin-boxes-list').innerHTML = state.giftBoxes.map(b => `
        <div class="p-3 rounded-2xl lux-subtle flex items-center justify-between gap-2">
          <span class="text-xs font-semibold">${b.name}</span>
          <input type="number" step="1" value="${b.price}" onchange="updateBoxPrice('${b.id}', this.value)" class="w-20 px-2 py-1 rounded-lg bg-white/85 text-[#0f192b] border border-[#c8a45d]/40 text-xs font-bold" />
        </div>
      `).join('');
    }

    function updateClaspPrice(id, val) {
      const c = state.clasps.find(x => x.id === id);
      const p = parseFloat(val);
      if (c && !isNaN(p)) { c.price = p; saveState(); renderConstructor(); showToast('Bağlanc qiyməti yeniləndi.'); }
    }

    function updateBoxPrice(id, val) {
      const b = state.giftBoxes.find(x => x.id === id);
      const p = parseFloat(val);
      if (b && !isNaN(p)) { b.price = p; saveState(); renderConstructor(); showToast('Qutu qiyməti yeniləndi.'); }
    }

    function handleLogoUpload(e) {
      const f = e.target.files[0];
      if (!f) return;
      compressUploadedImage(f, 260, dataUrl => {
        state.brand.logoDataUrl = dataUrl;
        saveState();
        renderBrandIdentity();
        showToast('Yeni loqo yükləndi və konstruktorun mərkəzində yerləşdirildi! 🖼️');
      });
    }

    function resetDefaultLogo() {
      state.brand.logoDataUrl = '';
      saveState();
      renderBrandIdentity();
      showToast('Orijinal MIRAVARI loqosu bərpa edildi.');
    }

    function saveBrandAndSettings() {
      state.fontPresetId = document.getElementById('adm-font-select').value;
      state.brand.name = document.getElementById('adm-brand-name').value.trim() || 'MIRAVARI';
      state.brand.sub = document.getElementById('adm-brand-sub').value.trim() || 'JEWELLERY & PEARLS';
      state.brand.whatsapp = document.getElementById('adm-whatsapp').value.trim().replace(/\D/g, '') || '994998325060';
      state.brand.address = document.getElementById('adm-address').value.trim();
      state.brand.instagram = document.getElementById('adm-ig').value.trim();
      state.brand.tiktok = document.getElementById('adm-tt').value.trim();
      state.brand.youtube = document.getElementById('adm-yt').value.trim();
      state.brand.aboutText = document.getElementById('adm-about-text').value;
      applyFontPreset(state.fontPresetId, false);
      saveState();
      renderBrandIdentity();
      showToast('Bütün brend, şrift, rəng və məlumat ayarları yadda saxlanıldı! 💾');
    }

    function renderAdminUsersList() {
      document.getElementById('admin-users-count').textContent = state.users.length;
      document.getElementById('admin-users-list').innerHTML = state.users.length === 0
        ? `<div class="text-xs opacity-65">Hələ qeydiyyatdan keçmiş müştəri yoxdur.</div>`
        : state.users.map(u => `
            <div class="p-3 rounded-xl lux-subtle text-xs flex justify-between items-center">
              <div><div class="font-bold">${u.name}</div><div class="opacity-75">${u.phone} • ${u.occasionType || 'İstifadəçi'}</div></div>
              <span class="font-semibold">${(u.savedDesigns || []).length} dizayn</span>
            </div>
          `).join('');
    }

    function exportBackupJSON() {
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url; a.download = `miravari-yedek-${new Date().toISOString().slice(0, 10)}.json`;
      a.click(); URL.revokeObjectURL(url);
      showToast('Yedək JSON faylı endirildi! ⬇️');
    }

    function importBackupJSON(e) {
      const f = e.target.files[0];
      if (!f) return;
      const r = new FileReader();
      r.onload = ev => {
        try {
          const imported = JSON.parse(ev.target.result);
          state = { ...state, ...imported };
          preloadAllStoneImages();
          saveState();
          applyFontPreset(state.fontPresetId, false);
          applyThemeVariables();
          renderBrandIdentity();
          renderConstructor();
          renderSocialSection();
          showToast('Yedək məlumatlar bərpa edildi! ⬆️');
        } catch (err) { showToast('JSON faylı oxunmadı.', 'error'); }
      };
      r.readAsText(f);
    }

    async function saveCloudConfigAndPush() {
      const apiKey = document.getElementById('sync-api-key').value.trim();
      const binId = document.getElementById('sync-bin-id').value.trim();
      state.cloud = { apiKey, binId };
      saveState();
      if (!apiKey || !binId) { showToast('Bulud ayarları saxlanıldı.'); return; }
      try {
        const res = await fetch(`https://api.jsonbin.io/v3/b/${binId}`, {
          method: 'PUT',
          headers: { 'Content-Type': 'application/json', 'X-Master-Key': apiKey },
          body: JSON.stringify({
            fontPresetId: state.fontPresetId,
            brand: state.brand,
            theme: state.theme,
            stones: state.stones,
            clasps: state.clasps,
            giftBoxes: state.giftBoxes,
            collection: state.collection,
            users: state.users
          })
        });
        if (res.ok) showToast('Buluda sinxronizasiya tamamlandı! ☁️');
        else showToast('JSONBin cavab xətası.', 'error');
      } catch (err) { showToast('Şəbəkə xətası.', 'error'); }
    }

    async function pullFromCloud() {
      const apiKey = document.getElementById('sync-api-key').value.trim() || state.cloud.apiKey;
      const binId = document.getElementById('sync-bin-id').value.trim() || state.cloud.binId;
      if (!apiKey || !binId) { showToast('API Key və Bin ID daxil edin.', 'error'); return; }
      try {
        const res = await fetch(`https://api.jsonbin.io/v3/b/${binId}/latest`, { headers: { 'X-Master-Key': apiKey } });
        const data = await res.json();
        if (data && data.record) {
          state = { ...state, ...data.record, cloud: { apiKey, binId } };
          preloadAllStoneImages();
          saveState();
          applyFontPreset(state.fontPresetId, false);
          applyThemeVariables();
          renderBrandIdentity();
          renderConstructor();
          renderSocialSection();
          showToast('Buluddan ən son məlumatlar çəkildi! ☁️');
        }
      } catch (err) { showToast('Buluddan çəkmə mümkün olmadı.', 'error'); }
    }

    function closeModal(id) { document.getElementById(id).classList.add('hidden'); }

    window.addEventListener('DOMContentLoaded', () => {
      loadState();
      applyFontPreset(state.fontPresetId, false);
      applyThemeVariables();
      renderBrandIdentity();
      updateCartBadge();
      switchTab('constructor');
      renderConstructor();
    });
  </script>
</body>
</html>
