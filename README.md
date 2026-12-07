# Brick Breaker

A classic brick breaker game written in Java with Swing. Move the paddle to bounce the ball and destroy all the bricks.

## Gameplay

- 21 bricks (3 rows × 7 columns)
- Each brick destroyed: **+5 points**
- Destroy all the bricks to win; if the ball falls below the paddle, the game is over

| Key | Action |
|---|---|
| `←` / `→` | move the paddle |
| `Enter` | restart after a win or a game over |

## Run

Requires **Java 21+** and **Maven**.

```bash
mvn compile exec:java
```

## Project structure

```text
src/main/java/com/mycompany/brickBreacker/
├── Main.java          game window
├── Gameplay.java      game loop, ball, paddle, collisions, score
└── MapGenerator.java  brick layout and drawing
```
