<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'

// ==================== 游戏配置常量 ====================
const GRID_SIZE = 4 // 4x4 网格
const DEFAULT_GAME_DURATION = 30 // 默认游戏时长（秒）
const MIN_MOLE_TIME = 1000 // 地鼠最短停留时间（毫秒）
const MAX_MOLE_TIME = 2000 // 地鼠最长停留时间（毫秒）
const TOP_COUNT = 5 // 历史记录展示数量
const STORAGE_KEY = 'whack-a-mole-top-scores' // localStorage 存储键名

// ==================== 地鼠类型定义 ====================
interface MoleType {
  id: number
  icon: string
  points: number
  name: string
}

// 三种地鼠类型：1 分、2 分、3 分
const MOLE_TYPES: MoleType[] = [
  { id: 1, icon: '🐹', points: 1, name: '普通地鼠' },
  { id: 2, icon: '🐭', points: 2, name: '快速老鼠' },
  { id: 3, icon: '🦫', points: 3, name: '金色河狸' }
]

// ==================== 历史记录类型定义 ====================
interface ScoreRecord {
  username: string
  score: number
  date: string
}

// ==================== 游戏状态变量 ====================
// 基础游戏状态
const score = ref(0) // 当前得分
const timeLeft = ref(DEFAULT_GAME_DURATION) // 剩余时间
const isPlaying = ref(false) // 游戏是否进行中
const isGameOver = ref(false) // 游戏是否结束
const gameDuration = ref(DEFAULT_GAME_DURATION) // 用户设置的游戏时长（秒）

// 地鼠相关状态
const molePosition = ref(-1) // 当前地鼠位置（-1 表示没有地鼠）
const currentMoleType = ref<MoleType | null>(null) // 当前地鼠类型

// 定时器引用
const timerId = ref<number | null>(null) // 倒计时定时器
const moleTimerId = ref<number | null>(null) // 地鼠出现定时器

// 击中动画状态
interface HitAnimation {
  id: number
  position: number
  points: number
}
const hitAnimations = ref<HitAnimation[]>([])
let animationIdCounter = 0

// 历史记录相关状态
const topScores = ref<ScoreRecord[]>([])
const showUsernameModal = ref(false) // 是否显示用户名输入框
const usernameInput = ref('') // 用户名输入
const finalScore = ref(0) // 游戏结束时的最终得分

// ==================== 计算属性 ====================
// 计算总格子数
const totalCells = computed(() => GRID_SIZE * GRID_SIZE)

// 是否允许开始游戏
const canStartGame = computed(() => {
  return gameDuration.value > 0 && !isPlaying.value
})

// ==================== 历史记录管理函数 ====================
/**
 * 从 localStorage 加载历史记录
 */
function loadTopScores(): void {
  try {
    const stored = localStorage.getItem(STORAGE_KEY)
    if (stored) {
      topScores.value = JSON.parse(stored)
    }
  } catch (e) {
    console.error('加载历史记录失败:', e)
    topScores.value = []
  }
}

/**
 * 保存历史记录到 localStorage
 */
function saveTopScores(): void {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(topScores.value))
  } catch (e) {
    console.error('保存历史记录失败:', e)
  }
}

/**
 * 检查分数是否能进入 Top 5
 */
function isTopScore(newScore: number): boolean {
  if (newScore <= 0) return false
  if (topScores.value.length < TOP_COUNT) return true
  const minScore = topScores.value[topScores.value.length - 1]?.score ?? 0
  return newScore > minScore
}

/**
 * 将新分数添加到 Top 5 列表
 */
function addScoreToTopList(username: string, scoreValue: number): void {
  const newRecord: ScoreRecord = {
    username,
    score: scoreValue,
    date: new Date().toLocaleDateString('zh-CN')
  }

  // 添加新记录
  topScores.value.push(newRecord)

  // 按分数降序排序
  topScores.value.sort((a, b) => b.score - a.score)

  // 只保留前 5 名
  topScores.value = topScores.value.slice(0, TOP_COUNT)

  // 保存到 localStorage
  saveTopScores()
}

// ==================== 游戏逻辑函数 ====================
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
 * 随机选择地鼠类型（三种地鼠等概率出现）
 */
