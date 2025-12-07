# Sources and Credits

This page documents all external libraries and assets used in the Doctor Who Space Invasion game.

---

## Python Libraries

### Pygame
- **Purpose**: Main game development library for graphics, sprites, collision detection, and game loop management
- **Official Documentation**: https://www.pygame.org/docs/
- **Usage in Project**:
  - Graphics and sprite rendering
  - Collision detection
  - Event handling (keyboard input)
  - Game loop and frame rate control

### sys (Python Standard Library)
- **Purpose**: System-specific parameters and functions
- **Documentation**: https://docs.python.org/3/library/sys.html
- **Usage in Project**: Clean game exit with `sys.exit()`

### random (Python Standard Library)
- **Purpose**: Generate pseudo-random numbers
- **Documentation**: https://docs.python.org/3/library/random.html
- **Usage in Project**:
  - Randomly select invader types, defender types, and barrier types
  - Generate random probabilities for invader laser firing
  - Generate random star positions and brightness values

### os (Python Standard Library)
- **Purpose**: Operating system interface for file path handling
- **Documentation**: https://docs.python.org/3/library/os.html
- **Usage in Project**: Construct cross-platform file paths for loading assets

---

## Game Assets

### Game Logo
- **File**: `assets/gameLogo.png` - [View on GitHub](https://github.com/RobsonHarrison/com4023Cw1Pygame/blob/main/pyGame/assets/gameLogo.png)
- **Dimensions**: 1024 x 1024 pixels
- **Source**: Generated using Microsoft Copilot (AI-generated image)
- **Usage**: Displayed on start screen (scaled to 250x250)

### Sprite Images

#### Invader Sprites
- **File**: `assets/sprites/dalek.png` - [View on GitHub](https://github.com/RobsonHarrison/com4023Cw1Pygame/blob/main/pyGame/assets/sprites/dalek.png)
  - **Dimensions**: 67 x 128 pixels
  - **Source**: https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/1ebd221d-3581-4775-8f4c-086c377bc4c3/df3y3hf-b8a1b51d-ff73-4f20-bfa0-b7c9a874912b.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiIvZi8xZWJkMjIxZC0zNTgxLTQ3NzUtOGY0Yy0wODZjMzc3YmM0YzMvZGYzeTNoZi1iOGExYjUxZC1mZjczLTRmMjAtYmZhMC1iN2M5YTg3NDkxMmIucG5nIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.O1TiD2fwwOX_eU70phYUTNhOa9MkJiqXba2yPdS8d7c
  - **Usage**: Dalek invader enemy (15 points)

- **File**: `assets/sprites/cyberman.png` - [View on GitHub](https://github.com/RobsonHarrison/com4023Cw1Pygame/blob/main/pyGame/assets/sprites/cyberman.png)
  - **Dimensions**: 67 x 121 pixels
  - **Source**: https://www.vhv.rs/dpng/d/414-4142348_transparent-cyberman-png-doctor-who-cyberman-png-png.png
  - **Usage**: Cyberman invader enemy (5 points)

- **File**: `assets/sprites/weepingAngel.png` - [View on GitHub](https://github.com/RobsonHarrison/com4023Cw1Pygame/blob/main/pyGame/assets/sprites/weepingAngel.png)
  - **Dimensions**: 63 x 123 pixels
  - **Source**: https://m.media-amazon.com/images/I/71M4sWDsfKL.jpg
  - **Usage**: Weeping Angel invader enemy (25 points)

#### Defender Sprites
- **File**: `assets/sprites/k9.png` - [View on GitHub](https://github.com/RobsonHarrison/com4023Cw1Pygame/blob/main/pyGame/assets/sprites/k9.png)
  - **Dimensions**: 90 x 76 pixels
  - **Source**: https://e7.pngegg.com/pngimages/363/12/png-clipart-k9-fourth-doctor-dog-ninth-doctor-doctor-angle-people.png
  - **Usage**: K9 defender (player character)

#### Barrier Sprites
- **File**: `assets/sprites/sonic.png` - [View on GitHub](https://github.com/RobsonHarrison/com4023Cw1Pygame/blob/main/pyGame/assets/sprites/sonic.png)
  - **Dimensions**: 128 x 31 pixels
  - **Source**: https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSbfRVgtINVZzaLSWfZfP8z67S5V-yIKqoAT0wR5W9W8wewXeE&s
  - **Usage**: Sonic Screwdriver barrier (player protection)

### Image Processing
**All sourced images were processed using PixelLab AI to give them a pixelated effect in keeping with the retro gaming theme.**
- **Tool**: PixelLab AI
- **URL**: https://www.pixellab.ai/create

#### Original vs. Pixelated Comparison

| Asset | Original Image | Pixelated Version (In Game) |
|-------|----------------|----------------------------|
| **Game Logo** | ![Original Logo](https://raw.githubusercontent.com/RobsonHarrison/com4023Cw1Pygame/main/pyGame/assets/gameLogo.png) | ![Game Logo](https://raw.githubusercontent.com/RobsonHarrison/com4023Cw1Pygame/main/pyGame/assets/gameLogo.png) |
| **Dalek** | ![Original Dalek](https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/1ebd221d-3581-4775-8f4c-086c377bc4c3/df3y3hf-b8a1b51d-ff73-4f20-bfa0-b7c9a874912b.png?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7InBhdGgiOiIvZi8xZWJkMjIxZC0zNTgxLTQ3NzUtOGY0Yy0wODZjMzc3YmM0YzMvZGYzeTNoZi1iOGExYjUxZC1mZjczLTRmMjAtYmZhMC1iN2M5YTg3NDkxMmIucG5nIn1dXSwiYXVkIjpbInVybjpzZXJ2aWNlOmZpbGUuZG93bmxvYWQiXX0.O1TiD2fwwOX_eU70phYUTNhOa9MkJiqXba2yPdS8d7c) <br> *(Note: Image may not display if authentication token expires)* | ![Dalek Sprite](https://raw.githubusercontent.com/RobsonHarrison/com4023Cw1Pygame/main/pyGame/assets/sprites/dalek.png) |
| **Cyberman** | ![Original Cyberman](https://www.vhv.rs/dpng/d/414-4142348_transparent-cyberman-png-doctor-who-cyberman-png-png.png) | ![Cyberman Sprite](https://raw.githubusercontent.com/RobsonHarrison/com4023Cw1Pygame/main/pyGame/assets/sprites/cyberman.png) |
| **Weeping Angel** | ![Original Weeping Angel](https://m.media-amazon.com/images/I/71M4sWDsfKL.jpg) | ![Weeping Angel Sprite](https://raw.githubusercontent.com/RobsonHarrison/com4023Cw1Pygame/main/pyGame/assets/sprites/weepingAngel.png) |
| **K9** | ![Original K9](https://e7.pngegg.com/pngimages/363/12/png-clipart-k9-fourth-doctor-dog-ninth-doctor-doctor-angle-people.png) | ![K9 Sprite](https://raw.githubusercontent.com/RobsonHarrison/com4023Cw1Pygame/main/pyGame/assets/sprites/k9.png) |
| **Sonic Screwdriver** | ![Original Sonic](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSbfRVgtINVZzaLSWfZfP8z67S5V-yIKqoAT0wR5W9W8wewXeE&s) | ![Sonic Sprite](https://raw.githubusercontent.com/RobsonHarrison/com4023Cw1Pygame/main/pyGame/assets/sprites/sonic.png) |

---


