## Custom UUID in BLE
 * http://stackoverflow.com/questions/10243769/what-range-of-bluetooth-uuids-can-be-used-for-vendor-defined-profiles

 * UUID
  * Service
  * Char 설정하기
  * 가능한 UUID 값의 범위는?
  * class로 관리하면 좋을 듯

 * char 쓰기
  * ch.setValue(dataToWrite);
  * BluetoothGattCallback의 onCharacteristicWrite에 정의
  * connect 시에 해당 서비스에 대한 BluetoothGattCallback을 등록시킨다.
  * mBluetoothGatt.writeCharacteristic(ch);
   * 이에 대한 응답으로 onCharacteristicWrite가 호출. success/fail에 따른 처리
    public void onCharacteristicWrite(BluetoothGatt gatt, BluetoothGattCharacteristic characteristic, int status) {
            String deviceName = gatt.getDevice().getName();
            String serviceName = BleNamesResolver.resolveServiceName(characteristic.getService().getUuid().toString().toLowerCase(Locale.getDefault()));
```java 
            String charName = BleNamesResolver.resolveCharacteristicName(characteristic.getUuid().toString().toLowerCase(Locale.getDefault()));
            String description = "Device: " + deviceName + " Service: " + serviceName + " Characteristic: " + charName;

            // we got response regarding our request to write new value to the characteristic
            // let see if it failed or not
            if(status == BluetoothGatt.GATT_SUCCESS) {
                mUiCallback.uiSuccessfulWrite(mBluetoothGatt, mBluetoothDevice, mBluetoothSelectedService, characteristic, description);
            }
            else {
                mUiCallback.uiFailedWrite(mBluetoothGatt, mBluetoothDevice, mBluetoothSelectedService, characteristic, description + " STATUS = " + status);
            }
        };
``` 