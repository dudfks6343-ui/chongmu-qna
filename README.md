# 총무팀 · 챗봇 문의 Q&A

직원들이 챗봇 관련 질문을 남기면, 총무팀이 답변을 다는 사내 Q&A 웹앱입니다.
`index.html` **한 파일**로 동작하며, Firebase(Firestore)로 여러 사람이 실시간으로 데이터를 공유합니다.

- **질문 등록 탭** — 누구나 이름 + 질문 등록, 내가 쓴 질문/답변 확인
- **전체 Q&A / 답변관리 탭** — 총무팀 전용(비밀번호). 답변 저장·삭제, 상태/작성자 필터, 통계, CSV 다운로드

> ⚠️ Firebase 설정 전에도 페이지는 열리지만, 그때는 **그 브라우저에만 저장**돼서 공유가 안 됩니다.
> 실제로 직원들과 공유하려면 아래 ①번 설정을 꼭 마쳐주세요.

---

## ① Firebase 설정 (최초 1회, 약 5분)

1. https://console.firebase.google.com → **프로젝트 만들기**
2. 왼쪽 메뉴 **빌드 → Firestore Database → 데이터베이스 만들기**
   - 위치는 `asia-northeast3 (서울)` 권장, **프로덕션 모드**로 시작
3. 프로젝트 개요 옆 ⚙️ **프로젝트 설정 → 내 앱 → 웹 앱(&lt;/&gt;)** 추가
4. 표시되는 `firebaseConfig` 값을 복사해서, `index.html` 상단의
   `const firebaseConfig = { ... }` 부분에 통째로 붙여넣기

### Firestore 보안 규칙
콘솔 → Firestore → **규칙** 탭에 아래를 붙여넣고 게시하세요.
사내용 간단 버전(로그인 없이 누구나 읽고 쓰기 허용):

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /qna_entries/{doc} {
      allow read, write: if true;
    }
  }
}
```

> 규칙이 `if true`면 URL을 아는 사람은 누구나 쓰기가 가능합니다. 사내 링크 공유 용도로는 충분하지만,
> 더 엄격히 하려면 Firebase Auth 익명 로그인 등을 추가하세요.

---

## ② 관리자(총무팀) 비밀번호

`index.html`의 `const ADMIN_PASSWORD = "chongmu1234";` 를 원하는 값으로 바꾸고,
총무팀에게만 공유하세요. (답변관리 탭 진입 시 필요)

> 참고: 이 비밀번호는 클라이언트 단순 게이트라 "실수 방지·구분" 용도입니다.
> 강력한 접근제어가 필요하면 Firebase Auth 기반으로 확장해야 합니다.

---

## ③ GitHub Pages 배포

1. GitHub에 새 저장소 생성 (예: `chongmu-qna`)
2. `index.html`을 저장소 루트에 업로드(커밋)
3. 저장소 **Settings → Pages → Branch: `main` / `/root`** 선택 후 저장
4. 잠시 뒤 발급되는 `https://<계정>.github.io/chongmu-qna/` 주소를 직원들에게 공유

끝입니다. 질문은 직원들이, 답변은 총무팀이 → 모두 실시간으로 반영됩니다.
