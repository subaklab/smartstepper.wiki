## GPIOTE Handler
  * 여러 module('users')들이 GPIOTE interrupt를 공유 가능하도록 한다.
  * user에게 event를 생성하는 pin들의 집합을 정의
  * GPIOTE interrupt가 발생하면 GPIOTE interrupt handler는 해당 pin이 생성한 event에 대한 event handler 호출
  * GPIOTE user는 pin에 대한 config 작업을 해야한다. (SENSE field는 예외. GPIO_PIN_CNF_SENSE_Disabled로 초기화)
  * 해당 PIN이 LOW->HIGH, HIGH->LOW, 둘다 될 때 event가 생성될 것인지를 설정해야한다.

## LED 토글
 * ![LED Toggle Flow](https://raw.githubusercontent.com/subaklab/smartstepper/master/images/wiki/ledtoggleflow.jpg)
 * 200ms마다 led on/off 방법
 * GPIOTE interrupt handler 에서 직접 호출

## 코드 동작
  * APP_GPIOTE_INIT(APP_GPIOTE_MAX_USERS); 호출
  * led_start
    * nrf_gpio_cfg_output(ADVERTISING_LED_PIN_NO);
    * nrf_gpiote_task_config(GPIOTE_CHAN_FOR_LED_TASK, ADVERTISING_LED_PIN_NO, NRF_GPIOTE_POLARITY_TOGGLE, NRF_GPIOTE_INITIAL_VALUE_HIGH);
   * 이거 설정안하면 어떻게 되나?

## 참조
- https://devzone.nordicsemi.com/documentation/nrf51/4.4.0/html/group__foftt__nrf__gpiote__example.html
- https://developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v8.x.x/doc/8.1.0/s110/html/a00978.html
- http://answerofgod.tistory.com/entry/nRF51-DK-%EC%98%88%EC%A0%9C-5-GPIOTE
- 용어
  -  EEP(Event End-Point), TEP(Task End-Point)
