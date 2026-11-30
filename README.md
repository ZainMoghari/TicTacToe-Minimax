# Tic Tac Toe --- Minimax AI

**Course:** Analysis of Algorithms --- Spring 2026\
**Student:** Zeineddin Meghari,ayham abo daqqa,mohammed salama,mohhamed abo daqqa\
**SAP ID:** 71651,71589,71598,71595\
**Instructor:** Mr. Muhammad Usman Sharif

## Project Overview

A human-versus-computer Tic Tac Toe game. The human plays as `X`; the
computer plays as `O` using the **Minimax algorithm** to evaluate
possible future game states.

## Features

-   Interactive 3 × 3 game board.
-   Computer opponent powered by Minimax.
-   Win, loss, and draw detection.
-   C++ console version with input validation.
-   C++ benchmark option for average search time and visited-node
    counts.
-   Browser version built with HTML, CSS, and JavaScript.

## Files

  File                               Description
  ---------------------------------- ----------------------------------
  `TicTacToe_Minimax.cpp`            C++ implementation and benchmark
  `TicTacToe_Minimax_Website.html`   Browser version
  `README.md`                        Project documentation

## Run the Website

1.  Clone or download this repository.
2.  Open `TicTacToe_Minimax_Website.html` in a modern browser.
3.  Play as `X`; the computer responds as `O`.

No server or package installation is required.

## Compile and Run C++

Requires a C++ compiler such as GCC.

``` bash
g++ -std=c++11 -O2 TicTacToe_Minimax.cpp -o TicTacToe
```

Windows:

``` powershell
.\TicTacToe.exe
```

Linux/macOS:

``` bash
./TicTacToe
```

Choose `1` to play, `2` to run the benchmark, or `0` to exit.

## Minimax Scoring

-   Computer win: `10 - depth`
-   Human win: `depth - 10`
-   Draw: `0`

MAX (computer) chooses the highest score. MIN (human) chooses the lowest
score. The depth adjustment encourages faster wins and delays
unavoidable losses.

## Complexity

Let `b` be the branching factor and `d` the maximum search depth: -
General Minimax time: `O(b^d)`. - Auxiliary recursion-stack space:
`O(d)`. - Board storage: `O(1)` for the fixed nine-cell board. - `O(9!)`
is a loose upper bound on complete move sequences for the 3 × 3 game.

## Benchmark

Run option `2` in the C++ program. Record actual measurements from your
own computer in the report. Results depend on hardware, compiler, and
system load. Do not use estimated values as measured results.

## Limitations

-   Fixed 3 × 3 board.
-   No alpha-beta pruning in this version.
-   Search complexity grows for larger games.
-   Benchmark timings vary by environment.

## Academic Note

This repository supports an Analysis of Algorithms course project.
Review and test the code, insert your real benchmark measurements, and
add any submission details required by your instructor before
submitting.
