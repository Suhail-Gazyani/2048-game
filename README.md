<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Classic 2048</title>
<style>
  body {
    font-family: Arial, sans-serif;
    background: #faf8ef;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
  }
  .game-container {
    text-align: center;
  }
  h1 {
    margin: 0;
    color: #776e65;
  }
  .score {
    background: #bbada0;
    color: white;
    padding: 8px 16px;
    border-radius: 4px;
    display: inline-block;
    margin: 10px 0;
    font-weight: bold;
  }
  .grid {
    display: grid;
    grid-template-columns: repeat(4, 80px);
    grid-gap: 10px;
    background: #bbada0;
    padding: 10px;
    border-radius: 6px;
    margin-top: 10px;
  }
  .cell {
    width: 80px;
    height: 80px;
    background: #cdc1b4;
    display: flex;
    justify-content: center;
    align-items: center;
    font-size: 24px;
    font-weight: bold;
    border-radius: 4px;
    color: #776e65;
  }
  /* Tile colors */
  .n2 { background: #eee4da; }
  .n4 { background: #ede0c8; }
  .n8 { background: #f2b179; color: white; }
  .n16 { background: #f59563; color: white; }
  .n32 { background: #f67c5f; color: white; }
  .n64 { background: #f65e3b; color: white; }
  .n128 { background: #edcf72; color: white; }
  .n256 { background: #edcc61; color: white; }
  .n512 { background: #edc850; color: white; }
  .n1024 { background: #edc53f; color: white; }
  .n2048 { background: #edc22e; color: white; }
  button {
    margin-top: 10px;
    padding: 6px 12px;
    font-size: 16px;
    cursor: pointer;
  }
</style>
</head>
<body>
<div class="game-container">
  <h1>2048</h1>
  <div class="score" id="score">Score: 0</div>
  <div class="grid" id="grid"></div>
  <button onclick="newGame()">New Game</button>
</div>

<script>
  const size = 4;
  let grid = [];
  let score = 0;

  function initGrid() {
    const gridEl = document.getElementById('grid');
    gridEl.innerHTML = '';
    for (let i = 0; i < size * size; i++) {
      const cell = document.createElement('div');
      cell.className = 'cell';
      gridEl.appendChild(cell);
    }
  }

  function updateGrid() {
    const cells = document.querySelectorAll('.cell');
    cells.forEach((cell, i) => {
      const value = grid[Math.floor(i / size)][i % size];
      cell.textContent = value === 0 ? '' : value;
      cell.className = 'cell';
      if (value > 0) cell.classList.add('n' + value);
    });
    document.getElementById('score').textContent = 'Score: ' + score;
  }

  function addRandomTile() {
    let emptyCells = [];
    for (let r = 0; r < size; r++) {
      for (let c = 0; c < size; c++) {
        if (grid[r][c] === 0) emptyCells.push({ r, c });
      }
    }
    if (emptyCells.length > 0) {
      const { r, c } = emptyCells[Math.floor(Math.random() * emptyCells.length)];
      grid[r][c] = Math.random() < 0.9 ? 2 : 4;
    }
  }

  function slide(row) {
    row = row.filter(val => val);
    for (let i = 0; i < row.length - 1; i++) {
      if (row[i] === row[i + 1]) {
        row[i] *= 2;
        score += row[i];
        row[i + 1] = 0;
      }
    }
    row = row.filter(val => val);
    while (row.length < size) row.push(0);
    return row;
  }

  function moveLeft() {
    let moved = false;
    for (let r = 0; r < size; r++) {
      let newRow = slide(grid[r]);
      if (grid[r].toString() !== newRow.toString()) moved = true;
      grid[r] = newRow;
    }
    return moved;
  }

  function moveRight() {
    let moved = false;
    for (let r = 0; r < size; r++) {
      let newRow = slide(grid[r].slice().reverse()).reverse();
      if (grid[r].toString() !== newRow.toString()) moved = true;
      grid[r] = newRow;
    }
    return moved;
  }

  function moveUp() {
    let moved = false;
    for (let c = 0; c < size; c++) {
      let col = [];
      for (let r = 0; r < size; r++) col.push(grid[r][c]);
      let newCol = slide(col);
      if (col.toString() !== newCol.toString()) moved = true;
      for (let r = 0; r < size; r++) grid[r][c] = newCol[r];
    }
    return moved;
  }

  function moveDown() {
    let moved = false;
    for (let c = 0; c < size; c++) {
      let col = [];
      for (let r = 0; r < size; r++) col.push(grid[r][c]);
      let newCol = slide(col.reverse()).reverse();
      if (col.toString() !== newCol.toString()) moved = true;
      for (let r = 0; r < size; r++) grid[r][c] = newCol[r];
    }
    return moved;
  }

  function canMove() {
    for (let r = 0; r < size; r++) {
      for (let c = 0; c < size; c++) {
        if (grid[r][c] === 0) return true;
        if (c < size - 1 && grid[r][c] === grid[r][c + 1]) return true;
        if (r < size - 1 && grid[r][c] === grid[r + 1][c]) return true;
      }
    }
    return false;
  }

  function handleMove(dir) {
    let moved = false;
    if (dir === 'left') moved = moveLeft();
    if (dir === 'right') moved = moveRight();
    if (dir === 'up') moved = moveUp();
    if (dir === 'down') moved = moveDown();
    if (moved) {
      addRandomTile();
      updateGrid();
      if (!canMove()) alert('Game Over!');
    }
  }

  window.addEventListener('keydown', e => {
    if (e.key === 'ArrowLeft') handleMove('left');
    if (e.key === 'ArrowRight') handleMove('right');
    if (e.key === 'ArrowUp') handleMove('up');
    if (e.key === 'ArrowDown') handleMove('down');
  });

  // Touch Controls for mobile
  let startX, startY;
  document.addEventListener('touchstart', e => {
    startX = e.touches[0].clientX;
    startY = e.touches[0].clientY;
  });
  document.addEventListener('touchend', e => {
    let dx = e.changedTouches[0].clientX - startX;
    let dy = e.changedTouches[0].clientY - startY;
    if (Math.abs(dx) > Math.abs(dy)) {
      if (dx > 30) handleMove('right');
      else if (dx < -30) handleMove('left');
    } else {
      if (dy > 30) handleMove('down');
      else if (dy < -30) handleMove('up');
    }
  });

  function newGame() {
    grid = Array.from({ length: size }, () => Array(size).fill(0));
    score = 0;
    addRandomTile();
    addRandomTile();
    updateGrid();
  }

  initGrid();
  newGame();
</script>
</body>
</html>
