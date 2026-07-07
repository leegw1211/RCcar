# 02 · 핀맵 — NUCLEO-F767ZI (1차)

> 원본 F103 핀번호는 F767 Nucleo에서 점유됨(LED/버튼/USB/Ethernet/ST-Link).
> 재배선 전제로 충돌 없는 자유 포트(D/E/F/G)에 재배정.
> CubeMX에서 **보드를 'NUCLEO-F767ZI'로 선택**하면 점유핀을 자동 차단 → 최종 검증.

| 기능 | 핀 | 설정 |
|---|---|---|
| 모터 FL (IN1/IN2) | PE4 / PE5 | GPIO Out PP, init Low (L298 보드 A) |
| 모터 FR (IN1/IN2) | PE6 / PE7 | 〃 (L298 보드 A) |
| 모터 BL (IN1/IN2) | PE8 / PE9 | 〃 (L298 보드 B) |
| 모터 BR (IN1/IN2) | PE10 / PE11 | 〃 (L298 보드 B) |
| 부저 | PE12 | GPIO Out PP (능동부저) |
| 충돌(진동센서) | PG2 | EXTI2, Falling, NVIC enable |
| 초음파 前 TRIG/ECHO | PF12 / PF13 | TRIG=Out PP, ECHO=In PullDown |
| 초음파 右 TRIG/ECHO | PF14 / PF15 | 〃 |
| 초음파 左 TRIG/ECHO | PG0 / PG1 | 〃 |
| 블루투스 (USART2) | PD5(TX) / PD6(RX) | 9600 8N1, RX 인터럽트 |
| 디버그 printf (USART3) | PD8 / PD9 | ST-Link VCP, 115200 (배선 불필요) |
| µs 타이머 | TIM2 | 1MHz(1µs tick), 초음파 시간측정 + delay_us |

## 피한 점유핀 (Nucleo-144)
- LED: PB0(녹)·PB7(청)·PB14(적) / 버튼: PC13
- USB: PA11·PA12 / SWD: PA13·PA14 / OSC: PH0·PH1
- Ethernet RMII: PA1·PA2·PA7·PC1·PC4·PC5·PB13·PG11·PG13
