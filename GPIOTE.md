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

## GPIOTE
  taks + event = GPIO pin 접근
  각 GPIOTE channel은 하나의 pin에 할당

  * task
   * Set
   * Clear
   * Toggle
  * event
   * Rising edge
   * Falling edge
   * Any change

 * pin event와 task
  * GPIOTE 모듈은 많은 task와 event를 가진다. 
  * IN[n] event : 개별 pin의 입력에 변경이 있을 때 발생
  * OUT[n] task : 개별 pin에 write에 사용. 
  * CONFIG[n] register : task와 event 설정. 모든 OUT[n]과 IN[n] 쌍으로 연결시킴
  * OUT[n] task와 IN[n] event는 pin에 동작하도록 구성하는 경우 pin은 GPIOTE module에서 write해야한다.
  * 일반 GPIO pin으로 write를 하는 경우 아무 일도 발생하지 않음
  * OUT[n] task나 IN[n] event가 pin n으로 설정하면 pin의 output 값은 GPIOTE module에 의해서 update된다.
  * pin의 output 값은 pin이 GPIOTE에 의해서 제어되는 경우 수동으로 설정 불가
  * GPIOTE가 pin에서 연결이 끊어지면 CONFIG[n] register에 있는 MODE filed를 보고 관련된 pin은 GPIO 모듈에서 지정한 설정한 값과 output을 얻게 된다
  
  PGPIOTE channel은 task로서 pin에 동작하도록 구성할 때, pin의 초기 값은 CONFIG[n]의 OUTINIT field에 설정한다.

 * Port event
  * PORT는 event다.
  * GPIO DETECT 신호를 이용해서 여러 input pin에서 생성가능.
  * DETECT 신호의 rising edge에서 생성된다.
  * IDLE 상태에서도 발생!
 * Task and events pin configuration
  * 각 GPIOTE channel <->하나의 physical GPIO pin (CONFIG.PSEL이 연결)
  * 
   
참고 : https://www.google.co.kr/url?sa=t&rct=j&q=&esrc=s&source=web&cd=10&ved=0CGYQFjAJ&url=https%3A%2F%2Fwww.bluetooth.org%2Fko-kr%2FDocuments%2FShenzhen%2520Noridc_BLE%2520sensor%2520app.pdf&ei=cZRVVdqxIMTX8gXYnoHAAg&usg=AFQjCNGWXGBXZnNtaiaMifb0XcbFRyQM0g&bvm=bv.93564037,d.dGc&cad=rjt
  