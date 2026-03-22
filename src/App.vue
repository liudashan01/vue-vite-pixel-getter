<script setup lang="ts">
import { ref, onUnmounted } from 'vue'

const videoRef = ref<HTMLVideoElement>()
const canvasRef = ref<HTMLCanvasElement>()
const color = ref('')
let animationId: number | null = null
let isCanvasSet = false

const captureScreen = async () => {
  try {
    const stream = await navigator.mediaDevices.getDisplayMedia({ video: true })
    if (videoRef.value) {
      videoRef.value.srcObject = stream
      videoRef.value.play()
      drawToCanvas()
    }
  } catch (err) {
    console.error('Error accessing display media:', err)
  }
}

const drawToCanvas = () => {
  const canvas = canvasRef.value
  const video = videoRef.value
  if (!canvas || !video) return
  const ctx = canvas.getContext('2d')
  if (!ctx) return
  if (!isCanvasSet) {
    canvas.width = 800
    canvas.height = 600
    isCanvasSet = true
  }
  ctx.drawImage(video, 0, 0, 800, 600)
  animationId = requestAnimationFrame(drawToCanvas)
}

const getPixelColor = (event: MouseEvent) => {
  const canvas = canvasRef.value
  if (!canvas) return
  const ctx = canvas.getContext('2d')
  if (!ctx) return
  const rect = canvas.getBoundingClientRect()
  const x = Math.floor((event.clientX - rect.left) * (canvas.width / rect.width))
  const y = Math.floor((event.clientY - rect.top) * (canvas.height / rect.height))
  const imageData = ctx.getImageData(x, y, 1, 1)
  const [r, g, b] = imageData.data
  color.value = `rgb(${r}, ${g}, ${b})`
}

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
})
</script>

<template>
  <div class="container">
    <header class="header">
      <h1>屏幕像素颜色获取器</h1>
      <p>点击按钮捕获屏幕（包括浏览器界面），然后点击画布获取像素颜色</p>
    </header>
    <main class="main">
      <button @click="captureScreen" class="capture-btn">捕获屏幕</button>
      <div class="canvas-container">
        <video ref="videoRef" class="video"></video>
        <canvas ref="canvasRef" @click="getPixelColor" class="canvas"></canvas>
      </div>
      <div v-if="color" class="color-display">
        <p>像素颜色: <span :style="{ color: color }">{{ color }}</span></p>
      </div>
    </main>
  </div>
</template>

<style scoped>
.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  color: white;
}

.header {
  text-align: center;
  margin-bottom: 30px;
}

.header h1 {
  font-size: 2.5rem;
  margin-bottom: 10px;
  text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
}

.header p {
  font-size: 1.2rem;
  opacity: 0.9;
}

.main {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.capture-btn {
  background: #4CAF50;
  color: white;
  border: none;
  padding: 15px 30px;
  font-size: 1.1rem;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0,0,0,0.2);
  margin-bottom: 20px;
}

.capture-btn:hover {
  background: #45a049;
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(0,0,0,0.3);
}

.canvas-container {
  width: 800px;
  height: 600px;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 8px 32px rgba(0,0,0,0.3);
  margin-bottom: 20px;
}

.video {
  display: none;
}

.canvas {
  display: block;
  max-width: 100%;
  height: auto;
  cursor: crosshair;
  border: 2px solid rgba(255,255,255,0.2);
}

.color-display {
  background: rgba(255,255,255,0.1);
  padding: 15px 25px;
  border-radius: 15px;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255,255,255,0.2);
}

.color-display p {
  font-size: 1.2rem;
  margin: 0;
}

.color-display span {
  font-weight: bold;
  font-size: 1.3rem;
}
</style>