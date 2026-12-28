# leituras-
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Caderno de Leituras</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            serif: ['Fraunces', 'Georgia', 'serif'],
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            paper: '#F7F3EC',
            surface: '#FFFDF9',
            ink: '#231F1C',
            muted: '#6E655D',
            line: '#E6DFD3',
            terracotta: '#B85D43',
            terracottaDark: '#964630',
            sage: '#5F7A65',
            sageSoft: '#EAF0EB',
            amberSoft: '#F8EFE4',
          },
          boxShadow: {
            card: '0 2px 12px -2px rgba(35, 31, 28, 0.06), 0 1px 3px 0 rgba(35, 31, 28, 0.04)',
            float: '0 10px 30px -8px rgba(35, 31, 28, 0.16)',
          }
        }
      }
    };
  </script>
  <style>
    html, body {
      background-color: #F7F3EC;
      color: #231F1C;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      -webkit-tap-highlight-color: transparent;
      overflow-x: hidden;
    }
    .editorial-title {
      font-family: 'Fraunces', Georgia, serif;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
    .modal-backdrop {
      background-color: rgba(35, 31, 28, 0.45);
      backdrop-filter: blur(3px);
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">
  <!-- Top Header -->
  <header class="sticky top-0 z-30 bg-paper/95 backdrop-blur border-b border-line">
    <div class="max-w-5xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
      <div class="flex items-center gap-3 min-w-0">
        <div class="w-9 h-9 rounded-xl bg-terracotta text-white flex items-center justify-center shrink-0 shadow-sm">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24" aria-hidden="true">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
          </svg>
        </div>
        <div class="min-w-0">
          <h1 class="editorial-title text-lg sm:text-xl font-semibold tracking-tight truncate">Caderno de Leituras</h1>
          <p id="headerSubtitle" class="text-xs text-muted truncate">Estante pessoal &amp; ritmo diário</p>
        </div>
      </div>

      <!-- Desktop Navigation -->
      <nav class="hidden md:flex items-center gap-1 bg-surface border border-line rounded-xl p-1" aria-label="Navegação principal">
        <button data-tab="shelf" class="nav-btn px-3.5 py-1.5 rounded-lg text-sm font-medium transition">Estante</button>
        <button data-tab="session" class="nav-btn px-3.5 py-1.5 rounded-lg text-sm font-medium transition">Sessão &amp; Timer</button>
        <button data-tab="stats" class="nav-btn px-3.5 py-1.5 rounded-lg text-sm font-medium transition">Estatísticas</button>
        <button data-tab="settings" class="nav-btn px-3.5 py-1.5 rounded-lg text-sm font-medium transition">Lista &amp; Ajustes</button>
      </nav>

      <div class="flex items-center gap-2 shrink-0">
        <button id="openQuickListBtn" class="hidden sm:inline-flex items-center gap-1.5 px-3 py-2 rounded-xl border border-line bg-surface hover:bg-amberSoft text-xs sm:text-sm font-medium transition">
          <span>Colar lista</span>
        </button>
        <button id="openAddBookBtn" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl bg-terracotta hover:bg-terracottaDark text-white text-xs sm:text-sm font-semibold shadow-sm transition">
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
          </svg>
          <span>Adicionar</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Toast / Message Banner -->
  <div id="toast" class="fixed top-20 right-4 left-4 sm:left-auto sm:w-96 z-50 pointer-events-none opacity-0 -translate-y-2 transition-all duration-200">
    <div id="toastInner" class="bg-ink text-white text-sm px-4 py-3 rounded-2xl shadow-float flex items-center justify-between gap-3">
      <span id="toastText"></span>
    </div>
  </div>

  <!-- Main Content -->
  <main class="flex-1 max-w-5xl w-full mx-auto px-4 sm:px-6 py-5 pb-28 md:pb-12">
    <!-- Top Goal & Daily Strip -->
    <section class="grid grid-cols-1 md:grid-cols-3 gap-3.5 mb-6">
      <!-- Annual Goal -->
      <div class="bg-surface border border-line rounded-2xl p-4 shadow-card">
        <div class="flex items-center justify-between gap-2 mb-2">
          <span class="text-xs font-semibold uppercase tracking-wider text-muted">Meta do ano (<span id="currentYearLabel"></span>)</span>
          <button id="editGoalBtn" class="text-xs font-semibold text-terracotta hover:underline">Editar</button>
        </div>
        <div class="flex items-baseline justify-between gap-2 mb-2">
          <div class="editorial-title text-2xl font-semibold">
            <span id="annualCompletedCount">0</span>
            <span class="text-base font-normal text-muted">/ <span id="annualGoalValue">12</span> livros</span>
          </div>
          <span id="annualPctLabel" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-sageSoft text-sage">0%</span>
        </div>
        <div class="w-full h-2.5 rounded-full bg-paper border border-line overflow-hidden">
          <div id="annualProgressBar" class="h-full bg-sage rounded-full transition-all duration-300" style="width: 0%"></div>
        </div>
      </div>

      <!-- Daily Sessions Goal -->
      <div class="bg-surface border border-line rounded-2xl p-4 shadow-card">
        <div class="flex items-center justify-between gap-2 mb-2">
          <span class="text-xs font-semibold uppercase tracking-wider text-muted">Meta de hoje (sessões)</span>
          <button id="goSessionBtn" class="text-xs font-semibold text-terracotta hover:underline">Timer</button>
        </div>
        <div class="flex items-baseline justify-between gap-2 mb-2">
          <div class="editorial-title text-2xl font-semibold">
            <span id="todaySessionsDone">0</span>
            <span class="text-base font-normal text-muted">/ <span id="todaySessionsTarget">3</span> de <span id="todayMinPerSession">15</span>m</span>
          </div>
          <span id="todayMinutesLabel" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-amberSoft text-terracotta">0 min</span>
        </div>
        <div class="w-full h-2.5 rounded-full bg-paper border border-line overflow-hidden">
          <div id="todaySessionsBar" class="h-full bg-terracotta rounded-full transition-all duration-300" style="width: 0%"></div>
        </div>
      </div>

      <!-- Daily Pages -->
      <div class="bg-surface border border-line rounded-2xl p-4 shadow-card">
        <div class="flex items-center justify-between gap-2 mb-2">
          <span class="text-xs font-semibold uppercase tracking-wider text-muted">Páginas hoje</span>
          <button id="quickLogPagesBtn" class="text-xs font-semibold text-terracotta hover:underline">+ Registrar</button>
        </div>
        <div class="flex items-baseline justify-between gap-2 mb-2">
          <div class="editorial-title text-2xl font-semibold">
            <span id="todayPagesCount">0</span>
            <span class="text-base font-normal text-muted">páginas</span>
          </div>
          <button id="openPageLogsBtn" class="text-xs font-semibold px-2 py-0.5 rounded-full bg-paper border border-line text-ink hover:bg-amberSoft transition">Histórico</button>
        </div>
        <p class="text-xs text-muted truncate" id="todayPagesHint">Sincroniza com a página atual do livro</p>
      </div>
    </section>

    <!-- TAB 1: ESTANTE -->
    <section id="tab-shelf" class="tab-panel space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3">
        <!-- Status Tabs -->
        <div class="flex items-center gap-1.5 bg-surface border border-line rounded-2xl p-1.5 w-full sm:w-auto overflow-x-auto no-scrollbar">
          <button data-status="reading" class="status-tab flex-1 sm:flex-initial px-4 py-2 rounded-xl text-sm font-semibold whitespace-nowrap transition">
            Lendo <span id="count-reading" class="ml-1 text-xs opacity-75">0</span>
          </button>
          <button data-status="read" class="status-tab flex-1 sm:flex-initial px-4 py-2 rounded-xl text-sm font-semibold whitespace-nowrap transition">
            Lido <span id="count-read" class="ml-1 text-xs opacity-75">0</span>
          </button>
          <button data-status="want" class="status-tab flex-1 sm:flex-initial px-4 py-2 rounded-xl text-sm font-semibold whitespace-nowrap transition">
            Quero ler <span id="count-want" class="ml-1 text-xs opacity-75">0</span>
          </button>
        </div>

        <!-- Search & Year Filter -->
        <div class="flex flex-wrap sm:flex-nowrap items-center gap-2">
          <input id="searchInput" type="search" placeholder="Buscar título ou autor..."
            class="w-full sm:w-56 px-3.5 py-2 rounded-xl bg-surface border border-line text-sm focus:outline-none focus:border-terracotta" />
          <select id="yearFilterSelect" class="hidden px-3 py-2 rounded-xl bg-surface border border-line text-sm font-medium focus:outline-none focus:border-terracotta">
            <option value="all">Todos os anos</option>
          </select>
        </div>
      </div>

      <!-- Books Grid -->
      <div id="booksGrid" class="grid grid-cols-1 sm:grid-cols-2 gap-4"></div>

      <!-- Empty State -->
      <div id="emptyShelfState" class="hidden bg-surface border border-dashed border-line rounded-3xl p-10 text-center">
        <p class="editorial-title text-xl font-semibold mb-1">Nenhum livro por aqui ainda</p>
        <p class="text-sm text-muted mb-5">Adicione um título manualmente ou cole sua lista rápida.</p>
        <div class="flex flex-wrap items-center justify-center gap-2.5">
          <button id="emptyAddBtn" class="px-4 py-2.5 rounded-xl bg-terracotta text-white text-sm font-semibold">Adicionar livro</button>
          <button id="emptyListBtn" class="px-4 py-2.5 rounded-xl bg-paper border border-line text-sm font-semibold">Colar minha lista</button>
        </div>
      </div>
    </section>

    <!-- TAB 2: SESSÃO & TIMER -->
    <section id="tab-session" class="tab-panel hidden space-y-5">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
        <!-- Stopwatch Card -->
        <div class="bg-surface border border-line rounded-3xl p-6 shadow-card flex flex-col justify-between">
          <div>
            <div class="flex items-center justify-between mb-4">
              <h2 class="editorial-title text-xl font-semibold">Cronômetro de leitura</h2>
              <span class="text-xs font-medium px-2.5 py-1 rounded-full bg-sageSoft text-sage">Tempo real</span>
            </div>

            <label class="block text-xs font-semibold uppercase tracking-wider text-muted mb-1.5">Livro (opcional)</label>
            <select id="timerBookSelect" class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm mb-6 focus:outline-none focus:border-terracotta"></select>

            <div class="bg-paper border border-line rounded-3xl py-8 px-4 text-center mb-6">
              <div id="timerDisplay" class="editorial-title text-5xl sm:text-6xl font-semibold tracking-tight tabular-nums">00:00</div>
              <p class="text-xs text-muted mt-2">Meta sugerida: <span id="timerTargetHint">15</span> min por sessão</p>
            </div>
          </div>

          <div class="grid grid-cols-3 gap-2.5">
            <button id="timerToggleBtn" class="col-span-2 py-3 px-4 rounded-2xl bg-terracotta hover:bg-terracottaDark text-white font-semibold text-sm transition">
              Iniciar
            </button>
            <button id="timerResetBtn" class="py-3 px-4 rounded-2xl bg-paper border border-line hover:bg-amberSoft font-semibold text-sm transition">
              Zerar
            </button>
            <button id="timerSaveBtn" class="col-span-3 py-3 px-4 rounded-2xl bg-sage hover:opacity-95 text-white font-semibold text-sm transition">
              Salvar sessão no diário
            </button>
          </div>
        </div>

        <!-- Manual Session & Daily Pages -->
        <div class="space-y-5">
          <form id="manualSessionForm" class="bg-surface border border-line rounded-3xl p-6 shadow-card space-y-4">
            <h2 class="editorial-title text-xl font-semibold">Anotar sessão depois</h2>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
              <div class="sm:col-span-2">
                <label class="block text-xs font-semibold text-muted mb-1">Livro</label>
                <select id="manualSessionBook" class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm"></select>
              </div>
              <div>
                <label class="block text-xs font-semibold text-muted mb-1">Minutos</label>
                <input id="manualSessionMinutes" type="number" min="1" max="600" value="15" required
                  class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-muted mb-1">Data</label>
                <input id="manualSessionDate" type="date" required
                  class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
              </div>
            </div>
            <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-ink text-white text-sm font-semibold hover:opacity-90 transition">
              Registrar sessão
            </button>
          </form>

          <!-- Weekly & Monthly Summary -->
          <div class="bg-surface border border-line rounded-3xl p-6 shadow-card">
            <h2 class="editorial-title text-lg font-semibold mb-3">Resumo de tempo</h2>
            <div class="grid grid-cols-2 gap-3">
              <div class="bg-paper border border-line rounded-2xl p-4">
                <p class="text-xs font-semibold uppercase tracking-wider text-muted">Esta semana</p>
                <p id="weekMinutesVal" class="editorial-title text-2xl font-semibold mt-1">0 min</p>
                <p id="weekSessionsVal" class="text-xs text-muted mt-0.5">0 sessões</p>
              </div>
              <div class="bg-paper border border-line rounded-2xl p-4">
                <p class="text-xs font-semibold uppercase tracking-wider text-muted">Este mês</p>
                <p id="monthMinutesVal" class="editorial-title text-2xl font-semibold mt-1">0 min</p>
                <p id="monthSessionsVal" class="text-xs text-muted mt-0.5">0 sessões</p>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Recent Sessions & Pages History (Editable) -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
        <div class="bg-surface border border-line rounded-3xl p-6 shadow-card">
          <div class="flex items-center justify-between mb-3">
            <h3 class="editorial-title text-lg font-semibold">Sessões recentes</h3>
            <span class="text-xs text-muted">Editar ou excluir</span>
          </div>
          <div id="sessionsList" class="space-y-2.5 max-h-80 overflow-y-auto pr-1"></div>
        </div>

        <div id="pageLogsCard" class="bg-surface border border-line rounded-3xl p-6 shadow-card">
          <div class="flex items-center justify-between mb-3">
            <h3 class="editorial-title text-lg font-semibold">Registros de páginas</h3>
            <button id="addPageLogInlineBtn" class="text-xs font-semibold text-terracotta hover:underline">+ Nova anotação</button>
          </div>
          <div id="pageLogsList" class="space-y-2.5 max-h-80 overflow-y-auto pr-1"></div>
        </div>
      </div>
    </section>

    <!-- TAB 3: ESTATÍSTICAS -->
    <section id="tab-stats" class="tab-panel hidden space-y-5">
      <div class="grid grid-cols-2 sm:grid-cols-4 gap-3.5">
        <div class="bg-surface border border-line rounded-2xl p-4 shadow-card">
          <p class="text-xs font-semibold text-muted uppercase">Concluídos (<span class="stat-year"></span>)</p>
          <p id="statBooksYear" class="editorial-title text-2xl font-semibold mt-1">0</p>
        </div>
        <div class="bg-surface border border-line rounded-2xl p-4 shadow-card">
          <p class="text-xs font-semibold text-muted uppercase">Páginas (<span class="stat-year"></span>)</p>
          <p id="statPagesYear" class="editorial-title text-2xl font-semibold mt-1">0</p>
        </div>
        <div class="bg-surface border border-line rounded-2xl p-4 shadow-card">
          <p class="text-xs font-semibold text-muted uppercase">Minutos (<span class="stat-year"></span>)</p>
          <p id="statMinutesYear" class="editorial-title text-2xl font-semibold mt-1">0</p>
        </div>
        <div class="bg-surface border border-line rounded-2xl p-4 shadow-card">
          <p class="text-xs font-semibold text-muted uppercase">Média de notas</p>
          <p id="statAvgRating" class="editorial-title text-2xl font-semibold mt-1">—</p>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-5">
        <div class="bg-surface border border-line rounded-3xl p-5 shadow-card">
          <h3 class="editorial-title text-base font-semibold mb-1">Livros concluídos por mês</h3>
          <p class="text-xs text-muted mb-4">Ano atual</p>
          <div id="chartBooks" class="w-full"></div>
        </div>
        <div class="bg-surface border border-line rounded-3xl p-5 shadow-card">
          <h3 class="editorial-title text-base font-semibold mb-1">Páginas lidas por mês</h3>
          <p class="text-xs text-muted mb-4">Baseado nos registros de páginas</p>
          <div id="chartPages" class="w-full"></div>
        </div>
        <div class="bg-surface border border-line rounded-3xl p-5 shadow-card">
          <h3 class="editorial-title text-base font-semibold mb-1">Tempo de leitura por mês</h3>
          <p class="text-xs text-muted mb-4">Em minutos</p>
          <div id="chartMinutes" class="w-full"></div>
        </div>
      </div>
    </section>

    <!-- TAB 4: LISTA & AJUSTES -->
    <section id="tab-settings" class="tab-panel hidden space-y-5">
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-5">
        <!-- Goals Settings -->
        <form id="goalsForm" class="bg-surface border border-line rounded-3xl p-6 shadow-card space-y-4">
          <h2 class="editorial-title text-xl font-semibold">Metas pessoais</h2>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Meta anual de livros</label>
            <input id="goalAnnualInput" type="number" min="1" max="500" required
              class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
          </div>
          <div class="grid grid-cols-2 gap-3">
            <div>
              <label class="block text-xs font-semibold text-muted mb-1">Sessões por dia</label>
              <input id="goalDailySessionsInput" type="number" min="1" max="30" required
                class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-muted mb-1">Minutos por sessão</label>
              <input id="goalMinutesPerSessionInput" type="number" min="1" max="240" required
                class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
            </div>
          </div>
          <button type="submit" class="w-full py-2.5 px-4 rounded-xl bg-terracotta text-white text-sm font-semibold hover:bg-terracottaDark transition">
            Salvar metas
          </button>
        </form>

        <!-- Quick List Parser -->
        <div class="bg-surface border border-line rounded-3xl p-6 shadow-card space-y-3">
          <h2 class="editorial-title text-xl font-semibold">Colar minha lista</h2>
          <p class="text-xs text-muted leading-relaxed">
            Formato aceito: <code class="bg-paper px-1.5 py-0.5 rounded">Lidos: [livro, autor, nota]</code>,
            <code class="bg-paper px-1.5 py-0.5 rounded">Lendo: [livro, autor, pagina]</code>,
            <code class="bg-paper px-1.5 py-0.5 rounded">Quero ler: [livro, autor]</code> e
            <code class="bg-paper px-1.5 py-0.5 rounded">Meta do ano: [número] livros.</code>
          </p>
          <textarea id="quickListTextarea" rows="6"
            class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm font-mono focus:outline-none focus:border-terracotta"
            placeholder="Lidos: [Dom Casmurro, Machado de Assis, 5]&#10;Lendo: [Torto Arado, Itamar Vieira Junior, 84]&#10;Quero ler: [A Hora da Estrela, Clarice Lispector]&#10;Meta do ano: 18 livros."></textarea>
          <div class="flex flex-wrap gap-2">
            <button id="importAppendBtn" type="button" class="flex-1 py-2.5 px-3 rounded-xl bg-sage text-white text-sm font-semibold">
              Adicionar à estante
            </button>
            <button id="importReplaceBtn" type="button" class="py-2.5 px-3 rounded-xl bg-paper border border-line text-sm font-semibold">
              Substituir estante
            </button>
          </div>
        </div>
      </div>

      <!-- Backup & Reset -->
      <div class="bg-surface border border-line rounded-3xl p-6 shadow-card">
        <h2 class="editorial-title text-lg font-semibold mb-1">Dados &amp; Backup</h2>
        <p class="text-xs text-muted mb-4">Seus dados ficam salvos automaticamente neste navegador.</p>
        <div class="flex flex-wrap gap-2.5">
          <button id="exportJsonBtn" class="px-4 py-2.5 rounded-xl bg-ink text-white text-sm font-semibold">Exportar JSON</button>
          <label class="px-4 py-2.5 rounded-xl bg-paper border border-line text-sm font-semibold cursor-pointer hover:bg-amberSoft">
            Importar JSON
            <input id="importJsonInput" type="file" accept="application/json" class="hidden" />
          </label>
          <button id="restoreSampleBtn" class="px-4 py-2.5 rounded-xl bg-paper border border-line text-sm font-semibold hover:bg-amberSoft">
            Restaurar exemplo
          </button>
          <button id="clearAllBtn" class="px-4 py-2.5 rounded-xl bg-red-50 text-red-700 border border-red-200 text-sm font-semibold hover:bg-red-100">
            Limpar tudo
          </button>
        </div>
      </div>
    </section>
  </main>

  <!-- Mobile Bottom Navigation -->
  <nav class="md:hidden fixed bottom-0 inset-x-0 z-30 bg-surface/95 backdrop-blur border-t border-line px-2 py-1.5" aria-label="Navegação mobile">
    <div class="max-w-md mx-auto grid grid-cols-4 gap-1">
      <button data-tab="shelf" class="mobile-nav-btn flex flex-col items-center py-1.5 rounded-xl text-xs font-medium">
        <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
        </svg>
        Estante
      </button>
      <button data-tab="session" class="mobile-nav-btn flex flex-col items-center py-1.5 rounded-xl text-xs font-medium">
        <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
        </svg>
        Timer
      </button>
      <button data-tab="stats" class="mobile-nav-btn flex flex-col items-center py-1.5 rounded-xl text-xs font-medium">
        <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 19v-6a2 2 0 00-2-2H5a2 2 0 00-2 2v6a2 2 0 002 2h2a2 2 0 002-2zm0 0V9a2 2 0 012-2h2a2 2 0 012 2v10m-6 0a2 2 0 002 2h2a2 2 0 002-2m0 0V5a2 2 0 012-2h2a2 2 0 012 2v14a2 2 0 01-2 2h-2a2 2 0 01-2-2z" />
        </svg>
        Stats
      </button>
      <button data-tab="settings" class="mobile-nav-btn flex flex-col items-center py-1.5 rounded-xl text-xs font-medium">
        <svg class="w-5 h-5 mb-0.5" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
        Lista
      </button>
    </div>
  </nav>

  <!-- MODAL: Add/Edit Book -->
  <div id="bookModal" class="fixed inset-0 z-50 hidden modal-backdrop flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-surface border border-line w-full sm:max-w-lg rounded-t-3xl sm:rounded-3xl p-6 shadow-float max-h-[92vh] overflow-y-auto">
      <div class="flex items-center justify-between mb-4">
        <h2 id="bookModalTitle" class="editorial-title text-xl font-semibold">Novo livro</h2>
        <button id="closeBookModalBtn" class="p-2 rounded-xl hover:bg-paper text-muted" aria-label="Fechar">✕</button>
      </div>
      <form id="bookForm" class="space-y-3.5">
        <input type="hidden" id="bookIdInput" />
        <div>
          <label class="block text-xs font-semibold text-muted mb-1">Título *</label>
          <input id="bookTitleInput" type="text" required class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Autor *</label>
            <input id="bookAuthorInput" type="text" required class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Status</label>
            <select id="bookStatusInput" class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm">
              <option value="reading">Lendo</option>
              <option value="read">Lido</option>
              <option value="want">Quero ler</option>
            </select>
          </div>
        </div>
        <div class="grid grid-cols-3 gap-3">
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Total pág.</label>
            <input id="bookTotalPagesInput" type="number" min="1" max="5000" value="250" class="w-full px-3 py-2.5 rounded-xl bg-paper border border-line text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Pág. atual</label>
            <input id="bookCurrentPageInput" type="number" min="0" max="5000" value="0" class="w-full px-3 py-2.5 rounded-xl bg-paper border border-line text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Ano conclusão</label>
            <input id="bookYearInput" type="number" min="1900" max="2100" class="w-full px-3 py-2.5 rounded-xl bg-paper border border-line text-sm" />
          </div>
        </div>

        <!-- Cover options -->
        <div class="bg-paper border border-line rounded-2xl p-3.5 space-y-2.5">
          <div class="flex items-center justify-between">
            <label class="text-xs font-semibold text-muted">Capa (URL, arquivo ou automática)</label>
            <button type="button" id="clearCoverBtn" class="text-xs text-terracotta hover:underline">Usar capa automática</button>
          </div>
          <input id="bookCoverUrlInput" type="url" placeholder="https://..." class="w-full px-3 py-2 rounded-xl bg-surface border border-line text-sm" />
          <label class="inline-flex items-center gap-2 text-xs font-medium text-muted cursor-pointer">
            <span class="px-3 py-1.5 rounded-lg bg-surface border border-line text-ink">Escolher imagem</span>
            <input id="bookCoverFileInput" type="file" accept="image/*" class="hidden" />
            <span id="coverFileName" class="truncate max-w-[200px]"></span>
          </label>
        </div>

        <!-- Rating -->
        <div>
          <label class="block text-xs font-semibold text-muted mb-1">Nota (1 a 5 estrelas)</label>
          <div id="modalStarPicker" class="flex items-center gap-1.5"></div>
          <input type="hidden" id="bookRatingInput" value="0" />
        </div>

        <!-- Comment -->
        <div>
          <label class="block text-xs font-semibold text-muted mb-1">Comentário curto / reflexão</label>
          <textarea id="bookCommentInput" rows="2" placeholder="O que ficou deste livro?"
            class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm"></textarea>
        </div>

        <div class="flex items-center justify-between gap-2 pt-2">
          <button type="button" id="deleteBookBtn" class="hidden px-4 py-2.5 rounded-xl bg-red-50 text-red-700 text-sm font-semibold">Excluir</button>
          <div class="flex items-center gap-2 ml-auto">
            <button type="button" id="cancelBookModalBtn" class="px-4 py-2.5 rounded-xl bg-paper border border-line text-sm font-semibold">Cancelar</button>
            <button type="submit" class="px-5 py-2.5 rounded-xl bg-terracotta text-white text-sm font-semibold">Salvar</button>
          </div>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Log Pages (New or Edit) -->
  <div id="pageLogModal" class="fixed inset-0 z-50 hidden modal-backdrop flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-surface border border-line w-full sm:max-w-md rounded-t-3xl sm:rounded-3xl p-6 shadow-float">
      <div class="flex items-center justify-between mb-4">
        <h2 id="pageLogModalTitle" class="editorial-title text-xl font-semibold">Registrar páginas do dia</h2>
        <button id="closePageLogModalBtn" class="p-2 rounded-xl hover:bg-paper text-muted">✕</button>
      </div>
      <form id="pageLogForm" class="space-y-3.5">
        <input type="hidden" id="pageLogIdInput" />
        <div>
          <label class="block text-xs font-semibold text-muted mb-1">Livro (opcional)</label>
          <select id="pageLogBookSelect" class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm"></select>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Páginas lidas *</label>
            <input id="pageLogPagesInput" type="number" min="1" max="2000" required class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Data *</label>
            <input id="pageLogDateInput" type="date" required class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
          </div>
        </div>
        <label class="flex items-center gap-2 text-xs text-muted cursor-pointer">
          <input id="pageLogSyncCheckbox" type="checkbox" checked class="rounded border-line text-terracotta" />
          <span>Atualizar página atual do livro selecionado</span>
        </label>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" id="cancelPageLogBtn" class="px-4 py-2.5 rounded-xl bg-paper border border-line text-sm font-semibold">Cancelar</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl bg-terracotta text-white text-sm font-semibold">Salvar</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Edit Session -->
  <div id="sessionEditModal" class="fixed inset-0 z-50 hidden modal-backdrop flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-surface border border-line w-full sm:max-w-md rounded-t-3xl sm:rounded-3xl p-6 shadow-float">
      <div class="flex items-center justify-between mb-4">
        <h2 class="editorial-title text-xl font-semibold">Editar sessão</h2>
        <button id="closeSessionEditBtn" class="p-2 rounded-xl hover:bg-paper text-muted">✕</button>
      </div>
      <form id="sessionEditForm" class="space-y-3.5">
        <input type="hidden" id="editSessionIdInput" />
        <div>
          <label class="block text-xs font-semibold text-muted mb-1">Livro</label>
          <select id="editSessionBookSelect" class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm"></select>
        </div>
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Minutos</label>
            <input id="editSessionMinutesInput" type="number" min="1" max="600" required class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
          </div>
          <div>
            <label class="block text-xs font-semibold text-muted mb-1">Data</label>
            <input id="editSessionDateInput" type="date" required class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm" />
          </div>
        </div>
        <div class="flex justify-end gap-2 pt-2">
          <button type="button" id="cancelSessionEditBtn" class="px-4 py-2.5 rounded-xl bg-paper border border-line text-sm font-semibold">Cancelar</button>
          <button type="submit" class="px-5 py-2.5 rounded-xl bg-terracotta text-white text-sm font-semibold">Salvar</button>
        </div>
      </form>
    </div>
  </div>

  <!-- MODAL: Quick List Popup -->
  <div id="quickListModal" class="fixed inset-0 z-50 hidden modal-backdrop flex items-end sm:items-center justify-center p-0 sm:p-4">
    <div class="bg-surface border border-line w-full sm:max-w-lg rounded-t-3xl sm:rounded-3xl p-6 shadow-float">
      <div class="flex items-center justify-between mb-3">
        <h2 class="editorial-title text-xl font-semibold">Colar minha lista</h2>
        <button id="closeQuickListBtn" class="p-2 rounded-xl hover:bg-paper text-muted">✕</button>
      </div>
      <p class="text-xs text-muted mb-3">
        Cole no formato: <code>Lidos: [livro, autor, nota]</code>, <code>Lendo: [livro, autor, pagina]</code>, <code>Quero ler: [livro, autor]</code>, <code>Meta do ano: [número] livros.</code>
      </p>
      <textarea id="quickModalTextarea" rows="6"
        class="w-full px-3.5 py-2.5 rounded-xl bg-paper border border-line text-sm font-mono mb-3"></textarea>
      <div class="flex flex-wrap justify-end gap-2">
        <button id="quickModalReplaceBtn" class="px-4 py-2.5 rounded-xl bg-paper border border-line text-sm font-semibold">Substituir</button>
        <button id="quickModalAppendBtn" class="px-4 py-2.5 rounded-xl bg-terracotta text-white text-sm font-semibold">Adicionar à estante</button>
      </div>
    </div>
  </div>

  <!-- MODAL: Confirm Action -->
  <div id="confirmModal" class="fixed inset-0 z-50 hidden modal-backdrop flex items-center justify-center p-4">
    <div class="bg-surface border border-line w-full max-w-sm rounded-3xl p-6 shadow-float">
      <h3 id="confirmTitle" class="editorial-title text-lg font-semibold mb-2">Confirmar ação</h3>
      <p id="confirmMessage" class="text-sm text-muted mb-5"></p>
      <div class="flex justify-end gap-2">
        <button id="confirmCancelBtn" class="px-4 py-2 rounded-xl bg-paper border border-line text-sm font-semibold">Cancelar</button>
        <button id="confirmOkBtn" class="px-4 py-2 rounded-xl bg-terracotta text-white text-sm font-semibold">Confirmar</button>
      </div>
    </div>
  </div>

  <script>
    (function () {
      'use strict';

      const STORAGE_KEY = 'caderno_leituras_v1';
      const NOW = new Date();
      const CURRENT_YEAR = NOW.getFullYear();

      const COVER_PALETTES = [
        { bg: '#B85D43', fg: '#FFFDF9' },
        { bg: '#5F7A65', fg: '#FFFDF9' },
        { bg: '#3B4D5E', fg: '#F7F3EC' },
        { bg: '#8C6D46', fg: '#FFFDF9' },
        { bg: '#6E4F5E', fg: '#FFFDF9' },
      ];

      function todayISO() {
        const d = new Date();
        return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
      }

      function uid() {
        return 'id_' + Math.random().toString(36).slice(2, 10) + '_' + Date.now().toString(36);
      }

      function escapeHtml(str) {
        return String(str || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      function createSampleData() {
        const t = todayISO();
        return {
          goals: {
            annualBooks: 12,
            dailySessions: 3,
            minutesPerSession: 15,
          },
          books: [
            {
              id: 'b_1',
              title: 'Torto Arado',
              author: 'Itamar Vieira Junior',
              status: 'reading',
              totalPages: 264,
              currentPage: 142,
              rating: 5,
              comment: 'Prosa hipnotizante e muito humana.',
              yearFinished: null,
              coverUrl: '',
              paletteIndex: 0,
            },
            {
              id: 'b_2',
              title: 'Dom Casmurro',
              author: 'Machado de Assis',
              status: 'read',
              totalPages: 256,
              currentPage: 256,
              rating: 5,
              comment: 'Ironia afiada do início ao fim.',
              yearFinished: CURRENT_YEAR,
              coverUrl: '',
              paletteIndex: 1,
            },
            {
              id: 'b_3',
              title: 'A Hora da Estrela',
              author: 'Clarice Lispector',
              status: 'want',
              totalPages: 88,
              currentPage: 0,
              rating: 0,
              comment: '',
              yearFinished: null,
              coverUrl: '',
              paletteIndex: 2,
            },
          ],
          sessions: [
            { id: 's_1', bookId: 'b_1', minutes: 15, date: t },
            { id: 's_2', bookId: 'b_2', minutes: 25, date: `${CURRENT_YEAR}-11-18` },
          ],
          pageLogs: [
            { id: 'p_1', bookId: 'b_1', pages: 24, date: t },
            { id: 'p_2', bookId: 'b_2', pages: 60, date: `${CURRENT_YEAR}-11-18` },
          ],
        };
      }

      function loadState() {
        try {
          const raw = localStorage.getItem(STORAGE_KEY);
          if (!raw) return createSampleData();
          const parsed = JSON.parse(raw);
          const sample = createSampleData();
          return {
            goals: { ...sample.goals, ...(parsed.goals || {}) },
            books: Array.isArray(parsed.books) ? parsed.books : sample.books,
            sessions: Array.isArray(parsed.sessions) ? parsed.sessions : [],
            pageLogs: Array.isArray(parsed.pageLogs) ? parsed.pageLogs : [],
          };
        } catch (err) {
          console.error('Erro ao carregar localStorage:', err);
          return createSampleData();
        }
      }

      let state = loadState();
      let activeTab = 'shelf';
      let activeStatus = 'reading';
      let activeYearFilter = 'all';
      let searchQuery = '';

      // Timer state
      let timerSeconds = 0;
      let timerRunning = false;
      let timerInterval = null;

      function saveState() {
        try {
          localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
        } catch (err) {
          showToast('Não foi possível salvar no navegador.');
        }
      }

      function showToast(msg) {
        const toast = document.getElementById('toast');
        const text = document.getElementById('toastText');
        text.textContent = msg;
        toast.classList.remove('opacity-0', '-translate-y-2');
        clearTimeout(showToast._t);
        showToast._t = setTimeout(() => {
          toast.classList.add('opacity-0', '-translate-y-2');
        }, 2800);
      }

      let confirmCallback = null;
      function askConfirm(title, message, onOk) {
        confirmCallback = onOk;
        document.getElementById('confirmTitle').textContent = title;
        document.getElementById('confirmMessage').textContent = message;
        document.getElementById('confirmModal').classList.remove('hidden');
      }

      function closeConfirm() {
        document.getElementById('confirmModal').classList.add('hidden');
        confirmCallback = null;
      }

      function getBookById(id) {
        return state.books.find((b) => b.id === id) || null;
      }

      function getInitials(title) {
        const parts = String(title || 'Livro').trim().split(/\s+/);
        return parts.slice(0, 2).map((p) => p[0] || '').join('').toUpperCase() || 'LV';
      }

      function renderCoverHtml(book, sizeClass = 'w-16 h-24') {
        if (book.coverUrl) {
          return `<img src="${escapeHtml(book.coverUrl)}" alt="Capa de ${escapeHtml(book.title)}"
            onerror="this.style.display='none';this.nextElementSibling.style.display='flex';"
            class="${sizeClass} rounded-xl object-cover shrink-0 border border-line" />
            <div style="display:none;background:${COVER_PALETTES[book.paletteIndex % COVER_PALETTES.length].bg};color:${COVER_PALETTES[book.paletteIndex % COVER_PALETTES.length].fg}"
              class="${sizeClass} rounded-xl shrink-0 items-center justify-center editorial-title font-semibold text-lg">${getInitials(book.title)}</div>`;
        }
        const pal = COVER_PALETTES[(book.paletteIndex || 0) % COVER_PALETTES.length];
        return `<div style="background:${pal.bg};color:${pal.fg}"
          class="${sizeClass} rounded-xl shrink-0 flex items-center justify-center editorial-title font-semibold text-lg shadow-sm">${getInitials(book.title)}</div>`;
      }

      function renderStarsHtml(rating, bookId = null) {
        let html = '<div class="flex items-center gap-0.5" role="group" aria-label="Avaliação">';
        for (let i = 1; i <= 5; i++) {
          const filled = i <= (rating || 0);
          const clickAttr = bookId ? `data-rate-book="${bookId}" data-rate-val="${i}"` : '';
          html += `<button type="button" ${clickAttr} class="star-btn p-0.5 text-base leading-none ${filled ? 'text-terracotta' : 'text-line'} hover:scale-110 transition" aria-label="${i} estrelas">★</button>`;
        }
        html += '</div>';
        return html;
      }

      function renderAll() {
        document.getElementById('currentYearLabel').textContent = CURRENT_YEAR;
        document.querySelectorAll('.stat-year').forEach((el) => (el.textContent = CURRENT_YEAR));

        renderHeaderAndGoals();
        renderBookSelects();
        renderShelf();
        renderSessionsAndPages();
        renderStats();
        renderSettingsInputs();
      }

      function renderHeaderAndGoals() {
        const readThisYear = state.books.filter((b) => b.status === 'read' && Number(b.yearFinished) === CURRENT_YEAR);
        const goal = Math.max(1, Number(state.goals.annualBooks) || 12);
        const pct = Math.min(100, Math.round((readThisYear.length / goal) * 100));

        document.getElementById('annualCompletedCount').textContent = readThisYear.length;
        document.getElementById('annualGoalValue').textContent = goal;
        document.getElementById('annualPctLabel').textContent = `${pct}%`;
        document.getElementById('annualProgressBar').style.width = `${pct}%`;

        const today = todayISO();
        const todaySessions = state.sessions.filter((s) => s.date === today);
        const todayMinutes = todaySessions.reduce((sum, s) => sum + Number(s.minutes || 0), 0);
        const targetSessions = Math.max(1, Number(state.goals.dailySessions) || 3);
        const minPerSession = Math.max(1, Number(state.goals.minutesPerSession) || 15);
        const sessPct = Math.min(100, Math.round((todaySessions.length / targetSessions) * 100));

        document.getElementById('todaySessionsDone').textContent = todaySessions.length;
        document.getElementById('todaySessionsTarget').textContent = targetSessions;
        document.getElementById('todayMinPerSession').textContent = minPerSession;
        document.getElementById('todayMinutesLabel').textContent = `${todayMinutes} min`;
        document.getElementById('todaySessionsBar').style.width = `${sessPct}%`;
        document.getElementById('timerTargetHint').textContent = minPerSession;

        const todayPages = state.pageLogs.filter((p) => p.date === today).reduce((sum, p) => sum + Number(p.pages || 0), 0);
        document.getElementById('todayPagesCount').textContent = todayPages;
      }

      function renderBookSelects() {
        const selects = [
          'timerBookSelect',
          'manualSessionBook',
          'editSessionBookSelect',
          'pageLogBookSelect',
        ];
        const options = ['<option value="">Sem livro específico</option>']
          .concat(state.books.map((b) => `<option value="${b.id}">${escapeHtml(b.title)} — ${escapeHtml(b.author)}</option>`))
          .join('');
        selects.forEach((id) => {
          const el = document.getElementById(id);
          if (!el) return;
          const prev = el.value;
          el.innerHTML = options;
          if (prev && state.books.some((b) => b.id === prev)) el.value = prev;
        });
      }

      function renderShelf() {
        const counts = {
          reading: state.books.filter((b) => b.status === 'reading').length,
          read: state.books.filter((b) => b.status === 'read').length,
          want: state.books.filter((b) => b.status === 'want').length,
        };
        document.getElementById('count-reading').textContent = counts.reading;
        document.getElementById('count-read').textContent = counts.read;
        document.getElementById('count-want').textContent = counts.want;

        document.querySelectorAll('.status-tab').forEach((btn) => {
          const isActive = btn.dataset.status === activeStatus;
          btn.className = `status-tab flex-1 sm:flex-initial px-4 py-2 rounded-xl text-sm font-semibold whitespace-nowrap transition ${
            isActive ? 'bg-terracotta text-white shadow-sm' : 'text-muted hover:text-ink'
          }`;
        });

        // Year filter for Read tab
        const yearSelect = document.getElementById('yearFilterSelect');
        if (activeStatus === 'read') {
          const years = Array.from(
            new Set(state.books.filter((b) => b.status === 'read' && b.yearFinished).map((b) => Number(b.yearFinished)))
          ).sort((a, b) => b - a);
          yearSelect.classList.remove('hidden');
          yearSelect.innerHTML = '<option value="all">Todos os anos</option>' + years.map((y) => `<option value="${y}">${y}</option>`).join('');
          if (activeYearFilter !== 'all' && years.includes(Number(activeYearFilter))) {
            yearSelect.value = String(activeYearFilter);
          } else {
            activeYearFilter = 'all';
            yearSelect.value = 'all';
          }
        } else {
          yearSelect.classList.add('hidden');
        }

        const q = searchQuery.trim().toLowerCase();
        const filtered = state.books.filter((b) => {
          if (b.status !== activeStatus) return false;
          if (activeStatus === 'read' && activeYearFilter !== 'all') {
            if (Number(b.yearFinished) !== Number(activeYearFilter)) return false;
          }
          if (q) {
            return b.title.toLowerCase().includes(q) || b.author.toLowerCase().includes(q);
          }
          return true;
        });

        const grid = document.getElementById('booksGrid');
        const empty = document.getElementById('emptyShelfState');

        if (filtered.length === 0) {
          grid.innerHTML = '';
          empty.classList.remove('hidden');
          return;
        }
        empty.classList.add('hidden');

        grid.innerHTML = filtered
          .map((book) => {
            const total = Math.max(1, Number(book.totalPages) || 1);
            const current = Math.max(0, Math.min(total, Number(book.currentPage) || 0));
            const pct = Math.round((current / total) * 100);

            return `
              <article class="bg-surface border border-line rounded-3xl p-4 shadow-card flex flex-col justify-between gap-4">
                <div class="flex gap-3.5">
                  ${renderCoverHtml(book, 'w-16 h-24')}
                  <div class="min-w-0 flex-1">
                    <div class="flex items-start justify-between gap-2">
                      <h3 class="editorial-title text-base font-semibold leading-snug truncate">${escapeHtml(book.title)}</h3>
                      <button data-edit-book="${book.id}" class="text-xs font-semibold text-terracotta hover:underline shrink-0">Editar</button>
                    </div>
                    <p class="text-xs text-muted truncate mb-1.5">${escapeHtml(book.author)}</p>
                    <div class="flex flex-wrap items-center gap-2 text-xs text-muted">
                      <span>${current}/${total} pág.</span>
                      ${book.status === 'read' && book.yearFinished ? `<span class="px-2 py-0.5 rounded-full bg-sageSoft text-sage font-medium">${book.yearFinished}</span>` : ''}
                    </div>
                    <div class="mt-2">${renderStarsHtml(book.rating, book.id)}</div>
                  </div>
                </div>

                ${
                  book.status === 'reading'
                    ? `<div>
                        <div class="flex items-center justify-between text-xs mb-1">
                          <span class="font-medium text-muted">Progresso</span>
                          <span class="font-semibold text-terracotta">${pct}%</span>
                        </div>
                        <div class="w-full h-2 rounded-full bg-paper border border-line overflow-hidden mb-2.5">
                          <div class="h-full bg-terracotta rounded-full transition-all" style="width:${pct}%"></div>
                        </div>
                        <div class="flex items-center gap-2">
                          <input type="number" min="0" max="${total}" value="${current}" data-quick-page="${book.id}"
                            class="w-24 px-2.5 py-1.5 rounded-xl bg-paper border border-line text-xs font-medium" aria-label="Página atual" />
                          <button data-save-page="${book.id}" class="px-3 py-1.5 rounded-xl bg-paper border border-line hover:bg-amberSoft text-xs font-semibold">Atualizar pág.</button>
                        </div>
                      </div>`
                    : ''
                }

                ${book.comment ? `<p class="text-xs text-muted italic bg-paper rounded-2xl px-3 py-2 border border-line/70">“${escapeHtml(book.comment)}”</p>` : ''}

                <div class="flex flex-wrap items-center gap-1.5 pt-1 border-t border-line/70">
                  ${book.status !== 'reading' ? `<button data-move-book="${book.id}" data-to="reading" class="px-2.5 py-1.5 rounded-xl bg-paper hover:bg-amberSoft text-xs font-semibold">Mover p/ Lendo</button>` : ''}
                  ${book.status !== 'read' ? `<button data-move-book="${book.id}" data-to="read" class="px-2.5 py-1.5 rounded-xl bg-sageSoft text-sage hover:opacity-90 text-xs font-semibold">Marcar Lido</button>` : ''}
                  ${book.status !== 'want' ? `<button data-move-book="${book.id}" data-to="want" class="px-2.5 py-1.5 rounded-xl bg-paper hover:bg-amberSoft text-xs font-semibold">Quero ler</button>` : ''}
                </div>
              </article>
            `;
          })
          .join('');
      }

      function renderSessionsAndPages() {
        const now = new Date();
        const startOfWeek = new Date(now);
        startOfWeek.setDate(now.getDate() - now.getDay());
        startOfWeek.setHours(0, 0, 0, 0);

        const monthPrefix = `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;

        let weekMin = 0, weekCount = 0, monthMin = 0, monthCount = 0;
        state.sessions.forEach((s) => {
          const m = Number(s.minutes || 0);
          const d = new Date(s.date + 'T12:00:00');
          if (!isNaN(d) && d >= startOfWeek) {
            weekMin += m;
            weekCount++;
          }
          if (String(s.date || '').startsWith(monthPrefix)) {
            monthMin += m;
            monthCount++;
          }
        });

        document.getElementById('weekMinutesVal').textContent = `${weekMin} min`;
        document.getElementById('weekSessionsVal').textContent = `${weekCount} ${weekCount === 1 ? 'sessão' : 'sessões'}`;
        document.getElementById('monthMinutesVal').textContent = `${monthMin} min`;
        document.getElementById('monthSessionsVal').textContent = `${monthCount} ${monthCount === 1 ? 'sessão' : 'sessões'}`;

        const sortedSessions = [...state.sessions].sort((a, b) => String(b.date).localeCompare(String(a.date)));
        const sessList = document.getElementById('sessionsList');
        sessList.innerHTML = sortedSessions.length
          ? sortedSessions
              .map((s) => {
                const book = getBookById(s.bookId);
                return `
                  <div class="flex items-center justify-between gap-2 bg-paper border border-line rounded-2xl px-3.5 py-2.5 text-xs">
                    <div class="min-w-0">
                      <p class="font-semibold text-ink truncate">${book ? escapeHtml(book.title) : 'Leitura livre'}</p>
                      <p class="text-muted">${escapeHtml(s.date)} · <strong>${s.minutes} min</strong></p>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                      <button data-edit-session="${s.id}" class="px-2.5 py-1 rounded-lg bg-surface border border-line font-semibold">Editar</button>
                      <button data-del-session="${s.id}" class="px-2.5 py-1 rounded-lg bg-red-50 text-red-700 font-semibold">✕</button>
                    </div>
                  </div>
                `;
              })
              .join('')
          : '<p class="text-xs text-muted">Nenhuma sessão registrada ainda.</p>';

        const sortedPages = [...state.pageLogs].sort((a, b) => String(b.date).localeCompare(String(a.date)));
        const pageList = document.getElementById('pageLogsList');
        pageList.innerHTML = sortedPages.length
          ? sortedPages
              .map((p) => {
                const book = getBookById(p.bookId);
                return `
                  <div class="flex items-center justify-between gap-2 bg-paper border border-line rounded-2xl px-3.5 py-2.5 text-xs">
                    <div class="min-w-0">
                      <p class="font-semibold text-ink truncate">${book ? escapeHtml(book.title) : 'Registro geral'}</p>
                      <p class="text-muted">${escapeHtml(p.date)} · <strong>${p.pages} páginas</strong></p>
                    </div>
                    <div class="flex items-center gap-1.5 shrink-0">
                      <button data-edit-pagelog="${p.id}" class="px-2.5 py-1 rounded-lg bg-surface border border-line font-semibold">Editar</button>
                      <button data-del-pagelog="${p.id}" class="px-2.5 py-1 rounded-lg bg-red-50 text-red-700 font-semibold">✕</button>
                    </div>
                  </div>
                `;
              })
              .join('')
          : '<p class="text-xs text-muted">Nenhum registro de páginas ainda.</p>';
      }

      function renderStats() {
        const months = ['Jan', 'Fev', 'Mar', 'Abr', 'Mai', 'Jun', 'Jul', 'Ago', 'Set', 'Out', 'Nov', 'Dez'];
        const booksByMonth = Array(12).fill(0);
        const pagesByMonth = Array(12).fill(0);
        const minsByMonth = Array(12).fill(0);

        state.books.forEach((b) => {
          if (b.status === 'read' && Number(b.yearFinished) === CURRENT_YEAR) {
            const m = Math.max(0, Math.min(11, (b.monthFinished || 1) - 1));
            booksByMonth[m]++;
          }
        });

        state.pageLogs.forEach((p) => {
          const [y, m] = String(p.date || '').split('-').map(Number);
          if (y === CURRENT_YEAR && m >= 1 && m <= 12) pagesByMonth[m - 1] += Number(p.pages || 0);
        });

        state.sessions.forEach((s) => {
          const [y, m] = String(s.date || '').split('-').map(Number);
          if (y === CURRENT_YEAR && m >= 1 && m <= 12) minsByMonth[m - 1] += Number(s.minutes || 0);
        });

        const totalBooksYear = booksByMonth.reduce((a, b) => a + b, 0);
        const totalPagesYear = pagesByMonth.reduce((a, b) => a + b, 0);
        const totalMinsYear = minsByMonth.reduce((a, b) => a + b, 0);
        const rated = state.books.filter((b) => Number(b.rating) > 0);
        const avgRating = rated.length ? (rated.reduce((s, b) => s + Number(b.rating), 0) / rated.length).toFixed(1) : '—';

        document.getElementById('statBooksYear').textContent = totalBooksYear;
        document.getElementById('statPagesYear').textContent = totalPagesYear;
        document.getElementById('statMinutesYear').textContent = totalMinsYear;
        document.getElementById('statAvgRating').textContent = avgRating;

        drawBarSvg('chartBooks', months, booksByMonth, '#5F7A65');
        drawBarSvg('chartPages', months, pagesByMonth, '#B85D43');
        drawBarSvg('chartMinutes', months, minsByMonth, '#3B4D5E');
      }

      function drawBarSvg(containerId, labels, values, color) {
        const container = document.getElementById(containerId);
        const max = Math.max(1, ...values);
        const bars = values
          .map((v, i) => {
            const pct = Math.round((v / max) * 100);
            return `
              <div class="flex flex-col items-center gap-1 flex-1 min-w-0">
                <span class="text-[10px] text-muted tabular-nums">${v || ''}</span>
                <div class="w-full h-28 bg-paper rounded-lg flex items-end overflow-hidden border border-line/60">
                  <div style="height:${pct}%;background:${color}" class="w-full rounded-t-md transition-all"></div>
                </div>
                <span class="text-[10px] text-muted">${labels[i]}</span>
              </div>
            `;
          })
          .join('');
        container.innerHTML = `<div class="flex items-end gap-1">${bars}</div>`;
      }

      function renderSettingsInputs() {
        document.getElementById('goalAnnualInput').value = state.goals.annualBooks;
        document.getElementById('goalDailySessionsInput').value = state.goals.dailySessions;
        document.getElementById('goalMinutesPerSessionInput').value = state.goals.minutesPerSession;
      }

      // Navigation
      function setTab(tab) {
        activeTab = tab;
        document.querySelectorAll('.tab-panel').forEach((el) => {
          el.classList.toggle('hidden', el.id !== `tab-${tab}`);
        });
        document.querySelectorAll('.nav-btn').forEach((btn) => {
          const active = btn.dataset.tab === tab;
          btn.className = `nav-btn px-3.5 py-1.5 rounded-lg text-sm font-medium transition ${
            active ? 'bg-terracotta text-white' : 'text-muted hover:text-ink'
          }`;
        });
        document.querySelectorAll('.mobile-nav-btn').forEach((btn) => {
          const active = btn.dataset.tab === tab;
          btn.className = `mobile-nav-btn flex flex-col items-center py-1.5 rounded-xl text-xs font-medium ${
            active ? 'text-terracotta bg-amberSoft' : 'text-muted'
          }`;
        });
      }

      // Book Modal
      function openBookModal(book = null) {
        document.getElementById('bookModalTitle').textContent = book ? 'Editar livro' : 'Novo livro';
        document.getElementById('bookIdInput').value = book ? book.id : '';
        document.getElementById('bookTitleInput').value = book ? book.title : '';
        document.getElementById('bookAuthorInput').value = book ? book.author : '';
        document.getElementById('bookStatusInput').value = book ? book.status : activeStatus;
        document.getElementById('bookTotalPagesInput').value = book ? book.totalPages : 250;
        document.getElementById('bookCurrentPageInput').value = book ? book.currentPage : 0;
        document.getElementById('bookYearInput').value = book && book.yearFinished ? book.yearFinished : CURRENT_YEAR;
        document.getElementById('bookCoverUrlInput').value = book && !book.coverUrl.startsWith('data:') ? book.coverUrl : '';
        document.getElementById('coverFileName').textContent = book && book.coverUrl.startsWith('data:') ? 'Imagem salva' : '';
        document.getElementById('bookCommentInput').value = book ? book.comment || '' : '';
        document.getElementById('deleteBookBtn').classList.toggle('hidden', !book);
        setModalRating(book ? book.rating || 0 : 0);
        document.getElementById('bookModal').classList.remove('hidden');
      }

      function setModalRating(val) {
        document.getElementById('bookRatingInput').value = val;
        const picker = document.getElementById('modalStarPicker');
        picker.innerHTML = '';
        for (let i = 1; i <= 5; i++) {
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.textContent = '★';
          btn.className = `text-2xl ${i <= val ? 'text-terracotta' : 'text-line'}`;
          btn.addEventListener('click', () => setModalRating(i));
          picker.appendChild(btn);
        }
      }

      function closeBookModal() {
        document.getElementById('bookModal').classList.add('hidden');
      }

      // Quick List Parser
      function parseQuickList(text) {
        const lines = String(text || '').split(/\r?\n/);
        const importedBooks = [];
        let importedGoal = null;

        lines.forEach((rawLine) => {
          const line = rawLine.trim();
          if (!line) return;

          const goalMatch = line.match(/meta\s+do\s+ano\s*:\s*\[?\s*(\d+)\s*\]?/i);
          if (goalMatch) {
            importedGoal = Math.max(1, Number(goalMatch[1]));
            return;
          }

          const parseItems = (prefixRegex, status) => {
            if (!prefixRegex.test(line)) return false;
            const body = line.replace(prefixRegex, '');
            const matches = [...body.matchAll(/[\[\(]([^\]\)]+)[\]\)]/g)];
            matches.forEach((m, idx) => {
              const parts = m[1].split(',').map((s) => s.trim()).filter(Boolean);
              if (parts.length < 2) return;
              const title = parts[0];
              const author = parts[1];
              let rating = 0;
              let currentPage = 0;
              if (status === 'read' && parts[2]) {
                rating = Math.max(1, Math.min(5, Number(parts[2]) || 0));
              }
              if (status === 'reading' && parts[2]) {
                currentPage = Math.max(0, Number(parts[2]) || 0);
              }
              importedBooks.push({
                id: uid(),
                title,
                author,
                status,
                totalPages: Math.max(200, currentPage + 50),
                currentPage: status === 'read' ? 200 : currentPage,
                rating,
                comment: '',
                yearFinished: status === 'read' ? CURRENT_YEAR : null,
                coverUrl: '',
                paletteIndex: (state.books.length + importedBooks.length + idx) % COVER_PALETTES.length,
              });
            });
            return true;
          };

          if (parseItems(/^lidos?\s*:\s*/i, 'read')) return;
          if (parseItems(/^lendo\s*:\s*/i, 'reading')) return;
          if (parseItems(/^quero\s+ler\s*:\s*/i, 'want')) return;
        });

        return { importedBooks, importedGoal };
      }

      function applyQuickList(text, replace) {
        const { importedBooks, importedGoal } = parseQuickList(text);
        if (!importedBooks.length && !importedGoal) {
          showToast('Não encontrei itens no formato esperado.');
          return;
        }
        if (importedGoal) state.goals.annualBooks = importedGoal;
        if (replace) {
          state.books = importedBooks;
        } else {
          state.books = state.books.concat(importedBooks);
        }
        saveState();
        renderAll();
        showToast(`${importedBooks.length} livro(s) importado(s).`);
      }

      // Event Listeners
      document.querySelectorAll('[data-tab]').forEach((btn) => {
        btn.addEventListener('click', () => setTab(btn.dataset.tab));
      });

      document.querySelectorAll('.status-tab').forEach((btn) => {
        btn.addEventListener('click', () => {
          activeStatus = btn.dataset.status;
          renderShelf();
        });
      });

      document.getElementById('searchInput').addEventListener('input', (e) => {
        searchQuery = e.target.value;
        renderShelf();
      });

      document.getElementById('yearFilterSelect').addEventListener('change', (e) => {
        activeYearFilter = e.target.value;
        renderShelf();
      });

      document.getElementById('openAddBookBtn').addEventListener('click', () => openBookModal(null));
      document.getElementById('emptyAddBtn').addEventListener('click', () => openBookModal(null));
      document.getElementById('closeBookModalBtn').addEventListener('click', closeBookModal);
      document.getElementById('cancelBookModalBtn').addEventListener('click', closeBookModal);

      document.getElementById('editGoalBtn').addEventListener('click', () => setTab('settings'));
      document.getElementById('goSessionBtn').addEventListener('click', () => setTab('session'));
      document.getElementById('openPageLogsBtn').addEventListener('click', () => {
        setTab('session');
        document.getElementById('pageLogsCard').scrollIntoView({ behavior: 'smooth' });
      });

      document.getElementById('clearCoverBtn').addEventListener('click', () => {
        document.getElementById('bookCoverUrlInput').value = '';
        document.getElementById('bookCoverFileInput').value = '';
        document.getElementById('coverFileName').textContent = '';
        document.getElementById('bookModal').dataset.fileCover = '';
      });

      document.getElementById('bookCoverFileInput').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        document.getElementById('coverFileName').textContent = file.name;
        const reader = new FileReader();
        reader.onload = () => {
          document.getElementById('bookModal').dataset.fileCover = reader.result;
        };
        reader.readAsDataURL(file);
      });

      document.getElementById('bookForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const id = document.getElementById('bookIdInput').value;
        const existing = id ? getBookById(id) : null;
        const status = document.getElementById('bookStatusInput').value;
        const totalPages = Math.max(1, Number(document.getElementById('bookTotalPagesInput').value) || 1);
        let currentPage = Math.max(0, Math.min(totalPages, Number(document.getElementById('bookCurrentPageInput').value) || 0));
        if (status === 'read') currentPage = totalPages;

        const fileCover = document.getElementById('bookModal').dataset.fileCover;
        const urlCover = document.getElementById('bookCoverUrlInput').value.trim();
        const coverUrl = fileCover || urlCover || (existing && !urlCover && existing.coverUrl.startsWith('data:') ? existing.coverUrl : '');

        const bookData = {
          id: existing ? existing.id : uid(),
          title: document.getElementById('bookTitleInput').value.trim(),
          author: document.getElementById('bookAuthorInput').value.trim(),
          status,
          totalPages,
          currentPage,
          yearFinished: status === 'read' ? (Number(document.getElementById('bookYearInput').value) || CURRENT_YEAR) : null,
          rating: Number(document.getElementById('bookRatingInput').value) || 0,
          comment: document.getElementById('bookCommentInput').value.trim(),
          coverUrl,
          paletteIndex: existing ? existing.paletteIndex : state.books.length % COVER_PALETTES.length,
        };

        if (existing) {
          state.books = state.books.map((b) => (b.id === id ? bookData : b));
        } else {
          state.books.unshift(bookData);
        }
        document.getElementById('bookModal').dataset.fileCover = '';
        saveState();
        closeBookModal();
        renderAll();
        showToast(existing ? 'Livro atualizado.' : 'Livro adicionado.');
      });

      document.getElementById('deleteBookBtn').addEventListener('click', () => {
        const id = document.getElementById('bookIdInput').value;
        if (!id) return;
        askConfirm('Excluir livro', 'Deseja remover este livro da estante?', () => {
          state.books = state.books.filter((b) => b.id !== id);
          saveState();
          closeBookModal();
          renderAll();
          showToast('Livro removido.');
        });
      });

      // Shelf delegation
      document.getElementById('booksGrid').addEventListener('click', (e) => {
        const editBtn = e.target.closest('[data-edit-book]');
        if (editBtn) {
          const book = getBookById(editBtn.dataset.editBook);
          if (book) openBookModal(book);
          return;
        }

        const rateBtn = e.target.closest('[data-rate-book]');
        if (rateBtn) {
          const book = getBookById(rateBtn.dataset.rateBook);
          if (book) {
            book.rating = Number(rateBtn.dataset.rateVal);
            saveState();
            renderAll();
          }
          return;
        }

        const savePageBtn = e.target.closest('[data-save-page]');
        if (savePageBtn) {
          const book = getBookById(savePageBtn.dataset.savePage);
          const input = document.querySelector(`[data-quick-page="${savePageBtn.dataset.savePage}"]`);
          if (book && input) {
            const newPage = Math.max(0, Math.min(book.totalPages, Number(input.value) || 0));
            const diff = Math.max(0, newPage - book.currentPage);
            book.currentPage = newPage;
            if (diff > 0) {
              state.pageLogs.push({ id: uid(), bookId: book.id, pages: diff, date: todayISO() });
            }
            saveState();
            renderAll();
            showToast('Página atualizada.');
          }
          return;
        }

        const moveBtn = e.target.closest('[data-move-book]');
        if (moveBtn) {
          const book = getBookById(moveBtn.dataset.moveBook);
          const to = moveBtn.dataset.to;
          if (book) {
            book.status = to;
            if (to === 'read') {
              book.yearFinished = book.yearFinished || CURRENT_YEAR;
              book.currentPage = book.totalPages;
            }
            saveState();
            renderAll();
            showToast(`Movido para ${to === 'read' ? 'Lido' : to === 'reading' ? 'Lendo' : 'Quero ler'}.`);
          }
        }
      });

      // Timer
      function updateTimerDisplay() {
        const m = String(Math.floor(timerSeconds / 60)).padStart(2, '0');
        const s = String(timerSeconds % 60).padStart(2, '0');
        document.getElementById('timerDisplay').textContent = `${m}:${s}`;
      }

      document.getElementById('timerToggleBtn').addEventListener('click', () => {
        const btn = document.getElementById('timerToggleBtn');
        if (timerRunning) {
          clearInterval(timerInterval);
          timerRunning = false;
          btn.textContent = 'Retomar';
        } else {
          timerRunning = true;
          btn.textContent = 'Pausar';
          timerInterval = setInterval(() => {
            timerSeconds++;
            updateTimerDisplay();
          }, 1000);
        }
      });

      document.getElementById('timerResetBtn').addEventListener('click', () => {
        clearInterval(timerInterval);
        timerRunning = false;
        timerSeconds = 0;
        updateTimerDisplay();
        document.getElementById('timerToggleBtn').textContent = 'Iniciar';
      });

      document.getElementById('timerSaveBtn').addEventListener('click', () => {
        const mins = Math.max(1, Math.round(timerSeconds / 60));
        const bookId = document.getElementById('timerBookSelect').value || null;
        state.sessions.push({ id: uid(), bookId, minutes: mins, date: todayISO() });
        clearInterval(timerInterval);
        timerRunning = false;
        timerSeconds = 0;
        updateTimerDisplay();
        document.getElementById('timerToggleBtn').textContent = 'Iniciar';
        saveState();
        renderAll();
        showToast(`Sessão de ${mins} min salva.`);
      });

      // Manual Session
      document.getElementById('manualSessionDate').value = todayISO();
      document.getElementById('manualSessionForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const bookId = document.getElementById('manualSessionBook').value || null;
        const minutes = Math.max(1, Number(document.getElementById('manualSessionMinutes').value) || 15);
        const date = document.getElementById('manualSessionDate').value || todayISO();
        state.sessions.push({ id: uid(), bookId, minutes, date });
        saveState();
        renderAll();
        showToast('Sessão registrada.');
      });

      // Sessions Edit/Delete
      document.getElementById('sessionsList').addEventListener('click', (e) => {
        const editBtn = e.target.closest('[data-edit-session]');
        if (editBtn) {
          const s = state.sessions.find((x) => x.id === editBtn.dataset.editSession);
          if (!s) return;
          document.getElementById('editSessionIdInput').value = s.id;
          document.getElementById('editSessionBookSelect').value = s.bookId || '';
          document.getElementById('editSessionMinutesInput').value = s.minutes;
          document.getElementById('editSessionDateInput').value = s.date;
          document.getElementById('sessionEditModal').classList.remove('hidden');
          return;
        }
        const delBtn = e.target.closest('[data-del-session]');
        if (delBtn) {
          state.sessions = state.sessions.filter((x) => x.id !== delBtn.dataset.delSession);
          saveState();
          renderAll();
          showToast('Sessão removida.');
        }
      });

      document.getElementById('sessionEditForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const id = document.getElementById('editSessionIdInput').value;
        const bookId = document.getElementById('editSessionBookSelect').value || null;
        const minutes = Math.max(1, Number(document.getElementById('editSessionMinutesInput').value) || 1);
        const date = document.getElementById('editSessionDateInput').value;
        state.sessions = state.sessions.map((s) => (s.id === id ? { ...s, bookId, minutes, date } : s));
        document.getElementById('sessionEditModal').classList.add('hidden');
        saveState();
        renderAll();
        showToast('Sessão atualizada.');
      });

      document.getElementById('closeSessionEditBtn').addEventListener('click', () => document.getElementById('sessionEditModal').classList.add('hidden'));
      document.getElementById('cancelSessionEditBtn').addEventListener('click', () => document.getElementById('sessionEditModal').classList.add('hidden'));

      // Page Logs Modal
      function openPageLogModal(log = null) {
        document.getElementById('pageLogModalTitle').textContent = log ? 'Editar registro de páginas' : 'Registrar páginas do dia';
        document.getElementById('pageLogIdInput').value = log ? log.id : '';
        document.getElementById('pageLogBookSelect').value = log && log.bookId ? log.bookId : '';
        document.getElementById('pageLogPagesInput').value = log ? log.pages : 20;
        document.getElementById('pageLogDateInput').value = log ? log.date : todayISO();
        document.getElementById('pageLogSyncCheckbox').checked = !log;
        document.getElementById('pageLogModal').classList.remove('hidden');
      }

      document.getElementById('quickLogPagesBtn').addEventListener('click', () => openPageLogModal(null));
      document.getElementById('addPageLogInlineBtn').addEventListener('click', () => openPageLogModal(null));
      document.getElementById('closePageLogModalBtn').addEventListener('click', () => document.getElementById('pageLogModal').classList.add('hidden'));
      document.getElementById('cancelPageLogBtn').addEventListener('click', () => document.getElementById('pageLogModal').classList.add('hidden'));

      document.getElementById('pageLogForm').addEventListener('submit', (e) => {
        e.preventDefault();
        const id = document.getElementById('pageLogIdInput').value;
        const bookId = document.getElementById('pageLogBookSelect').value || null;
        const pages = Math.max(1, Number(document.getElementById('pageLogPagesInput').value) || 1);
        const date = document.getElementById('pageLogDateInput').value || todayISO();
        const sync = document.getElementById('pageLogSyncCheckbox').checked;

        if (id) {
          state.pageLogs = state.pageLogs.map((p) => (p.id === id ? { ...p, bookId, pages, date } : p));
        } else {
          state.pageLogs.push({ id: uid(), bookId, pages, date });
          if (sync && bookId) {
            const book = getBookById(bookId);
            if (book) book.currentPage = Math.min(book.totalPages, book.currentPage + pages);
          }
        }
        document.getElementById('pageLogModal').classList.add('hidden');
        saveState();
        renderAll();
        showToast('Páginas salvas.');
      });

      document.getElementById('pageLogsList').addEventListener('click', (e) => {
        const editBtn = e.target.closest('[data-edit-pagelog]');
        if (editBtn) {
          const log = state.pageLogs.find((x) => x.id === editBtn.dataset.editPagelog);
          if (log) openPageLogModal(log);
          return;
        }
        const delBtn = e.target.closest('[data-del-pagelog]');
        if (delBtn) {
          state.pageLogs = state.pageLogs.filter((x) => x.id !== delBtn.dataset.delPagelog);
          saveState();
          renderAll();
          showToast('Registro removido.');
        }
      });

      // Goals Form
      document.getElementById('goalsForm').addEventListener('submit', (e) => {
        e.preventDefault();
        state.goals.annualBooks = Math.max(1, Number(document.getElementById('goalAnnualInput').value) || 12);
        state.goals.dailySessions = Math.max(1, Number(document.getElementById('goalDailySessionsInput').value) || 3);
        state.goals.minutesPerSession = Math.max(1, Number(document.getElementById('goalMinutesPerSessionInput').value) || 15);
        saveState();
        renderAll();
        showToast('Metas atualizadas.');
      });

      // Quick List buttons
      document.getElementById('openQuickListBtn').addEventListener('click', () => document.getElementById('quickListModal').classList.remove('hidden'));
      document.getElementById('emptyListBtn').addEventListener('click', () => document.getElementById('quickListModal').classList.remove('hidden'));
      document.getElementById('closeQuickListBtn').addEventListener('click', () => document.getElementById('quickListModal').classList.add('hidden'));

      document.getElementById('quickModalAppendBtn').addEventListener('click', () => {
        applyQuickList(document.getElementById('quickModalTextarea').value, false);
        document.getElementById('quickListModal').classList.add('hidden');
      });
      document.getElementById('quickModalReplaceBtn').addEventListener('click', () => {
        applyQuickList(document.getElementById('quickModalTextarea').value, true);
        document.getElementById('quickListModal').classList.add('hidden');
      });
      document.getElementById('importAppendBtn').addEventListener('click', () => applyQuickList(document.getElementById('quickListTextarea').value, false));
      document.getElementById('importReplaceBtn').addEventListener('click', () => applyQuickList(document.getElementById('quickListTextarea').value, true));

      // Export / Import / Reset
      document.getElementById('exportJsonBtn').addEventListener('click', () => {
        const blob = new Blob([JSON.stringify(state, null, 2)], { type: 'application/json' });
        const url = URL.createObjectURL(blob);
        const a = document.createElement('a');
        a.href = url;
        a.download = `caderno-leituras-${todayISO()}.json`;
        a.click();
        URL.revokeObjectURL(url);
        showToast('Backup JSON exportado.');
      });

      document.getElementById('importJsonInput').addEventListener('change', (e) => {
        const file = e.target.files && e.target.files[0];
        if (!file) return;
        const reader = new FileReader();
        reader.onload = () => {
          try {
            const parsed = JSON.parse(reader.result);
            if (!Array.isArray(parsed.books)) throw new Error('Formato inválido');
            state = { ...createSampleData(), ...parsed };
            saveState();
            renderAll();
            showToast('Backup restaurado.');
          } catch {
            showToast('Arquivo JSON inválido.');
          }
        };
        reader.readAsText(file);
      });

      document.getElementById('restoreSampleBtn').addEventListener('click', () => {
        askConfirm('Restaurar exemplo', 'Substituir dados atuais pelos livros de exemplo?', () => {
          state = createSampleData();
          saveState();
          renderAll();
          showToast('Exemplo restaurado.');
        });
      });

      document.getElementById('clearAllBtn').addEventListener('click', () => {
        askConfirm('Limpar tudo', 'Apagar todos os livros, sessões e registros de páginas?', () => {
          state = {
            goals: { annualBooks: 12, dailySessions: 3, minutesPerSession: 15 },
            books: [],
            sessions: [],
            pageLogs: [],
          };
          saveState();
          renderAll();
          showToast('Dados apagados.');
        });
      });

      document.getElementById('confirmCancelBtn').addEventListener('click', closeConfirm);
      document.getElementById('confirmOkBtn').addEventListener('click', () => {
        if (typeof confirmCallback === 'function') confirmCallback();
        closeConfirm();
      });

      // Init
      setTab('shelf');
      renderAll();
    })();
  </script>
</body>
</html>