function getRandomMoleType(): MoleType {
  const randomIndex = Math.floor(Math.random() * MOLE_TYPES.length)
  return MOLE_TYPES[randomIndex]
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

  // 随机选择地鼠类型
  currentMoleType.value = getRandomMoleType()

  // 设置下次地鼠出现的时间
  moleTimerId.value = window.setTimeout(showMole, getRandomTime())
}

/**
 * 开始游戏
 */
function startGame(): void {
  // 重置游戏状态
  resetGame()

  // 使用用户设置的时长
  timeLeft.value = gameDuration.value

  isPlaying.value = true
  isGameOver.value = false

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
  isGameOver.value = true
  molePosition.value = -1
  currentMoleType.value = null

  // 清除所有定时器
  if (timerId.value !== null) {
    clearInterval(timerId.value)
    timerId.value = null
  }
  if (moleTimerId.value !== null) {
    clearTimeout(moleTimerId.value)
    moleTimerId.value = null
  }

  // 记录最终得分
  finalScore.value = score.value

  // 检查是否进入 Top 5
  if (isTopScore(score.value)) {
    showUsernameModal.value = true
    usernameInput.value = ''
  }
}

/**
 * 重置游戏状态
 */
function resetGame(): void {
  score.value = 0
  timeLeft.value = gameDuration.value
  molePosition.value = -1
  currentMoleType.value = null
  isGameOver.value = false
  hitAnimations.value = []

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
  if (!isPlaying.value || index !== molePosition.value || !currentMoleType.value) return

  // 根据地鼠类型增加对应分数
  const points = currentMoleType.value.points
  score.value += points

  // 添加击中动画效果
  addHitAnimation(index, points)

  // 地鼠消失
  molePosition.value = -1
  currentMoleType.value = null
}

/**
 * 添加击中动画
 */
function addHitAnimation(position: number, points: number): void {
  const animation: HitAnimation = {
    id: ++animationIdCounter,
    position,
    points
  }
  hitAnimations.value.push(animation)

  // 1 秒后移除动画
  setTimeout(() => {
    hitAnimations.value = hitAnimations.value.filter(a => a.id !== animation.id)
  }, 1000)
}

/**
 * 提交用户名到历史记录
 */
function submitUsername(): void {
  const username = usernameInput.value.trim() || '匿名玩家'
  addScoreToTopList(username, finalScore.value)
  showUsernameModal.value = false
  usernameInput.value = ''
}

/**
 * 关闭用户名输入框
 */
function closeUsernameModal(): void {
  showUsernameModal.value = false
  usernameInput.value = ''
}

