# 04 · CAN 통신 매트릭스 (ECU 간 신호 계약)

> **0번 원칙**: 이 계약을 1차 시작 전에 정의한다. 1차엔 `shared/com_if`의
> RAM 루프백으로, 2차엔 CAN으로 전송. 신호 레이아웃은 동일 → ASW 무수정.
> (ID/주기/DLC는 잠정값, Phase 2에서 확정 → DBC로 export)

## 프레임 목록 (draft)
| 프레임 | ID | 방향 | 주기 | DLC | 신호 |
|---|---|---|---|---|---|
| `DriveCommand` | 0x100 | Perception → Motion | 20ms | 4 | DriveMode, MotionRequest, SpeedPct, AliveCounter, CRC8 |
| `VehicleStatus` | 0x200 | Motion → Perception | 20ms | 4 | ActualMotion, FaultFlags, AliveCounter, CRC8 |
| `BatteryStatus`(3차) | 0x600 | Motion → 버스 | 100ms | 6 | PackVoltage, PackCurrent, SoC, AliveCounter, CRC8 |

## 신호 정의
**DriveCommand**
- `DriveMode` : enum { AUTO=0, MANUAL=1 }
- `MotionRequest` : enum { STOP=0, FORWARD=1, BACKWARD=2, TURN_LEFT=3, TURN_RIGHT=4 }
- `SpeedPct` : 0–100 (1차엔 0/100만; PWM 도입 시 사용)
- `AliveCounter` : 0–15 롤링 (E2E)
- `CRC8` : 페이로드 무결성 (E2E, SAE J1850 다항식)

**VehicleStatus**
- `ActualMotion` : enum (위와 동일)
- `FaultFlags` : bit0=MotorFault, bit1=CommTimeout, bit2=Stuck(충돌)
- `AliveCounter`, `CRC8`

## E2E / 타임아웃 (Phase 2~3)
- 수신측: AliveCounter 증가 확인(freshness) + CRC 재계산(integrity).
- `DriveCommand` 3주기(60ms) 미수신 → Motion ECU 세이프스테이트(모터 정지).
