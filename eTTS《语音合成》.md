# eTTS

### 语音合成引擎初始化：mTTS=eTTS.initTTS(mApplication: Application, mHandler: Handler, ttsMode: TTSMode = TTSMode.MIX, voiceMode: VoiceModel = VoiceModel.CHILDREN, ParamMixMode: ParamMixMode = com.anubis.module_tts.Bean.ParamMixMode.MIX_MODE_HIGH_SPEED_NETWORK, listener:SpeechSynthesizerListener=UiMessageListener(mHandler)，AID_AKY_SKY: Array<String> = arrayOf("myApp ID", "myAPI Key", "mySecret Key"))

 * 说明：语音合成封装开发库
 * @初始化方法：ttsInit()
 * @param activity: Application；应用程序
 * @param mHandler: Handler；语音合成消息回调
 * @param ttsMode: TTSMode；语音合成模式（在线or离在混合）
 * @param voiceMode: VoiceModel;语音合成发音人
 * @Param MixMode: ParamMixMode;语音合成流程
 * @Param listener:SpeechSynthesizerListener=UiMessageListener(mHandler)；回调解析器  or FileSaveListener(handleTTS,"/sdcard/img/info")  合成回调
 * @Param AID_AKY_SKY: Array<Stirng>;百度语音秘钥（离在混合模式需要）
 * @return: eTTS



### 语音合成引擎设置：mTTS.setParams(voiceMode: VoiceModel = VoiceModel.CHILDREN, volume: Int = 9, speed: Int = 5, pitch: Int = 5)

 * @参数设置方法(可不调用)：setParams()
 * @param voiceMode: VoiceModel;语音合成模型
 * @param volume: Int;设置音量
 * @param speed: Int;设置速度
 * @param pitch: Int;设置语调
 * @return:eTTS


### 语音合成并播放调用：mTTS.speak(text: String) 

 * @语音合成：speak（）
 * @param text:String;合成内容

### 语音合成调用：synthesize(text: String,id:String="0"): Boolean 
 * @语音合成：synthesize（）
 * @param text:String;合成内容
 * @param id:String;标识
