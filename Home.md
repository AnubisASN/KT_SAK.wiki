# SwissArmyKnife
如果有缘路过且对此项目感兴趣那就自己看源码吧

本人有点懒，不想写教程。
[得到它](https://www.jitpack.io/#AnubisASN/KT_SAK)

直接举个栗子吧说明一下作用吧!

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
      var face= eArcFaceFTActivity.init(findViewById(R.id.glsurfaceView),findViewById(R.id.surfaceView))
        mRunnable= Runnable {
            eLog("${face.mFaceNum}")
            if (face.mFaceNum!=0 ){
                imageView0.setImageBitmap(face.mBitmap)
            }
            Handler().postDelayed(mRunnable,1000)
        }
        Handler().postDelayed(mRunnable,1000)
    }
}

![长这个样](http://www.anubisasn.top/GitHub/Pic/face.PNG)

一个简单的人脸追踪就这样完成了
至于还有其他的什么功能，还多着呢。自己去探索吧。