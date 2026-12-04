# commerce-docs

commerce 쇼핑몰에서 **무엇을 만들지** 정하는 저장소다. PRD를 쓰고 PRD를 기능으로 나눠 기능마다 요구·시나리오·계약을 확정한 뒤 버전 태그로 동결한다. 어떻게 만들지는 구현 저장소(`commerce-server`, `commerce-frontend`)가 정하고 각 저장소는 동결된 태그를 기준으로 구현한다.

---

## 구조

| 경로 | 내용 |
| --- | --- |
| `prd/README.md` | 쇼핑몰 전체 PRD: 대상, 원칙, 목표, 영역 목록, 로드맵 |
| `prd/<영역>.md` | 영역 PRD. 예: `prd/purchase.md` 구매 |
| `features/index.md` | 기능 목록, 기능 사이의 경계, 기능별 최신 버전 |
| `features/F01-<slug>/` | 기능 spec 하나: 요구·시나리오·계약 |
| `domain/` | 엔티티별 식별·상태·전이·불변식. 여러 기능이 함께 따른다 |
| `domain/README.md` | 구현 저장소가 따를 규칙. 기능 spec을 가져갈 때 함께 복사된다 |
| `glossary.md` | 용어집 |
| `api/openapi.yaml` | API 형태 |
| `adr/` | 여러 플랫폼에 걸친 결정. [adr/README.md](adr/README.md) 참고 |
| `CHANGELOG.md` | 기능 버전 기록 |
| `conventions/` | 브랜치·커밋·PR 규칙, 예외를 구현 저장소의 공통 처리에 맡기는 기준, 서버와 웹이 서로의 동작에 기대지 않는 규칙 |

아직 없는 경로는 첫 문서가 생길 때 만든다.

---

## spec의 이름

"spec"이라고만 쓰지 않고 아래 이름으로 가른다. 이 저장소에는 기능 spec만 있다. 구현 저장소에는 `domain/README.md`로 함께 전해진다.

| 이름 | 어디에 | 정하는 것 | skill |
| --- | --- | --- | --- |
| 기능 spec | 이 저장소의 `features/` | 모든 플랫폼이 지킬 **무엇을, 왜** | `/spec-harness:feature` |
| 구현 spec | 구현 저장소 | 동결된 기능 spec을 그 플랫폼에서 **어떻게** 만들지. 기능 spec대로 고치는 버그도 여기에 든다 | `/spec-harness:implement` |
| 내부 spec | 구현 저장소 | 기능 spec과 무관한 플랫폼 안의 작업(리팩터, 성능 등) | `/spec-harness:run` |

---

## 작업 흐름

```mermaid
flowchart TD
    PRD["1. PRD 작성·점검<br>prd/"] --> LIST["2. 기능 나누기<br>features/index.md"]
    LIST --> SPEC
    subgraph SPEC["3. 기능 spec 확정 · features/F01-slug/"]
        subgraph S1["명세"]
            direction LR
            A["인터뷰"] --> B["명세 작성"] --> C["모호함 해소"] --> D["시나리오"] --> E["기능 spec 검사"]
        end
        subgraph S2["계약"]
            direction LR
            G["도메인 확정"] --> H["계약 작성"] --> K["계약 검사"]
        end
        S1 --> S2
    end
    SPEC --> FREEZE{{"4. 동결<br>태그 F01-v1"}}
    FREEZE --> IMPL["구현은 이 태그를 기준으로 한다"]
    FREEZE -.->|"5. 바뀌면 버전을 올린다"| SPEC
    PRD -.->|"PRD가 바뀌면 다시 나눈다"| LIST
```

| 단계 | 하는 일 | 산출물 | skill |
| --- | --- | --- | --- |
| 1. PRD | PRD를 쓰고 크게 고친 뒤에는 가정과 실패 위험을 점검한다 | `prd/` | `/pm-execution:create-prd`, `/pm-execution:strategy-red-team`, `/pm-execution:pre-mortem`, `/humanize-korean:humanize-korean` |
| 2. 기능 나누기 | PRD 항목을 기능에 대응시키고 기능 사이의 경계를 정한다 | `features/index.md` | `/spec-harness:feature` |
| 3. 기능 spec 확정 | 요구·시나리오·계약을 쓰고 검사한다 | `features/F01-<slug>/`, `domain/`, `glossary.md`, `api/openapi.yaml`, `adr/` | `/spec-harness:feature` |
| 4. 동결 | 확정한 기능 spec에 태그를 붙인다 | 태그 `F01-v1`, `CHANGELOG.md` | `/spec-harness:feature` |
| 5. 변경 | 요구·계약·불변 시나리오가 바뀌면 major(`F01-v2`), 그 밖은 minor(`F01-v1.1`)로 올린다. 의존 기능이나 용어집·`domain/`·openapi가 바뀌면 다시 맞춰 보고, 고칠 문장이 없으면 의존 줄만 고쳐 minor로 올린다 | 새 태그 | `/spec-harness:feature` |

단계마다 사람이 개입하는 지점은 `/spec-harness:guide`로 볼 수 있다.

---

## 도구

Claude Code 플러그인은 `.claude/settings.json`에 등록돼 있다. 설치돼 있지 않으면 Claude Code의 `/plugin`에서 설치한다.

| 플러그인 | 출처 | skill | 쓰는 곳 |
| --- | --- | --- | --- |
| `pm-execution` | [phuryn/pm-skills](https://github.com/phuryn/pm-skills) | `/pm-execution:create-prd`, `/pm-execution:strategy-red-team`, `/pm-execution:pre-mortem` | PRD 작성과 점검 |
| `humanize-korean` | [epoko77-ai/im-not-ai](https://github.com/epoko77-ai/im-not-ai) | `/humanize-korean:humanize-korean` | PRD처럼 사람이 읽는 긴 문서 다듬기 |
| `spec-harness` | [KimYeonWook511/spec-harness-plugin](https://github.com/KimYeonWook511/spec-harness-plugin) | `/spec-harness:feature`, `/spec-harness:guide`, `/spec-harness:update` | 기능 spec 작성·검사·동결, 플러그인을 업데이트한 뒤 저장소 맞추기 |

---

## ADR

여러 플랫폼에 걸친 결정은 `adr/`에 결정 하나당 파일 하나로 남기고, log4brains로 본다. 파일명·형식·보는 방법은 [adr/README.md](adr/README.md)를 따른다.

---

## 작업 규칙

`main`은 보호 브랜치라 모든 변경은 브랜치 → PR → squash merge로 반영한다. 브랜치·커밋·PR 규칙은 [branch.md](conventions/branch.md)·[commit.md](conventions/commit.md)·[pull-request.md](conventions/pull-request.md), 문서 작성 규칙은 [CLAUDE.md](CLAUDE.md)를 따른다.
