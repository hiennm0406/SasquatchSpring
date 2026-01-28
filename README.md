# SpringEngine Documentation

A lightweight, burst-compiled physics animation engine for Unity.

## Table of Contents

- [Getting Started](#getting-started)
- [Motion Configurations](#motion-configurations)
- [Basic Movement](#basic-movement)
- [Scale & Rotation](#scale--rotation)
- [UI & Audio](#ui--audio)
- [Advanced Features](#advanced-features)
  - [Staggering Lists](#staggering-lists)
  - [Looping (Yoyo)](#looping-yoyo)
  - [Stopping & Snapping](#stopping--snapping)
  - [Await Strategies](#await-strategies)

## Getting Started

SpringEngine uses extension methods to provide a DOTween-like syntax.

All operations return a `Task`, allowing you to use `await` in async methods.

## Motion Configurations

The feel of the animation is defined by `MotionConfig`. You can create custom ones or use presets.

**Presets:**

- `MotionConfig.Default` - Balanced, standard feel.
- `MotionConfig.Snappy` - Very quick, no overshoot. Good for UI toggles.
- `MotionConfig.Bouncy` - Playful, notable overshoot.
- `MotionConfig.Jelly` - Cartoonish, high vibration.
- `MotionConfig.Heavy` - Slow, no bounce. Like a heavy door.
- `MotionConfig.Direct` - Mechanical, instant, no bounce.
- `MotionConfig.Soft` - Subtle ease-out.

**Custom:**

```csharp
// (Duration, Bounce)
// Bounce: 0 = No overshoot, 1 = Elastic, >1 = Jelly
var myConfig = new MotionConfig(0.5f, 0.2f);
```

## Basic Movement

You can spring entire vectors or individual axes.

```csharp
// Move to specific position
await transform.MoveTo(new Vector3(0, 5, 0), MotionConfig.Bouncy);

// Move X axis only
await transform.MoveX(10f, MotionConfig.Snappy);

// Move Y axis with custom duration (0.5s) and bounce (0.3)
await transform.MoveY(5f, 0.5f, 0.3f);

// Physics-safe movement (Rigidbody)
await myRigidbody.MoveTo(targetPos, MotionConfig.Default);
```

## Scale & Rotation

### Scaling

```csharp
// Uniform scale
await transform.ScaleTo(1.5f, MotionConfig.Bouncy);

// Vector scale
await transform.ScaleTo(new Vector3(1, 2, 1), MotionConfig.Snappy);

// Punch Scale (Wobble and return)
await transform.PunchScale(Vector3.one * 0.2f, MotionConfig.Jelly);
```

### Rotation

```csharp
// Rotate to Euler angles
await transform.RotateTo(new Vector3(0, 90, 0), MotionConfig.Default);

// Add rotation (avoids glitches when animating continuously)
await transform.RotateBy(new Vector3(0, 180, 0), MotionConfig.Soft);
```

## UI & Audio

Supports `RectTransform`, `CanvasGroup`, `Image`, `Text`, `TMP_Text`, and `AudioSource`.

```csharp
// Fade UI
await canvasGroup.FadeTo(1f, MotionConfig.Soft);

// Animate RectTransform Anchor
await rectTransform.AnchorTo(new Vector2(100, 100), MotionConfig.Bouncy);

// Change Color
await myImage.ColorTo(Color.red, MotionConfig.Default);

// Audio Volume
await audioSource.VolumeTo(0f, MotionConfig.Heavy);
```

## Advanced Features

### Staggering Lists

Animate a list of objects sequentially with a time gap. This automatically handles cancellation if called repeatedly.

```csharp
public List<Transform> items;

public async void ShowItems()
{
    // List extension method
    // Parameters: Owner(this), Delay(0.1s), Action
    await items.Stagger(this, 0.1f, async (item, index) => 
    {
        item.gameObject.SetActive(true);
        item.localScale = Vector3.zero;
        await item.ScaleTo(1f, MotionConfig.Bouncy);
    });
}
```

### Looping (Yoyo)

Create continuous background loops. Requires a unique key (usually the GameObject or a string) to track and stop the loop.

```csharp
private void Start()
{
    // Key, Owner, MoveOut, MoveBack
    SpringLoop.Yoyo(
        gameObject, // Key
        this,       // Owner
        async (ct) => await transform.MoveY(1f, MotionConfig.Soft), // Out
        async (ct) => await transform.MoveY(0f, MotionConfig.Soft)  // Back
    );
}
```

### Stopping & Snapping

**Stop a Loop:**

```csharp
// Pass the same key used to start the loop
SpringLoop.Stop(gameObject);
```

**Snap (Instant Completion):**

Stops all active springs on an object and updates internal state to match current transform.

```csharp
transform.position = newPosition; // Manual teleport
transform.Snap(); // Tell engine we moved manually
```

### Await Strategies

When you await a spring, you can choose when the task is considered "complete".

- **PhysicalSettling (Default)**: Waits until velocity is near zero. Good for logic that depends on the object being totally still.
- **VisualArrival**: Waits until the object is visually at the target, even if it's still vibrating slightly. Makes UI feel snappier.

```csharp
await transform.MoveTo(target, MotionConfig.Bouncy, AwaitStrategy.VisualArrival);
```
