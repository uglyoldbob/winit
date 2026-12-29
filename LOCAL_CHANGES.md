# Locally patched winit

Fork of [winit](https://github.com/rust-windowing/winit) carrying android joystick and
gamepad support: a single commit on the `android_joystick` branch, based on the upstream
`v0.30.13` tag.

```
139941fe  Experimental joystick support for android
e9809ef5  (tag: v0.30.13) Winit version 0.30.13
```

`git diff v0.30.13` is the whole local change: 39 lines in
`src/platform_impl/android/mod.rs`, plus this file.

## How the workspace uses it

The `old_systems` workspace patches the crates.io build with this branch, in its root
`Cargo.toml`:

```toml
[patch.crates-io]
winit = { git = "https://github.com/uglyoldbob/winit", branch = "android_joystick" }
```

This directory is a submodule pinned to the commit recorded in `Cargo.lock`, kept around for
editing the patch. **It is not what gets compiled** - cargo builds the commit it fetches from this
remote, so edits here have no effect on a build until they are pushed and pinned:

```sh
git push fork android_joystick
cd ../.. && cargo update -p winit      # re-pins the commit in Cargo.lock
git add Cargo.lock vendor/winit
```

`Cargo.lock` pins the exact commit, so pushes to `android_joystick` do not change anyone's
build until they run `cargo update`.

## Why the patch is needed

The NES emulator runs as an `android.app.NativeActivity`, so Android delivers *every* input
event to the native input queue that winit owns, and stock winit has no gamepad support on
android:

- joystick axis and hat motion events were converted into `WindowEvent::Touch`, so a
  connected controller produced phantom touches instead of input
- `KEYCODE_BUTTON_*` buttons were mapped to `Key::Unidentified` - see the "Gamepad events
  should be exposed through a separate API, not keyboard events" comment in `keycodes.rs` -
  and dropped

Between them, an app on this stack has no way to reach a physical controller. Upstream winit
is unchanged on 0.30.13 and on current master.

## The change

In `src/platform_impl/android/mod.rs`, `EventLoop::handle_input_event` finishes joystick class
motion events and gamepad key events as `InputStatus::Unhandled` rather than consuming them.

Android forwards events that native code did not handle into the ordinary java dispatch chain
(`ViewRootImpl.NativePostImeInputStage::onFinishedInputEvent` and
`ViewRootImpl.NativePreImeInputStage::onFinishedInputEvent` both `forward(q)`), where the app
reads them with the android joystick apis: `InputDevice`, `MotionEvent.getAxisValue()` and the
`KEYCODE_BUTTON_*` codes.

Gamepad buttons are recognised by key code (`96..=110`, `188..=203`). Directional keys count
only when the device reports `Source::Gamepad`, so a keyboard or tv remote keeps navigating
the user interface instead of driving the emulated console.

Touch, mouse and keyboard events are untouched, so existing input behaves exactly as before.
As a side effect the patch removes the phantom touches a connected controller used to cause.

The patch adds no winit api. The consuming app depends only on those events being forwarded,
so this branch should stay a minimal diff to ease rebasing.

## The app side

Paths relative to the `old_systems` workspace root:

| File | Role |
| --- | --- |
| `nes/rust/java/com/uglyoldbob/common/JoystickCapture.java` | Reads the controller with the android apis, forwards device/axis/button state over jni |
| `nes/rust/src/joystick.rs` | Maps raw state onto nes buttons (deadzones, hat, per-device button diffing), unit tested |
| `nes/rust/src/lib.rs` | The `nativeJoystick*` jni entry points |
| `nes/rust/src/windows/main.rs` | Applies controller state each frame |

## Updating winit

First check whether upstream grew the feature - if it has, the patch and possibly this whole
repository can go away:

```sh
git fetch origin --tags
git grep -in "joystick\|gamepad" origin/master -- 'src/platform_impl/android' 'winit-android'
```

An empty result means upstream still has nothing, and the patch is still needed.

To re-apply the patch on a newer release, branch from the new tag and replay the commit:

```sh
git checkout -b winit-<new> <new-tag>
git cherry-pick 139941fe
```

Expect a conflict near the top of `handle_input_event`. The android backend moved out of
`src/platform_impl/android` into its own crate on current master, so past that reorganisation
the same edit has to be re-applied in `winit-android/src/event_loop.rs` instead.

Note that depending on winit from git also pulls its in-repo `dpi` instead of the crates.io
release, which shows up in `Cargo.lock`.
