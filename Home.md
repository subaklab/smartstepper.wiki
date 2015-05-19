## ToDo
 - Android App
  - Android Studio 1.2버전에서 돌아가도록 sample 코드 작업
  - github에 올리기
  - textedit에 받은 정보 표시하도록 
 - Firmware
  - custom service 만드는 방법
  - custom service를 통해 data 주고 받기
 - 앞으로 할일
  - 어떤 모드를 선택할 것인가. GAP? GATT? GAP 숨기는 모드, 
  - 필요한 기능 (Stepper)
   - [[GPIOTE|GPIOTE]]
     - 초기화, 설정, 사용법, 참고 링크
   - [[Timer|Timer]]
     - 초기화, 설정, 사용법, 참고 링크
   - StepperProfile (StepperService(Character: stepCount)))
   - Firmware Debugger 사용법
   - timer, scheduler, event handler, interrupt
 - NRF_GPIOTE->CONFIG[0] = low->high 될때 만 받는 방법
  * low power(?)

 - ble_send fw
  * sequence
  * block diagram
  * custom service (bls_button service 참조)
  * GAP/GATT
  * .... 
 
 - ble_send app
  * 순서
  * 개념
  * event
  
  - 개발환경 통일
    - [[nRF51 SDK V6.1|https://developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v6.x.x/nrf51_sdk_v6_1_0_b2ec2e6.zip]]
    - [[S110 SoftDevice v7.0|https://www.nordicsemi.com/eng/Products/Bluetooth-Smart-Bluetooth-low-energy/nRF51822-Evaluation-Kit]]

## 개발시 고려사항
자주 사용하는 시나리오
 1. Device        ->            Android
  5초마다 온도를 측정             화면에 표시
 2. Android       ->        Device
  버튼으로 LED TurnOn/Off        켜고/끄기
 3. Device        ->           Android
   잠금장치 상태 알림              화면에 상태 표시
 4. Device        ->          Android
   기존 HeartRate Profile 이용
정의해야할 것들
 * UUID
  * Char
   * Attribute (Permission)
 * Timer/Scheduler (Device)
 * Security
 * Timer period
 * UART, GPIO, SPI, I2C...
 * Paring(Advertizing, Broadcast, Paring,)
 * 연결 가능 장치 수
 * Power management (sleep여부, wakeup, 사용가능한 resource)
 * Message Sequence Chart 그리기
 * Biz logic

***
 
- [[작업일지|WorkDiary]]
- [[nrf51822개발환경|nrf51822DevelopmentEnvironment]]