#### 蓝牙BLE开发文档

蓝牙ble连接管理框架，已经包含在框架中

Android蓝牙框架（权限，开关，搜索，连接，指令发送，读取，解析）
## Android蓝牙框架
### 类的定义：
BleManager：一个app只维护一个BleManager，定义到application中即可。
``` java
public BleManager bleManager = new BleManager()
```
BleBlueTooth：表示一次连接，一个设备的连接，包含连接，重连，关闭连接，连接状态表示，写入指令，设置返回给页面的回调。
``` java
BleBlueTooth bleBlueTooth = new BleBlueTooth(this);
```
BleAdapter:数据适配器，需要在它的子类中实现，获取蓝牙设备返回的数据，并进行解析，最终将结果返回给界面。
``` java
//获取一个BleAdapter
bleAdapter = new BleAdapter();
bleBlueTooth.setBleAdapter(bleAdapter);
```
BleMessage：蓝牙设备的状态，以及一些数据的返回，通过Handler发送给页面，这里定义了一些基本的message，你可以继承这个类实现扩展。
``` java
public class BleMessage {

    /**蓝牙权限申请*/
    public static final int MSG_BLE_REQUEST_CODE = 1;

    /**蓝牙打开*/
    public static final int  MSG_BLE_ENABLE_REQUEST_CODE = 2;

    /**连接状态 连接成功*/
    public static final int MSG_CONNECT_RESULT_CONNECTED = 3;

    /**连接状态 连接失败*/
    public static final int MSG_CONNECT_RESULT_DISCONNECTED = 4;

    /**连接状态 服务找到*/
    public static final int MSG_CONNECT_RESULT_CONNECT_SERVICES_OK = 5;

    /**连接状态 服务发现失败*/
    public static final int MSG_CONNECT_RESULT_CONNECT_SERVICES_FAIL = 6;

    /**连接状态 服务发现成功*/
    public static final int MSG_CONNECT_RESULT_NO_SERVICES = 7;

    /**连接超时*/
    public static final int MSG_CONNECT_BLE_TIMEOUT = 8;

    /**指令超时*/
    public static final int MSG_RESULT_BLE_TIMEOUT = 9;

    /**连接状态  未发现设备*/
    public static final int MSG_CONNECT_RESULT_NO_DEVICE = 10;

}
```
BleRequestConfig：蓝牙管理中的配置类，包含一些默认值，可以在使用前进行修改，静态的，可以直接修改。
``` java
public class BleRequestConfig {

    /** 扫描时间*/
    public static int scanTimeout = 10000;

    /** 连接超时时间*/
    public static int connectTimeout = 10000;

    /** 指令超时时间*/
    public static int readTimeout = 10000;

    /** 扫描的service过滤*/
    public UUID[] scanService = null;

}
```
BleHexUtils:蓝牙的指令，都是16进制方式表示的，所以这里都是会用到的数据转换函数。
### 蓝牙管理器初始化
在manager init函数中，会自动判断权限，和蓝牙打开开关，所以需要在activity中实现回调。
``` java
bleManager.init(this, new BleInitCallback() {
	@Override
	public void success() {
		searchBt();
	}

	@Override
	public void fail(int code, String message) {
		Toast.makeText(DeviceConnectActivity.this, message, Toast.LENGTH_SHORT).show();
	}
});
public void onRequestPermissionsResult(int requestCode, String permissions[], int[] grantResults) {
        switch (requestCode) {
            case BleMessage.MSG_BLE_REQUEST_CODE: {
                // 如果请求被拒绝，那么通常grantResults数组为空
                if (grantResults.length > 0
                        && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                    //申请成功
                    bleManager.init(this, new BleInitCallback() {
                        @Override
                        public void success() {
                            //初始化成功
                            searchBt();
                        }

                        @Override
                        public void fail(int code, String message) {
                            Toast.makeText(DeviceConnectActivity.this, message, Toast.LENGTH_SHORT).show();
                        }
                    });
                } else {
                    //申请失败
                    AbToastUtil.showToast(this,"蓝牙权限申请失败！");
                    finish();
                }
                return;
            }
        }
    }

    @Override
    protected void onActivityResult(int requestCode, int resultCode, Intent data) {
        if(requestCode == BleMessage.MSG_BLE_ENABLE_REQUEST_CODE && resultCode == RESULT_OK){
            //打开蓝牙成功
            searchBt();
        }
    }
```
### 搜索设备
``` java
bleManager.scan(DeviceConnectActivity.this, new BleScanCallback() {
       @Override
       public void success(BluetoothDevice device,int rssi) {
            //搜索到设备，自己定义个List，维护一下，记得如果找到你要的设备后停止搜索
            bleManager.stopScan();
       }

       @Override
       public void fail(int code, String message) {
            //没搜索到就提示
       }
 });
```
### 连接设备
``` java
BleBlueTooth bleBlueTooth = new BleBlueTooth(this);
bleBlueTooth.setConnectHandler(connectHandler);
bleBlueTooth.setResultHandler(resultHandler);

//获取一个BleAdapter
bleAdapter = new BleAdapter();
bleBlueTooth.setBleAdapter(bleAdapter);

bleBlueTooth.connect(device, new BleConnectCallback() {
       @Override
       public void fail(int code, String message) {
            //连接失败   
       }
});

bleManager.addBlueTooth(bleBlueTooth);
```
### 增加到管理器中
``` java
bleManager.addBlueTooth(bleBlueTooth);
```
### 发送指令
``` java
blueTooth.writeData("00 01 00", new BleWriteCallback() {
	@Override
	public void success() {

	}

	@Override
	public void fail(int code, String message) {
		//失败
		if (resultHandler != null) {
			Message msg = resultHandler.obtainMessage(BleMessage.MSG_RESULT_BLE_TIMEOUT, "指令未响应");
			resultHandler.sendMessage(msg);
		}
	}
});
```
### 设置监听
最后页面上需要定义的2个Handler 一个处理连接状态监听，一个处理指令返回的结果监听，可以监听连接超时，指令超时等
``` java
public Handler connectHandler = new Handler() {
	@Override
	public void handleMessage(Message msg) {
		switch (msg.what) {
			case BleMessage.MSG_CONNECT_RESULT_CONNECTED:
				break;
			case BleMessage.MSG_CONNECT_RESULT_CONNECT_SERVICES_OK:
				//连接服务成功
				break;
			case BleMessage.MSG_CONNECT_RESULT_DISCONNECTED: 
				break;
		}
	}
};

public Handler resultHandler = new Handler() {
	@Override
	public void handleMessage(Message msg) {
		switch (msg.what) {
			case YOUR_MESSAGE_KEY:
				break;
			
		}
	}
};
```
### 数据接收
继承BleAdapter实现onReceiveValue(byte[] data)接收数据进行解析
``` java
public void onReceiveValue(byte[] data){}
```
### 关闭所有连接
``` java
bleManager.stopAllDevice();
```
