# eDiaAlert  弹窗提示

##  /** 方法说明：初始化
 * @param context: Context；上下文
 * @param style: Int = R.style.dialog；主题样式
 * @param dismissTime: Long = mDismissTime；动画时间
 * @return eDiaAlert  
 */
### eInit(context: Context，style: Int = R.style.dialog,dismissTime: Long = mDismissTime):eDiaAlert


  ##  /**
     * @param title: String? = null,
     * @param body: String? = null,
     * @param foot: String? = null,
     * @param btOK: String? = null,
     * @param btCancel: String? = null,
     * @param isShowClose: Boolean = false,
     * @param isShowAVI: Boolean = false, 加载动画
     * @param isDisableBack: Boolean = true, 是否禁用返回
     * @param isCanceledOnTouchOutside: Boolean = false, 是否外部取消
     * @param gravity: Int = Gravity.CENTER, 弹窗位置
     * @param x: Int = 0, 弹窗移动 X
     * @param y: Int = 0, 弹窗移动 Y
     * @param alpha: Float = 0.9f, 弹窗透明度
     * @param buttonReplyTime: Long = 100L,按钮动画时间
     * @param onClickAnimation:((View?,Long)->Unit)?=null,点击按钮动画
     * @param ICallBackEdit: ICallBackEdit? = null,
     * @param ICallBackClick: ICallBackClick? = null,
     * @param adbEditBlock:((Dialog, View, eArrowDownloadButton) -> Unit )?=null,
     * @param itemEditBlock: (Dialog, View) -> Unit = { _, _ -> }
     * @param return Dialog
      */
   ###  open fun eDefaultShow(
          title: String? = null,
          body: String? = null,
           foot: String? = null,
           btOK: String? = null,
            btCancel: String? = null,
        isShowClose: Boolean = false,
            isShowAVI: Boolean = false,
          isDisableBack: Boolean = true,
           isCanceledOnTouchOutside: Boolean = false,
           gravity: Int = Gravity.CENTER,
          x: Int = 0,
           y: Int = 0,
           alpha: Float = 1f,
             buttonReplyTime: Long = 100L,
             onClickAnimation:((View?,Long)->Unit)?=null,
            ICallBackEdit: ICallBackEdit? = null,
            ICallBackClick: ICallBackClick? = null,
            adbEditBlock: ((Dialog, View, eArrowDownloadButton) -> Unit)? = null,
            itemEditBlock: (Dialog, View) -> Unit = { _, _ -> }
    ): Dialog 



  ## /**
     * @param layout: Int ,  布局
     * @param ICallBackClick: IDIYCallBackClick? = null,
     * @param isDisableBack: Boolean = true, 是否禁用返回
     * @param isCanceledOnTouchOutside: Boolean = false, 是否外部取消
     * @param gravity: Int = Gravity.CENTER, 弹窗位置
     * @param x: Int = 0, 弹窗移动 X
     * @param y: Int = 0, 弹窗移动 Y
     * @param alpha: Float = 0.9f, 弹窗透明度
     * @param itemEditBlock: (Dialog, View，IDIYCallBackClick) -> Unit = { _, _,_ -> }
      */
  ###   open fun eDIYShow(
            layout: Int,
            ICallBackClick: IDIYCallBackClick? = null,
            isDisableBack: Boolean = true,
            isCanceledOnTouchOutside:Boolean=false,
            gravity: Int = Gravity.CENTER,
            x: Int = 0,
            y: Int = 0,
            alpha: Float =1f,
            itemEditBlock: (Dialog, View, IDIYCallBackClick?) -> Unit
            ): Dialog


##   /**
     * 说明：点击动画
     * @param it: View?, 点击的控件
     * @param  dismissTime: Long = mDismissTime,点击动画时间
     * */
 ###    open fun onDefaultClickAnimation(it: View?, dismissTime: Long = mDismissTime)


