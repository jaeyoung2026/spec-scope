# Architecture — spec-scope

## 설계 결정

### 왜 2-phase 갭 분석인가

초기 버전은 LLM에 계약+spec 텍스트를 보내 갭을 판단하게 했다. 문제:

1. **텍스트만 읽으면 구조적 갭을 못 잡는다** — "이 노드를 지나는 시나리오가 있나?"는 그래프 탐색 문제지 언어 이해 문제가 아니다.
2. **LLM이 "있다"고 하면 검증이 안 된다** — 텍스트에서 AC와 spec을 매칭하면 거짓 양성(실제로는 안 테스트하는데 테스트한다고 판단)이 많다.

해결: 그래프를 먼저 추출하고, 그 위에서 코드로 결정론적 분석(Phase 1)을 하고, 그 결과를 LLM에 "이걸 정말 spec이 커버하나?"로 검증(Phase 2)시킨다.

```
이전:  텍스트 ──LLM──▶ findings        (3개 발견)
현재:  텍스트 ──LLM──▶ 그래프 ──코드──▶ 구조 findings (24개)
                         │                    │
                         └─────LLM+specs──────┘──▶ 최종 findings (22개)
```

### 왜 그래프를 LLM으로 추출하는가

정적 파싱으로는 마크다운의 의미를 파악할 수 없다. "US-SEARCH-01-04의 AC1이 칩 클릭 시 AI 반응 교체를 의미한다"는 것은 자연어 이해가 필요하다. LLM이 문서를 읽고 노드/엣지/시나리오로 변환하는 것은 "구조화된 요약"에 해당한다.

단점: LLM 출력은 실행마다 다를 수 있다. 같은 문서에서 그래프가 약간 다르게 나올 수 있다. 이건 현재로서는 감수해야 하는 트레이드오프.

### 왜 단일 HTML 파일인가

시각화를 별도 서버 없이 `file://`로 열 수 있어야 한다. D3.js CDN + 인라인 데이터 + 인라인 스타일로 자체완결 HTML을 만들면:

- CI에서 생성 → artifact로 업로드 → 브라우저에서 바로 확인
- 슬랙/이메일로 파일 첨부 가능
- GitHub Pages에 올리면 팀 전체가 접근

## 데이터 흐름 상세

### 1단계: 문서 탐색 (discover.mjs)

```
프로젝트 루트
    │
    ├── docs/contracts/  ──▶ CONTRACT_DIRS 목록 순회, 첫 발견 사용
    │   ├── user-stories.md     CONTRACT_PATTERNS로 필터
    │   ├── feature-specs.md
    │   └── ai-reaction-scenarios.md
    │
    ├── docs/policy/     ──▶ TH-XXX/ 패턴 감지 → themes[]
    │   ├── TH-AUTH/EP-AUTH-01/user-stories.md
    │   └── ...
    │
    ├── specs/           ──▶ SPEC_DIRS 순회, *.spec.md 패턴
    │   ├── search-flow.spec.md
    │   └── ...
    │
    └── AGENTS.md, CLAUDE.md  ──▶ CONTEXT_FILES, 루트에서만
```

출력: `{ contracts: [{name,content,size}], specs: [...], themes: [...], context: [...] }`

### 2단계: 플로우 추출 (extract.mjs)

LLM 프롬프트 구조:

```
[시스템 지침: 14개 규칙]
---
## file1.md
(전문)

## file2.md
(전문)
```

규칙 12~14이 핵심 품질 결정 요소:
- 규칙 12: "최소 15 시나리오, epic마다 happy + error"
- 규칙 13: "모든 레인에 칩 트리 필수"
- 규칙 14: "40+ 노드, 40+ 엣지 목표"

이 규칙이 없으면 LLM이 5개 시나리오, 칩 트리 없이 단순한 그래프를 반환한다.

### 3단계: 갭 분석 (gaps.mjs)

#### Phase 1 — structuralAnalysis(flowData)

입력: `{ nodes, edges, scenarios }`
출력: `{ findings[], stats }`

알고리즘:

