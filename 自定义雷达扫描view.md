这次弄个雷达扫描效果，首先看效果图：
![](https://github.com/jiangjiangwei/jiangjiangwei.github.io/raw/master/ImageLibrary/scaninng.gif)

如上图：
1. 两条横线、两个圆环  
2. 一个圆弧，且角度不断变大，当角度为360°使恢复为0°重新开始  
3.  圆弧的颜色是渐变的，这需要用到shader具体的是梯度`shader--->SweepGradient`

第一步和第二部都是很简单的

<pre>
cavas.drawLine(x0,y0,x1,y1,paint);  
cavas.drawCircle(x,y,radius,paint);  

mSweepGradient = new SweepGradient(x,y,int color[],int positon[]);  
paint.setShader(mSweepGradient);
cavas.drawArc(oval,fromAngle,sweepAngle,paint);
</pre>

至于角度不断变大，这个通过一个线程不断的增加`mSweep`然后刷新UI就可以了，然后旋转画布
`cavas.rotate(mSweep,x,y);`画布围绕某点旋转`mSweep`角度具体看以下代码
<pre>
package com.jiangw.drawpathdemo.views.hyviews;

import android.content.Context;
import android.graphics.Canvas;
import android.graphics.Color;
import android.graphics.Paint;
import android.graphics.RectF;
import android.graphics.SweepGradient;
import android.util.AttributeSet;
import android.util.DisplayMetrics;
import android.util.Log;
import android.view.View;

/**
 * Created by Administrator on 2015/9/25.
 * 自定义雷达扫描view
 */
public class RadarView extends View {
    private Paint mPaint;
    private SweepGradient mSwepGradient;
    private int width, height;
    private DisplayMetrics dm;
    private int mSweep;//旋转的角度
    private boolean isStart;//开始扫描？
    private Thread mThread;

    public RadarView(Context context) {
        this(context, null);
    }

    public RadarView(Context context, AttributeSet attrs) {
        this(context, attrs, 0);
    }

    public RadarView(Context context, AttributeSet attrs, int defStyleAttr) {
        super(context, attrs, defStyleAttr);
        dm = context.getResources().getDisplayMetrics();
        init();
    }

    private void init() {
    //测试
        this.setOnClickListener(new OnClickListener() {
            @Override
            public void onClick(View v) {
                isStart = !isStart;
                Log.i("isStart", "isStart=" + isStart);
                scanningThread();
            }
        });

    }

    public void start() {
        isStart = true;
        if (mThread == null) {
            scanningThread();
        }
    }

    public void stop() {
        isStart = false;
        if (mThread != null) {
            mThread.interrupt();
            mThread = null;
        }
    }

    private void scanningThread() {
        mThread = new Thread(
                new Runnable() {
                    @Override
                    public void run() {
                        while (isStart) {
                            mSweep += 2;
                            if (mSweep > 360) {
                                mSweep = 0;
                            }
                            try {
                                Thread.sleep(50);
                            } catch (InterruptedException e) {
                                e.printStackTrace();
                            }
                            postInvalidate();
                        }
                    }
                });
        mThread.start();
    }

    @Override
    protected void onMeasure(int widthMeasureSpec, int heightMeasureSpec) {
//        super.onMeasure(widthMeasureSpec, heightMeasureSpec);
        int widthSize = MeasureSpec.getSize(widthMeasureSpec);
        int widthMode = MeasureSpec.getMode(widthMeasureSpec);
        int heightSize = MeasureSpec.getSize(heightMeasureSpec);
        int heightMode = MeasureSpec.getMode(heightMeasureSpec);
        if (widthMode == MeasureSpec.EXACTLY) {
            width = widthSize;
        } else {
            width = dm.widthPixels;
        }
        if (heightMode == MeasureSpec.EXACTLY) {
            height = heightSize;
        } else {
            height = dm.heightPixels;
        }
        int size = Math.min(width, height);
        setMeasuredDimension(size, size);
    }

    @Override
    protected void onDraw(Canvas canvas) {
        super.onDraw(canvas);
        mPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
        //画两两条直线
        mPaint.setStyle(Paint.Style.STROKE);
        mPaint.setStrokeWidth(1.0f);
        mPaint.setColor(Color.GRAY);
        canvas.drawLine(0, getMeasuredHeight() / 2, getMeasuredWidth(), getMeasuredHeight() / 2, mPaint);
        canvas.drawLine(getMeasuredWidth() / 2, 0, getMeasuredWidth() / 2, getMeasuredHeight(), mPaint);
        //画两个圆环
        canvas.drawCircle(getMeasuredWidth() / 2, getMeasuredHeight() / 2, getMeasuredWidth() / 4, mPaint);
        canvas.drawCircle(getMeasuredWidth() / 2, getMeasuredHeight() / 2, getMeasuredWidth() / 2, mPaint);

        //画弧度
        canvas.save();
        mPaint.setStyle(Paint.Style.FILL);
        mSwepGradient = new SweepGradient(getMeasuredWidth() / 2, getMeasuredHeight() / 2, new int[]{Color.GRAY, Color.BLACK}, null);
        mPaint.setShader(mSwepGradient);
        RectF oval = new RectF(0, 0, getMeasuredWidth(), getMeasuredHeight());
        canvas.rotate(mSweep, getMeasuredWidth() / 2, getMeasuredHeight() / 2);
        canvas.drawArc(oval, 0, mSweep, true, mPaint);


    }
}

</pre>
















