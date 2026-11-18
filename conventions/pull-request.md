# PR

---

## 제목과 본문

- 제목은 `<type>: <요약>`이고, type은 `commit.md`를 따른다. 요약은 명사형으로 쓰며 마침표를 찍지 않는다. 예: `prd: 결제 수단 범위 추가`
- 본문은 `.github/pull_request_template.md`를 따른다.
- 작업이 끝나지 않았으면 draft로 올리고, 리뷰할 수 있게 되면 ready로 바꾼다.

---

## 머지

머지 커밋 제목은 PR 제목, 본문은 각 커밋의 제목만 남긴다. GitHub 기본값은 커밋 body까지 넣으므로 CLI로 아래처럼 머지한다.

```bash
R=KimYeonWook511/commerce-docs
PR=$(gh pr view <N> -R $R --json commits,headRefOid) \
  && BODY=$(jq -r 'if (.commits|length) == 1
       then .commits[0].messageHeadline
       else [.commits[] | "* " + .messageHeadline] | join("\n\n") end' <<<"$PR") \
  && gh pr merge <N> -R $R --squash --delete-branch \
       --body "$BODY" --match-head-commit "$(jq -r .headRefOid <<<"$PR")"
```

- `&&`로 잇는 것은 조회가 실패하면 빈 본문으로 머지되기 때문이다.
- `--match-head-commit`은 조회 뒤 push된 커밋이 검토 없이 들어가는 것을 막는다.
- `-R`을 붙이면 `gh`가 로컬 브랜치를 건드리지 않고 원격 브랜치만 지운다. 로컬 브랜치는 worktree에 체크아웃돼 있어 `gh`가 지울 수 없다.

---

## 머지한 뒤

메인 체크아웃에서 worktree와 로컬 브랜치를 지우고 `main`을 받는다. squash merge라 git은 브랜치가 머지된 줄 모르므로 `-D`로 지운다.

```bash
git worktree remove worktrees/<type>-<name> && git branch -D <type>/<name> && git pull --prune
```
