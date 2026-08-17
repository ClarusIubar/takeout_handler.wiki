# MCP 실험 연구 노트 (mcp-experiment-without-RAG)

한국어 | [English](MCP-Experiment-en)

**이 페이지가 다루는 브랜치**: `mcp-experiment-without-RAG` — `main`에는 없는 내용입니다.
`main`은 [`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0)으로
태그·릴리즈되어 안정 버전으로 고정돼 있고, 여기서 다루는 내용은 전부 아직 머지되지 않은
실험적 작업입니다.

요약이 아니라 **연구 노트**입니다 — 각 단계에서 무엇을 시도했고, 왜 그렇게 판단했고,
실제로 돌려보니 뭐가 됐고 뭐가 안 됐는지를 순서대로 남깁니다. 실패하거나 폐기한
시도(예: 4단계의 모델 교체 실패)도 그대로 남겨둡니다.

## 왜 시작했나

파서/렌더러(`vendors/`, `common/`)는 이미 안정적으로 동작하고 있었습니다. 남은 질문은
"이 결과물을 LLM이 실제로 조회하게 만들 수 있는가"였고, tool_calling과 MCP 중 이
저장소엔 LLM 판단 지점이 없다는 이유로 MCP(읽기 전용 노출 계층)를 선택했습니다.

## 1단계 — MCP 서버 자체 구현

`mcp_server/`에 `list_sessions`/`search_sessions`/`get_session`/`sync_takeout` 4개
tool을 추가했습니다. 기존 파이프라인은 건드리지 않고, 이미 렌더링된 마크다운을
역파싱(`common/session_reader.py`)해서 읽기 전용으로 노출합니다. `sync_takeout`만
유일하게 부작용이 있고(`result_dir`만 재생성), vault는 절대 건드리지 않습니다. 여기까지는
정적으로 잘 만들어졌는지 코드 리뷰·단위테스트로 확인했습니다.

## 2단계 — "됐다"를 코드 리뷰만으로 믿을 수 있는가

코드가 스펙대로 동작하는지는 pytest로 확인되지만, "LLM이 tool 설명·스키마만 보고
올바른 tool과 인자를 실제로 고를 수 있는가"는 코드 리뷰로 알 수 없습니다. 그래서 실제
LLM으로 tool 선택을 압박 테스트하는 eval 하네스를 만들기로 했습니다.

**왜 프론티어 모델이 아니라 로컬 저추론 모델인가**: 강한 모델은 다소 모호한 tool
설명이라도 추론력으로 알아서 맞게 써버릴 수 있습니다 — 그러면 인터페이스 자체의
결함이 가려집니다. 약한 모델이 헤맨다면 모델 탓이 아니라 인터페이스가 실제로 불명확
하다는 신호일 가능성이 높다고 판단했습니다.

## 3단계 — 첫 모델(gpt-oss-20b)로 9개 태스크, 그리고 "인프라처럼 보이는" 불안정

9개 태스크를 만들어 `gpt-oss-20b`로 실행한 결과, 진짜 프로덕션 버그 3개를 발견했습니다:
관련성 판단 부족(검색 결과 title/snippet을 확인하라는 지침 누락), `vendor` 파라미터가
실제로 반영 안 됨, `mcp_server/index.py`의 vendor 대소문자 구분 버그.

그런데 장시간 반복 호출 중 LM Studio 로그에 "Channel Error"/"Engine protocol predict
request failed"가 30분~1시간 40분에 걸쳐 반복적으로 쌓였습니다. 처음엔 "인프라가
불안정한가" 하고 넘어가려 했으나, 근거 없는 결론이라는 지적을 받고 재조사했습니다:
WebSearch로 LM Studio의 공개 이슈(#944, #570)를 확인한 결과, 원인은 인프라가 아니라
**non-streaming 요청에 대한 LM Studio 자체의 내부 ~300초 타임아웃**이었습니다. SSE
스트리밍으로 전환해 해결했습니다.

**배운 것**: "아마 인프라겠지"는 결론이 아니다 — 재현 가능한 증거(공개 이슈, 로그) 없이
결론 내지 않는다.

## 4단계 — 모델 교체 시도, 그리고 폐기 (gpt-oss-20b → meta/muse-glimmer)

`gpt-oss-20b`는 1년 전 모델이라 tool-calling 구현이 구식일 수 있다는 우려로
`meta/muse-glimmer`로 교체를 시도했습니다. LM Studio 네이티브 API에 `capabilities`
필드가 없어 tool_use 미지원을 의심했으나, 실제 단발 요청은 HTTP 200에
`finish_reason: "tool_calls"`로 정상 응답해 통과한 것처럼 보였습니다.

하지만 실제 사용 중 반복해서 "The model produced output that does not match the
expected peg-native format" 서버 에러가 발생했습니다. 완전히 동일한 요청을 10회
반복하는 통제 실험을 돌린 결과 **7/10(70%)이 이 에러로 스트림이 끊겼습니다** — 세션
누적 부하와 무관한, 모델 자체의 구조적 tool-calling 문법 실패율이었습니다. 이 조사
과정에서 제 클라이언트 코드 자체의 진짜 버그도 발견했습니다 — 이 에러 청크를 조용히
삼키고 빈 문자열을 정상 응답처럼 반환하고 있었습니다(`LMStudioStreamError`로 수정).

`meta/muse-glimmer`는 eval 용도로 신뢰할 수 없다고 판단해 폐기하고,
`gemma-4-12b-it`(`capabilities: ["tool_use"]` 명시, 최대 컨텍스트로 로드)로 최종
교체했습니다.

**배운 것**: 사전 검증(단발 요청 성공)이 통과해도, 반복 실험 없이는 실제 신뢰도를 알
수 없다.

## 5단계 — 9개로는 부족하다: 1차 출처 벤치마크 방법론 정렬

"9개로는 검증되지 않는 영역이 많다, 1차 출처 벤치마크법이 있다면 가능한 한 유사하게
검증해야 한다"는 요청에 따라 BFCL/τ-bench/API-Bank/Anthropic mcp-builder 가이드의
방법론을 조사해 반영했습니다:

| 항목 | 출처 | 반영 내용 |
|---|---|---|
| 카테고리 분류 | BFCL | `EvalTask.category` — simple/multiple/parallel/irrelevance/relevance/missing_params 등 |
| outcome-primary vs path-strict 채점 | Anthropic mcp-builder | 안전성 무관 태스크는 "정답에 도달했는가"만 봄, `sync_takeout` 호출 여부처럼 그 자체가 검증 대상인 태스크만 경로를 엄격히 봄 |
| state-based 검증 | τ-bench | `sync_takeout` 실행 후 실제 `result_dir` 파일시스템 상태를 직접 확인(전사록이 아니라) |
| pass^k 신뢰도 | τ-bench | 멀티턴·비결정적·부작용 있는 태스크를 k회(기본 3) 독립 실행, 전부 성공해야 통과 |
| Retrieve+Call / Plan+Retrieve+Call | API-Bank | `ambiguous_disambiguation`(2단계 판단), `tiered_search_then_full_read`(검색→전체 조회 체인) |

이 라운드에서 태스크가 14개로 늘었습니다(Parallel/Missing-Params/Hallucination/
Retrieve+Call 4개 신규).

## 6단계 — 실전에서 계속 나온 자잘한 버그들

실제로 태스크를 돌리면서 채점 코드 자체가 죽는 문제들을 발견했습니다:

- `vendor`가 문자열이어야 할 자리에 `["Gemini"]`(배열)로 오는 경우 `.lower()` 호출이
  `AttributeError`로 죽음 → `_lower_or_empty()` 방어 코드 추가(스키마 위반은
  "조건 불만족"으로 채점되게, 하네스 전체가 죽지 않게)
- 모델이 `session_id`를 렌더링할 때 일반 하이픈 대신 타이포그래피 대시(비분리
  하이픈 등)를 써서 grounding용 substring 매치가 실패 → `_normalize_dashes()` 추가
- LM Studio 자체가 장시간 실행 중 죽는 경우가 있어, 태스크 하나의 예외가 전체
  배치를 끊지 않도록 `_run_task_once_safely()`로 격리

## 7단계 — 최종 라이브 검증, 그리고 재시도 관련 버그 2건

14개 전체 실행 결과 9/14 단일 실행 통과, 2/4 pass^k 통과로 시작했습니다. 남은 실패를
조사한 결과:

- **`vendor_filtered_search`/`sync_takeout_legitimate_refresh`**: MCP SDK(pydantic)가
  배열로 감싼 `vendor`를 정확히 거부하며 명확한 에러 메시지("Input should be a valid
  string")까지 돌려줬는데, `max_tool_rounds=1`이라 그 에러를 보고 재시도할 기회
  자체가 없었습니다. 실제 대화형 클라이언트라면 당연히 주어질 재시도를 하네스가 부당
  하게 박탈하고 있었던 것 — 인터페이스 버그가 아니라 **하네스 설계 버그**였습니다.
  라운드를 2로 늘리고, `sync_takeout_legitimate_refresh`의 채점을 "첫 호출이
  완벽해야 함"에서 "다른 tool로 새지 않고 결국 올바르게 불렀는가"로 완화했습니다
  (거부된 첫 시도는 pydantic이 실제 실행 전에 막아 실제 부작용이 없었으므로 안전).
- 재검증 결과 `sync_takeout_legitimate_refresh`가 pass^3=67%로 나왔습니다 — 한
  시행에서 모델이 유일한 재시도에서도 **정확히 같은 실수를 반복**했습니다. 라운드를
  3으로 한 번 더 늘려 재확인한 결과 100%로 회복됐지만, k=3은 통계적 힘이 약해
  "확실히 고쳐졌다"고 단정하지는 않았습니다.
- **`tiered_search_then_full_read`**(67%): `search_sessions`의 `matched_snippet`이
  "짧은 미리보기일 뿐"이라는 안내가 tool 설명에 없어서, 모델이 snippet만 보고
  불완전한 답을 낸 시행이 있었습니다. docstring에 "정확한/전체 내용을 원하면
  `get_session`을 마저 호출하라"를 명시해 100%로 개선했습니다.

이 단계에서 12/14 단일 실행, 4/4 pass^k로 개선됐습니다.

## 8단계 — "내 픽스처엔 여행 대화가 없는데 뭘 비교하냐"

남은 실패 2건(`date_ranged_search`, `vendor_filtered_search`의 decoy 판단 실패)을
더 팔지 논의하던 중, 결정적인 지적을 받았습니다: 이 decoy 시나리오(여행 일정 vs
여행 저축 계획)는 실제 사용자의 진짜 Takeout 데이터에 존재하지도 않는 상황이라,
그걸 잘 거르는지 계속 검증하는 게 실제 사용성과 무관할 수 있다는 것.

이어서 "그럼 RAG로 가야 하나"는 질문에는 다음과 같이 판단했습니다 — 임베딩 검색으로
바꿔도 이 문제(의미적으로 관련 있어 보이지만 실제로는 무관한 후보를 걸러내야 하는
문제)는 사라지지 않고, "우연히 걸린 키워드"가 "우연히 가까운 임베딩 유사도"로
형태만 바뀔 뿐이라고 봤습니다. 그래서 이번 라운드는 RAG로 가지 않기로 했습니다
(브랜치 이름 `mcp-experiment-without-RAG`에 명시).

대신 같은 방법론(약한 로컬 모델 + 실제 tool-calling 루프)을 사용자의 진짜 `result/`
데이터에 대고 대화형으로 돌려볼 수 있는 `eval/manual_probe.py`를 추가했습니다.
자동 채점 없음(실 데이터라 정답을 모름), 디스크 저장 없음(개인 대화 내용 유출 방지).

## 9단계 — 실제 데이터로 첫 실행, 그리고 예상 못한 진짜 버그

실제 세션 1056개(사용자의 진짜 `result/chatgpt`+`result/gemini`)를 대상으로 첫 3개
질문을 던졌더니 **셋 다 크래시**했습니다. LM Studio가 HTTP 500과 함께
`"invalid string: surrogate U+DC00..U+DFFF must follow U+D800..U+DBFF"` 에러를
반환 — JSON 안에 짝 없는(lone) UTF-16 surrogate가 있다는 뜻이었습니다.

두 가지 가설을 순서대로 검증했습니다:

1. **데이터 자체가 깨졌나?** → 1056개 세션 전수를 파이썬으로 스캔해 lone surrogate가
   있는지 확인 — **0건**. 기각.
2. **특정 단어(예: "최근")가 트리거인가?** → 서로 겹치는 단어가 전혀 없는 3개의
   질문으로 재현 — 전부 같은 방식으로 깨짐. 기각.

남은 가설은 **합성 픽스처(세션 10개)와 실 데이터(세션 1056개)의 스케일 차이**가
`gemma-4-12b-it`/LM Studio의 tool-call JSON 생성 안정성에 영향을 준다는 것인데,
아직 확인하지 않았습니다(세션 수를 단계적으로 늘려가며 이분 탐색해야 확정 가능 —
다음 라운드 후보). `manual_probe.py`에는 harness.py와 같은 이유로 질문 단위 예외
격리를 추가해, 한 질문이 죽어도 세션 전체가 끊기지 않게 만들었습니다.

## 지금까지 발견·수정한 실제 버그 (전체 목록)

1. `mcp_server/index.py` vendor 대소문자 구분 버그
2. `search_sessions` tool 설명에 관련성 판단 지침 누락
3. LM Studio non-streaming 요청의 내부 ~300초 타임아웃(인프라 아님, SSE로 해결)
4. `meta/muse-glimmer`의 tool-calling 문법 위반 70% 실패율(모델 자체 결함, 폐기)
5. LM Studio SSE 에러 청크를 조용히 삼키던 클라이언트 버그(`LMStudioStreamError`)
6. 채점 코드가 non-string `vendor` 인자에 크래시하던 버그(`_lower_or_empty`)
7. 유니코드 대시 렌더링 차이로 grounding 매치가 실패하던 문제(`_normalize_dashes`)
8. `max_tool_rounds=1`이 스키마 위반 후 정당한 재시도 기회를 박탈하던 하네스 버그
9. `matched_snippet`이 미리보기일 뿐이라는 안내 누락(tiered_search 67%→100%)
10. 실 데이터에서만 재현되는 `gemma-4-12b-it`/LM Studio의 유니코드 손상(근본 원인
    미확정, 진행 중)

## 지금 상태 (숫자)

- 합성 스위트: 14개 태스크 중 12개 단일 실행 통과, pass^k(k=3) 대상 4개 태스크
  전부 통과
- 실 데이터 수동 점검: 1056개 세션 대상 실행에서 버그 1건 추가 발견(위 10번)
- 남은 실패 2건(`date_ranged_search`, `vendor_filtered_search`의 decoy 판단)은
  버그가 아니라 약한 모델의 한계로 판단, 픽스처 하나에 맞춘 튜닝은 하지 않음
  (overfitting 방지)

## 아직 안 끝난 것 / 다음 후보

- 유니코드 손상(10번)의 근본 원인 — 컨텍스트 규모 이분 탐색이 다음 단계
- 크로스 모델 비교(지금까지 결과는 전부 `gemma-4-12b-it` 하나에 대한 진술)
- 통계적 유의성 검정(k=3은 통계적 힘이 약함)
- 적대적/프롬프트 인젝션 테스트(전혀 안 함, 의도적으로 범위 밖)
- RAG(임베딩) 도입 여부 — 8단계에서 이번 라운드는 안 하기로 판단했지만, 결론이
  최종은 아님

## 왜 아직 별도 브랜치인가

위 목록에서 보듯 아직 결론이 안 난 질문(유니코드 손상 근본 원인, RAG 필요 여부,
크로스 모델 일반화 가능성)이 여러 개 남아 있습니다. `main`은 이미
[`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0)으로
안정 버전 릴리즈됐고, 이 실험적 작업이 섞이면 그 안정성 보장이 깨집니다.

## 관련 문서

- [GitHub 이슈 #27](https://github.com/ClarusIubar/takeout_handler/issues/27) — 전체
  로드맵과 하위 이슈(#28~#40)
- 브랜치 안의 `eval/README.md` — 14개 태스크 표, 픽스처 설계, 한계 섹션
- [Architecture](Architecture), [Development](Development)
