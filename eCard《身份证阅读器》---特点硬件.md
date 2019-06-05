### fun otgInit(app: Application, appHandler: Handler)

 *类说明：活体检测+人脸跟踪
 *  @初始化连接方法：otgInit()
 * @param app: Application; APP
 * @param handleOtg: Handler；消息回调
 * @return: null
 */  

`  private fun handleOtg(msg: Message) {`
        `if (msg.what == 99 || msg.what == 100) {`
            `eLog(msg.obj)`
        `}`
        `//第一次授权时候的判断是利用handler判断，授权过后就不用这个判断了`
        `if (msg.what == HandlerMsg.CONNECT_SUCCESS) {`
            `eLog("msg连接成功---${msg.obj}")`
        `}`
        `if (msg.what == HandlerMsg.CONNECT_ERROR) {`
            `eLog("msg连接失败")`
        `}`
        `if (msg.what == HandlerMsg.READ_ERROR) {`````
            `//cz();`
            `//statu.setText("卡认证失败");`
`//            eLog("msg请放卡...")`
        `}`
        `if (msg.what == HandlerMsg.READ_SUCCESS) {`
            `eLog("msg读卡成功")`
            `eLog(msg.obj)`
        `}`
    `}`