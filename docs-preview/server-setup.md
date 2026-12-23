# 서버 셋업 가이드

폰(메신저봇R)이 메시지를 보낼 파이썬 서버를 띄우는 방법입니다. 아래 중 하나를 고르세요.

| 방법 | 추천 대상 | 필요한 것 | 비용 |
|---|---|---|---|
| **A. 집 PC (윈도우)** | 처음 시작, 가장 쉬움 | 폰과 같은 Wi-Fi의 윈도우 PC, 24시간 켜 둠 | 전기세 |
| **B. 집 PC (macOS/리눅스)** | 맥·리눅스 사용자 | 폰과 같은 Wi-Fi의 PC | 전기세 |
| **D. 집 우분투 서버 + Docker** | 집에 상시 켜 둔 우분투 서버가 있을 때 | 폰과 같은 Wi-Fi의 우분투 | 전기세 |
| **C. 외부 서버 (VPS)** | PC를 계속 켜 둘 수 없을 때 | 리눅스 VPS, 도메인, Docker | 서버·도메인 비용 |

A/B/D는 폰과 PC가 **같은 공유기**에 있어야 합니다. 폰을 밖에서 LTE로 쓰거나 다른 곳에 두면 C를 쓰세요.

---

## 공통: 비밀값 만들기

폰과 서버가 같은 비밀값을 공유해야 서버가 요청을 받아 줍니다.

1. `server/.env.example`을 복사해 같은 폴더에 `server/.env`를 만듭니다.
2. 32자 이상의 무작위 문자열을 만들어 `BOT_SHARED_SECRET=` 뒤에 붙입니다.
   - 파이썬이 설치돼 있다면: `python -c "import secrets; print(secrets.token_urlsafe(32))"` (맥·리눅스는 `python3`)
3. **같은 값**을 폰의 `bot.js`에 있는 `SHARED_SECRET`에 넣습니다.
4. 시스템관리자(나)의 ID를 `SYSTEM_ADMIN_IDS=`에 적습니다. 봇이 있는 아무 방에서 `!내정보`를 보내면 내 ID를 답합니다(등록 전 방에서도 답함). 하나만 적으면 되고, 다른 방은 카톡에서 `!연결코드` → `!연결 코드`로 이어 붙입니다.
   - `ALLOWED_ROOM_IDS`, `ALLOWED_ROOMS`는 보통 비워 둡니다. 봇이 답할 방은 카톡에서 `!방등록`으로 정합니다.

```
BOT_SHARED_SECRET=여기에_만든_값
SYSTEM_ADMIN_IDS=
ALLOWED_ROOMS=
ALLOWED_ROOM_IDS=
```

5. 서버를 띄운 뒤 쓸 방마다 `!방등록 이름` → `!그룹켜기 마비노기`처럼 기능을 켭니다. 방관리자 지정과 전체 명령은 [방별 기능과 권한 관리](rooms-and-permissions.md)를 보세요.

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

리눅스는 `/opt/kakaobot`에 설치합니다. (macOS는 원하는 폴더에 받고 아래 경로만 바꿔 읽으세요.)

```bash
sudo mkdir -p /opt/kakaobot
sudo chown "$USER:$USER" /opt/kakaobot
git clone https://github.com/youngjunjung/kakaobot.git /opt/kakaobot
cd /opt/kakaobot/server
cp .env.example .env      # BOT_SHARED_SECRET 채우기
chmod 600 .env
./run.sh                  # 처음엔 가상환경 생성·패키지 설치
```

- 내부 IP 확인: macOS `ipconfig getifaddr en0`, 리눅스 `hostname -I`.
- macOS는 처음 실행 시 "들어오는 네트워크 연결 허용" 창이 뜨면 **허용**합니다. 시스템 설정 → 잠금 화면/에너지에서 잠자기를 끄거나, 실행 중에 `caffeinate -s ./run.sh`로 잠자기를 막을 수 있습니다.
- IP 고정은 A-4와 같이 공유기에서 합니다.

### 리눅스 자동 실행 (systemd)

`/etc/systemd/system/kakaobot.service` (`사용자이름`은 `/opt/kakaobot`의 소유자, 즉 위에서 설치한 계정):

