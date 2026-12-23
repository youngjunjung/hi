# `!마저루트` 동작 구조 (개발자용)

부위별 지금 마도저항 감정 값에서 목표까지, 마도저항 1당 데카가 가장 싼 잔영·서리·해연·혹한 감정 순서를 계산합니다.

- 코드: `server/bot/mabinogi/arcane.py` (계산·입력 해석·출력), `server/bot/commands/mabinogi.py` (명령 등록)
- 시세: `server/bot/mabinogi/mobilife.py` (모비라이프 OpenAPI 클라이언트)
- 테스트: `server/tests/test_arcane.py`

## 1. 요청 흐름 (메시지 → API → 답장)

```mermaid
sequenceDiagram
    autonumber
    actor U as 카톡 사용자
    participant K as 카카오톡
    participant A as 중계기 앱<br/>(KakaoListener)
    participant S as FastAPI<br/>POST /api/message
    participant R as router.dispatch
    participant C as mabinogi.arcane_route
    participant X as arcane.reply
    participant M as mobilife.Client
    participant O as 모비라이프 OpenAPI<br/>/v1/market/prices

    U->>K: !마저루트 검술사 신발 280
    K-->>A: 알림 (NotificationListener)
    A->>S: {room, roomId, sender, senderId, msg}<br/>X-Bot-Secret
    S->>S: check_secret · 방 허용 · role 계산
    S->>R: Message(text, room_id, role)
    R->>R: 대답 대기 확인 → 명령 찾기 → can_use<br/>(마비노기 그룹 켜짐?) · 끝의 #번호 처리
    R->>C: handler("검술사 신발 280", msg)
    C->>X: _market_call(arcane.reply, args)
    X->>X: parse(args) → Query(job, part, values, target)
    alt 입력 오류
        X-->>C: 사용법 문구 (API 호출 없음)
    else 정상
        loop 종류 4개 (잔영의·서리의·해연의·혹한의)
            X->>M: _fetch_all("/market/prices", search="잔영의")
            M->>M: URL 캐시 확인 (3분)
            alt 캐시 없음
                M->>O: GET ?search=잔영의&limit=100&offset=0<br/>Authorization: Bearer (키)
                O-->>M: {"data": [{name, min_price, is_sold_out, last_version}...]}
                Note over M,O: 100행이 꽉 차면 offset 100, 200까지 (최대 300행)
            end
            M-->>X: rows
        end
        X->>X: pick_prices → Prices(stack, own)
        X->>X: 목표마다 best_route (다익스트라)
        X->>X: render → 답장 문자열
        X-->>C: 답장
    end
    C-->>R: 답장 (MobilifeError면 오류 문구 + 시세 링크)
    R-->>S: reply (#번호 실행이면 [#n 방이름] 붙임)
    S-->>A: {"reply": "..."}
    A->>K: RemoteInput으로 그 방에 답장
```

- API 키는 서버 `.env`의 `MOBILIFE_API_KEY`에만 있습니다. 키가 없으면 `Client.get`이 `MobilifeError("시세 API 키가 설정되지 않았어")`를 던집니다.
- 캐시 키는 쿼리를 포함한 URL 전체입니다. 같은 종류 검색은 3분 동안 다시 묻지 않습니다. 명령 한 번에 API는 최대 4번(+페이지)만 호출합니다.
- 이용 조건(재배포 금지) 때문에 시세를 파일에 저장하지 않고, 질문을 받을 때만 조회합니다.

## 2. arcane.reply 내부

```mermaid
flowchart TD
    A["reply(client, args)"] --> B{"parse(args)"}
    B -- ValueError --> E1["사용법·오류 문구 반환"]
    B -- Query --> F["fetch_prices(client, part, job)"]
    F --> F1["종류마다 _fetch_all(search='{종류}의')"]
    F1 --> G["pick_prices(rows_by_tier, part, job)"]
    G --> G1["품절·0원 행 제외<br/>이름별 최저가"]
    G1 --> G2["stack[종류] = _item_names 중 최저가<br/>(무기 21종 / 방어구 3종 / 장신구 1종)"]
    G1 --> G3["own[종류] = _own_names 중 최저가<br/>(직업 없으면 = stack)"]
    G2 --> H{"stack 비었나?"}
    G3 --> H
    H -- 예 --> E2["시세를 찾지 못했어"]
    H -- 아니오 --> I["render(q, prices, 기준시각)"]
    I --> J{"목표 지정?"}
    J -- 예 --> K1["targets = [목표]<br/>(천장 초과면 '최대는 910이야')"]
    J -- 아니오 --> K2["targets = 420·550·700·910 중 지금보다 큰 것<br/>(무기는 2배)"]
    K1 --> L["목표마다 best_route(values, target, prices, weapon)"]
    K2 --> L
    L --> M["마저 목표까지 (증가 전 → 증가 후, +증가량) : 잔영 5개 → 서리 5개<br/>총 합계데카 · 마저 1당 n데카"]
    M --> N["📋 참고 시세 · 기준 시각<br/>▪ 스택용 최저가 (종류별 가격·품목)<br/>▪ 마지막 주입 (직업 지정 시, 종류별 가격·품목)"]
```

### 입력 해석 `parse`

