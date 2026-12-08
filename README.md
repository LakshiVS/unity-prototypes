# Unity Prototypes

Small playable games and scenes built in Unity with C# while working through the Unity Essentials and Junior Programmer pathways. Each one runs in the browser.

## Play them

| Prototype | What it is | Link |
| --- | --- | --- |
| Car Prototype | A drivable car with steering, obstacles and a follow camera | [Play](https://play.unity.com/en/games/0432958f-9177-42ce-8c32-19be3cd1825c/junior-programming-car-prototype) |
| Plane Prototype | A plane you pitch up and down, with a spinning propeller and a side-follow camera | [Play](https://play.unity.com/en/games/0ea49131-b6cd-4a49-b1b1-3a9c48db3e7a/junior-programming-plan-prototype) |
| Unity Essentials | A combined project covering 3D scene building, scripting and a 2D scene | [Play](https://play.unity.com/en/games/af2ad132-36ea-4c24-8e47-ba269adb4f57/unity-essentials) |

## What the code does

- **Player control.** [`PlayerController.cs`](Junior%20Programmer/Car%20Prototype/Assets/Course%20Library/Scripts/PlayerController.cs) and [`PlayerControllerX.cs`](Junior%20Programmer/Plane%20Prototype/Assets/Challenge%201/Scripts/PlayerControllerX.cs) read input and move the vehicle at a frame-rate-independent speed.
- **Cameras.** [`FollowPlayer.cs`](Junior%20Programmer/Car%20Prototype/Assets/Course%20Library/Scripts/FollowPlayer.cs) and [`FollowPlayerX.cs`](Junior%20Programmer/Plane%20Prototype/Assets/Challenge%201/Scripts/FollowPlayerX.cs) keep the camera at a fixed offset from the player.
- **Input.** Both prototypes use Unity's Input System package with generated input-action classes.
- **Design document.** A one-page [concept, feature timeline and MVP sketch](Junior%20Programmer/Design%20Document/Project%20Design%20Doc.pdf) for a game of my own.

## Repository layout

```
Junior Programmer/
  Car Prototype/         # Unity project
  Plane Prototype/       # Unity project
  Design Document/       # concept sheet, feature timeline, MVP sketch
Unity Essentials/        # Unity project: 3D, programming and 2D missions
Screenshots/             # pathway completion screenshots
```

## Opening a project

Open any of the three project folders from Unity Hub. Unity will pick the editor version recorded in that project's `ProjectSettings/ProjectVersion.txt`.

## Where this led

These prototypes were the warm-up for [Bullet Beats](https://github.com/CSCI-526/Team30-Bullet-Beats), a 3D rhythm-based bullet hell shooter built with a team for USC's CSCI 526.
