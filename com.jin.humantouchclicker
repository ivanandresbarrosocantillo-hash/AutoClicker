package com.jin.humantouchclicker

import android.accessibilityservice.AccessibilityService
import android.accessibilityservice.GestureDescription
import android.annotation.SuppressLint
import android.app.Activity
import android.content.Context
import android.content.Intent
import android.graphics.Canvas
import android.graphics.Color
import android.graphics.Paint
import android.graphics.Path
import android.graphics.PixelFormat
import android.graphics.drawable.GradientDrawable
import android.net.Uri
import android.os.Bundle
import android.os.Handler
import android.os.Looper
import android.provider.Settings
import android.view.Gravity
import android.view.MotionEvent
import android.view.View
import android.view.WindowManager
import android.view.accessibility.AccessibilityEvent
import android.widget.Button
import android.widget.LinearLayout
import android.widget.ScrollView
import android.widget.SeekBar
import android.widget.TextView
import kotlin.math.cos
import kotlin.math.ln
import kotlin.math.roundToInt
import kotlin.math.sin
import kotlin.math.sqrt
import kotlin.random.Random

object ClickerConfig {
    @Volatile var cps: Int = 10
    @Volatile var radiusDp: Int = 26
    @Volatile var timingJitterPercent: Int = 30
    @Volatile var overlayVisible: Boolean = false
}

object HumanJitter {
    data class ClickSample(
        val x: Float,
        val y: Float,
        val pressDurationMs: Long,
        val nextDelayMs: Long
    )

    fun nextSample(
        centerX: Float,
        centerY: Float,
        radiusPx: Float,
        baseIntervalMs: Long,
        timingJitterFraction: Float
    ): ClickSample {
        val u1 = Random.nextDouble(1e-6, 1.0)
        val u2 = Random.nextDouble(0.0, 1.0)
        val mag = sqrt(-2.0 * ln(u1))
        val theta = 2.0 * Math.PI * u2

        val sigma = (radiusPx / 2.2f).coerceAtLeast(1f)
        var dx = (mag * cos(theta) * sigma).toFloat()
        var dy = (mag * sin(theta) * sigma).toFloat()

        val dist = sqrt(dx * dx + dy * dy)
        if (dist > radiusPx && dist > 0.001f) {
            val scale = radiusPx / dist
            dx *= scale
            dy *= scale
        }

        val pressDuration = Random.nextLong(26L, 59L)
        val delta = (baseIntervalMs * timingJitterFraction).toLong().coerceAtLeast(1L)
        val minDelay = (baseIntervalMs - delta).coerceAtLeast(pressDuration + 12L)
        val maxDelay = (baseIntervalMs + delta).coerceAtLeast(minDelay + 1L)
        val nextDelay = Random.nextLong(minDelay, maxDelay + 1L)

        return ClickSample(
            x = (centerX + dx).coerceAtLeast(1f),
            y = (centerY + dy).coerceAtLeast(1f),
            pressDurationMs = pressDuration,
            nextDelayMs = nextDelay
        )
    }
}

class HumanClickerService : AccessibilityService() {
    companion object {
        @Volatile var instance: HumanClickerService? = null
            private set
    }

    private var overlayController: OverlayController? = null
    private val handler = Handler(Looper.getMainLooper())
    private var isSpamming = false

    override fun onServiceConnected() {
        super.onServiceConnected()
        instance = this
        overlayController = OverlayController(this) { holding ->
            if (holding) startSpamming() else stopSpamming()
        }
    }

    override fun onAccessibilityEvent(event: AccessibilityEvent?) {}
    override fun onInterrupt() { stopSpamming() }

    override fun onDestroy() {
        super.onDestroy()
        stopSpamming()
        overlayController?.hide()
        overlayController = null
        instance = null
    }

    fun showOverlay() {
        overlayController?.show()
        ClickerConfig.overlayVisible = true
    }

    fun hideOverlay() {
        stopSpamming()
        overlayController?.hide()
        ClickerConfig.overlayVisible = false
    }

    fun refreshOverlayRadius() {
        overlayController?.updateTargetSize()
    }

    private fun startSpamming() {
        if (isSpamming) return
        isSpamming = true
        scheduleNextClick(true)
    }

    private fun stopSpamming() {
        isSpamming = false
        handler.removeCallbacksAndMessages(null)
    }