```
coveredNodes = scenarios.flatMap(s => s.path)의 고유 집합
coveredEdges = scenarios의 path에서 연속 쌍(i, i+1)의 고유 집합

for each node:
  if not in coveredNodes → orphan_node (critical)
  if in coveredNodes but count=1 → single_path (info)

for each edge:
  if not in coveredEdges → dead_edge (warning)

for each node where err != null:
  if not in error scenario paths → untested_error_node (critical)

for each lane:
  if has error nodes but no error scenarios → lane_no_error_scenario (warning)

for each pill node:
  if not in coveredNodes → uncovered_chip_branch (warning)
```

#### Phase 2 — semantic LLM

입력에 포함되는 것:
1. 그래프 JSON (lanes, nodes(id/label/shape/err만), edges, scenarios(id/label/type/path만))
2. 구조적 finding 목록 (텍스트)
3. spec 파일 전문
4. 계약 문서 전문

LLM에게 요청:
- `semantic_findings[]` — spec을 읽고 추가로 발견한 갭
- `structural_overrides[]` — 각 구조적 finding을 confirm/dismiss/downgrade + 이유
- `spec_audit[]` — spec별로 실제 검증하는 시나리오 목록

#### Phase 3 — merge

```
for each structural finding:
  if override.action === 'dismiss' → 제거
  if override.action === 'downgrade' → severity 한 단계 낮춤
  if override.action === 'confirm' → 유지 + LLM 근거 추가
  else → 유지 (LLM이 언급 안 한 경우)

append all semantic_findings
```

### 4단계: 출력 (template.mjs, report.mjs)

#### D3 템플릿 (template.mjs)

`buildHtml(data)` → HTML 문자열.

노드 위치 계산:
```
x = COL_W[node.col]                    // 8개 컬럼 고정 위치
y = laneOffset + PAD_TOP + node.row * contentHeight  // 레인 내 비율 기반

레인 높이 = max(MIN_LANE_H, PAD_TOP + effectiveRows * NODE_SLOT_H + PAD_BOTTOM)
effectiveRows = max(3, ceil(nodeCount / 2.5))
```

카드 y 클램핑: `min(rawY, contentH - cardHeight + 10)` — 레인 하단 넘침 방지.

엣지 경로: 노드 도형별 앵커 포인트(nOut/nIn/nBot/nTop) → bezier 곡선. 타입별 제어점 계산 방식이 다름.

## 확장 포인트

### CI 통합

```yaml
# GitHub Actions 예시
- name: Run spec-scope
  run: |
    cd spec-scope
    node bin/cli.mjs ${{ github.workspace }} --out ./report --skip-flow
    # gaps JSON의 score로 통과/실패 판정
    SCORE=$(jq '.score' report/gaps-*.json)
    if [ "$SCORE" -lt 70 ]; then exit 1; fi

- name: Upload report
  uses: actions/upload-artifact@v4
  with:
    name: spec-scope-report
    path: ./report/
```

### 다른 LLM 사용

`lib/llm.mjs`의 `callLLM()` 함수만 교체하면 된다. 인터페이스:

```javascript
// 입력: prompt(string), content(string), options({model})
// 출력: parsed JSON object
export async function callLLM(prompt, content, { model }) → Object
```

OpenAI, Claude, 로컬 LLM 등 JSON 출력을 지원하는 모든 모델 사용 가능.

### 커스텀 구조적 규칙

`gaps.mjs`의 `structuralAnalysis()`에 규칙을 추가할 때, finding 객체의 필수 필드:

```javascript
{
  severity: 'critical' | 'warning' | 'info',  // 필수
  category: 'my_custom_check',                 // 필수, 영문 snake_case
  title: '사람이 읽는 제목',                     // 필수
  detail: '상세 설명',                           // 필수
  node: 'node-id' | null,                      // 선택, 시각화 하이라이트용
  lane: 'lane-id' | null                       // 선택
}
```

`report.mjs`의 `cat` 객체에 카테고리 한글명을 추가하면 리포트에 반영됨.
