<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Woong's House</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
:root {
  --bg: #ffffff; --bg2: #f9f9f9; --bg3: #f2f2f2;
  --border: #e8e8e8; --border2: #d4d4d4;
  --text: #111111; --text2: #555555; --text3: #999999;
  --green: #1a7a3f; --green-bg: #edf7f1;
  --amber: #9a5f00; --amber-bg: #fff8eb;
  --red: #b03030; --red-bg: #fdf0f0;
  --blue: #1a4d8f; --blue-bg: #eef3fc;
  --radius: 10px; --radius-sm: 6px;
}
body { font-family: 'Noto Sans KR', sans-serif; background: var(--bg); color: var(--text); font-size: 14px; line-height: 1.6; -webkit-font-smoothing: antialiased; }

/* NAV */
.nav { position: sticky; top: 0; z-index: 100; background: rgba(255,255,255,0.96); backdrop-filter: blur(8px); border-bottom: 1px solid var(--border); }
.nav-inner { max-width: 780px; margin: 0 auto; display: flex; align-items: center; padding: 0 1.5rem; }
.nav-logo { font-size: 14px; font-weight: 700; letter-spacing: -0.3px; padding-right: 1rem; margin-right: 1rem; border-right: 1px solid var(--border); white-space: nowrap; color: var(--text); text-decoration: none; }
.nav-tabs { display: flex; }
.nav-tab { padding: 0 1rem; height: 48px; display: flex; align-items: center; font-size: 13px; color: var(--text2); cursor: pointer; border: none; background: none; font-family: 'Noto Sans KR', sans-serif; border-bottom: 2px solid transparent; transition: color 0.15s; white-space: nowrap; }
.nav-tab:hover { color: var(--text); }
.nav-tab.active { color: var(--text); border-bottom-color: var(--text); font-weight: 500; }
.nav-right { margin-left: auto; font-family: 'DM Mono', monospace; font-size: 11px; color: var(--text3); }

/* PAGES */
.page { display: none; }
.page.active { display: block; }
.shell { max-width: 780px; margin: 0 auto; padding: 2rem 1.5rem 5rem; }

/* HERO */
.hero { padding: 2.5rem 0 2rem; border-bottom: 1px solid var(--border); margin-bottom: 2rem; }
.hero-label { font-size: 11px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
.hero-title { font-size: 28px; font-weight: 700; letter-spacing: -0.8px; line-height: 1.2; }
.hero-sub { font-size: 13px; color: var(--text2); margin-top: 8px; }

/* STATS */
.stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px; background: var(--border); border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; margin-bottom: 2rem; }
.stat { background: var(--bg); padding: 1.25rem; }
.stat-label { font-size: 11px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 6px; }
.stat-value { font-family: 'DM Mono', monospace; font-size: 28px; font-weight: 500; line-height: 1; }
.stat-note { font-size: 11px; color: var(--text3); margin-top: 6px; }
.progress-track { height: 2px; background: var(--border2); margin-top: 10px; border-radius: 1px; overflow: hidden; }
.progress-fill { height: 100%; background: var(--text); border-radius: 1px; transition: width 0.4s ease; }

/* SECTION */
.section { margin-bottom: 2.5rem; }
.section-title { font-size: 11px; font-weight: 500; color: var(--text3); text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 10px; display: flex; align-items: center; gap: 10px; }
.section-title::after { content: ''; flex: 1; height: 1px; background: var(--border); }

/* CARD */
.card { border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; }

/* TIMELINE */
.tl-item { display: flex; align-items: flex-start; gap: 14px; padding: 1rem 1.25rem; border-bottom: 1px solid var(--border); transition: background 0.1s; }
.tl-item:last-child { border-bottom: none; }
.tl-item:hover { background: var(--bg2); }
.tl-dot { width: 8px; height: 8px; border-radius: 50%; flex-shrink: 0; margin-top: 6px; }
.tl-content { flex: 1; }
.tl-name { font-size: 13px; font-weight: 500; }
.tl-sub { font-size: 12px; color: var(--text2); margin-top: 2px; }
.tl-right { text-align: right; flex-shrink: 0; }
.tl-date { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--text3); }
.tl-dday { font-family: 'DM Mono', monospace; font-size: 11px; font-weight: 500; padding: 2px 8px; border-radius: 99px; margin-top: 4px; display: inline-block; }

