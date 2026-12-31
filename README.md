# AI vs Flappy Bird

A JavaFX Flappy Bird simulation. A genetic algorithm trains the birds' neural networks by selecting a successful bird and mutating copies of its network for the next generation.

The network has 4 inputs, 7 hidden neurons and 2 outputs. It uses the normalised distance to the next pipe, the vertical distances to its edges and the bird's velocity. The larger output determines whether the bird jumps, subject to a cooldown.

## Setup

Install JDK 21 and the JavaFX 21 SDK for your operating system. JavaFX is required in addition to the JDK. Set `PATH_TO_FX` to the SDK's `lib` directory.

Run these commands from the repository root so the game can find `images/` and `fonts/`.

Windows PowerShell:

```powershell
$env:PATH_TO_FX = "C:\\path\\to\\javafx-sdk-21\\lib"
New-Item -ItemType Directory -Force out | Out-Null
javac --module-path "$env:PATH_TO_FX" --add-modules javafx.controls -d out Game.java Bird.java Pipe.java Layer.java NeuralNetwork.java
java --module-path "$env:PATH_TO_FX" --add-modules javafx.controls -cp out Game
```

Linux or macOS:

```sh
export PATH_TO_FX="/path/to/javafx-sdk-21/lib"
mkdir -p out
javac --module-path "$PATH_TO_FX" --add-modules javafx.controls -d out Game.java Bird.java Pipe.java Layer.java NeuralNetwork.java
java --module-path "$PATH_TO_FX" --add-modules javafx.controls -cp out Game
```

## Usage

Training starts automatically. The birds make their own jump decisions; there are no manual jump controls. The display shows the score and generation. Close the window to stop the simulation.

## Troubleshooting

- If `javafx.controls` is not found, check that `PATH_TO_FX` points to the JavaFX SDK's `lib` directory and that you are using a JDK.
- If images or the font fail to load, run from the repository root and check that `images/` and `fonts/` are present.
- On Linux, JavaFX needs GTK 3 and a graphical desktop session to display the window.
