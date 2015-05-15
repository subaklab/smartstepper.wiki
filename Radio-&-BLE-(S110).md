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
 - (Introduction to S110 SoftDevice)[https://devzone.nordicsemi.com/documentation/nrf51/4.4.1/Introduction_to_the_S110_SoftDevice_v1.0.pdf]
 - [Creating Bluetooth® Low Energy Applications Using nRF51822](https://www.nordicsemi.com/eng/nordic/download_resource/24020/3/2066803)

### S110 구조

![](https://i.imgur.com/NrBQK8T.png)

 - Bluetooth Core Specification에서 정한 스펙에 따라 API를 모델링.
 - SVC(Supervisor Calls) handler를 사용
   - SVC: 특권이 있는 명령을 콜하기 위해서 사용
   - SVC 콜이 되면 기본 레지스터(R0..R3 R12 LR PC xPSR)이 스택에 저장이 된다.

### S110 초기화

![](https://i.imgur.com/xRpGERa.png)

     
