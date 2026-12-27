# Roverite

Roverite is a desktop browser built with [GPUI](https://www.gpui.rs/) and the [RV8 browser engine](https://github.com/softwarecorporation/rv8). The app owns the window, vertical tabs, address bar and navigation history. RV8 renders pages with Servo and runs JavaScript with V8.

## Run on macOS

Use stable Rust and a full Xcode installation with the macOS SDK and Metal toolchain. Clone both submodules at their recorded revisions. RV8 pins its own Servo fork.

```sh
git clone --recurse-submodules --shallow-submodules https://github.com/softwarecorporation/roverite.git
cd roverite
cargo run --locked
```

For an existing checkout, run `git submodule update --init --recursive` after pulling. To work on the window without loading web pages, run `cargo run --locked --no-default-features`. The page area stays blank in this mode.

## Navigate

| Shortcut | Action |
| --- | --- |
| ⌘L | Focus the address bar. Enter a URL or search DuckDuckGo. |
| ⌘T / ⌘W | Open or close a tab. |
| ⌘[ / ⌘] | Go back or forward. |
| ⌘R | Reload the current page. |

## How the app displays a page

[The window](src/main.rs) sends navigation and input to RV8’s `ServoHost` on a dedicated thread. When the engine has a frame, the app presents its macOS `IOSurface` through [VideoToolbox](src/chrome_surface.rs), with a pixel-buffer fallback. It does not start a separate `viewportd` process.

Roverite is experimental. Tabs keep separate history and cached frames, but share one renderer. Switching tabs can reload the page. The viewport renders at 1280 × 800 and scales to fit the window.

The [MPL 2.0](LICENSE) and the original desktop shell’s Git history came from RV8. File engine and web compatibility issues in [RV8](https://github.com/softwarecorporation/rv8/issues).
