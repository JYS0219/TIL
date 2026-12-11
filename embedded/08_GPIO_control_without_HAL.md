## MX_GPIO_Init() 분석

초기화 함수 중 하나인 MX_GPIO_Init() 함수를 분석하여 해당 함수가 결국 어떤 동작을 하기 위해 존재하는지 분석해보았다.

현재 ioc 파일 설정은 다음과 같다. 해당 설정을 직접 구현해볼 것이다.

1. PA0
    - GPIO mode : Input mode
    - GPIO Pull-up/Pull-down : Pull-up
    - User Label : GPIO_SW

2. PC13
    - GPIO output level : High
    - GPIO mode : Output Push Pull
    - GPIO Pull-up/Pull-down : No pull-up and no pull-down
    - Maximum output speed : Low
    - User Label : GPIO_LED

```C
static void MX_GPIO_Init(void)
{
  GPIO_InitTypeDef GPIO_InitStruct = {0};
/* USER CODE BEGIN MX_GPIO_Init_1 */
/* USER CODE END MX_GPIO_Init_1 */

  /* GPIO Ports Clock Enable */
  __HAL_RCC_GPIOC_CLK_ENABLE();
  __HAL_RCC_GPIOA_CLK_ENABLE();

  /*Configure GPIO pin Output Level */
  HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, GPIO_PIN_SET);

  /*Configure GPIO pin : GPIO_LED_Pin */
  GPIO_InitStruct.Pin = GPIO_LED_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_OUTPUT_PP;
  GPIO_InitStruct.Pull = GPIO_NOPULL;
  GPIO_InitStruct.Speed = GPIO_SPEED_FREQ_LOW;
  HAL_GPIO_Init(GPIO_LED_GPIO_Port, &GPIO_InitStruct);

  /*Configure GPIO pin : GPIO_SW_Pin */
  GPIO_InitStruct.Pin = GPIO_SW_Pin;
  GPIO_InitStruct.Mode = GPIO_MODE_INPUT;
  GPIO_InitStruct.Pull = GPIO_PULLUP;
  HAL_GPIO_Init(GPIO_SW_GPIO_Port, &GPIO_InitStruct);

/* USER CODE BEGIN MX_GPIO_Init_2 */
/* USER CODE END MX_GPIO_Init_2 */
}
```

위 함수는 크게 3가지로 분리해볼 수 있다.

1. 클럭 공급하기
    - __HAL_RCC_GPIOC_CLK_ENABLE();
    - __HAL_RCC_GPIOA_CLK_ENABLE();

2. 출력 설정하기
    - HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, GPIO_PIN_SET);

3. 설정 저장하기
    - HAL_GPIO_Init(GPIO_LED_GPIO_Port, &GPIO_InitStruct);
    - HAL_GPIO_Init(GPIO_SW_GPIO_Port, &GPIO_InitStruct);

위 함수들을 분석하여 MX_GPIO_Init() 함수 없이 직접 코드를 작성하여 GPIO를 제어해보았다.


## __HAL_RCC_GPIOC_CLK_ENABLE();

```C
#define __HAL_RCC_GPIOC_CLK_ENABLE()   do { \
                                        __IO uint32_t tmpreg; \
                                        SET_BIT(RCC->APB2ENR, RCC_APB2ENR_IOPCEN);\
                                        /* Delay after an RCC peripheral clock enabling */\
                                        tmpreg = READ_BIT(RCC->APB2ENR, RCC_APB2ENR_IOPCEN);\
                                        UNUSED(tmpreg); \
                                      } while(0U)

#define SET_BIT(REG, BIT)     ((REG) |= (BIT))

#define READ_BIT(REG, BIT)    ((REG) & (BIT))

#if !defined(UNUSED)
#define UNUSED(X) (void)X      /* To avoid gcc/g++ warnings */
#endif /* UNUSED */
```

### SET_BIT(RCC->APB2ENR, RCC_APB2ENR_IOPCEN);

