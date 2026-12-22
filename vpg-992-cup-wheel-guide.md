# VPG Sim Porsche 911 Cup (992.2) 림 가이드

> 2026.12.22 정리 · 출처: VPG 공식 매뉴얼(40쪽 전체 확인) + VPG 디스코드 캡처 + 주호 실사용 확인
> 매뉴얼: https://vpgsim.co.uk/assets/VPG%20Sim_Manual_Porsche_911_Cup.pdf
> 주력 차: iRacing Porsche 911 Cup (992.2) — **이 차는 TC·ABS 있음** (992 구형과 다름)

## 현재 상태

| 항목 | 상태 |
|---|---|
| 림 구매 | ✅ |
| USB 연결 | **Simube 패스스루**로 사용 — 배선 작업 완료 |
| 듀얼 클러치 패들 | ✅ 동작 확인 (바이팅 포인트 50에서 정상) |
| 가운데 로터리 TC·ABS — Switch 모드 | ⬜ 확인 필요 |
| TC·ABS 로터리 LED (TrackThirtyTwo 프로필) | ⬜ |
| VPG Console health test | ⬜ 패스스루 전원 상태 확인 |
| 911 Cup 바이팅 포인트 최종값 | ⬜ 50에서 시작, 출발 테스트로 조정 |

---

## 하드웨어 요약 (매뉴얼)

- 입력: 앞 버튼 12 + 뒤 위쪽 버튼 2 + 시프터 패들 2 (전부 비래칭), 펑키 스위치 2, 앞 로터리 2
- **가운데 로터리 2개 = 12단 멀티 스위치** (왼쪽 버튼 19~31, 오른쪽 32~43)
- 양옆 펑키 스위치의 휠 = 끝 없이 도는 엔코더
- LED 88개: 버튼마다 4개, **앞 로터리마다 24개**. 전부 SimHub가 게임 데이터로 제어
  - LED 번호: 왼쪽 버튼 1~20 / 오른쪽 버튼 21~40 / **왼쪽 로터리 41~52 / 오른쪽 로터리 53~64**
- 뒷면 버튼은 백라이트 없음
- 무게 1,030g, 5V 500mA, SimHub 9.10.1 이상
- 지원은 VPG 직접, 보증은 구매한 판매처

## 장착

- 림 뒷면 = **50.8mm PCD, M5 나사 구멍**. 볼트가 림 안으로 10mm 넘게 들어가면 안 됨
- **70mm 스페이서는 바로 못 붙임** → VPG Hub/스페이서(별매) 필요
- 장착 3가지: ① 50.8mm QR 직결 ② 50.8mm QR + 스페이서(최소 30mm) ③ 70mm QR + VPG 스페이서
- VPG 50 스페이서는 한쪽에만 나사산. 고정 나사를 스페이서에 끝까지 돌려 나사산이 반대쪽으로 나오게 한 뒤 QR에 체결
- **나사 3개는 번갈아 조금씩** 조이기 (하나 먼저 다 조이면 QR이 기울어 나머지가 안 들어감)

## USB 연결

- 커넥터: 뒷면 **M12** 또는 **JST** (둘 동시 사용 불가). 림 쪽 JST 규격은 **JST PH**, 짧은 JST→USB-A / USB-C 케이블 동봉
- VPG 권장: 기본 케이블 → **전원형 USB 허브** → PC. 연장·중간 부품이 늘수록 변수 증가
- **패스스루(Simube 등)는 USB 끊김 사례 많음** — 원인은 가는 전선의 전력 손실
  - Simube 쪽 커넥터는 ZH1.5 4핀 (VCC·D−·D+·GND). 림은 JST PH → **핀 순서 확인**
  - Simube 기본 꼬임 케이블(26~28AWG 추정) → **22AWG로 교체 + PCB 직접 납땜**으로 해결한 사례
  - 화면 없는 컵카 림은 Mission Sim보다 전력 부담 적음
- 끊김 시 순서: LED 밝기 낮추기 → 전선 굵기 → 림에서 PC 직결로 원인 분리
- 증상 사례(디코 12월): 다운시프트가 가끔 안 됨 / 버튼 전체 먹통인데 LED는 켜짐 → 전원형 허브, 안 되면 JC USB PowerLock

## SimHub 설정

1. SimHub → Device → Add New Device → **VPG Sim** → 모델 선택 (플러그 앤 플레이)
2. **VPG Console** (DNR과 공동 개발한 SimHub 플러그인) — 기기 정보 / 클러치 보정 / 버튼·로터리 설정 / 펌웨어 업데이트 / 전원 health test. LED 제어는 안 함
3. **iRacing 전에 SimHub 먼저 켜기** — 안 켜면 로터리가 게임에서 인식 안 되는 사례 있음
4. VPG 구매자는 **DNR(TrackThirtyTwo) 콘텐츠 무료** — 박스 안 전단 확인

## 가운데 로터리 (TC / ABS)

