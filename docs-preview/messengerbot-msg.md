# 메신저봇R API2 `msg`에 담겨 오는 값

2026-12-21에 `messengerbot/dump-msg.js`로 실제 폰(메신저봇R API2)에서 확인한 목록입니다. 1:1 방에서 `!덤프`를 보내 뽑았습니다. 앱 버전이 바뀌면 다시 덤프해서 확인하세요.

| 항목 | 타입 | 뜻 | 지금 쓰는지 / 활용 후보 |
|---|---|---|---|
| `msg.content` | string | 메시지 내용 | 사용 중 |
| `msg.room` | string | 방 이름 (1:1 방은 상대 이름). 카톡 26.7.0부터 단톡방은 보낸 사람 이름으로 들어와서 `bot.js`의 방 이름 보정 코드가 고침 | 사용 중 (표시용) |
| `msg.channelId` | bigint | 방 고유 ID | 사용 중 (`ALLOWED_ROOM_IDS`). `bot.js`가 문자열로 바꿔 보냄 |
| `msg.isGroupChat` | boolean | 단체방 여부 | 서버로 보냄 |
| `msg.isMultiChat` | boolean | 다중 채팅 여부 (오픈채팅 등으로 추정, 확인 전) | 후보: 방 종류 구분 |
| `msg.isDebugRoom` | boolean | 메신저봇R 디버그룸에서 보낸 메시지 | 후보: 테스트 메시지 구분 |
| `msg.isMention` | boolean | 봇 계정이 멘션됐는지 | 후보: 멘션했을 때만 답하기 |
| `msg.logId` | bigint | 메시지 고유 ID | 후보: 같은 메시지 중복 처리 방지, 로그 대조 |
| `msg.packageName` | string | 알림을 보낸 앱 (`com.kakao.talk`) | 후보: 카톡 외 알림 거르기 |
| `msg.author.name` | string | 보낸 사람 표시 이름 | 사용 중 |
| `msg.author.hash` | string (64자) | 보낸 사람 고유값. 같은 사람도 방마다 다름 | 사용 중 (관리자, 풋살 닉네임) |
| `msg.author.avatar.getBase64()`, `getBitmap()` | 함수 | 보낸 사람 프로필 사진 | 후보: 사람 확인 보조 |
| `msg.image.getBase64()`, `getBitmap()` | 함수 | 사진 메시지의 이미지 | 후보: 사진을 서버로 보내 처리 |
| `msg.reply(text)` | 함수 | 같은 방에 답장 | 사용 중 |
| `msg.markAsRead()` | 함수 | 읽음 처리 | 사용 중 |

- 덤프에 자바 클래스 정보는 나오지 않았습니다. 모두 자바스크립트 객체로 넘어옵니다.
- 사람을 구분할 수 있는 값은 `author.hash`뿐입니다. 방과 무관한 카톡 계정 고유 ID는 없습니다.
- `bot.js`의 확인용 로그(`LOG_ROOM_INFO = true`)는 위 값 중 글자·숫자 값을 한 줄에 모두 남깁니다.