SET_BIT()에 의해 RCC->APB2ENR와 RCC_APB2ENR_IOPCEN가 OR 연산된다. RCC->APB2ENR은 RCC 그룹에 속하는 APB2ENR라는 이름의 레지스터에 담긴 값이다. 
&(RCC->APB2ENR) == 0x40021018, RCC->APB2ENR == 1, RCC_APB2ENR_IOPCEN == 16이다. 따라서 이 문장은 RCC->APB2ENR 레지스터에, 기존에 저장된 값에다가 RCC_APB2ENR_IOPCEN 값을 OR 연산한 값을 저장하라는 뜻으로, *(0x40021018) |= 16; 과 완전히 같은 문장이다. 1 OR 16 == 17이므로 실행 결과는 RCC->APB2ENR == 17 이다.

- tmpreg는 READ_BIT()에 의해 RCC->APB2ENR와 RCC_APB2ENR_IOPCEN의 AND 연산 결과를 저장하고, UNUSED()의 파라미터로 사용된다. UNUSED()는 실질적으로 아무 동작도 하지 않는다. 이에 따로 값을 계산하지는 않았다.

- 이 동작들은 do-while문에 의해 우선 실행되고, 조건문이 0, 즉 거짓이므로 반복문을 바로 탈출하여 끝이 난다.


### 결론 : __HAL_RCC_GPIOC_CLK_ENABLE(); 이 문장은 *(0x40021018) |= 16 이 문장과 완전히 같은 문장이다.


## __HAL_RCC_GPIOA_CLK_ENABLE();

이 문장은 __HAL_RCC_GPIOC_CLK_ENABLE();와 변수 하나를 제외하고 완전히 같다. 이 함수는 RCC_APB2ENR_IOPCEN가 아니라 RCC_APB2ENR_IOPAEN를 사용한다.

### SET_BIT(RCC->APB2ENR, RCC_APB2ENR_IOPCEN);

과정은 위와 완전히 동일하다. &(RCC->APB2ENR) == 0x40021018, RCC->APB2ENR == 17 (__HAL_RCC_GPIOC_CLK_ENABLE(); 계산 결과에 따라 1에서 17로 초기화됨), RCC_APB2ENR_IOPAEN == 4이다. 따라서 이 문장은 RCC->APB2ENR 레지스터에, 기존에 저장된 값에다가 RCC_APB2ENR_IOPAEN 값을 OR 연산한 값을 저장하라는 뜻으로, *(0x40021018) |= 4; 과 완전히 같은 문장이다. 17 OR 4 == 21이므로 실행 결과는 RCC->APB2ENR == 21 이다.


### 결론 : __HAL_RCC_GPIOA_CLK_ENABLE(); 이 문장은 *(0x40021018) |= 4 이 문장과 완전히 같은 문장이다.


## HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, GPIO_PIN_SET);

GPIO_LED_GPIO_Port == 0x40011000, GPIO_LED_Pin == 8192, GPIO_PIN_RESET == 0u, GPIO_PIN_SET == 1u 이다.

```C
void HAL_GPIO_WritePin(GPIO_TypeDef *GPIOx, uint16_t GPIO_Pin, GPIO_PinState PinState)
{
  /* Check the parameters */
  assert_param(IS_GPIO_PIN(GPIO_Pin));
  assert_param(IS_GPIO_PIN_ACTION(PinState));

  if (PinState != GPIO_PIN_RESET)
  {
    GPIOx->BSRR = GPIO_Pin;
  }
  else
  {
    GPIOx->BSRR = (uint32_t)GPIO_Pin << 16u;
  }
}

typedef struct
{
  __IO uint32_t CRL;
  __IO uint32_t CRH;
  __IO uint32_t IDR;
  __IO uint32_t ODR;
  __IO uint32_t BSRR;
  __IO uint32_t BRR;
  __IO uint32_t LCKR;
} GPIO_TypeDef;

/* Exported macro ------------------------------------------------------------*/
#ifdef  USE_FULL_ASSERT
/**
  * @brief  The assert_param macro is used for function's parameters check.
  * @param  expr If expr is false, it calls assert_failed function
  *         which reports the name of the source file and the source
  *         line number of the call that failed.
  *         If expr is true, it returns no value.
  * @retval None
  */
#define assert_param(expr) ((expr) ? (void)0U : assert_failed((uint8_t *)__FILE__, __LINE__))
/* Exported functions ------------------------------------------------------- */
void assert_failed(uint8_t* file, uint32_t line);
#else
#define assert_param(expr) ((void)0U)
#endif /* USE_FULL_ASSERT */

#define IS_GPIO_PIN(PIN)           (((((uint32_t)PIN) & GPIO_PIN_MASK ) != 0x00u) && ((((uint32_t)PIN) & ~GPIO_PIN_MASK) == 0x00u))
#define IS_GPIO_PIN_ACTION(ACTION) (((ACTION) == GPIO_PIN_RESET) || ((ACTION) == GPIO_PIN_SET))
```

