# Minesweeper (Vanilla JS)

<p align="center">
  <!-- Inline animated SVG banner (no external assets) -->
  <svg width="720" height="180" viewBox="0 0 720 180" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Minesweeper banner">
    <defs>
      <linearGradient id="bg" x1="0" x2="1" y1="0" y2="1">
        <stop offset="0%" stop-color="#1f2937"/>
        <stop offset="100%" stop-color="#0f172a"/>
      </linearGradient>
      <linearGradient id="cellGrad" x1="0" x2="0" y1="0" y2="1">
        <stop offset="0%" stop-color="#9ca3af"/>
        <stop offset="100%" stop-color="#6b7280"/>
      </linearGradient>
    </defs>
    <rect x="0" y="0" width="720" height="180" fill="url(#bg)" rx="16"/>

    <!-- Title -->
    <g transform="translate(360,42)" text-anchor="middle" font-family="Consolas, Menlo, Monaco, monospace">
      <text x="0" y="0" font-size="24" fill="#e5e7eb" opacity="0">
        Minesweeper
        <animate attributeName="opacity" from="0" to="1" dur="0.8s" fill="freeze"/>
      </text>
      <text x="0" y="24" font-size="12" fill="#a7f3d0" opacity="0">Vanilla HTML • CSS • JS
        <animate attributeName="opacity" begin="0.4s" from="0" to="1" dur="0.8s" fill="freeze"/>
      </text>
    </g>

    <!-- Grid preview (6x3) with animated reveal and mine flash -->
    <g transform="translate(210,70)">
      <!-- cells -->
      <g id="cells">
        <!-- generated cells -->
        <!-- 6 cols x 3 rows, 24x24 cells, 4px gap -->
        <script type="application/ecmascript"><![CDATA[
          const NS = 'http://www.w3.org/2000/svg';
          const root = document.currentScript.parentNode;
          const cols = 6, rows = 3, size = 24, gap = 4;
          const mines = new Set([2, 7, 11]);
          let idx = 0;
          for (let r = 0; r < rows; r++) {
            for (let c = 0; c < cols; c++) {
              const x = c * (size + gap);
              const y = r * (size + gap);
              const g = document.createElementNS(NS,'g');
              const rect = document.createElementNS(NS,'rect');
              rect.setAttribute('x', x);
              rect.setAttribute('y', y);
              rect.setAttribute('width', size);
              rect.setAttribute('height', size);
              rect.setAttribute('rx', 3);
              rect.setAttribute('fill', 'url(#cellGrad)');
              rect.setAttribute('stroke', '#e5e7eb');
              rect.setAttribute('stroke-width', '0.6');

              const text = document.createElementNS(NS,'text');
              text.setAttribute('x', x + size/2);
              text.setAttribute('y', y + size/2 + 4);
              text.setAttribute('text-anchor','middle');
              text.setAttribute('font-family','Consolas, Menlo, Monaco, monospace');
              text.setAttribute('font-size','12');
              text.setAttribute('fill','#e5e7eb');
              text.textContent = mines.has(idx) ? '💣' : (Math.floor(Math.random()*4));

              // fade-in animation
              rect.innerHTML = '<animate attributeName="opacity" from="0" to="1" dur="0.3s" begin="'+(0.1*idx)+'s" fill="freeze"/>';
              text.innerHTML = '<animate attributeName="opacity" from="0" to="1" dur="0.3s" begin="'+(0.12*idx)+'s" fill="freeze"/>';

              g.appendChild(rect);
              g.appendChild(text);
              root.appendChild(g);
              idx++;
            }
          }
        ]]></script>
      </g>

      <!-- mine flash highlight sweep -->
      <rect x="-200" y="-20" width="80" height="140" fill="#ef4444" opacity="0.10">
        <animate attributeName="x" from="-200" to="360" dur="2.6s" repeatCount="indefinite"/>
      </rect>
    </g>

  </svg>
</p>

### Overview

Classic Minesweeper implemented with plain HTML, CSS and JavaScript. A 10x10 grid with 20 randomly placed mines. Click cells to reveal numbers; avoid mines!

### Demo

- Open `index.html` directly in your browser.

### Features

- 10x10 grid generated dynamically
- 20 random mines each game
- Recursive reveal when a zero-adjacent cell is clicked
- Win detection when all safe cells are revealed
- Reset button to start a new game
- Optional test mode to show mines (toggle in `index.js`)

### Controls

- Left click on a cell to reveal it
- Click "Reset Game" to regenerate the board

### Project Structure

```
.
├── index.html   # App shell
├── style.css    # Minimal styling and states
├── index.js     # Game logic and grid generation
└── README.md
```

### Configuration

- In `index.js`, set `const testMode = true;` to visually reveal where mines are placed for debugging.

### How it Works

1. `generateGrid()` builds a 10x10 table and assigns a custom `mine` attribute to each cell.
2. `generateMines()` randomly sets 20 cells to `mine="true"`.
3. Clicking a cell runs `init(cell)` which:
   - Reveals the number of adjacent mines
   - Recursively opens neighbors when the number is zero
   - Ends the game if a mine is revealed and highlights all mines
4. `checkGameComplete()` alerts you when all safe cells are revealed.

### Development

- No build tools or dependencies required.
- Works on any modern browser. Just open `index.html`.

### Future Enhancements

- Right-click flagging
- Difficulty levels (board size, mine count)
- Timer and best scores
- Accessibility improvements and keyboard controls

### License

This project is open-source. Use it freely for learning and improvements.
