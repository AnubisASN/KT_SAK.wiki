# eDiaAlert  弹窗提示

##  * 方法说明：初始化
 * @param context: Context；上下文
 * @param style: Int = R.style.dialog；主题样式
 * @param dismissTime: Long = mDismissTime；动画时间
 * @return eDiaAlert  
 */
### eInit(context: Context，style: Int = R.style.dialog,dismissTime: Long = mDismissTime):eDiaAlert


  ##  *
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



  ##  *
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


##    *
     * 说明：点击动画
     * @param it: View?, 点击的控件
     * @param  dismissTime: Long = mDismissTime,点击动画时间
     * */
 ###    open fun onDefaultClickAnimation(it: View?, dismissTime: Long = mDismissTime)


## *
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

 ## *
     * 说明：默认分级点击动画
     * @param viewPair: Pair<TextView, TextView>? = null, //级别1  标题
     * */
  ###   internal open fun View.onDiaGradeSeClickUI(viewPair: Pair<TextView, TextView>? = null)

