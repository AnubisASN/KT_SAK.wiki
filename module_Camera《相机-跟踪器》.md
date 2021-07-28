# eCameraActivity
    /**
     * 类说明：相机封装
     * @使用方法：继承
     * @param eFrameLayoutId: Int；框架布局ID abstract
     * @param eActivityLayout: Int；活动布局  abstract
     * @param eUseCamera2API: Boolean = false ；是否使用Camera2 open
     * @param eFragmentLayout: Int = R.layout.fragment_camera ；相机预览控件  open
     * @param eDesiredPreviewFrameSize: Size = Size(640, 480) ；相机预览大小  open
     * @param eScreenOrientation: Int = default ；相机预览旋转  open
     * @param eCameraId = "0"；相机ID  open
     */



  ##    * 方法说明：图片数据回调控制
     * @param type: TYPE = TYPE.Bitmap；回调类型
     * @param bitmapRotation: Float = 0f；回调数据旋转
     * @param isFlip: Boolean = false ；镜像翻转
     */
### eReadyForNextImage(type: TYPE = TYPE.Bitmap, bitmapRotation: Float = 0f, isFlip: Boolean = false)
##  图像数据回调
###     protected open fun eProcessImage(bitmap: Bitmap?) {}
###     protected open fun eProcessImage(byteArray: ByteArray?, width: Int, height: Int) {}
##  图像预览大小回调
###   protected open fun eOnPreviewSizeChosen(size: Size, rotation: Int) {}

# eMultiBoxTracker
    /**
     * 类说明：跟踪器封装  
     */


  ##    * 方法说明：初始化
     * @param activity: Activity；活动
     * @param overlayView:eOverlayView = activity.frame_ov_tracking；叠加试图控件
     * @param paint: Paint? = null ；画笔
     * @return eMultiBoxTracker  
     */
### einit(activity: Activity, overlayView: eOverlayView = activity.frame_ov_tracking, paint: Paint? = null): eMultiBoxTracker

  ##    * 方法说明：跟踪框架设置
     * @param bitmapWidth: Int；幕布宽度
     * @param bitmapHeight: Int；目标高度
     * @param isBoxHorizontalFlip: Boolean = false ；是否水平翻转
     * @param isBoxVerticalFlip: Boolean = false；是否垂直翻转  
     */
### setFrameConfiguration(bitmapWidth: Int, bitmapHeight: Int, isBoxHorizontalFlip: Boolean = false, isBoxVerticalFlip: Boolean = false)


  ##    * 方法说明：跟踪目标
     * @param results: LinkedList<Pair<Rect, String>>；坐标与描述
     */
### eTrackResults(results: LinkedList<Pair<Rect, String>>)

  ##    * 方法说明：跟踪目标
     * @param results: ArrayList<Rect>；坐标
     */
### eTrackResults(results: ArrayList<Rect>)