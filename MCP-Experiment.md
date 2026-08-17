# MCP 실험 (mcp-experiment-without-RAG)

한국어 | [English](MCP-Experiment-en)

**이 페이지가 다루는 브랜치**: `mcp-experiment-without-RAG` — `main`에는 없는 내용입니다.
`main`은 [`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0)으로
태그·릴리즈되어 안정 버전으로 고정돼 있고, 여기서 다루는 내용은 전부 아직 머지되지 않은
실험적 작업입니다.

## 검증하려던 것

파서/렌더러(`vendors/`, `common/`)가 만든 `result_dir`(또는 vault)의 마크다운을, 단순
검색보다 나은 방식으로 LLM이 조회할 수 있게 만들 수 있는가? 구체적으로:

1. MCP(Model Context Protocol) tool-calling 인터페이스로 이 데이터를 노출하면 실제로
   쓸만한가
2. 그 인터페이스 품질을 **약한(저추론) 로컬 모델**로도 검증할 수 있는가 — 강한 모델은
   다소 어설픈 tool 설명·스키마도 추론력으로 무마해버릴 수 있어서, 그 자체로는
   인터페이스 결함을 가리는 위험이 있음

## 어떤 방법을 썼는가

### 1. MCP 서버 (`mcp_server/`)

기존 파이프라인은 건드리지 않고, 이미 렌더링된 마크다운을 읽기 전용으로 노출하는 계층만
추가했습니다. `list_sessions`/`search_sessions`/`get_session`/`sync_takeout` 4개 tool.
`sync_takeout`만 유일하게 부작용이 있고(`result_dir`만 재생성), vault는 절대 건드리지
않습니다.

### 2. 합성 픽스처 기반 자동 eval (`eval/`)

LM Studio로 로컬 서빙하는 `gemma-4-12b-it`(저추론 모델)를 대상으로, 1차 출처
tool-calling 벤치마크 방법론(BFCL의 카테고리 분류, τ-bench의 상태 기반 채점과
pass^k, API-Bank의 Retrieve+Call 단계, Anthropic mcp-builder 가이드의
outcome-primary 채점)에 맞춰 14개 태스크를 구성했습니다. 픽스처는 전부 합성 데이터
(고정된 `session_id`로 "tool 결과를 실제로 읽었다"는 grounding을 증명) + decoy
(겉보기엔 매치되지만 내용상 무관한 세션)로 관련성 판단 능력까지 시험합니다.

### 3. 실제 데이터 대상 수동 점검 (`eval/manual_probe.py`)

합성 decoy가 실제 사용자 데이터와 무관한 상황을 시험하고 있을 수 있다는 지적에 따라
추가했습니다. 같은 방법론(로컬 저추론 모델 + 실제 tool-calling 루프)을 진짜 `result/`
데이터에 대고 대화형으로 돌려볼 수 있습니다. 실제 데이터엔 정답을 미리 알 수 없어
자동 채점은 하지 않고, 디스크에도 아무 것도 저장하지 않습니다(개인 대화 내용 유출
방지).

## 현재 결과

- **자동 스위트**: 14개 태스크 중 12개 단일 실행 통과, pass^k(k=3) 신뢰도 태스크 4개
  전부 통과. 이 과정에서 진짜 프로덕션 버그 여러 개를 발견·수정했습니다 — vendor
  대소문자 구분 버그, 스키마 위반(예: `vendor`를 배열로 감쌈) 시 재시도 기회 부족,
  tool 설명 불충분(검색 결과 관련성 판단 지침 누락) 등.
- **실제 데이터 수동 점검**: 실제 세션 1056개 대상 첫 실행에서, 합성 픽스처로는 한
  번도 재현되지 않았던 실패를 발견했습니다 — `gemma-4-12b-it`/LM Studio가 tool-call
  인자를 재생성하는 과정에서 간헐적으로 유니코드가 깨집니다(lone UTF-16 surrogate).
  픽스처 데이터 자체엔 문제가 없음을 확인했고(1056개 세션 전수 검사 결과 0건), 특정
  단어에 국한된 문제도 아님을 확인했습니다. 다만 근본 원인(컨텍스트 규모 때문인지
  다른 요인인지)은 아직 미확정입니다.
- 남은 실패 2건(decoy 관련성 판단 실패)은 버그가 아니라 약한 모델 자체의 한계로
  판단해 정직하게 문서화만 하고, 인터페이스를 그 픽스처 하나에 맞춰 튜닝하지는
  않았습니다.

자세한 태스크 목록·픽스처 설계·한계 섹션은 이 브랜치 안의 `eval/README.md`를
참고하세요(`main`에는 없습니다).

## 왜 아직 별도 브랜치인가

- 이번 라운드는 명시적으로 RAG(청킹·임베딩·시맨틱 검색)를 배제했습니다 — 브랜치 이름
  (`mcp-experiment-without-RAG`)이 이를 표시합니다. 단순 substring 검색만으로 충분한지
  검증하는 게 이번 실험의 목적 중 하나였고, 아직 결론이 나지 않았습니다(실제 데이터에서
  발견한 모델 안정성 이슈의 근본 원인도 미확정입니다).
- 신뢰도 검증(pass^k)이 k=3로 통계적 힘이 약하고, 크로스 모델 비교나 적대적/프롬프트
  인젝션 테스트는 아직 전혀 하지 않았습니다 — `eval/README.md`의 "한계" 섹션에
  정직하게 기록돼 있습니다.
- `main`은 이미 [`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0)으로
  안정 버전으로 릴리즈됐습니다 — 아직 결론이 안 난 실험적 기능이 `main`에 섞이면 그
  안정성 보장이 깨집니다.

## 관련 문서

- [GitHub 이슈 #27](https://github.com/ClarusIubar/takeout_handler/issues/27) — 전체
  로드맵과 하위 이슈(#28~#40)
- 브랜치 안의 `eval/README.md` — 태스크 목록, 픽스처 설계, 한계 섹션
- [Architecture](Architecture), [Development](Development)
