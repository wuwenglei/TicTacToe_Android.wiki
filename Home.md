**Welcome to the TicTacToe_Android wiki!**

**This is the project of Android APP TicTacToe.**

**Project's requirement:**
1. Click a button to put a cell value.
2. There is a text box showing statistics of wins and draws.
3. There is a button to clear the statistics.
4. There is a button to restart the game.
5. There is a display showing the current game status.
6. The user can let the computer play.

**Instructions for how to manually do:**
    The source code of the APP is Java. To install the APP, you need to have an
  Android 4.1+ device (Pixel API 29), and install the APP using TicTacToe.apk at the top level of the repository TicTacToe_Android.

**The architecture of the system:**
    Multi-layer architecture. 
    Key files:
      ./app/src/main/res/layout/activity_main.xml (UI)
      ./app/src/build/generated/source/buildConfig/debug/com/example/tictactoe/MainActivity.java (Application Logic)
      ./app/src/build/generated/source/buildConfig/debug/com/example/tictactoe/MainActivity.java (Application Logic)
    Class diagram:
      ./classDiagram.png
    Hints on how to modify the system to add new features:
      Use Android Studio, and open the project at the top level of the repository TicTacToe_Android.

**List of tests:**

Open the APP on an Android device.

The display shows "PLAYING".

Statistics show: "X wins 0 games. O wins 0 games. 0 draws."

Click the fifth square, the fifth square shows "X".

Click the first square, the first square shows "O".

Click the second square, the second square shows "X".

Click the ninth square, the ninth square shows "O".

Click the eighth square, the eighth square shows "X".

The display shows "XWIN".

Statistics show: "X wins 1 games. O wins 0 games. 0 draws."

Click the button "RESTART", the display shows "PLAYING", all squares become empty.

Switch on the computer.

Click the third square, the third square shows "X".

The computer generates "O" in the ninth square.

Click the fourth square, the fourth square shows "X".

The computer generates "O" in the second square.

Switch off the computer.

Click the first square, the first square shows "X".

Switch on the computer.

Click the eighth square, the eighth square shows "O".

The computer generates "X" in the seventh square.

The display shows "XWIN".

Statistics show: "X wins 2 games. O wins 0 games. 0 draws."

Click the button "CLEAR", statistics show: "X wins 0 games. O wins 0 games. 0 draws."

Click the button "RESTART", the display shows "PLAYING", all squares become empty.


