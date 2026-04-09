# Agent Guide — spec-scope

프로젝트의 스펙 문서를 자동 탐색하여 D3 플로우 시각화 + 커버리지 갭 리포트를 생성하는 CLI 도구.

## 문서 맵

| 문서 | 역할 |
|------|------|
| `README.md` | 설치, 사용법, 작동 방식, 출력물 설명 |
| `AGENTS.md` | 코드 구조, 파이프라인, 데이터 모델, 수정 가이드, 디버깅 |
| `docs/conventions.md` | 코딩 규칙 — Import, 파일 배치, 검증, 에러 처리, ESM |
| `docs/principles.md` | 개발 원칙 — 검증 미우회, 기계적 우선, 계층 분리, 재현성 |
| `docs/ARCHITECTURE.md` | 설계 결정 — 왜 2-phase인지, 데이터 흐름 상세, 확장 포인트 |

## 디렉토리 구조

```
spec-scope/
├── bin/
│   └── cli.mjs            CLI 진입점. 인자 파싱 → discover → extract → gaps → output
├── lib/
│   ├── discover.mjs       파일 탐색. 프로젝트에서 계약/spec 문서 자동 발견
│   ├── llm.mjs            Gemini API 호출. JSON 응답 파싱. 모든 LLM 호출의 단일 진입점
│   ├── extract.mjs        계약 문서 → LLM 프롬프트 → 플로우 그래프 JSON 추출
│   ├── gaps.mjs           3-phase 갭 분석 (structuralAnalysis + semantic LLM + merge)
│   ├── report.mjs         갭 JSON → 마크다운 리포트 변환
│   └── template.mjs       플로우 JSON → D3 인터랙티브 HTML 생성 (자체완결 HTML 템플릿)
├── .env.local             GEMINI_API_KEY (git에 커밋하지 않음)
└── package.json           type: module, 의존성: @google/generative-ai, dotenv
```

## 파이프라인

```
cli.mjs
  │
  ├─ [1] discover(projectDir)
  │      lib/discover.mjs
  │      재귀 탐색 → { contracts[], specs[], themes[], context[] }
  │
  ├─ [2] extractFlow(contracts, {model})
  │      lib/extract.mjs → lib/llm.mjs
  │      LLM에 계약 문서 전송 → { lanes, nodes, edges, scenarios }
  │      │
  │      ├─ buildHtml(flowData)        lib/template.mjs → flow-{id}.html
  │      │
  │      └─ [3] analyzeGaps(contracts, specs, {model, flowData})
  │             lib/gaps.mjs
  │             │
  │             ├─ Phase 1: structuralAnalysis(flowData)   코드 분석, LLM 없음
  │             ├─ Phase 2: callLLM(graph+specs+findings)  의미 분석
  │             └─ Phase 3: merge                          confirm/dismiss/downgrade
  │                │
  │                ├─ buildReport(gapData)   lib/report.mjs → gaps-{id}.md
  │                └─ JSON.stringify         → gaps-{id}.json
  │
  └─ [4] buildIndex(items)             cli.mjs 내부 함수 → index.html
```

## 핵심 데이터 모델

### 플로우 그래프 (extract.mjs 출력)

```typescript
{
  lanes: { [id: string]: { label: string, color: string } }
  nodes: Array<{
    id: string           // 고유 ID
    lane: string         // lanes의 키
    label: string        // 표시 이름
    sub: string          // 부제
    shape: 'circle' | 'rect' | 'pill' | 'card' | 'octagon' | 'diamond-sm'
    col: number          // 0-6, x 위치 결정
    row: number          // 0.0-1.0, 레인 내 y 위치
    chipKind?: 'nav' | 'recover' | ''
    err?: 'hard' | 'recover' | null
    w?: number           // card 전용, 기본 190
    h?: number           // card 전용, 기본 115
  }>
  edges: Array<{
    source: string       // 노드 ID
    target: string       // 노드 ID
    type: 'flow' | 'tree' | 'error' | 'cross'
  }>
  scenarios: Array<{
    id: string
    lane: string
    label: string
    type: 'normal' | 'hard_error' | 'recoverable' | 'navigation' | 'progress'
    path: string[]       // 노드 ID 순서
    situation: string
    reaction: { title: string, body: string, chips: Array<{t: string, k: string}> }
    replaceReaction?: { ... } | null
    reactNode?: string
    replaceNode?: string
  }>
}
```

### 갭 분석 결과 (gaps.mjs 출력)

