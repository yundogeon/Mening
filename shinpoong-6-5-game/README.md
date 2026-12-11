# Game Archive

로그인 없이 누구나 게임을 할 수 있는 게임 아카이브 사이트입니다.

- 게임 목록은 Firebase Firestore(`games` 컬렉션)에서 실시간으로 불러옵니다.
- 관리자는 Firebase 이메일/비밀번호 로그인으로 들어갑니다. 비밀번호는 코드에 없습니다.
- `firestore.rules`를 Firebase 콘솔의 Firestore 규칙에 붙여넣고, 관리자 UID를 채워야 합니다.
- Firebase 설정값(apiKey 등)은 화면 코드에 보이는 게 정상이며, 데이터는 Firestore 규칙이 지킵니다.