```ini
[Unit]
Description=Kakaobot server
After=network-online.target
Wants=network-online.target

[Service]
User=사용자이름
WorkingDirectory=/opt/kakaobot/server
ExecStart=/opt/kakaobot/server/run.sh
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

## D. 집 우분투 서버 + Docker (같은 Wi-Fi)

폰과 같은 공유기에 연결된 우분투 서버에서 Docker로 실행합니다. 도메인·HTTPS는 필요 없습니다. 이 구성은 `docker compose`로 실제 실행해 `/healthz`, `!핑`, 재시작 후 복구까지 확인했습니다.

### D-1. Docker 설치

이미 `docker compose version`이 동작하면 건너뜁니다. 아래는 [Docker 공식 우분투 설치 안내](https://docs.docker.com/engine/install/ubuntu/)의 apt 저장소 방식입니다. 명령이 바뀌었을 수 있으니 공식 문서와 다르면 공식 문서를 따르세요.

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

`sudo` 없이 쓰려면 사용자를 docker 그룹에 넣고 **로그아웃 후 다시 로그인**합니다. (docker 그룹은 사실상 root 권한이니 본인 계정에만 주세요.)

```bash
sudo usermod -aG docker $USER
```

확인:

```bash
docker run --rm hello-world
docker compose version
sudo systemctl is-enabled docker   # enabled 이면 부팅 시 Docker 자동 시작
```

### D-2. 코드 받기와 설정

설치 경로는 `/opt/kakaobot`입니다. `/opt`는 root 소유라 폴더를 만든 뒤 본인 계정에 소유권을 줍니다. 이후 명령은 모두 `/opt/kakaobot`에서 실행합니다.

```bash
sudo mkdir -p /opt/kakaobot
sudo chown "$USER:$USER" /opt/kakaobot
git clone https://github.com/youngjunjung/kakaobot.git /opt/kakaobot
cd /opt/kakaobot
```

> 저장소가 비공개(private)라면 `git clone` 때 GitHub 로그인이 필요합니다. 비밀번호 대신 [개인 액세스 토큰](https://github.com/settings/tokens)을 쓰거나, PC에서 ZIP을 받아 `scp`로 옮겨도 됩니다.
> 아직 `main`에 합쳐지지 않았다면 작업 브랜치를 받으세요: `git clone -b claude/quirky-cray-102c2i https://github.com/youngjunjung/kakaobot.git /opt/kakaobot`

**봇 설정 (`server/.env`)**

```bash
cp server/.env.example server/.env
python3 -c 'import secrets; print(secrets.token_urlsafe(32))'   # 출력값을 복사
nano server/.env        # BOT_SHARED_SECRET= 뒤에 붙여넣기, 필요하면 ALLOWED_ROOMS
chmod 600 server/.env
```

**내부망 공개 설정 (`/opt/kakaobot/.env`)**

기본값은 서버 자신만 접속할 수 있게 돼 있습니다. 폰에서 접속하려면 서버의 **내부망 IP**에 열어 줍니다.

```bash
hostname -I               # 예: 192.168.0.20 (첫 번째 192.168.x.x 값)
echo "BOT_BIND=192.168.0.20" > .env      # 위에서 확인한 IP로
```

- `BOT_BIND=0.0.0.0`으로 해도 되지만, 서버에 랜카드가 여럿이거나 공인 IP가 직접 붙어 있다면 내부망 IP만 지정하는 편이 안전합니다.
- **Docker가 연 포트는 `ufw` 방화벽 규칙을 우회합니다.** ufw로 8000번을 막아도 Docker 포트는 열려 있으니, 여는 범위는 `BOT_BIND`로 조절하세요.
- 8000번을 다른 프로그램이 쓰고 있으면 루트 `.env`에 `BOT_PORT=8080`처럼 바꾸고 폰 주소도 맞춥니다.

### D-3. 실행

```bash
docker compose up -d --build
docker compose ps                       # bot ... Up ... 192.168.0.20:8000->8000/tcp
curl http://192.168.0.20:8000/healthz   # {"ok":true}
```

- 첫 빌드는 이미지와 패키지를 받느라 1~3분 걸립니다.
- `restart: unless-stopped`가 설정돼 있어, 서버를 재부팅해도 Docker가 봇을 자동으로 다시 띄웁니다. (`docker compose down`이나 `stop`으로 직접 멈춘 경우는 제외)

