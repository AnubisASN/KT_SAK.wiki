### 初始化调用： eArcFace.init(activity: Activity, previewView: View, faceRectView: FaceRectView, rotation: Int = 0, cameraId: Int? = null, isMirror: Boolean? = null)

 *类说明：活体检测+人脸跟踪
 *  @初始化方法：init()
 * @param mAcitvity: Activity；活动
 * @param  previewView: View；预览视图
 * @param faceRectView: FaceRectView；人脸矩形视图
 * @param rotation: Int=0;预览角度
 * @param cameraId: Int；相机ID（默认1）
 * @param isMirror: Boolean;镜像设置
 * @return: eArcFace{
                    mBitmap：Bitmao；获取抓捕图像
                    mIsStatem：Boolean ；true返回,false不反回
                    }
 */