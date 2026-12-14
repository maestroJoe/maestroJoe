<!DOCTYPE html><html lang="en"><head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>maestroJoe@tty1 — Vintage Terminal GitHub README</title>
  <script src="https://cdn.tailwindcss.com?plugins=forms,container-queries"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            'primary': '#FFF3B0',
            'on-primary': '#1A3138',
            'primary-container': '#335C67',
            'on-primary-container': '#FFF3B0',
            'secondary': '#F8CA7A',
            'on-secondary': '#1A3138',
            'secondary-container': '#E09F3E',
            'on-secondary-container': '#1A3138',
            'surface': '#1F3B43',
            'surface-container-lowest': '#294B54',
            'surface-container-low': '#335C67',
            'surface-container': '#24424A',
            'on-surface': '#FFF3B0',
            'on-surface-variant': '#EFE6B8',
            'outline': '#E09F3E',
            'outline-variant': '#527A85',
          },
          fontFamily: {
            'display': ['"IBM Plex Mono"', 'monospace'],
            'headline': ['"IBM Plex Mono"', 'monospace'],
            'body': ['"IBM Plex Mono"', 'monospace'],
            'label': ['"Reddit Mono"', 'monospace'],
          },
          fontSize: {
            'display-lg': ['40px', { lineHeight: '48px', letterSpacing: '-0.5px', fontWeight: '700' }],
            'display-lg-mobile': ['28px', { lineHeight: '34px', letterSpacing: '-0.25px', fontWeight: '700' }],
            'headline-lg': ['28px', { lineHeight: '36px', letterSpacing: '-0.25px', fontWeight: '700' }],
            'headline-md': ['22px', { lineHeight: '28px', letterSpacing: '0px', fontWeight: '700' }],
            'title-lg': ['18px', { lineHeight: '26px', letterSpacing: '0px', fontWeight: '700' }],
            'body-lg': ['16px', { lineHeight: '26px', letterSpacing: '0px', fontWeight: '400' }],
            'body-md': ['14px', { lineHeight: '22px', letterSpacing: '0px', fontWeight: '400' }],
            'label-lg': ['13px', { lineHeight: '18px', letterSpacing: '0.5px', fontWeight: '600' }],
            'label-sm': ['12px', { lineHeight: '16px', letterSpacing: '0.6px', fontWeight: '500' }],
          },
          spacing: {
            'gutter-xs': '4px',
            'gutter-sm': '8px',
            'gutter-md': '16px',
            'gutter-lg': '24px',
            'gutter-xl': '32px',
            'page-margin': '32px',
          },
        },
      },
    };
  </script>
  <link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:ital,wght@0,400;0,500;0,600;0,700;1,400&amp;family=Reddit+Mono:wght@500;600&amp;display=swap" rel="stylesheet">
  <link href="https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:wght,FILL@100..700,0..1&amp;display=block" rel="stylesheet">
  <style>
    .material-symbols-outlined { display: inline-block; width: 1em; height: 1em; line-height: 1 !important; box-sizing: content-box; overflow: hidden; white-space: nowrap; direction: ltr; vertical-align: middle; }
    [hidden] { display: none !important; }
    .crt-scanlines {
      background-image: repeating-linear-gradient(
        to bottom,
        rgba(96, 165, 250, 0.03) 0px,
        rgba(96, 165, 250, 0.03) 1px,
        transparent 1px,
        transparent 3px
      );
    }
    @keyframes crtPowerOn {
      0% {
        transform: scale(0.02, 0.008);
        filter: brightness(4) contrast(2) saturate(0);
        opacity: 0.4;
      }
      28% {
        transform: scale(1.04, 0.014);
        filter: brightness(3) contrast(1.8) saturate(0.2);
        opacity: 1;
      }
      62% {
        transform: scale(1, 1.03);
        filter: brightness(1.6) contrast(1.25) saturate(0.85);
        opacity: 1;
      }
      85% {
        transform: scale(1, 0.99);
        filter: brightness(1.15) contrast(1.08);
        opacity: 1;
      }
      100% {
        transform: scale(1, 1);
        filter: brightness(1) contrast(1);
        opacity: 1;
      }
    }
    .crt-tv-on {
      animation: crtPowerOn 680ms cubic-bezier(0.22, 1, 0.36, 1) forwards;
      transform-origin: center center;
    }
    @keyframes spinVinyl {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }
    .vinyl-spin {
      animation: spinVinyl 3.6s linear infinite;
    }
    .vinyl-paused {
      animation-play-state: paused;
    }
  </style>