### D-4. 폰 연결

1. 폰 브라우저에서 `http://192.168.0.20:8000/healthz` → `{"ok":true}`
2. 메신저봇R `bot.js`:
   ```js
   var SERVER_URL = "http://192.168.0.20:8000/api/message";
   var SHARED_SECRET = "server/.env의 BOT_SHARED_SECRET과 같은 값";
   ```
3. 컴파일 후 테스트방에서 `!핑` → `퐁!`

### D-5. IP 고정

서버 IP가 바뀌면 폰이 서버를 못 찾습니다. 둘 중 하나를 하세요.
- **공유기에서 고정(권장)**: 공유기 관리 페이지의 DHCP 고정 할당(주소 예약)에 서버의 MAC 주소와 현재 IP를 등록합니다. `ip link`로 MAC 주소를 확인할 수 있습니다.
- 우분투에서 netplan으로 고정 IP를 설정할 수도 있지만, 공유기 DHCP 범위와 겹치지 않게 해야 해서 공유기 쪽 설정이 더 쉽습니다.

IP가 바뀌었다면 루트 `.env`의 `BOT_BIND`와 폰의 `SERVER_URL`을 함께 고치고 `docker compose up -d`를 다시 실행합니다.

### D-6. 자주 쓰는 명령

| 하고 싶은 일 | 명령 (`cd /opt/kakaobot` 후) |
|---|---|
| 로그 보기 | `docker compose logs -f bot` (`Ctrl+C`로 빠져나오기) |
| 재시작 (`.env` 수정 후) | `docker compose up -d` |
| 코드 업데이트 반영 | `git pull && docker compose up -d --build` (시험 화면도 쓰면 `docker compose --profile sim up -d --build`: 운영 봇과 시험용 서버를 함께 새로 빌드) |
| 멈추기 | `docker compose down` |
| 상태 확인 | `docker compose ps` |
| 오래된 이미지 정리 | `docker image prune` |
| 풋살 기록 백업 후 비우기 | `docker compose cp bot:/app/state/futsal.json ./futsal-backup-$(date +%F).json && docker compose exec bot rm /app/state/futsal.json` |
| 방 설정 백업 | `docker compose cp bot:/app/state/rooms.json ./rooms-backup-$(date +%F).json` |
| 방 알림 백업 | `docker compose cp bot:/app/state/alarms.json ./alarms-backup-$(date +%F).json` |
| 시험 채팅 화면 켜기 ([시험 채팅 화면](simulator.md)) | `docker compose --profile sim up -d --build` → `http://서버IP:8002/sim` |

### D-7. 문제 해결 (Docker)

| 증상 | 확인할 것 |
|---|---|
| `env file .../server/.env not found` | `server/.env`를 아직 안 만듦 (D-2) |
| `permission denied ... docker.sock` | docker 그룹 추가 후 재로그인 안 함. 또는 명령 앞에 `sudo` |
| `bind: cannot assign requested address` | 루트 `.env`의 `BOT_BIND`가 서버의 실제 IP가 아님. `hostname -I` 재확인 |
| `port is already allocated` | 8000번 사용 중. `BOT_PORT`를 바꿈 |
| 서버에선 되는데 폰에서 안 됨 | 폰이 같은 Wi-Fi인지(게스트망 X), `docker compose ps`의 포트가 `127.0.0.1:8000`으로 나오면 `BOT_BIND` 미설정 |
| `{"ok":false}` | `server/.env`의 `BOT_SHARED_SECRET`이 비었거나 32자 미만. 고친 뒤 `docker compose up -d` |

---

## C. 외부 서버 (VPS + 도메인 + HTTPS)

폰이 인터넷을 통해 서버에 접속하므로 **HTTPS가 필수**입니다. 동봉된 `compose.yaml`이 Caddy로 인증서를 자동 발급합니다.

