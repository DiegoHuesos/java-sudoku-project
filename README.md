# Java Sudoku

A Java desktop app for solving 9×9 Sudoku puzzles, built as a college project in 2019. Swing and JavaFX offer two ways to enter a puzzle and run the same solver.

| Board | Swing | JavaFX |
| --- | --- | --- |
| Empty | <img src="docs/screenshots/swing-empty.png" alt="Swing Sudoku board: Empty" width="420"> | <img src="docs/screenshots/javafx-empty.png" alt="JavaFX Sudoku board: Empty" width="420"> |
| Starting digits | <img src="docs/screenshots/swing-starting-digits.png" alt="Swing Sudoku board: Starting digits" width="420"> | <img src="docs/screenshots/javafx-starting-digits.png" alt="JavaFX Sudoku board: Starting digits" width="420"> |
| Solved | <img src="docs/screenshots/swing-solved.png" alt="Swing Sudoku board: Solved" width="420"> | <img src="docs/screenshots/javafx-solved.png" alt="JavaFX Sudoku board: Solved" width="420"> |

## Build and run on Windows

Open PowerShell in the repository root. Set `$jdk` to the `bin` folder of a JDK 8 installation that includes JavaFX 8. Use your own path if it differs from the example.

~~~powershell
$jdk = 'C:\Program Files\Java\jdk1.8.0_162\bin'
& "$jdk\javac.exe" -version
& "$jdk\java.exe" -version
~~~

Both checks should show `1.8.0` followed by an update number.

### Compile both interfaces

~~~powershell
New-Item -ItemType Directory -Force 'build/classes' | Out-Null
$sources = (Get-ChildItem 'src' -Recurse -Filter '*.java').FullName
& "$jdk\javac.exe" -encoding UTF-8 -d 'build/classes' $sources
~~~

### Run Swing

~~~powershell
& "$jdk\java.exe" -cp 'build/classes;src' GUI_SWING.MainSwing_KajiMaki
~~~

### Run JavaFX

~~~powershell
& "$jdk\java.exe" -cp 'build/classes;src' GUI_FXML.MainFX_KajiMaki
~~~

The `src` classpath entry lets JavaFX load its FXML and other resources. JavaFX 8 may print a warning because the FXML declares JavaFX 10.0.1. You can also open the included Ant project in NetBeans and select the Swing or JavaFX main class.

## How to use

- **Swing**. Select a cell and type a digit from 1 to 9. Click **Resolver** to solve the board or **Limpiar** to start over.
- **JavaFX**. Select a cell and use the on-screen keypad. Click **Solve** to solve the board or **Clear** to start over.

## Architecture

| Component | Responsibility |
| --- | --- |
| [Swing interface](src/GUI_SWING) | Provides an editable grid in a Swing view and connects it to the solver through a controller. |
| [JavaFX interface](src/GUI_FXML) | Defines the grid and controls in FXML and passes the entered puzzle to the same solver. |
| [Sudoku solver](src/CODE/SudokuKaji.java) | Stores the board in a 9×9 matrix implemented as a two-dimensional integer array, uses zero for empty cells, and searches for a solution. |
| [Set and iterator](src/CONJUNTO) | Provide a generic, array-backed set for computing and iterating through candidate digits. |

The project uses JDK 8, NetBeans/Ant project files, and JUnit 4.

## Recursive backtracking

Fill the empty cells so each row, column, and 3×3 box contains the digits 1 through 9 exactly once. The solver keeps the starting digits fixed.

1. Iterate over the matrix row by row to find the next empty cell.
2. Collect the digits already present in its row, column, and box. Take the union of those sets and subtract it from the set of digits 1 through 9. For example, if the three regions together contain `1, 2, 3, 5, 7, 8, 9`, the candidates are `4` and `6`.
3. Iterate over the candidate set. For each digit, place it in the matrix and call the recursive function `resuelve()` to solve the remaining cells. If a branch runs out of options, reset the cell to zero and backtrack. The search returns the first completed board it finds. It also stops if it exhausts the candidates or reaches the 15-second time limit.

## Tests

The [JUnit tests](test/CODE/SudokuKajiTest.java) cover checking whether a board is full, computing candidates, solving a puzzle, and rejecting invalid starting digits. All five passed on JDK 8 with JUnit 4.13.2 and Hamcrest Core 1.3.

## License

[MIT](LICENSE)
