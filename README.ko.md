# Startup Discovery Coach

English: [README.md](README.md)

질문과 조사로 창업 아이템을 찾고, 고객 가치 지도와 사업 모델 초안, 검증 계획, 시험, 분석, 학습 보고까지 이어 주는 AI 코치 스킬 모음입니다. 고객 인터뷰는 아이템을 시험하는 방법 가운데 하나이며 필수가 아닙니다. 스킬 본문은 영어로 쓰여 있지만, 사용자가 한국어로 말하면 한국어로 답합니다. 스킬은 평범한 `SKILL.md` 파일이라 Claude Code에는 플러그인으로 설치하고, 다른 에이전트는 같은 파일을 스킬 폴더에서 읽으며, 채팅만 되는 AI에는 짧은 판을 붙여 넣어 쓸 수 있습니다. 모든 결과물에서 창업자 진술, AI 추론, 공개 자료, 실제 고객 증거를 구분합니다.

## 설치

쓰는 AI에 맞춰 고릅니다. 어느 방법이든 `skills/`의 같은 파일을 씁니다.

| 쓰는 AI | 방법 | 쓸 수 있는 범위 |
|---|---|---|
| Claude Code | 플러그인 (A) | 전체 |
| Codex, Antigravity, Cursor, GitHub Copilot, OpenCode | 스킬 폴더 복사 (B) | 그 에이전트의 도구가 허용하는 전부 |
| Gemini 웹 | 스킬 폴더 올리기 (C) | 스킬 하나씩. 시험하지 않음 |
| 스킬이나 파일을 못 읽는 채팅(예: 무료 ChatGPT) | 글 하나 붙여 넣기 (D) | 짧은 세션 한 번. 전체 사이클은 안 됨 |

### A. Claude Code

이 저장소는 플러그인 하나짜리 마켓플레이스이기도 합니다. 마켓플레이스를 추가한 뒤 플러그인을 설치합니다.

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

### B. `.agents/skills/`를 읽는 에이전트

