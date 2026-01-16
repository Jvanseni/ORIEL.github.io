<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ORIEL BLAST</title>
    <style>
        :root {
            --bg-color: #121213;
            --grid-bg: #1e1e1e;
            --cell-bg: #2c2c2e;
            --primary-color: #007aff;
            --text-color: #ffffff;
        }

        body {
            background-color: var(--bg-color);
            color: var(--text-color);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
            touch-action: none;
        }

        #game-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 20px;
        }

        .header {
            text-align: center;
        }

        h1 { margin: 0; color: #ffcc00; letter-spacing: 2px; }
        #score-board { font-size: 24px; font-weight: bold; }

        /* Grid Styling */
        #grid {
            display: grid;
            grid-template-columns: repeat(8, 40px);
            grid-template-rows: repeat(8, 40px);
            gap: 4px;
            background-color: var(--grid-bg);
            padding: 8px;
            border-radius: 8px;
            box-shadow: 0 0 20px rgba(0,0,0,0.5);
        }

        .cell {
            width: 40px;
            height: 40px;
            background-color: var(--cell-bg);
            border-radius: 4px;
            transition: background-color 0.2s;
        }

        .cell.filled { background-color: #4cd964; border: 1px solid rgba(255,255,255,0.2); }

        /* Blocks Area */
        #blocks-container {
            display: flex;
            justify-content: space-around;
            width: 320px;
            height: 120px;
            margin-top: 20px;
        }

        .block-option {
            width: 80px;
            height: 80px;
            display: grid;
            cursor: grab;
            position: relative;
        }

        .block-part {
            width: 20px;
            height: 20px;
            border: 1px solid rgba(0,0,0,0.1);
            border-radius: 2px;
        }

        /* Overlay */
        #overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0,0,0,0.8);
            display: none;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 100;
        }

        button {
            padding: 10px 20px;
            font-size: 18px;
            background: #ffcc00;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <div id="game-container">
        <div class="header">
            <h1>ORIEL BLAST</h1>
            <div id="score-board">Score: 0</div>
        </div>

        <div id="grid"></div>

        <div id="blocks-container">
            </div>
    </div>

    <div id="overlay">
        <h2 style="font-size: 48px; color: red;">GAME OVER</h2>
        <p id="final-score" style="font-size: 24px;"></p>
        <button onclick="resetGame()">Main Lagi</button>
    </div>

    <script>
        const GRID_SIZE = 8;
        const gridElement = document.getElementById('grid');
        const blocksContainer = document.getElementById('blocks-container');
        const scoreElement = document.getElementById('score-board');
        
        let grid = Array(GRID_SIZE).fill().map(() => Array(GRID_SIZE).fill(0));
        let score = 0;

        // Definisi Bentuk Balok (L, I, Kotak, dll)
        const SHAPES = [
            [[1, 1], [1, 1]], // Square
            [[1, 1, 1, 1]], // Horizontal I
            [[1], [1], [1], [1]], // Vertical I
            [[1, 0], [1, 0], [1, 1]], // L
            [[0, 1], [0, 1], [1, 1]], // J
            [[1, 1, 1]], // Short I
            [[1, 1], [1, 0]], // Small L
            [[1]] // Single Dot
        ];

        const COLORS = ['#FF5E5E', '#FFBB33', '#4cd964', '#33B5E5', '#AA66CC', '#FF4444'];

        function initGrid() {
            gridElement.innerHTML = '';
            for (let r = 0; r < GRID_SIZE; r++) {
                for (let c = 0; c < GRID_SIZE; c++) {
                    const cell = document.createElement('div');
                    cell.className = 'cell';
                    cell.dataset.row = r;
                    cell.dataset.col = c;
                    gridElement.appendChild(cell);
                }
            }
        }

        function createBlockOptions() {
            blocksContainer.innerHTML = '';
            for (let i = 0; i < 3; i++) {
                const shape = SHAPES[Math.floor(Math.random() * SHAPES.length)];
                const color = COLORS[Math.floor(Math.random() * COLORS.length)];
                const blockDiv = document.createElement('div');
                blockDiv.className = 'block-option';
                blockDiv.draggable = true;
                blockDiv.dataset.shape = JSON.stringify(shape);
                blockDiv.dataset.color = color;

                blockDiv.style.gridTemplateColumns = `repeat(${shape[0].length}, 20px)`;
                
                shape.forEach(row => {
                    row.forEach(cell => {
                        const part = document.createElement('div');
                        part.className = 'block-part';
                        if (cell === 1) part.style.backgroundColor = color;
                        else part.style.opacity = '0';
                        blockDiv.appendChild(part);
                    });
                });

                blockDiv.addEventListener('dragstart', handleDragStart);
                blocksContainer.appendChild(blockDiv);
            }
        }

        let draggedBlock = null;

        function handleDragStart(e) {
            draggedBlock = e.target;
            e.dataTransfer.setData('text/plain', ''); // Required for Firefox
        }

        gridElement.addEventListener('dragover', (e) => e.preventDefault());

        gridElement.addEventListener('drop', (e) => {
            e.preventDefault();
            const rect = gridElement.getBoundingClientRect();
            const x = e.clientX - rect.left;
            const y = e.clientY - rect.top;
            
            const col = Math.floor(x / 44);
            const row = Math.floor(y / 44);
            
            const shape = JSON.parse(draggedBlock.dataset.shape);
            const color = draggedBlock.dataset.color;

            if (canPlace(shape, row, col)) {
                placeBlock(shape, row, col, color);
                draggedBlock.remove();
                checkLines();
                
                if (blocksContainer.children.length === 0) {
                    createBlockOptions();
                }

                if (isGameOver()) {
                    showGameOver();
                }
            }
        });

        function canPlace(shape, row, col) {
            for (let r = 0; r < shape.length; r++) {
                for (let c = 0; c < shape[r].length; c++) {
                    if (shape[r][c] === 1) {
                        let targetR = row + r;
                        let targetC = col + c;
                        if (targetR >= GRID_SIZE || targetC >= GRID_SIZE || grid[targetR][targetC] !== 0) {
                            return false;
                        }
                    }
                }
            }
            return true;
        }

        function placeBlock(shape, row, col, color) {
            for (let r = 0; r < shape.length; r++) {
                for (let c = 0; c < shape[r].length; c++) {
                    if (shape[r][c] === 1) {
                        grid[row + r][col + c] = color;
                        const cell = gridElement.children[(row + r) * GRID_SIZE + (col + c)];
                        cell.classList.add('filled');
                        cell.style.backgroundColor = color;
                    }
                }
            }
        }

        function checkLines() {
            let rowsToRemove = [];
            let colsToRemove = [];

            // Check Rows
            for (let r = 0; r < GRID_SIZE; r++) {
                if (grid[r].every(cell => cell !== 0)) rowsToRemove.push(r);
            }

            // Check Cols
            for (let c = 0; c < GRID_SIZE; c++) {
                let full = true;
                for (let r = 0; r < GRID_SIZE; r++) {
                    if (grid[r][c] === 0) full = false;
                }
                if (full) colsToRemove.push(c);
            }

            rowsToRemove.forEach(r => {
                for (let c = 0; c < GRID_SIZE; c++) grid[r][c] = 0;
                score += 10;
            });

            colsToRemove.forEach(c => {
                for (let r = 0; r < GRID_SIZE; r++) grid[r][c] = 0;
                score += 10;
            });

            updateVisualGrid();
            scoreElement.innerText = `Score: ${score}`;
        }

        function updateVisualGrid() {
            for (let r = 0; r < GRID_SIZE; r++) {
                for (let c = 0; c < GRID_SIZE; c++) {
                    const cell = gridElement.children[r * GRID_SIZE + c];
                    if (grid[r][c] === 0) {
                        cell.classList.remove('filled');
                        cell.style.backgroundColor = '';
                    } else {
                        cell.classList.add('filled');
                        cell.style.backgroundColor = grid[r][c];
                    }
                }
            }
        }

        function isGameOver() {
            const options = Array.from(blocksContainer.children);
            for (let opt of options) {
                const shape = JSON.parse(opt.dataset.shape);
                for (let r = 0; r < GRID_SIZE; r++) {
                    for (let c = 0; c < GRID_SIZE; c++) {
                        if (canPlace(shape, r, c)) return false;
                    }
                }
            }
            return options.length > 0;
        }

        function showGameOver() {
            document.getElementById('overlay').style.display = 'flex';
            document.getElementById('final-score').innerText = `Skor Akhir: ${score}`;
        }

        function resetGame() {
            grid = Array(GRID_SIZE).fill().map(() => Array(GRID_SIZE).fill(0));
            score = 0;
            scoreElement.innerText = `Score: 0`;
            document.getElementById('overlay').style.display = 'none';
            initGrid();
            createBlockOptions();
        }

        // Jalankan Game
        initGrid();
        createBlockOptions();

    </script>
</body>
</html>
