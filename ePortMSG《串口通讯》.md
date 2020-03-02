# ePortMessage
 *类说明：串口通讯封装开发库


    /**
     * 方法说明：串口数据发送
     * @调用方法：sendMSG()
     * @param mAcitvity: Activity；活动
     * @param msg: Any ;String or ByteArray 信息
     * @param mPATH: String；串口名
     * @param BAUDRATE：Int；波动
     * @param callback：: ICallBack?=null;接收回调
     * @return: Boolean
     */

### 调用：sendMSG(activity: Activity,  msg: Any = "A", mPATH: String = "/dev/ttyS3", BAUDRATE: Int = 9600,callback: ICallBack?=null): Boolean


 * 方法说明：串口数据监听
 * @调用方法：getMSG()
 * @param mAcitvity: Activity；活动
   * @param  callback: ICallBack；消息回调
 * @param mPATH: String；串口名
 * @param BAUDRATE：Int；波动
 * @return: Boolean

### 调用：getMSG(activity: Activity,callback: ICallBack, mPATH: String = "/dev/ttyS3", BAUDRATE: Int = 9600): Boolean


 * 方法说明：关闭串口
 ### 调用：closeMSG()