/* POLICY */
.sub-tabs { display: flex; border-bottom: 1px solid var(--border); }
.sub-tab { padding: 10px 14px; font-size: 12px; font-family: 'Noto Sans KR', sans-serif; cursor: pointer; border: none; background: none; color: var(--text2); border-bottom: 2px solid transparent; margin-bottom: -1px; transition: color 0.1s; }
.sub-tab:hover { color: var(--text); }
.sub-tab.active { color: var(--text); border-bottom-color: var(--text); font-weight: 500; }
.policy-head { display: grid; grid-template-columns: 2fr 1.1fr 1.8fr 60px 56px; gap: 10px; padding: 8px 1.25rem; background: var(--bg2); border-bottom: 1px solid var(--border); font-size: 10px; color: var(--text3); text-transform: uppercase; letter-spacing: 0.05em; }
.policy-row { display: grid; grid-template-columns: 2fr 1.1fr 1.8fr 60px 56px; align-items: center; gap: 10px; padding: 0.9rem 1.25rem; border-bottom: 1px solid var(--border); transition: background 0.1s; }
.policy-row:last-child { border-bottom: none; }
.policy-row:hover { background: var(--bg2); }
.policy-name { font-size: 13px; font-weight: 500; }
.policy-rent { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--green); line-height: 1.4; }
.policy-cond { font-size: 11px; color: var(--text2); line-height: 1.5; }
.policy-link { font-size: 11px; color: var(--blue); text-decoration: none; padding: 4px 8px; border: 1px solid var(--border2); border-radius: var(--radius-sm); background: var(--bg); display: inline-block; text-align: center; transition: background 0.1s; }
.policy-link:hover { background: var(--blue-bg); border-color: var(--blue); }

/* BADGE */
.badge { font-size: 10px; padding: 3px 8px; border-radius: 99px; white-space: nowrap; display: inline-block; }
.b-green { background: var(--green-bg); color: var(--green); }
.b-blue  { background: var(--blue-bg);  color: var(--blue); }
.b-amber { background: var(--amber-bg); color: var(--amber); }
.b-red   { background: var(--red-bg);   color: var(--red); }

/* CHECKLIST */
.ck-item { display: flex; align-items: flex-start; gap: 12px; padding: 0.9rem 1.25rem; border-bottom: 1px solid var(--border); cursor: pointer; transition: background 0.1s; user-select: none; }
.ck-item:last-child { border-bottom: none; }
.ck-item:hover { background: var(--bg2); }
.ck-box { width: 16px; height: 16px; border-radius: 4px; border: 1.5px solid var(--border2); flex-shrink: 0; margin-top: 2px; display: flex; align-items: center; justify-content: center; transition: all 0.15s; }
.ck-box.done { background: var(--text); border-color: var(--text); }
.ck-box.done::after { content: '✓'; color: white; font-size: 10px; font-weight: 700; }
.ck-main { font-size: 13px; }
.ck-main.done { color: var(--text3); text-decoration: line-through; }
.ck-cat { font-size: 11px; color: var(--text3); margin-top: 2px; }

/* LINKS */
.link-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
.link-card { display: flex; flex-direction: column; gap: 4px; padding: 1rem 1.1rem; border: 1px solid var(--border); border-radius: var(--radius); text-decoration: none; color: var(--text); transition: border-color 0.15s, background 0.15s; }
.link-card:hover { border-color: var(--border2); background: var(--bg2); }
.link-card-name { font-size: 13px; font-weight: 500; display: flex; align-items: center; justify-content: space-between; }
.link-card-name::after { content: '↗'; font-size: 11px; color: var(--text3); }
.link-card-desc { font-size: 11px; color: var(--text3); }

/* MEMO */
.memo-box { width: 100%; min-height: 180px; padding: 1rem 1.25rem; border: 1px solid var(--border); border-radius: var(--radius); font-family: 'Noto Sans KR', sans-serif; font-size: 13px; color: var(--text); background: var(--bg); resize: vertical; line-height: 1.8; outline: none; transition: border-color 0.15s; }
.memo-box:focus { border-color: var(--border2); }
.note-card { border: 1px solid var(--border); border-radius: var(--radius); padding: 1rem 1.25rem; margin-bottom: 10px; }
.note-date { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--text3); margin-bottom: 6px; }
.note-text { font-size: 13px; line-height: 1.7; white-space: pre-wrap; }

