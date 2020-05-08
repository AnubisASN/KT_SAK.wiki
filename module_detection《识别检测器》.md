# FaceSDKNative  人脸检测 MNN


##  * 方法说明：初始化
 * @param context: Context；上下文
 * @return eFaceSDK  
 */
### eInit(context: Context):eFaceSDK

##  * 方法说明：位图检测
 * @param bitmap: Bitmap；位图检测
 * @param imageChannel: Int = 4；检测频道
 */
### eFaceDetect(bitmap: Bitmap, imageChannel: Int = 4): ArrayList<Rect>
##  * 方法说明：字节组检测
 * @param byteArray: ByteArray；字节组数据
 * @param width: Int；图像宽度
 * @param height: Int ；图像高度
 * @param imageChannel: Int = 4；检测频道
 */
### eFaceDetect(byteArray: ByteArray, width: Int, height: Int, imageChannel: Int = 4): ArrayList<Rect>

##  * 方法说明：检测器释放
### eDestroy()


# eFaceMask  人脸口罩检测


##  * 方法说明：初始化
 * @param assetManager: AssetManager；样本加载
 * @return  eFaceSDK
 */
### eFaceMask(assetManager: AssetManager):eFaceSDK

##  * 方法说明：检测
 * @param bitmap: Bitmap；位图
 * @return  Vector<Box>? ；数据结果集
 */
### detectFaceMasks(bitmap: Bitmap): Vector<Box>?

##  * 方法说明：数据结果处理
 * @param box: Vector<Box>?；数据结果集
 * @return  Boolean? ;结果
 */
###  MasksDispose(box: Vector<Box>?): Boolean?