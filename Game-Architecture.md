# Game Architecture

This document outlines the technical architecture and design of the Doctor Who Space Invasion game.

---

## File Structure

```mermaid
graph TD
    Root[com4023Cw1Pygame/]
    PyGame[pyGame/]
    Assets[assets/]
    Sprites[sprites/]

    Main[doctorWhoSpaceInvasion.py<br/>Main game file]
    Start[startScreen.py<br/>Start screen module]
    GameOver[gameOverScreen.py<br/>Game over screen module]
    BG[background.py<br/>Background animation module]

    Logo[gameLogo.png<br/>1024x1024]

    Dalek[dalek.png<br/>67x128]
    Cyber[cyberman.png<br/>67x121]
    Angel[weepingAngel.png<br/>63x123]
    K9[k9.png<br/>90x76]
    Sonic[sonic.png<br/>128x31]

    Root --> PyGame
    PyGame --> Main
    PyGame --> Start
    PyGame --> GameOver
    PyGame --> BG
    PyGame --> Assets
    Assets --> Logo
    Assets --> Sprites
    Sprites --> Dalek
    Sprites --> Cyber
    Sprites --> Angel
    Sprites --> K9
    Sprites --> Sonic

    style Root fill:#E8E8E8,stroke:#666,color:#000
    style PyGame fill:#D0D0FF,stroke:#666,color:#000
    style Assets fill:#FFE0B2,stroke:#666,color:#000
    style Sprites fill:#FFCCBC,stroke:#666,color:#000
    style Main fill:#4A90E2,stroke:#2E5C8A,color:#fff
    style Start fill:#7B68EE,stroke:#5A4DB8,color:#fff
    style GameOver fill:#7B68EE,stroke:#5A4DB8,color:#fff
    style BG fill:#50C878,stroke:#3A9B5C,color:#fff
    style Logo fill:#FFD700,stroke:#DAA520,color:#000
    style Dalek fill:#FF6B6B,stroke:#CC5555,color:#fff
    style Cyber fill:#FF6B6B,stroke:#CC5555,color:#fff
    style Angel fill:#FF6B6B,stroke:#CC5555,color:#fff
    style K9 fill:#4ECDC4,stroke:#3A9B94,color:#fff
    style Sonic fill:#95E1D3,stroke:#6BB1A3,color:#000
```

---

## Architecture Diagram

```mermaid
graph TD
    Main[doctorWhoSpaceInvasion.py<br/>Main Game File]
    Start[startScreen.py<br/>Start Screen Module]
    GameOver[gameOverScreen.py<br/>Game Over Screen Module]
    Background[background.py<br/>Background Animation Module]
    Assets[assets/<br/>Game Assets]
    
    Main -->|imports| Start
    Main -->|imports| GameOver
    Main -->|imports| Background
    Start -->|imports| Background
    GameOver -->|imports| Background
    Main -->|loads assets from| Assets
    Start -->|loads assets from| Assets
    
    style Main fill:#4A90E2,stroke:#2E5C8A,color:#fff
    style Start fill:#7B68EE,stroke:#5A4DB8,color:#fff
    style GameOver fill:#7B68EE,stroke:#5A4DB8,color:#fff
    style Background fill:#50C878,stroke:#3A9B5C,color:#fff
    style Assets fill:#FFD700,stroke:#DAA520,color:#000
```

---

## Class Hierarchy

```mermaid
classDiagram
    Entity <|-- Invader
    Entity <|-- Defender
    Entity <|-- Barrier
    
    class Entity {
        +str name
        +int x
        +int y
        +int width
        +int height
        +image sprite
        +draw(screen)
        +getRect()
    }
    
    class Invader {
        +str name
        +tuple laserColour
        +int laserSpeed
        +int laserWidth
        +int laserHeight
        +int scoreValue
    }

    class Defender {
        +str name
        +int speed
        +tuple laserColour
        +int laserSpeed
        +int laserWidth
        +int laserHeight
    }

    class Barrier {
        +str name
        +int health
        +int maxHealth
    }

    class Laser {
        +int x
        +int y
        +int width
        +int height
        +tuple colour
        +int speed
        +move()
        +draw(screen)
        +getRect()
    }
```

