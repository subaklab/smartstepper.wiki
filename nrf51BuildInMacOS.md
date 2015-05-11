## 환경 설정
 * nRF51-SDK-Zip
  * http://www.nordicsemi.com/eng/Products/Bluetooth-Smart-Bluetooth-low-energy/nRF51822
 * S110-SD-v7
  * 위와 같은 페이지에 있음.
 * GCC ARM Embedded
  * https://launchpad.net/gcc-arm-embedded
  * https://launchpad.net/gcc-arm-embedded/+download
  * ex) gcc-arm-none-eabi-4_8-2014q2-20140609-mac
  * /usr/local/ 에 압축풀기
 * J-Link Software for Mac
  * https://www.segger.com/jlink-software.html

## Compile
 * (SDK location)\nrf51822\Source\templates\gcc\Makefile.posix
  > * GNU_INSTALL_ROOT := /usr/local/gcc-arm-none-eabi-4_8-2014q2
  > * GNU_VERSION := 4.8.3
  > * GNU_PREFIX := arm-none-eabi
 * SDK8.1에서는 ../nRF51_SDK_8.1.0_b6ed55f/components/toolchain/gcc

 * test
  * Heart Rate Monitor application ( (SDK location)/nrf51822/Board/pca10001/s110/ble_app_hrs )
     > * ~ em$ cd <SDK location>/nrf51822/Board/pca10001/s110/ble_app_hrs/gcc
     > * gcc em$ make -f ble_app_hrs.Makefile all
  * <SDK location>/examples/ble_peripheral/ble_app_hrs/pca1028/s110/armgcc/
     > $ make -f Makefile all

## Flash
 * S110 .hex 파일 
     > _build em$ JLinkExe -device nrf51822_xxaa -if swd -speed 4000
     > [...]
     > J-Link>loadbin s110_nrf51822_7.0.0_softdevice.bin 0
     > J-Link>loadbin ble_app_hrs_s110_xxaa.hex 0x16000
     > J-Link>r
     > J-Link>g
     > J-Link>exit
