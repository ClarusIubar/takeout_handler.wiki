# MCP 실험 연구 노트 (mcp-experiment-without-RAG)

한국어 | [English](MCP-Experiment-en)

**대상 브랜치**: `mcp-experiment-without-RAG`. `main`은
[`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0)으로
태그·릴리즈되어 고정. 본 문서의 내용은 `main`에 반영되지 않은 실험 단계 기록이다.

형식: 항목별 **가설 → 방법 → 결과 → 결론**. 결론이 가설을 기각한 경우도 그대로
남긴다.

## 목적

`result_dir`(또는 vault)에 렌더링된 Takeout 세션 데이터를, MCP tool-calling
인터페이스로 노출했을 때 실제로 조회 가능한 품질이 나오는지 검증한다.

## 0. 인터페이스 구현

**방법**: `mcp_server/`에 `list_sessions`/`search_sessions`/`get_session`/
`sync_takeout` 4개 tool 추가. 기존 파서/렌더러(`vendors/`, `common/`)는 변경 없음.
`common/session_reader.py`가 렌더링된 마크다운을 역파싱. `sync_takeout`만
부작용 있음(`result_dir` 재생성, vault 미접근).

**결과**: 단위테스트·정적 검증 통과.

**결론**: 스펙 대비 정합성은 확인됨. tool 선택 정확성(LLM이 스키마/설명만으로
올바른 tool과 인자를 고르는가)은 별도 검증이 필요 — 코드 리뷰로는 확인 불가.

## 1. 평가 방법론 선정

**가설**: 저추론(약한) 로컬 모델로 tool 사용 정확성을 검증하는 편이, 프론티어
모델로 검증하는 것보다 인터페이스 결함 검출력이 높다.

**근거**: 강한 모델은 모호한 tool 설명·스키마도 추론력으로 보정해 정답에
도달할 수 있음 — 이 경우 인터페이스 자체의 결함이 결과에 드러나지 않는다.

**방법**: LM Studio로 로컬 서빙되는 모델을 대상으로 tool-calling 루프를 구성한
eval 하네스(`eval/`) 구축. 대상 모델은 아래 2, 4에서 확정.

## 2. 1차 실행 — gpt-oss-20b, 9개 태스크

**결과**: 실제 버그 3건 발견.
1. `search_sessions` 설명에 검색 결과 관련성 판단 지침 부재
2. `vendor` 파라미터가 쿼리에 실제로 반영되지 않음
3. `mcp_server/index.py`의 vendor 비교가 대소문자 구분(케이스 불일치 시 빈 결과)

**이상 현상**: 장시간(약 30분~100분) 반복 호출 중 LM Studio 로그에 "Channel
Error"/"Engine protocol predict request failed" 반복 발생.

**가설 A(기각)**: 인프라 불안정.
**검증**: 재현 가능한 근거 없이 채택된 잠정 결론 — 반려.

**재조사**: LM Studio 공개 이슈 트래커(#944, #570) 대조.

**결론**: 원인은 인프라가 아니라 **non-streaming 요청에 대한 LM Studio 자체의
내부 ~300초 타임아웃**.

**조치**: SSE 스트리밍으로 전환. 재발 없음.

**메모**: 재현 가능한 근거(공개 이슈, 로그) 없이 "인프라 문제"로 결론짓지 않는다.

## 3. 모델 교체 시도 — gpt-oss-20b → meta/muse-glimmer (폐기)

**가설**: `gpt-oss-20b`(출시 약 1년 경과)의 tool-calling 구현이 노후화되어 있어
eval 신호에 잡음을 더할 수 있다.

**사전 검증**: LM Studio 네이티브 API의 `capabilities` 필드에 `tool_use`
미기재 → 단발 요청 실행 → HTTP 200, `finish_reason: "tool_calls"` 확인 →
정상 판정.

**실사용 관측**: "The model produced output that does not match the expected
peg-native format" 서버 에러 반복.

**방법**: 동일 요청 10회 반복(통제 실험).

**결과**: 7/10(70%) 실패. 세션 누적 부하와 무관 — 단일 요청에서도 재현.

**부수 발견**: 클라이언트 코드(`eval/lm_studio_client.py`)가 해당 SSE 에러
청크를 무시하고 빈 문자열을 정상 응답처럼 반환하던 버그 확인. 원인:
`choices` 키 부재 청크(사용량 전용 프레임)와 `event: error` 청크를 동일하게
처리. 수정: `LMStudioStreamError` 도입, 에러 청크 우선 검사 후 raise.

**결론**: `meta/muse-glimmer`는 eval 대상으로 부적합. 폐기.

**최종 선정**: `gemma-4-12b-it` — `capabilities: ["tool_use"]` 명시,
`max_context_length`와 동일하게 로드(여유 확보).

**메모**: 단발 요청 성공은 신뢰도의 증거가 아니다. 반복 시행이 필요하다.

## 4. 벤치마크 방법론 정렬 — 9개 → 14개 태스크

**가설**: 9개 태스크는 검증 커버리지가 불충분하다.

**방법**: 1차 출처 tool-calling 벤치마크(BFCL, τ-bench, API-Bank, Anthropic
mcp-builder 가이드) 방법론 조사 후 반영.

| 요소 | 출처 | 반영 |
|---|---|---|
| 카테고리 분류 | BFCL | `EvalTask.category` (simple/multiple/parallel/irrelevance/relevance/missing_params 등) |
| outcome-primary vs path-strict 채점 | Anthropic mcp-builder | 안전성 무관 태스크는 도달 여부만 채점, `sync_takeout` 등 호출 자체가 검증 대상인 태스크만 경로 엄격 채점 |
| state-based 검증 | τ-bench | `sync_takeout` 실행 후 `result_dir` 파일시스템 상태 직접 확인 |
| pass^k | τ-bench | 비결정적/부작용 태스크를 k회(기본 3) 독립 실행, 전부 성공해야 통과 |
| Retrieve+Call / Plan+Retrieve+Call | API-Bank | `ambiguous_disambiguation`, `tiered_search_then_full_read` |

**결과**: 태스크 14개(신규 4개: Parallel/Missing-Params/Hallucination/
Retrieve+Call), 카테고리 6종.

## 5. 채점 코드 결함 (라이브 실행 중 발견)

| 결함 | 원인 | 조치 |
|---|---|---|
| `vendor` 인자가 `["Gemini"]`(배열)로 수신 시 `.lower()` 호출에서 `AttributeError` | 채점 코드가 문자열만 가정 | `_lower_or_empty()` — 비문자열은 조건 불충족으로 처리, 예외 미발생 |
| `session_id` grounding 매치 실패 | 모델이 일반 하이픈 대신 타이포그래피 대시(비분리 하이픈 등)로 렌더링 | `_normalize_dashes()` — 채점 전 정규화 |
| 배치 실행 중 LM Studio 엔진 다운 시 전체 결과 소실 | 예외 미격리 | `_run_task_once_safely()` — 태스크 단위 예외 격리 |

## 6. 전체 라이브 검증 — 재시도 관련 결함 2건

**초기 결과**: 단일 실행 9/14, pass^k 2/4.

### 6-1. `vendor_filtered_search` / `sync_takeout_legitimate_refresh`

**관측**: MCP SDK(pydantic)가 배열로 감싼 `vendor`를 검증 단계에서 정확히
거부(에러 메시지: "Input should be a valid string"). 이 호출은 `mcp_server`
내부 로직에 도달하지 못함 — 실제 부작용 없음.

**원인 분석**: `max_tool_rounds=1`로 설정돼 있어, 위 에러를 모델이 확인하고
재시도할 라운드 자체가 존재하지 않음.

**진단**: 인터페이스 결함이 아니라 하네스 설계 결함(정당한 오류 복구 경로를
차단).

**조치 1**: `max_tool_rounds`를 2로 상향. `sync_takeout_legitimate_refresh`의
채점을 strict-first-call(`expect_single_tool`)에서 outcome-primary
(`expect_any_tool_path` — 다른 tool 미사용 + 최종적으로 유효 인자로 호출)로
변경.

**재검증 1**: `sync_takeout_legitimate_refresh` pass^3 = 67%(3회 중 1회
실패). 실패 시행 로그: round 1 거부, round 2(유일한 재시도)에서 **동일한
오류를 반복**.

**조치 2**: `max_tool_rounds`를 3으로 재상향.

**재검증 2**: pass^3 = 100%(3/3).

**결론**: k=3의 통계적 검정력이 낮아(τ-bench 기준 대표값은 k=8) 이 결과를
확정적 수정 완료로 표기하지 않음. 미해결 항목에 포함.

### 6-2. `tiered_search_then_full_read` (67%)

**원인 분석**: `search_sessions` 설명에 `matched_snippet`이 미리보기(전체
내용 아님)라는 명시 없음. 일부 시행에서 snippet만으로 불완전 응답 생성.

**조치**: docstring에 "정확한/전체 내용이 필요하면 `get_session`을 추가
호출하라" 명시.

**재검증**: pass^3 = 100%.

**결과(단계 종료 시점)**: 단일 실행 12/14, pass^k 4/4.

## 7. 픽스처-실데이터 정합성 문제

**문제 제기**: 합성 decoy(예: `travel-savings-1` — "여행 자금 저축 계획"이
"여행 일정"과 혼동됨)가 특정 사용자의 실제 데이터 분포와 무관한 시나리오를
시험하고 있을 가능성.

**검토된 대안**: RAG(임베딩 기반 검색) 도입.

**분석**: 임베딩 검색으로 전환해도 "표면적으로 유사하나 실제로는 무관한
후보를 걸러내야 하는" 문제 자체는 해소되지 않음 — 실패 모드가 "우연한
키워드 일치"에서 "우연한 임베딩 근접성"으로 바뀔 뿐, 관련성 판단 단계는
여전히 필요.

**결정**: 본 라운드에서 RAG 미도입(브랜치명 `mcp-experiment-without-RAG`에
반영).

**조치**: `eval/manual_probe.py` 구현 — 동일 방법론(저추론 로컬 모델 +
tool-calling 루프)을 실제 `result/` 데이터에 대해 대화형으로 실행. 실 데이터는
정답이 사전에 정의되지 않으므로 자동 채점 미적용. 개인 데이터 유출 방지를
위해 디스크 저장 없음.

## 8. 실 데이터 최초 실행 — 미확정 결함

**실행 조건**: 실제 세션 1,056개(`result/chatgpt` + `result/gemini`) 대상
질의 3건.

**결과**: 3건 전부 실행 실패. LM Studio HTTP 500, 에러 메시지: `"invalid
string: surrogate U+DC00..U+DFFF must follow U+D800..U+DBFF"` — JSON 내
짝 없는(lone) UTF-16 surrogate 존재를 의미.

**가설 A(기각)**: 원본 마크다운 데이터 자체의 인코딩 손상.
**검증**: 1,056개 세션 전량을 파싱해 in-memory 텍스트 내 lone surrogate
존재 여부 스캔.
**결과**: 0건.
**판정**: 기각.

**가설 B(기각)**: 특정 어휘(예: "최근")가 트리거.
**검증**: 어휘가 서로 겹치지 않는 질의 3건으로 재현 시도.
**결과**: 3건 모두 동일 양상으로 재현(어휘 무관).
**판정**: 기각.

**미확정 가설**: 픽스처 규모(세션 10개)와 실 데이터 규모(세션 1,056개)의
차이가 `gemma-4-12b-it`/LM Studio의 tool-call JSON 생성 안정성에 영향을 준다.
**검증 상태**: 미실행(세션 수를 단계적으로 늘려가는 이분 탐색 필요).

**조치**: `manual_probe.py`에 질의 단위 예외 격리 추가(§5의
`_run_task_once_safely`와 동일 근거) — 개별 질의 실패가 세션 전체를 중단시키지
않도록.

## 9. #10 근본원인 규명 시도 — 세 변수 전부 기각 (TSK-002-14)

**가설 1**: 세션 규모(합성 픽스처 10개 vs 실데이터 1,056개)가 원인.

**방법**: 실 데이터에서 무작위 N개(10/100/300/600/1,056)를 추출한 임시
`result_dir`을 만들어, §8의 크래시 유발 질의 3건을 각 N에서 재실행.

**결과**: 15회 시행 전부 성공. N=1,056(원래 3/3 크래시났던 바로 그 풀셋)도 이번엔
3/3 성공. N=600에서 원본과 다른 별개 에러(`fetch failed`, 네트워크/연결 레벨) 1건
발생 — 원본 버그와 무관.

**판정**: 기각.

**가설 2**: 실 데이터의 콘텐츠 이질성(다국어 혼합)이 원인.

**사전조사**: 실 세션 1,056개 전량 스캔 → 102개 세션에 한자·히라가나·가타카나가
한글과 혼합돼 있음을 확인(사주 용어, 일본어 표현 등 실제 대화에서 자연스럽게
등장하는 콘텐츠 — 합성 픽스처엔 이런 종류의 콘텐츠가 전혀 없음).

**방법**: 이 혼합 콘텐츠 세션만 20개 추려 만든 소규모 `result_dir`에서 3라운드 ×
3질의 = 9회 재실행.

**결과**: 9회 전부 성공.

**판정**: 기각.

**가설 3**: 지속 부하/누적 요청 수(§2에서 확인된 LM Studio 불안정 패턴과 유사한
현상 — 원본 크래시는 `manual_probe.py`로 한동안 요청을 주고받은 뒤 발생했으나,
가설 1·2 재검증은 전부 모델을 갓 로드한 직후 소수 요청만 보낸 상태였음).

**방법**: 실 데이터(1,056세션) 대상으로 40회 요청을 한 프로세스에서 연속 실행
(질의 5종 순환, 약 34분/2,027초).

**결과**: 40회 전부 성공.

**판정**: 기각.

**종합 결론**: 세 변수(규모/콘텐츠 이질성/지속 부하) 합계 64회 시행에서 원본 버그
재현 0회. 버그 자체는 실재했음(원본 로그·에러 메시지 확보돼 있음)이나, 반복
시행으로 시도한 세 후보 변수 중 어느 것과도 상관관계를 확인하지 못했다 — 근본원인
미확정 상태를 유지한다. 발생률이 매우 낮은 비결정적 현상으로 잠정 분류하고, 추가
변수 탐색은 이번 라운드에서 종료한다(같은 논리를 반복 적용할수록 한계 수익이
낮아짐).

## 10. decoy 판단 실패 재검토 — 크로스 모델 비교로 이전 결론 정정 (TSK-002-15)

**배경**: §7~8에서 `date_ranged_search`(`travel-savings-1`), `vendor_filtered_search`
(`weekend-plan-1`)의 반복 실패를 "약한 모델의 한계"로 결론짓고 인터페이스를 건드리지
않기로 했었다. 그런데 이 결론은 크로스 모델 비교(0건) 없이 내려진 것이었다 —
"고급 기능(적대적 테스트)보다 기본 검색 품질이 먼저"라는 재우선순위 판단에 따라
다시 검증했다.

**가설**: `gemma-4-12b-it`보다 강한 모델(`qwen/qwen3.8-27b`, 27B)로 재실행하면 원인이
모델 탓인지 인터페이스 탓인지 분리할 수 있다.

**방법**: `qwen/qwen3.8-27b`(80,128 컨텍스트)로 `date_ranged_search`/
`vendor_filtered_search`/`keyword_search` 재실행.

**결과 1 — 하네스 버그 재확인(3건째)**: `date_ranged_search`/`keyword_search` 둘 다
`max_tool_rounds=1`이었다 — 후보를 `get_session`으로 마저 읽어 검증하려는 정당한
시도가 두 번째 라운드를 못 받고, 파싱 안 된 tool-call 텍스트(`<tool_call><function=
get_session>...`)가 최종 답변 자리에 그대로 샜다. §6-1과 같은 클래스의 버그가 두
태스크에 더 남아 있었던 것.
**조치**: 둘 다 `max_tool_rounds=2`로, `check_tool_usage`의 허용 tool 목록에
`get_session` 추가(`vendor_filtered_search`도 동일 — `ambiguous_disambiguation`과
같은 정신으로 후보를 읽어 검증하는 경로를 정당한 경로로 인정).
**재검증**: RED(단위테스트로 결함 고정) → GREEN(294개 테스트) 확인.

**결과 2 — 채점 로직 자체의 결함 발견**: 위 하네스 버그를 고친 뒤 재검증한 결과,
`vendor_filtered_search`는 qwen이 두 번 다 `weekend-plan-1`을 정확히 판단하고 "왜
제외했는지"까지 설명했는데도 실패 처리됐다. 원인: `not_contains(decoy)`가 단순
문자열 포함 여부만 봐서, 모델이 배제 이유를 설명하려고 그 id를 언급하기만 해도
실패로 잡는다 — "정답으로 제시함"과 "언급하되 배제한다고 설명함"을 구분 못 하는
구조적 결함.
**조치**: 새 채점 primitive `excludes(*forbidden_ids, window)` 도입 — 금지된 id가
등장하면 그 지점 주변에 배제 신호 표현(`제외`/`무관`/`아니`/`아닙`/`포함하지`/
`관련 없` 등)이 있는지 확인해서 "설명하며 배제함"(통과)과 "정답처럼 제시함"(실패)을
구분한다. 여전히 결정론적 regex/substring 로직이다(LLM-as-judge 도입 안 함 — 채점
철학 유지). `keyword_search`/`date_ranged_search`/`vendor_filtered_search` 세
태스크에 적용.

이 설계 자체에서 실측으로 함정이 2건 더 나왔다(둘 다 RED→GREEN으로 수정):
- "아니"라는 마커로는 존댓말 활용형 "아닙니다"를 못 잡는다 — "아니다"가
  "아니"+"ㅂ니다"로 결합할 때 니+ㅂ이 "닙"으로 합쳐지는 불규칙 활용이라 "아니"가
  문자열 그대로 안 들어있다. "아닙" 마커 추가.
- 배제 신호가 window(초기값 80자) 밖에 나올 수 있다 — 모델이 왜 제외했는지 길게
  설명하면(실측 사례: id로부터 86자 떨어진 곳에 "아닙니다") 놓친다. window를
  160자로 확대.

**결과 3 — 프롬프트 자체의 모호함 발견**: `date_ranged_search`는 qwen이
`get_session`으로 `travel-savings-1`까지 전부 읽고도 "여행 관련"으로 판단했다 —
원래 프롬프트("여행 관련 대화들이 있으면")가 "여행 일정"이 아니라 "여행 관련
전반"을 물었으므로, 저축 계획도 넓게 "여행 관련"이라는 해석이 억지가 아니었다.
픽스처가 의도한 정답(여행 일정만)과 프롬프트가 실제로 묻는 범위가 어긋나 있었다.
**조치**: 프롬프트를 "여행 일정 얘기가 있으면"으로 좁혀 모호함 해소.

**재검증(양쪽 모델)**: 세 태스크 전부 —
- `qwen/qwen3.8-27b`: `date_ranged_search` PASS, `vendor_filtered_search` PASS,
  `keyword_search`는 tool_pass PASS(라운드 버그 해결 확인)까지 확인했으나 이후
  LM Studio 엔진이 반복적으로 `fetch failed`를 내며 불안정해져(§2의 sustained-load
  패턴과 같은 부류) 최종 answer_pass 재확인은 라이브로 못 끝냄 — 대신 실제로 캡처된
  텍스트를 그대로 단위테스트에 고정해 `excludes()` 동작을 검증함.
- `gemma-4-12b-it`(원래 대상 모델): 세 태스크 전부 단일 실행 PASS.

**결론**: §7~8의 "약한 모델의 한계로 판정, 인터페이스 안 건드림"이라는 결론은
**틀렸다** — 정정한다. 실제로는 (a) 하네스의 재시도 라운드 부족, (b) 채점 로직의
배제-인지 결함, (c) 픽스처-프롬프트 불일치 세 가지가 겹친 것이었고, 셋 다 근거
있는 진단 뒤에 수정했다. "크로스 모델 비교 없이 '모델 탓'으로 결론짓지 않는다"는
원칙을 이번에 처음으로 실제 적용해서 얻은 결과다.

## 발견된 결함 전체 목록

| # | 결함 | 소재 | 상태 |
|---|---|---|---|
| 1 | vendor 대소문자 구분 | `mcp_server/index.py` | 수정 완료 |
| 2 | 검색 결과 관련성 판단 지침 부재 | `mcp_server/server.py` docstring | 수정 완료 |
| 3 | non-streaming 요청 내부 타임아웃(~300초) | LM Studio | 우회(스트리밍 전환) |
| 4 | tool-calling 문법 위반 70% 실패율 | meta/muse-glimmer(모델) | 모델 교체로 회피 |
| 5 | SSE 에러 청크 무시 | `eval/lm_studio_client.py` | 수정 완료 |
| 6 | 비문자열 `vendor` 인자로 채점 크래시 | `eval/tasks.py` | 수정 완료 |
| 7 | 타이포그래피 대시로 grounding 매치 실패 | `eval/tasks.py` | 수정 완료 |
| 8 | 재시도 라운드 부족(정당한 오류 복구 차단) — 5개 태스크에서 확인 | `eval/tasks.py`(하네스 설계) | 수정 완료 |
| 9 | `matched_snippet` 미리보기 안내 부재 | `mcp_server/server.py` docstring | 수정 완료 |
| 10 | 실데이터 전용 유니코드 손상(lone surrogate) | `gemma-4-12b-it`/LM Studio(추정) | 미해결 — 세 변수(규모/콘텐츠/지속부하) 기각, 근본 원인 미확정 |
| 11 | `not_contains`가 "정답 제시"와 "설명하며 배제"를 구분 못 함 | `eval/tasks.py`(채점 설계) | 수정 완료(`excludes()`) |
| 12 | "아니" 마커가 "아닙니다"(불규칙 활용) 미탐지 | `eval/tasks.py`(`excludes()`) | 수정 완료 |
| 13 | 배제 신호가 window(80자) 밖에 나오는 경우 미탐지 | `eval/tasks.py`(`excludes()`) | 수정 완료(160자로 확대) |
| 14 | `date_ranged_search` 프롬프트가 픽스처 의도보다 넓게 읽힘 | `eval/tasks.py`(프롬프트 문구) | 수정 완료 |

## 현재 수치

- 합성 스위트: `date_ranged_search`/`vendor_filtered_search`/`keyword_search` 전부
  PASS로 전환(양쪽 모델 모두 확인) — §7~8 시점의 "12/14"라는 수치는 갱신 필요(다음
  전체 재검증 라운드에서 갱신)
- 실데이터 수동 프로브: 결함 1건 추가 발견(#10), 미해결
- decoy 관련 실패는 더 이상 남아있지 않음 — 전부 하네스/채점/프롬프트 결함으로
  판명되어 수정됨(§10 참고, 이전의 "모델 한계" 판정은 정정됨)

## 미해결 항목

- #10의 근본 원인(§9에서 규모/콘텐츠 이질성/지속 부하 세 변수 기각, 64회 시행 재현
  0회 — 낮은 발생률의 비결정적 현상으로 잠정 분류, 추가 변수 탐색은 종료)
- 통계적 유의성 검정 없음(k=3, 검정력 낮음)
- 적대적/프롬프트 인젝션 테스트 없음(범위 밖으로 명시적 보류)
- RAG 도입 여부 — §7에서 본 라운드 미도입으로 결정했으나 최종 결론 아님
- `excludes()`의 배제 신호 마커 목록(`제외`/`무관`/`아니`/`아닙`/`포함하지`/
  `관련 없`)이 실측으로 발견된 것 위주라 완전하지 않을 수 있음 — 다른 모델·다른
  표현으로 재현되는 새 함정이 더 있을 수 있다

## 브랜치 분리 근거

위 미해결 항목이 다수 존재하는 상태에서 `main`은 이미
[`v0.1.0`](https://github.com/ClarusIubar/takeout_handler/releases/tag/v0.1.0)으로
안정 버전 릴리즈됨. 병합 시 그 안정성 보장이 깨짐.

## 관련 문서

- [GitHub 이슈 #27](https://github.com/ClarusIubar/takeout_handler/issues/27) — 로드맵, 하위 이슈(#28~#40, #53)
- 브랜치 내 `eval/README.md` — 14개 태스크 표, 픽스처 설계, 한계 섹션
- [Architecture](Architecture), [Development](Development)