### assert_param(IS_GPIO_PIN(GPIO_Pin)); assert_param(IS_GPIO_PIN_ACTION(PinState));

주석에 따르면 HAL_GPIO_WritePin 함수의 파라미터인 GPIO_Pin, PinState를 검증하는 용도의 함수로 추정됨. 디버깅을 해보면 두 문장들은 실행되지 않고 바로 통과됨. assert_param()은 #if #else 매크로에 따라 USE_FULL_ASSERT가 정의되어 있지 않을 때 실행되는데, 코드 상에서 #define USE_FULL_ASSERT 문장이 주석처리 되어있다. 따라서 두 문장은 모두 매크로에 의해 컴파일 전에 (void)0U로 치환되고, 이는 아무 의미 없는 문장이므로 컴파일러가 기계어를 생성하지 않아 실행되지 않는다. 실제로 디버깅 과정에서 해당 문장들은 거치지 않고 바로 통과된다. 그래도 파라미터로 사용된 IS_GPIO_PIN()과 IS_GPIO_PIN_ACTION() 분석은 진행하였다.

### IS_GPIO_PIN(GPIO_Pin)

GPIO_PIN == GPIO_LED_Pin == 8192, GPIO_PIN_MASK == 65535, ~GPIO_PIN_MASK == 4294901760 이다.
따라서 (8192 & 65535 == 8192) != 0x00u 이므로 True, (8192 & 4294901760 == 0) == 0x00u 이므로 True이다. True && True == True이므로 리턴값은 1이다.

### IS_GPIO_PIN_ACTION(PinState)

PinState == GPIO_PIN_SET == 1u이다.
따라서 (1 == 0) == False, (1 == 1) == True이다. 따라서 False || True == True이므로 리턴값은 1이다.

### if (PinState != GPIO_PIN_RESET) GPIOx->BSRR = GPIO_Pin; else GPIOx->BSRR = (uint32_t)GPIO_Pin << 16u;

PinState 값에 따라 GPIOx->BSRR 값이 달라지는 구조이다. PinState의 초기값은 GPIO_PIN_SET이다.
GPIOx->BSRR는 파라미터로 사용된 GPIO(현재 설정상 GPIOC)의 BSRR 레지스터에 저장된 값을 의미함. &(GPIOx->BSRR) == 0x40011010이다.
따라서 PinState가 RESET이면 *(0x40011010) = 8192 << 16u, SET이면 *(0x40011010) = 8192 가 수행된다.


### 결론 : HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, GPIO_PIN_SET); 이 문장은 함수의 세번째 파라미터가 RESET이면 *(0x40011010) = 8192 << 16u, SET이면 *(0x40011010) = 8192 과 완전히 동일하다.


그동안은 레지스터 내부 값을 초기화할 때 OR 연산을 사용했다. 그런데 지금은 = 연산을 통해 값을 완전히 새로 초기화한다. 그 이유는 다음과 같다.

- 대부분의 레지스터는 저장용이다. 각 비트들이 의미하는 바가 다르므로, 일부 내용을 수정하기 위해서는 단순히 쓰기 작업만 해서는 안된다.
- 먼저 값을 읽어온 다음, 값을 수정하고, 다시 값을 쓰는 단계로 이루어진다.
- 그러나 BSRR 레지스터는 명령용이다. 0인 핀은 아무것도 하지 마라, 1인 핀은 on/off 하라는 의미이다. 따라서 값을 읽어올 필요 없이 곧바로 값을 써버리면 된다.
- 이 방식은 원자적(atomic)으로 이뤄지기 때문에 인터럽트의 문제도 해결된다.
- 정리하자면, 명령용 레지스터(BSRR 등)는 "레지스터 = 값" 의 형태로 바로 쓰면 되고, 
저장용 레지스터(CRH, CRL 등)에서 일부 비트만 수정할 때는 "레지스터 = 레지스터 포함 계산식" 처럼 현재 값을 읽는 계산식 형태로 써야 한다. 그래야 같은 레지스터를 쓰는 다른 핀의 설정이 지워지지 않고, 나중에 핀을 추가해도 기존 코드를 수정하지 않아도 된다.

