# Radio 

구성
![Radio Block Diagram](https://i.imgur.com/JI7guo8.png)

TX Sequence 
![Radio Transmit Sequence](https://i.imgur.com/KTfl4s7.png)

RX Sequence
![Radio Receive Sequence](https://i.imgur.com/VnY5bb0.png)

## BLE

 - Radio 주변장치 위에 S110SoftDevice 사용

참고:

 - [S110 nRF51822 SoftDevice Specification v1.1](https://www.nordicsemi.com/eng/nordic/download_resource/20338/7/85997645)
 - [Introduction to S110 SoftDevice)[https://devzone.nordicsemi.com/documentation/nrf51/4.4.1/Introduction_to_the_S110_SoftDevice_v1.0.pdf]
 - [Creating Bluetooth® Low Energy Applications Using nRF51822](https://www.nordicsemi.com/eng/nordic/download_resource/24020/3/2066803)

### S110 구조

![](https://i.imgur.com/NrBQK8T.png)

 - Bluetooth Core Specification에서 정한 스펙에 따라 API를 모델링.
 - Event Driven 구조: SVC(Supervisor Calls) handler를 사용
   - SVC: 특권이 있는 명령을 콜하기 위해서 사용
   - SVC 콜이 되면 기본 레지스터(R0..R3 R12 LR PC xPSR)이 스택에 저장이 된다.

### S110 초기화

![](https://i.imgur.com/xRpGERa.png)

 1. sd_softdevice_enable(clock, assert_handler);
 2. sd_nvic_EnableIRQ(SD_EVENT_IRQn)


### s110 코드 분석

```
ble.h      : 기본 자료구조. (설정값, 이벤트 자료구조, )
ble_gap.h  : Generric Access Profile (연결, Advertising 관련 자료구조, 이벤트
자료구조, SVC에 함수 등록)
```

이벤트가 발생하면 SVC에 등록된 함수가 실행이 되는구조. 

SVCALL svc에 함수 등록 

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

### s110 메모리 사용

![](https://i.imgur.com/Lzpobks.png)