---

## Game State Flow

```mermaid
stateDiagram-v2
    [*] --> START
    START --> PLAYING: Press SPACE
    PLAYING --> GAMEOVER: Lives = 0
    PLAYING --> GAMEOVER: All Invaders Destroyed
    GAMEOVER --> PLAYING: Press SPACE (Restart)
    GAMEOVER --> [*]: Press ESC (Quit)

    note right of START
        Display game logo
        Show invader information
    end note

    note right of PLAYING
        Active gameplay
        Player controls defender
        Invaders move and fire
        Collision detection
        Score tracking
    end note

    note right of GAMEOVER
        Display victory/defeat message
        Show final score
    end note
```

---

## Game Loop Structure

```mermaid
flowchart TD
    Start([Game Start]) --> Init[Initialise Pygame<br/>Load Assets<br/>Create Game Objects]
    Init --> Loop{Main Game Loop}

    Loop --> Events[Handle Events<br/>Keyboard Input]
    Events --> Update[Update Game State<br/>Move Entities<br/>Check Collisions]
    Update --> Render[Render Current Screen<br/>Based on Game State]
    Render --> Display[Update Display]
    Display --> Quit{Quit?}

    Quit -->|No| Loop
    Quit -->|Yes| End([Exit Game])
```

---

## Core Components

### 1. Main Game File (`doctorWhoSpaceInvasion.py`)

**Purpose**: Central game logic and coordination

**Key Responsibilities**:
- Game initialisation (Pygame, display, clock)
- Asset loading (sprites, fonts)
- Game object creation (invaders, defender, barriers)
- Main game loop (event handling, updates, rendering)
- Game state management (start, playing, gameover)
- Collision detection
- Score and lives tracking

### 2. Start Screen Module (`startScreen.py`)

**Purpose**: Display game introduction and instructions

**Key Responsibilities**:
- Display game logo
- Show invader types and point values
- Provide start instructions

### 3. Game Over Screen Module (`gameOverScreen.py`)

**Purpose**: Display game results and restart options

**Key Responsibilities**:
- Show victory or defeat message
- Display final score
- Provide restart/quit instructions

### 4. Background Module (`background.py`)

**Purpose**: Shared animated starfield background

**Key Responsibilities**:
- Animate stars (twinkling and drifting)
- Render starfield consistently across all screens

---

## Game Mechanics

### Player Controls
- **LEFT ARROW**: Move defender left
- **RIGHT ARROW**: Move defender right
- **SPACE**: Fire laser (during gameplay) / Start game / Restart game

### Invader Behaviour
- **Movement**: Horizontal movement with downward steps when reaching screen edges
- **Speed**: Increases as invaders are destroyed (dynamic difficulty)
- **Firing**: Random probability-based laser firing
- **Fire Rate**: Increases as invaders are destroyed to maintain consistent laser frequency

### Scoring System
- **Dalek**: 15 points
- **Cyberman**: 5 points
- **Weeping Angel**: 25 points

### Lives System
- **Starting Lives**: 3
- **Lose Life**: When hit by invader laser or invader collision
- **Respawn**: Defender respawns at centre if lives remain
- **Game Over**: When lives reach 0

### Victory Condition
- Destroy all invaders before running out of lives

### Collision Detection
- **Defender Laser vs Invader**: Destroy invader, increase score, remove laser
- **Invader Laser vs Defender**: Lose life, respawn or game over
- **Invader vs Defender**: Lose life, respawn or game over
- **Laser vs Barrier**: Reduce barrier health, remove laser if health depleted

---

## Visual Effects

### Animated Starfield Background
- **Twinkling**: Stars randomly change brightness (5% chance per frame, range 100-255)
- **Drifting**: Stars drift downwards at speeds based on size (larger = faster)
- **Wrapping**: Stars wrap to top when reaching bottom of screen
- **Consistency**: Same animation used across all game states

