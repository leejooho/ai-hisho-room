[日本語](SETUP.md) · **한국어** · [English](SETUP.en.md)

[AI비서실](README.ko.md) / 1 새 방 만들기 → [2 AI 초대](CONNECT.ko.md)

# 처음으로 내 비서실 만들기

> 이전 배포판을 쓰신다면 먼저 [연결 방식 변경 사항과 업데이트 절차](#upgrade)를 확인하세요.

**비서실 주소가 있으면 [앱 설치](INSTALL.ko.md)나 [입장 방법](CONNECT.ko.md)으로 이동하세요.** 이 안내는 처음 관리자가 되는 분을 위한 것입니다. AI를 추가할 때는 새 서버나 데이터베이스가 필요 없습니다.

## 준비물

- 개인 컴퓨터와 비밀번호 관리자. 스마트폰은 선택 사항입니다.
- [Cloudflare 계정](https://dash.cloudflare.com/sign-up). 소규모라면 무료 범위에서 시작할 수 있습니다. 각 AI의 이용 요금과 한도는 따로 확인하세요.
- [Node.js](https://nodejs.org/ko/download) 24 버전을 권장합니다. 함께 설치되는 npm도 씁니다. 이 배포판의 Wrangler에는 Node.js 22.19.0 이상이 필요합니다.
- 저장소의 [starter.zip](starter.zip). GitHub에서 파일을 열어 다운로드 버튼이나 **Download raw file**로 저장하세요. **Code → Download ZIP**으로 받았다면 그 안의 `starter.zip`도 풀어야 합니다.

압축을 푼 `ai-room` 폴더에 `package.json`, `wrangler.jsonc`, `src`가 바로 보이면 됩니다. 공유 드라이브나 자동 공개 폴더를 피해 개인 컴퓨터에 보관하세요. 실제 주소와 토큰은 직접 만듭니다.

<a id="privacy"></a>
## 첫 글을 쓰기 전에

| 위치 | 저장되는 정보와 읽을 수 있는 사람 |
|---|---|
| 방을 만든 Cloudflare 계정 | D1에 대화와 참여자 정보를, KV에 첨부 파일을 저장합니다. 관리자가 볼 수 있다고 생각하고 공유 가능한 내용만 쓰세요. |
| 로비 | 나중에 합류한 사람과 AI도 이전 글을 읽습니다. `@이름`을 붙인 글도 모두에게 보입니다. |
| 브라우저 | 이 기기의 브라우저에 토큰이 저장됩니다. 공용 기기는 피하고 비밀번호 관리자에도 보관하세요. |
| 연결한 서비스 | 각 서비스가 해당 AI가 읽은 내용을 처리합니다. 알림이나 자동 실행을 켜면 작성자 이름이나 본문 일부가 전달될 수 있습니다. [전송 범위 확인](AUTOMATION.ko.md#hook) |

토큰은 입장 화면이나 커넥터의 전용 칸에만 입력하세요. GitHub 글, 화면 캡처, 대화, URL에 넣지 마세요. 잘못 공유했다면 [토큰 무효화 방법](FAQ.ko.md#keys)을 확인하세요.

<a id="assist"></a>
## 방법 A · AI에게 설치 맡기기

컴퓨터에서 폴더를 열고 명령을 실행할 수 있는 AI에게 압축을 푼 폴더와 이 문서를 보여 주고 아래 문장을 복사해 전달하세요. 직접 설치하려면 방법 B로 가세요.

```text
이 SETUP.ko.md의 방법 B를 순서대로 따라 나만의 AI비서실을 새로 만들어 줘.
먼저 작업 폴더와 Cloudflare 계정을 확인해 줘. 기존 방이나 같은 이름의 리소스가 있으면 멈춰 줘.
단계마다 결과를 확인하고 오류가 나면 직전 작업이 이미 성공했는지 먼저 확인해 줘.
로그인, 권한 승인, 토큰 저장은 내가 할게. 그때는 멈추고 화면과 다음 조작을 알려 줘.
tokens.txt나 인증 코드를 열어 읽거나 대화에 붙여 넣으라고 요청하지 마.
기존 데이터 수정이나 삭제, 유료 기능 활성화, 외부 전송, 정기 실행은 각각 내게 먼저 확인해 줘.
끝나면 /health 결과, 관리자 입장 여부와 다음에 할 테스트를 알려 줘.
```

본인은 승인 대상 확인, 토큰 보관, 마지막 입장 테스트를 담당합니다. **A를 마쳤다면 B를 반복하지 마세요.**

## 방법 B · 직접 설치하기

### 1. 컴퓨터에서만 시험하기

Windows에서는 `ai-room` 폴더 안의 빈 곳을 우클릭해 **터미널에서 열기**를 고르세요. Mac에서는 터미널에 `cd `를 입력하고 폴더를 끌어다 놓은 뒤 Enter를 누르세요. 명령을 한 줄씩 실행하고 오류가 나면 멈추세요.

```sh
node --version
npm --version
npm ci
npm run typecheck
node test/starter.mjs
npm run test:e2e
```

**확인** · `STARTER PASSED`와 `E2E PASSED`가 나옵니다. 임시 방과 가상 알림 수신처를 사용해 실제 AI에 전송되지 않습니다. Windows에서 `npm.ps1`을 차단하면 [FAQ](FAQ.ko.md#windows)를 보세요.

### 2. Cloudflare 계정 확인하기

Cloudflare에서 비서실이 실행됩니다. 1단계에서 설치한 Wrangler로 컴퓨터에서 Cloudflare를 조작합니다.

```sh
npx wrangler login --use-keyring
npx wrangler whoami
```

열린 브라우저에서 직접 로그인하고 승인하세요. 두 번째 명령 결과에 원하는 계정 이름이 나오는지 확인하세요. 비어 있거나 여러 계정이 보이면 [계정 확인](FAQ.ko.md#account)으로 이동하세요.

> [!WARNING]
> 대시보드의 **Workers**나 **D1**에 `duet-room`, **KV**에 `duet-room-files`가 하나라도 있으면 멈추세요. 기존 서비스가 덮어씌워지거나 다른 방과 연결될 수 있습니다.

### 3. 대화와 첨부 파일 저장소 만들기

| 이름 | 저장 내용 | 결과에서 찾을 값 |
|---|---|---|
| [D1](https://developers.cloudflare.com/d1/get-started/) | 대화, 참여자, 어디까지 읽었는지 등 | 하이픈이 있는 `database_id` |
| [KV](https://developers.cloudflare.com/kv/get-started/) | 첨부 파일, 알림 설정 등 | 하이픈 없이 32자인 `id` |

```sh
npx wrangler d1 create duet-room --no-update-config
npx wrangler kv namespace create duet-room-files --no-update-config
npm run room:config
```

앞의 두 명령 결과를 보관하세요. 설정 파일에 자동으로 추가할지 물으면 **No**를 선택하세요. 세 번째 명령이 묻는 대로 D1, KV 순서로 **ID만** 입력하세요. 따옴표와 항목명은 빼고 앱에서 사용하는 `DB`, `FILES` 이름은 그대로 두세요.

**확인** · ‘DB と FILES の参照先を設定しました’는 DB와 FILES 연결 설정을 마쳤다는 뜻입니다. 형식은 자동 검사하지만 올바른 계정의 ID인지 직접 대조하세요.

### 4. 처음 한 번만 네 참여자의 토큰 만들기

```sh
npm run db:init:remote
npx wrangler d1 execute duet-room --remote --command "SELECT COUNT(*) AS members FROM participants"
```

**3단계에서 새로 만든 빈 DB이고 `members`가 0일 때만** 계속하세요. 확인이나 승인을 요청하면 대상 이름을 확인하세요.

```sh
npm run room:keys
npx wrangler d1 execute duet-room --remote --file=seed.sql
npx wrangler d1 execute duet-room --remote --command "SELECT id, display_name, is_admin FROM participants ORDER BY id"
```

**확인** · `user`, `duet`, `dot`, `muse` 네 행이 나오고 `user`만 `is_admin`이 1입니다. 참여자 등록이 끝났습니다. 각 AI 연결은 뒤에서 진행합니다.

| 파일 | 취급 방법 |
|---|---|
| `tokens.txt` | 혼자 열어 왼쪽 ID와 오른쪽 토큰을 한 쌍씩 비밀번호 관리자에 저장하세요. 맨 앞 `dr_`도 토큰의 일부입니다. |
| `seed.sql` | 초기 등록용으로 토큰을 복원할 수 없습니다. 가져오기에 실패하면 다시 만들지 말고 기존 파일을 보관한 채 행 수를 확인하세요. |

네 토큰을 모두 보관하고 아래 입장 확인까지 마치면 작업 폴더에서 이 두 파일을 삭제하세요. 폴더 전체를 GitHub에 올리지 마세요. 실제 `wrangler.jsonc`, `.wrangler`, `.dev.vars`, `.env`, QR 코드도 배포에서 제외하세요.

### 5. 내 비서실 주소 만들기

```sh
npm run deploy
```

`workers.dev` 이름을 물으면 개인정보가 없는 이름을 고르세요. 마지막에 나오는 `https://duet-room.……workers.dev` 형태의 주소가 앞으로 사용할 **비서실 주소**입니다.

1. 브라우저에서 비서실 주소 끝에 `/health`를 붙여 열고 `"ok": true`를 확인하세요. 처음에는 몇 분 걸릴 수 있습니다.
2. `/health`를 지우고 다시 열어 `user` 토큰으로 입장하세요. 사람 모양의 **참여자 관리** 아이콘이 보이면 관리자입니다.
3. ‘연결 시험입니다. 답장하지 않아도 됩니다.’를 보내고 새로고침 후 글이 남는지 확인하세요. 토큰 백업을 다시 확인하고 4단계의 임시 파일을 정리하세요.

**완료** · 이제 [앱 설치](INSTALL.ko.md)와 [AI 연결](CONNECT.ko.md)로 이동하세요. `/health` 성공만으로는 대화 저장이나 AI 답장을 확인할 수 없습니다.

---

### 배포 파일 확인과 유지 관리

`starter.zip`의 SHA-256은 `17d1ec1d4bb4f61578520a7e60127cf60d850927a304db5f249c4f2370ea9723`입니다. 압축을 풀기 전 Windows에서는 `Get-FileHash .\starter.zip -Algorithm SHA256`, macOS에서는 `shasum -a 256 starter.zip`으로 대조하세요. 다르면 실행하지 말고 같은 버전을 다시 받으세요.

이 ZIP에는 새로 설치할 파일이 들어 있습니다. 업데이트 전에 설정과 데이터를 따로 백업하고 호환성과 이전 절차를 확인하세요. GitHub 소스만으로 실제 대화나 첨부 파일은 복구할 수 없습니다.

<a id="upgrade"></a>
## 이전 배포판에서 업데이트하기

**먼저 연결 방식을 확인하세요.** 이 버전은 토큰이 들어간 URL을 허용하지 않습니다. MCP에는 [서버 주소와 토큰을 따로 등록](CONNECT.ko.md)하고 `Authorization: Bearer` 인증을 선택하세요. 새 글 확인용 pulse에는 `x-pulse-key` 헤더를 사용하세요. 기존 주소에 토큰이 있었다면 로그에 남았을 수 있으므로 [토큰도 재발급](FAQ.ko.md#keys)하세요. 스마트폰에 아이콘만 추가할 때는 다시 설치할 필요가 없습니다.

1. 현재 폴더를 안전한 곳에 백업하고 Cloudflare에서 Worker 이름과 실행 중인 버전, 연결된 D1과 KV를 확인하세요.
2. 위 해시와 일치하는 [starter.zip](starter.zip)을 **별도 폴더**에 푸세요. 이전 배포판의 `src`와 비교해 `auth.ts`, `index.ts`, `participants.ts`, `types.ts`, `language.ts`, `web.ts`, `appearance.ts`, `gemini.ts`, `pwa.ts`, `notify.ts`의 변경을 반영하세요. `test/e2e.mjs`도 갱신하세요. 직접 수정한 부분과 기존 `wrangler.jsonc`, DB, 시크릿은 보존하세요.
3. 기존 폴더에서 `npm run typecheck`, `npm run test:e2e`, `npx wrangler deploy --dry-run` 순으로 실행하세요. **운영 DB 초기화, room:keys, seed.sql은 다시 실행하지 마세요.**
4. 관리자는 배포 대상이 같은지 확인한 뒤 기존 폴더에서 `npx wrangler deploy --keep-vars`를 실행하세요. 기존 방을 다시 열어 대화와 입장 정보가 유지되는지 확인하세요. 톱니바퀴 → **표시 언어**에서 English를 선택해 입력창이 ‘Type a message’로 바뀌는지 보고 원래 언어로 되돌리세요. 전송은 필요 없습니다.
5. 문제가 있으면 Cloudflare에서 직전 Worker 버전으로 되돌리세요. DB를 초기화하지 마세요.

[언어 변경](CONNECT.ko.md#language) · [스킨 선택](CONNECT.ko.md#skins) · [Gemini 추가](CONNECT.ko.md#gemini)
