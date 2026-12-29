# Locally patched winit

A git repository holding winit with one local change, consumed by the `old_systems`
workspace through `[patch.crates-io]` in its `Cargo.toml`:

```toml
winit = { path = "vendor/winit" }
```

The repository keeps upstream and the local work separate so the diff stays reviewable:

| Commit | Contents |
| --- | --- |
| `Import winit 0.30.13 from crates.io` | Unmodified published crate, minus the registry files cargo adds (`.cargo-ok`, `.cargo_vcs_info.json`, `Cargo.lock`), plus `.gitignore`/`.gitattributes` |
| `Forward Android joystick events to the activity` | The one local patch, described below |

`git diff HEAD~1` therefore shows only the local change. `.gitattributes` pins the tree to
LF, which matters because winit is published that way and a `core.autocrlf=true` checkout
would otherwise rewrite every file.

## Why the patch is needed

The NES emulator runs as an `android.app.NativeActivity`, so Android delivers *all* input
events to the native input queue that winit owns, and winit has no gamepad or joystick support
on Android:

- joystick axis and hat motion events were turned into `WindowEvent::Touch`, so an attached
  controller produced phantom touches instead of input
- `KEYCODE_BUTTON_*` buttons were mapped to `Key::Unidentified` (see the "Gamepad events should
  be exposed through a separate API, not keyboard events" comment in `keycodes.rs`) and dropped

That leaves an app with no way to read a physical controller. Upstream winit is unchanged in
0.30.13 and on current master.

## The change

In `src/platform_impl/android/mod.rs`, `EventLoop::handle_input_event` finishes joystick motion
events and gamepad key events as `InputStatus::Unhandled`. Android forwards events the native
side did not handle to the normal Java dispatch chain
(`ViewRootImpl.NativePostImeInputStage::onFinishedInputEvent` and
`ViewRootImpl.NativePreImeInputStage::onFinishedInputEvent` both `forward(q)`), where the
activity reads them with the Android joystick APIs - `InputDevice`, `MotionEvent.getAxisValue()`
and the `KEYCODE_BUTTON_*` key codes. See
`../nes/rust/java/com/uglyoldbob/common/JoystickCapture.java` in the workspace.

Touch, mouse and keyboard events are untouched, and as a side effect the patch removes the
phantom touches a connected controller used to cause.

## Updating winit

Check whether upstream still lacks the feature before rebasing the patch onto a newer release:

```sh
cargo new /tmp/winitbump && cd /tmp/winitbump   # anything to populate a lockfile
cargo update -p winit
```

To re-apply the patch to a new version, check the new source out over the import commit and
replay the patch commit on top:

```sh
git checkout -b winit-0.31 $(git rev-list --max-parents=0 HEAD)   # the import commit
# copy the new release's files in and commit them, then replay the patch commit on top
```

## Sharing this repository

`Cargo.toml` points at this directory by path, so the workspace only builds where the directory
exists - a fresh clone of `old_systems` or CI needs this repo too. Once pushed, the workspace
can depend on it directly instead:

```sh
git remote add origin <your-fork-url>
git push -u origin master
```

```toml
[patch.crates-io]
winit = { git = "<your-fork-url>", branch = "master" }
```
