  ##  /** 事件监听
 * @param  scope: Any? = null,事件范围
 * @param dispatcher: CoroutineDispatcher = Dispatchers.Main.immediate,协程
 * @param minActiveState: Lifecycle.State = Lifecycle.State.STARTED, 最小活动状态
 * @param isSticky: Boolean = false,是否粘性消息
 * @param onReceived: (T) -> Unit，结果回调
 * */

### inline fun <reified T> LifecycleOwner.eObserveEvent(
###    scope: Any? = null,
###    dispatcher: CoroutineDispatcher = Dispatchers.Main.immediate,
 ###   minActiveState: Lifecycle.State = Lifecycle.State.STARTED,
###    isSticky: Boolean = false,
 ###   noinline onReceived: (T) -> Unit):T


  ## /**
 * 线程事件监听
 *  @param coroutineScope: CoroutineScope,协程范围
 *  @param isSticky: Boolean = false,是否粘性消息
 * @param  onReceived: (T) -> Unit，结果回调
 * */

### inline fun <reified T> eObserveEvent(
 ###   coroutineScope: CoroutineScope,
###    isSticky: Boolean = false,
###    noinline onReceived: (T) -> Unit)


  ## /** app进程跨越
 * @param context: Context,上下文
 * @param defValue: T,默认值
 * @param  block: (T) -> Unit，结果回调
 * */
 
###  inline fun <T> eObserveEvent(context: Context, defValue: T, noinline block: (T) -> Unit) 


  ## /**消息总线
 * @param event: T,消息内容
 * @param scope:Any?=null,协程范围
 * @param timeMillis: Long = 0L，延时时间
 * */

### inline fun <reified T> ePostEvent(event: T, scope: Any? = null, timeMillis: Long = 0L)




  ## /**跨进程发送
 * @param  value: Any，消息内容
* */

### fun  ePostSpan( value: Any) 




  ## /**移除粘性事件
* @param scope: Any?=null,协程范围
 * @param event: Class<T> 消息内容类型
* */

### inline fun <reified T> eRemoveStickyEvent(scope: Any?=null, event: Class<T>)
