<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>청년 집 탐색 대시보드</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Noto+Sans+KR:wght@300;400;500;700&family=DM+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #F7F5F0;
  --surface: #FFFFFF;
  --surface2: #F0EDE6;
  --border: #E2DDD5;
  --text: #1A1814;
  --muted: #7A7568;
  --hint: #B0AA9E;
  --accent: #2D5A3D;
  --accent-light: #E8F0EA;
  --accent2: #8B4513;
  --amber: #C17B2A;
  --amber-light: #FBF0DC;
  --red: #B03030;
  --red-light: #FAEAEA;
  --blue: #1E4D7B;
  --blue-light: #E6EEF7;
  --radius: 12px;
  --radius-sm: 8px;
}

* { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: 'Noto Sans KR', sans-serif;
  background: var(--bg);
  color: var(--text);
  min-height: 100vh;
  line-height: 1.6;
}

/* layout */
.shell {
  max-width: 860px;
  margin: 0 auto;
  padding: 2rem 1.5rem 4rem;
}

/* header */
.header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  margin-bottom: 2.5rem;
  padding-bottom: 1.5rem;
  border-bottom: 1px solid var(--border);
}
.header-title { font-size: 22px; font-weight: 700; letter-spacing: -0.5px; }
.header-sub { font-size: 13px; color: var(--muted); margin-top: 3px; }
.header-date { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--muted); text-align: right; line-height: 1.8; }
.header-date strong { color: var(--text); font-weight: 500; }

/* stat strip */
.stats { display: grid; grid-template-columns: repeat(3, 1fr); gap: 12px; margin-bottom: 2rem; }
.stat { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 1rem 1.25rem; }
.stat-label { font-size: 11px; color: var(--muted); text-transform: uppercase; letter-spacing: 0.06em; margin-bottom: 6px; }
.stat-value { font-family: 'DM Mono', monospace; font-size: 26px; font-weight: 500; color: var(--text); }
.stat-note { font-size: 11px; color: var(--hint); margin-top: 4px; }
.progress-track { height: 3px; background: var(--border); border-radius: 2px; margin-top: 8px; overflow: hidden; }
.progress-fill { height: 100%; background: var(--accent); border-radius: 2px; transition: width 0.4s ease; }

/* section */
.section { margin-bottom: 2rem; }
.section-head {
  display: flex; align-items: center; gap: 8px;
  font-size: 11px; font-weight: 500; color: var(--muted);
  text-transform: uppercase; letter-spacing: 0.08em;
  margin-bottom: 10px;
}
.section-head::after { content: ''; flex: 1; height: 1px; background: var(--border); }

/* card */
.card { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); }

/* timeline */
.timeline { padding: 0.25rem 0; }
.tl-item {
  display: flex; align-items: flex-start; gap: 14px;
  padding: 0.85rem 1.25rem;
  border-bottom: 1px solid var(--border);
  transition: background 0.15s;
}
.tl-item:last-child { border-bottom: none; }
.tl-item:hover { background: var(--surface2); }
.tl-dot { width: 10px; height: 10px; border-radius: 50%; flex-shrink: 0; margin-top: 5px; }
.tl-content { flex: 1; }
.tl-name { font-size: 14px; font-weight: 500; }
.tl-sub { font-size: 12px; color: var(--muted); margin-top: 2px; }
.tl-date { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--muted); white-space: nowrap; padding-top: 3px; }

/* policy tabs */
.tabs { display: flex; gap: 0; border-bottom: 1px solid var(--border); margin-bottom: 0; }
.tab {
  padding: 10px 16px; font-size: 13px; font-family: 'Noto Sans KR', sans-serif;
  cursor: pointer; border: none; background: none; color: var(--muted);
  border-bottom: 2px solid transparent; margin-bottom: -1px;
  transition: color 0.15s;
}
.tab:hover { color: var(--text); }
.tab.active { color: var(--accent); border-bottom-color: var(--accent); font-weight: 500; }