### C-1. 준비
1. 리눅스 VPS(우분투 등)를 만들고 Docker와 Docker Compose를 설치합니다. ([Docker 공식 설치 안내](https://docs.docker.com/engine/install/))
2. 도메인의 DNS에 **A 레코드**를 추가해 서브도메인(예: `bot.내도메인.com`)이 VPS 공인 IP를 가리키게 합니다.
3. VPS 방화벽(클라우드 콘솔의 보안 그룹 포함)에서 **TCP 80, 443**을 엽니다. 8000번은 열지 마세요.

### C-2. 실행
```bash
sudo mkdir -p /opt/kakaobot
sudo chown "$USER:$USER" /opt/kakaobot
git clone https://github.com/youngjunjung/kakaobot.git /opt/kakaobot
cd /opt/kakaobot
cp server/.env.example server/.env        # BOT_SHARED_SECRET 채우기
chmod 600 server/.env
echo "BOT_DOMAIN=bot.내도메인.com" > .env  # 저장소 루트의 .env (Caddy용)
docker compose --profile https up -d --build
docker compose ps
curl https://bot.내도메인.com/healthz       # {"ok":true} 이면 성공
```

- 처음 몇십 초는 인증서 발급 중이라 HTTPS 접속이 실패할 수 있습니다. `docker compose logs caddy`로 확인하세요.
- 폰 `bot.js`의 `SERVER_URL`은 `https://bot.내도메인.com/api/message`로 바꿉니다.
- Caddy는 `/api/message`와 `/healthz` 외의 경로는 404로 막습니다.
- 코드를 바꾼 뒤 반영: `git pull && docker compose --profile https up -d --build`
- 루트 `.env`에 `BOT_BIND`를 넣지 마세요. 기본값(127.0.0.1)이라 8000번은 서버 밖에서 접속할 수 없고, Caddy만 내부망으로 봇에 연결합니다.
- 이미 80/443을 쓰는 서비스(nginx 등)가 있는 서버라면 `caddy` 서비스를 빼고 기존 프록시에서 `bot:8000`으로 연결하세요.

---

## 확인과 문제 해결

1. **PC/서버에서**: 브라우저로 `http://localhost:8000/healthz` (C는 `https://도메인/healthz`) → `{"ok":true}`
2. **폰에서**: 폰 브라우저로 `http://PC내부IP:8000/healthz` → `{"ok":true}`
3. **카카오톡 테스트방에서** `!핑` → `퐁!`

| 증상 | 원인과 해결 |
|---|---|
| `{"ok":false}` | `server/.env`가 없거나 `BOT_SHARED_SECRET`이 32자 미만 |
| PC에서는 되는데 폰에서 접속 안 됨 | 방화벽(A-2), 다른 Wi-Fi(게스트망 포함), IP 오타 |
| 메신저봇R 로그에 `403` | 폰과 서버의 비밀값이 다름. 앞뒤 공백도 확인 |
| 메신저봇R 로그에 `503` | 서버 비밀값 누락·32자 미만 |
| 어제는 됐는데 오늘 안 됨 | PC 절전, PC IP 변경(A-4 IP 고정), 서버 창이 닫힘 |
| 특정 방만 답이 없음 | 그 방이 등록 안 됐거나 그룹이 꺼짐(시스템관리자가 그 방에서 `!방설정`). 또는 `ALLOWED_ROOM_IDS`에 그 방 ID가 없음(`!방정보`로 확인). 이름으로 거를 땐 `ALLOWED_ROOMS`의 방 이름이 봇 폰에 보이는 이름과 다름 |
| `run-windows.bat`이 바로 닫힘 | `server\.env`가 없음, 또는 파이썬 미설치·PATH 미등록 |

`.env`를 바꾼 뒤에는 서버를 껐다 켜야 적용됩니다. 도커는 `docker compose restart`로는 `.env`를 다시 읽지 않으니 `docker compose up -d --force-recreate`를 씁니다.

---

## 명령어를 추가한 뒤

`server/bot/commands/`의 코드를 바꿨다면 서버를 재시작해야 반영됩니다. 폰 쪽 `bot.js`는 바꿀 필요가 없습니다.
- A: 서버 창을 닫고 `run-windows.bat` 다시 실행
- B: `Ctrl+C` 후 `./run.sh` / systemd는 `sudo systemctl restart kakaobot`
- C: `docker compose up -d --build bot`

새 패키지를 `requirements.txt`에 추가했다면 A/B는 `server/.venv` 폴더를 지우고 다시 실행하면 새로 설치됩니다.
