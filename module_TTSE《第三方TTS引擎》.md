# eTTSE  引擎列表


 ##  /*获取引擎列表*/
 ###    val eEngines: List<TextToSpeech.EngineInfo>?

##     /*可用语言列表 无效API*/
###     val eAvailableLanguages: Set<Locale>?


##  /*可用声音列表  无效API*/
###     val eVoices: Set<Voice>?



##  /*已安装引擎检索*/
 ###        fun eSearchEngine(context: Context): ArrayList<String>


##  /*引擎下载资源*/
  ###       var eDownListEngine: ArrayList<DataEngineInfo>? 

  ##       /**
         * 说明： 引擎自定义信息
         * @初始化方法：DataEngineInfo
         * @param context: Context ; 上下文
         * @param engine: String? = null；引擎包名
         * @param listener: TextToSpeech.OnInitListener? = null; 监听器
         * @return eTTSE
         */

###   fun eInit(context: Context, engine: String? = null, listener: TextToSpeech.OnInitListener? = null): eTTSE


 ##    /**
      * 说明： 默认插件下载弹窗
     * @初始化方法：eDiaDownload
     * @param context: Context；上下文
     * @param style: Int = R.style.dialog；样式风格
     */

###  fun eDiaDownload(context: Context = mContext, style: Int = R.style.dialog)


 ##    /**
     * 说明： 初始化引擎
     * @初始化方法：eInitEngine
     * @param engine: String?；引擎包名
     * @param listener: TextToSpeech.OnInitListener? = mListener；状态监听
     * @param editBlock: ((TextToSpeech) -> Unit)? = null；扩展块
     * @return: TextToSpeech；引擎实例
     */

  ###   fun eInitEngine(engine: String? = mEngine, listener: TextToSpeech.OnInitListener? = mListener, editBlock: ((TextToSpeech) -> Unit)? = null): TextToSpeech


## /**
     * 说明： 播放
     * @初始化方法：eSpeak
     * @param str: String；语音内容
     * @param queueMode: Int = TextToSpeech.QUEUE_ADD；  QUEUE_ADD-排队,QUEUE_FLUSH-清除加载
     * @return: TextToSpeech；引擎实例
     */

 ###    fun eSpeak(str: String, queueMode: Int = TextToSpeech.QUEUE_ADD):Int


 ##    /*暂停*/
 ###    fun eStop() =eTtsEngine.stop()


   ##  /*释放*/
  ###   fun eClean()


