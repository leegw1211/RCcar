# STM32 HAL — `huart3` 와 `&huart3` 정리

## 한 줄 요약
`huart3` = USART3을 조종하는 **핸들(handle) 구조체**, `&huart3` = 그 핸들의 **주소(포인터)**.
HAL 함수에 "이 UART를 써라"라고 지목하면서 상태도 갱신하게 하려고 **주소로** 넘긴다.

## 1. `huart3` = USART3 핸들
CubeMX가 USART3을 활성화하면서 `main.c`에 만들어준 구조체 변수.

```c
UART_HandleTypeDef huart3;   // CubeMX가 선언
```

이 안에 USART3의 모든 정보가 들어있다:

```c
huart3.Instance      = USART3;   // 이 핸들이 가리키는 하드웨어 = USART3
huart3.Init.BaudRate = 115200;   // 보드레이트
huart3.Init.WordLength = ...;    // 8비트 등
// + 송수신 버퍼 포인터, 현재 상태(전송중/유휴), 락 등
```

→ `huart3`는 **"USART3 리모컨"** 같은 것. 설정·상태를 담은 하나의 꾸러미.

## 2. `&` = "~의 주소"
`&huart3` = 그 구조체를 가리키는 **포인터(메모리 주소)**.
HAL 함수는 핸들을 복사받지 않고 **주소를 받는다**.

## 3. 왜 주소(포인터)로 넘기나

```c
HAL_UART_Transmit(&huart3, ...);
```

- **어느 UART인지 지목**: `HAL_UART_Transmit`은 USART1/2/3… 다 다루는 범용 함수. 핸들 주소로 "이번엔 USART3"이라고 알려줌 → 내부에서 `huart->Instance` 레지스터에 씀.
- **상태 갱신 필요**: 전송 중 핸들에 busy 표시 → 끝나면 ready. 값 복사면 원본이 안 바뀌므로 **원본을 직접 고치도록 주소로** 넘김. (큰 구조체 복사 안 해 효율적이기도)

## 4. HAL 공통 패턴 — 주변장치마다 핸들 하나

| 주변장치 | 핸들 | 사용 예 |
|---|---|---|
| UART | `huart3` | `HAL_UART_Transmit(&huart3, …)` |
| 타이머 | `htim2` | `HAL_TIM_Base_Start(&htim2)` |
| I2C | `hi2c1` | `HAL_I2C_Master_Transmit(&hi2c1, …)` |
| ADC | `hadc1` | `HAL_ADC_Start(&hadc1)` |

→ 초음파(타이머 `htim`)·블루투스(`huart`) 이식 때도 동일하게 `&핸들` 전달.

## 5. CubeIDE 팁
- `huart3` 위에서 **Ctrl+클릭(F3)** → `UART_HandleTypeDef` 정의로 점프, 실제 필드 확인.
- 정의 위치: `Drivers/STM32F7xx_HAL_Driver/Inc/stm32f7xx_hal_uart.h`

---

### (관련 메모) printf vs HAL_UART_Transmit
- `printf`로 UART 출력하려면 `__io_putchar` retarget(`_write`→`__io_putchar`→`HAL_UART_Transmit`)이 필요 — 숨은 배관이라 덜 직관적.
- `HAL_UART_Transmit(&huart3, ...)`을 **직접** 부르면 retarget 불필요, "이 바이트를 UART로 보낸다"가 코드에 그대로 보임.
- 형식 문자열이 필요하면 `snprintf`로 버퍼에 조립 후 `HAL_UART_Transmit`으로 전송. (`snprintf`=조립만, 하드웨어 출력 없음 → retarget 불필요)
