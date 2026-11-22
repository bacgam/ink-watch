# ink-watch

Ink 메인넷·테스트넷의 새 컨트랙트와 GitHub(NADO github.com/nadohq, Ink 공식 github.com/inkonchain) 변화를 5분마다 확인해 텔레그램으로 알린다. GitHub Actions에서 돌아가므로 내 컴퓨터는 꺼져 있어도 된다.

## 무엇을 알리나

| 표시 | 내용 |
|---|---|
| 🚨 | 에어드랍 신호: 이름·커밋·새로 추가된 코드·파일·브랜치·릴리스에 airdrop, claim, merkle, distribut, vesting, tge, points |
| 🆕 | 이름에 Ink, nado, reward가 들어간 새 검증 컨트랙트. 새 컨트랙트 알림(🆕·🚨)에는 배포 시점·배포자(⭐ 팀 지갑)·잔고를 붙임 |
| 👛 | 감시 지갑의 기능 호출(한 번에 5건, 나머지는 묶음). 컨트랙트 배포·머클 루트 등록은 🚨. 단순 전송은 뺌. 대상: NADO 배포자(메인넷·테스트넷), INK 토큰 배포자, INK 190M 지갑, paymaster 배포자는 보낸 거래 / INK 재단 Safe, INK MerkleVester는 들어온 거래 |
| 🚨 [INK] | INK 토큰(`0x5f60…f6A5`, 공식 발표 전 주소) 전송 잠금 해제(TGE 신호)·컨트랙트 업그레이드 |
| 👛 [INK] | 재단 Safe·190M 지갑·토큰 배포자에서 INK가 나감(금액·받는 곳) |
| ⛽ | paymaster SDK(`@hellomoon/ink-paymaster`) 새 버전(1시간마다), GitHub 커밋에서 paymaster 파일 변경. SDK 가스비 토큰 목록이나 paymaster 문서에 INK가 새로 생기면 🚨 |
| 🦙 | DefiLlama에 Ink 체인 프로토콜이 새로 올라옴(1시간마다 확인) |
| 🌐 | nado.xyz·inkonchain.com 아래 새 하위 주소의 인증서 발급(Cert Spotter API, 1시간마다). 링크는 사이트가 아니라 인증서 기록 |
| 📝 🌿 🏷️ 📦 | NADO·Ink GitHub 기본 브랜치 새 커밋(저장소당 5건, 나머지는 묶음) / 새 브랜치 / 새 릴리스 / 새 저장소 |
| ⚠️ ✅ | 수집 3번 연속 실패 / 그 뒤 복구 |

키워드는 `watch.py` 위쪽의 `AIRDROP`, `WATCH_NAMES`에서, 감시할 GitHub 조직은 `GITHUB_ORGS`에서, 팀 지갑은 `WALLETS`(보낸 거래 from / 들어온 거래 to)에서, INK 토큰 주소는 `INK_TOKEN`에서, 도메인은 `DOMAINS`에서 고친다.

## 설정 (처음 한 번)

1. **텔레그램 봇 만들기**: 텔레그램에서 `@BotFather` → `/newbot` → 받은 토큰을 메모한다.
2. **채팅 ID 확인**: 만든 봇에게 아무 메시지나 보낸 뒤, 브라우저에서 `https://api.telegram.org/bot<토큰>/getUpdates`를 열어 `"chat":{"id": 숫자` 의 숫자를 메모한다.
3. **GitHub 공개 저장소 만들기**: 이 폴더를 그대로 올린다.
4. **Secrets 등록**: 저장소 → Settings → Secrets and variables → Actions → New repository secret
   - `TELEGRAM_BOT_TOKEN` = 1번 토큰
   - `TELEGRAM_CHAT_ID` = 2번 숫자
5. **첫 실행**: Actions 탭 → ink-watch → Run workflow. 첫 실행은 기준점만 잡고 알림을 보내지 않는다. 이후 5분마다 자동 실행된다.

## 로컬 테스트

```
python watch.py
```

텔레그램 환경변수가 없으면 알림 내용을 화면에만 출력한다. 마지막으로 본 위치는 `state.json`에 저장된다.

## 알아 둘 점

- 소스가 공개(검증)된 컨트랙트만 본다. 검증하지 않은 컨트랙트와 이름이 `ERC1967Proxy` 같은 일반 프록시는 놓친다.
- 이름만 보고 거르므로 사칭 토큰(가짜 `InkToken` 등)도 걸린다. 알림을 받으면 배포자를 확인한다.
- GitHub 예약 실행은 몇 분씩 밀릴 수 있다.
- 와일드카드 인증서(`*.nado.xyz`)로 덮인 하위 주소는 이름이 기록에 남지 않아 못 잡는다.
- 새 하위 주소 알림은 "곧 뭔가 열린다"는 신호로만 쓴다. 접속·지갑 연결·서명은 공식 공지 뒤에.