// ==================== 生命周期钩子 ====================
// 组件挂载时加载历史记录
onMounted(() => {
  loadTopScores()
})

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

    <!-- 游戏设置区域（仅在游戏未开始时显示） -->
    <div v-if="!isPlaying && !isGameOver" class="settings-panel">
      <div class="setting-item">
        <label for="gameDuration">游戏时长（秒）：</label>
        <input
          id="gameDuration"
          type="number"
          v-model.number="gameDuration"
          min="1"
          max="300"
          class="duration-input"
        />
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
          <!-- 地鼠 -->
          <div v-if="molePosition === index - 1 && currentMoleType" class="mole">
            <span class="mole-icon">{{ currentMoleType.icon }}</span>
            <span class="mole-points" :class="'points-' + currentMoleType.points">
              {{ currentMoleType.points }}分
            </span>
          </div>
        </div>
        <!-- 击中动画效果 -->
        <div
          v-for="anim in hitAnimations"
          :key="anim.id"
          v-show="anim.position === index - 1"
          class="hit-animation"
        >
          +{{ anim.points }}
        </div>
      </div>
    </div>

    <!-- 控制按钮 -->
    <div class="controls">
      <button
        class="start-btn"
        @click="startGame"
        :disabled="!canStartGame"
      >
        {{ isPlaying ? '游戏中...' : (timeLeft < gameDuration && timeLeft > 0 ? '重新开始' : '开始游戏') }}
      </button>
    </div>

    <!-- 游戏结束提示 -->
    <div v-if="isGameOver" class="game-over">
      <h2>🎉 游戏结束！</h2>
      <p>你的最终得分是：<strong>{{ score }}</strong> 分</p>
      <p v-if="score >= 15" class="great-job">太棒了！你真是个打地鼠高手！🏆</p>
      <p v-else-if="score >= 8" class="good-job">不错哦！继续加油！👍</p>
      <p v-else class="encourage">再接再厉！相信自己可以的！💪</p>
    </div>

    <!-- 历史记录排行榜 -->
    <div class="leaderboard">
      <h3>🏆 历史 Top {{ TOP_COUNT }}</h3>
      <div v-if="topScores.length === 0" class="no-records">
        暂无记录，快来创造第一个记录吧！
      </div>
      <ul v-else class="score-list">
        <li
          v-for="(record, idx) in topScores"
          :key="idx"
          class="score-item"
          :class="{ 'top-1': idx === 0, 'top-2': idx === 1, 'top-3': idx === 2 }"
        >
          <span class="rank">{{ idx + 1 }}</span>
          <span class="username">{{ record.username }}</span>
          <span class="record-score">{{ record.score }}分</span>
          <span class="record-date">{{ record.date }}</span>
        </li>
      </ul>
    </div>

    <!-- 用户名输入弹窗 -->
    <div v-if="showUsernameModal" class="modal-overlay" @click.self="closeUsernameModal">
      <div class="modal">
        <h3>🎊 恭喜进入 Top {{ TOP_COUNT }}！</h3>
        <p>本局得分：<strong>{{ finalScore }}</strong> 分</p>
        <p>请输入您的用户名：</p>
        <input
          type="text"
          v-model="usernameInput"
          placeholder="请输入用户名（最多 10 个字符）"
          maxlength="10"
          class="username-input"
          @keyup.enter="submitUsername"
          ref="usernameInputRef"
        />
        <div class="modal-buttons">
          <button class="submit-btn" @click="submitUsername">提交</button>
          <button class="cancel-btn" @click="closeUsernameModal">跳过</button>
        </div>
      </div>
    </div>

    <!-- 游戏说明 -->
    <div class="instructions">
      <h3>📖 游戏说明</h3>
      <ul>
        <li>设置游戏时长后，点击"开始游戏"按钮开始</li>
        <li>地鼠会随机出现在 4x4 的网格中</li>
        <li><span class="mole-type">🐹 普通地鼠</span> - 1 分</li>
        <li><span class="mole-type">🐭 快速老鼠</span> - 2 分</li>
        <li><span class="mole-type">🦫 金色河狸</span> - 3 分</li>
        <li>点击地鼠即可得分，尽可能多地打地鼠获得高分吧！</li>
        <li>历史最高分 Top 5 将展示在下方排行榜中</li>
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