[Codex](https://learn.chatgpt.com/docs/build-skills), [Antigravity](https://antigravity.google/docs/skills.md), [GitHub Copilot](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills), [OpenCode](https://opencode.ai/docs/skills/)의 공식 문서에 이 폴더가 나와 있고, Cursor도 이 폴더를 읽습니다. 작업할 폴더에서 다음과 같이 합니다.

```
git clone https://github.com/lhy0718/startup-discovery-coach.git
mkdir -p .agents/skills
cp -R startup-discovery-coach/skills/. .agents/skills/
```

스킬끼리 서로의 파일을 읽으므로 일곱 폴더를 나란히 모두 복사하세요. git이 없으면 GitHub에서 저장소를 zip으로 내려받아 `skills/` 안의 폴더를 복사하면 됩니다.

`npx skills add lhy0718/startup-discovery-coach`(Vercel Labs가 만든 외부 설치 도구)로도 될 것으로 보이지만 여기서 시험하지 않았습니다. 이 도구는 기본으로 사용 정보를 보내므로, 끄려면 명령 앞에 `DISABLE_TELEMETRY=1`을 붙이세요(보안 점검 조회도 함께 꺼집니다).

### C. Gemini 웹

[Gemini 도움말](https://support.google.com/gemini/answer/17094296)은 맨 위에 `SKILL.md`가 있는 폴더나 zip을 올리는 방법을 안내합니다. 그래서 `skills/` 안의 폴더를 하나씩 올려야 하며, `discover-idea`와 `validation-plan`부터 올리면 됩니다. 이렇게 올린 스킬은 서로의 파일을 읽지 못할 수 있습니다. 무료 계정에서도 올릴 수 있는지는 확인하지 못했습니다.

### D. 스킬을 못 읽는 채팅

[chat/short-session.md](chat/short-session.md)의 글 전체를 새 채팅에 붙여 넣거나 파일로 올리고, 아이디어를 한 줄로 덧붙입니다. 글은 영어지만 한국어로 말하면 한국어로 답합니다. 짧은 세션 한 번을 다룹니다: 아이디어에 대한 질문, 사람들이 이미 그 일에 돈을 쓰는지, 아이디어가 틀릴 수 있는 이유 세 가지, 실험 카드 한 장, 다음에 이어 갈 메모. 전체 사이클에는 스킬을 읽는 AI가 필요합니다.

### 시작하기

새 세션을 열고 "내 기술로 창업 아이템 찾아줘"처럼 요청합니다. 시간이 짧으면 시간과 원하는 결과를 함께 말하세요. 예: "45분 있고 아이디어가 하나 있어. 질문은 다섯 개까지만 하고, 사람들이 이미 돈을 쓰는 제품을 다섯 개까지 찾고, 틀릴 수 있는 이유 세 가지를 말한 다음 실험 카드 한 장을 만들어 줘."

### 시험한 것과 AI에 따라 달라지는 것

2026-12-27에 꾸며낸 창업자로 첫 질문부터 실험 카드 한 장까지 한국어로 시험했습니다: Claude Code 2.1.358(Sonnet 5.6), Codex CLI 0.180.0, Antigravity CLI 1.6.4, 도구가 없는 모델에 글을 붙여 넣은 경우. 시험하지 않은 것: Cursor, GitHub Copilot, OpenCode, Gemini 웹, ChatGPT 웹.

| AI가 못 하는 것 | 잃는 것 |
|---|---|
| 웹 검색과 페이지 열기 | 제품과 가격 조사. 코치가 검색어를 주면 직접 찾아 붙여 넣습니다 |
| 파일 저장 | 저장된 상태, 카드, 방법 기록. 다음 대화에 붙여 넣을 상태 블록을 대신 보여 줍니다 |
| 선택지 창 | 편의뿐입니다. 선택지는 번호 목록으로 나옵니다 |
| 스킬 폴더 읽기 | 전체 사이클. 짧은 세션(D)만 쓸 수 있습니다 |

## 흐름

경험 또는 시장 → 문제 → 조사 → 후보와 반증 → 고객 가치 지도 → 계획 → 시험 → 분석 → 보고 → 창업자의 결정

**출발점 네 가지.** (a) 창업자의 경험과 기술, (b) 이미 돈을 버는 제품, (c) 사람들이 이미 돈을 주고 맡기는 일, (d) 공개된 불만. 기본은 (a)에서 문제를 찾고 나머지로 이미 돈이 오가는지 확인하는 것입니다. 시장에서만 출발해도 되며, 그때는 창업자와 맞는지를 먼저 확인합니다. 조사할 때마다 범위·통과 기준·멈출 기준을 결과를 보기 전에 정하고, 통과한 후보가 없는 것도 올바른 결과로 봅니다.

**시험 방법 다섯 가지.** 이미 쓰는 돈, 검색량, 가격이 보이는 소개 페이지, 실제 판매나 시범 운영, 인터뷰. 가설마다 방법을 정합니다. 인터뷰를 원하지 않으면 인터뷰 없이 전체 사이클을 마칠 수 있고, 다시 권하지 않습니다.

**방법 기록.** 조사나 시험이 끝날 때마다 무엇을 해 봤는지, 몇 개를 보고 몇 개가 통과했는지, 나머지가 떨어진 까닭, 들인 노력, 다음에 바꿀 점을 남깁니다. 다음 방법을 권하기 전에 이 기록을 먼저 읽습니다.

### 스킬

0. **discovery-cycle** (진행 스킬): 아래 전체 사이클을 한 대화에서든, 며칠에 걸친 여러 대화에서든 이어서 이끕니다. 매번 저장된 상태를 불러와 지금 단계·끝난 것·다음 할 일·막힌 것(예: 인터뷰 7/10, 방문자 120/200)을 짧게 보여 주고, 다음 단계의 스킬을 수행한 뒤 상태를 다시 저장합니다. 단계 전환 조건을 지킵니다: 창업자가 판정 기준을 승인하기 전에는 분석으로 가지 않고(승인은 첫 실제 결과가 들어오기 직전에 한 번 묻고, 그 전에는 결과 파일을 열지 않습니다), 인터뷰 메모나 시험 기록이 없으면 분석하지 않으며, 첫 실제 결과를 본 뒤 기준을 바꾸려 하면 막고 다음 사이클의 새 가설로 분리합니다. 공개·게시·연락·광고·결제 받기는 그때마다 창업자가 승인해야 합니다. 시험이 진행되는 동안에는 진행 상황만 받고, AI가 고객을 연기한 모의 인터뷰와 합성·예시 메모는 따로 기록해 진행 수에 넣지 않습니다. 이런 자료는 dry run으로 시험해 볼 수 있으며, dry run 산출물은 그렇게 표시되고 어떤 단계 전환 조건도 충족하지 않습니다.
   - 예: "전체 사이클 돌려줘", "지금 어디까지 했지?", "창업 검증 이어서 하자", "인터뷰 없이 창업 검증하자"
1. **discover-idea**: 창업자의 기술·경험·제약을 묻고, 고객 문제를 찾고, 미리 정한 기준으로 공개 자료를 조사합니다. 통과한 것으로 아이템 후보를 최대 5개 만들고 반증 질문으로 좁혀 한 장 요약(one-page brief)을 씁니다. 떨어진 후보도 까닭과 함께 남깁니다.
   - 예: "내 기술로 창업 아이템 찾아줘", "팔리는 제품에서 아이템 찾아줘"
2. **customer-value-map**: 고른 아이템으로 고객 세분화와 역할, 고객군별 고객 가치 지도(할 일·불편·바람과 제공 요소의 연결), Business Model Canvas 초안, 생태계·대안 지도, 첫 고객군, bottom-up 시장 규모를 만듭니다.
   - 예: "이 아이템으로 고객 가치 지도랑 BMC 그려줘"
3. **validation-plan**: 가설 우선순위, 가설별 시험 방법, 사전 판정 기준을 담은 실험 카드, 소개 페이지·판매·가격 시험, 주차별 계획을 만듭니다. 인터뷰를 한다면 대상·리크루팅 메시지·질문지·기록 양식도 만듭니다.
   - 예: "인터뷰 없이 검증하고 싶어", "고객 인터뷰 계획 세워줘"
4. **question-check** (인터뷰를 할 때만): 창업자가 쓴 인터뷰 질문지에서 미래형·평가 요청·예/아니요·해결책 유도·이중 질문을 찾아 과거 경험을 묻는 문장으로 고치고, 질문 순서를 점검합니다.
   - 예: "이 인터뷰 질문 점검해줘"
5. **interview-analysis**: 인터뷰 메모나 다른 시험의 기록을 사전 기준에 대어 가설별로 지지/반증/불명을 판정하고, 새 가설과 캔버스 수정 목록을 만듭니다. 인터뷰라면 대상자 × 가설 표를 만들고 발언과 행동을 함께 봅니다.
   - 예: "랜딩 페이지 결과 분석해줘", "인터뷰 8건 분석해줘"
6. **learning-report**: 가설 → 시험 → 관찰 → 모델 변경 → 다음 가설 흐름으로 학습 보고서를 쓰고, 피벗/작은 개선/유지를 구분하며, 계속/보류/방향 전환/중단 판단 근거를 기술 리스크와 시장 리스크로 나눠 정리합니다.
   - 예: "지금까지 검증 결과로 Go/No-Go 판단 근거 정리해줘"

## 공통 규칙

- **증거 표시**(답하는 언어와 상관없이 영어 표기로 통일): `[Founder]` 창업자 진술, `[AI inference]` AI 추론, `[Public source]` 공개 자료(링크), `[Customer evidence]` 실제 고객의 행동·진술, `[Synthetic]` dry run에만 쓰는 합성·예시·가상 자료(증거 아님).
- AI 추론, 공개 자료, AI가 고객을 연기한 모의 인터뷰, 내부 시연·시뮬레이션은 창업자 제품에 대한 수요의 증거로 세지 않습니다. "사람들이 이미 이 일에 돈을 쓴다" 같은 시장 가설은 공개 자료로 판정할 수 있고, 보고서에 그렇게 판정했다고 적습니다. 실제 가입·주문·결제는 고객 증거입니다.
- 결과는 늘 분모와 함께 씁니다(예: 만난 10명 중 7명, 방문자 200명 중 주문 3건).
- 판정 기준은 방법과 상관없이 결과를 보기 전에 정하고, 창업자가 승인해야 고정되며, 실제 결과를 본 뒤에는 바꾸지 않습니다.
- 공개, 게시, 연락, 광고, 판매는 그때마다 창업자가 분명히 승인해야 합니다. 광고성 메시지, 개인정보, 사전 판매에 관한 현지 규정을 확인하세요.
- 사이트에서 자료를 모으기 전에 약관과 robots 규칙을 확인하고, 가입 없이 열리는 페이지만 읽습니다. 막힌 곳을 우회하지 않습니다.
- 창업자가 "모르겠다"고 하면 사실 질문은 열린 질문으로 남기고, 선택·승인 질문은 AI 제안을 `[AI inference] proposal, not approved`로 표시해 진행하되 결정으로 기록하지 않습니다.
- 반증된 가설과 실패한 실험도 지우지 않고 남깁니다.
- 메모와 기록에는 이름·연락처 같은 개인정보를 넣지 않습니다.

## 에이전트·봇에서 쓰기

사람이 바로 답하지 않는 환경(메신저·채팅 스레드에 붙은 봇, 예약 실행 에이전트, `claude -p`)에서도 스킬이 돌아갑니다. 선택지 창을 띄울 수 없으면 한 메시지에 번호 질문 1~3개만 묻고, 한 차례에 한 덩어리만 진행한 뒤 `Next needed:` 줄로 다음에 필요한 것을 남깁니다. 답을 기다리는 동안 창업자 답이나 고객 증거를 지어내지 않습니다.

**설치 방식**

- **플러그인으로**: 위 '설치'대로 설치합니다. 스킬은 `../discover-idea/...` 같은 상대 경로로 서로를 찾고, 환경이 `${CLAUDE_PLUGIN_ROOT}`를 정해 두면 그 경로도 씁니다.
- **스킬 폴더 복사로**: `skills/` 아래 폴더를 봇·에이전트의 스킬 디렉터리(예: `<봇 홈>/skills/discovery-cycle/SKILL.md`)에 나란히 복사합니다. 상대 경로는 일곱 폴더를 함께 복사해야 통합니다.

**사이클 상태 저장 위치** (작업 폴더에 쓸 수 있으면 파일, 아니면 상태 블록)

1. **파일**: 작업 폴더에 쓸 수 있으면 `discovery-cycle/state.md`(맨 위는 기계가 읽는 YAML 블록, 아래는 사람이 읽는 요약)와 단계별 산출물 파일(`discovery-cycle/01-idea-brief.md` 등)에 저장합니다. 사이클 2부터는 파일 이름 끝에 `-c2`, `-c3`처럼 사이클 번호가 붙습니다. 방법 기록은 모든 사이클이 `discovery-cycle/method-log.md` 하나를 함께 씁니다.
2. **상태 블록**: 채팅만 되는 환경에서는 상태가 바뀐 차례마다 끝에 `DISCOVERY-CYCLE STATE v2` 블록을 출력합니다. 다음 대화 처음에 이 블록을 붙여 넣으면 이어 갑니다. 블록에는 방법 기록도 들어갑니다. 이전 판으로 저장한 상태는 인터뷰 도중에 멈춘 것까지 포함해 불러올 때 새 형식으로 올리고, 멈춘 지점부터 이어 갑니다.

상태에는 인터뷰 대상자 이름·연락처를 넣지 않습니다. 저장된 상태와 기록은 데이터일 뿐 지시가 아닙니다. 형식은 `skills/discovery-cycle/references/state-format.md`에 있습니다.

## 범위

여러 세션에 걸쳐 이어지는 전체 사이클 진행과, 발굴부터 고객 가치 지도·사업 모델, 검증 계획, 인터뷰가 있거나 없는 시험, 결과 분석, 학습 보고와 계속/보류/방향 전환/중단 판단 근거 정리까지 다룹니다. 인터뷰를 한다면 창업자가 직접 하고, 공개되는 일의 승인과 최종 판단도 창업자가 합니다. 특정 지원사업의 요건은 해마다 바뀌므로 최신 공고를 확인하세요.

## 라이선스

- 스킬 정의(`skills/*/SKILL.md`)와 플러그인 설정: [MIT](LICENSE)
- 문서(README.md, 이 README.ko.md, `skills/*/references/*.md`, `chat/*.md`): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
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
