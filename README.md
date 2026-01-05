# Piece Out - Puzzle Game in C++/SFML

## 📋 Description

**Piece Out** is a puzzle game developed in C++ using the SFML library. The player manipulates pieces on a board to achieve specific objectives, such as moving a piece out of a zone or placing it on a target position.

## 🏗️ Architecture

The project follows an **MVC** (Model-View-Controller) architecture with the use of several design patterns:

### Design Patterns Used

- **Decorator** : Allows chaining effects (movement, rotation, symmetry) on pieces
- **Visitor** : Delegates actions to appropriate classes
- **Command** : Manages history with "Undo" functionality

### UML Diagram

![UML Diagram of the Piece Out project](diagramme.png)

*The complete UML diagram shows the relationships between GameController, GameModel, Piece and its derived classes, as well as the implementation of Decorator and Visitor patterns.*

## 🎮 Features

- **Piece Manipulation** : Movement by click-and-drag
- **Transformations** : Rotation and symmetry of pieces
- **Directional Arrows** : Visual indicators of possible movements
- **Undo System** : "Undo" function to return to the previous state
- **Collision Detection** : Prevents pieces from overlapping
- **Multiple Levels** : Several game configurations available

## 🛠️ Technologies Used

- **Language** : C++
- **Graphics Library** : SFML (Simple and Fast Multimedia Library)
- **Memory Management** : Smart pointers (`shared_ptr`)
- **Architecture** : MVC with design patterns

## 📦 Installation

### Prerequisites

- C++ compiler compatible with C++11 or higher
- SFML 2.5+ installed on your system
- CMake (optional but recommended)

### Compilation

The project uses a Makefile to simplify compilation.

```bash

# Compile the project
make

# Run the executable
./pieceOut

# Clean object files and executable
make clean
```

### Controls

- **Left Click** : Select and move a piece
- **Click on Arrow** : Move the piece in the indicated direction
- **U** : Undo the last action (Undo)
- **ESC** : Exit the game

## 🐛 Issues Resolved

1. **Undo Consistency** : Complete save of piece states (position, orientation, properties)
2. **Collisions** : Systematic verification before each movement
3. **Pivot Management** : Dynamic adjustment during rotations with decorators
4. **Object Lifecycle** : Use of `shared_ptr` to avoid double destructions

