# 서버 셋업 가이드

폰(메신저봇R)이 메시지를 보낼 파이썬 서버를 띄우는 방법입니다. 아래 중 하나를 고르세요.

| 방법 | 추천 대상 | 필요한 것 | 비용 |
|---|---|---|---|
| **A. 집 PC (윈도우)** | 처음 시작, 가장 쉬움 | 폰과 같은 Wi-Fi의 윈도우 PC, 24시간 켜 둠 | 전기세 |
| **B. 집 PC (macOS/리눅스)** | 맥·리눅스 사용자 | 폰과 같은 Wi-Fi의 PC | 전기세 |
| **C. 외부 서버 (VPS)** | PC를 계속 켜 둘 수 없을 때 | 리눅스 VPS, 도메인, Docker | 서버·도메인 비용 |

A/B는 폰과 PC가 **같은 공유기**에 있어야 합니다. 폰을 밖에서 LTE로 쓰거나 다른 곳에 두면 C를 쓰세요.

---

## 공통: 비밀값 만들기

폰과 서버가 같은 비밀값을 공유해야 서버가 요청을 받아 줍니다.

1. `server/.env.example`을 복사해 같은 폴더에 `server/.env`를 만듭니다.
2. 32자 이상의 무작위 문자열을 만들어 `BOT_SHARED_SECRET=` 뒤에 붙입니다.
   - 파이썬이 설치돼 있다면: `python -c "import secrets; print(secrets.token_urlsafe(32))"` (맥·리눅스는 `python3`)
3. **같은 값**을 폰의 `bot.js`에 있는 `SHARED_SECRET`에 넣습니다.
4. (선택) 봇이 답할 방을 정하려면 `ALLOWED_ROOMS=길드방,테스트방`처럼 봇 폰에 보이는 방 이름을 쉼표로 적습니다. 비워 두면 모든 방에 답합니다.

```
BOT_SHARED_SECRET=여기에_만든_값
ALLOWED_ROOMS=
```

> `.env`는 비밀번호와 같습니다. 깃에 올리지 말고(`.gitignore`에 들어 있음) 채팅이나 메신저로 보내지 마세요.

---

## A. 집 PC (윈도우)

