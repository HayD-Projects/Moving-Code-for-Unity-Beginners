# Unity FPS Movement

## Features
- WASD movement
- Mouse camera movement
- Sprinting
- Jumping
- Gravity

## Controls

| Key | Action |
|---|---|
| W | Forward |
| A | Left |
| S | Backward |
| D | Right |
| Mouse | Look around |
| Left Shift | Sprint |
| Space | Jump |

## Setup Instructions

1. Create an empty GameObject named **Player**.
2. Add a **Character Controller** component to Player.
3. Make **Main Camera** a child of Player.
4. Position the camera at eye level.
5. Create a C# script named `PlayerMovement`.
6. Paste the movement code into the script and save it.
7. Attach the script to Player.
8. Drag Main Camera into the **Player Camera** field in the Inspector.
9. Make sure your ground has a Collider.
10. Set **Active Input Handling** to **Both** under Edit → Project Settings → Player → Other Settings → Configuration. Restart Unity if prompted.
11. Press Play and click inside the Game window.

## Recommended Settings

- Speed: 6
- Sprint Speed: 10
- Sensitivity: 2
- Jump Height: 1.5
- Gravity: -9.81

## Troubleshooting

- **Can't move?** Click inside the Game window and check that the script is enabled.
- **Can't look around?** Check the Player Camera field.
- **Can't jump?** Check the ground Collider and Character Controller.
- **Red errors?** Open Window → General → Console.
