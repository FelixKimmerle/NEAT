# NEAT

An implementation of NeuroEvolution of Augmenting Topologies, following
[Stanley & Miikkulainen, "Evolving Neural Networks through Augmenting Topologies" (2002)](https://nn.cs.utexas.edu/downloads/papers/stanley.ec02.pdf),
with interactive examples drawn with SFML 3.

![A solved run of the circle example: the evolved network with four hidden nodes, and its decision region enclosing the inside points](images/circle.png)

## Build

The build system is [nobcpp](https://github.com/FelixKimmerle/nobcpp), a single header in this
repository. It needs a C++20 compiler (neat itself is C++17), CMake and git. SFML is downloaded and
built automatically, so it does not have to be installed.

    c++ -std=c++20 -o nobcpp nobcpp.cpp   # once, it rebuilds itself afterwards
    ./nobcpp release

On Linux, building SFML needs the usual system development packages
(X11, Xrandr, Xcursor, Xi, OpenGL, udev).

## Run

    ./build/release/neat                          # XOR, interactive
    ./build/release/neat --task circle            # the larger example
    ./build/release/neat --seed 42                # reproducible run
    ./build/release/neat --bench 100              # repeat the paper's XOR experiment 100 times
    ./build/release/neat --task circle --bench 30

### Options

| Option | Description |
|---|---|
| `--task xor\|circle` | Task to start with (default `xor`) |
| `--seed N` | Seed for the random generator, makes a run reproducible |
| `--bench RUNS` | Run the task that many times without a window and print averages |

### Controls

| Key | Action |
|---|---|
| `Right` | Evolve one generation |
| `Enter` | Evolve ten generations |
| `A` | Auto run on/off (one generation every 100 ms) |
| `R` | Start a new run of the current task |
| `T` | Switch task (XOR / Circle) |
| `Up` / `Down` | Pick the sample shown (stops cycling) |
| `C` | Cycle through the samples automatically on/off |
| `Space` | Show innovation numbers and disabled connections |
| Mouse wheel | Zoom |
| `Esc` | Quit |

A run starts paused at generation 1 and stops evolving once the task is solved.

The window shows the best network of the current generation, colored by its activations for
the selected sample, and a plot of what the network computes over the whole input range
(green = 1), with the samples on top (white = 1, black = 0, red outline = misclassified).

## Examples

### XOR

Section 4.2 of the paper. XOR cannot be computed without a hidden node.
Over 100 runs: solved every time, on average after 65 generations with 4.4 hidden nodes
(paper: 32 generations, 2.35 hidden nodes).

![A solved XOR run with three hidden nodes](images/xor.png)

### Circle

Classify the points of a 5x5 grid as inside or outside a circle. Every sigmoid node can only
cut the plane along a line, so the network needs several hidden nodes to enclose the inside.
On this grid the inside points form a 3x3 block, so the learned region looks like a rounded square.
Over 30 runs: 27 solved within 1000 generations, on average after 290 generations with
5.8 hidden nodes and 27 connections (screenshot at the top).

## Code

- `Gen` connection gene, `Genome` genotype with mutation, crossover and compatibility distance
- `InnovationManager` historical markings shared by the whole population
- `Population` speciation, explicit fitness sharing, stagnation and reproduction
- `NN` the phenotype (feed-forward evaluation)
- `Tasks` the examples, `NetworkView`, `DecisionPlot`, `ThickLine` drawing
- `Config` all parameters, defaults from section 4.1 of the paper; deviations are commented
