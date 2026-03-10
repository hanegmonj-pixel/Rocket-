# Mobile Joystick Prototype (Unity)

This commit adds a simple mobile joystick and vehicle control prototype for the Rocket-like mobile project. It contains Unity C# scripts and setup instructions so you (or another developer) can import them into a Unity project and test a mobile control layout quickly.

Files added:
- Assets/Scripts/Controls/VirtualJoystick.cs
- Assets/Scripts/Controls/MobileCarController.cs
- Assets/Scripts/Controls/BoostButton.cs
- Assets/Scripts/Controls/JumpButton.cs

Quick setup (Unity 2020 LTS or later recommended):
1. Create or open your Unity project.
2. Create a scene (e.g., "Main") and add a simple arena: a plane (ground) and a capsule or simple car GameObject with a Rigidbody and Collider.
3. Attach `MobileCarController` to the car GameObject. Ensure the car has a Rigidbody component. Set `rb` on the script or allow it to auto-find it.
4. Add a UI Canvas in Screen Space - Overlay.

Joystick UI setup (basic):
- Under Canvas, create an empty UI Image called `JoystickBackground`. Set Anchor to bottom-left and position it (e.g., 150, 150) and size (300x300). Assign a semi-transparent sprite.
- Under JoystickBackground, add an Image called `JoystickHandle` sized (120x120). This is the handle that moves.
- Add the `VirtualJoystick` component to the JoystickBackground GameObject. Set the `background` to the JoystickBackground RectTransform and `handle` to the JoystickHandle RectTransform.
- In `MobileCarController`, set the `joystick` field to reference this VirtualJoystick.

Jump & Boost buttons (basic):
- Add UI Buttons to the Canvas for Jump and Boost. Place them bottom-right.
- Remove default Button script if desired and instead add the `JumpButton` or `BoostButton` components from `Assets/Scripts/Controls`.
- Set the `car` field on the button components to reference your car GameObject (the one with `MobileCarController`).

Tuning parameters:
- Adjust `maxSpeed`, `acceleration`, `turnSpeed`, `jumpForce`, and `boostForce` on `MobileCarController` to taste.
- `VirtualJoystick` has `handleRange` and is sized to the background; you can change these values if needed.

Notes & next steps:
- This is a simple, local-only input prototype to get mobile controls working. Networking, prediction, and authoritative server integration are not included yet.
- If you want, I can now: (A) add a simple local networking demo (UNET/Mirror/Fusion) to test two players on localhost, (B) scaffold a server authoritative tick skeleton for the server, or (C) create GitHub issues and a roadmap. Tell me which you prefer.