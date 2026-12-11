# 🤝 협업 규칙

## 📋 이슈

- 작업 전에 이슈부터 만듭니다.
- 기능/할 일: `[TODO]` (라벨 `enhancement`)
- 버그: `[BUG]` (라벨 `bug`)
- 담당자(Assignee)를 꼭 지정합니다.

예)

* [TODO] 장소 목록 API 연동
* [BUG] 지도에서 마커가 사라지는 오류

---

## 🌿 브랜치

* `main`: 배포용 (직접 push 금지)
* `develop`: 개발 통합 (직접 push 금지, PR로만 병합)
* 작업 브랜치는 `develop`에서 만듭니다.

```
feature/이슈번호-name
fix/이슈번호-name
refactor/이슈번호-name
docs/이슈번호-name
chore/이슈번호-name
```

예)

* feature/12-place-list
* fix/24-marker-error

---

## 💬 커밋

형식: `[타입]:: 내용`

```
Feat      새로운 기능
Fix       오류 수정
Refactor  동작 변화 없는 코드 개선
Docs      문서 작성/수정
Chore     설정, 템플릿 등 기타
```

예)

* [Feat]:: 장소 목록 API 연동
* [Fix]:: 지도 마커 사라지는 문제 수정

---

## 🔀 Pull Request

* 제목은 `[#이슈번호] 작업 내용`
* 본문에 `Closes #이슈번호`로 이슈를 연결합니다.
* `develop`으로 PR을 올리고, 팀원 1명 이상 리뷰 후 머지합니다.
* 머지 후 작업 브랜치는 삭제합니다.

---

## ⚠️ 주의사항

* 작업 전 최신 `develop`을 pull 받습니다.
* 같은 파일을 동시에 수정할 것 같으면 미리 공유합니다.
* API 키, 비밀번호, `.env` 등 민감 정보는 커밋하지 않습니다.
* 공용 브랜치에 `force push` 하지 않습니다.
