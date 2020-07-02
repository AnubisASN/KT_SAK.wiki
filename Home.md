# SwissArmyKnife
## 我的口号是： 能用一行代码搞定的功能绝不用两行

本人有点懒，简单写了一下教程，应该可以看懂吧，看不懂就去看源码，应该是不难的。
[得到它](https://www.jitpack.io/#AnubisASN/KT_SAK)
### 父库：
com.github.AnubisASN.KT_SAK:x.x.x

将能使用所有的功能模块



### 子库：
* com.github.AnubisASN.KT_SAK:module_ArcFaceFT:x.x.x
* com.github.AnubisASN.KT_SAK:module_ArcFace:x.x.x
* com.github.AnubisASN.KT_SAK:module_ASRW:x.x.x
* com.github.AnubisASN.KT_SAK:module_Camera:x.x.x
* com.github.AnubisASN.KT_SAK:module_CardOTG:x.x.x
* com.github.AnubisASN.KT_SAK:module_Detection:x.x.x
* com.github.AnubisASN.KT_SAK:module_Extends:x.x.x
* com.github.AnubisASN.KT_SAK:module_FaceLandmark:x.x.x
* com.github.AnubisASN.KT_SAK:module_FTP:x.x.x
* com.github.AnubisASN.KT_SAK:module_GreenDao:x.x.x
* com.github.AnubisASN.KT_SAK:module_HttpServer:x.x.x
* com.github.AnubisASN.KT_SAK:module_Map:x.x.x
* com.github.AnubisASN.KT_SAK:module_Navigate:x.x.x
* com.github.AnubisASN.KT_SAK:module_Office:x.x.x
* com.github.AnubisASN.KT_SAK:module_OpenCV:x.x.x
* com.github.AnubisASN.KT_SAK:module_Picker:x.x.x
* com.github.AnubisASN.KT_SAK:module_PortMSG:x.x.x
* com.github.AnubisASN.KT_SAK:module_QRCode:x.x.x
* com.github.AnubisASN.KT_SAK:module_TCP:x.x.x
* com.github.AnubisASN.KT_SAK:module_TensorFlow:x.x.x
* com.github.AnubisASN.KT_SAK:module_TextRecognition:x.x.x
* com.github.AnubisASN.KT_SAK:module_TTS:x.x.x
* com.github.AnubisASN.KT_SAK:module_UDevice:x.x.x
* com.github.AnubisASN.KT_SAK:module_Utils:x.x.x
* com.github.AnubisASN.KT_SAK:module_VideoChat:x.x.x
* com.github.AnubisASN.KT_SAK:module_VNC:x.x.x
* com.github.AnubisASN.KT_SAK:module_WebRTC:x.x.x
* com.github.AnubisASN.KT_SAK:module_WebSocket:x.x.x
* com.github.AnubisASN.KT_SAK:module_WiFi:x.x.x (暂时支持安卓7.0以下)
* com.github.AnubisASN.KT_SAK:module_Xpath:x.x.x

将能使用独立的功能模块（持续更新～）



# 直接举个栗子吧!

### 添加依赖库：
 implementation 'com.github.AnubisASN.KT_SAK:module_ArcFaceFT:1.5.9'

### 简单布局：
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
                android:layout_height="match_parent" >

    <com.guo.android_extend.widget.CameraSurfaceView
        android:id="@+id/surfaceView"
        android:layout_width="1dp"
        android:layout_height="1dp"/>

    <com.guo.android_extend.widget.CameraGLSurfaceView
        android:id="@+id/glsurfaceView"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_centerInParent="true"/>

    <ImageView
        android:id="@+id/imageView"
        android:layout_width="86dp"
        android:layout_height="103dp"
        android:layout_alignParentStart="true"
        android:layout_alignParentTop="true"
        android:layout_marginStart="25dp"
        android:layout_marginTop="34dp"
        />

</RelativeLayout>


### 简单实现：
 class MainActivity : AppCompatActivity() {

private var mRunnable:Runnable?=null

override fun onCreate(savedInstanceState: Bundle?) {

        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)

### var face= eArcFaceFTActivity.init(findViewById(R.id.glsurfaceView),findViewById(R.id.surfaceView))

        mRunnable= Runnable {

            if (face.mFaceNum!=0 ){

                imageView0.setImageBitmap(face.mBitmap)
            }
            Handler().postDelayed(mRunnable,1000)

        }
        Handler().postDelayed(mRunnable,1000)

    }
}



![长这个样](https://github.com/AnubisASN/KT_IVA/blob/master/face.png)








一个简单的人脸追踪就这样完成了
至于还有其他的什么功能，还多着呢。自己去探索吧。