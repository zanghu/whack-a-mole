<script setup lang="ts">
import { ref, computed, onUnmounted } from 'vue'

// 游戏配置
const GRID_SIZE = 4 // 4x4 网格
const GAME_DURATION = 30 // 游戏时长（秒）
const MIN_MOLE_TIME = 1000 // 地鼠最短停留时间（毫秒）
const MAX_MOLE_TIME = 2000 // 地鼠最长停留时间（毫秒）

// 游戏状态
const score = ref(0) // 得分
const timeLeft = ref(GAME_DURATION) // 剩余时间
const isPlaying = ref(false) // 游戏是否进行中
const molePosition = ref(-1) // 当前地鼠位置（-1 表示没有地鼠）
const timerId = ref<number | null>(null) // 倒计时定时器
const moleTimerId = ref<number | null>(null) // 地鼠出现定时器

// 计算总格子数
const totalCells = computed(() => GRID_SIZE * GRID_SIZE)

/**
 * 生成随机时间间隔（用于地鼠出现）
 */
function getRandomTime(): number {
  return Math.floor(Math.random() * (MAX_MOLE_TIME - MIN_MOLE_TIME + 1)) + MIN_MOLE_TIME
}

/**
 * 生成随机位置
 */
function getRandomPosition(): number {
  return Math.floor(Math.random() * totalCells.value)
}

/**
 * 显示地鼠
 */
function showMole(): void {
  if (!isPlaying.value) return

  // 确保新位置与当前位置不同
  let newPosition = getRandomPosition()
  while (newPosition === molePosition.value && totalCells.value > 1) {
    newPosition = getRandomPosition()
  }
  molePosition.value = newPosition

  // 设置下次地鼠出现的时间
  moleTimerId.value = window.setTimeout(showMole, getRandomTime())
}

/**
 * 开始游戏
 */
function startGame(): void {
  // 重置游戏状态
  resetGame()

  isPlaying.value = true

  // 开始显示地鼠
  showMole()

  // 开始倒计时
  timerId.value = window.setInterval(() => {
    timeLeft.value--

    // 时间到，结束游戏
    if (timeLeft.value <= 0) {
      endGame()
    }
  }, 1000)
}

/**
 * 结束游戏
 */
function endGame(): void {
  isPlaying.value = false
  molePosition.value = -1

  // 清除所有定时器
  if (timerId.value !== null) {
    clearInterval(timerId.value)
    timerId.value = null
  }
  if (moleTimerId.value !== null) {
    clearTimeout(moleTimerId.value)
    moleTimerId.value = null
  }
}

/**
 * 重置游戏状态
 */
function resetGame(): void {
  score.value = 0
  timeLeft.value = GAME_DURATION
  molePosition.value = -1

  // 清除所有定时器
  if (timerId.value !== null) {
    clearInterval(timerId.value)
    timerId.value = null
  }
  if (moleTimerId.value !== null) {
    clearTimeout(moleTimerId.value)
    moleTimerId.value = null
  }
}

/**
 * 处理点击地鼠
 */
function handleWhack(index: number): void {
  if (!isPlaying.value || index !== molePosition.value) return

  // 得分加 1
  score.value++

  // 地鼠消失
  molePosition.value = -1
}

// 组件卸载时清理定时器
onUnmounted(() => {
  if (timerId.value !== null) {
    clearInterval(timerId.value)
  }
  if (moleTimerId.value !== null) {
    clearTimeout(moleTimerId.value)
  }
})
</script>

<template>
  <div class="game-container">
    <h1>🎮 打地鼠游戏</h1>

    <!-- 游戏信息面板 -->
    <div class="info-panel">
      <div class="info-item">
        <span class="label">得分：</span>
        <span class="value score">{{ score }}</span>
      </div>
      <div class="info-item">
        <span class="label">剩余时间：</span>
        <span class="value time" :class="{ 'warning': timeLeft <= 10 }">{{ timeLeft }}秒</span>
      </div>
    </div>

    <!-- 游戏网格 -->
    <div class="grid">
      <div
        v-for="index in totalCells"
        :key="index"
        class="cell"
        :class="{
          'has-mole': molePosition === index - 1,
          'clickable': isPlaying && molePosition === index - 1
        }"
        @click="handleWhack(index - 1)"
      >
        <div class="hole">
          <div v-if="molePosition === index - 1" class="mole">
            🐹
          </div>
        </div>
      </div>
    </div>

    <!-- 控制按钮 -->
    <div class="controls">
      <button
        class="start-btn"
        @click="startGame"
        :disabled="isPlaying"
      >
        {{ isPlaying ? '游戏中...' : (timeLeft < GAME_DURATION ? '重新开始' : '开始游戏') }}
      </button>
    </div>

    <!-- 游戏结束提示 -->
    <div v-if="!isPlaying && timeLeft === 0" class="game-over">
      <h2>🎉 游戏结束！</h2>
      <p>你的最终得分是：<strong>{{ score }}</strong> 分</p>
      <p v-if="score >= 15" class="great-job">太棒了！你真是个打地鼠高手！🏆</p>
      <p v-else-if="score >= 8" class="good-job">不错哦！继续加油！👍</p>
      <p v-else class="encourage">再接再厉！相信自己可以的！💪</p>
    </div>

    <!-- 游戏说明 -->
    <div class="instructions">
      <h3>📖 游戏说明</h3>
      <ul>
        <li>点击"开始游戏"按钮开始</li>
        <li>地鼠会随机出现在 4x4 的网格中</li>
        <li>点击地鼠即可得分</li>
        <li>游戏时间为 30 秒</li>
        <li>尽可能多地打地鼠获得高分吧！</li>
      </ul>
    </div>
  </div>