    private fun scheduleNextClick(immediate: Boolean) {
        if (!isSpamming) return
        val controller = overlayController ?: return
        val (cx, cy) = controller.getTargetScreenCenter()
        val radiusPx = ClickerConfig.radiusDp * resources.displayMetrics.density
        val baseIntervalMs = (1000L / ClickerConfig.cps.coerceAtLeast(1)).coerceAtLeast(35L)
        val sample = HumanJitter.nextSample(
            cx, cy, radiusPx, baseIntervalMs, ClickerConfig.timingJitterPercent / 100f
        )

        val task = Runnable {
            if (!isSpamming) return@Runnable
            val path = Path().apply { moveTo(sample.x, sample.y) }
            val stroke = GestureDescription.StrokeDescription(path, 0L, sample.pressDurationMs)
            dispatchGesture(GestureDescription.Builder().addStroke(stroke).build(), null, null)
            scheduleNextClick(false)
        }
        if (immediate) handler.post(task) else handler.postDelayed(task, sample.nextDelayMs)
    }
}

class OverlayController(
    private val context: Context,
    private val onHoldChanged: (Boolean) -> Unit
) {
    private val wm = context.getSystemService(Context.WINDOW_SERVICE) as WindowManager
    private var triggerView: LinearLayout? = null
    private var triggerParams: WindowManager.LayoutParams? = null
    private var targetView: TargetReticleView? = null
    private var targetParams: WindowManager.LayoutParams? = null
    private var targetDraggable = false
    private val density = context.resources.displayMetrics.density

    private fun dp(v: Int) = (v * density).roundToInt()

    @SuppressLint("ClickableViewAccessibility")
    fun show() {
        if (triggerView != null) return

        val radiusPx = dp(ClickerConfig.radiusDp).coerceAtLeast(24)
        val sizePx = radiusPx * 2 + dp(16)

        targetView = TargetReticleView(context)
        targetParams = WindowManager.LayoutParams(
            sizePx, sizePx,
            WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or WindowManager.LayoutParams.FLAG_NOT_TOUCHABLE,
            PixelFormat.TRANSLUCENT
        ).apply {
            gravity = Gravity.TOP or Gravity.START
            x = dp(150)
            y = dp(300)
        }
        setupTargetDrag()
        wm.addView(targetView, targetParams)

        val bar = LinearLayout(context).apply {
            orientation = LinearLayout.HORIZONTAL
            gravity = Gravity.CENTER_VERTICAL
            setPadding(dp(6), dp(6), dp(6), dp(6))
            background = GradientDrawable().apply {
                setColor(Color.parseColor("#D91E293B"))
                cornerRadius = dp(14).toFloat()
            }
        }

        val btnDrag = TextView(context).apply {
            text = "⋮⋮"
            setTextColor(Color.parseColor("#94A3B8"))
            textSize = 16f
            gravity = Gravity.CENTER
            layoutParams = LinearLayout.LayoutParams(dp(32), dp(48))
        }

        val btnHold = TextView(context).apply {
            text = "MANTENER"
            setTextColor(Color.WHITE)
            textSize = 13f
            gravity = Gravity.CENTER
            setBackgroundColor(Color.parseColor("#F43F5E"))
            layoutParams = LinearLayout.LayoutParams(dp(96), dp(48))
        }

        val btnTarget = TextView(context).apply {
            text = "🎯"
            textSize = 16f
            gravity = Gravity.CENTER
            setBackgroundColor(Color.parseColor("#334155"))
            layoutParams = LinearLayout.LayoutParams(dp(38), dp(48)).apply {
                marginStart = dp(4)
            }
        }

        bar.addView(btnDrag)
        bar.addView(btnHold)
        bar.addView(btnTarget)

        triggerView = bar
        triggerParams = WindowManager.LayoutParams(
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
            PixelFormat.TRANSLUCENT
        ).apply {
            gravity = Gravity.TOP or Gravity.START
            x = dp(40)
            y = dp(420)
        }

        var initX = 0; var initY = 0; var downX = 0f; var downY = 0f
        btnDrag.setOnTouchListener { _, e ->
            val p = triggerParams ?: return@setOnTouchListener false
            when (e.actionMasked) {
                MotionEvent.ACTION_DOWN -> {
                    initX = p.x; initY = p.y; downX = e.rawX; downY = e.rawY; true
                }
                MotionEvent.ACTION_MOVE -> {
                    p.x = initX + (e.rawX - downX).roundToInt()
                    p.y = initY + (e.rawY - downY).roundToInt()
                    wm.updateViewLayout(triggerView, p)
                    true
                }
                else -> false
            }
        }

        btnHold.setOnTouchListener { v, e ->
            when (e.actionMasked) {
                MotionEvent.ACTION_DOWN -> {
                    v.setBackgroundColor(Color.parseColor("#10B981"))
                    targetView?.setActive(true)
                    onHoldChanged(true)
                    true
                }
                MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL -> {
                    v.setBackgroundColor(Color.parseColor("#F43F5E"))
                    targetView?.setActive(false)
                    onHoldChanged(false)
                    true
                }
                else -> false
            }
        }

        btnTarget.setOnClickListener {
            targetDraggable = !targetDraggable
            val p = targetParams ?: return@setOnClickListener
            p.flags = if (targetDraggable) {
                WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE
            } else {
                WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or WindowManager.LayoutParams.FLAG_NOT_TOUCHABLE
            }
            btnTarget.setBackgroundColor(Color.parseColor(if (targetDraggable) "#38BDF8" else "#334155"))
            targetView?.setRepositionMode(targetDraggable)
            wm.updateViewLayout(targetView, p)
        }

        wm.addView(triggerView, triggerParams)
    }

    @SuppressLint("ClickableViewAccessibility")
    private fun setupTargetDrag() {
        var initX = 0; var initY = 0; var downX = 0f; var downY = 0f
        targetView?.setOnTouchListener { _, e ->
            if (!targetDraggable) return@setOnTouchListener false
            val p = targetParams ?: return@setOnTouchListener false
            when (e.actionMasked) {
                MotionEvent.ACTION_DOWN -> {
                    initX = p.x; initY = p.y; downX = e.rawX; downY = e.rawY; true
                }
                MotionEvent.ACTION_MOVE -> {
                    p.x = initX + (e.rawX - downX).roundToInt()
                    p.y = initY + (e.rawY - downY).roundToInt()
                    wm.updateViewLayout(targetView, p)
                    true
                }
                else -> false
            }
        }
    }

    fun updateTargetSize() {
        val tv = targetView ?: return
        val tp = targetParams ?: return
        val newSize = dp(ClickerConfig.radiusDp).coerceAtLeast(24) * 2 + dp(16)
        val diff = (newSize - tp.width) / 2
        tp.width = newSize; tp.height = newSize
        tp.x -= diff; tp.y -= diff
        wm.updateViewLayout(tv, tp)
        tv.invalidate()
    }

    fun getTargetScreenCenter(): Pair<Float, Float> {
        val tv = targetView ?: return Pair(300f, 600f)
        val loc = IntArray(2)
        tv.getLocationOnScreen(loc)
        return Pair(loc[0] + tv.width / 2f, loc[1] + tv.height / 2f)
    }

    fun hide() {
        onHoldChanged(false)
        triggerView?.let { wm.removeView(it) }
        targetView?.let { wm.removeView(it) }
        triggerView = null
        targetView = null
    }

    private class TargetReticleView(context: Context) : View(context) {
        private val fillPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
            style = Paint.Style.FILL; color = Color.argb(38, 56, 189, 248)
        }
        private val strokePaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
            style = Paint.Style.STROKE; strokeWidth = 5f; color = Color.argb(200, 56, 189, 248)
        }
        private val centerPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
            style = Paint.Style.FILL; color = Color.WHITE
        }

        fun setActive(active: Boolean) {
            fillPaint.color = if (active) Color.argb(65, 16, 185, 129) else Color.argb(38, 56, 189, 248)
            strokePaint.color = if (active) Color.argb(230, 16, 185, 129) else Color.argb(200, 56, 189, 248)
            invalidate()
        }

        fun setRepositionMode(enabled: Boolean) {
            strokePaint.color = if (enabled) Color.argb(240, 251, 191, 36) else Color.argb(200, 56, 189, 248)
            invalidate()
        }

        override fun onDraw(canvas: Canvas) {
            val cx = width / 2f; val cy = height / 2f
            val r = (minOf(width, height) / 2f) - 6f
            canvas.drawCircle(cx, cy, r, fillPaint)
            canvas.drawCircle(cx, cy, r, strokePaint)
            canvas.drawCircle(cx, cy, 5f, centerPaint)
        }
    }
}

