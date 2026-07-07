# shared/ — ECU 간 공유 (통신 계약)

두 ECU(F767 인지 / F439 구동)가 **공유**하는 코드. 여기 정의가 곧 ECU 경계.

| 파일(예정) | 내용 |
|---|---|
| `can_signals.h` | CAN 프레임/신호 정의 (docs/04-can-matrix 와 1:1). ID·DLC·enum·비트레이아웃 |
| `com_if.h` | 전송 추상화 인터페이스: `Com_Send(pdu)` / `Com_Receive(pdu)`. ASW는 이것만 호출 |
| `com_loopback.c` | **1차** 전송 백엔드: 동일 MCU RAM 큐 |
| `com_can.c` | **2차** 전송 백엔드: bxCAN. (com_loopback과 교체) |
| `vehicle_types.h` | 공용 enum/타입 (DriveMode, MotionRequest, FaultFlags ...) |
| `e2e.c/.h` | 롤링카운터 + CRC8 (Phase 2~3) |

핵심: ASW는 `com_if.h`만 의존 → 전송 백엔드(루프백↔CAN) 교체해도 무수정.
CubeIDE 각 프로젝트에서 이 폴더를 include path로 추가해 공유.
