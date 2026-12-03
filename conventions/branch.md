# 브랜치

---

## 전략

GitHub Flow를 쓴다. 오래 유지하는 브랜치는 `main` 하나이고, 모든 변경은 작업 브랜치 → PR → squash merge로 `main`에 들어간다. `main`은 보호 브랜치라 직접 commit·push하지 않는다.

---

## 이름

브랜치 이름은 `<type>/<name>`이고, type은 `commit.md`의 type을 그대로 쓴다. name은 kebab-case로 쓴다.

기능 spec 작업의 name은 `F<번호>-v<동결할 버전>-<이번 작업의 핵심>`이다. 핵심은 기능 이름이 아니라 이번에 무엇을 정하거나 바꾸는지를 줄여 쓴다. 동결할 때 버전이 달라지면 PR을 올리기 전에 브랜치와 작업 공간 이름을 바꾼다.

- 기능 변경: `spec/F03-v5-older-refresh-token-ends-login`
- 새 기능: `spec/F09-v1-coupon-apply-at-checkout`

---

## 작업 공간

작업은 `worktrees/<type>-<name>`에 worktree를 만들어 하고, 메인 체크아웃은 `main`에 둔다.

```bash
git worktree add worktrees/spec-F03-v5-older-refresh-token-ends-login -b spec/F03-v5-older-refresh-token-ends-login main
```

머지한 뒤 정리는 `pull-request.md`의 "머지한 뒤"를 따른다.
