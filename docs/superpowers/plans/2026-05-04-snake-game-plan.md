# 贪吃蛇 Web 游戏 — 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 构建手机网页端可玩的经典极简贪吃蛇游戏（单 HTML 文件）

**Architecture:** 单文件 `index.html`，HTML 结构 + CSS 样式 + Canvas 游戏渲染。`setInterval` 驱动游戏循环，touch/keyboard 双输入，零依赖。

**Tech Stack:** 纯 HTML/CSS/JS，Canvas API

---

## 文件结构

```
snake-game/
├── index.html          # 游戏全部代码（HTML + CSS + JS）
└── docs/
    └── superpowers/
        ├── specs/
        │   └── 2026-05-04-snake-game-design.md
        └── plans/
            └── 2026-05-04-snake-game-plan.md
```

---

### Task 1: 创建 HTML 骨架与 Canvas 布局

**Files:**
- Create: `index.html`

- [ ] **Step 1: 写入基础 HTML 结构**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>贪吃蛇</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  body {
    background: #1a1a2e;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    min-height: 100vh;
    font-family: -apple-system, sans-serif;
    touch-action: none;
    user-select: none;
    -webkit-user-select: none;
  }
  #score {
    color: #eee;
    font-size: 24px;
    margin-bottom: 12px;
    letter-spacing: 2px;
  }
  #canvas-wrapper {
    position: relative;
    width: min(400px, 95vw);
    height: min(400px, 95vw);
  }
  canvas {
    display: block;
    width: 100%;
    height: 100%;
    background: #16213e;
    border: 2px solid #0f3460;
    border-radius: 4px;
  }
  #game-over {
    display: none;
    position: absolute;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background: rgba(0,0,0,0.7);
    flex-direction: column;
    align-items: center;
    justify-content: center;
    border-radius: 4px;
    color: #eee;
  }
  #game-over h2 { font-size: 28px; margin-bottom: 8px; }
  #game-over p { font-size: 18px; margin-bottom: 20px; }
  #game-over button {
    background: #e94560;
    color: #fff;
    border: none;
    padding: 12px 32px;
    font-size: 18px;
    border-radius: 8px;
    cursor: pointer;
  }
</style>
</head>
<body>
  <div id="score">分数: 0</div>
  <div id="canvas-wrapper">
    <canvas id="game"></canvas>
    <div id="game-over">
      <h2>游戏结束</h2>
      <p id="final-score"></p>
      <button id="restart">重新开始</button>
    </div>
  </div>
  <script>
    // Game logic here
  </script>
</body>
</html>
```

- [ ] **Step 2: 在浏览器打开，确认布局正确**

用手机或 Chrome DevTools 移动端模拟打开 `index.html`，确认：Canvas 正居中、分数在上方、背景深色。

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: HTML 骨架与 Canvas 布局"
```

---

### Task 2: 游戏核心逻辑

**Files:**
- Modify: `index.html` — 替换 `<script>` 部分

- [ ] **Step 1: 写入游戏核心 JS 逻辑**

将 `<script>// Game logic here</script>` 替换为：

```javascript
const COLS = 20;
const ROWS = 20;
const CELL = 20; // canvas internal pixel size per cell
const SPEED = 150; // ms per frame

const canvas = document.getElementById('game');
const ctx = canvas.getContext('2d');
canvas.width = COLS * CELL;
canvas.height = ROWS * CELL;

const scoreEl = document.getElementById('score');
const gameOverEl = document.getElementById('game-over');
const finalScoreEl = document.getElementById('final-score');
const restartBtn = document.getElementById('restart');

let snake, food, direction, nextDirection, score, gameLoop, gameRunning;

function init() {
  snake = [
    {x: 10, y: 10},
    {x: 9, y: 10},
    {x: 8, y: 10},
  ];
  direction = {x: 1, y: 0};
  nextDirection = {x: 1, y: 0};
  score = 0;
  gameRunning = true;
  scoreEl.textContent = '分数: 0';
  gameOverEl.style.display = 'none';
  placeFood();
}

function placeFood() {
  const occupied = new Set(snake.map(s => `${s.x},${s.y}`));
  const free = [];
  for (let x = 0; x < COLS; x++) {
    for (let y = 0; y < ROWS; y++) {
      if (!occupied.has(`${x},${y}`)) free.push({x, y});
    }
  }
  food = free[Math.floor(Math.random() * free.length)];
}

function update() {
  direction = nextDirection;
  const head = {x: snake[0].x + direction.x, y: snake[0].y + direction.y};

  // Collision: walls
  if (head.x < 0 || head.x >= COLS || head.y < 0 || head.y >= ROWS) {
    return gameOver();
  }
  // Collision: self
  if (snake.some(s => s.x === head.x && s.y === head.y)) {
    return gameOver();
  }

  snake.unshift(head);
  if (head.x === food.x && head.y === food.y) {
    score += 10;
    scoreEl.textContent = '分数: ' + score;
    placeFood();
  } else {
    snake.pop();
  }
}

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Food
  ctx.fillStyle = '#e94560';
  ctx.fillRect(food.x * CELL + 2, food.y * CELL + 2, CELL - 4, CELL - 4);

  // Snake
  snake.forEach((s, i) => {
    ctx.fillStyle = i === 0 ? '#53d769' : '#4ecca3';
    ctx.fillRect(s.x * CELL + 1, s.y * CELL + 1, CELL - 2, CELL - 2);
  });
}

function tick() {
  update();
  draw();
}

function gameOver() {
  gameRunning = false;
  clearInterval(gameLoop);
  finalScoreEl.textContent = '得分: ' + score;
  gameOverEl.style.display = 'flex';
}

function start() {
  if (gameLoop) clearInterval(gameLoop);
  init();
  draw();
  gameLoop = setInterval(tick, SPEED);
}

// Input handlers (Task 3 will add touch)
document.addEventListener('keydown', e => {
  if (!gameRunning) return;
  switch (e.key) {
    case 'ArrowUp':    if (direction.y === 0) nextDirection = {x: 0, y: -1}; e.preventDefault(); break;
    case 'ArrowDown':  if (direction.y === 0) nextDirection = {x: 0, y: 1}; e.preventDefault(); break;
    case 'ArrowLeft':  if (direction.x === 0) nextDirection = {x: -1, y: 0}; e.preventDefault(); break;
    case 'ArrowRight': if (direction.x === 0) nextDirection = {x: 1, y: 0}; e.preventDefault(); break;
  }
});

restartBtn.addEventListener('click', start);

start();
```

