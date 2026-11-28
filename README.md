# family-hub (우리집 허브)

> ⏸️ **2026-11-28 중단 (무료 운영 전환)**: 2주 시험 사용 뒤, 유료 구독 결제 전에 서버 기능을 정리하기로 했습니다.
> 오늘저녁의 가족 연결 코드는 지웠고, 가족방(`apps/family-chat`)은 배포를 멈춥니다. 세 앱은 모두 서버 없이 핸드폰 저장만 씁니다.
> 이 저장소의 설계·SQL·가족방 코드는 나중에 다시 할 때를 위해 그대로 둡니다.

하루노트 · 오늘저녁뭐먹지 · 눈을뜨자, 세 가족 앱을 하나로 잇는 **공용 설계 저장소**입니다.
앱 화면 코드는 각 앱 저장소에 있고, 여기에는 같이 쓰는 것만 둡니다.

| 파일 | 내용 |
| --- | --- |
| [docs/FAMILY_HUB.md](docs/FAMILY_HUB.md) | 가족 연결 계획: 방향, 설계 원칙, 단계별 할 일 |
| [supabase/schema.sql](supabase/schema.sql) | 공용 서버(Supabase)의 표와 보안 규칙. SQL Editor에서 실행 |
| [docs/family-chat-spec.md](docs/family-chat-spec.md) | 가족방(가족 전용 채팅) 설계와 단계 |
| [apps/family-chat/](apps/family-chat/) | 가족방 웹앱 (빌드 없음, Vercel 배포). 공개 설정값은 `config.js` |

| 앱 | 저장소 | 웹 주소 | 연결 순서 |
| --- | --- | --- | --- |
| 오늘저녁뭐먹지 | `fridge-to-family-feast` | https://familydinner-feast.vercel.app/ | 1단계 |
| 하루노트 (초등) | `harunote` | https://harunote-black.vercel.app/ | 2단계 |
| 중학노트·눈을뜨자 (중등) | `MS-today-note` [확인 필요] | https://middle-school-today-note.vercel.app/ | 3단계 |