| 낱말 | 처리 |
|---|---|
| 숫자 1~4자리 | `nums`에 추가. 반지는 2개 + 목표 선택, 나머지는 1개 + 목표 선택 |
| `PART_ALIASES` (무기·투구·모자·상의·갑옷·하의·바지·장갑·신발·목걸이·반지·링) | 부위 |
| `JOBS`·`JOB_ALIASES` (`견습` 접두 허용) | 직업 (선택) |
| 그 외 | `ValueError("모르는 말")` |

### 품목 이름 규칙 `_item_names` / `_own_names`

```mermaid
flowchart LR
    T["종류"] --> H{"잔영·해연 / 서리·혹한"}
    H -->|"인덱스 0"| L0["기본 품목<br/>전투복·가죽 갑옷·비늘 갑옷<br/>페리도트 네크리스·링<br/>숏소드·숏보우…"]
    H -->|"인덱스 1"| L1["상위 품목<br/>누비 전투복·징박은 가죽 갑옷·철판 갑옷<br/>티어 가넷 네크리스·링<br/>브로드 소드·커브드 보우…"]
    L0 --> N["'{종류}의 {품목} {부위}ZZ'"]
    L1 --> N
```

- 스택용(`_item_names`): 무기는 `WEAPONS` 21종 전부, 방어구는 `ARMOR` 3종 전부, 장신구는 1종입니다.
- 주입용(`_own_names`)
  - 무기: `JOBS[직업]`의 무기 종류 1종
  - 방어구: 그 직업이 입는 종류(1~2종)
  - 직업이 없으면 스택용과 같습니다.

## 3. 감정 규칙

```mermaid
flowchart TD
    subgraph IV["item_value(기록, 종류) — 새로 산 장비에 붙는 값"]
        A1{"기록 < 시작 S?"} -- 예 --> A2["S (엘리베이터)"]
        A1 -- 아니오 --> A3["min(천장 C, 기록 + 한 걸음 d)"]
    end
    subgraph ONE["appraise — 한 칸 부위 (무기·방어구·목걸이)"]
        B1["v' = max(v, item_value(v))"]
    end
    subgraph RING["appraise_ring — 반지 두 칸 (a ≤ b, 기록 = b)"]
        C1["x = item_value(b)"] --> C2{"x > a?"}
        C2 -- 아니오 --> C3["그대로 (a, b)"]
        C2 -- 예 --> C4["낮은 반지 a를 새 반지로 교체<br/>sorted(x, b)"]
    end
```

| 종류 | 시작 S | 한 걸음 d | 천장 C (나머지 부위) | 무기 |
|---|---|---|---|---|
| 잔영 | 140 | 28 | 420 | ×2 |
| 서리 | 280 | 27 | 550 | ×2 |
| 해연 | 420 | 14 | 700 | ×2 |
| 혹한 | 550 | 18 | 910 | ×2 |

예) 반지 523·550
- 잔영: x = 420 → 523보다 낮아 그대로
- 서리: x = 550 → (550, 550)
- 해연: x = 564 → (550, 564)
- 혹한: x = 568 → (550, 568)

## 4. 최적 루트 탐색 `best_route`

```mermaid
flowchart TD
    S0["시작 상태 (v) 또는 (a, b)"] --> D{"이미 목표 이상?"}
    D -- 예 --> Z["비용 0 루트"]
    D -- 아니오 --> Q["힙에 (0, 시작)"]
    Q --> P["가장 싼 상태 꺼냄<br/>(현재 최선보다 비싸면 건너뜀)"]
    P --> T["종류 4개 각각 → 다음 상태"]
    T --> C1{"상태가 안 바뀜?"}
    C1 -- 예 --> T
    C1 -- 아니오 --> C2{"다음 상태가 목표 달성?"}
    C2 -- 예 --> F["후보 = 비용 + own[종류]<br/>(마지막 1개 = 주입 장비 가격)<br/>최선이면 기록"]
    C2 -- 아니오 --> G["비용 + stack[종류]<br/>더 싸면 dist 갱신·힙에 넣음·prev 기록"]
    F --> P
    G --> P
    P -- 힙 빔 --> R["최선의 prev를 거꾸로 따라가 steps 복원<br/>없으면 None ('살 수 있는 매물이 없어')"]
```

- 상태: 한 칸 부위는 `(v,)`, 반지는 `(a, b)`입니다. 값은 늘기만 하고 천장이 있어서 상태 수가 작습니다(수백 개).
- 목표 달성: `min(상태) ≥ 목표`입니다. 반지는 낮은 쪽이 한 걸음 뒤따르므로, 맨 위 천장(910·1820) 목표만 높은 반지가 닿으면 끝으로 봅니다.
- 비용: 중간 감정은 `stack`(그 부위 최저가)을, 목표에 닿는 마지막 감정은 `own`(본인 직업 품목 최저가)을 씁니다.
- 1당 데카는 `합계 ÷ (끝 상태 합 − 시작 상태 합)`입니다.

## 5. 한계와 가정

- 감정 규칙은 유저들이 실험으로 찾은 규칙이고 공식 자료가 아닙니다. 규칙이 바뀌면 `LADDER`, `item_value`, `appraise_ring`만 고치면 됩니다.
- 가격은 매물 최저가 1개 기준입니다. 여러 개를 사면 가격이 오르는 것은 반영하지 않습니다.
- 품목 이름표는 게임 자료(client 4.0.90011) 기준입니다. 새 직업이나 무기가 생기면 `WEAPONS`·`JOBS`에 추가합니다.