- 레퍼런스 매뉴얼에서 GPIOx_BSRR 파티를 보면, BSRR 레지스터는 총 4바이트 공간을 사용하고, 0~15 비트는 SET일때, 16~31 비트는 RESET일때 사용한다.
- 현재 우리가 다루는 핀은 PC13이다. 이는 GPIOC 포트의 13번 핀이라는 뜻이다. 따라서 우리는 GPIOC_BSRR의 13번 비트를 조작하고자 하는 것이다.
- 13번 핀은, SET일 때는 13번 비트, RESET일때는 29번 비트를 의미한다.
- 따라서 SET일때는 13번 비트를 켜기 위해 8192를, (8192는 0b 0010 0000 0000 0000 이다. 0~15번 비트 중 13번 비트만 활성화 상태)
RESET일때는 29번 비트를 켜기 위해 8192 << 16u를 직접 대입하여 초기화한다.(0b 0010 0000 0000 0000를 왼쪽으로 16비트 이동시키면 16~31번 비트 중 29번 비트만 활성화 상태)


## HAL_GPIO_Init(GPIO_LED_GPIO_Port, &GPIO_InitStruct);

GPIO_InitStruct.Pin ==  GPIO_LED_Pin == 8192, GPIO_InitStruct.Mode == GPIO_MODE_OUTPUT_PP == 1,
GPIO_InitStruct.Pull == GPIO_NOPULL == 0, GPIO_InitStruct.Speed == GPIO_SPEED_FREQ_LOW == 2이다.
코드가 길기 때문에 현재 설정에서 사용되는 코드만 발췌해서 정리하였음.

```C
void HAL_GPIO_Init(GPIO_TypeDef  *GPIOx, GPIO_InitTypeDef *GPIO_Init)
{
  uint32_t position = 0x00u;
  uint32_t ioposition;
  uint32_t iocurrent;
  uint32_t temp;
  uint32_t config = 0x00u;
  __IO uint32_t *configregister; /* Store the address of CRL or CRH register based on pin number */
  uint32_t registeroffset;       /* offset used during computation of CNF and MODE bits placement inside CRL or CRH register */

  /* Configure the port pins */
  while (((GPIO_Init->Pin) >> position) != 0x00u)
  {
    /* Get the IO position */
    ioposition = (0x01uL << position);

    /* Get the current IO position */
    iocurrent = (uint32_t)(GPIO_Init->Pin) & ioposition;

    if (iocurrent == ioposition)
    {
      /* Based on the required mode, filling config variable with MODEy[1:0] and CNFy[3:2] corresponding bits */
      switch (GPIO_Init->Mode)
      {
        /* If we are configuring the pin in OUTPUT push-pull mode */
        case GPIO_MODE_OUTPUT_PP:
          /* Check the GPIO speed parameter */
          assert_param(IS_GPIO_SPEED(GPIO_Init->Speed));
          config = GPIO_Init->Speed + GPIO_CR_CNF_GP_OUTPUT_PP;
          break;

        /* If we are configuring the pin in INPUT (also applicable to EVENT and IT mode) */
        case GPIO_MODE_INPUT:
          /* Check the GPIO pull parameter */
          if (GPIO_Init->Pull == GPIO_NOPULL)
          {
            config = GPIO_CR_MODE_INPUT + GPIO_CR_CNF_INPUT_FLOATING;
          }
          else if (GPIO_Init->Pull == GPIO_PULLUP)
          {
            config = GPIO_CR_MODE_INPUT + GPIO_CR_CNF_INPUT_PU_PD;

            /* Set the corresponding ODR bit */
            GPIOx->BSRR = ioposition;
          }
          else /* GPIO_PULLDOWN */
          {
            config = GPIO_CR_MODE_INPUT + GPIO_CR_CNF_INPUT_PU_PD;

            /* Reset the corresponding ODR bit */
            GPIOx->BRR = ioposition;
          }
          break;
      }

      /* Check if the current bit belongs to first half or last half of the pin count number
       in order to address CRH or CRL register*/
      configregister = (iocurrent < GPIO_PIN_8) ? &GPIOx->CRL     : &GPIOx->CRH;
      registeroffset = (iocurrent < GPIO_PIN_8) ? (position << 2u) : ((position - 8u) << 2u);

      /* Apply the new configuration of the pin to the register */
      MODIFY_REG((*configregister), ((GPIO_CRL_MODE0 | GPIO_CRL_CNF0) << registeroffset), (config << registeroffset));
    }
	position++;
  }
}

#define MODIFY_REG(REG, CLEARMASK, SETMASK)  WRITE_REG((REG), (((READ_REG(REG)) & (~(CLEARMASK))) | (SETMASK)))

#define WRITE_REG(REG, VAL)   ((REG) = (VAL))

#define READ_REG(REG)         ((REG))
```

