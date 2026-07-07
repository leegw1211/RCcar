# 03 · 소프트웨어 아키텍처

## 계층 (AUTOSAR-inspired)
```
ASW (SWC):   Perception · ObstacleAvoidance · MotionControl · HMI · ModeManager
RTE:         Rte_Read/Rte_Write 포트 (SWC ↔ BSW 글루)
Service/BSW: Com(신호·PDU) · Scheduler(OS) · DiagMgr(DTC) · Watchdog
ECU Abs/CDD: Ultrasonic · IMU · Motor · Buzzer · BT
MCAL:        GPIO · Timer/PWM · UART · CAN · SysTick   (1차는 HAL 위임)
Config:      핀맵 · 태스크 주기 · CAN 매트릭스 (보드/ECU별)
```
- **1차**: 위 계층을 강하게 분리하지 않고 원본처럼 모놀리식으로 동작 우선.
  단, 애플리케이션 로직은 `App/` 모듈로 분리(생성물 `Core/`와 격리).
- **2차+**: ASW를 SWC로 분리하고 Com/RTE 도입.

## 2-ECU 분할
| | Perception ECU (F767, M7) | Motion ECU (F439, M4) |
|---|---|---|
| 역할 | 초음파·IMU·충돌 수집, 회피 판단, HMI(BT) | 목표(속도/조향/모드) 수신 → 모터 구동, 피드백 |
| CAN 송신 | 목표 명령 프레임 | 차량상태/고장 피드백 프레임 |

## 전송 추상화 (Phase 1 → 2 무수정 전환)
- ECU 간 모든 통신은 `shared/com_if.h` 인터페이스로만.
- **Phase 1**: 전송 백엔드 = 동일 MCU RAM 루프백.
- **Phase 2**: 전송 백엔드 = CAN. → ASW 코드 변경 없음.

## 상태머신 (모드)
`INIT → SELF-TEST → MANUAL ⇄ AUTO → FAULT/SAFE`
(원본의 흩어진 `drive_mode/now_go/stuck`을 단일 enum 상태로 통합)

## 기능안전 패턴 (Phase 2~3)
- E2E: 안전관련 프레임에 롤링카운터 + CRC.
- 통신 타임아웃 → 세이프스테이트(모터 정지). (= ECU 상호감시 A↔B)
- IWDG 워치독 + 태스크 감시.