```typescript
{
  score: number                  // 0-100, 종합 커버리지 점수
  summary: string                // LLM의 전체 평가
  findings: Array<{
    severity: 'critical' | 'warning' | 'info'
    category: string             // orphan_node, dead_edge, semantic_mismatch 등
    source: 'structural' | 'semantic'
    title: string
    detail: string
    recommendation?: string
    node?: string                // 관련 노드 ID
    lane?: string
    spec?: string                // 관련 spec 파일명
  }>
  structural_stats: {
    totalNodes: number
    coveredNodes: number         // 시나리오가 지나는 노드 수
    covNodePct: number           // 커버리지 %
    totalEdges: number
    coveredEdges: number
    covEdgePct: number
    totalScenarios: number
  }
  spec_audit: Array<{
    spec: string
    scenarios_covered: string[]
    scenarios_missed: string[]
    note: string
  }>
  uncovered_scenarios: Array<{
    scenario_id: string
    gap: string
  }>
}
```

## 수정 가이드

### LLM 프롬프트 수정

| 목적 | 파일 | 변수 |
|------|------|------|
| 플로우 추출 품질 개선 | `lib/extract.mjs` | `PROMPT` |
| 의미 분석 정확도 개선 | `lib/gaps.mjs` | `SEMANTIC_PROMPT` |

프롬프트 수정 시 주의: JSON 스키마를 변경하면 `lib/report.mjs`와 `lib/template.mjs`도 함께 수정해야 한다.

### 구조적 분석 규칙 추가

`lib/gaps.mjs`의 `structuralAnalysis()` 함수에 규칙을 추가한다. 이 함수는 LLM 없이 코드로만 동작하므로 결정론적이다.

```javascript
// 예: 양방향 엣지가 없는 크로스레인 연결 탐지
edges.filter(e => e.type === 'cross').forEach(e => {
  const reverse = edges.find(r => r.source === e.target && r.target === e.source);
  if (!reverse) {
    findings.push({
      severity: 'info', category: 'one_way_cross',
      title: `크로스 연결 ${e.source}→${e.target} 단방향`,
      detail: '역방향 연결이 없다.',
      node: e.source, lane: nodeMap.get(e.source)?.lane
    });
  }
});
```

### 새 LLM 프로바이더 추가

`lib/llm.mjs`에 프로바이더를 추가한다. 현재는 Gemini만 지원.

```javascript
// lib/llm.mjs에 추가
if (provider === 'claude') {
  const Anthropic = (await import('@anthropic-ai/sdk')).default;
  // ...
}
```

### 탐색 경로 추가

`lib/discover.mjs`의 상수를 수정:

```javascript
const CONTRACT_DIRS = [
  "docs/contracts",    // 기존
  "docs/design",       // 새로 추가
];
```

### D3 시각화 수정

`lib/template.mjs`는 `buildHtml(data)` 함수 하나. HTML 문자열을 반환한다. 내부의 `<script>` 블록이 D3 렌더링 코드.

주요 렌더링 함수:
- 노드 위치: `COL_W` (x 컬럼), `lY()` (y 레인 내 위치)
- 엣지 경로: `edgePath()` — bezier 곡선 계산
- 노드 앵커: `nOut()`, `nIn()`, `nBot()`, `nTop()` — 도형별 연결점
- 시나리오 재생: `selectScenario()` → dim → sequential highlight → particle animation

### 갭 리포트 형식 수정

`lib/report.mjs`의 `buildReport()` 함수. 마크다운 문자열을 반환한다. 섹션 순서나 테이블 형식을 여기서 변경.

## 디버깅

### LLM 응답이 빈 JSON

`lib/llm.mjs`에서 `responseMimeType: "application/json"`을 사용한다. 모델이 JSON을 반환하지 않으면 markdown code block fallback을 시도한다. 그래도 실패하면 에러.

원인: 입력이 너무 크거나, 모델이 지원하지 않는 경우.
해결: `--model gemini-2.5-flash` 등 다른 모델 시도. 또는 `--theme`으로 입력 크기 축소.

### 구조적 분석에서 edge 커버리지가 100% 초과

시나리오 path에 엣지가 아닌 노드 쌍이 포함된 경우. LLM이 노드를 건너뛰어 path를 만들면 발생. 실행에는 영향 없음.

### 플로우 시각화에서 노드가 겹침

LLM이 같은 `col`+`row`를 여러 노드에 할당한 경우. `lib/extract.mjs`의 프롬프트에서 "Space nodes evenly" 규칙을 강화하거나, `lib/template.mjs`에서 겹침 감지 후 자동 보정 로직 추가.

### discover가 문서를 못 찾음

`lib/discover.mjs`의 `CONTRACT_DIRS`, `SPEC_DIRS`, `CONTRACT_PATTERNS` 상수를 확인. 프로젝트의 디렉토리 구조가 이 패턴과 다르면 상수를 추가.

## 환경

- Node.js 18+
- `type: "module"` (ESM)
- 의존성: `@google/generative-ai`, `dotenv`
- `.env.local`에 `GEMINI_API_KEY` 필수