### while (((GPIO_Init->Pin) >> position) != 0x00u)

GPIO_Init->Pin == 8192 == 0b 0010 0000 0000 0000이고, position은 현재 0이다. position은 while문이 한바퀴 돌 때마다 1씩 증가한다.
while문의 조건문은 (GPIO_Init->Pin) >> position != 0x00u 이다. 이는 position == 14이 되어서 8192 >> 14 == 0 이 되었을 때 처음으로 거짓이 되어 반복문을 탈출한다. 따라서 position이 0~13 인 14바퀴동안 내부 문장들이 반복실행된다.

ioposition의 초기값은 0x01이고, position의 값 만큼 왼쪽으로 쉬프트된다. iocurrent는 GPIO_Init->Pin과 ioposition의 AND 연산값이다.

### if (iocurrent == ioposition)

맨 처음 반복에서, position == 0, GPIO_Init->Pin == 0b 0010 0000 0000 0000, ioposition == 0b 0000 0000 0000 0001이다. 따라서 iocurrent 값은 0이다.
두번째 바퀴에서는, position == 1, GPIO_Init->Pin == 0b 0010 0000 0000 0000, ioposition == 0b 0000 0000 0000 0010이다. 따라서 iocurrent 값은 0이다.
따라서 position == 13, GPIO_Init->Pin == 0b 0010 0000 0000 0000, ioposition == 0b 0010 0000 0000 0000일 때, iocurrent 값이 ioposition과 같아져 
if 조건문이 참이 되어 내부로 진입할 수 있게 된다.

### switch (GPIO_Init->Mode) { case GPIO_MODE_OUTPUT_PP: ...}

현재 GPIO_Init->Mode == GPIO_MODE_OUTPUT_PP 이므로 해당 case로 이동한다. GPIO_Init->Speed == 2, GPIO_CR_CNF_GP_OUTPUT_PP == 0이므로
config == 2가 된다.

### configregister = (iocurrent < GPIO_PIN_8) ? &GPIOx->CRL     : &GPIOx->CRH;

iocurrent == 8192, GPIO_PIN_8 == 256이므로 삼항연산자의 조건문은 거짓이다. &GPIOx->CRH == 0x40011004 이다.
따라서 configregister == 0x40011004이다.

위 문장을 해석해보자. &GPIOx->CRL == 0x40011000, &GPIOx->CRH == 0x40011004으로 서로 붙어있는 레지스터이다. 각각 4바이트 공간을 사용한다.
GPIO_PIN_8을 기준으로 configregister가 사용하는 레지스터가 달라지는 것으로 보아, 0~7번 핀은 해당 GPIO의 CRL 레지스터를, 8~15번 핀은 CRH를 사용하도록 설계했다는 것을 확인할 수 있다. 현재 PC13 핀을 다루고 있기 때문에 GPIOC의 CRH 레지스터에 13번 핀의 정보를 저장한다는 것을 추측해볼 수 있다.

### registeroffset = (iocurrent < GPIO_PIN_8) ? (position << 2u) : ((position - 8u) << 2u);

마찬가지로 삼항연산자의 조건문은 거짓이다. position == 13이므로 position - 8u == 5이다. 5 == 0b 0101이다. 
따라서 registeroffset == 0b 0001 0100 == 20이다.