</head>
<body class="bg-surface text-on-surface antialiased crt-scanlines">
  <div id="top" class="min-h-[1024px] py-gutter-xl px-page-margin" data-stitch-vh="min-h-[1024px]===min-h-screen">
    <main class="max-w-5xl mx-auto bg-surface-container-lowest border border-primary flex flex-col">

      <!-- TERMINAL WINDOW CHROME -->
      <header class="bg-surface-container border-b-2 border-outline px-gutter-lg py-gutter-sm flex flex-wrap items-center justify-between gap-gutter-md">
        <div class="flex items-center gap-gutter-md">
          <div class="flex items-center gap-gutter-xs" aria-hidden="true">
            <span class="inline-block w-3 h-3 bg-secondary-container"></span>
            <span class="inline-block w-3 h-3 bg-primary-container"></span>
            <span class="inline-block w-3 h-3 border border-on-surface"></span>
          </div>
          <span class="font-label text-label-sm text-on-surface uppercase" data-design-text-token="label-sm">
            maestroJoe@shillong-rig:~ — bash (80x24)
          </span>
        </div>
        <nav class="flex flex-wrap items-center gap-gutter-lg">
          <a href="#whoami" class="font-label text-label-sm text-on-surface uppercase hover:text-primary" data-design-text-token="label-sm">01.whoami</a>
          <a href="#git-log" class="font-label text-label-sm text-on-surface uppercase hover:text-primary" data-design-text-token="label-sm">02.git_log</a>
          <a href="#projects" class="font-label text-label-sm text-on-surface uppercase hover:text-primary" data-design-text-token="label-sm">03.projects</a>
          <a href="#hobbies" class="font-label text-label-sm text-on-surface uppercase hover:text-primary" data-design-text-token="label-sm">04.hobbies</a>
          <a href="#tech-stack" class="font-label text-label-sm text-on-surface uppercase hover:text-primary" data-design-text-token="label-sm">05.stack</a>
        </nav>
      </header>

      <!-- TERMINAL BODY -->
      <div class="p-gutter-xl flex flex-col gap-gutter-xl">

        <!-- SECTION 1: $ whoami --verbose -->
        <section id="whoami" class="grid grid-cols-1 lg:grid-cols-12 gap-gutter-lg border-b border-outline pb-gutter-xl items-center">
          <!-- Left Terminal Output (7 cols) -->
          <div class="lg:col-span-7 flex flex-col justify-between gap-gutter-lg">
            <div class="flex flex-col gap-gutter-md">
              <div class="flex flex-wrap items-center gap-gutter-sm">
                <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">$ whoami --verbose</span>
                <span class="px-gutter-sm py-gutter-xs bg-surface-container border border-outline font-label text-label-sm text-secondary uppercase" data-design-text-token="label-sm">[ROCK &amp; ROLL EDITION]</span>
              </div>

              <h1 class="font-display text-display-lg-mobile md:text-display-lg text-on-surface text-balance" data-design-text-token="display-lg">
                Junevenson Mark Kharkongor
              </h1>

              <p class="font-body text-body-lg text-primary text-pretty" data-design-text-token="body-lg">
                &gt; @maestroJoe // ML · Full-Stack · Data · Experimentation
              </p>

              <div class="bg-surface-container-low border-l-2 border-secondary p-gutter-md flex flex-col gap-gutter-sm">
                <p class="font-body text-body-md text-on-surface text-pretty" data-design-text-token="body-md">
                  &#34;Why does this work, and where does it stop working?&#34;
                </p>
                <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                  Developer &amp; experimenter building to understand how things work. Exploring Machine Learning beyond convenient examples with a tight loop: build → experiment → evaluate → improve.
                </p>
              </div>
            </div>

            <!-- Role Flags & CLI Actions -->
            <div class="flex flex-col gap-gutter-md">
              <div class="flex flex-wrap items-center gap-gutter-sm">
                <span class="px-gutter-sm py-gutter-xs bg-surface-container border border-outline font-label text-label-sm text-on-primary-container uppercase" data-design-text-token="label-sm">--full-stack</span>
                <span class="px-gutter-sm py-gutter-xs bg-surface-container border border-outline font-label text-label-sm text-on-primary-container uppercase" data-design-text-token="label-sm">--machine-learning</span>
                <span class="px-gutter-sm py-gutter-xs bg-surface-container border border-outline font-label text-label-sm text-on-primary-container uppercase" data-design-text-token="label-sm">--data-analysis</span>
                <span class="px-gutter-sm py-gutter-xs bg-surface-container border border-outline font-label text-label-sm text-on-primary-container uppercase" data-design-text-token="label-sm">--llms</span>
              </div>

              <div class="flex flex-wrap items-center gap-gutter-md">
                <a href="https://github.com/maestroJoe?tab=repositories" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-gutter-sm px-gutter-lg py-gutter-sm bg-primary text-on-primary font-label text-label-lg uppercase hover:bg-on-primary-container transition-colors">
                  <span class="text-label-lg" data-design-text-token="label-lg">./open-repos.sh</span>
                </a>
                <a href="#projects" class="inline-flex items-center gap-gutter-sm px-gutter-lg py-gutter-sm bg-surface-container-low text-on-surface border border-primary font-label text-label-lg uppercase hover:bg-surface-container transition-colors">
                  <span class="text-label-lg" data-design-text-token="label-lg">cat projects.md</span>
                </a>
              </div>
            </div>
          </div>

          <!-- Right Round Profile Frame (5 cols) -->
          <figure class="lg:col-span-5 flex flex-col items-center gap-gutter-md p-gutter-lg border border-outline bg-surface-container-low">
            <div class="w-full flex items-center justify-between border-b border-outline pb-gutter-xs">
              <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">AVATAR // IMG_3698.JPG</span>
              <button type="button" onclick="const img = document.getElementById(&#39;crt-avatar&#39;); img.classList.remove(&#39;crt-tv-on&#39;); void img.offsetWidth; img.classList.add(&#39;crt-tv-on&#39;);" class="font-label text-label-sm text-secondary uppercase hover:text-primary cursor-pointer" title="Replay CRT TV power-on effect">
                <span class="text-label-sm" data-design-text-token="label-sm">[PWR // TTY1]</span>
              </button>
            </div>
            <div class="w-60 h-60 sm:w-64 sm:h-64 rounded-full overflow-hidden border-2 border-primary bg-surface flex items-center justify-center">
              <img id="crt-avatar" src="https://lh3.googleusercontent.com/aida/ALJJyrAbkpo5IGG-a7q4mx9Ms736qYHgowaxHdYP96u0BilYb-NsrOMiRKYej_IEvMf4YKttCoyyL0zyKx_0NM9pOF8Qcnluj0cVnGyUmthEiY71QU6R5-yqrOl2DMNx03Bvys8_-TuxEqwEoqROu2YmWyCaROTSyGqJS0HkoCPxGxNNCexyaLasoYJonrFSX1GB5agxXstiU_sHB6i5ogQnjoZOmcObkdkp6M04bEpd8rl08uXXYWZGvYXk6A" alt="Junevenson Mark Kharkongor leaning against a Royal Enfield motorcycle on an open hillside" class="w-full h-full object-cover object-[50%_72%] crt-tv-on" onload="this.classList.remove(&#39;crt-tv-on&#39;); void this.offsetWidth; this.classList.add(&#39;crt-tv-on&#39;);">
            </div>
            <figcaption class="text-center border-t border-outline pt-gutter-sm w-full">
              <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                [OK] Joe (maestroJoe) — riding out between ML experiments and full-stack builds.
              </p>
            </figcaption>
          </figure>
        </section>

        <!-- SECTION 2: $ git log --graph --monthly (AREA-LINE WAVEFORM GRAPH) -->
        <section id="git-log" class="bg-surface-container-low border border-outline p-gutter-lg flex flex-col gap-gutter-lg">
          <div class="flex flex-wrap items-end justify-between gap-gutter-md border-b border-outline pb-gutter-sm">
            <div class="flex flex-col gap-gutter-xs">
              <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">$ git log --monthly --waveform</span>
              <h2 class="font-headline text-headline-md text-on-surface" data-design-text-token="headline-md">
                Commit Telemetry [2026]
              </h2>
            </div>
            <div class="flex flex-wrap items-center gap-gutter-lg">
              <div class="flex items-center gap-gutter-xs">
                <span class="inline-block w-3 h-3 bg-primary"></span>
                <span class="font-label text-label-sm text-on-surface-variant uppercase" data-design-text-token="label-sm">Signal</span>
              </div>
              <div class="flex items-center gap-gutter-xs">
                <span class="inline-block w-3 h-3 bg-secondary"></span>
                <span class="font-label text-label-sm text-on-surface-variant uppercase" data-design-text-token="label-sm">Peak (130+)</span>
              </div>
              <span class="font-label text-label-lg text-primary uppercase tabular-nums" data-design-text-token="label-lg">
                1,284 COMMITS
              </span>
            </div>
          </div>

          <div class="w-full bg-surface border border-outline-variant p-gutter-md flex flex-col gap-gutter-sm">
            <svg viewBox="0 0 960 220" class="w-full h-52" role="img" aria-label="2026 Monthly Commit Telemetry Line and Area Graph">
              <defs>
                <linearGradient id="oxfordArea" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stop-color="#E09F3E" stop-opacity="0.38"></stop>
                  <stop offset="100%" stop-color="#335C67" stop-opacity="0.06"></stop>
                </linearGradient>
              </defs>

              <!-- Horizontal Reference Gridlines -->
              <line x1="40" y1="36" x2="920" y2="36" stroke="#527A85" stroke-width="1" stroke-dasharray="4 4"></line>
              <line x1="40" y1="82" x2="920" y2="82" stroke="#527A85" stroke-width="1" stroke-dasharray="4 4"></line>
              <line x1="40" y1="129" x2="920" y2="129" stroke="#527A85" stroke-width="1" stroke-dasharray="4 4"></line>
              <line x1="40" y1="176" x2="920" y2="176" stroke="#E09F3E" stroke-width="1"></line>

              <!-- Area Fill -->
              <polygon points="40,176 40,120 120,99 200,55 280,94 360,78 440,40 520,87 600,110 680,52 760,73 840,92 920,90 920,176" fill="url(#oxfordArea)"></polygon>

              <!-- Waveform Line -->
              <polyline points="40,120 120,99 200,55 280,94 360,78 440,40 520,87 600,110 680,52 760,73 840,92 920,90" fill="none" stroke="#FFF3B0" stroke-width="2.5"></polyline>

              <!-- Data Nodes & Value Labels -->
              <circle cx="40" cy="120" r="4.5" fill="#FFF3B0"></circle><text x="40" y="109" text-anchor="middle" fill="#EFE6B8" font-family="Reddit Mono, monospace" font-size="11">64</text>
              <circle cx="120" cy="99" r="4.5" fill="#FFF3B0"></circle><text x="120" y="88" text-anchor="middle" fill="#EFE6B8" font-family="Reddit Mono, monospace" font-size="11">88</text>
              <circle cx="200" cy="55" r="5.5" fill="#E09F3E"></circle><text x="200" y="43" text-anchor="middle" fill="#F6C26B" font-family="Reddit Mono, monospace" font-size="11" font-weight="600">138</text>
              <circle cx="280" cy="94" r="4.5" fill="#FFF3B0"></circle><text x="280" y="83" text-anchor="middle" fill="#EFE6B8" font-family="Reddit Mono, monospace" font-size="11">94</text>
              <circle cx="360" cy="78" r="4.5" fill="#FFF3B0"></circle><text x="360" y="67" text-anchor="middle" fill="#EFE6B8" font-family="Reddit Mono, monospace" font-size="11">112</text>
              <circle cx="440" cy="40" r="5.5" fill="#E09F3E"></circle><text x="440" y="28" text-anchor="middle" fill="#F6C26B" font-family="Reddit Mono, monospace" font-size="11" font-weight="600">156</text>
              <circle cx="520" cy="87" r="4.5" fill="#FFF3B0"></circle><text x="520" y="76" text-anchor="middle" fill="#EFE6B8" font-family="Reddit Mono, monospace" font-size="11">102</text>
              <circle cx="600" cy="110" r="4.5" fill="#FFF3B0"></circle><text x="600" y="99" text-anchor="middle" fill="#EFE6B8" font-family="Reddit Mono, monospace" font-size="11">76</text>
              <circle cx="680" cy="52" r="5.5" fill="#E09F3E"></circle><text x="680" y="40" text-anchor="middle" fill="#F6C26B" font-family="Reddit Mono, monospace" font-size="11" font-weight="600">142</text>
              <circle cx="760" cy="73" r="4.5" fill="#FFF3B0"></circle><text x="760" y="62" text-anchor="middle" fill="#EFE6B8" font-family="Reddit Mono, monospace" font-size="11">118</text>
              <circle cx="840" cy="92" r="4.5" fill="#FFF3B0"></circle><text x="840" y="81" text-anchor="middle" fill="#EFE6B8" font-family="Reddit Mono, monospace" font-size="11">96</text>
              <circle cx="920" cy="90" r="4.5" fill="#FFF3B0"></circle><text x="920" y="79" text-anchor="middle" fill="#EFE6B8" font-family="Reddit Mono, monospace" font-size="11">98</text>

              <!-- X-Axis Month Labels -->
              <text x="40" y="202" text-anchor="middle" fill="#FFF3B0" font-family="Reddit Mono, monospace" font-size="12">JAN</text>
              <text x="120" y="202" text-anchor="middle" fill="#FFF3B0" font-family="Reddit Mono, monospace" font-size="12">FEB</text>
              <text x="200" y="202" text-anchor="middle" fill="#E09F3E" font-family="Reddit Mono, monospace" font-size="12">MAR</text>
              <text x="280" y="202" text-anchor="middle" fill="#FFF3B0" font-family="Reddit Mono, monospace" font-size="12">APR</text>
              <text x="360" y="202" text-anchor="middle" fill="#FFF3B0" font-family="Reddit Mono, monospace" font-size="12">MAY</text>
              <text x="440" y="202" text-anchor="middle" fill="#E09F3E" font-family="Reddit Mono, monospace" font-size="12">JUN</text>
              <text x="520" y="202" text-anchor="middle" fill="#FFF3B0" font-family="Reddit Mono, monospace" font-size="12">JUL</text>
              <text x="600" y="202" text-anchor="middle" fill="#FFF3B0" font-family="Reddit Mono, monospace" font-size="12">AUG</text>
              <text x="680" y="202" text-anchor="middle" fill="#E09F3E" font-family="Reddit Mono, monospace" font-size="12">SEP</text>
              <text x="760" y="202" text-anchor="middle" fill="#FFF3B0" font-family="Reddit Mono, monospace" font-size="12">OCT</text>
              <text x="840" y="202" text-anchor="middle" fill="#FFF3B0" font-family="Reddit Mono, monospace" font-size="12">NOV</text>
              <text x="920" y="202" text-anchor="middle" fill="#FFF3B0" font-family="Reddit Mono, monospace" font-size="12">DEC</text>
            </svg>
          </div>
        </section>

        <!-- SECTION 3: $ ls -la ./projects ./direction -->
        <section id="projects" class="flex flex-col gap-gutter-lg border-b border-outline pb-gutter-xl">
          <div class="flex flex-wrap items-end justify-between gap-gutter-md border-b border-outline pb-gutter-sm">
            <div class="flex flex-col gap-gutter-xs">
              <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">$ ls -la ./projects ./direction</span>
              <h2 class="font-headline text-headline-lg text-on-surface" data-design-text-token="headline-lg">
                Projects &amp; Active Tracks
              </h2>
            </div>
            <span class="font-label text-label-lg text-secondary uppercase" data-design-text-token="label-lg">
              [4 MODULES LOADED]
            </span>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-gutter-md items-stretch">
            <article class="bg-surface-container-low border border-primary p-gutter-md flex flex-col justify-between gap-gutter-md">
              <div class="flex flex-col gap-gutter-sm">
                <div class="flex items-center justify-between gap-gutter-xs border-b border-outline pb-gutter-xs">
                  <span class="font-label text-label-sm text-secondary uppercase" data-design-text-token="label-sm">[HEADLINER]</span>
                  <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">01</span>
                </div>
                <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">ML Stock Predictor</h3>
                <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                  Predictive modeling pipeline exploring time-series signals, feature engineering, and model evaluation.
                </p>
              </div>
              <footer class="pt-gutter-sm border-t border-outline flex flex-col gap-gutter-xs">
                <span class="font-label text-label-sm text-on-primary-container uppercase" data-design-text-token="label-sm">Python · ML · Jupyter</span>
                <a href="https://github.com/maestroJoe" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-gutter-xs font-label text-label-lg text-primary uppercase hover:text-secondary">
                  <span class="text-label-lg" data-design-text-token="label-lg">cd ml-stock</span>
                  <span class="material-symbols-outlined" aria-hidden="true">arrow_outward</span>
                </a>
              </footer>
            </article>

            <article class="bg-surface-container-low border border-outline p-gutter-md flex flex-col justify-between gap-gutter-md">
              <div class="flex flex-col gap-gutter-sm">
                <div class="flex items-center justify-between gap-gutter-xs border-b border-outline pb-gutter-xs">
                  <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">[CURRENT]</span>
                  <span class="font-label text-label-sm text-on-surface-variant uppercase" data-design-text-token="label-sm">02</span>
                </div>
                <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">ML &amp; Algorithms</h3>
                <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                  Understanding models and evaluation, experimenting with prediction, and testing where assumptions break.
                </p>
              </div>
              <footer class="pt-gutter-sm border-t border-outline flex flex-col gap-gutter-xs">
                <span class="font-label text-label-sm text-on-primary-container uppercase" data-design-text-token="label-sm">Python · C++ · Algos</span>
                <a href="https://github.com/maestroJoe?tab=repositories" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-gutter-xs font-label text-label-lg text-primary uppercase hover:text-secondary">
                  <span class="text-label-lg" data-design-text-token="label-lg">ls ./ml</span>
                  <span class="material-symbols-outlined" aria-hidden="true">arrow_outward</span>
                </a>
              </footer>
            </article>

            <article class="bg-surface-container-low border border-outline p-gutter-md flex flex-col justify-between gap-gutter-md">
              <div class="flex flex-col gap-gutter-sm">
                <div class="flex items-center justify-between gap-gutter-xs border-b border-outline pb-gutter-xs">
                  <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">[EXPLORING]</span>
                  <span class="font-label text-label-sm text-on-surface-variant uppercase" data-design-text-token="label-sm">03</span>
                </div>
                <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">Data &amp; LLMs</h3>
                <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                  Finding patterns across data and academic projects, testing hypotheses, and exploring LLM behavior.
                </p>
              </div>
              <footer class="pt-gutter-sm border-t border-outline flex flex-col gap-gutter-xs">
                <span class="font-label text-label-sm text-on-primary-container uppercase" data-design-text-token="label-sm">R · SQL · LLMs</span>
                <a href="https://github.com/maestroJoe?tab=repositories" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-gutter-xs font-label text-label-lg text-primary uppercase hover:text-secondary">
                  <span class="text-label-lg" data-design-text-token="label-lg">ls ./data</span>
                  <span class="material-symbols-outlined" aria-hidden="true">arrow_outward</span>
                </a>
              </footer>
            </article>

            <article class="bg-surface-container-low border border-outline p-gutter-md flex flex-col justify-between gap-gutter-md">
              <div class="flex flex-col gap-gutter-sm">
                <div class="flex items-center justify-between gap-gutter-xs border-b border-outline pb-gutter-xs">
                  <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">[BUILDING]</span>
                  <span class="font-label text-label-sm text-on-surface-variant uppercase" data-design-text-token="label-sm">04</span>
                </div>
                <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">Full-Stack Apps</h3>
                <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                  Turning ideas into working web and mobile systems—learning through implementation end to end.
                </p>
              </div>
              <footer class="pt-gutter-sm border-t border-outline flex flex-col gap-gutter-xs">
                <span class="font-label text-label-sm text-on-primary-container uppercase" data-design-text-token="label-sm">Next.js · Django · SQL</span>
                <a href="https://github.com/maestroJoe?tab=repositories" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-gutter-xs font-label text-label-lg text-primary uppercase hover:text-secondary">
                  <span class="text-label-lg" data-design-text-token="label-lg">ls ./apps</span>
                  <span class="material-symbols-outlined" aria-hidden="true">arrow_outward</span>
                </a>
              </footer>
            </article>
          </div>
        </section>

        <!-- SECTION 4: $ cat ~/.hobbies -->
        <section id="hobbies" class="flex flex-col gap-gutter-lg border-b border-outline pb-gutter-xl">
          <div class="flex flex-wrap items-end justify-between gap-gutter-md border-b border-outline pb-gutter-sm">
            <div class="flex flex-col gap-gutter-xs">
              <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">$ cat ~/.hobbies</span>
              <h2 class="font-headline text-headline-lg text-on-surface" data-design-text-token="headline-lg">
                Off-Screen &amp; Studio Rituals
              </h2>
            </div>
            <span class="font-label text-label-lg text-secondary uppercase" data-design-text-token="label-lg">
              [6 PROCESSES]
            </span>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-gutter-md">
            <div class="bg-surface-container-low border border-outline p-gutter-md flex flex-col gap-gutter-sm">
              <div class="flex items-center justify-between border-b border-outline pb-gutter-xs">
                <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">[01 // MUSIC]</span>
                <span class="material-symbols-outlined text-secondary" aria-hidden="true">music_note</span>
              </div>
              <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">Rock &amp; Roll Music</h3>
              <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                Guitar riffs, live-session energy, and soundtracks that keep the momentum steady.
              </p>
            </div>

            <div class="bg-surface-container-low border border-outline p-gutter-md flex flex-col gap-gutter-sm">
              <div class="flex items-center justify-between border-b border-outline pb-gutter-xs">
                <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">[02 // GAMES]</span>
                <span class="material-symbols-outlined text-secondary" aria-hidden="true">sports_esports</span>
              </div>
              <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">Games</h3>
              <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                Testing strategy, game mechanics, and unwinding after long debugging runs.
              </p>
            </div>

            <div class="bg-surface-container-low border border-outline p-gutter-md flex flex-col gap-gutter-sm">
              <div class="flex items-center justify-between border-b border-outline pb-gutter-xs">
                <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">[03 // READING]</span>
                <span class="material-symbols-outlined text-secondary" aria-hidden="true">menu_book</span>
              </div>
              <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">Reading</h3>
              <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                Diving into books, technical essays, and ideas that spark the next experiment.
              </p>
            </div>

            <div class="bg-surface-container-low border border-outline p-gutter-md flex flex-col gap-gutter-sm">
              <div class="flex items-center justify-between border-b border-outline pb-gutter-xs">
                <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">[04 // TRAVELLING]</span>
                <span class="material-symbols-outlined text-secondary" aria-hidden="true">two_wheeler</span>
              </div>
              <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">Travelling</h3>
              <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                Hitting open roads, exploring new ridges, and clearing headspace on two wheels.
              </p>
            </div>

            <div class="bg-surface-container-low border border-outline p-gutter-md flex flex-col gap-gutter-sm">
              <div class="flex items-center justify-between border-b border-outline pb-gutter-xs">
                <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">[05 // CAMPING]</span>
                <span class="material-symbols-outlined text-secondary" aria-hidden="true">camping</span>
              </div>
              <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">Camping</h3>
              <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                Setting up camp outdoors, trading screens for fresh air and quiet trails.
              </p>
            </div>

            <div class="bg-surface-container-low border border-primary p-gutter-md flex flex-col gap-gutter-sm">
              <div class="flex items-center justify-between border-b border-outline pb-gutter-xs">
                <span class="font-label text-label-sm text-secondary uppercase" data-design-text-token="label-sm">[06 // RITUAL]</span>
                <span class="material-symbols-outlined text-secondary" aria-hidden="true">local_cafe</span>
              </div>
              <h3 class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">Coffee &amp; Screen</h3>
              <p class="font-body text-body-md text-on-surface-variant text-pretty" data-design-text-token="body-md">
                Sipping a cup of coffee with the screen in front of me—where most builds begin.
              </p>
            </div>
          </div>
        </section>

        <!-- SECTION 5: $ spotify --now-playing (SPINNING VINYL DECK + SPOTIFY EMBED) -->
        <section id="spotify-player" class="bg-surface-container-low border border-outline p-gutter-lg flex flex-col gap-gutter-md">
          <div class="flex flex-wrap items-center justify-between gap-gutter-md border-b border-outline pb-gutter-sm">
            <div class="flex flex-col gap-gutter-xs">
              <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">$ spotify --now-playing --vinyl</span>
              <h2 class="font-headline text-headline-md text-on-surface" data-design-text-token="headline-md">
                On Rotation // Studio Deck
              </h2>
            </div>
            <span id="spotify-status" class="px-gutter-sm py-gutter-xs bg-secondary-container text-on-secondary-container font-label text-label-sm uppercase" data-design-text-token="label-sm">
              [SPINNING]
            </span>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-gutter-lg items-center">
            <!-- Spinning Vinyl Disk + Track Info + Controls (7 cols) -->
            <div class="lg:col-span-7 flex flex-col sm:flex-row items-center gap-gutter-lg">
              <!-- Vinyl Disk -->
              <div class="relative w-28 h-28 shrink-0 flex items-center justify-center">
                <div id="vinyl-disk" class="w-28 h-28 rounded-full border-2 border-outline bg-surface flex items-center justify-center vinyl-spin" style="background: repeating-radial-gradient(circle, #1A3138 0px, #1A3138 3px, #24424A 4px, #1A3138 6px);">
                  <div class="w-11 h-11 rounded-full bg-secondary-container border-2 border-primary flex items-center justify-center">
                    <div class="w-3 h-3 rounded-full bg-surface border border-outline"></div>
                  </div>
                </div>
              </div>

              <!-- Track Metadata & Deck Controls -->
              <div class="flex flex-col gap-gutter-sm text-center sm:text-left w-full">
                <div class="flex flex-col gap-gutter-xs">
                  <span class="font-label text-label-sm text-secondary uppercase" data-design-text-token="label-sm">
                    SPOTIFY // ROCK &amp; ROLL SESSION
                  </span>
                  <h3 id="track-title" class="font-headline text-title-lg text-on-surface" data-design-text-token="title-lg">
                    Back in Black
                  </h3>
                  <p id="track-artist" class="font-body text-body-md text-on-surface-variant" data-design-text-token="body-md">
                    AC/DC · Back in Black (1980)
                  </p>
                </div>

                <div class="flex flex-wrap items-center justify-center sm:justify-start gap-gutter-sm pt-gutter-xs">
                  <button type="button" onclick="prevTrack()" class="px-gutter-md py-gutter-xs bg-surface-container text-on-surface border border-outline font-label text-label-sm uppercase hover:bg-surface cursor-pointer">
                    <span class="text-label-sm" data-design-text-token="label-sm">&lt;&lt; PREV</span>
                  </button>
                  <button id="play-toggle-btn" type="button" onclick="toggleVinyl()" class="px-gutter-md py-gutter-xs bg-primary text-on-primary font-label text-label-sm uppercase hover:bg-secondary-container transition-colors cursor-pointer">
                    <span id="play-toggle-label" class="text-label-sm" data-design-text-token="label-sm">PAUSE DISK</span>
                  </button>
                  <button type="button" onclick="nextTrack()" class="px-gutter-md py-gutter-xs bg-surface-container text-on-surface border border-outline font-label text-label-sm uppercase hover:bg-surface cursor-pointer">
                    <span class="text-label-sm" data-design-text-token="label-sm">NEXT &gt;&gt;</span>
                  </button>
                  <a id="spotify-open-link" href="https://open.spotify.com/track/08mG3Y1vljYA6bvDt4Wqkj" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-gutter-xs px-gutter-md py-gutter-xs bg-surface text-primary border border-outline font-label text-label-sm uppercase hover:text-secondary">
                    <span class="text-label-sm" data-design-text-token="label-sm">OPEN SPOTIFY</span>
                    <span class="material-symbols-outlined" aria-hidden="true">arrow_outward</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Actual Spotify Track Embed (5 cols) -->
            <div class="lg:col-span-5 w-full border border-outline bg-surface p-gutter-xs">
              <iframe id="spotify-embed" title="Spotify track player" src="https://open.spotify.com/embed/track/08mG3Y1vljYA6bvDt4Wqkj?utm_source=generator&amp;theme=0" width="100%" height="152" frameborder="0" allowfullscreen allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" class="w-full block"></iframe>
            </div>
          </div>
        </section>

        <!-- SECTION 6: $ cat /etc/tech_stack.conf -->
        <footer id="tech-stack" class="bg-surface-container border border-outline p-gutter-lg grid grid-cols-1 lg:grid-cols-12 gap-gutter-lg">
          <div class="lg:col-span-5 lg:border-r lg:border-outline lg:pr-gutter-lg flex flex-col gap-gutter-sm">
            <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">
              [LANGUAGES &amp; FRONTEND]
            </span>
            <div class="flex flex-wrap items-center gap-gutter-xs">
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <path d="M12 2c-3.3 0-3.1 1.4-3.1 1.4v1.5h3.2v.5H7.6S5 5.1 5 8.5s2.2 3.3 2.2 3.3h1.3V10s-.1-2.2 2.2-2.2h3.1s1.9 0 1.9-1.9V3.9S16 2 12 2zm-1.6 1.2a.6.6 0 110 1.2.6.6 0 010-1.2z" fill="#FFF3B0"></path>
                  <path d="M12 22c3.3 0 3.1-1.4 3.1-1.4v-1.5h-3.2v-.5h4.5s2.6.3 2.6-3.1-2.2-3.3-2.2-3.3h-1.3V14s.1 2.2-2.2 2.2h-3.1s-1.9 0-1.9 1.9v2S8 22 12 22zm1.6-1.2a.6.6 0 110-1.2.6.6 0 010 1.2z" fill="#E09F3E"></path>
                </svg>
                <span>Python</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <polygon points="12,2 21,7 21,17 12,22 3,17 3,7" stroke="#E09F3E" stroke-width="1.8" fill="#1A3138"></polygon>
                  <path d="M10.5 9.2a3.3 3.3 0 100 5.6M13.5 12h3M15 10.5v3M17.5 12h2M18.5 11v2" stroke="#FFF3B0" stroke-width="1.5" stroke-linecap="round"></path>
                </svg>
                <span>C++</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <polygon points="12,2 21,7 21,17 12,22 3,17 3,7" stroke="#FFF3B0" stroke-width="1.8" fill="#1A3138"></polygon>
                  <path d="M14.5 9.2a3.8 3.8 0 100 5.6" stroke="#E09F3E" stroke-width="2" stroke-linecap="round"></path>
                </svg>
                <span>C</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <ellipse cx="11" cy="11" rx="8" ry="6" stroke="#E09F3E" stroke-width="1.8"></ellipse>
                  <path d="M10 8v9M10 8h3.5a2.2 2.2 0 010 4.4H10M13 12.4l3.5 4.6" stroke="#FFF3B0" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"></path>
                </svg>
                <span>R</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <circle cx="12" cy="12" r="9.5" stroke="#FFF3B0" stroke-width="1.6" fill="#1A3138"></circle>
                  <path d="M8.5 16V8l8.5 10.5M15.5 8v5" stroke="#E09F3E" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"></path>
                </svg>
                <span>Next.js</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <circle cx="12" cy="12" r="1.8" fill="#FFF3B0"></circle>
                  <ellipse cx="12" cy="12" rx="9" ry="3.6" stroke="#E09F3E" stroke-width="1.4"></ellipse>
                  <ellipse cx="12" cy="12" rx="9" ry="3.6" transform="rotate(60 12 12)" stroke="#E09F3E" stroke-width="1.4"></ellipse>
                  <ellipse cx="12" cy="12" rx="9" ry="3.6" transform="rotate(120 12 12)" stroke="#E09F3E" stroke-width="1.4"></ellipse>
                </svg>
                <span>React Native</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <path d="M4 3h16l-1.5 15.5L12 21l-6.5-2.5L4 3z" stroke="#E09F3E" stroke-width="1.6" fill="#1A3138"></path>
                  <path d="M8 7.5h8l-.3 2.5H10.5l.2 2.2h4.8l-.5 4.3-3 .9-3-.9-.2-2" stroke="#FFF3B0" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path>
                </svg>
                <span>HTML5</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <path d="M4 3h16l-1.5 15.5L12 21l-6.5-2.5L4 3z" stroke="#FFF3B0" stroke-width="1.6" fill="#1A3138"></path>
                  <path d="M8 7.5h8l-.4 3.5H11l3.8 1.5-.4 4-2.4.8-2.4-.8-.2-1.8" stroke="#E09F3E" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"></path>
                </svg>
                <span>CSS3</span>
              </span>
            </div>
          </div>

          <div class="lg:col-span-4 lg:border-r lg:border-outline lg:pr-gutter-lg flex flex-col gap-gutter-sm">
            <span class="font-label text-label-sm text-primary uppercase" data-design-text-token="label-sm">
              [BACKEND, DATA &amp; TOOLS]
            </span>
            <div class="flex flex-wrap items-center gap-gutter-xs">
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <rect x="3" y="3" width="18" height="18" stroke="#E09F3E" stroke-width="1.6" fill="#1A3138"></rect>
                  <path d="M10.5 6.5v8.2a2.2 2.2 0 01-2.2 2.2c-1.2 0-2-.7-2-1.8s.8-1.8 2-1.8h2.2M14.5 9.5v6.2c0 1.4-.6 2.2-1.8 2.6M14.5 6.8v.8" stroke="#FFF3B0" stroke-width="1.6" stroke-linecap="round"></path>
                </svg>
                <span>Django</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <path d="M13.2 21.1c-.6.7-1.7.3-1.7-.6V13h7.3c1 0 1.5 1.2.8 1.9l-6.4 6.2z" fill="#E09F3E"></path>
                  <path d="M10.8 2.9c.6-.7 1.7-.3 1.7.6V11H5.2c-1 0-1.5-1.2-.8-1.9l6.4-6.2z" fill="#FFF3B0"></path>
                </svg>
                <span>Supabase</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <path d="M12 4C8 4 5.5 6.5 5.5 10c0 2.7 1.2 4.8 3 6v4l3.5-1.5L15.5 20v-4c1.8-1.2 3-3.3 3-6 0-3.5-2.5-6-6.5-6z" stroke="#FFF3B0" stroke-width="1.6" fill="#1A3138"></path>
                  <circle cx="9.8" cy="9.5" r="1" fill="#E09F3E"></circle>
                  <circle cx="14.2" cy="9.5" r="1" fill="#E09F3E"></circle>
                  <path d="M12 12v4" stroke="#E09F3E" stroke-width="1.6" stroke-linecap="round"></path>
                </svg>
                <span>PostgreSQL</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <ellipse cx="12" cy="6.5" rx="7" ry="2.8" stroke="#FFF3B0" stroke-width="1.6" fill="#1A3138"></ellipse>
                  <path d="M5 6.5v11c0 1.5 3.1 2.8 7 2.8s7-1.3 7-2.8v-11" stroke="#E09F3E" stroke-width="1.6"></path>
                  <path d="M5 12c0 1.5 3.1 2.8 7 2.8s7-1.3 7-2.8" stroke="#E09F3E" stroke-width="1.4"></path>
                </svg>
                <span>SQL</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <path d="M5.5 9a8.5 8.5 0 0113 0M5.5 15a8.5 8.5 0 0013 0" stroke="#E09F3E" stroke-width="2" stroke-linecap="round"></path>
                  <circle cx="18" cy="5.5" r="1.4" fill="#FFF3B0"></circle>
                  <circle cx="6" cy="18.5" r="1.4" fill="#FFF3B0"></circle>
                  <circle cx="12" cy="12" r="2.2" stroke="#FFF3B0" stroke-width="1.4"></circle>
                </svg>
                <span>Jupyter</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <circle cx="12" cy="12" r="8.5" stroke="#E09F3E" stroke-width="1.8" fill="#1A3138"></circle>
                  <path d="M9 15l6.5-6.5M12.5 8.5h3v3" stroke="#FFF3B0" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round"></path>
                </svg>
                <span>Postman</span>
              </span>
              <span class="inline-flex items-center gap-gutter-xs px-gutter-sm py-gutter-xs bg-surface-container-low border border-outline font-label text-label-sm text-on-surface" data-design-text-token="label-sm">
                <svg viewBox="0 0 24 24" class="w-4 h-4 shrink-0" fill="none" aria-hidden="true">
                  <path d="M17.5 3.5l3 1.5v14l-3 1.5-10-8.5 10-8.5z" stroke="#FFF3B0" stroke-width="1.6" fill="#1A3138"></path>
                  <path d="M4 8.5l3.5 3.5L4 15.5l2 1 11.5-10.5" stroke="#E09F3E" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"></path>
                </svg>
                <span>VS Code</span>
              </span>
            </div>
          </div>

          <div class="lg:col-span-3 flex flex-col gap-gutter-xs">
            <span class="font-label text-label-sm text-secondary uppercase" data-design-text-token="label-sm">
              [CONNECTION // @MAESTROJOE]
            </span>
            <div class="flex flex-wrap items-center gap-gutter-md pt-gutter-xs">
              <a href="https://github.com/maestroJoe" target="_blank" rel="noopener noreferrer" class="font-label text-label-lg text-primary uppercase underline hover:text-secondary" data-design-text-token="label-lg">GitHub</a>
              <a href="https://github.com/maestroJoe?tab=repositories" target="_blank" rel="noopener noreferrer" class="font-label text-label-lg text-primary uppercase underline hover:text-secondary" data-design-text-token="label-lg">Repositories</a>
              <a href="#top" class="font-label text-label-lg text-on-surface-variant uppercase underline hover:text-primary" data-design-text-token="label-lg">Top</a>
            </div>
          </div>
        </footer>

      </div>
    </main>
  </div>

  <script>
    const tracks = [
      {
        id: '08mG3Y1vljYA6bvDt4Wqkj',
        title: 'Back in Black',
        artist: 'AC/DC · Back in Black (1980)'
      },
      {
        id: '3OuMIIFP5TxM8tLXMWYPGV',
        title: 'Whole Lotta Love',
        artist: 'Led Zeppelin · Led Zeppelin II (1969)'
      },
      {
        id: '7snQQk1zcKl8gZ92AnueZW',
        title: "Sweet Child O' Mine",
        artist: "Guns N' Roses · Appetite for Destruction (1987)"
      }
    ];

    let currentTrack = 0;
    let isSpinning = true;

    function renderTrack() {
      const t = tracks[currentTrack];
      document.getElementById('track-title').textContent = t.title;
      document.getElementById('track-artist').textContent = t.artist;
      document.getElementById('spotify-open-link').href = `https://open.spotify.com/track/${t.id}`;
      document.getElementById('spotify-embed').src = `https://open.spotify.com/embed/track/${t.id}?utm_source=generator&theme=0`;
    }

    function toggleVinyl() {
      isSpinning = !isSpinning;
      const disk = document.getElementById('vinyl-disk');
      const status = document.getElementById('spotify-status');
      const label = document.getElementById('play-toggle-label');
      if (isSpinning) {
        disk.classList.remove('vinyl-paused');
        status.textContent = '[SPINNING]';
        label.textContent = 'PAUSE DISK';
      } else {
        disk.classList.add('vinyl-paused');
        status.textContent = '[PAUSED]';
        label.textContent = 'SPIN DISK';
      }
    }

    function nextTrack() {
      currentTrack = (currentTrack + 1) % tracks.length;
      renderTrack();
    }

    function prevTrack() {
      currentTrack = (currentTrack - 1 + tracks.length) % tracks.length;
      renderTrack();
    }
  </script>


</body></html>
