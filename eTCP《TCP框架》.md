# 类说明：TCP通讯封装
    //回调接口
    interface ICallBack

    //消息封装类
    data class receiveMSG(var address: String, var code: Int? = null, var msg: String? = null)


# 客户端模式
    val HANDLER_FAILURE_CODE = -1  //连接失败
    val HANDLER_ERROR_CODE = -2   //连接错误
    val HANDLER_CLOSE_CODE = 0     //关闭连接
    val HANDLER_CONNECT_CODE = 1  //连接成功
    val HANDLER_MSG_CODE = 2    //接收消息

    //客户端多线程管理
    val eClientHashMap: HashMap<String, Socket?> = HashMap()


    /**
     * 说明：TCP客户端连接
     * @方法suspend： eSocketConnect()
     * @param ip: String；连接IP
     * @param port: Int；连接端口
     * @param tcpHandler: Handler；消息回调
     * @param condition: ICallBack? = null; 接收数据校验回调
     * @param isReceove: Boolean = true: 是否运行接收线程
     * @return: NULL
     */
### 调用： eSocketConnect(ip: String, port: Int, tcpHandler: Handler, condition: ICallBack? = null, isReceove: Boolean = true)





# 服务端模式
    val SHANDLER_FAILURE_CODE = -11  //创建失败
    val SHANDLER_ERROR_CODE = -22   //连接失败
    val SHANDLER_CLOSE_CODE = -33     //连接关闭
    val SHANDLER_CREATE_CLOSE_CODE = -44  //服务关闭
    val SHANDLER_SUCCEED_CODE = 33     //创建成功
    val SHANDLER_CONNECT_CODE = 11  //连接成功
    val SHANDLER_MSG_CODE = 22    //接收消息

//服务端多线程管理
    val eServerHashMap: HashMap<String, Socket?> = HashMap()




     /**
     * 说明：TCP服务端创建
     * @方法：eServerSocket()
     * @param port: Int = 3335;本地开启端口
     * @param tcpHandler: Handler;消息回调
     * @param condition: ICallBack? = null; 接收数据校验回调
     */
###  TCP服务端创建：eServerSocket(tcpHandler: Handler, port: Int = 3335, condition: ICallBack? = null)


    /**
     * 说明：TCP服务端关闭
     * @方法：eCloseServer()
     * @return:Boolean
     */
### TCP服务端关闭：eTCP.eCloseServer(): Boolean





# 公用

    /**
     * 说明：启动TCP接收线程  
     * @方法：eSocketReceive()
     * @param ip: String；连接IP
     * @param socket: Socket；管道
     * @param tcpHandler: Handler；消息回调
     * @param hashMap: HashMap<String, dataSocket?> ; 资源管理
     * @param condition: ICallBack? = null: 接收数据校验回调
     * @return:Boolean
     */
### TCP接收线程：eSocketReceive(ip: String, socket: Socket, tcpHandler: Handler, hashMap: HashMap<String, Socket?>, condition: ICallBack? = null): Boolean


    /**
     * 说明：TCP发送
     * @方法：eSocketSend()
     * @param str: String；发送消息
     * @param ip: String?=null；对象IP
     * @param hashMap: HashMap<String, dataSocket?> = eServerHashMap ; 资源管理
     * @param symbol: String = "|" 分隔符(每次发送1024)
     * @return:Boolean
     */
### TCP发送：eSocketSend(str: String, ip: String? = null, hashMap: HashMap<String, Socket?> = eServerHashMap, symbol: String = "|"): Boolean


    /**
     * 说明：接收线程关闭
     * @方法：eCloseReceives()
     * @param hashMap: HashMap<String, dataSocket?> ;资源管理
     * @param ip: String?=null；对象IP
     * @return:Boolean
     */
### TCP接收线程关闭： eCloseReceives( hashMap: HashMap<String, Socket?>,ip: String? = null): Boolean
