# eASRW

### 语音唤醒与识别调用：mASRW=eASRW.start(context: Context, handler: Handler, params: HashMap<String, Any> = HashMap()):eASRW

 * 说明：语音唤醒与识别集成调用
 * @调用方法：start()
 * @param context: Context；上下文
 * @param handler: Handler；语音唤醒与识别消息回调 
 * @param params: HashMap<*,*>；参数设置（参考文档，百度语音识别输出参数）
 * @return: eASRW


### 语音识别调用：ASR(context: Context, handler: Handler ,backTrackInMs: Int = 1500,AID_AKY_SKY: Array<String> = arrayOf("", "", ""))

 * 说明：语音识别调用
 * @调用方法：ASR()
 * @param context: Context；上下文
 * @param handler: Handler；语音识别消息回调 
 * @param backTrackInMs: Int；语音回溯时间
 * @param AID_AKY_SKY：Array<String>;APP_ID,APP_KEY,SECRET


### 停止识别：asrwStop()


### 销毁服务：asrwDestroy()