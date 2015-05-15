#  nRF51822 Timer 사용
초기화, 설정, 사용법, 참고 링크
참고: 
 - nRF51822 datasheet https://www.nordicsemi.com/eng/content/download/13358/214991/file/nRF51822_PS%20v3.1.pdf
 - nRF51 Series Reference Manual 3.0 https://www.nordicsemi.com/eng/nordic/download_resource/20337/12/96036426

# 크게 두가지 종류로 구성 
 - Timer: One 32 bit and two 16 bit timers with counter mode
 - RTC: Real Timer Counter

## Timer
 - HFCLK high-frequency clock sourse (External Cristal or Inter RC Osc)에서 동작. 
 - 4비트 prescaler로 클럭을 나눈다. 
 - Timer0(8/16/24/32) Timer1(8/16) Timer2(8/16) 3종
 - 각각 4개의 Compare registers.



![Timer Block Diagram](https://i.imgur.com/t42GGtC.png)

초기화/ 설정
 1. Set Timer mode (Timer Mode/ Counter Mode)
 2. Clear Timer Tasks
 3. Set Prescaler (if prescaler 0, run 16mhz timer)
 4. Set Bit mode for count resolution(8/16/24/32)
 5. Set Compare Register 0, 1
 6. Enable Interrrupt for Timer 
 7. Start Timer

예제 코드: [참고](https://github.com/NordicSemiconductor/nrf51-TIMER-examples/blob/master/timer_example_timer_mode/main.c)
```
// Timer2를 카운터 모드로, prescaler는 6, 16비트 해상도에, Compare Register는
2개 사용.
void start_timer(void)
{
  NRF_TIMER2->MODE = TIMER_MODE_MODE_Timer;  // Set the timer in Counter Mode
  NRF_TIMER2->TASKS_CLEAR = 1;               // clear the task first to be usable for later
  NRF_TIMER2->PRESCALER = 6;                             //Set prescaler. Higher number gives slower timer. Prescaler = 0 gives 16MHz timer
  NRF_TIMER2->BITMODE = TIMER_BITMODE_BITMODE_16Bit;		 //Set counter to 16 bit resolution
  NRF_TIMER2->CC[0] = 25000;                             //Set value for TIMER2 compare register 0
  NRF_TIMER2->CC[1] = 5;                                 //Set value for TIMER2 compare register 1
		
  // Enable interrupt on Timer 2, both for CC[0] and CC[1] compare match events
  NRF_TIMER2->INTENSET = (TIMER_INTENSET_COMPARE0_Enabled << TIMER_INTENSET_COMPARE0_Pos) | (TIMER_INTENSET_COMPARE1_Enabled << TIMER_INTENSET_COMPARE1_Pos);
  NVIC_EnableIRQ(TIMER2_IRQn);
		
  NRF_TIMER2->TASKS_START = 1;               // Start TIMER2
}
```


사용 
```
void TIMER2_IRQHandler(void) 
{
    // Check Occur Event for Compare Register[0..3]
    // Clear Compare Register Event
    // Run Event Handle Job
}
``` 

 - Counter Mode와 Timer Mode의 차이?
  - Counter Mode는 *외부에서 Conter Trigger가 발생* 할때만 타이머의 내부 Counter
Register가 증가
  - Timer Mode는 *내부 타이머의 주파수에 따라서 틱이 발생* 할때마다 타이머 내부
    Counter Register를 증가

Counter Mode의 경우 외부에서 Counter Trigger 하는 방법

```
		NRF_TIMER2->TASKS_COUNT = 1;        //Increment the timer
```




## RTC
 - LFCLK low-frequency clock source(32.758k) 에서 동작.
 - 24bit COUNTER
 - 12bit prescaler
 - tick event generator for low power, tickless RTOS
 - RTC0, RTC1 2종. 
 - RTC0(3개 Compare registers), RTC1(4개 Compare registers)

---
## app_timer.c 분석

RTC1을 사용하여  여러개의 timer를 제공.

 - app_timer_create()
```
    uint32_t app_timer_create(app_timer_id_t *            p_timer_id,
                          app_timer_mode_t            mode,
                          app_timer_timeout_handler_t timeout_handler)
```

 - app_timer_start();
```
   uint32_t app_timer_start(app_timer_id_t timer_id, uint32_t timeout_ticks, void * p_context)
```

 - app_timer_stop();
```
   uint32_t app_timer_stop(app_timer_id_t timer_id)
```

## 2개의 타이머 초기화
```
static void timers_init(void)
{
    uint32_t err_code;

    // Initialize timer module.
    APP_TIMER_INIT(APP_TIMER_PRESCALER, APP_TIMER_MAX_TIMERS, APP_TIMER_OP_QUEUE_SIZE, false);

    // Create timers.
    err_code = app_timer_create(&m_battery_timer_id,
                                APP_TIMER_MODE_REPEATED,
                                battery_level_meas_timeout_handler);
    APP_ERROR_CHECK(err_code);

    err_code = app_timer_create(&m_heart_rate_timer_id,
                                APP_TIMER_MODE_REPEATED,
                                heart_rate_meas_timeout_handler);
    APP_ERROR_CHECK(err_code);
}
```

## 2개 타이머 시작
```
static void application_timers_start(void)
{
    uint32_t err_code;

    // Start application timers
    err_code = app_timer_start(m_battery_timer_id, BATTERY_LEVEL_MEAS_INTERVAL, NULL);
    APP_ERROR_CHECK(err_code);

    err_code = app_timer_start(m_heart_rate_timer_id, HEART_RATE_MEAS_INTERVAL, NULL);
    APP_ERROR_CHECK(err_code);
}
```

## 타이머 핸들러
```
static void battery_level_meas_timeout_handler(void * p_context)
{
    UNUSED_PARAMETER(p_context);
    battery_start();
}

static void heart_rate_meas_timeout_handler(void * p_context)
{
    uint32_t err_code;

    UNUSED_PARAMETER(p_context);

    err_code = ble_hrs_heart_rate_measurement_send(&m_hrs, m_cur_heart_rate);

    if (
        (err_code != NRF_SUCCESS)
        &&
        (err_code != NRF_ERROR_INVALID_STATE)
        &&
        (err_code != BLE_ERROR_NO_TX_BUFFERS)
        &&
        (err_code != BLE_ERROR_GATTS_SYS_ATTR_MISSING)
    )
    {
        APP_ERROR_HANDLER(err_code);
    }
}
```

 