### MODIFY_REG((*configregister), ((GPIO_CRL_MODE0 | GPIO_CRL_CNF0) << registeroffset), (config << registeroffset));

*configregister == 1145324612, GPIO_CRL_MODE0 == 3, GPIO_CRL_CNF0 == 12, registeroffset == 20, config == 2이다.
매크로 정의에 따르면 구조가 reg = reg에 어떠한 계산 구조이므로 값을 계산하지 않고 그대로 식 형태로 두는 것이 좋다.
따라서 해당 문장은 MODIFY_REG(*configregister, (3u|12u)<<20, 2u << 20)과 같고, 
매크로 정의에 따라 결과는 *configregister = ( *configregister & ~((3u|12u) << 20u)) | (2u << 20u) 이다.

참고로, 비트 연산이나 레지스터에 쓰이는 숫자에는 u를 붙어 unsigned로 부호를 제거해주는 것이 좋다. 앞으로는 유의하자.

이진수로 살펴보자면, 0b 0100 0100 0100 0100 0100 0100 0100 0100 에서 0b 0100 0100 0010 0100 0100 0100 0100 0100으로 초기화되는 것이다.
31~0번 비트 중, 21번 비트가 0에서 1로, 22번 비트가 1에서 0으로 바뀐 것이다. 이를 바탕으로 CRH 레지스터의 21, 22번 비트는 13번 핀과 관련된 비트라는 것을 알 수 있다.


### 결론 : HAL_GPIO_Init(GPIO_LED_GPIO_Port, &GPIO_InitStruct); 이 문장은 *(0x40011004) = ( *(0x40011004) & ~((3u|12u) << 20u)) | (2u << 20u) 과 완전히 같다.


## HAL_GPIO_Init(GPIO_SW_GPIO_Port, &GPIO_InitStruct);

HAL_GPIO_Init(GPIO_LED_GPIO_Port, &GPIO_InitStruct);와 파라미터가 달라졌고, 이에 따른 함수값들이 달라지지만, 그 구조는 완전히 동일하다.


### 결론 : HAL_GPIO_Init(GPIO_SW_GPIO_Port, &GPIO_InitStruct); 이 문장은 *(0x40010810) = 1, *(0x40010800) = ( *(0x40010800) & ~((3u | 12u) << 0u)) | ((0u + 8u) << 0u); 과 완전히 같다.


## 최종결론

MX_GPIO_Init(); 는 다음 코드와 완전히 동일한 결과를 가져온다.

```C
volatile unsigned int *reg0 = (volatile unsigned int *) 0x40021018;
volatile unsigned int *reg1 = (volatile unsigned int *) 0x40011010;
volatile unsigned int *reg2 = (volatile unsigned int *) 0x40011004;
volatile unsigned int *reg3 = (volatile unsigned int *) 0x40010800;
volatile unsigned int *reg4 = (volatile unsigned int *) 0x40010810; 
// HAL_GPIO_Init(GPIO_SW_GPIO_Port, &GPIO_InitStruct); 에서 사용되는 GPIOA->BSRR의 주소.
volatile unsigned int *reg5 = (volatile unsigned int *) 0x40010808; 
// HAL_GPIO_ReadPin에서 사용되는 GPIOA->IDR의 주소.

*reg0 |= 16;
*reg0 |= 4;

*reg1 = 8192; // SET으로 초기값 설정

*reg2 = (*reg2 & ~((3u|12u) << 20u)) | (2u << 20u);

*reg3 = (*reg3 & ~((3u | 12u) << 0u)) | ((0u + 8u) << 0u);

*reg4 = 1u;
```

또한 기존에 while(1) 내부에서 작성한 동작 코드인

```C
// 0.1초 단위로 깜빡거림
HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, 1);
HAL_Delay(100);
HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, 0);
HAL_Delay(100);

// 버튼을 누르면 켜지고, 떼면 꺼짐
if(HAL_GPIO_ReadPin(GPIO_SW_GPIO_Port, GPIO_SW_Pin))
{
	HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, 1);
}

else
{
	HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, 0);
}

HAL_Delay(100);
```

또한 다음과 같이 작성할 수 있다.