/* BTN */
.btn { display: inline-flex; align-items: center; gap: 6px; padding: 8px 16px; border-radius: var(--radius-sm); font-size: 12px; font-family: 'Noto Sans KR', sans-serif; cursor: pointer; border: 1px solid var(--border2); background: var(--bg); color: var(--text); transition: all 0.1s; }
.btn:hover { background: var(--bg2); }
.btn-dark { background: var(--text); color: white; border-color: var(--text); }
.btn-dark:hover { background: #333; }
.btn-row { display: flex; gap: 8px; margin-top: 10px; }

/* SIMULATION */
.sim-grid { display: grid; grid-template-columns: repeat(3,1fr); gap: 1px; background: var(--border); border: 1px solid var(--border); border-radius: var(--radius-sm); overflow: hidden; }
.sim-cell { background: var(--bg2); padding: 1rem; text-align: center; }
.sim-label { font-size: 11px; color: var(--text3); margin-bottom: 4px; }
.sim-value { font-family: 'DM Mono', monospace; font-size: 20px; font-weight: 500; }
.sim-result { font-size: 11px; margin-top: 4px; font-weight: 500; }

@media (max-width: 600px) {
  .stats { grid-template-columns: 1fr 1fr; }
  .policy-head, .policy-row { grid-template-columns: 1fr; }
  .policy-head { display: none; }
  .link-grid { grid-template-columns: 1fr 1fr; }
  .nav-tab { padding: 0 0.6rem; font-size: 12px; }
  .nav-logo { padding-right: 0.6rem; margin-right: 0.6rem; }
}
</style>
</head>
<body>

<nav class="nav">
  <div class="nav-inner">
    <span class="nav-logo">🏠 Woong's House</span>
    <div class="nav-tabs">
      <button class="nav-tab active" onclick="goPage('overview',this)">개요</button>
      <button class="nav-tab" onclick="goPage('policy',this)">지원 제도</button>
      <button class="nav-tab" onclick="goPage('checklist',this)">체크리스트</button>
      <button class="nav-tab" onclick="goPage('links',this)">바로가기</button>
      <button class="nav-tab" onclick="goPage('memo',this)">메모</button>
    </div>
    <div class="nav-right" id="nav-date"></div>
  </div>
</nav>

<!-- 개요 -->
<div class="page active" id="page-overview">
  <div class="shell">
    <div class="hero">
      <div class="hero-label">청년 임대주택 탐색 대시보드</div>
      <div class="hero-title">서울 원룸/오피스텔<br>월 30–50만원 목표</div>
      <div class="hero-sub">2026년 8월 이사를 목표로 공공임대와 민간 매물을 함께 탐색합니다</div>
    </div>
    <div class="stats">
      <div class="stat">
        <div class="stat-label">이사까지</div>
        <div class="stat-value" id="days-left">—</div>
        <div class="stat-note">2026년 8월 4일</div>
      </div>
      <div class="stat">
        <div class="stat-label">지원 가능 제도</div>
        <div class="stat-value">6</div>
        <div class="stat-note">공공 4 + 보조금 2</div>
      </div>
      <div class="stat">
        <div class="stat-label">준비 완료도</div>
        <div class="stat-value" id="pct-val">0%</div>
        <div class="progress-track"><div class="progress-fill" id="pct-bar" style="width:0%"></div></div>
      </div>
    </div>
    <div class="section">
      <div class="section-title">다가오는 일정</div>
      <div class="card">
        <div class="tl-item">
          <div class="tl-dot" style="background:#b03030"></div>
          <div class="tl-content">
            <div class="tl-name">서울시 청년월세지원 신청 마감</div>
            <div class="tl-sub">복지로 또는 주민센터 방문 · 월 최대 20만원, 24개월 지원</div>
          </div>
          <div class="tl-right">
            <div class="tl-date">2026.05.19</div>
            <div class="tl-dday" id="dday-monthly" style="background:var(--red-bg);color:var(--red)">D-?</div>
          </div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#9a5f00"></div>
          <div class="tl-content">
            <div class="tl-name">LH 청약플러스 공고 모니터링</div>
            <div class="tl-sub">청년 전세임대 · 행복주택 · 주 1회 확인 권장</div>
          </div>
          <div class="tl-right"><div class="tl-date">수시</div></div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#9a5f00"></div>
          <div class="tl-content">
            <div class="tl-name">서울주거포털 — 희망하우징 잔여세대</div>
            <div class="tl-sub">공공기숙사 형태, 대학생 전용, 수시 공고</div>
          </div>
          <div class="tl-right"><div class="tl-date">수시</div></div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#1a7a3f"></div>
          <div class="tl-content">
            <div class="tl-name">민간 매물 집중 탐색</div>
            <div class="tl-sub">직방 · 다방 · 네이버부동산 · 이사 2개월 전부터 권장</div>
          </div>
          <div class="tl-right"><div class="tl-date">6월~</div></div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#1a4d8f"></div>
          <div class="tl-content">
            <div class="tl-name">이사 목표 시한</div>
            <div class="tl-sub">계약 종료 1개월 전 계약서 검토 완료 권장</div>
          </div>
          <div class="tl-right">
            <div class="tl-date">2026.08.04</div>
            <div class="tl-dday" id="dday-move" style="background:var(--blue-bg);color:var(--blue)">D-?</div>
          </div>
        </div>
      </div>
    </div>
    <div class="section">
      <div class="section-title">전략 요약</div>
      <div class="card">
        <div class="tl-item">
          <div class="tl-content">
            <div class="tl-name">① 지금 당장 — 청년월세지원 신청</div>
            <div class="tl-sub">경쟁 난이도 낮음. 당첨 시 월 최대 20만원 지원 → 민간 월세 50만원도 실질 30만원</div>
          </div>
          <span class="badge b-red">5.19 마감</span>
        </div>
        <div class="tl-item">
          <div class="tl-content">
            <div class="tl-name">② 병행 — LH/SH 공공임대 청약 접수</div>
            <div class="tl-sub">행복주택·청년안심주택 시세 60~90% 수준. 당첨 확률 낮으므로 민간과 반드시 병행</div>
          </div>
          <span class="badge b-blue">수시</span>
        </div>
        <div class="tl-item">
          <div class="tl-content">
            <div class="tl-name">③ 6월부터 — 민간 원룸/오피스텔 탐색 시작</div>
            <div class="tl-sub">보증금 500~1000만원 + 월세 40~55만원대 목표. 계약서 검토 필수</div>
          </div>
          <span class="badge b-green">예정</span>
        </div>
      </div>
    </div>
  </div>
</div>

<!-- 지원 제도 -->
<div class="page" id="page-policy">
  <div class="shell">
    <div class="hero">
      <div class="hero-label">지원 제도</div>
      <div class="hero-title">대학생 신청 가능<br>공공임대 & 보조금</div>
      <div class="hero-sub">소득 없는 대학생 기준 · 서울 원룸/오피스텔 조건으로 정리했어요</div>
    </div>
    <div class="card" style="margin-bottom:2rem">
      <div class="sub-tabs">
        <button class="sub-tab active" onclick="filterPolicy('all',this)">전체</button>
        <button class="sub-tab" onclick="filterPolicy('lh',this)">LH 공사</button>
        <button class="sub-tab" onclick="filterPolicy('sh',this)">서울시 SH</button>
        <button class="sub-tab" onclick="filterPolicy('subsidy',this)">현금 보조</button>
      </div>
      <div class="policy-head">
        <span>제도명</span><span>월 비용</span><span>핵심 조건</span><span>신청</span><span>경쟁도</span>
      </div>
      <div id="policy-list"></div>
    </div>
    <div class="section">
      <div class="section-title">월세 조합 시뮬레이션</div>
      <div class="card" style="padding:1.5rem 1.25rem">
        <div style="font-size:13px;color:var(--text2);margin-bottom:1rem">청년월세지원(월 20만원) 수령 시 민간 월세 실질 부담</div>
        <div class="sim-grid">
          <div class="sim-cell">
            <div class="sim-label">민간 월세</div>
            <div class="sim-value">40만원</div>
            <div class="sim-result" style="color:var(--green)">실질 20만원</div>
          </div>
          <div class="sim-cell">
            <div class="sim-label">민간 월세</div>
            <div class="sim-value">50만원</div>
            <div class="sim-result" style="color:var(--green)">실질 30만원</div>
          </div>
          <div class="sim-cell">
            <div class="sim-label">민간 월세</div>
            <div class="sim-value">60만원</div>
            <div class="sim-result" style="color:var(--amber)">실질 40만원</div>
          </div>
        </div>
        <div style="font-size:11px;color:var(--text3);margin-top:10px">* 소득 중위 60% 이하 조건 충족 시 신청 가능</div>
      </div>
    </div>
  </div>
</div>

<!-- 체크리스트 -->
<div class="page" id="page-checklist">
  <div class="shell">
    <div class="hero">
      <div class="hero-label">체크리스트</div>
      <div class="hero-title">이사 준비<br>단계별 확인</div>
      <div class="hero-sub">완료한 항목을 클릭해서 체크하세요. 자동 저장됩니다.</div>
    </div>
    <div class="stats">
      <div class="stat">
        <div class="stat-label">완료 항목</div>
        <div class="stat-value" id="ck-done">0</div>
        <div class="stat-note" id="ck-total">/ 11 항목</div>
      </div>
      <div class="stat" style="grid-column:span 2">
        <div class="stat-label">진행률</div>
        <div class="stat-value" id="ck-pct">0%</div>
        <div class="progress-track"><div class="progress-fill" id="ck-bar" style="width:0%"></div></div>
      </div>
    </div>
    <div class="card" id="checklist"></div>
    <div class="btn-row">
      <button class="btn" onclick="resetChecks()">초기화</button>
    </div>
  </div>
</div>

<!-- 바로가기 -->
<div class="page" id="page-links">
  <div class="shell">
    <div class="hero">
      <div class="hero-label">바로가기</div>
      <div class="hero-title">자주 쓰는 사이트</div>
      <div class="hero-sub">공공임대 신청, 민간 매물, 정부 보조금 사이트 모음</div>
    </div>
    <div class="section">
      <div class="section-title">공공임대 & 정부</div>
      <div class="link-grid">
        <a class="link-card" href="https://apply.lh.or.kr" target="_blank"><span class="link-card-name">LH 청약플러스</span><span class="link-card-desc">행복주택·전세임대 청약</span></a>
        <a class="link-card" href="https://www.myhome.go.kr" target="_blank"><span class="link-card-name">마이홈포털</span><span class="link-card-desc">공공임대 통합 정보</span></a>
        <a class="link-card" href="https://housing.seoul.go.kr" target="_blank"><span class="link-card-name">서울주거포털</span><span class="link-card-desc">SH 공고, 서울시 지원</span></a>
        <a class="link-card" href="https://soco.seoul.go.kr/youth" target="_blank"><span class="link-card-name">청년안심주택</span><span class="link-card-desc">역세권 저렴 임대</span></a>
        <a class="link-card" href="https://www.bokjiro.go.kr" target="_blank"><span class="link-card-name">복지로</span><span class="link-card-desc">청년월세지원 신청</span></a>
        <a class="link-card" href="https://www.i-sh.co.kr" target="_blank"><span class="link-card-name">SH 서울주택</span><span class="link-card-desc">서울시 임대 공사</span></a>
      </div>
    </div>
    <div class="section">
      <div class="section-title">민간 매물 탐색</div>
      <div class="link-grid">
        <a class="link-card" href="https://www.zigbang.com" target="_blank"><span class="link-card-name">직방</span><span class="link-card-desc">원룸·오피스텔 매물</span></a>
        <a class="link-card" href="https://www.dabang.com" target="_blank"><span class="link-card-name">다방</span><span class="link-card-desc">원룸·고시원 매물</span></a>
        <a class="link-card" href="https://land.naver.com" target="_blank"><span class="link-card-name">네이버 부동산</span><span class="link-card-desc">실거래가 확인</span></a>
      </div>
    </div>
    <div class="section">
      <div class="section-title">계약 & 법률</div>
      <div class="link-grid">
        <a class="link-card" href="https://www.iros.go.kr" target="_blank"><span class="link-card-name">인터넷 등기소</span><span class="link-card-desc">등기부등본 열람</span></a>
        <a class="link-card" href="https://easylaw.go.kr" target="_blank"><span class="link-card-name">찾기쉬운 생활법령</span><span class="link-card-desc">임차인 권리 확인</span></a>
        <a class="link-card" href="https://claude.ai" target="_blank"><span class="link-card-name">Claude AI</span><span class="link-card-desc">최신 공고 검색 요청</span></a>
      </div>
    </div>
  </div>
</div>

<!-- 메모 -->
<div class="page" id="page-memo">
  <div class="shell">
    <div class="hero">
      <div class="hero-label">메모</div>
      <div class="hero-title">집 탐색 기록</div>
      <div class="hero-sub">본 매물, 문의 결과, 비교 메모를 자유롭게 남기세요</div>
    </div>
    <div class="section">
      <div class="section-title">새 메모</div>
      <textarea class="memo-box" id="memo-input" placeholder="오늘 본 매물, 문의 결과, 느낀 점 등을 자유롭게 기록하세요..."></textarea>
      <div class="btn-row">
        <button class="btn btn-dark" onclick="saveMemo()">저장</button>
        <button class="btn" onclick="document.getElementById('memo-input').value=''">지우기</button>
      </div>
    </div>
    <div class="section">
      <div class="section-title">저장된 메모</div>
      <div id="memo-list"><div style="font-size:13px;color:var(--text3);padding:1rem 0">아직 저장된 메모가 없어요</div></div>
    </div>
  </div>
</div>

<script>
const POLICIES = [
  { type:'lh', name:'LH 청년 전세임대', rent:'월 1~15만원 수준', cond:'대학생·취업준비생, 무주택, 본인+부모 소득 100%↓', url:'https://apply.lh.or.kr', diff:'중', dc:'b-blue' },
  { type:'lh', name:'LH 행복주택', rent:'시세 60~80%', cond:'무주택 대학생, 소득 100%↓, 자산 2.54억↓', url:'https://apply.lh.or.kr', diff:'중', dc:'b-blue' },
  { type:'sh', name:'서울 청년안심주택', rent:'시세 35~90%', cond:'19~39세 미혼 무주택, 소득 중위 150%↓', url:'https://soco.seoul.go.kr/youth', diff:'중상', dc:'b-amber' },
  { type:'sh', name:'희망하우징 (공공기숙사)', rent:'시세보다 매우 저렴', cond:'서울 소재 대학 재학생, 무주택', url:'https://housing.seoul.go.kr', diff:'상', dc:'b-red' },
  { type:'subsidy', name:'청년월세지원 (국토부)', rent:'월 최대 20만원 지원', cond:'19~34세, 독립거주 무주택, 소득 중위 60%↓, 상시신청', url:'https://www.bokjiro.go.kr', diff:'하', dc:'b-green' },
  { type:'subsidy', name:'서울시 청년월세지원', rent:'월 최대 20만원 지원', cond:'19~39세, 서울 거주 무주택, 추첨제', url:'https://housing.seoul.go.kr', diff:'중', dc:'b-blue' },
];

const CHECKS = [
  { text:'복지로에서 청년월세지원 신청 완료', cat:'⚠ 5월 19일 마감 — 최우선' },
  { text:'주민등록등본 발급 (무주택 확인용)', cat:'서류 준비' },
  { text:'가족관계증명서 발급 (부모 소득 증빙)', cat:'서류 준비' },
  { text:'건강보험료 납부확인서 발급', cat:'서류 준비' },
  { text:'LH 청약플러스 회원가입', cat:'LH 준비' },
  { text:'마이홈포털 공고 알림 설정', cat:'LH 준비' },
  { text:'서울주거포털 공고 알림 신청', cat:'SH 준비' },
  { text:'청년안심주택 입주자격 테스트 확인', cat:'SH 준비' },
  { text:'행복주택 또는 청년안심주택 1건 이상 청약 접수', cat:'청약' },
  { text:'직방/다방/네이버부동산 매물 탐색 시작', cat:'민간 병행' },
  { text:'계약 전 등기부등본 열람 및 법률상담', cat:'계약 전' },
];

let checks = Array(CHECKS.length).fill(false);
let memos = [];

function load() {
  try {
    const c = localStorage.getItem('wh_checks'); if (c) checks = JSON.parse(c);
    const m = localStorage.getItem('wh_memos');  if (m) memos  = JSON.parse(m);
  } catch(e) {}
}
function save() {
  try {
    localStorage.setItem('wh_checks', JSON.stringify(checks));
    localStorage.setItem('wh_memos',  JSON.stringify(memos));
  } catch(e) {}
}

function goPage(id, btn) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.nav-tab').forEach(t => t.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  btn.classList.add('active');
}