## /**
     * 说明：分级选择器
     * @param gradeTitleArray: Array<String> = arrayOf("请选择小区"), //级别1  标题
     * @param itemDataList: ArrayList<ArrayList<T>> = arrayListOf(), //级别2  子项
     * @param adapterBlock: (ArrayList<eRvAdapter<T>>) -> Unit, //级别1  返回级别2 适配器
     * @param itemClickBlock: ((itemView1: View, i1: Int, itemView2: View, T, i2: Int) -> Unit)? = null,//级别2  点击项
     * @param orientation: Int = LinearLayoutManager.HORIZONTAL,  //方向
     * @param isCanceledOnTouchOutside: Boolean = true,   //外部点击取消
     * @param returnBlock: (ArrayList<T?>) -> Unit  //返回结果组
     * */
 ###    open fun <T> eDiaGradeSelect(
            gradeTitleArray: Array<String> = arrayOf("请选择小区"), //级别1  标题
            itemDataList: ArrayList<ArrayList<T>> = arrayListOf(), //级别2  子项
            adapterBlock: (ArrayList<eRvAdapter<T>>) -> Unit, //级别1  返回级别2 适配器
            itemClickBlock: ((itemView1: View, i1: Int, itemView2: View, T, i2: Int) -> Unit)? = null,//级别2  点击项
            orientation: Int = LinearLayoutManager.HORIZONTAL,  //方向
            isCanceledOnTouchOutside: Boolean = true, 
            returnBlock: (ArrayList<T?>) -> Unit  //返回结果组
    ) 

 ## /**
     * 说明：默认分级点击动画
     * @param viewPair: Pair<TextView, TextView>? = null, //级别1  标题
     * */
  ###   internal open fun View.onDiaGradeSeClickUI(viewPair: Pair<TextView, TextView>? = null)



# eNotification  系统弹窗通知

## /** 方法说明：初始化
 * @param mContext: Context；上下文
 * @param mClazz: Class<*>；点击跳转类
 * @return eNotification  
 */
### eNotification(val mContext: Context, val mClazz: Class<*>)

 ##    /**
     *说明： 消息发送
     * @调用方法：eSendNotify()
     * @param： smallIcon: Int?，小图标
     * @param：title: String = "系统通知"， 通知标题
     * @param：text: String = "正在后台运行", 通知内容
     * @param: sound: String?="" null-无消息，""-默认 ”XX/X“-音频地址,
     * @param:isForeground:Boolean=false, 是否启是前景通知
     * @param：notifyId: Int = mNotifyId++，通知ID
     * @param：builderBlock: ((Notification.Builder) -> Unit)? = null, Notify 构造器扩展
     * @param：notifyBlock: ((Notification) -> Unit)? = null， Notify 扩展
     * @return: Int， 返回 notifyId  -1-失败
     */
###     open fun eSendNotify(smallIcon: Int?, title: String = "系统通知", text: String = "正在后台运行", sound: String? = "", isForeground: Boolean = false, notifyId:Int = mNotifyId++, builderBlock: ((Notification.Builder) -> Unit)? = null, notifyBlock: ((Notification) -> Unit)? = null): Int

##  /**
     *说明： 前台服务停止
     * @调用方法：eStopNotify()
     * @return: Boolean 返回状态
     */
 ###    open fun eStopNotify(): Boolean


##  /**
     *说明： 通知清理
     * @调用方法：eCleanNotify()
     * @param notifyId: Int? = null；通知ID  null-全清
     * @return: Boolean 返回状态
     */
  ###   open fun eCleanNotify(notifyId: Int? = null): Boolean


# eForegroundService 前台服务
    ##     /**
         *说明： 参数初始化，弹窗内容定义,可选调用，必须第一位
         * @调用方法：initParam()
         * @param： mallIcon: Int?，小图标
         * @param：title: String = "系统通知"， 通知标题
         * @param：text: String = "正在后台运行", 通知内容
         * @param: sound: String?="" null-无消息，""-默认 ”XX/X“-音频地址,
         * @param:customize:(()->Unit)?=null, 定制扩展
         */
    ###     open fun initParam(mallIcon: Int, title: String, text: String, sound: String?, customize: (() -> Unit)? = null)


    ##     /**
         *说明： 开始服务
         * @调用方法：initStart()
         * @param： context: Context,上下文
         * @param：tIntent: Intent, 服务意图
         * @param：clazz: Class<*>，点击服务打开界面
         * @param: runJob: Job?=null,自定义前台服务运行Job
         * @param:isForeground: Boolean = initIsForeground, 是否是前台服务
         * @param：isVocieWork: Boolean = Build.VERSION_CODES.O >= Build.VERSION.SDK_INT，是否声音保活
         */
   ###      open fun initStart(context: Context, tIntent: Intent, clazz: Class<*>, runJob: Job?=null, isForeground: Boolean = initIsForeground, isVocieWork: Boolean = Build.VERSION_CODES.O >= Build.VERSION.SDK_INT) 