.policy-list { padding: 0; }
.policy-row {
  display: grid; grid-template-columns: 2fr 1.2fr 1.6fr auto auto;
  align-items: center; gap: 12px;
  padding: 0.9rem 1.25rem;
  border-bottom: 1px solid var(--border);
  font-size: 13px;
}
.policy-row:last-child { border-bottom: none; }
.policy-row:hover { background: var(--surface2); }
.policy-row-head {
  display: grid; grid-template-columns: 2fr 1.2fr 1.6fr auto auto;
  gap: 12px; padding: 8px 1.25rem;
  background: var(--surface2);
  font-size: 11px; color: var(--muted);
  border-bottom: 1px solid var(--border);
  text-transform: uppercase; letter-spacing: 0.04em;
}
.policy-name { font-weight: 500; color: var(--text); }
.policy-rent { font-family: 'DM Mono', monospace; font-size: 12px; color: var(--accent2); }
.policy-cond { color: var(--muted); font-size: 12px; line-height: 1.5; }
.policy-link {
  display: inline-flex; align-items: center; gap: 4px;
  font-size: 12px; color: var(--blue); text-decoration: none;
  padding: 4px 8px; border: 1px solid var(--blue-light);
  border-radius: var(--radius-sm); background: var(--blue-light);
  white-space: nowrap;
}
.policy-link:hover { background: #d0dff0; }

/* badge */
.badge {
  font-size: 11px; padding: 3px 9px; border-radius: 99px;
  white-space: nowrap; font-weight: 400;
}
.b-green { background: var(--accent-light); color: var(--accent); }
.b-blue  { background: var(--blue-light);   color: var(--blue); }
.b-amber { background: var(--amber-light);  color: var(--amber); }
.b-red   { background: var(--red-light);    color: var(--red); }

/* checklist */
.checklist { padding: 0.5rem 0; }
.ck-item {
  display: flex; align-items: flex-start; gap: 12px;
  padding: 0.8rem 1.25rem;
  border-bottom: 1px solid var(--border);
  cursor: pointer;
  transition: background 0.15s;
}
.ck-item:last-child { border-bottom: none; }
.ck-item:hover { background: var(--surface2); }
.ck-box {
  width: 18px; height: 18px; border-radius: 5px;
  border: 1.5px solid var(--border);
  flex-shrink: 0; margin-top: 1px;
  display: flex; align-items: center; justify-content: center;
  transition: all 0.15s;
}
.ck-box.done { background: var(--accent); border-color: var(--accent); }
.ck-box.done::after { content: '✓'; color: white; font-size: 11px; font-weight: 700; }
.ck-text { font-size: 14px; }
.ck-text.done { color: var(--hint); text-decoration: line-through; }
.ck-cat { font-size: 11px; color: var(--muted); margin-top: 2px; }

/* links */
.link-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px; }
.link-card {
  display: flex; flex-direction: column; gap: 6px;
  padding: 1rem; background: var(--surface);
  border: 1px solid var(--border); border-radius: var(--radius);
  text-decoration: none; color: var(--text);
  transition: all 0.15s;
}
.link-card:hover { border-color: var(--accent); background: var(--accent-light); }
.link-icon { font-size: 20px; }
.link-name { font-size: 13px; font-weight: 500; }
.link-desc { font-size: 11px; color: var(--muted); }

