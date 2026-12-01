# Java Sudoku

A Java desktop app for solving 9×9 Sudoku puzzles, built as a college project in 2019. Enter a puzzle’s starting digits in either the Swing or JavaFX interface. Both use the same solver, which represents the board as a 9×9 integer matrix and uses a custom set to find valid candidates for each empty cell. The solver tries those candidates recursively and backtracks when a choice leads to a dead end.

## The Sudoku problem

Given a partially filled 9×9 grid, fill the empty cells so that every row, column, and 3×3 box contains the digits 1 through 9 exactly once. The starting digits stay fixed.

## Architecture

| Component | Responsibility |
| --- | --- |
| [Swing interface](src/GUI_SWING) | Provides an editable grid in a Swing view and connects it to the solver through a controller. |
| [JavaFX interface](src/GUI_FXML) | Defines the grid and controls in FXML and passes the entered puzzle to the same solver. |
| [Sudoku solver](src/CODE/SudokuKaji.java) | Stores the board in a 9×9 matrix implemented as a two-dimensional integer array, uses zero for empty cells, and searches for a solution. |
| [Set and iterator](src/CONJUNTO) | Provide a generic, array-backed set for computing and iterating through candidate digits. |

The project uses JDK 8, NetBeans/Ant project files, and JUnit 4.

## Recursive backtracking

1. Iterate over the matrix row by row to find the next empty cell.
2. Collect the digits already present in its row, column, and box. Take the union of those sets and subtract it from the set of digits 1 through 9. For example, if the three regions together contain `1, 2, 3, 5, 7, 8, 9`, the candidates are `4` and `6`.
3. Iterate over the candidate set. For each digit, place it in the matrix and call the recursive function `resuelve()` to solve the remaining cells. If a branch runs out of options, reset the cell to zero and backtrack. The search stops at the first completed board or when it reaches its time limit.

The custom set makes the rules part of candidate generation, so the search only tries digits that satisfy the current row, column, and box constraints.

## Run on Windows

Use JDK 8. Use a distribution that includes JavaFX 8 to compile all sources, as in the verified build below. From the repository root in PowerShell:

~~~powershell
New-Item -ItemType Directory -Force build/classes | Out-Null
$sources = (Get-ChildItem src -Recurse -Filter '*.java').FullName
javac -encoding UTF-8 -d build/classes $sources
java -cp "build/classes;src" GUI_SWING.MainSwing_KajiMaki
~~~

For the JavaFX interface, run `java -cp "build/classes;src" GUI_FXML.MainFX_KajiMaki`. The source directory on the runtime classpath makes UI assets available. You can also open the existing project in NetBeans and run the Swing entry point.

## Tests

The existing suite is under `test/`. All 3 tests passed on JDK 8 with JUnit 4.13.2 and Hamcrest Core 1.3.

[MIT license](LICENSE)