```C
// 0.1초 단위로 깜빡거림
*reg1 = 8192 << 16u;
HAL_Delay(100);
*reg1 = 8192;
HAL_Delay(100);

// 버튼을 누르면 켜지고, 떼면 꺼짐
if((*reg5 & 1) != 0)
{
    *reg1 = 8192;
}

else
{
    *reg1 = 8192 << 16u;
}

HAL_Delay(100);
```

따라서 코드가 다음과 같이 수정된다.

```C
// 수정 전 원본

MX_GPIO_Init();

while (1)
{
	HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, 1);
	HAL_Delay(100);
	HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, 0);
	HAL_Delay(100);
}

// 수정 후
volatile unsigned int *reg0 = (volatile unsigned int *) 0x40021018;
volatile unsigned int *reg1 = (volatile unsigned int *) 0x40011010;
volatile unsigned int *reg2 = (volatile unsigned int *) 0x40011004;
volatile unsigned int *reg3 = (volatile unsigned int *) 0x40010800;
volatile unsigned int *reg4 = (volatile unsigned int *) 0x40010810;
volatile unsigned int *reg5 = (volatile unsigned int *) 0x40010808;

*reg0 |= 16;
*reg0 |= 4;
*reg1 = 8192;
*reg2 = (*reg2 & ~((3u|12u) << 20u)) | (2u << 20u);
*reg3 = (*reg3 & ~((3u | 12u) << 0u)) | ((0u + 8u) << 0u);
*reg4 = 1u;

while (1)
{
    // 0.1초 단위로 깜빡거림
	*reg1 = 8192 << 16u;
    HAL_Delay(100);
    *reg1 = 8192;
    HAL_Delay(100);

    // 버튼을 누르면 켜지고, 떼면 꺼짐
    if((*reg5 & 1) != 0)
	{
	    *reg1 = 8192;
	}

	else
	{
	    *reg1 = 8192 << 16u;
	}

	HAL_Delay(100);
}
```


## 궁금했던 부분

1. 클럭 초기화 과정에서

    - SET_BIT()와 READ_BIT() 사이의 /* Delay after an RCC peripheral clock enabling */ 가 의미하는 바는 뭘까?

    -> 클럭 활성화 비트를 켠 뒤, 실제로 주변장치에 클럭이 공급되기까지 버스 클럭 몇 사이클이 걸린다. 비트를 켜자마자 바로 해당 주변장치(GPIO 등)의 레지스터에 쓰면 그 쓰기가 무시될 수 있다. 그래서 같은 레지스터를 한 번 읽어서(READ_BIT) 앞의 쓰기가 확실히 끝나도록 하고, 그만큼 시간을 버는 것이다. 읽은 값 자체는 필요 없다. (STM32 칩의 알려진 하드웨어 제약 사항을 정리한 에라타(errata) 문서에 관련 내용이 있다.)


    - UNUSED()에 /* To avoid gcc/g++ warnings */ 라는 주석이 붙어있다. 이 함수가 컴파일러 경고를 피하기 위한 용도라는 것은 알겠는데, 왜 컴파일러 경고를 피하기 위해서 이런 형태의 함수가 사용되어야 하는걸까? 그리고 이게 없으면 왜 경고가 발생하는걸까?

    -> tmpreg는 값을 받기만 하고 어디에도 사용되지 않는다. GCC는 이런 변수를 발견하면 "값을 넣었는데 쓰지 않는 변수가 있다(set but not used)"는 경고를 낸다. 실수로 변수를 안 쓴 경우를 잡아주기 위한 경고다. (void)X는 X를 void로 형변환하는 표현으로, "이 변수를 일부러 사용하지 않는 것"이라고 컴파일러에게 알려준다. 그래서 경고가 사라지고, 기계어는 만들어지지 않는다. 또한 tmpreg가 __IO(= volatile)로 선언된 이유는, 사용하지 않는 값이라고 컴파일러가 최적화 과정에서 읽기 동작 자체를 지워버리지 못하게 하기 위해서다. 위의 "읽어서 기다리기"가 사라지면 안 되기 때문이다.


## 이 외에도 궁금한 점들이 남아있지만, 데이터 시트, 레퍼런스 매뉴얼, 회로도 등을 분석함으로써 알아낼 수 있는 내용들이므로 따로 정리하지 않았음.