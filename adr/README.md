# ADR

여러 플랫폼에 걸친 결정을 모은다. 한 플랫폼 안에서 끝나는 결정은 여기 두지 않는다.

---

## 보기

```bash
npm install -g log4brains   # 처음 한 번
log4brains preview          # 검색·타임라인으로 본다
```

GitHub에서는 이 폴더의 `YYYYMMDD-*.md`를 날짜순으로 보면 된다.

---

## 쓰기

- 결정 하나에 파일 하나다. 파일명은 `YYYYMMDD-F<번호>-<slug>.md`이고, 기능과 무관한 결정은 `YYYYMMDD-<slug>.md`다.
- PR 번호 대신 기능 번호를 쓰는 것은 ADR을 PR을 만들기 전, 기능 spec 작업 중에 쓰기 때문이다. 기능 번호로 기능 spec과 동결 태그(`F01-v1`)에 바로 이어진다.
- 형식은 `template.md`를 따른다. 제목은 결정을 단언하는 한 문장이다. 예: `주문 생성은 멱등 키로 중복을 막는다`
- 머지된 ADR은 고치지 않는다. 결정이 바뀌면 새 ADR을 쓰고, 옛 ADR은 Status만 `superseded by ...`로 바꾼다.