function fmt(d) { return d.getFullYear() + '.' + String(d.getMonth()+1).padStart(2,'0') + '.' + String(d.getDate()).padStart(2,'0'); }

function initDates() {
  const today = new Date(); today.setHours(0,0,0,0);
  document.getElementById('nav-date').textContent = fmt(today);
  const move = new Date('2026-08-04');
  const moveDiff = Math.ceil((move - today) / 86400000);
  document.getElementById('days-left').textContent = moveDiff > 0 ? moveDiff + '일' : '마감!';
  const monthly = new Date('2026-05-19');
  const md = Math.ceil((monthly - today) / 86400000);
  document.getElementById('dday-monthly').textContent = md > 0 ? 'D-' + md : '마감';
  document.getElementById('dday-move').textContent = moveDiff > 0 ? 'D-' + moveDiff : '마감';
}

function renderPolicy(filter) {
  const list = filter === 'all' ? POLICIES : POLICIES.filter(p => p.type === filter);
  document.getElementById('policy-list').innerHTML = list.map(p => `
    <div class="policy-row">
      <span class="policy-name">${p.name}</span>
      <span class="policy-rent">${p.rent}</span>
      <span class="policy-cond">${p.cond}</span>
      <a class="policy-link" href="${p.url}" target="_blank">신청 →</a>
      <span class="badge ${p.dc}">경쟁 ${p.diff}</span>
    </div>`).join('');
}
function filterPolicy(type, btn) {
  document.querySelectorAll('.sub-tab').forEach(t => t.classList.remove('active'));
  btn.classList.add('active');
  renderPolicy(type);
}

