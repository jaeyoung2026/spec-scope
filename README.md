# spec-scope

프로젝트의 스펙 문서를 읽어서 **인터랙티브 플로우 시각화**를 생성하고, 실행 가능한 계약(SpecDown)과 대조하여 **커버리지 갭 리포트**를 자동으로 만드는 CLI 도구.

---

## 이 도구가 해결하는 문제

소프트웨어 프로젝트에는 유저스토리, 인수조건(AC), GWT 시나리오, 정책 등의 스펙 문서가 있고, 이를 검증하는 SpecDown(실행 가능한 마크다운 계약)이나 테스트가 있다. 하지만:

1. **전체 흐름이 한눈에 안 보인다** — 마크다운 문서는 선형이라 분기, 에러 경로, 레인 간 연결을 파악하기 어렵다.
2. **검증 상태를 추적하기 어렵다** — "이 AC를 검증하는 spec이 실제로 그 행동을 테스트하는가?"를 수동으로 확인해야 한다.
3. **구조적 갭이 숨어있다** — 그래프로 그려야만 보이는 것들: 고립 노드, 미검증 엣지, 시나리오가 지나지 않는 칩 분기.

spec-scope는 이 세 문제를 한 번에 해결한다.

---

## 작동 방식

```
프로젝트 폴더 (또는 Git URL)
    │
    ▼
[1] 문서 자동 탐색 (discover)
    docs/contracts/, docs/policy/, specs/ 등에서
    user-stories.md, feature-specs.md, *.spec.md 자동 감지
    │
    ▼
[2] 플로우 그래프 추출 (LLM)
    마크다운 → Gemini API →
    { lanes, nodes, edges, scenarios } JSON
    │
    ▼
[3] 갭 분석 (코드 + LLM, 3단계)
    │
    ├─ Phase 1: 구조적 분석 (코드, LLM 불필요)
    │   그래프 위에서 결정론적으로 탐지:
    │   - 시나리오가 지나지 않는 고립 노드
    │   - 시나리오가 지나지 않는 엣지
    │   - 에러 시나리오에 포함 안 된 에러 노드
    │   - 칩 트리의 미검증 분기
    │   - 단일 시나리오에만 의존하는 노드
    │
    ├─ Phase 2: 의미 분석 (LLM)
    │   그래프 + specs 원문 → Gemini API →
    │   "이 spec의 run:shell이 이 시나리오를 진짜 검증하나?"
    │   구조적 finding을 confirm/dismiss/downgrade
    │
    └─ Phase 3: 병합
        구조적 + 의미적 finding 통합, 중복 제거
    │
    ▼
[4] 출력
    ├─ flow-{name}.html    인터랙티브 D3 시각화
    ├─ gaps-{name}.md      마크다운 갭 리포트
    ├─ gaps-{name}.json    프로그래밍용 구조화 데이터
    └─ index.html          메인 페이지
```

---

## 설치

```bash
cd spec-scope
npm install
```

### 필수 환경변수

`.env.local` 파일을 프로젝트 루트에 생성:

```
GEMINI_API_KEY=your-gemini-api-key
```

