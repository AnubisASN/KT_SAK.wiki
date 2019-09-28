# eTCP

    /**
     * 说明：消息处理类
     * @数据类：receiveMSG
     * @param ip: String；消息IP
     * @param code: Int? = null；状态码
     * @param msg: String? = null；回调消息
     */
 ###   data class receiveMSG(var ip: String, var code: Int? = null, var msg: String? = null)

    /**
     * 说明：通道管理类
     * @数据类：dataSocket
     * @param os: OutputStream? = null；输出流
     * @param `in`: InputStream? = null ；输入流
     * @param receivesThread: Thread? = null；接收线程
     */
 ###   data class dataSocket(var os: OutputStream? = null, var `in`: InputStream? = null, var receivesThread: Thread? = null)


    //客户端多线程管理器
  ###   val eSocketHashMap: HashMap<String, dataSocket> = HashMap()

    /**
     * 说明：TCP客户端连接
     * @方法：eSocketConnect()
     * @param ip: String；连接IP
     * @param port: Int；连接端口
     * @param tcpHandler: Handler；消息回调
     * @param isReceove: Boolean = true: 是否运行接收线程
     * @return: NULL
     */
### TCP客户端调用：eTCP.eSocketConnect(ip: String, port: Int, tcpHandler: Handler, isReceove: Boolean = true)


    //    服务端多线程管理器
  ###   val eServerSocketHashMap: HashMap<String, eTCP.dataSocket> = HashMap()

    /**
     * 说明：TCP服务端创建
     * @方法：eServerSocket()
     * @param port: Int = 3335;本地开启端口
     * @param tcpHandler: Handler;消息回调
     * @return:NULL
     */
###  TCP服务端创建：eTCP.eServerSocket(port: Int = 3335, tcpHandler: Handler)




    /**
     * 说明：TCP服务端关闭
     * @方法：eCloseServer()
     * @return:Boolean
     */
### TCP服务端关闭：eTCP.eCloseServer(): Boolean



    /**
     * 说明：启动TCP接收线程  
     * @方法：eSocketReceive()
     * @param ip: String；连接IP
     * @param tcpHandler: Handler；消息回调
     * @param hashMap: HashMap<String, dataSocket> ;线程管理器
     * @param isReceove: Boolean = true: 是否自动运行接收线程
     * @return:Boolean
     */
### 启动TCP接收线程：eTCP.eSocketReceive(ip: String, tcpHandler: Handler, hashMap: HashMap<String, dataSocket>, isReceove: Boolean = true): Boolean




    /**
     * 说明：TCP发送
     * @方法：eSocketSend()
     * @param ip: String；对象IP
     * @param str: String；发送消息
     * @param hashMap: HashMap<String, dataSocket> ;线程管理器
     * @return:Boolean
     */
### TCP发送：eTCP.eSocketSend(ip: String, str: String, hashMap: HashMap<String, dataSocket>): Boolean
