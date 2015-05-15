## BLE Permission
 * BLE 허용
``` 
<uses-permission android:name="android.permission.BLUETOOTH"/>
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN"/>
``` 

 * BLE 지원하는 장치만 동작하도록
``` 
<uses-feature android:name="android.hardware.bluetooth_le" android:required="true"/>
``` 

 * Setup
  * BluetoothAdapter
``` 
// BT adapter를 초기화
final BluetoothManager bluetoothManager =
        (BluetoothManager) getSystemService(Context.BLUETOOTH_SERVICE);
mBluetoothAdapter = bluetoothManager.getAdapter();
``` 
  * BLE Enable
``` 
private BluetoothAdapter mBluetoothAdapter;
...
//BT를 enable하는 permission 요구 대화창이 표시되도록 한다.
if (mBluetoothAdapter == null || !mBluetoothAdapter.isEnabled()) {
    Intent enableBtIntent = new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
    startActivityForResult(enableBtIntent, REQUEST_ENABLE_BT);
}
``` 