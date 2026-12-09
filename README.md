*This project has been created as part of the 42 curriculum by livliege and lade-kon.*

# cub3D

![score](https://img.shields.io/badge/score-111%2F100-brightgreen)

A first-person 3D maze in C, rendered with **raycasting**, the technique behind Wolfenstein 3D, using the MLX42 graphics library.

## Description

cub3D reads a scene description from a `.cub` file and lets you walk through the maze in first person. The 3D view is made from a 2D map: 900 rays are cast from the player across the field of view until they hit a wall, and the distance to that wall decides how tall each wall slice is drawn.

**Mandatory:**
- different **wall textures** for walls facing north, south, east and west;
- different **floor and ceiling colours**;
- move with `W` `A` `S` `D`, look left and right with the arrow keys, quit with `ESC` or the window's close button;
- strict **parsing** of the `.cub` file: any error in the file gives `Error` and an explanation.

**Bonus (partly done, hence 111/100):**
- **wall collisions**: you can't walk through walls;
- a **minimap** showing the map, the player and the rays.

We also added distance **shading** (walls get darker the further away they are).

## The `.cub` file

```
NO ./textures/red_brick_wall.png
SO ./textures/mossy_brick_wall.png
WE ./textures/wood_wall.png
EA ./textures/cobble_stone_wall.png

F 20,20,20
C 200,100,0

111111
100101
101001
1100N1
111111
```

- `NO`, `SO`, `WE`, `EA`: the texture (PNG) for each wall direction;
- `F` and `C`: floor and ceiling colour as `R,G,B`;
- the map: `1` is a wall, `0` is empty space, and `N`, `S`, `E` or `W` is the player's start position and viewing direction. The map has to be closed by walls, and spaces count as "outside the map".

## Instructions

cub3D uses [MLX42](https://github.com/codam-coding-college/MLX42), which is included in `lib/MLX42` and built with CMake. You need `cmake` and GLFW:

```sh
# Debian / Ubuntu
sudo apt install build-essential cmake libglfw3-dev
```

> ⚠️ **Before you build:** adjust the window size to your screen. It's set to **1800 × 1800 pixels**, for the big screens at Codam, so on a laptop you'll only see part of the window. Change `WINDOW_WIDTH` and `WINDOW_HEIGHT` in [`incl/macros.h`](incl/macros.h), and keep the window square; see [Window size](#window-size) below.

```sh
make            # builds MLX42, libft and cub3D
make clean      # removes object files
make fclean     # also removes the executable
make re         # fclean + all

./cub3D maps/good/test_whitespace.cub
```

`maps/good/` has valid maps, and `maps/bad/` has more than 30 invalid ones (missing textures, wrong colours, open walls, several players, …) that should all be rejected with an error.

### Window size

The window size is set in [`incl/macros.h`](incl/macros.h):

```c
# define WINDOW_WIDTH	1800
# define WINDOW_HEIGHT	1800
```

The window has to be **square**: give `WINDOW_WIDTH` and `WINDOW_HEIGHT` the same value. Choose a size that fits on your screen, for example `1000` on a laptop, and rebuild with `make re`. The 3D view fills the whole window at any size, and the minimap scales along automatically (it's a fifth of the window, set by `MINIMAP_SCALE`).

### Controls

| Key | Action |
|---|---|
| `W` / `S` | move forward / backward |
| `A` / `D` | move left / right (strafe) |
| `←` / `→` | look left / right |
| `ESC` | quit |

## How it works

1. **Parsing** (`src/parsing/`): the file is read, then the textures, colours and map are validated. The map is checked for one player, valid characters and walls all around (spaces are filled in and checked as well).
2. **Raycasting** (`src/raycasting_and_rendering/`): 900 rays (`NUMB_RAYS`) are cast at evenly spread angles within the 60° field of view, and each ray draws a vertical strip of the screen (the strips together fill the whole window width). The **DDA algorithm** steps through the grid one cell border at a time (the next vertical or horizontal grid line, whichever is closer) until it hits a wall. This is fast because it only checks grid lines, not every pixel.
3. **Fisheye correction:** the distance is multiplied by `cos(ray angle − player angle)`, otherwise walls at the edges of the screen look curved.
4. **Drawing a wall slice:** the wall height is inversely proportional to the corrected distance. The texture is chosen by which side of the wall was hit (north, south, east or west), and the exact hit point decides which column of the texture is used. Then the slice is drawn pixel by pixel, darker the further away it is.
5. **Movement** (`src/player_movement/`): the keys change the player's position and angle. Before moving, the new position is checked against the walls, and diagonal movement is normalized so it isn't faster.
6. **Minimap** (`src/minimap/`): the 2D map, the rays and the player are drawn on top of the 3D view.

## What I learned

- **Raycasting:** turning a 2D grid into a 3D-looking world with rays, the DDA algorithm, and fixing the fisheye effect.
- **Trigonometry in practice:** angles, `sin`/`cos`, direction vectors and field of view.
- **Textures:** mapping a 2D image onto a wall slice, and avoiding stretched or mirrored textures.
- **Strict parsing:** a file format with many possible mistakes, and a test map for each one.
- **Game loop:** handling keys, updating the state and redrawing every frame with MLX42 hooks.
- **Working in a team:** splitting a bigger project into parts (parsing, raycasting, movement, minimap) and putting them together.

## Resources

- [Lode's raycasting tutorial](https://lodev.org/cgtutor/raycasting.html)
- [Raycasting (Permadi): ray-casting tutorial for game development](https://permadi.com/1996/05/ray-casting-tutorial-table-of-contents/)
- [3DSage: Make your own raycaster (YouTube)](https://www.youtube.com/watch?v=gYRrGTC7GtA)
- [DDA line algorithm (Wikipedia)](https://en.wikipedia.org/wiki/Digital_differential_analyzer_(graphics_algorithm))
- [MLX42 documentation](https://github.com/codam-coding-college/MLX42/tree/master/docs)

**AI usage:** this README was written with help from Claude (AI) after the project was finished.
