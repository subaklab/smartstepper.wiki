# Radio

하드웨어 구성
![Radio Block Diagram](https://i.imgur.com/JI7guo8.png)

TX 패킷 Sequence 
![Radio Transmit Sequence](https://i.imgur.com/KTfl4s7.png)

RX 패킷 Sequence
![Radio Receive Sequence](https://i.imgur.com/VnY5bb0.png)

## S110 (BLE Software Stack)
 - BLE를 사용하기 위해서 Radio장치 위에 SoftDevice(S110)을 구성.

참고:
 - [S110 nRF51822 SoftDevice Specification v1.1](https://www.nordicsemi.com/eng/nordic/download_resource/20338/7/85997645)
 - [Introduction to S110 SoftDevice](https://devzone.nordicsemi.com/documentation/nrf51/4.4.1/Introduction_to_the_S110_SoftDevice_v1.0.pdf)
 - [Creating Bluetooth® Low Energy Applications Using nRF51822](https://www.nordicsemi.com/eng/nordic/download_resource/24020/3/2066803)

### S110 시스템 구조

![](https://i.imgur.com/NrBQK8T.png)

특성: 
 - Bluetooth Core Specification에서 정한 스펙에 따라 API를 모델링.
 - Event Driven 구조: SVC(Supervisor Calls) handler를 사용

### S110 코드 분석

```
ble.h      : 기본 자료구조. (설정값, 이벤트 자료구조, )
ble_gap.h  : Generric Access Profile (연결, Advertising 관련 자료구조, 이벤트
자료구조, SVC에 함수 등록)
ble_gatt.h
ble_gattc.h
ble_gatts.h
l2xx.h
```

#### S110 and SVC (Supervisor Calls)

S110은 BLE 이벤트가 발생하면 SVC에 등록된 함수가 실행이 되는구조. 

SVC?
   - SVC: 특권이 있는 명령을 콜하기 위해서 사용
   - SVC 콜이 되면 기본 레지스터(R0..R3 R12 LR PC xPSR)이 스택에 저장이 된다.
   
##### SVCALL SVC에 함수 등록 하기 

```
SVCALL(SD_BLE_GAP_RSSI_START, uint32_t, sd_ble_gap_rssi_start(uint16_t conn_handle));
```

SVCALL을 하면 무슨일이 벌어지나?

모든 이벤트는 어플리케이션으로 넘긴다. 
ble_evt_dispatch()로 들어오도록 설정하기위해서 다음과 같이 초기화
```
err_code = softdevice_ble_evt_handler_set(ble_evt_dispatch);
```

https://developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v8.x.x/doc/8.0.0/s110/html/a00947.html#gae54951e939156d5f05fa4d27fed1dc65


### 버퍼관리

.. 추가 필요
BLE_EVT_TX_COMPLETE 

### S110 메모리 레이아웃

![](https://i.imgur.com/Lzpobks.png)

----

## S110 예제(Button Led Service) 코드 분석

https://github.com/NordicSemiconductor/nrf51-ble-app-lbs/blob/master/main.c

[main.c 해설](http://htmlpreview.github.io/?https://github.com/subaklab/smartstepper/blob/master/ble_app_bleexample/annotated-source/main.html)

### 어플리케이션 (main.c)

```
Main init:
    Init Periperal() // timer, gpio ...
    BLE Stack init()
    Gap init()
    Services init() // lbs service init
    Advertising init()
    Connection Parameters init()
    Security Parameters init()
    Advertising start()
    while (1):
        process execute()
        sd_app_evt_wait() // power manage.  Wait For Event that permits the processor to enter
    a low-power state until one of a number of events occurs.

BLE Stack init:
    SOFTDEVICE_HANDLER_INIT() // Initialize the SoftDevice handler module
    sd_ble_enable() // Enable BLE stack 
    sd_ble_gap_address_get()
    sd_ble_gap_address_set()
    softdevice_ble_evt_handler_set() // Register with the SoftDevice handler(on_ble_evt) module for BLE events.
    softdevice_sys_evt_handler_set() // Register with the SoftDevice handler(sys_evt_dispatch) module for System (SOC) events.

Gap init:
    BLE_GAP_CONN_SEC_MODE_SET_OPEN()
    sd_ble_gap_device_name_set()
    sd_ble_gap_ppcp_set()

Service init:
    Custom service init() // lbs service 

Advertising init:
    ble_advdata_set()

Connection Parameters init:
    ble_conn_params_init()

Security Parameters init:
    set m_sec_params;

Advertising start:
    sd_ble_gap_adv_start()

On Ble Event Handler: 
이벤트가 발생하면 등록된 이벤트 디스패쳐에서 다음 1, 2, 3을 실행한다. 

1. on_ble_evt() // Function for handling the Application's BLE Stack events.
    switch ble_gap_event_id:
        case BLE_GAP_EVT_CONNECTED: // Connection established.
        case BLE_GAP_EVT_DISCONNECTED: // Disconnected from peer.
        case BLE_GAP_EVT_SEC_PARAMS_REQUEST: // Request to provide security parameters.
        case BLE_GATTS_EVT_SYS_ATTR_MISSING: // A persistent system attribute access is pending, awaiting a sd_ble_gatts_sys_attr_set().
        case BLE_GAP_EVT_AUTH_STATUS: // Authentication procedure completed with status.
        case BLE_GAP_EVT_SEC_INFO_REQUEST: // Request to provide security information.
        case BLE_GAP_EVT_TIMEOUT: // Timeout expired.

2. ble_conn_params_on_ble_evt() // Connection event handler
Handles all events from the BLE stack that are of interest to this module.

    switch (p_ble_evt->header.evt_id)
        case BLE_GAP_EVT_CONNECTED:
            on_connect(p_ble_evt);
            break;
        case BLE_GAP_EVT_DISCONNECTED:
            on_disconnect(p_ble_evt);
            break;
        case BLE_GATTS_EVT_WRITE:
            on_write(p_ble_evt);
            break;
        case BLE_GAP_EVT_CONN_PARAM_UPDATE:
            on_conn_params_update(p_ble_evt);

3. ble_lbs_on_ble_evt() // Service event handler

    switch (p_ble_evt->header.evt_id)
        case BLE_GAP_EVT_CONNECTED:
            on_connect(p_lbs, p_ble_evt);
            break;
        case BLE_GAP_EVT_DISCONNECTED:
            on_disconnect(p_lbs, p_ble_evt);
            break;
        case BLE_GATTS_EVT_WRITE:
            on_write(p_lbs, p_ble_evt);
            break;

////

On Sys Event Handler:

sys_evt_dispatch()
    pstorage_sys_event_handler(sys_evt); // Handles Flash Access Result Events. 

```


## 서비스 만들기 (ble_lbs.c)

https://github.com/NordicSemiconductor/nrf51-ble-app-lbs/blob/master/ble_lbs.c

[ble_lbs 해석](http://htmlpreview.github.io/?https://github.com/subaklab/smartstepper/create/master/ble_app_bleexample/annotated-source/ble_lbs.html)

### 1. 서비스 구조체 구성. 

```
typedef struct ble_lbs_s
{
    uint16_t                    service_handle;
    ble_gatts_char_handles_t    led_char_handles;
    ble_gatts_char_handles_t    button_char_handles;
    uint8_t                     uuid_type;
    uint16_t                    conn_handle;
    ble_lbs_led_write_handler_t led_write_handler;
} ble_lbs_t;
```

### 2. 서비스 초기화  (main.c에서 실행)

```
ble_lbs_init(ble_lbs_t * p_lbs, const ble_lbs_init_t * p_lbs_init)
    Initialize service structure; init connection handler and service handler.
    sd_ble_uuid_vs_add() // Add a Vendor Specific UUID
    sd_ble_gatts_service_add() // Add a service
    Add characteristic
     - button_char_add
     - led_char_add
```

2-1 characteristic 등록 자세히
```
Add characteristic:

 LED characteristic:

   Set permission
     BLE_GAP_CONN_SEC_MODE_SET_OPEN() //read
     BLE_GAP_CONN_SEC_MODE_SET_OPEN() //write
   Set Characteristic metadata
   Set Attribute metadata
   Set Attribute 
   sd_ble_gatts_characteristic_add // service_handler, Characteristic_md,  Attribute, button_handler

 Button characteristic:
   Set permission
     BLE_GAP_CONN_SEC_MODE_SET_OPEN() //read
     BLE_GAP_CONN_SEC_MODE_SET_NO_ACCESS() //write   
   Set Characteristic metadata
   Set Attribute metadata
   Set Attribute 
   sd_ble_gatts_characteristic_add // service_handler, Characteristic_md, Attribute, button_handler
```

### 3. LED 이벤트 실행 흐름
ble_lbs_init 서비스 초기화 할때, p_lbs_init 인자로 led 이벤트 핸들러 등록한다. 
버튼은 등록하지 않는다.
ble 클라이언트가 LED 이벤트 데이터를 보내면, 등록한 led 이벤트 핸들러를 실행한다.

### 4. 버튼 이벤트 실행 흐름 (main.c 에서 실행)
gpio 인터럽트로 버튼 이벤트가 발생하면, ```sd_ble_gatts_hvx() // Handle Value Confirmation.``` 콜하여 ble 클라이언트에 버튼 이벤트 데이터를 보낸다. 

----

## BLE 이벤트 처리는 어떻게 해야하나?
 
-> 프로파일 종류에 따라서 메시지 메세지 시퀀스 차트 를 읽어보고 코딩한다.

자주 사용하는것을 모아야 겠다. 

## GAP Pairing: Just works

https://developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v8.x.x/doc/8.0.0/s110/html/a00883.html

![](https://developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v8.x.x/doc/8.0.0/s110/html/msc_inline_mscgraph_8.png)

## Interrupt-driven Event Retrieval

https://developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v8.x.x/doc/8.0.0/s110/html/a00874.html

![](https://developer.nordicsemi.com/nRF51_SDK/nRF51_SDK_v8.x.x/doc/8.0.0/s110/html/msc_inline_mscgraph_1.png)

# 참고: 
 - bluez: http://hiro99ma.blogspot.kr/search/label/ble
 - ble ios코드: https://github.com/hirokuma/nrf51822_templete/blob/master/ble_ios.c
  - nrf51822 http://bril-tech.blogspot.jp/2014/05/bluetoothsmartmbed-1.html
  - http://yegang.hatenablog.com/archive/category/BLEを使う