class TestPadView(context: Context) : View(context) {
    private val dots = ArrayDeque<Pair<Float, Float>>()
    private var tapCount = 0
    private val dotPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        color = Color.parseColor("#38BDF8"); style = Paint.Style.FILL
    }
    private val textPaint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        color = Color.parseColor("#E2E8F0"); textSize = 36f; textAlign = Paint.Align.CENTER
    }

    override fun onTouchEvent(event: MotionEvent): Boolean {
        if (event.actionMasked == MotionEvent.ACTION_DOWN) {
            tapCount++
            dots.addLast(Pair(event.x, event.y))
            if (dots.size > 45) dots.removeFirst()
            invalidate()
            return true
        }
        return super.onTouchEvent(event)
    }

    override fun onDraw(canvas: Canvas) {
        for ((x, y) in dots) canvas.drawCircle(x, y, 7f, dotPaint)
        canvas.drawText("Clics recibidos: $tapCount", width / 2f, height / 2f + 12f, textPaint)
    }
}

class MainActivity : Activity() {
    private lateinit var tvPermStatus: TextView
    private lateinit var btnToggleOverlay: Button

    private fun dp(v: Int) = (v * resources.displayMetrics.density).roundToInt()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val scroll = ScrollView(this).apply {
            setBackgroundColor(Color.parseColor("#0B0F17"))
        }
        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(dp(20), dp(28), dp(20), dp(24))
        }
        scroll.addView(root)

        root.addView(TextView(this).apply {
            text = "HumanTouch Clicker"
            setTextColor(Color.parseColor("#F8FAFC"))
            textSize = 24f
        })

        root.addView(TextView(this).apply {
            text = "Mantén presionado para espamear clics con variación natural de dedo."
            setTextColor(Color.parseColor("#94A3B8"))
            textSize = 14f
            setPadding(0, dp(4), 0, dp(16))
        })

        tvPermStatus = TextView(this).apply {
            setTextColor(Color.parseColor("#E2E8F0"))
            textSize = 14f
            setPadding(0, 0, 0, dp(8))
        }
        root.addView(tvPermStatus)

        root.addView(Button(this).apply {
            text = "1. Permitir mostrar sobre otras apps"
            setOnClickListener {
                startActivity(Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION, Uri.parse("package:$packageName")))
            }
        })

        root.addView(Button(this).apply {
            text = "2. Activar Servicio de Accesibilidad"
            setOnClickListener {
                startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS))
            }
        })

        val tvCps = TextView(this).apply {
            text = "Velocidad: 10 clics/seg"
            setTextColor(Color.WHITE)
            setPadding(0, dp(14), 0, dp(4))
        }
        val seekCps = SeekBar(this).apply {
            max = 24; progress = 9
            setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
                override fun onProgressChanged(sb: SeekBar?, p: Int, fromUser: Boolean) {
                    ClickerConfig.cps = p + 1
                    tvCps.text = "Velocidad: ${p + 1} clics/seg"
                }
                override fun onStartTrackingTouch(sb: SeekBar?) {}
                override fun onStopTrackingTouch(sb: SeekBar?) {}
            })
        }
        root.addView(tvCps); root.addView(seekCps)

        val tvRadius = TextView(this).apply {
            text = "Variación de dedo (radio): 26 dp"
            setTextColor(Color.WHITE)
            setPadding(0, dp(12), 0, dp(4))
        }
        val seekRadius = SeekBar(this).apply {
            max = 60; progress = 26
            setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
                override fun onProgressChanged(sb: SeekBar?, p: Int, fromUser: Boolean) {
                    val r = p.coerceAtLeast(4)
                    ClickerConfig.radiusDp = r
                    tvRadius.text = "Variación de dedo (radio): $r dp"
                    HumanClickerService.instance?.refreshOverlayRadius()
                }
                override fun onStartTrackingTouch(sb: SeekBar?) {}
                override fun onStopTrackingTouch(sb: SeekBar?) {}
            })
        }
        root.addView(tvRadius); root.addView(seekRadius)

        val tvJitter = TextView(this).apply {
            text = "Variación de ritmo: ±30%"
            setTextColor(Color.WHITE)
            setPadding(0, dp(12), 0, dp(4))
        }
        val seekJitter = SeekBar(this).apply {
            max = 50; progress = 30
            setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
                override fun onProgressChanged(sb: SeekBar?, p: Int, fromUser: Boolean) {
                    ClickerConfig.timingJitterPercent = p
                    tvJitter.text = "Variación de ritmo: ±$p%"
                }
                override fun onStartTrackingTouch(sb: SeekBar?) {}
                override fun onStopTrackingTouch(sb: SeekBar?) {}
            })
        }
        root.addView(tvJitter); root.addView(seekJitter)

        btnToggleOverlay = Button(this).apply {
            text = "Mostrar Botón Flotante"
            setOnClickListener {
                val svc = HumanClickerService.instance
                if (svc == null || !Settings.canDrawOverlays(this@MainActivity)) {
                    updatePermissionStatus()
                    return@setOnClickListener
                }
                if (ClickerConfig.overlayVisible) svc.hideOverlay() else svc.showOverlay()
                updatePermissionStatus()
            }
        }
        root.addView(btnToggleOverlay, LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT, dp(54)
        ).apply { topMargin = dp(14) })

        root.addView(TextView(this).apply {
            text = "Zona de prueba local (pon la mira aquí):"
            setTextColor(Color.parseColor("#94A3B8"))
            textSize = 13f
            setPadding(0, dp(16), 0, dp(6))
        })

        root.addView(TestPadView(this).apply {
            setBackgroundColor(Color.parseColor("#0F172A"))
        }, LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, dp(180)))

        setContentView(scroll)
    }

    override fun onResume() {
        super.onResume()
        updatePermis
