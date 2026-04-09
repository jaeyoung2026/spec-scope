# Coding Conventions

## Import

- 런타임 코드에서 직접 경로 import를 사용한다.
  ```javascript
  import { callLLM } from "../lib/llm.mjs";       // O
  import { callLLM } from "../lib/index.mjs";      // X barrel
  ```
- barrel export(`index.mjs`)를 만들지 않는다. 각 모듈이 자신의 인터페이스를 직접 노출한다.

## 파일 배치

| 디렉토리 | 역할 | 규칙 |
|----------|------|------|
| `bin/` | CLI 진입점 | 인자 파싱 + 오케스트레이션만. 비즈니스 로직 없음 |
| `lib/` | 핵심 모듈 | 각 파일이 단일 책임. 서로 의존 가능하되 순환 금지 |
| `docs/` | 문서 | 코드 변경과 함께 업데이트 |

의존 방향:
```
bin/cli.mjs → lib/*.mjs (단방향)
lib/extract.mjs → lib/llm.mjs (단방향)
lib/gaps.mjs → lib/llm.mjs (단방향)
lib/template.mjs ← (의존 없음, 순수 함수)
lib/report.mjs ← (의존 없음, 순수 함수)
```

## 새 기능 추가

1. `lib/` 에 모듈 생성
2. `bin/cli.mjs`에서 import + 플래그 추가
3. `AGENTS.md` 파이프라인 도식 업데이트
4. `README.md` 사용법 섹션 업데이트

4단계를 모두 완료해야 한다. 코드만 추가하고 문서를 빠뜨리지 않는다.

## 검증

코드 변경 시 실제로 실행하여 확인한다:

```bash
# 기본 검증
node bin/cli.mjs /path/to/project --parse --skip-gaps --out /tmp/test

# 전체 파이프라인 검증
node bin/cli.mjs /path/to/project --out /tmp/test
```

- 검증을 우회하지 않는다. `--skip-gaps`로 갭 분석을 건너뛰는 것은 개발 편의를 위한 것이지 검증 회피가 아니다.
- LLM 호출이 실패하면 에러를 잡아서 무시하지 않고, 실패 원인을 로그에 남기고 해당 단계를 건너뛴다.

## 에러 처리

- LLM 응답 파싱 실패: JSON fallback 시도 후 실패 시 에러 메시지 + preview 출력.
- 파일 탐색 실패: 조용히 건너뛰되, summary에서 "0 files found" 경고.
- try/catch로 각 단계를 격리하여 한 단계 실패가 전체를 중단시키지 않는다.

## 출력 형식

- HTML: 자체 완결 단일 파일. CDN(d3.js) + 인라인 데이터 + 인라인 스타일.
- Markdown: GitHub 호환. 테이블, 코드 블록, 이모지 최소.
- JSON: 2-space indent, 프로그래밍 소비용.

## ESM

- 프로젝트 전체가 `"type": "module"`. `require()` 사용 금지.
- 확장자 `.mjs`를 명시적으로 사용한다.
- `__dirname`/`__filename` 대신 `import.meta.url`을 사용한다.