</template>

<style scoped>
/* 游戏容器 */
.game-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  text-align: center;
}

/* 标题 */
h1 {
  color: #333;
  margin-bottom: 20px;
  font-size: 2rem;
}

h2 {
  color: #e74c3c;
  margin-bottom: 10px;
}

h3 {
  color: #34495e;
  margin-bottom: 10px;
}

/* 信息面板 */
.info-panel {
  display: flex;
  justify-content: center;
  gap: 40px;
  margin-bottom: 20px;
  padding: 15px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  border-radius: 10px;
  color: white;
}

.info-item {
  display: flex;
  align-items: center;
  gap: 8px;
}

.label {
  font-size: 1.1rem;
}

.value {
  font-size: 1.5rem;
  font-weight: bold;
}

.value.time.warning {
  color: #ffcc00;
  animation: pulse 0.5s infinite;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}

/* 游戏网格 */
.grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  margin: 20px 0;
  background: #8bc34a;
  padding: 15px;
  border-radius: 10px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);
}

/* 格子 */
.cell {
  aspect-ratio: 1;
  background: #5d4037;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: default;
  transition: all 0.1s ease;
}

/* 洞穴 */
.hole {
  width: 80%;
  height: 80%;
  background: #3e2723;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

/* 地鼠 */
.mole {
  font-size: 2.5rem;
  cursor: pointer;
  animation: popUp 0.2s ease-out;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
}

@keyframes popUp {
  0% {
    transform: scale(0);
  }
  100% {
    transform: scale(1);
  }
}

/* 可点击的地鼠 */
.clickable .mole {
  cursor: pointer;
}

.clickable .mole:active {
  transform: scale(0.9);
}

/* 控制按钮 */
.controls {
  margin: 20px 0;
}

.start-btn {
  padding: 15px 40px;
  font-size: 1.2rem;
  font-weight: bold;
  color: white;
  background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
  border: none;
  border-radius: 30px;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(245, 87, 108, 0.4);
}

.start-btn:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(245, 87, 108, 0.6);
}

.start-btn:active:not(:disabled) {
  transform: translateY(0);
}

.start-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

/* 游戏结束 */
.game-over {
  margin: 20px 0;
  padding: 20px;
  background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
  border-radius: 10px;
  animation: slideIn 0.5s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.game-over p {
  margin: 10px 0;
  font-size: 1.1rem;
}

.game-over strong {
  color: #e74c3c;
  font-size: 1.5rem;
}

.great-job {
  color: #f39c12;
  font-weight: bold;
}

.good-job {
  color: #27ae60;
  font-weight: bold;
}

.encourage {
  color: #3498db;
  font-weight: bold;
}

/* 游戏说明 */
.instructions {
  margin-top: 30px;
  padding: 20px;
  background: #ecf0f1;
  border-radius: 10px;
  text-align: left;
}

.instructions ul {
  list-style: none;
  padding: 0;
}

.instructions li {
  padding: 8px 0;
  padding-left: 25px;
  position: relative;
  color: #2c3e50;
}

.instructions li::before {
  content: '✓';
  position: absolute;
  left: 0;
  color: #27ae60;
  font-weight: bold;
}

/* 响应式设计 */
@media (max-width: 500px) {
  .game-container {
    padding: 10px;
  }

  h1 {
    font-size: 1.5rem;
  }

  .grid {
    gap: 5px;
    padding: 10px;
  }

  .mole {
    font-size: 1.8rem;
  }

  .info-panel {
    gap: 20px;
    padding: 10px;
  }

  .value {
    font-size: 1.2rem;
  }

  .start-btn {
    padding: 12px 30px;
    font-size: 1rem;
  }
}
</style>
