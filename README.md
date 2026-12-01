# Java Sudoku

Originally built as a college project in 2019.

A Sudoku desktop app with a board solver, candidate calculation, and a custom set implementation. It includes Swing and JavaFX interfaces.

`src/CODE/` contains the Sudoku logic. `src/CONJUNTO/` contains the set and iterator.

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
