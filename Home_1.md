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



![长这个样](http://www.anubisasn.top/GitHub/Pic/face.png)

一个简单的人脸追踪就这样完成了
至于还有其他的什么功能，还多着呢。自己去探索吧。