# eTTS

### 调用：eTTS.initTTS(activity: Application, mHandler: Handler, ttsMode: TTSMode = TTSMode.MIX, voiceMode: VoiceModel = VoiceModel.CHILDREN, ParamMixMode: ParamMixMode =com.anubis.module_tts.Bean.ParamMixMode.MIX_MODE_HIGH_SPEED_NETWORK)
### .setParams(voiceMode: VoiceModel = VoiceModel.CHILDREN, volume: Int = 9, speed: Int = 5, pitch: Int = 5)
### .speak(text: String) 


 * 说明：语音合成封装开发库
 * @初始化方法：initTTS()
 * @param activity: Application；应用程序
 * @param mHandler: Handler；语音合成消息回调
 * @param ttsMode: TTSMode；语音合成模式（在线离线）
 * @param voiceMode: VoiceModel;语音合成模型
 * @Param MixMode: ParamMixMode;语音合成流程
 * @return: eTTS


 * @参数设置方法：setParams()
 * @param voiceMode: VoiceModel;语音合成模型
 * @param volume: Int;设置音量
 * @param speed: Int;设置速度
 * @param pitch: Int;设置语调
 * @return:eTTS


 * @语音合成：speak（）
 * @param text:String;合成内容