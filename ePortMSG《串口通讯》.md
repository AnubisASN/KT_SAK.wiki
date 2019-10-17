# ePortMessage
 *类说明：串口通讯封装开发库


 *方法说明：串口数据发送
 * @调用方法：sendMSG()
 * @param mAcitvity: Activity；活动
 * @param msg: String or ByteArray；信息
 * @param mPATH: String；串口名
 * @param BAUDRATE：Int；波动
 * @return: Boolean

### 调用：ePortMSG.sendMSG(this@MainActivity, MSG.toByteArray(), "/dev/ttyS3", BAUDRATE: Int = 9600):Boolean


 * 方法说明：串口数据监听
 * @调用方法：getMSG()
 * @param mAcitvity: Activity；活动
 * @param  mHandle: Handler；消息回调
 * @param mPATH: String；串口名
 * @param BAUDRATE：Int；波动
 * @return: Boolean

### 调用：ePortMSG.getMSG(activity: Activity, mHandle: Handler, mPATH: String = "/dev/ttyS3", BAUDRATE: Int = 9600): Boolean



 * 方法说明：打开串口
 * @param mAcitvity: Activity；活动

 ### 调用：openPort(activity: Activity)



 * 方法说明：关闭串口
 ### 调用：closeMSG()