Google AI Studio(https://aistudio.google.com)에서 API 키를 발급받을 수 있다.

---

## 사용법

### 기본: 로컬 프로젝트 분석

```bash
node bin/cli.mjs /path/to/project
```

프로젝트 폴더를 주면:
1. 스펙 문서를 자동 탐색
2. 플로우 시각화 생성
3. 갭 리포트 생성
4. `./spec-scope-out/` 에 결과물 저장

### 출력 디렉토리 지정

```bash
node bin/cli.mjs /path/to/project --out ./my-reports
```

### Git URL로 분석

```bash
node bin/cli.mjs https://github.com/org/repo.git
```

`--depth 1`으로 clone한 후 분석. 완료 후 임시 디렉토리는 `/tmp/`에 남는다.

### 특정 테마만 분석

멀티테마 프로젝트(moonlight 스타일)에서 특정 테마만:

```bash
node bin/cli.mjs /path/to/project --theme TH-PDF
```

### 플로우만 / 갭만

```bash
# 갭 리포트 건너뛰고 시각화만
node bin/cli.mjs /path/to/project --skip-gaps

# 시각화 건너뛰고 갭 리포트만
node bin/cli.mjs /path/to/project --skip-flow
```

### LLM 모델 변경

```bash
node bin/cli.mjs /path/to/project --model gemini-2.5-flash
```

---

## 프로젝트가 갖춰야 할 구조

spec-scope는 프로젝트에서 스펙 문서를 자동으로 찾는다. 다음 위치를 순서대로 탐색한다:

### 계약 문서 (contracts)

다음 디렉토리 중 첫 번째로 발견된 곳을 사용:

```
docs/contracts/    ← lighthouse 스타일
docs/policy/       ← moonlight 스타일 (테마별 하위 디렉토리)
docs/specs/
docs/requirements/
contracts/
requirements/
```

다음 패턴의 파일을 계약 문서로 인식:

```
*user-stories*     유저스토리 + 인수조건
*feature-specs*    GWT 시나리오 + AC 원장
*scenarios*        AI 반응 시나리오 등
*policies*         정책 문서
*acceptance*       인수 기준
*requirements*     요구사항
```

### 실행 가능한 계약 (SpecDown)

```
specs/             ← 이 디렉토리의 *.spec.md
spec/
specdown/
```

또는 프로젝트 어디든 `*.spec.md` 패턴의 파일.

### 컨텍스트 파일

프로젝트 루트의 다음 파일은 LLM에 추가 컨텍스트로 전달:

```
AGENTS.md          에이전트 가이드
CLAUDE.md          프로젝트 지침
README.md          프로젝트 설명
```

### 멀티테마 구조

`docs/policy/` 아래에 `TH-XXX/` 패턴의 디렉토리가 있으면 자동 감지:

```
docs/policy/
├── TH-AUTH/
│   ├── EP-AUTH-01/
│   │   ├── user-stories.md
│   │   └── feature-specs.md
│   └── policies.md
├── TH-PDF/
│   └── ...
└── SCENARIO-GUIDE.md
```

이 경우 각 테마를 개별 플로우로 생성하거나, `--theme TH-PDF`로 특정 테마만 분석할 수 있다.

---

## 출력물 설명

### flow-{name}.html — 인터랙티브 플로우 시각화

D3.js 기반 단일 HTML 파일. 브라우저에서 열면:

- **스윔레인**: 기능 영역별 수평 레인. 노드가 좌→우로 흐른다.
- **노드 타입**:
  - ● 원(circle) = 사용자 트리거 (검색 실행, PDF 열기 등)
  - □ 사각형(rect) = 처리 단계 (API 호출, 섹션 추출 등)
  - 카드(card) = AI 반응/출력 (title + body + chips 미리보기)
  - 💊 알약(pill) = 칩/버튼 (사용자 인터랙션 분기)
  - ⬡ 팔각형(octagon) = 복구 불가 에러
  - ◇ 다이아몬드(diamond-sm) = 복구 가능 에러
- **엣지 타입**: flow(정상), tree(칩 분기), error(에러 경로, 점선), cross(레인 간 연결, 점선)
- **시나리오 재생**: 좌측 사이드바에서 시나리오 클릭 → 해당 경로의 노드가 순차 하이라이트, 파티클이 엣지를 따라 이동
- **레인 필터**: 상단 버튼으로 특정 레인만 포커스
- **줌/팬**: 마우스 휠 + 드래그

### gaps-{name}.md — 갭 리포트

마크다운 형식. 섹션:

1. **Graph Coverage** — 노드/엣지 중 시나리오가 지나는 비율
2. **Summary** — LLM의 전체 평가
3. **Findings** — severity별 정렬된 갭 목록
   - Source: `Graph` (구조적 분석) 또는 `LLM` (의미 분석)
   - Severity: `critical` (검증 없음), `warning` (약한 검증), `info` (개선 가능)
   - Category: `orphan_node`, `dead_edge`, `untested_error_node`, `uncovered_chip_branch`, `single_path`, `missing_spec`, `semantic_mismatch`, `partial_coverage`, `untested_scenario`, `integration_gap`
4. **Spec Audit** — 각 spec 파일이 실제로 검증하는 시나리오
5. **Uncovered Scenarios** — spec에 의해 커버되지 않는 시나리오

### gaps-{name}.json — 구조화 데이터

갭 리포트와 동일한 내용을 JSON으로. CI/CD 파이프라인이나 다른 도구에서 소비 가능.

```json
{
  "score": 78,
  "summary": "...",
  "findings": [{ "severity": "critical", "category": "orphan_node", ... }],
  "structural_stats": { "totalNodes": 32, "coveredNodes": 26, "covNodePct": 81, ... },
  "spec_audit": [{ "spec": "search-flow.spec.md", "scenarios_covered": ["S1","S2"], ... }],
  "uncovered_scenarios": [{ "scenario_id": "S8", "gap": "..." }]
}
```

---

## 갭 분석 상세

### Phase 1: 구조적 분석 (코드)

LLM이 추출한 그래프 위에서 결정론적으로 실행. LLM 호출 없음.

| 검사 | 탐지 대상 | Severity |
|------|----------|----------|
| 고립 노드 | 시나리오 path에 한 번도 등장하지 않는 노드 | critical |
| 미검증 엣지 | 시나리오가 한 번도 지나지 않는 연결 | warning |
| 에러 노드 미검증 | err 속성이 있지만 에러 시나리오(hard_error/recoverable)에 미포함 | critical |
| 레인 에러 미검증 | 에러 노드가 있는데 해당 레인에 에러 시나리오가 0 | warning |
| 칩 분기 미검증 | pill 노드가 시나리오에 미포함 | warning |
| 단일 경로 의존 | 노드를 지나는 시나리오가 1개뿐 | info |

### Phase 2: 의미 분석 (LLM)

그래프 JSON + spec 파일 원문 + 구조적 finding을 LLM에 전달.

LLM이 하는 일:
- 각 시나리오에 대해: "이 spec의 `run:shell` 명령이 이 시나리오의 행동을 실제로 테스트하는가?"
- 각 구조적 finding에 대해: "spec이 이 갭을 실제로 커버하는가?" → confirm(유지) / dismiss(제거) / downgrade(심각도 낮춤)
- 추가 발견: spec이 주장하는 것과 실제 테스트 내용의 의미적 불일치

### Phase 3: 병합

- dismiss된 구조적 finding 제거
- downgrade된 finding의 severity 조정
- confirm된 finding에 LLM 근거 추가
- 의미 분석에서 새로 발견된 finding 추가
- 최종 score 산출

---

## 아키텍처

```
bin/cli.mjs          CLI 진입점. 인자 파싱, 파이프라인 오케스트레이션
lib/
├── discover.mjs     프로젝트 디렉토리를 재귀 탐색하여 스펙 문서 자동 발견
├── llm.mjs          Gemini API 클라이언트. JSON 응답 파싱
├── extract.mjs      계약 문서 → LLM → 플로우 그래프 JSON 추출
├── gaps.mjs         3-phase 갭 분석 (구조적 + 의미적 + 병합)
├── report.mjs       갭 데이터 → 마크다운 리포트 변환
└── template.mjs     플로우 JSON → D3 인터랙티브 HTML 변환
```

### 데이터 흐름

```
cli.mjs
  │
  ├─ discover(projectDir)
  │   → { contracts: [{name,content}], specs: [{name,content}], themes: [...] }
  │
  ├─ extractFlow(contracts, {model})
  │   → flowData: { lanes, nodes, edges, scenarios }
  │   │
  │   ├─ buildHtml(flowData)  →  flow-{name}.html
  │   │
  │   └─ analyzeGaps(contracts, specs, {model, flowData})
  │       │
  │       ├─ structuralAnalysis(flowData)     Phase 1: 그래프 코드 분석
  │       ├─ callLLM(graph + specs + findings) Phase 2: 의미 분석
  │       └─ merge(structural, semantic)       Phase 3: 병합
  │           │
  │           ├─ buildReport(gapData)  →  gaps-{name}.md
  │           └─ JSON.stringify()       →  gaps-{name}.json
  │
  └─ buildIndex(items)  →  index.html
```

---

## 제한사항

- **LLM 의존**: 플로우 추출과 의미 분석의 품질은 LLM 모델에 의존한다. 동일한 입력에도 실행마다 결과가 약간 다를 수 있다.
- **spec 파싱의 한계**: LLM이 spec 파일의 `run:shell` 명령을 읽지만, 실제로 실행하지는 않는다. 테스트가 통과하는지는 알 수 없다.
- **대규모 프로젝트**: 모든 문서를 한 번에 LLM에 보내므로 컨텍스트 윈도우 제한이 있다. 멀티테마 프로젝트는 `--theme`으로 분할 권장.
- **그래프 정확도**: LLM이 추출한 그래프가 실제 시스템 구조와 다를 수 있다. 그래프는 문서에 기술된 구조의 근사치이다.

---

## 예시

### Lighthouse (단일 프로젝트, 3개 계약 + 8개 spec)

```bash
node bin/cli.mjs /path/to/lighthouse --out ./out-lighthouse
```

```
[1/4] Discovering spec documents...
Context files: AGENTS.md, CLAUDE.md
Contracts: 3 files (22KB)
Specs: 8 files (41KB)

[2/4] Extracting flow graph...
  -> 5 lanes, 32 nodes, 35 edges, 16 scenarios

[3/4] Running graph + semantic gap analysis...
  Phase 1: Structural graph analysis...
  -> 21 structural findings (nodes 81%, edges 66%)
  Phase 2: Semantic spec analysis...
  Phase 3: Merging findings...
  -> score: 78/100, findings: 22

[4/4] Generating index...
```

### Moonlight TH-AI (멀티테마 중 하나, spec 없음)

```bash
node bin/cli.mjs /path/to/moonlight --theme TH-AI --out ./out-ai
```

spec 파일이 없으면 구조적 분석만 수행. 의미 분석은 건너뜀.
