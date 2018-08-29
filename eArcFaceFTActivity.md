# eArcFaceFTActivity <人脸跟踪>

### 调用：eArcFaceFTActivity=eArcFaceFTActivity.init(findViewById(R.id.glsurfaceView),findViewById(R.id.surfaceView),true,...)

 * 说明：人脸跟踪封装开发库
 *  @初始化方法：init(){}
 * @GLSurfaceView ：CameraGLSurfaceView；相机视图
 * @SurfaceView：CameraSurfaceView；表面视图
 * @isReturmFaceBitmap：Boolean=false; 返回人脸矩阵截图
 * @cameraId: Int = 1;相机前后镜头
 * @onClickCameraSwitch: View? = null；点击控件切换
 * @return: eArcFaceFTActivity {
 *                       mFaceNum: Int;人脸数
 *                       mBitmap: Bitmap；人脸BitMap图片
 *                       mAFT_FSDKFace: AFT_FSDKFace；人脸信息集
 *                              }