function updateProgress() {
  const done = checks.filter(Boolean).length;
  const pct = Math.round(done / checks.length * 100);
  ['pct-val','ck-pct'].forEach(id => { const el = document.getElementById(id); if(el) el.textContent = pct + '%'; });
  ['pct-bar','ck-bar'].forEach(id => { const el = document.getElementById(id); if(el) el.style.width = pct + '%'; });
  const dEl = document.getElementById('ck-done'); if(dEl) dEl.textContent = done;
}

function renderChecks() {
  updateProgress();
  document.getElementById('checklist').innerHTML = CHECKS.map((c, i) => `
    <div class="ck-item" onclick="toggleCheck(${i})">
      <div class="ck-box ${checks[i] ? 'done' : ''}"></div>
      <div>
        <div class="ck-main ${checks[i] ? 'done' : ''}">${c.text}</div>
        <div class="ck-cat">${c.cat}</div>
      </div>
    </div>`).join('');
}
function toggleCheck(i) { checks[i] = !checks[i]; save(); renderChecks(); }
function resetChecks() { if (confirm('체크리스트를 초기화할까요?')) { checks = Array(CHECKS.length).fill(false); save(); renderChecks(); } }

function renderMemos() {
  const el = document.getElementById('memo-list'); if (!el) return;
  if (!memos.length) { el.innerHTML = '<div style="font-size:13px;color:var(--text3);padding:1rem 0">아직 저장된 메모가 없어요</div>'; return; }
  el.innerHTML = [...memos].reverse().map((m, ri) => {
    const i = memos.length - 1 - ri;
    return `<div class="note-card">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:6px">
        <div class="note-date">${m.date}</div>
        <button class="btn" style="font-size:11px;padding:3px 8px" onclick="deleteMemo(${i})">삭제</button>
      </div>
      <div class="note-text">${m.text.replace(/</g,'&lt;')}</div>
    </div>`;
  }).join('');
}
function saveMemo() {
  const input = document.getElementById('memo-input');
  const text = input.value.trim(); if (!text) return;
  memos.push({ date: fmt(new Date()), text }); save(); input.value = ''; renderMemos();
}
function deleteMemo(i) { if (confirm('메모를 삭제할까요?')) { memos.splice(i, 1); save(); renderMemos(); } }

load(); initDates(); renderPolicy('all'); renderChecks(); renderMemos();
</script>
</body>
</html>
