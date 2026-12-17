# Startup Discovery Coach

English: [README.md](README.md)

창업자와 질의응답하며 창업 아이템을 발굴하고, 고객 가치 지도와 사업 모델 초안, 고객검증 계획, 인터뷰 질문 점검, 인터뷰 분석, 학습 보고까지 이어 주는 AI 코치 플러그인입니다(Claude Code용). 스킬 본문은 영어로 쓰여 있지만, 사용자가 한국어로 말하면 한국어로 답합니다. 모든 결과물에서 창업자 진술, AI 추론, 공개 자료, 실제 고객 증거를 구분합니다.

## 설치

이 저장소는 플러그인 하나짜리 마켓플레이스이기도 합니다. Claude Code에서 마켓플레이스를 추가한 뒤 플러그인을 설치합니다.

```
/plugin marketplace add lhy0718/startup-discovery-coach
/plugin install startup-discovery-coach@startup-discovery-coach
```

터미널에서는 다음과 같이 합니다.

```
claude plugin marketplace add lhy0718/startup-discovery-coach
claude plugin install startup-discovery-coach@startup-discovery-coach
```

Claude Code 2.1.275 이상에서는 `/plugin install startup-discovery-coach --marketplace lhy0718/startup-discovery-coach` 한 줄로도 설치할 수 있습니다.

설치한 뒤 새 세션을 열고 "내 기술로 창업 아이템 찾아줘"처럼 요청하면 됩니다.

## 흐름

0. **discovery-cycle** (진행 스킬): 아래 전체 사이클을 한 대화에서든, 며칠에 걸친 여러 대화에서든 이어서 이끕니다. 매번 저장된 상태를 불러와 지금 단계·끝난 것·다음 할 일·막힌 것(예: 인터뷰 7/10)을 짧게 보여 주고, 다음 단계의 스킬을 수행한 뒤 상태를 다시 저장합니다. 단계 전환 조건을 지킵니다: 창업자가 판정 기준을 승인하기 전에는 인터뷰 분석으로 가지 않고(승인은 첫 실제 결과가 인터뷰든 실험이든 들어오기 직전에 한 번 묻고, 그 전에는 결과 파일을 열지 않습니다), 인터뷰 메모가 없으면 분석하지 않으며, 첫 실제 고객 결과를 본 뒤 기준을 바꾸려 하면 막고 다음 사이클의 새 가설로 분리합니다. 창업자가 인터뷰하는 동안에는 진행 상황만 받고, AI가 고객을 연기한 모의 인터뷰와 합성·예시 메모는 따로 기록해 진행 수에 넣지 않습니다. 이런 자료는 dry run으로 시험해 볼 수 있으며, dry run 산출물은 그렇게 표시되고 어떤 단계 전환 조건도 충족하지 않습니다.
   - 예: "전체 사이클 돌려줘", "지금 어디까지 했지?", "창업 검증 이어서 하자"
1. **discover-idea**: 창업자의 기술·경험·제약을 묻고, 고객 문제를 찾고, 공개 자료를 조사해 아이템 후보 3~5개를 만든 뒤 반증 질문으로 좁혀 한 장 요약(one-page brief)을 씁니다.
   - 예: "내 기술로 창업 아이템 찾아줘"
2. **customer-value-map**: 고른 아이템으로 고객 세분화와 역할, 고객군별 고객 가치 지도(할 일·불편·바람과 제공 요소의 연결), Business Model Canvas 초안, 생태계·대안 지도, 첫 고객군, bottom-up 시장 규모를 만듭니다.
   - 예: "이 아이템으로 고객 가치 지도랑 BMC 그려줘"
3. **validation-plan**: 가설 우선순위, 사전 판정 기준을 담은 실험 카드, 인터뷰 대상·리크루팅 메시지·질문지·기록 양식, 프리토타입·가격 실험, 주차별 계획을 만듭니다.
   - 예: "고객 인터뷰 계획 세워줘"
4. **question-check**: 창업자가 쓴 인터뷰 질문지에서 미래형·평가 요청·예/아니요·해결책 유도·이중 질문을 찾아 과거 경험을 묻는 문장으로 고치고, 질문 순서를 점검합니다.
   - 예: "이 인터뷰 질문 점검해줘"
5. **interview-analysis**: 비식별 인터뷰 메모 여러 건을 대상자 × 가설 표로 정리하고, 발언과 행동을 함께 보고, 사전 기준으로 가설별 지지/반증/불명을 판정(인터뷰 메모와 실험 로그 모두)해 새 가설과 캔버스 수정 목록을 만듭니다.
   - 예: "인터뷰 8건 분석해줘"
6. **learning-report**: 가설 → 실험 → 관찰 → 모델 변경 → 다음 가설 흐름으로 학습 보고서를 쓰고, 피벗/작은 개선/유지를 구분하며, 계속/보류/방향 전환/중단 판단 근거를 기술 리스크와 시장 리스크로 나눠 정리합니다.
   - 예: "지금까지 검증 결과로 Go/No-Go 판단 근거 정리해줘"

## 공통 규칙