### A-1. 설치
1. [python.org](https://www.python.org/downloads/)에서 Python 3.11 이상을 설치합니다. 설치 첫 화면에서 **"Add python.exe to PATH"를 체크**합니다.
2. 이 저장소를 내려받습니다. GitHub 저장소 페이지 → **Code → Download ZIP** 후 압축을 풀거나, `git clone`을 씁니다.
3. 위 **공통** 단계대로 `server\.env`를 만듭니다.

### A-2. 실행
1. `server` 폴더의 **`run-windows.bat`를 더블클릭**합니다.
   - 처음에는 가상환경을 만들고 패키지를 설치하느라 1~2분 걸립니다.
   - `Uvicorn running on http://0.0.0.0:8000`이 보이면 실행된 것입니다. **이 창을 닫으면 서버가 꺼집니다.**
2. **윈도우 방화벽** 창이 뜨면 **개인 네트워크**에 체크하고 허용합니다.
   - 창이 안 떴는데 폰에서 접속이 안 되면: 설정 → 개인정보 및 보안 → Windows 보안 → 방화벽 및 네트워크 보호 → 방화벽에서 앱 허용 → `python.exe`의 **개인** 체크.
   - 공유기 연결 네트워크 프로필이 **공용**으로 돼 있으면 막힐 수 있습니다. 설정 → 네트워크 및 인터넷 → Wi-Fi(또는 이더넷) → 속성에서 **개인 네트워크**로 바꿉니다.

### A-3. PC 내부 IP 확인 → 폰에 입력
1. 명령 프롬프트(`cmd`)에서 `ipconfig`를 실행하고, 사용 중인 어댑터의 **IPv4 주소**(예: `192.168.0.10`)를 확인합니다.
2. 폰 `bot.js`의 `SERVER_URL`을 `http://192.168.0.10:8000/api/message`로 바꾸고 메신저봇R에서 컴파일합니다.

### A-4. 24시간 운영 설정
- **절전 끄기**: 설정 → 시스템 → 전원 → 화면 및 절전 → 절전 모드를 **안 함**으로.
- **IP 고정**: 공유기 관리 페이지(보통 `192.168.0.1` 또는 `192.168.1.1`)의 **DHCP 고정 할당(주소 예약)**에서 PC에 지금 IP를 고정합니다. 안 하면 공유기 재부팅 후 IP가 바뀌어 폰이 서버를 못 찾을 수 있습니다.
- **부팅 시 자동 실행**: `Win + R` → `shell:startup` 입력 → 열린 폴더에 `run-windows.bat`의 **바로 가기**를 넣습니다. (로그인해야 실행됩니다. 자동 로그인이 꺼져 있으면 재부팅 후 직접 로그인해야 합니다.)
- 윈도우 업데이트 재부팅이 밤중에 일어날 수 있습니다. 설정 → Windows 업데이트 → 고급 옵션 → **사용 시간**을 조정하세요.

---

## B. 집 PC (macOS / 리눅스)

```bash
git clone https://github.com/youngjunjung/kakaobot.git
cd kakaobot/server
cp .env.example .env      # BOT_SHARED_SECRET 채우기
./run.sh                  # 처음엔 가상환경 생성·패키지 설치
```

- 내부 IP 확인: macOS `ipconfig getifaddr en0`, 리눅스 `hostname -I`.
- macOS는 처음 실행 시 "들어오는 네트워크 연결 허용" 창이 뜨면 **허용**합니다. 시스템 설정 → 잠금 화면/에너지에서 잠자기를 끄거나, 실행 중에 `caffeinate -s ./run.sh`로 잠자기를 막을 수 있습니다.
- IP 고정은 A-4와 같이 공유기에서 합니다.

### 리눅스 자동 실행 (systemd)

`/etc/systemd/system/kakaobot.service` (경로와 사용자 이름은 본인 환경에 맞게):

```ini
[Unit]
Description=Kakaobot server
After=network-online.target
Wants=network-online.target

[Service]
User=사용자이름
WorkingDirectory=/home/사용자이름/kakaobot/server
ExecStart=/home/사용자이름/kakaobot/server/run.sh
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now kakaobot
journalctl -u kakaobot -f     # 로그 보기
```

`run.sh`를 한 번 직접 실행해 가상환경을 만든 뒤에 서비스로 등록하세요.

---

## C. 외부 서버 (VPS + 도메인 + HTTPS)

폰이 인터넷을 통해 서버에 접속하므로 **HTTPS가 필수**입니다. 동봉된 `compose.yaml`이 Caddy로 인증서를 자동 발급합니다.

### C-1. 준비
1. 리눅스 VPS(우분투 등)를 만들고 Docker와 Docker Compose를 설치합니다. ([Docker 공식 설치 안내](https://docs.docker.com/engine/install/))
2. 도메인의 DNS에 **A 레코드**를 추가해 서브도메인(예: `bot.내도메인.com`)이 VPS 공인 IP를 가리키게 합니다.
3. VPS 방화벽(클라우드 콘솔의 보안 그룹 포함)에서 **TCP 80, 443**을 엽니다. 8000번은 열지 마세요.

### C-2. 실행
```bash
git clone https://github.com/youngjunjung/kakaobot.git
cd kakaobot
cp server/.env.example server/.env        # BOT_SHARED_SECRET 채우기
chmod 600 server/.env
echo "BOT_DOMAIN=bot.내도메인.com" > .env  # 저장소 루트의 .env (Caddy용)
docker compose up -d --build
docker compose ps
curl https://bot.내도메인.com/healthz       # {"ok":true} 이면 성공
```

- 처음 몇십 초는 인증서 발급 중이라 HTTPS 접속이 실패할 수 있습니다. `docker compose logs caddy`로 확인하세요.
- 폰 `bot.js`의 `SERVER_URL`은 `https://bot.내도메인.com/api/message`로 바꿉니다.
- Caddy는 `/api/message`와 `/healthz` 외의 경로는 404로 막습니다.
- 코드를 바꾼 뒤 반영: `git pull && docker compose up -d --build bot`
- 이미 80/443을 쓰는 서비스(nginx 등)가 있는 서버라면 `caddy` 서비스를 빼고 기존 프록시에서 `bot:8000`으로 연결하세요.

---

## 확인과 문제 해결

1. **PC/서버에서**: 브라우저로 `http://localhost:8000/healthz` (C는 `https://도메인/healthz`) → `{"ok":true}`
2. **폰에서**: 폰 브라우저로 `http://PC내부IP:8000/healthz` → `{"ok":true}`
3. **카카오톡 테스트방에서** `/핑` → `퐁!`

| 증상 | 원인과 해결 |
|---|---|
| `{"ok":false}` | `server/.env`가 없거나 `BOT_SHARED_SECRET`이 32자 미만 |
| PC에서는 되는데 폰에서 접속 안 됨 | 방화벽(A-2), 다른 Wi-Fi(게스트망 포함), IP 오타 |
| 메신저봇R 로그에 `403` | 폰과 서버의 비밀값이 다름. 앞뒤 공백도 확인 |
| 메신저봇R 로그에 `503` | 서버 비밀값 누락·32자 미만 |
| 어제는 됐는데 오늘 안 됨 | PC 절전, PC IP 변경(A-4 IP 고정), 서버 창이 닫힘 |
| 특정 방만 답이 없음 | `ALLOWED_ROOMS`의 방 이름이 봇 폰에 보이는 이름과 다름 |
| `run-windows.bat`이 바로 닫힘 | `server\.env`가 없음, 또는 파이썬 미설치·PATH 미등록 |

`.env`를 바꾼 뒤에는 서버를 껐다 켜야 적용됩니다.

---

## 명령어를 추가한 뒤

`server/bot/commands/`의 코드를 바꿨다면 서버를 재시작해야 반영됩니다. 폰 쪽 `bot.js`는 바꿀 필요가 없습니다.
- A: 서버 창을 닫고 `run-windows.bat` 다시 실행
- B: `Ctrl+C` 후 `./run.sh` / systemd는 `sudo systemctl restart kakaobot`
- C: `docker compose up -d --build bot`

새 패키지를 `requirements.txt`에 추가했다면 A/B는 `server/.venv` 폴더를 지우고 다시 실행하면 새로 설치됩니다.