### Dynamic Difficulty
- **Invader Speed**: Multiplier = `totalInvaders / remainingInvaders` (capped at 3x base speed)
- **Fire Rate**: Adjusted = `baseRate * (totalInvaders / remainingInvaders)` (capped at 0.3)

---

## Configuration

### Display Settings
- **Resolution**: 800 x 600 pixels
- **Frame Rate**: 60 FPS
- **Background**: Black with animated white stars

### Game Settings
- **Invader Rows**: 3
- **Invader Columns**: 6
- **Invader Types**: Dalek, Cyberman, Weeping Angel (randomly selected per invader)
- **Barriers**: 4 barriers (randomly selected per barrier from barrier types)
- **Defender**: Randomly selected from defender types

**Note**: The game architecture supports multiple defender and barrier types through dictionary-based configuration. Currently only one type is defined for each (K9 for defender, Sonic Screwdriver for barrier), but additional types can be easily added to the `defenderTypes` and `barrierTypes` dictionaries without modifying the core game logic.

### Colour Scheme RGB
- **Defender Laser**: Green (0, 255, 0)
- **Invader Lasers**:
  - Dalek: Red (255, 0, 0)
  - Cyberman: Blue (0, 0, 255)
  - Weeping Angel: Purple (128, 0, 128)
- **UI Text**: White (255, 255, 255)
- **Victory Text**: Gold (255, 215, 0)
- **Defeat Text**: Red (255, 50, 50)

---

## Design Patterns Used

### Object-Oriented Programming
- **Inheritance**: `Entity` base class inherited by `Invader`, `Defender`, `Barrier`
  ```python
  class Entity:
      def __init__(self, name, x, y, width, height):
          self.name = name
          self.x = x
          self.y = y
          self.width = width
          self.height = height
          self.sprite = None

  class Invader(Entity):
      def __init__(self, name, x, y, spriteFile, laserColour, laserSpeed, ...):
          super().__init__(name, x, y, width, height)
          self.laserColour = laserColour
          self.laserSpeed = laserSpeed
          self.scoreValue = scoreValue
          # Load and scale sprite
  ```

- **Encapsulation**: Game objects contain their own properties and methods
  ```python
  class Defender(Entity):
      def __init__(self, name, x, y, spriteFile, laserColour, laserSpeed, ...):
          super().__init__(name, x, y, width, height)
          self.speed = speed
          self.laserColour = laserColour
          self.laserSpeed = laserSpeed
  ```

### Modular Design
- **Separation of Concerns**: Different files for different screens
  ```python
  # Main game file
  from startScreen import drawStartScreen
  from gameOverScreen import drawGameOverScreen
  from background import animateStars, drawStars
  ```

- **Reusability**: Shared background module used by all screens
  ```python
  # background.py - used by all screens
  def animateStars(backgroundStars, displayWidth, displayHeight):
      for star in backgroundStars:
          if random.random() < 0.05:  # 5% chance per frame
              star['brightness'] = random.randint(100, 255)
          star['y'] += star['size'] * 0.2

          # Wrap stars around when they go off screen
          if star['y'] > displayHeight:
              star['y'] = 0
              star['x'] = random.randint(0, displayWidth)

  def drawStars(screen, backgroundStars):
      for star in backgroundStars:
          starColour = (star['brightness'], star['brightness'], star['brightness'])
          pygame.draw.circle(screen, starColour, (int(star['x']), int(star['y'])), star['size'])
  ```

- **Maintainability**: Clear file structure and function organisation
  ```python
  # Example: Adding a new defender type
  defenderTypes = {
      "K9": {
          "spriteFile": "assets/sprites/k9.png",
          "speed": 5,
          "laserColour": (0, 255, 0)
      },
      "TARDIS": {  # New defender type
          "spriteFile": "assets/sprites/tardis.png",
          "speed": 3,
          "laserColour": (0, 100, 255)
      }
  }
  # No other code changes needed - game automatically supports it
  ```

---