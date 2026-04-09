# Development Principles

spec-scope의 설계 원칙. Lighthouse 프로젝트의 개발 철학을 상속하되, CLI 도구의 특성에 맞게 조정한다.

---

## 1. 검증도구를 우회하지 않는다

> Lighthouse: "ESLint·typecheck 같은 검증도구를 우회하지 않는다. disable 주석, 규칙 무력화, 테스트 스킵으로 통과시키지 말고 원인을 수정한다."

spec-scope에서의 적용:
- LLM 응답이 JSON 파싱에 실패하면, 파서를 수정하거나 프롬프트를 개선한다. `try/catch`로 삼키고 넘어가지 않는다.
- `--parse` 모드에서 문서 형식이 기대와 다르면, 파서의 패턴을 확장한다. 형식 오류를 무시하지 않는다.
- 구조적 분석에서 false positive가 많으면, 규칙을 제거하지 말고 조건을 정밀하게 다듬는다.

---

## 2. 기계적으로 할 수 있으면 기계적으로 한다

LLM은 비결정론적이다. 같은 입력에 다른 결과가 나올 수 있다.

**원칙**: 정형화된 구조가 있으면 파서로 추출하고, LLM은 비정형 판단에만 사용한다.

| 작업 | 방법 | 이유 |
|------|------|------|
| 마크다운 테이블에서 AC 원장 추출 | 파서 | 테이블 형식이 고정 |
| 시나리오 코드 블록에서 title/body/chips 추출 | 파서 | `surface: guided_tree - explore: X` 형식이 고정 |
| 노드를 어떤 레인에 배치할지 | 파서 | US ID에서 레인 추론 가능 (`US-SEARCH` → search) |
| 칩 트리 구조 생성 | 파서 | chips[] 배열에서 결정론적으로 생성 |
| "이 spec이 이 AC를 실제로 검증하는가" | LLM | run:shell 명령의 의미 이해 필요 |
| 그래프 레이아웃 (비정형 프로젝트) | LLM | 문서 구조가 다양해서 규칙 기반 불가 |

`--parse` 플래그: 정형 문서에 대해 LLM 없이 기계적 추출. 결과가 결정론적이고 빠르다.

---

## 3. 프레임워크 공식 문서가 source-of-truth

> Lighthouse: "프레임워크 공식 문서가 source-of-truth. 학습 데이터보다 현재 문서를 우선한다."

spec-scope에서의 적용:
- D3.js v7 API: CDN에서 로드하는 버전의 문서를 기준으로 한다.
- Gemini API: `@google/generative-ai` 패키지의 현재 인터페이스를 기준으로 한다. 모델명이 바뀌면 `--model` 플래그로 대응.
- Node.js: ESM import, `fs/promises`, `import.meta.url` 등 현재 LTS 기준.

---

## 4. 명시적 계층 분리

> Lighthouse: "entrypoint → domain-access → services → repository. 각 계층은 명시적 책임이 있다."

spec-scope의 계층:

```
bin/cli.mjs        진입점. 인자 파싱 + 오케스트레이션. 비즈니스 로직 없음.
lib/discover.mjs   데이터 접근. 파일시스템 탐색만.
lib/llm.mjs        외부 서비스 접근. API 호출 + 응답 파싱만.
lib/extract.mjs    비즈니스 로직. 프롬프트 구성 + LLM 호출.
lib/parse-contracts.mjs  비즈니스 로직. 기계적 파싱 + 그래프 생성.
lib/gaps.mjs       비즈니스 로직. 구조 분석 + 의미 분석 + 병합.
lib/template.mjs   출력 변환. 데이터 → HTML.
lib/report.mjs     출력 변환. 데이터 → Markdown.
```

규칙:
- `cli.mjs`는 `lib/`의 함수를 호출만 한다. 데이터 변환을 직접 하지 않는다.
- `template.mjs`와 `report.mjs`는 다른 `lib/` 모듈을 import하지 않는다 (순수 변환).
- `llm.mjs`는 프롬프트 내용을 모른다. 문자열을 받아서 보내고 JSON을 파싱할 뿐.

---

## 5. 서브에이전트에 컨텍스트를 명시적으로 전달한다

> Lighthouse: "서브에이전트는 부모 대화 맥락을 공유하지 않는다. 배경, 현재 상태, 목표, 수정 범위, 검증 명령을 prompt에 직접 적는다."

spec-scope에서의 적용:
- LLM 호출 시 프롬프트에 모든 필요 정보를 포함한다. "이전 호출 결과를 기억하겠지"라고 가정하지 않는다.
- `gaps.mjs`의 Phase 2에서 그래프 JSON + 구조적 finding + spec 원문 + 계약 원문을 모두 전달한다. 어느 하나라도 빠지면 LLM이 불완전한 판단을 한다.
- 프롬프트에 JSON 스키마를 명시한다. "적절한 형태로 반환해"가 아니라 정확한 필드를 적는다.

---

## 6. 병렬 실행 시 write scope가 겹치지 않게 나눈다

> Lighthouse: "병렬 실행 시 write scope가 겹치지 않게 나눈다. 겹치면 충돌한다."

spec-scope에서의 적용:
- 멀티테마 처리 시 각 테마의 출력 파일이 `flow-{theme}.html`, `gaps-{theme}.md`로 분리되어 충돌 없음.
- 향후 병렬 LLM 호출을 추가할 경우, 동일 파일에 쓰지 않도록 출력 경로를 분리한다.

---

## 7. 한 단계의 실패가 전체를 중단시키지 않는다

spec-scope 파이프라인은 4단계(discover → extract → gaps → output)로 구성된다. 각 단계는 try/catch로 격리되어:

- 플로우 추출 실패 → 갭 분석을 구조적 분석만으로 수행
- 갭 분석 실패 → 플로우 시각화만 출력
- 특정 테마 실패 → 나머지 테마는 정상 진행

단, 실패를 숨기지 않는다. 콘솔에 에러 메시지를 출력하고, 인덱스 페이지에서 어떤 결과물이 생성되었는지 보여준다.

---

## 8. 결과가 재현 가능해야 한다

`--parse` 모드의 핵심 가치: 동일 입력 → 동일 출력.

- 기계적 파싱은 결정론적이다. 같은 문서에서 항상 같은 그래프가 나온다.
- LLM 모드는 비결정론적이지만, 결과를 `gaps-{name}.json`으로 저장하여 추적 가능하게 한다.
- 생성된 HTML에 데이터가 인라인되므로, HTML 파일 자체가 스냅샷 역할을 한다.