- [ ] **Step 2: 桌面端测试验证**

Chrome 打开 `index.html`，确认：
- 蛇从左向右移动
- 方向键可以改变蛇的移动方向
- 不能反向移动（向右时按左无效）
- 吃到食物（红色方块）蛇变长，分数 +10
- 撞墙游戏结束，显示遮罩 + 分数 + 重开按钮
- 撞自己也会游戏结束
- 点击重开按钮可以重新开始

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 游戏核心逻辑 — 移动、食物、碰撞、计分"
```

---

### Task 3: 触控滑动支持

**Files:**
- Modify: `index.html` — 在 `<script>` 末尾、`start()` 调用前插入触控代码

- [ ] **Step 1: 添加触控滑动检测**

在 `restartBtn.addEventListener('click', start);` 之上插入：

```javascript
// Touch swipe
let touchStartX, touchStartY;
const MIN_SWIPE = 30;

canvas.addEventListener('touchstart', e => {
  e.preventDefault();
  touchStartX = e.touches[0].clientX;
  touchStartY = e.touches[0].clientY;
}, {passive: false});

canvas.addEventListener('touchend', e => {
  if (!gameRunning) return;
  const dx = e.changedTouches[0].clientX - touchStartX;
  const dy = e.changedTouches[0].clientY - touchStartY;
  const absDx = Math.abs(dx);
  const absDy = Math.abs(dy);

  if (Math.max(absDx, absDy) < MIN_SWIPE) return;

  if (absDx > absDy) {
    // Horizontal
    if (dx > 0 && direction.x === 0) nextDirection = {x: 1, y: 0};
    else if (dx < 0 && direction.x === 0) nextDirection = {x: -1, y: 0};
  } else {
    // Vertical
    if (dy > 0 && direction.y === 0) nextDirection = {x: 0, y: 1};
    else if (dy < 0 && direction.y === 0) nextDirection = {x: 0, y: -1};
  }
});
```

- [ ] **Step 2: 手机端触控测试**

用手机打开 `index.html`（可通过 `python3 -m http.server 8080` 在局域网测试），确认：
- 上下左右滑动能改变蛇的方向
- 防反向滑动生效
- 短距离滑动（<30px）不触发方向改变

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: 触控滑动支持"
```

---

### Task 4: 最终验证

- [ ] **Step 1: 完整验收测试**

对照设计的验收标准逐项确认：

| # | 标准 | 结果 |
|---|------|------|
| 1 | 手机浏览器打开可正常游玩 | |
| 2 | 方向键（桌面）+ 滑动（手机）均可操控 | |
| 3 | 撞墙/撞自己后显示游戏结束界面 | |
| 4 | 点击重新开始可重置游戏 | |
| 5 | 分数正确累计 | |
| 6 | Canvas 在手机上占满宽度，不超过 400px | |
| 7 | 滑动距离 < 30px 不触发方向改变 | |

- [ ] **Step 2: 如有问题，修复后重新验证**
- [ ] **Step 3: 最终 commit**

```bash
git add index.html
git commit -m "chore: 最终验收通过"
```
