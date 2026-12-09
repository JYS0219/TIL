## MX_GPIO_Init() 분석

초기화 함수 중 하나인 MX_GPIO_Init() 함수를 분석하여 해당 함수가 결국 어떤 동작을 하기 위해 존재하는지 분석해보았다.

위 함수는 크게 3가지로 분리해볼 수 있다.

1. 클럭 공급하기
    - __HAL_RCC_GPIOC_CLK_ENABLE();
    - __HAL_RCC_GPIOA_CLK_ENABLE();

2. 출력 설정하기
    - HAL_GPIO_WritePin(GPIO_LED_GPIO_Port, GPIO_LED_Pin, GPIO_PIN_SET);

3. 설정 저장하기
    - HAL_GPIO_Init(GPIO_LED_GPIO_Port, &GPIO_InitStruct);

위 세 함수를 분석하여 MX_GPIO_Init() 함수 없이 직접 코드를 작성하여 GPIO를 제어해보았다.


## 