/* update btn */
.update-row { margin-top: 1.5rem; display: flex; gap: 10px; }
.btn {
  display: inline-flex; align-items: center; gap: 6px;
  padding: 10px 18px; border-radius: var(--radius-sm);
  font-size: 13px; font-family: 'Noto Sans KR', sans-serif;
  cursor: pointer; border: 1px solid var(--border);
  background: var(--surface); color: var(--text);
  transition: all 0.15s; text-decoration: none;
}
.btn:hover { border-color: var(--accent); color: var(--accent); }
.btn-primary { background: var(--accent); color: white; border-color: var(--accent); }
.btn-primary:hover { background: #234a31; color: white; }

/* footer */
.footer { margin-top: 3rem; padding-top: 1.5rem; border-top: 1px solid var(--border); font-size: 12px; color: var(--hint); text-align: center; }

/* responsive */
@media (max-width: 640px) {
  .stats { grid-template-columns: 1fr 1fr; }
  .policy-row, .policy-row-head { grid-template-columns: 1fr; }
  .policy-row-head { display: none; }
  .header { flex-direction: column; gap: 8px; }
  .header-date { text-align: left; }
}
</style>
</head>
<body>
<div class="shell">

  <!-- header -->
  <div class="header">
    <div>
      <div class="header-title">🏠 청년 집 탐색 대시보드</div>
      <div class="header-sub">서울 원룸/오피스텔 · 월 30~50만원 · 2026년 8월 이사 목표</div>
    </div>
    <div class="header-date">
      오늘 <strong id="today-date">—</strong><br>
      마지막 확인 <strong id="last-checked">—</strong>
    </div>
  </div>

  <!-- stats -->
  <div class="stats">
    <div class="stat">
      <div class="stat-label">이사까지</div>
      <div class="stat-value" id="days-left">—</div>
      <div class="stat-note">2026년 8월 4일 기준</div>
    </div>
    <div class="stat">
      <div class="stat-label">지원 가능 제도</div>
      <div class="stat-value">6개</div>
      <div class="stat-note">공공 4 + 현금보조 2</div>
    </div>
    <div class="stat">
      <div class="stat-label">준비 완료도</div>
      <div class="stat-value" id="pct-text">0%</div>
      <div class="progress-track"><div class="progress-fill" id="pct-bar" style="width:0%"></div></div>
    </div>
  </div>

  <!-- 일정 -->
  <div class="section">
    <div class="section-head">📅 다가오는 일정</div>
    <div class="card">
      <div class="timeline">
        <div class="tl-item">
          <div class="tl-dot" style="background:#B03030"></div>
          <div class="tl-content">
            <div class="tl-name">서울시 청년월세지원 신청 마감</div>
            <div class="tl-sub">복지로 또는 주민센터 방문 신청 — 월 최대 20만원, 24개월 지원</div>
          </div>
          <div class="tl-date" id="deadline-monthly">D-?</div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#C17B2A"></div>
          <div class="tl-content">
            <div class="tl-name">LH 청약플러스 공고 모니터링</div>
            <div class="tl-sub">청년 전세임대 · 행복주택 — 수시 공고, 주 1회 확인 권장</div>
          </div>
          <div class="tl-date">수시</div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#C17B2A"></div>
          <div class="tl-content">
            <div class="tl-name">서울주거포털 — 희망하우징 잔여세대 모집</div>
            <div class="tl-sub">공공기숙사 형태, 대학생 전용, 수시 공고</div>
          </div>
          <div class="tl-date">수시</div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#2D5A3D"></div>
          <div class="tl-content">
            <div class="tl-name">민간 매물 탐색 시작</div>
            <div class="tl-sub">직방 · 다방 · 네이버부동산 — 이사 2개월 전부터 집중 탐색 권장</div>
          </div>
          <div class="tl-date" id="deadline-private">6월~</div>
        </div>
        <div class="tl-item">
          <div class="tl-dot" style="background:#1E4D7B"></div>
          <div class="tl-content">
            <div class="tl-name">이사 목표 시한</div>
            <div class="tl-sub">현재 임대차 계약 만료 — 계약 종료 1개월 전 계약서 검토 완료 권장</div>
          </div>
          <div class="tl-date">2026.08.04</div>
        </div>
      </div>
    </div>
  </div>

  <!-- 제도 안내 -->
  <div class="section">
    <div class="section-head">🏛 대학생 지원 가능 공공임대 제도</div>
    <div class="card">
      <div class="tabs">
        <button class="tab active" onclick="filterPolicy('all', this)">전체</button>
        <button class="tab" onclick="filterPolicy('lh', this)">LH 공사</button>
        <button class="tab" onclick="filterPolicy('sh', this)">서울시 SH</button>
        <button class="tab" onclick="filterPolicy('subsidy', this)">현금 보조</button>
      </div>
      <div class="policy-row-head">
        <span>제도명</span>
        <span>월 임대료</span>
        <span>핵심 조건</span>
        <span>신청</span>
        <span>경쟁</span>
      </div>
      <div class="policy-list" id="policy-list"></div>
    </div>
  </div>

  <!-- 체크리스트 -->
  <div class="section">
    <div class="section-head">✅ 준비 체크리스트</div>
    <div class="card">
      <div class="checklist" id="checklist"></div>
    </div>
  </div>

  <!-- 바로가기 -->
  <div class="section">
    <div class="section-head">🔗 바로가기</div>
    <div class="link-grid">
      <a class="link-card" href="https://apply.lh.or.kr" target="_blank">
        <span class="link-icon">🏢</span>
        <span class="link-name">LH 청약플러스</span>
        <span class="link-desc">행복주택·전세임대 청약</span>
      </a>
      <a class="link-card" href="https://www.myhome.go.kr" target="_blank">
        <span class="link-icon">🏠</span>
        <span class="link-name">마이홈포털</span>
        <span class="link-desc">공공임대 통합 정보</span>
      </a>
      <a class="link-card" href="https://housing.seoul.go.kr" target="_blank">
        <span class="link-icon">🗺</span>
        <span class="link-name">서울주거포털</span>
        <span class="link-desc">서울시 SH 공고</span>
      </a>
      <a class="link-card" href="https://soco.seoul.go.kr/youth" target="_blank">
        <span class="link-icon">🛡</span>
        <span class="link-name">청년안심주택</span>
        <span class="link-desc">역세권 저렴 임대</span>
      </a>
      <a class="link-card" href="https://www.bokjiro.go.kr" target="_blank">
        <span class="link-icon">💰</span>
        <span class="link-name">복지로</span>
        <span class="link-desc">청년월세지원 신청</span>
      </a>
      <a class="link-card" href="https://www.zigbang.com" target="_blank">
        <span class="link-icon">📍</span>
        <span class="link-name">직방</span>
        <span class="link-desc">민간 매물 탐색</span>
      </a>
    </div>
  </div>

  <div class="update-row">
    <a class="btn btn-primary" href="https://claude.ai" target="_blank">🤖 Claude에서 최신 공고 확인하기</a>
    <button class="btn" onclick="resetChecklist()">체크리스트 초기화</button>
  </div>

  <div class="footer">
    정웅씨 전용 집 탐색 대시보드 · 공공임대 정보는 변경될 수 있으니 각 사이트에서 확인하세요
  </div>
</div>

<script>
const POLICIES = [
  {
    type: 'lh', name: 'LH 청년 전세임대',
    rent: '월 1~15만원 수준',
    cond: '대학생·취업준비생, 무주택, 본인+부모 소득 100%↓',
    url: 'https://apply.lh.or.kr', diff: '중', diffClass: 'b-blue'
  },
  {
    type: 'lh', name: 'LH 행복주택',
    rent: '시세 60~80%',
    cond: '무주택 대학생, 소득 100%↓, 자산 2.54억↓',
    url: 'https://apply.lh.or.kr', diff: '중', diffClass: 'b-blue'
  },
  {
    type: 'sh', name: '서울 청년안심주택 (공공)',
    rent: '시세 35~90%',
    cond: '19~39세 미혼 무주택, 소득 중위 150%↓',
    url: 'https://soco.seoul.go.kr/youth', diff: '중상', diffClass: 'b-amber'
  },
  {
    type: 'sh', name: '희망하우징 (공공기숙사)',
    rent: '시세보다 매우 저렴',
    cond: '서울 소재 대학 재학생, 무주택 (기숙사 형태)',
    url: 'https://housing.seoul.go.kr', diff: '상', diffClass: 'b-red'
  },
  {
    type: 'subsidy', name: '청년월세지원 (국토부)',
    rent: '월 최대 20만원 지원',
    cond: '19~34세, 독립거주 무주택, 소득 중위 60%↓, 상시신청',
    url: 'https://www.bokjiro.go.kr', diff: '하', diffClass: 'b-green'
  },
  {
    type: 'subsidy', name: '서울시 청년월세지원',
    rent: '월 최대 20만원 지원',
    cond: '19~39세, 서울 거주, 무주택, 추첨제',
    url: 'https://housing.seoul.go.kr', diff: '중', diffClass: 'b-blue'
  },
];

const CHECKS = [
  { text: '주민등록등본 발급 (무주택 확인용)', cat: '서류 준비' },
  { text: '가족관계증명서 발급 (부모 소득 증빙용)', cat: '서류 준비' },
  { text: '건강보험료 납부확인서 발급', cat: '서류 준비' },
  { text: '복지로에서 청년월세지원 신청 완료', cat: '5월 마감 — 필수' },
  { text: 'LH 청약플러스 회원가입', cat: 'LH 준비' },
  { text: '마이홈포털 공고 알림 설정', cat: 'LH 준비' },
  { text: '서울주거포털 공고 알림 신청', cat: 'SH 준비' },
  { text: '청년안심주택 입주자격 테스트 확인', cat: 'SH 준비' },
  { text: '행복주택 또는 청년안심주택 1건 이상 청약 접수', cat: '청약' },
  { text: '직방/다방/네이버부동산 민간 매물 탐색 시작', cat: '민간 병행' },
  { text: '이사 전 계약서 서울시 무료 법률상담 예약', cat: '계약 전' },
];

let checks = Array(CHECKS.length).fill(false);

function loadChecks() {
  try {
    const s = localStorage.getItem('youth_housing_checks');
    if (s) checks = JSON.parse(s);
  } catch(e) {}
}

function saveChecks() {
  try { localStorage.setItem('youth_housing_checks', JSON.stringify(checks)); } catch(e) {}
}

function renderChecks() {
  const done = checks.filter(Boolean).length;
  const pct = Math.round(done / checks.length * 100);
  document.getElementById('pct-text').textContent = pct + '%';
  document.getElementById('pct-bar').style.width = pct + '%';

  const el = document.getElementById('checklist');
  el.innerHTML = CHECKS.map((c, i) => `
    <div class="ck-item" onclick="toggleCheck(${i})">
      <div class="ck-box ${checks[i] ? 'done' : ''}"></div>
      <div>
        <div class="ck-text ${checks[i] ? 'done' : ''}">${c.text}</div>
        <div class="ck-cat">${c.cat}</div>
      </div>
    </div>
  `).join('');
}

function toggleCheck(i) {
  checks[i] = !checks[i];
  saveChecks();
  renderChecks();
}

function resetChecklist() {
  if (confirm('체크리스트를 초기화할까요?')) {
    checks = Array(CHECKS.length).fill(false);
    saveChecks();
    renderChecks();
  }
}

function renderPolicies(filter) {
  const filtered = filter === 'all' ? POLICIES : POLICIES.filter(p => p.type === filter);
  document.getElementById('policy-list').innerHTML = filtered.map(p => `
    <div class="policy-row">
      <span class="policy-name">${p.name}</span>
      <span class="policy-rent">${p.rent}</span>
      <span class="policy-cond">${p.cond}</span>
      <a class="policy-link" href="${p.url}" target="_blank">신청 →</a>
      <span class="badge ${p.diffClass}">경쟁 ${p.diff}</span>
    </div>
  `).join('');
}

function filterPolicy(type, btn) {
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  btn.classList.add('active');
  renderPolicies(type);
}

function calcDays() {
  const target = new Date('2026-08-04');
  const today = new Date();
  today.setHours(0,0,0,0);
  const diff = Math.ceil((target - today) / 86400000);
  document.getElementById('days-left').textContent = diff > 0 ? diff + '일' : '마감!';

  const fmt = d => `${d.getFullYear()}.${String(d.getMonth()+1).padStart(2,'0')}.${String(d.getDate()).padStart(2,'0')}`;
  document.getElementById('today-date').textContent = fmt(today);
  document.getElementById('last-checked').textContent = fmt(today);

  // 청년월세 마감 D-day
  const monthly = new Date('2026-05-19');
  const md = Math.ceil((monthly - today) / 86400000);
  document.getElementById('deadline-monthly').textContent = md > 0 ? 'D-' + md : '마감';
}

loadChecks();
renderChecks();
renderPolicies('all');
calcDays();
</script>
</body>
</html>
