# 이번 주 공방 서버 세팅 (2026년 11월 3주차 — 3레이스)

> RaceControl.gg 호스티드 서버 / 참가 3대(본인 포함) / 2026.11.13 세팅
> 세션별 Time of Day를 따로 넣는 구조 → 각 세션 시작 시각 = 입력값. Time Scale은 서버 전체 설정
> Time of Day = **트랙 현지 시각** 기준

## 공통 서버 세팅 (바레인에서 세팅 → 세브링·로드 애틀랜타는 복사)

| 항목 | 값 | 비고 |
|------|----|------|
| Race Client Wait | 60초 | 포메이션 랩 전 로딩 대기 |
| Fixed Setup | 해제(오픈) | 본인은 기본 세팅으로 탈 예정 |
| Max Players | 20 | 최저 구간 20크레딧/시간 |
| Formation Lap | Short | |
| Private Qualifying | 해제 | 3대라 트래픽 없음 |
| Real Road Scale | X2 | 3대라 고무 적립 느림 → 2배속 |
| Fuel / Tyre Wear / Damage | Realistic | 20분이라 피트 없이 끝남 |
| Tyre Warmers | ON | |
| Track Limits | Default / 4점 | |
| 보조 | ABS·오토시프트·브레이크·스태빌리티·스티어링 OFF / Driving Line ON / Auto Clutch ON / Opposite Lock·Spin Recovery OFF | 게임 보조 ABS OFF여도 GT3 차량 ABS는 정상 |
| Weather | Clear / 비 0% / 온도 트랙별 → **APPLY TO ALL**, 세션 3개 다 확인 | |

### Real Road (LMU 공식 가이드 확인)
- 그립 순: Green → Light → Medium → Heavy → Saturated(최대)
- **Natural = 직전 세션 노면 변화 이어받기** → 첫 세션엔 선택 불가
- 추천: **Practice Heavy → Qualifying Natural → Race Natural** (셋 다 Heavy면 세션마다 리셋)
- Saturated는 공방엔 과함(데일리 감각과 달라짐)
- 출처: https://guide.lemansultimate.com/hc/en-gb/articles/13210664727055-What-is-RealRoad-RR

### 온도
- LMU는 트랙 온도 직접 입력 없음 → Ambient(Temperature) + 구름 + 시간대 + 주행량으로 계산
- 1°C 차이는 체감 거의 없음(노면 1~2°C, 압력 ~0.1psi)

---

## 1레이스 — 바레인 (LMGT3, 완전 야간) ✅ 세팅 완료

| 세션 | 시간 | 시작 시각 | Real Road |
|------|------|----------|-----------|
| Practice | 15분 | 18:25 | Heavy |
| Qualifying | 5분 (8분 권장) | 18:55 | Natural |
| Race | 20분 | 19:15 | Natural |

- 온도 **23°C** (11월 바레인 밤 22~25°C 범위, 현실감 우선)
- Time Scale 3x (완전 야간이라 영향 없음, 1x가 더 깔끔)
- 일몰 17:11 → 전 세션 완전 야간, 플러드라이트 완비라 시야 문제 없음
- 야간 압력 참고(오픈 세팅 시): 27.0~27.3psi 출발 → 3랩 후 27.8~28.0

## 2레이스 — 세브링 (Hypercar만, 완전 야간)

| 세션 | 시작 시각 | Real Road |
|------|----------|-----------|
| Practice | 20:15 | Heavy |
| Qualifying | 20:45 | Natural |
| Race | 21:05 | Natural |

- 온도 **20°C** (3월 세브링 밤, 일반 지식 기준)
- **Invulnerability ON** (야간 하이퍼카 사고 예상 → 리타이어 방지). 대안: Damage 50%
- 일몰 19:35 / 20:05쯤 완전 어둠. 조명이 구간별로 들쭉날쭉 → 프랙에서 어두운 구간 브레이킹 포인트 잡기
- 하이퍼카 대부분 ABS 없음 + 세브링 범프 → 야간 락업 주의
- 석양 원하면 레이스 시작 19:30으로

## 3레이스 — 로드 애틀랜타 (LMGT3, 노을·초저녁)

| 세션 | 시작 시각 | Real Road |
|------|----------|-----------|
| Practice | 17:50 | Heavy |
| Qualifying | 18:20 | Natural |
| Race | 18:40 | Natural |

- **Time Scale 2x** (노을은 시간이 흘러야 그림 나옴) → 레이스 18:40~19:20, 중반 일몰
- 온도 **22°C**
- ⚠️ 일몰 19:00~19:10은 **추정치** (10월 페티 르망 기준). LMU가 어느 날짜로 해를 계산하는지 미확인(US Track Pack 2, 2026.09 DLC) → 프랙 때 하늘 보고 프랙 끝(18:20)에 이미 어두우면 레이스 30분 당기기
- 고저차·블라인드 코너(T1 내리막, T10a·b → T12), 런오프 좁음

---

## 다음에 이어서 할 것
- [x] 세브링·로드 애틀랜타 실제 서버 입력 완료 (2026.11.20) — 3레이스 세팅 전부 끝
- [ ] 레이스 후 로드 애틀랜타 실제 일몰 시각 기록 → sunrise-sunset-reference.md 반영
- [ ] 세브링 야간 시야(어두운 구간) 후기