/* 设置面板 */
.settings-panel {
  background: #fff;
  border-radius: 10px;
  padding: 15px;
  margin-bottom: 20px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.setting-item {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
}

.setting-item label {
  font-size: 1rem;
  color: #333;
}

.duration-input {
  width: 80px;
  padding: 8px 12px;
  font-size: 1rem;
  border: 2px solid #ddd;
  border-radius: 5px;
  text-align: center;
  transition: border-color 0.3s;
}

.duration-input:focus {
  outline: none;
  border-color: #667eea;
}

.duration-input::-webkit-inner-spin-button,
.duration-input::-webkit-outer-spin-button {
  opacity: 1;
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
  position: relative;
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

/* 地鼠容器 */
.mole {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  cursor: pointer;
  animation: popUp 0.2s ease-out;
  user-select: none;
  -webkit-tap-highlight-color: transparent;
}

/* 地鼠图标 */
.mole-icon {
  font-size: 2.5rem;
  line-height: 1;
}

/* 地鼠分数标签 */
.mole-points {
  font-size: 0.7rem;
  font-weight: bold;
  padding: 2px 6px;
  border-radius: 10px;
  color: white;
  margin-top: -5px;
}

.mole-points.points-1 {
  background: #4caf50;
}

.mole-points.points-2 {
  background: #2196f3;
}

.mole-points.points-3 {
  background: #ff9800;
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

.clickable .mole:active .mole-icon {
  transform: scale(0.9);
}

/* 击中动画效果 */
.hit-animation {
  position: absolute;
  top: 10%;
  font-size: 1.5rem;
  font-weight: bold;
  color: #ffeb3b;
  text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
  animation: floatUp 1s ease-out forwards;
  pointer-events: none;
  z-index: 10;
}

@keyframes floatUp {
  0% {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
  100% {
    opacity: 0;
    transform: translateY(-50px) scale(1.5);
  }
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

/* 历史记录排行榜 */
.leaderboard {
  margin-top: 30px;
  padding: 20px;
  background: #fff;
  border-radius: 10px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.leaderboard h3 {
  margin-bottom: 15px;
  color: #f39c12;
}

.no-records {
  color: #999;
  font-size: 0.9rem;
  padding: 20px;
}

.score-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.score-item {
  display: flex;
  align-items: center;
  padding: 10px 15px;
  margin: 5px 0;
  background: #f8f9fa;
  border-radius: 8px;
  gap: 15px;
}

.score-item.top-1 {
  background: linear-gradient(135deg, #ffd700 0%, #ffec8b 100%);
  box-shadow: 0 2px 5px rgba(255, 215, 0, 0.3);
}

.score-item.top-2 {
  background: linear-gradient(135deg, #c0c0c0 0%, #e8e8e8 100%);
  box-shadow: 0 2px 5px rgba(192, 192, 192, 0.3);
}

.score-item.top-3 {
  background: linear-gradient(135deg, #cd7f32 0%, #e8a87c 100%);
  box-shadow: 0 2px 5px rgba(205, 127, 50, 0.3);
}

.rank {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  background: #333;
  color: white;
  border-radius: 50%;
  font-weight: bold;
  font-size: 0.9rem;
}

.top-1 .rank {
  background: #ffd700;
  color: #333;
}

.top-2 .rank {
  background: #c0c0c0;
  color: #333;
}

.top-3 .rank {
  background: #cd7f32;
  color: white;
}

.username {
  flex: 1;
  text-align: left;
  font-weight: 500;
  color: #333;
}

.record-score {
  font-weight: bold;
  color: #e74c3c;
  font-size: 1.1rem;
  min-width: 50px;
}

.record-date {
  font-size: 0.8rem;
  color: #999;
  min-width: 70px;
}

/* 用户名输入弹窗 */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal {
  background: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
  text-align: center;
  max-width: 400px;
  width: 90%;
  animation: modalSlideIn 0.3s ease-out;
}

@keyframes modalSlideIn {
  from {
    opacity: 0;
    transform: translateY(-50px) scale(0.8);
  }
  to {
    opacity: 1;
    transform: translateY(0) scale(1);
  }
}

.modal h3 {
  color: #f39c12;
  margin-bottom: 15px;
}

.modal p {
  margin: 10px 0;
  color: #333;
}

.modal strong {
  color: #e74c3c;
  font-size: 1.3rem;
}

.username-input {
  width: 100%;
  padding: 12px;
  font-size: 1rem;
  border: 2px solid #ddd;
  border-radius: 8px;
  margin: 15px 0;
  text-align: center;
  transition: border-color 0.3s;
}

.username-input:focus {
  outline: none;
  border-color: #667eea;
}

.modal-buttons {
  display: flex;
  gap: 10px;
  justify-content: center;
  margin-top: 15px;
}

.submit-btn,
.cancel-btn {
  padding: 10px 25px;
  font-size: 1rem;
  font-weight: bold;
  border: none;
  border-radius: 25px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.submit-btn {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.submit-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 10px rgba(102, 126, 234, 0.4);
}

.cancel-btn {
  background: #e0e0e0;
  color: #666;
}

.cancel-btn:hover {
  background: #d0d0d0;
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

.mole-type {
  display: inline-block;
  padding: 2px 8px;
  background: #fff;
  border-radius: 15px;
  margin: 0 5px;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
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

  .mole-icon {
    font-size: 1.8rem;
  }

  .info-panel {
    gap: 20px;
    padding: 10px;
    flex-direction: column;
  }

  .value {
    font-size: 1.2rem;
  }

  .start-btn {
    padding: 12px 30px;
    font-size: 1rem;
  }

  .score-item {
    flex-wrap: wrap;
    gap: 8px;
  }

  .username {
    width: 100%;
    text-align: center;
  }

  .record-score,
  .record-date {
    min-width: auto;
  }
}
</style>
