# Jumbo 3D Sudoku

Three 9×9 Sudoku grids on the top, right and front faces of a cube, playable in the browser. Built with plain JavaScript and [Three.js](https://threejs.org).

![A cube with a Sudoku grid on each of its three visible faces, beside a number pad and a progress panel](docs/screenshot.png)

## Features

- Easy, medium and hard puzzles, generated in the browser. The generator removes numbers only while the puzzle still has a single solution.
- Pencil notes, hints, undo and a timer.
- A view of the whole cube, or of one face at a time.
- A progress bar for each face.

## Run it locally

You need [Node.js](https://nodejs.org).

```bash
git clone https://github.com/foojanbabaeeian/3Dsudoku.git
cd 3Dsudoku
npm install
npm run serve
```

Then open http://localhost:5174.

## Controls

| Input | Action |
|---|---|
| Click a cell | Select it |
| 1 to 9 | Enter a number, or a note when Notes is on |
| 0, Delete or Backspace | Erase |
| Arrow keys | Move the selection |
| Ctrl+Z or Cmd+Z | Undo |

## Files

| Path | What it is |
|---|---|
| `index.html` | The page, its styles and the control panel |
| `app.js` | The puzzle generator and solver, the 3D scene and the game logic |
| `Movie/` | A separate movie recommender experiment in Python |
| `vite-project/` | An unused Vite starter |
