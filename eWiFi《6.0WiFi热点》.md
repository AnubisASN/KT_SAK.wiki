# eWiFi
## 添加权限<6.0
    <uses-permission android:name="ACTION_MANAGE_WRITE_SETTINGS"/>
    <uses-permission android:name="android.permission.CHANGE_NETWORK_STATE"/>
    <uses-permission android:name="android.permission.WRITE_SETTINGS"/>


### 创建热点：eCreateWifiHotspot(context: Context, SSID: String = "AnubisASN", PSW: String = "anubisasn", HiddenSSID: Boolean = true):String

*说明：eWiFi热点
 * @初始化方法：eCreateWifiHotspot()
 * @param Gcontext: Context；意图
 * @param SSID: String；WiFi名
 * @param PSW: String; WiFi密码
 * @param HiddenSSID: Boolean； 是否隐藏
 * @return Hint:String; 返回提示
 * @设置方法：eCloseWifiHotspot()
 * @param context:Context; 意图
 * @return result:Boolean; 返回提示


### 关闭热点：eCloseWifiHotspot(context: Context): Boolean

*说明：eWiFi热点
 * @设置方法：eCloseWifiHotspot()
 * @param context:Context; 意图
 * @return result:Boolean; 返回提示


### 热点扫描：eGetScanWiFi(context: Context): MutableList<ScanResult>？

*说明：eWiFi扫描
 * @wifi扫描方法：eGetScanWiFi（）
 * @param context:Context; 意图
 * @return mWifiList:MutableList<ScanResult>;信息列表