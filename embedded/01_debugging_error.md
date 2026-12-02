# STM32 디버깅

## "Could not verify ST device" 오류

### 원인 : ST-LINK GDB 서버가 보드를 거부
CubeIDE가 보드에 올라간 MCU 칩의 식별정보를 확인하는데, 보드마다 조금씩 달라서 ST가 기대하는 정보와 다르면 디버깅이 막힘.

### 해결 : OpenOCD 디버그 서버로 우회
기본 디버거인 ST-LINK GDB server에는 장치 확인 단계가 있어서 여기서 막힘. 확인 단계가 없는 OpenOCD 서버로 우회해서 접속함.

- 기존 : CubeIDE → ST-LINK GDB server 자동 실행 (칩 정보 확인, 실패 시 접속 거부) → ST-Link → 보드
- 변경 : run_openocd.bat으로 OpenOCD 서버 직접 실행 → CubeIDE(GDB)는 localhost:3333으로 접속만 함 → ST-Link → 보드

### 이후 접속 시
run_openocd.bat 실행 → 3333 포트 대기 확인 (창 유지) → CubeIDE 디버그