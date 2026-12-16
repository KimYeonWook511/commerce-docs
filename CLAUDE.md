# CLAUDE.md

commerce 쇼핑몰의 PRD와 기능 spec을 두는 docs 저장소다.

---

## 핵심 규칙

다른 규칙보다 앞선다.

- **언어**: 답변·설명은 한국어로 쓴다. 식별자(파일명, slug, 용어집의 코드 식별자)는 영어로 쓰고 한국어를 섞지 않는다.
- **불명확하면 멈춤**: 애매하면 임의로 판단하지 않고 먼저 묻는다.
- **완료 산출물 불변**: 동결된 기능 spec은 태그로 고정된다. 고쳐야 하면 `/spec-harness:feature` skill로 버전을 올린다.

---

## 작업 규칙

| 언제 | 따를 문서 |
| --- | --- |
| 작업을 시작할 때. `main`에서 직접 작업하지 않는다 | `conventions/branch.md` |
| 커밋할 때 | `conventions/commit.md` |
| PR을 만들고 머지할 때 | `conventions/pull-request.md` |
| 기능 spec을 쓰며 예외 상황을 묻거나 정할 때 | `conventions/common-handling.md` |
| 기능 spec·계약에서 서버와 웹이 맡을 것을 정할 때 | `conventions/platform-boundary.md` |
| 기능 spec을 쓰며 회원이 일부러 만든 흐름에서 무엇을 약속할지 정할 때 | `conventions/deliberate-flow.md` |

---

## 태그

태그는 `/spec-harness:feature` skill의 Freeze 단계에서만 만든다(`F<번호>-v<N>` 또는 `F<번호>-v<N>.<M>`). 손으로 만들거나 옮기지 않는다.

---

## PRD

쇼핑몰 전체 PRD는 `prd/README.md`, 영역 PRD는 `prd/<영역>.md`다. 목표·사용자·지표가 따로 서는 일은 영역 PRD를 새로 쓰고 아니면 기존 PRD를 고친다. 영역 PRD는 전체 PRD의 "원칙과 하지 않는 것"을 따른다.

PRD를 새로 쓰면 `/pm-execution:create-prd`로 시작하고 새로 쓰거나 크게 고친 뒤에는 `/pm-execution:strategy-red-team`·`/pm-execution:pre-mortem`으로 점검한다.

---

## ADR

`adr/`에는 여러 플랫폼에 걸친 결정만 둔다. 파일명·형식·보는 방법은 `adr/README.md`를 따른다.

---

## 문서 작성

- 한 문장으로 설명되면 한 문장만 쓴다. 지워도 뜻이 통하는 덧붙임 절과 괄호 설명은 쓰지 않는다.
- "spec"이라고만 쓰지 않고 기능 spec·구현 spec·내부 spec으로 가른다. 뜻은 `README.md`의 "spec의 이름"에 있다.
- 이름이 비슷한 키·번호(결제 키·결제 번호·주문 번호·주문 멱등 키 등)는 줄여 쓰지 않고 `glossary.md`의 이름을 그대로 쓴다.
- 같은 규칙을 여러 곳에 반복하지 않는다. 정본은 한 곳에 두고 나머지는 그곳을 가리킨다.
- 없어진 단계·옛 이름을 남기지 않는다.
- 서식을 보여 주거나 판단이 갈리는 경계를 가르는 예시는 남긴다.
- 표준 기술 용어(멱등, 단일 출처 등)는 그대로 쓰고 흔치 않은 비유·축약·난해한 표현은 풀어 쓴다. 기준은 "누가 읽어도 바로 이해되는가"다.
- 영문 용어 뒤 조사는 붙여 쓴다(`token이`, `API로`). 의존명사(`자체`, `간`, `등`)와 일반 명사는 띄어 쓴다(`token 갱신`, `API 간`).
- 한국어는 `\uXXXX`로 이스케이프하지 않고 UTF-8 글자 그대로 쓴다. 파일에 쓸 때도 같다(`json.dump`는 `ensure_ascii=False`).
- README·`CLAUDE.md`·`conventions/`·`prd/`의 PRD는 `##` 섹션 사이에 `---` 구분선을 넣는다. 기능 spec과 ADR은 각자의 템플릿 서식을 따른다.
- PRD처럼 사람이 읽는 긴 문서는 머지 전에 `/humanize-korean:humanize-korean` skill로 다듬는다. 기능 spec·계약은 ID·표 형식이 흐트러지므로 돌리지 않는다.
