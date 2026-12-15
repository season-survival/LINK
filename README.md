[index.html](https://github.com/user-attachments/files/36383672/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>계절생존템 | @season_survival</title>

  <!-- Pretendard 웹폰트 -->
  <link rel="stylesheet" as="style" crossorigin href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css" />
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Pretendard', '-apple-system', 'BlinkMacSystemFont', 'system-ui', 'Roboto', 'sans-serif'],
          },
          colors: {
            ink: '#18181B',
            pageBg: '#F8F9FA',
            softCard: '#F3F4F6',
            coupang: '#E63946',
            toss: '#0064FF',
          }
        }
      }
    };
  </script>

  <style>
    .no-scrollbar::-webkit-scrollbar { display: none; }
    .no-scrollbar { -ms-overflow-style: none; scrollbar-width: none; }

    body {
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, system-ui, sans-serif;
      background-color: #EFF1F4;
      color: #18181B;
      -webkit-tap-highlight-color: transparent;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }
    .animate-fade-up {
      animation: fadeUp 0.22s ease-out forwards;
    }
  </style>
</head>
<body class="min-h-screen flex justify-center sm:py-6 sm:px-4">

  <!-- 메인 모바일 컨테이너 (스레드 인앱 브라우저 최적화 max-w-480px) -->
  <div class="w-full max-w-[480px] bg-pageBg sm:rounded-[28px] sm:shadow-[0_12px_36px_rgba(24,24,27,0.07)] sm:border sm:border-slate-200/80 min-h-screen sm:min-h-[820px] flex flex-col relative overflow-x-hidden">

    <!-- ================= 관리자 진단 및 배포 도우미 서랍 (기본 숨김, ?admin=1 또는 하단 '관리자' 클릭 시 오픈) ================= -->
    <section id="admin-drawer" class="hidden bg-zinc-900 text-white px-5 py-4 border-b border-zinc-800 shadow-lg">
      <div class="flex items-center justify-between mb-3">
        <div class="flex items-center gap-2">
          <span id="admin-dot" class="w-2 h-2 rounded-full bg-amber-400"></span>
          <span class="text-xs font-bold tracking-tight">구글 시트 실시간 연동 진단</span>
        </div>
        <button
          type="button"
          onclick="toggleAdminDrawer(false)"
          class="text-xs text-zinc-400 hover:text-white bg-white/10 hover:bg-white/20 px-2.5 py-1 rounded-lg transition"
        >
          닫기
        </button>
      </div>

      <!-- 상태 진단 안내 박스 -->
      <div class="bg-zinc-800/90 border border-zinc-700/80 rounded-xl p-3.5 text-xs leading-relaxed mb-3">
        <p id="admin-status-title" class="font-bold text-amber-400">시트 데이터 확인 중...</p>
        <p id="admin-status-desc" class="text-zinc-300 mt-1">
          구글 시트(season_survival_상품목록) 연결 상태를 점검하고 있습니다.
        </p>
        <div id="admin-troubleshoot" class="hidden mt-2.5 pt-2.5 border-t border-zinc-700/80 text-[11px] text-zinc-300 space-y-1">
          <p class="font-semibold text-white">💡 해결 방법 (10초 설정):</p>
          <p>1. 구글 시트 우측 상단 초록색 <strong>[공유]</strong> 버튼 클릭</p>
          <p>2. 일반 액세스를 <strong>[링크가 있는 모든 사용자 (뷰어)]</strong>로 변경</p>
          <p>3. 하단 탭 이름이 정확히 <strong>상품목록</strong>인지 확인 후 아래 <strong>[새로고침]</strong> 클릭</p>
        </div>
      </div>

      <div class="flex items-center gap-2">
        <button
          type="button"
          onclick="refreshSheetData()"
          class="flex-1 bg-white text-zinc-900 hover:bg-zinc-100 text-xs font-bold py-2.5 px-3 rounded-xl transition flex items-center justify-center gap-1.5"
        >
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
          </svg>
          <span>새로고침</span>
        </button>
        <button
          type="button"
          onclick="downloadStandaloneHTML()"
          class="flex-1 bg-emerald-500 hover:bg-emerald-600 text-white text-xs font-bold py-2.5 px-3 rounded-xl transition flex items-center justify-center gap-1.5"
        >
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 16v1a3 3 0 003 3h10a3 3 0 003-3v-1m-4-4l-4 4m0 0l-4-4m4 4V4" />
          </svg>
          <span>HTML 파일 다운로드</span>
        </button>
      </div>
    </section>

    <!-- ================= 1. 프로필 헤더 영역 ================= -->
    <header class="bg-white px-5 pt-6 pb-5 border-b border-slate-200/80">
      <div class="flex items-start justify-between gap-3">
        <div class="flex items-center gap-3.5 min-w-0">
          <!-- 브랜드 심볼 아바타 -->
          <div class="w-14 h-14 rounded-2xl bg-zinc-900 text-white flex flex-col items-center justify-center shrink-0 shadow-sm border border-zinc-800">
            <span class="text-[16px] font-extrabold tracking-tight leading-none">계절</span>
            <span class="text-[11px] font-bold text-amber-300 mt-0.5 leading-none">생존템</span>
          </div>

          <div class="min-w-0">
            <div class="flex items-center flex-wrap gap-1.5">
              <h1 class="text-[18px] font-extrabold tracking-tight text-ink">계절생존템</h1>
              <span class="inline-flex items-center px-2 py-0.5 rounded-full bg-amber-50 text-amber-800 border border-amber-200/80 text-[11px] font-semibold">
                ❄ 겨울·자취 검증
              </span>
            </div>

            <!-- 클릭 가능한 스레드 핸들 배지 -->
            <a
              href="https://www.threads.net/@season_survival"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-1 mt-1 px-2.5 py-0.5 rounded-full bg-slate-100 hover:bg-slate-200/80 text-slate-700 text-xs font-semibold transition"
            >
              <span>@season_survival</span>
              <svg class="w-3 h-3 text-slate-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H8M17 7v9" />
              </svg>
            </a>
          </div>
        </div>

        <!-- ?admin=1 접속 시에만 보이는 미니 상태 배지 -->
        <div id="admin-mini-badge" class="hidden shrink-0 items-center gap-1.5 px-2.5 py-1 rounded-full bg-slate-100 border border-slate-200 text-[10.5px] font-semibold text-slate-600">
          <span id="admin-mini-dot" class="w-1.5 h-1.5 rounded-full bg-amber-400 animate-pulse"></span>
          <span id="admin-mini-text">확인 중</span>
        </div>
      </div>

      <!-- 진정성 있는 2줄 소개문 -->
      <p class="mt-3.5 text-[13.5px] text-slate-600 leading-relaxed">
        광고성 극찬 말고 단점부터 까는<br class="sm:hidden" /> 현실 살림·자취템 기록
      </p>
    </header>

    <!-- ================= 2. 즉시 검색바 & 동적 카테고리 필터 ================= -->
    <div class="sticky top-0 z-20 bg-pageBg/95 backdrop-blur-md px-5 pt-3.5 pb-3 border-b border-slate-200/80">
      <div class="relative">
        <svg class="w-4 h-4 text-slate-400 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
        </svg>
        <input
          id="search-input"
          type="text"
          placeholder="번호(#01) 또는 상품명·키워드 검색"
          oninput="handleSearch(this.value)"
          class="w-full bg-white border border-slate-200 rounded-2xl pl-10 pr-9 py-2.5 text-sm text-ink placeholder:text-slate-400 focus:outline-none focus:border-zinc-800 focus:ring-1 focus:ring-zinc-800 transition shadow-sm"
        />
        <button
          id="clear-search-btn"
          type="button"
          onclick="clearSearch()"
          aria-label="검색어 지우기"
          class="hidden absolute right-2.5 top-1/2 -translate-y-1/2 text-slate-400 hover:text-slate-700 p-1.5 rounded-full"
        >
          <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- 카테고리 필터 알약 버튼 -->
      <div id="category-pills" class="flex items-center gap-1.5 overflow-x-auto no-scrollbar mt-3 pb-0.5">
        <!-- JS 동적 렌더링 -->
      </div>
    </div>

    <!-- ================= 3. 상품 큐레이션 리스트 ================= -->
    <main class="flex-1 px-5 py-4">
      <div class="flex items-center justify-between mb-3">
        <span id="item-count" class="text-xs font-semibold text-slate-500">총 0개 아이템</span>
        <span class="text-[11px] text-slate-400">번호순 · 새 탭 이동</span>
      </div>

      <!-- 초기 로딩 스켈레톤 -->
      <div id="loading-skeleton" class="space-y-3.5">
        <div class="bg-white border border-slate-200/80 rounded-2xl p-4 animate-pulse space-y-3">
          <div class="flex gap-2">
            <div class="h-5 w-10 bg-slate-200 rounded-full"></div>
            <div class="h-5 w-16 bg-slate-100 rounded-full"></div>
          </div>
          <div class="h-5 w-3/4 bg-slate-200 rounded-lg"></div>
          <div class="h-4 w-full bg-slate-100 rounded-lg"></div>
          <div class="h-14 w-full bg-softCard rounded-xl"></div>
          <div class="h-11 w-full bg-slate-200 rounded-xl"></div>
        </div>
      </div>

      <!-- 실제 상품 카드 목록 -->
      <div id="product-list" class="hidden space-y-4">
        <!-- JS 동적 렌더링 -->
      </div>

      <!-- 검색 결과 없음 안내 -->
      <div id="empty-state" class="hidden py-14 text-center bg-white rounded-2xl border border-slate-200/80">
        <div class="text-2xl mb-2">🔍</div>
        <p class="text-sm font-bold text-ink">찾으시는 아이템이 없어요</p>
        <p class="text-xs text-slate-400 mt-1">번호(예: 01)나 다른 키워드로 검색해 보세요.</p>
        <button
          type="button"
          onclick="resetFilters()"
          class="mt-4 text-xs font-semibold bg-slate-100 hover:bg-slate-200 text-slate-700 px-3.5 py-2 rounded-xl transition"
        >
          전체 목록 보기
        </button>
      </div>
    </main>

    <!-- ================= 4. 푸터 (법적 필수 대가성 문구 & 관리자 토글) ================= -->
    <footer class="mt-auto px-5 pt-2 pb-7">
      <div class="bg-white border border-slate-200/80 rounded-2xl px-4 py-3.5 text-center">
        <p class="text-[11px] text-slate-500 leading-relaxed">
          이 페이지의 일부 링크는 쿠팡 파트너스 활동의 일환으로, 구매 시 일정액의 수수료를 제공받을 수 있습니다.
        </p>
      </div>

      <div class="mt-3.5 flex items-center justify-center gap-2.5 text-[11px] text-slate-400">
        <a
          href="https://www.threads.net/@season_survival"
          target="_blank"
          rel="noopener noreferrer"
          class="hover:text-slate-600 transition"
        >
          Threads @season_survival
        </a>
        <span>·</span>
        <button
          type="button"
          onclick="toggleAdminDrawer()"
          class="hover:text-slate-600 transition p-1"
        >
          관리자
        </button>
      </div>
    </footer>
  </div>

  <!-- 토스트 알림 -->
  <div id="toast" class="pointer-events-none fixed bottom-6 left-1/2 -translate-x-1/2 z-50 bg-zinc-900 text-white text-xs font-semibold px-4 py-2.5 rounded-full shadow-lg opacity-0 transition-opacity duration-200 whitespace-nowrap">
    알림
  </div>

  <script>
    // =========================================================================
    // 1. 새로 초기화된 구글 시트 하드코딩 설정 (@season_survival)
    // =========================================================================
    const SHEET_ID = "1CJ0vRIuFdTDx3_67S-kxtkyn8QlyhNkVM3O39sq8SaI";
    const SHEET_NAME = "상품목록";

    // 시트가 아직 비공개이거나 네트워크 장애 시 안전하게 보여줄 기본 상품 데이터
    const FALLBACK_PRODUCTS = [
      {
        number: "01",
        category: "겨울·가습",
        title: "쿠쿠 스테인리스 아이편한 초음파 가습기 S",
        summary: "가열식 전기세는 부담스럽고 플라스틱 물때는 찝찝할 때 제일 무난한 타협점",
        pros: "통스테인리스 수조 분리 세척·열탕 소독 가능, 저전력·저소음",
        cons: "최대 분무로 오래 틀면 주변 바닥이 살짝 축축해질 수 있음",
        coupangUrl: "https://link.coupang.com/a/jvcAlxvKJp",
        tossUrl: ""
      },
      {
        number: "02",
        category: "욕실·보습",
        title: "도브 Miffy 뷰티너리싱 바디워시 (1kg)",
        summary: "여름엔 미끌거려서 호불호 갈리는데 겨울엔 오히려 보습막 쳐줘서 딱 좋음",
        pros: "샤워 후 살 덜 땡김, 1kg 짐승 용량, 귀여운 미피 에디션",
        cons: "뽀득뽀득한 마무리감 선호하면 미끌거린다고 느낄 수 있음",
        coupangUrl: "https://link.coupang.com/a/jofSLlGCaa",
        tossUrl: ""
      }
    ];

    const state = {
      products: [],
      selectedCategory: "전체",
      searchQuery: "",
      isLiveSynced: false,
      syncSource: "",
      errorReason: "",
      isAdminMode: false,
      drawerOpen: false
    };

    // =========================================================================
    // 2. Google Visualization API (fetch + JSONP 이중 폴백 로더)
    // =========================================================================
    function buildGvizUrl(extraTqx) {
      const encodedSheet = encodeURIComponent(SHEET_NAME);
      const tqx = extraTqx ? `out:json;${extraTqx}` : "out:json";
      return `https://docs.google.com/spreadsheets/d/${SHEET_ID}/gviz/tq?tqx=${encodeURIComponent(tqx)}&headers=1&sheet=${encodedSheet}&_ts=${Date.now()}`;
    }

    // 1차 시도: 표준 fetch로 gviz JSON 응답 파싱
    async function fetchViaStandardFetch() {
      const response = await fetch(buildGvizUrl(""), {
        method: "GET",
        cache: "no-store"
      });

      if (!response.ok) {
        throw new Error(`HTTP ${response.status} 오류`);
      }

      const rawText = await response.text();

      // 비공개 시트일 경우 구글 로그인 HTML이 반환됨
      if (rawText.trim().startsWith("<!DOCTYPE") || rawText.includes("<html")) {
        throw new Error("시트가 비공개 상태입니다. [공유 → 링크가 있는 모든 사용자]로 변경해 주세요.");
      }

      const jsonStart = rawText.indexOf("{");
      const jsonEnd = rawText.lastIndexOf("}");
      if (jsonStart === -1 || jsonEnd === -1) {
        throw new Error("구글 시트 응답 형식을 해석할 수 없습니다.");
      }

      const parsed = JSON.parse(rawText.slice(jsonStart, jsonEnd + 1));
      if (parsed.status === "error") {
        const msg = parsed.errors && parsed.errors[0] ? parsed.errors[0].detailed_message : "시트 쿼리 오류";
        throw new Error(msg);
      }

      return parsed;
    }

    // 2차 시도: CORS 환경 대응용 JSONP (responseHandler) 폴백
    function fetchViaJSONP() {
      return new Promise((resolve, reject) => {
        const callbackName = "__gvizCb_" + Date.now() + "_" + Math.floor(Math.random() * 10000);
        const script = document.createElement("script");
        let settled = false;

        const cleanup = () => {
          delete window[callbackName];
          if (script.parentNode) {
            script.parentNode.removeChild(script);
          }
        };

        const timer = setTimeout(() => {
          if (!settled) {
            settled = true;
            cleanup();
            reject(new Error("구글 시트 응답 시간 초과 (비공개 시트이거나 네트워크 지연)"));
          }
        }, 7000);

        window[callbackName] = (data) => {
          if (!settled) {
            settled = true;
            clearTimeout(timer);
            cleanup();
            if (data && data.status === "error") {
              reject(new Error("시트 탭 이름('상품목록') 또는 공유 권한을 확인해 주세요."));
            } else {
              resolve(data);
            }
          }
        };

        script.onerror = () => {
          if (!settled) {
            settled = true;
            clearTimeout(timer);
            cleanup();
            reject(new Error("시트 접근 권한이 없거나 네트워크 오류입니다."));
          }
        };

        script.src = buildGvizUrl(`responseHandler:${callbackName}`);
        document.head.appendChild(script);
      });
    }

    // gviz table 객체를 상품 배열로 변환 (헤더 이름 우선 + 열 위치 폴백 지원)
    function parseGvizTable(gvizData) {
      const table = gvizData && gvizData.table;
      if (!table || !Array.isArray(table.rows)) {
        throw new Error("시트 테이블 데이터를 찾을 수 없습니다.");
      }

      const cols = (table.cols || []).map(c => (c.label || "").replace(/\s+/g, ""));
      const findColIndex = (candidates, fallbackIndex) => {
        const found = cols.findIndex(label => candidates.includes(label));
        return found !== -1 ? found : fallbackIndex;
      };

      const idxNum = findColIndex(["번호", "순번", "No"], 0);
      const idxCat = findColIndex(["카테고리", "분류"], 1);
      const idxTitle = findColIndex(["상품명", "제품명", "이름"], 2);
      const idxSummary = findColIndex(["한줄평", "설명", "코멘트"], 3);
      const idxPros = findColIndex(["장점", "좋은점"], 4);
      const idxCons = findColIndex(["아쉬운점", "단점"], 5);
      const idxCoupang = findColIndex(["쿠팡링크", "쿠팡", "링크"], 6);
      const idxToss = findColIndex(["토스링크", "토스", "토스쇼핑"], 7);
      const idxVisible = findColIndex(["노출여부", "노출", "공개"], 8);

      const getCellText = (row, idx) => {
        if (!row || !row.c || idx < 0 || idx >= row.c.length || !row.c[idx]) return "";
        const cell = row.c[idx];
        const val = cell.f !== undefined && cell.f !== null ? cell.f : cell.v;
        return val === null || val === undefined ? "" : String(val).trim();
      };

      const hiddenTokens = new Set(["N", "FALSE", "숨김", "X", "NO", "0"]);
      const products = [];

      table.rows.forEach((row) => {
        const title = getCellText(row, idxTitle);
        // 빈 행 또는 헤더 중복 행 건너뛰기
        if (!title || title === "상품명") return;

        const visibleVal = getCellText(row, idxVisible).toUpperCase();
        if (hiddenTokens.has(visibleVal)) return;

        const rawNum = getCellText(row, idxNum).replace(/^#/, "");
        const formattedNum = rawNum || String(products.length + 1).padStart(2, "0");

        products.push({
          number: formattedNum,
          category: getCellText(row, idxCat) || "추천템",
          title,
          summary: getCellText(row, idxSummary),
          pros: getCellText(row, idxPros),
          cons: getCellText(row, idxCons),
          coupangUrl: getCellText(row, idxCoupang),
          tossUrl: getCellText(row, idxToss)
        });
      });

      return products;
    }

    // 통합 로드 함수
    async function loadProducts() {
      updateDiagnosticUI("loading");

      try {
        let gvizData;
        try {
          gvizData = await fetchViaStandardFetch();
          state.syncSource = "gviz-fetch";
        } catch (fetchErr) {
          // CORS 등 브라우저 제한 시 JSONP 방식으로 자동 재시도
          gvizData = await fetchViaJSONP();
          state.syncSource = "gviz-jsonp";
        }

        const items = parseGvizTable(gvizData);
        if (items.length === 0) {
          throw new Error("시트의 '상품목록' 탭에 노출 가능한 상품 데이터가 없습니다.");
        }

        state.products = items;
        state.isLiveSynced = true;
        state.errorReason = "";
        updateDiagnosticUI("connected");
      } catch (err) {
        console.warn("[계절생존템] 구글 시트 연결 대기 중, 기본 내장 상품을 표시합니다:", err.message);
        state.products = JSON.parse(JSON.stringify(FALLBACK_PRODUCTS));
        state.isLiveSynced = false;
        state.errorReason = err.message || "구글 시트 연결 실패";
        updateDiagnosticUI("fallback");
      } finally {
        const availableCats = new Set(["전체", ...state.products.map(p => p.category)]);
        if (!availableCats.has(state.selectedCategory)) {
          state.selectedCategory = "전체";
        }

        document.getElementById("loading-skeleton").classList.add("hidden");
        document.getElementById("product-list").classList.remove("hidden");

        renderCategories();
        renderProducts();
      }
    }

    // =========================================================================
    // 3. UI 렌더링 (카테고리 필터 & 상품 카드)
    // =========================================================================
    function renderCategories() {
      const container = document.getElementById("category-pills");
      const uniqueCats = ["전체", ...new Set(state.products.map(p => p.category).filter(Boolean))];

      container.innerHTML = uniqueCats.map(cat => {
        const isActive = state.selectedCategory === cat;
        const btnClass = isActive
          ? "bg-zinc-900 text-white border-zinc-900 shadow-sm"
          : "bg-white text-slate-600 border-slate-200 hover:bg-slate-100";
        return `
          <button
            type="button"
            onclick="selectCategory('${escapeAttr(cat)}')"
            class="shrink-0 px-3.5 py-1.5 rounded-full text-xs font-semibold border transition ${btnClass}"
          >
            ${escapeHtml(cat)}
          </button>
        `;
      }).join("");
    }

    function getFilteredProducts() {
      const query = state.searchQuery.trim().toLowerCase().replace(/^#/, "");
      return state.products.filter(item => {
        if (state.selectedCategory !== "전체" && item.category !== state.selectedCategory) {
          return false;
        }
        if (!query) return true;
        return (
          item.number.toLowerCase().includes(query) ||
          item.title.toLowerCase().includes(query) ||
          item.summary.toLowerCase().includes(query) ||
          item.category.toLowerCase().includes(query) ||
          item.pros.toLowerCase().includes(query)
        );
      });
    }

    function renderProducts() {
      const listEl = document.getElementById("product-list");
      const emptyEl = document.getElementById("empty-state");
      const countEl = document.getElementById("item-count");

      const filtered = getFilteredProducts();
      countEl.textContent = `총 ${filtered.length}개 아이템`;

      if (filtered.length === 0) {
        listEl.innerHTML = "";
        emptyEl.classList.remove("hidden");
        return;
      }

      emptyEl.classList.add("hidden");

      listEl.innerHTML = filtered.map(item => {
        const copyTargetUrl = item.coupangUrl || item.tossUrl || "";
        const hasCoupang = Boolean(item.coupangUrl);
        const hasToss = Boolean(item.tossUrl);

        return `
          <article class="bg-white border border-slate-200/90 rounded-2xl p-4 shadow-[0_2px_10px_rgba(24,24,27,0.03)] hover:border-slate-300 transition animate-fade-up">
            <!-- 상단 행: #번호 배지 + 카테고리 알약 + 링크 복사 아이콘 버튼 -->
            <div class="flex items-center justify-between gap-2 mb-2.5">
              <div class="flex items-center gap-1.5 flex-wrap">
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full bg-zinc-900 text-white text-xs font-extrabold tracking-tight">
                  #${escapeHtml(item.number)}
                </span>
                <span class="inline-flex items-center px-2.5 py-0.5 rounded-full bg-slate-100 text-slate-600 text-[11px] font-semibold">
                  ${escapeHtml(item.category)}
                </span>
              </div>

              ${copyTargetUrl ? `
                <button
                  type="button"
                  onclick="copyLink('${escapeAttr(copyTargetUrl)}', '#${escapeAttr(item.number)}')"
                  title="상품 링크 복사"
                  aria-label="상품 링크 복사"
                  class="inline-flex items-center gap-1 px-2.5 py-1 rounded-lg text-[11px] font-medium text-slate-500 hover:text-ink hover:bg-slate-100 transition shrink-0"
                >
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
                  </svg>
                  <span>링크복사</span>
                </button>
              ` : ""}
            </div>

            <!-- 상품명 -->
            <h2 class="text-[16px] font-bold text-ink leading-snug tracking-tight">
              ${escapeHtml(item.title)}
            </h2>

            <!-- 솔직 한줄평 -->
            ${item.summary ? `
              <p class="mt-1.5 text-[13.5px] text-slate-600 leading-relaxed">
                ${escapeHtml(item.summary)}
              </p>
            ` : ""}

            <!-- 좋은 점 / 아쉬운 점 콜아웃 박스 -->
            ${(item.pros || item.cons) ? `
              <div class="mt-3 bg-softCard border border-slate-200/70 rounded-xl p-3 space-y-1.5 text-[12px] leading-snug">
                ${item.pros ? `
                  <div class="flex items-start gap-2">
                    <span class="shrink-0 font-semibold text-slate-800">👍 좋은 점</span>
                    <span class="text-slate-700">${escapeHtml(item.pros)}</span>
                  </div>
                ` : ""}
                ${item.cons ? `
                  <div class="flex items-start gap-2">
                    <span class="shrink-0 font-semibold text-slate-600">🤔 아쉬운 점</span>
                    <span class="text-slate-500">${escapeHtml(item.cons)}</span>
                  </div>
                ` : ""}
              </div>
            ` : ""}

            <!-- 하단 구매 CTA 버튼 -->
            ${(hasCoupang || hasToss) ? `
              <div class="mt-3.5 flex flex-col sm:flex-row items-stretch sm:items-center gap-2">
                ${hasCoupang ? `
                  <a
                    href="${escapeHtml(item.coupangUrl)}"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="flex-1 py-3 px-4 rounded-xl bg-zinc-900 hover:bg-zinc-800 text-white text-[13px] font-bold flex items-center justify-center gap-1.5 transition shadow-sm"
                  >
                    <span>쿠팡에서 최저가 보기</span>
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H8M17 7v9" />
                    </svg>
                  </a>
                ` : ""}
                ${hasToss ? `
                  <a
                    href="${escapeHtml(item.tossUrl)}"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="${hasCoupang ? "sm:shrink-0 px-3.5 bg-blue-50 hover:bg-blue-100 text-toss border border-blue-200/80" : "flex-1 px-4 bg-toss hover:bg-blue-700 text-white"} py-3 rounded-xl text-[13px] font-bold flex items-center justify-center gap-1 transition"
                  >
                    <span>토스쇼핑에서 보기</span>
                    <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M7 17L17 7M17 7H8M17 7v9" />
                    </svg>
                  </a>
                ` : ""}
              </div>
            ` : ""}
          </article>
        `;
      }).join("");
    }

    // =========================================================================
    // 4. 검색·카테고리 필터·클립보드 복사 인터랙션
    // =========================================================================
    function selectCategory(category) {
      state.selectedCategory = category;
      renderCategories();
      renderProducts();
    }

    function handleSearch(val) {
      state.searchQuery = val;
      document.getElementById("clear-search-btn").classList.toggle("hidden", !val);
      renderProducts();
    }

    function clearSearch() {
      document.getElementById("search-input").value = "";
      handleSearch("");
    }

    function resetFilters() {
      state.selectedCategory = "전체";
      clearSearch();
      renderCategories();
      renderProducts();
    }

    function copyLink(url, label) {
      if (!url) return;
      try {
        const temp = document.createElement("textarea");
        temp.value = url;
        temp.style.position = "fixed";
        temp.style.opacity = "0";
        document.body.appendChild(temp);
        temp.focus();
        temp.select();
        const success = document.execCommand("copy");
        document.body.removeChild(temp);
        showToast(success ? `${label} 상품 링크가 복사되었어요!` : "링크 복사에 실패했습니다.");
      } catch (e) {
        showToast("링크 복사에 실패했습니다.");
      }
    }

    // =========================================================================
    // 5. 관리자 진단 서랍 & 독립 HTML 다운로드
    // =========================================================================
    function toggleAdminDrawer(forceState) {
      state.drawerOpen = typeof forceState === "boolean" ? forceState : !state.drawerOpen;
      document.getElementById("admin-drawer").classList.toggle("hidden", !state.drawerOpen);
    }

    function updateDiagnosticUI(status) {
      const adminDot = document.getElementById("admin-dot");
      const statusTitle = document.getElementById("admin-status-title");
      const statusDesc = document.getElementById("admin-status-desc");
      const troubleshoot = document.getElementById("admin-troubleshoot");

      const miniBadge = document.getElementById("admin-mini-badge");
      const miniDot = document.getElementById("admin-mini-dot");
      const miniText = document.getElementById("admin-mini-text");

      if (state.isAdminMode) {
        miniBadge.classList.remove("hidden");
        miniBadge.classList.add("inline-flex");
      }

      if (status === "connected") {
        adminDot.className = "w-2 h-2 rounded-full bg-emerald-400";
        statusTitle.className = "font-bold text-emerald-400";
        statusTitle.textContent = `✅ 구글 시트 실시간 연결됨 (${state.products.length}개 상품)`;
        statusDesc.textContent = `season_survival_상품목록(${SHEET_NAME} 탭)과 정상 동기화되었습니다. 시트에서 수정 후 새로고침하면 즉시 반영됩니다.`;
        troubleshoot.classList.add("hidden");

        miniDot.className = "w-1.5 h-1.5 rounded-full bg-emerald-500";
        miniText.textContent = "시트 실시간 연결됨";
      } else if (status === "fallback") {
        adminDot.className = "w-2 h-2 rounded-full bg-amber-400";
        statusTitle.className = "font-bold text-amber-400";
        statusTitle.textContent = "⚠️ 기본 내장 데이터 표시 중 (시트 공유 확인 필요)";
        statusDesc.textContent = `사유: ${state.errorReason}`;
        troubleshoot.classList.remove("hidden");

        miniDot.className = "w-1.5 h-1.5 rounded-full bg-amber-500";
        miniText.textContent = "기본 데이터 모드";
      } else {
        adminDot.className = "w-2 h-2 rounded-full bg-amber-400 animate-pulse";
        statusTitle.className = "font-bold text-amber-400";
        statusTitle.textContent = "구글 시트 데이터 불러오는 중...";
        statusDesc.textContent = "잠시만 기다려 주세요.";
        troubleshoot.classList.add("hidden");

        miniDot.className = "w-1.5 h-1.5 rounded-full bg-amber-400 animate-pulse";
        miniText.textContent = "연결 확인 중";
      }
    }

    async function refreshSheetData() {
      showToast("구글 시트 데이터를 다시 불러오는 중...");
      await loadProducts();
      if (state.isLiveSynced) {
        showToast(`동기화 완료! 총 ${state.products.length}개 상품을 불러왔습니다.`);
      } else {
        showToast("시트 공유 권한을 '링크가 있는 모든 사용자'로 설정해 주세요.");
      }
    }

    function downloadStandaloneHTML() {
      const wasDrawerOpen = state.drawerOpen;
      const drawerEl = document.getElementById("admin-drawer");
      const miniBadgeEl = document.getElementById("admin-mini-badge");

      // 방문자 배포용 스냅샷을 위해 관리자 UI를 숨긴 상태로 직렬화
      drawerEl.classList.add("hidden");
      miniBadgeEl.classList.add("hidden");
      miniBadgeEl.classList.remove("inline-flex");

      try {
        const htmlContent = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
        const blob = new Blob([htmlContent], { type: "text/html;charset=utf-8" });
        const blobUrl = URL.createObjectURL(blob);

        const link = document.createElement("a");
        link.href = blobUrl;
        link.download = "index.html";
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
        URL.revokeObjectURL(blobUrl);

        showToast("index.html 파일이 다운로드되었습니다!");
      } catch (err) {
        console.error(err);
        showToast("파일 다운로드 중 오류가 발생했습니다.");
      } finally {
        if (wasDrawerOpen) drawerEl.classList.remove("hidden");
        if (state.isAdminMode) {
          miniBadgeEl.classList.remove("hidden");
          miniBadgeEl.classList.add("inline-flex");
        }
      }
    }

    // =========================================================================
    // 6. 유틸리티 및 앱 초기화
    // =========================================================================
    let toastTimeout = null;
    function showToast(message) {
      const toastEl = document.getElementById("toast");
      toastEl.textContent = message;
      toastEl.classList.remove("opacity-0");
      toastEl.classList.add("opacity-100");
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        toastEl.classList.remove("opacity-100");
        toastEl.classList.add("opacity-0");
      }, 2400);
    }

    function escapeHtml(str) {
      if (!str) return "";
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#039;");
    }

    function escapeAttr(str) {
      if (!str) return "";
      return String(str).replace(/\\/g, "\\\\").replace(/'/g, "\\'");
    }

    window.addEventListener("DOMContentLoaded", () => {
      try {
        const params = new URLSearchParams(window.location.search);
        if (params.get("admin") === "1") {
          state.isAdminMode = true;
          toggleAdminDrawer(true);
        }
      } catch (e) {
        // 무시
      }

      loadProducts();
    });
  </script>
</body>
</html>
