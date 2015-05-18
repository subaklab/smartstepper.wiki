## BLE Android 구현
 * App 구동을 위한 환경 설정
  * BLE Permission
  * 초기 셋업
 * 동작 구현
   * BLE 장치 찾기
   * GATT Server에 연결
   * BLE Attributes 읽기
   * GATT Noti 받기
   * Client App 닫기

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

##  Setup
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
## BLE 장치 찾기
``` 
/**
 * Activity for scanning and displaying available BLE devices.
 */
public class DeviceScanActivity extends ListActivity {

    private BluetoothAdapter mBluetoothAdapter;
    private boolean mScanning;
    private Handler mHandler;

    // Stops scanning after 10 seconds.
    private static final long SCAN_PERIOD = 10000;
    ...
    private void scanLeDevice(final boolean enable) {
        if (enable) {
            // Stops scanning after a pre-defined scan period.
            mHandler.postDelayed(new Runnable() {
                @Override
                public void run() {
                    mScanning = false;
                    mBluetoothAdapter.stopLeScan(mLeScanCallback);
                }
            }, SCAN_PERIOD);

            mScanning = true;
            mBluetoothAdapter.startLeScan(mLeScanCallback);
        } else {
            mScanning = false;
            mBluetoothAdapter.stopLeScan(mLeScanCallback);
        }
        ...
    }
...
}
``` 

## GATT Server에 연결

## BLE Attribute 읽기

## GATT noti 받기

## Client App 닫기

## 참고
 * https://developer.android.com/guide/topics/connectivity/bluetooth-le.html