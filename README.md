#  Godot 4 - 2D Platformer Physics Controller

## Overview
This repository contains a lightweight, highly responsive 2D platformer character controller built in Godot 4. The objective of this project is to demonstrate clean, framerate-independent physics calculations and efficient use of Godot's `CharacterBody2D` node.

## ⚙️ Core Mechanics & Implementation
*   **Framerate-Independent Gravity:** Gravity is calculated by multiplying the project's default gravity setting by `delta` inside the `_physics_process()` loop, ensuring consistent jump arcs regardless of the player's hardware framerate.
*   **Velocity Vector Manipulation:** Horizontal movement is driven by `Input.get_axis()`, which smoothly translates raw input strings into a definitive `-1`, `0`, or `1` direction.
*   **Friction & Acceleration:** The `move_toward()` function is utilized to bring the player to a smooth halt when no input is detected, simulating ground friction without relying on complex rigid body physics.

## 💻 Technical Highlights
The script strictly separates input logic from physics execution. By modifying the `velocity` property and calling `move_and_slide()`, the engine automatically handles wall collisions, floor detection (`is_on_floor()`), and slope angle calculations. 

```gdscript
# Core movement translation
var direction = Input.get_axis("ui_left", "ui_right")
if direction:
    velocity.x = direction * SPEED
else:
    velocity.x = move_toward(velocity.x, 0, SPEED)

<img width="2816" height="1340" alt="image(1)" src="https://github.com/user-attachments/assets/7f08f2de-4575-4dd1-8bcc-a99aeac64bd9" />