- VPG Console → Button Mapping(구버전: Button Configuration) → FRONT VIEW → 로터리 선택 → **ENCODER / SWITCH / MASTER**
- **SWITCH 모드 필수** (VPG 앰배서더 Mike). Encoder면 12단이 아니라 버튼 2개(+/−)로만 잡힘
- **Switch 모드에서는 노브 위치 = 게임 값.** iRacing은 차에 탈 때 TC·ABS를 **림 노브 위치값으로** 바로 적용 (예전엔 셋업값으로 시작)
  - 사례: 셋업은 TC·ABS 1인데 노브가 0 → 타자마자 둘 다 꺼짐
  - **출발 전 습관: 셋업의 TC·ABS 값을 보고 노브를 맞춰둔다**
- iRacing 매핑: `TC Set` / `ABS Set` 에 **Rotary**로 연결
- MASTER/MAGIC: 로터리 하나를 선택 스위치(MASTER)로 두고, MAGIC으로 지정한 버튼이 로터리 위치마다 다른 입력을 내는 기능 (앞 버튼 좌우 1개씩 + 뒤 버튼 2개까지)

### 로터리 LED

- 로터리 LED 링은 SimHub가 켬 → **TrackThirtyTwo(구 DNR) LED 프로필** 사용
- Rotary Effect: **TC (Static)** / **ABS**, Display Style: 현재 단계까지 채우기 (또는 한 칸만 켜기)
- 깜빡임(개입 표시)은 안 씀 — iRacing이 TC 개입 신호를 안 내보내서 Dahl 플러그인이 필요한데, 설정 단계 표시만 되면 충분
- 링 안쪽에 먼지가 보이는 사례 있음 → VPG 디코 Manny에게 DM (노브·스티커 분리 청소 또는 교체)

## 듀얼 클러치 패들 (DUO-MODE, 별매)

### 설치·보정
- 무선 방식(케이블 없음). Torx M3×8 나사 2개, 번갈아 조금씩 조이기
- VPG Console → REAR VIEW → **Global Clutch Settings ON** (처음엔 인식 안 되는 게 정상)
- Clutch Calibration → Start → 두 패들 끝까지 여러 번 → Finish (림 펌웨어에 저장)
- 설정 후 반드시 **Save Device**

### 패들 모드 (REAR VIEW에서 패들을 실제로 당기면 선택 칸이 뜸)
| 모드 | 동작 |
|---|---|
| Analog | 항상 클러치 |
| Button | 항상 버튼. **Activation Value** = 몇 % 당겼을 때 눌린 걸로 칠지 |
| Smart (DUO-MODE) | 중립이면 클러치, 기어 들어가면 버튼으로 자동 전환 |

### 동작 원리 (2026.12.22 실제 확인)
- 두 패들이 **클러치 축 하나**를 같이 움직이고, 큰 값이 나감
- **컨트롤 매퍼에는 마스터 축 하나만 잡히는 게 정상** → 게임에도 그 축 하나만 클러치로 매핑

| 당긴 패들 | 클러치 출력 |
|---|---|
| 마스터만 끝까지 | 100% |
| 두 번째만 끝까지 | 바이팅 포인트 값 |
| 둘 다 끝까지 | 100% |
| 둘 다 당겼다가 마스터만 놓음 | 바이팅 포인트 값에서 유지 |

- **Master clutch** = 주 클러치 쪽 지정, **Biting Point** = 두 번째 패들이 잡아주는 % (0~100)
- 실차 컵카 방식이 아니라 포뮬러카식 출발 장치

### 출발 순서 (포르쉐 컵 = 스탠딩 스타트)
1. 두 패들 다 당김 → 1단 → 스로틀
2. 마스터만 탁 놓음 → 바이팅 포인트에 걸림
3. 차가 나가면 두 번째 패들도 놓음

### 바이팅 포인트
- 992.2 컵카용 공개 권장값 없음 → **50에서 시작** (동작 확인 완료)
- 조정: 뒷바퀴가 심하게 헛돌거나 RPM이 뚝 떨어지면 덜 붙는 쪽 / RPM만 치솟고 안 나가면 더 붙는 쪽, 5%씩
- 숫자를 올릴 때 더 붙는지 덜 붙는지는 미확인 → 바꿔보고 방향 확인
- ⬜ 최종값 정해지면 여기에 기록

## TrackThirtyTwo (구 Daniel Newman Racing)

- DNR이 이름을 바꾼 것. 무료 SimHub 플러그인 하나로 LED 프로필·대시보드·오버레이 관리
- 설치: SimHub 최신 → SimHub 끈 상태에서 플러그인 설치 → 한 번 로그인
- 시작 가이드: https://www.trackthirtytwo.com/getting-started / 다운로드: https://www.trackthirtytwo.com/downloads
- **8.3.10 (2026.12)**: 휠·버튼박스 빌드 오류 수정, 라이트 체크 개선·옛 프로필 카드에서 교체, 재시작 없는 업데이트, Invisible 대시보드 → TrackThirtyTwo로 이름 변경, 스로틀 포인트 음성 알림, "어디서 빠르냐" 코칭 (음성은 한국어 미지원)

## 헷갈렸던 것 (바로잡은 내용)

- 992.2 컵카는 **TC·ABS 있음**
- **Simube ≠ Simucube.** Simube는 QR 패스스루(Power Link) 만드는 별개 회사
- iRacing은 +/− 방식만 받는 게 아니라 **Switch 모드 로터리의 위치값을 그대로 받음**
- VPG Console은 LED를 제어하지 않음 → SimHub LED와 겹칠 걱정 없음