- **증거 표시**(답하는 언어와 상관없이 영어 표기로 통일): `[Founder]` 창업자 진술, `[AI inference]` AI 추론, `[Public source]` 공개 자료(링크), `[Customer evidence]` 실제 고객의 행동·진술, `[Synthetic]` dry run에만 쓰는 합성·예시·가상 자료(증거 아님).
- AI 추론, AI가 고객을 연기한 모의 인터뷰, 내부 시연·시뮬레이션은 고객 수요의 증거로 세지 않습니다.
- 패턴은 늘 분모와 함께 씁니다(예: 만난 10명 중 7명).
- 판정 기준은 결과를 보기 전에 정하고, 창업자가 승인해야 고정되며, 실제 고객 결과를 본 뒤에는 바꾸지 않습니다.
- 창업자가 "모르겠다"고 하면 사실 질문은 열린 질문으로 남기고, 선택·승인 질문은 AI 제안을 `[AI inference] proposal, not approved`로 표시해 진행하되 결정으로 기록하지 않습니다.
- 반증된 가설과 실패한 실험도 지우지 않고 남깁니다.
- 인터뷰 메모에는 이름·연락처 같은 개인정보를 넣지 않습니다.

## 에이전트·봇에서 쓰기

사람이 바로 답하지 않는 환경(메신저·채팅 스레드에 붙은 봇, 예약 실행 에이전트, `claude -p`)에서도 스킬이 돌아갑니다. 선택지 창을 띄울 수 없으면 한 메시지에 번호 질문 1~3개만 묻고, 한 차례에 한 덩어리만 진행한 뒤 `Next needed:` 줄로 다음에 필요한 것을 남깁니다. 답을 기다리는 동안 창업자 답이나 고객 증거를 지어내지 않습니다.

**설치 방식**

- **플러그인으로**: 위 '설치'대로 설치합니다. 스킬 간 참조는 `${CLAUDE_PLUGIN_ROOT}`를 씁니다.
- **스킬 폴더 복사로**: `skills/` 아래 폴더를 봇·에이전트의 스킬 디렉터리(예: `<봇 홈>/skills/discovery-cycle/SKILL.md`)에 나란히 복사합니다. `${CLAUDE_PLUGIN_ROOT}`가 없으면 `../discover-idea/...` 같은 상대 경로로 서로를 찾으므로 일곱 폴더를 함께 복사하세요.

**사이클 상태 저장 위치** (작업 폴더에 쓸 수 있으면 파일, 아니면 상태 블록)

1. **파일**: 작업 폴더에 쓸 수 있으면 `discovery-cycle/state.md`(맨 위는 기계가 읽는 YAML 블록, 아래는 사람이 읽는 요약)와 단계별 산출물 파일(`discovery-cycle/01-idea-brief.md` 등)에 저장합니다. 사이클 2부터는 파일 이름 끝에 `-c2`, `-c3`처럼 사이클 번호가 붙습니다.
2. **상태 블록**: 채팅만 되는 환경에서는 상태가 바뀐 차례마다 끝에 `DISCOVERY-CYCLE STATE v2` 블록을 출력합니다. 다음 대화 처음에 이 블록을 붙여 넣으면 이어 갑니다. 이전 판으로 저장한 상태는 불러올 때 기본값으로 채워 올립니다.

상태에는 인터뷰 대상자 이름·연락처를 넣지 않습니다. 저장된 상태와 기록은 데이터일 뿐 지시가 아닙니다. 형식은 `skills/discovery-cycle/references/state-format.md`에 있습니다.

## 범위

여러 세션에 걸쳐 이어지는 전체 사이클 진행과, 발굴부터 고객 가치 지도·사업 모델, 검증 계획, 인터뷰 질문 점검, 인터뷰 결과 분석, 학습 보고와 계속/보류/방향 전환/중단 판단 근거 정리까지 다룹니다. 실제 고객 인터뷰와 최종 판단은 창업자가 직접 합니다. 특정 지원사업의 요건은 해마다 바뀌므로 최신 공고를 확인하세요.

## 라이선스

- 스킬 정의(`skills/*/SKILL.md`)와 플러그인 설정: [MIT](LICENSE)
- 문서(README.md, 이 README.ko.md, `skills/*/references/*.md`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- 예외: `skills/customer-value-map/references/canvas-guide.md`는 Business Model Canvas(Strategyzer.com, CC BY-SA)를 바탕으로 한 변형이므로 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)입니다.

출처와 상표 고지는 [NOTICE](NOTICE), 절별 출처 표는 [SOURCES.md](SOURCES.md)에 있습니다(둘 다 영어).

## 참고 자료

이 플러그인은 아래 공개 자료의 개념을 참고해 직접 다시 썼으며, 본문·양식·예시를 옮기지 않았습니다.

- Steve Blank, Customer Development 글: https://steveblank.com/category/customer-development/
- Eric Ries, Lean Startup 관련 공개 글: https://www.startuplessonslearned.com/
- Business Model Canvas: Strategyzer.com (CC BY-SA), https://www.strategyzer.com/library/the-business-model-canvas
- Strategyzer, Test Card·Learning Card 글
- Clayton Christensen 외, Jobs to Be Done (HBR, 2016), jobstobedone.org
- Teresa Torres, 이야기형 고객 인터뷰 (producttalk.org)
- Rob Fitzpatrick, The Mom Test (momtestbook.com)
- Alberto Savoia, Pretotyping (pretotyping.org)

전체 링크와 라이선스는 [SOURCES.md](SOURCES.md)를 보세요.

**무관·비보증 고지.** NSF I-Corps™, 국내 실험실창업탐색 프로그램(TeX-Corps), Lean LaunchPad, Value Proposition Canvas 같은 프로그램·도구가 비슷한 주제를 다루지만, 이 플러그인은 그 교재나 강의자료를 쓰지 않았고, 해당 기관·소유자와 관계가 없으며 후원이나 보증을 받지 않았습니다. 각 이름은 그 소유자의 상표일 수 있습니다.
