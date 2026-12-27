# Nebula: learn Blood by building a 3D dashboard

Nebula is a small desktop app written in [Blood](https://github.com/anomalyco/blood). It opens a
native window with live charts and a 3D view you can turn with the mouse. The 3D is done in plain
Blood code, with no 3D engine, in about 330 lines you can read in one sitting.

This page is a tutorial. You will run the app, write the smallest possible window, learn how the
3D view works, and then add your own 3D model.

![Nebula showing a planet with three satellites](docs/globe.png)

| Trefoil knot | Wave field in hologram mode |
|---|---|
| ![Trefoil knot](docs/knot.png) | ![Wave field as a hologram](docs/waves-holo.png) |

**You need** some programming experience in any language. You do not need to know Blood or 3D math.

1. [Install and run it](#1-install-and-run-it)
2. [Your first window](#2-your-first-window)
3. [How Nebula is organised](#3-how-nebula-is-organised)
4. [How the 3D view works](#4-how-the-3d-view-works)
5. [Add your own 3D model](#5-add-your-own-3d-model)
6. [Test it](#6-test-it)
7. [Ideas to try next](#7-ideas-to-try-next)

> Blood is an early pre-alpha and changes between releases. This code was written and tested with
> **Blood 0.0.25** on 64-bit Linux. Other systems and later versions may need changes.

## 1. Install and run it

### Blood

```sh
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh
sh install.sh --version 0.0.25
export PATH="$HOME/.blood/bin:$PATH"
```

### What the window needs

- Clang 19 or newer
- A working Vulkan driver
- The development packages for Wayland, XCB, xkbcommon, FreeType, HarfBuzz and Fontconfig
- The [wgpu-native](https://github.com/gfx-rs/wgpu-native/releases) v29 graphics library

These commands put wgpu-native in `/usr/local`, where Blood can find it:

```sh
mkdir wgpu && cd wgpu
curl -fsSLO https://github.com/gfx-rs/wgpu-native/releases/download/v29.0.1.1/wgpu-linux-x86_64-release.zip
unzip wgpu-linux-x86_64-release.zip
sudo install -d /usr/local/include/webgpu
sudo install -m644 include/webgpu/webgpu.h include/webgpu/wgpu.h /usr/local/include/webgpu/
sudo install -m755 lib/libwgpu_native.so /usr/local/lib/
sudo ldconfig
cd ..
```

Prefer not to use `sudo`? The
[`ui` package guide](https://github.com/anomalyco/blood/tree/HEAD/pkg/ui) shows another way.

### Nebula

```sh
git clone https://github.com/distorx/nebula.git
cd nebula
blood test
blood build nebula.main -o nebula
./nebula
```

| Control | Does |
|---|---|
| Drag with the mouse | Turn and tip the 3D view |
| `1` `2` `3` | Planet, knot, waves |
| `H` | Hologram |
| `Space` | Pause |
| `-` `=` | Slower, faster |
| `0` | Reset the tilt |
| `Esc` | Quit |

All the numbers on screen are invented by a small random generator. The app does not use the
network and does not read your files.

## 2. Your first window

Before reading Nebula, build the smallest useful window: a button that counts clicks.

![A window with one button that says: Clicked 1 times](docs/tiny.png)

```sh
cd ..
blood new tiny && cd tiny
blood pkg add ui --allow-ffi --allow-callback blood_ui_live_relayout_cb
```

Replace everything in `main.blood` with this:

```blood
namespace tiny

pub struct State { clicks: u64 = 0u64 }

pub enum Msg { Click, Quit }

pub fn on(mut s: State, move msg: Msg, move cmds: ui.Cmds<Msg>) -> ui.Cmds<Msg> {
    match msg {
        .Click => s.clicks += 1
        .Quit => cmds.quit()
    }
    move cmds
}

pub fn draw(s: State, mut v: ui.View<Msg>) {
    let white = v.style(ui.Style { color: .Some(ui.Color.from_rgb(0xFFFFFFu32, 1.0)), font: ui.Font.sized(28.0, ui.FACE_BOLD) })
    let blue = v.style(ui.Style { bg: .Some(ui.Color.from_rgb(0x1B6FFFu32, 1.0)), radius: 9.0, pad: ui.Insets.all(16.0) })
    v.col("root", ui.Box { h: .Fill, align: .Center, justify: .Center }) { mut v =>
        v.key(ui.KeyIn.Escape, ui.Mods {}, Msg.Quit)
        v.row("button", ui.Box { w: .Hug, h: .Hug, style: blue }) { mut v =>
            v.text("label", "Clicked ${s.clicks} times", white)
        }
        v.on_click(Msg.Click)
    }
}

pub fn main() -> u8 {
    provide { ui.WindowHost } {
        let sh = ui.Window.open(480.0, 320.0, "Tiny", .Dark, ui.SurfaceMode.Standard {})
        if !sh.is_open() { return 2u8 }
        defer sh.close()
        let scene = ui.Scene.new<Msg>(480.0, 320.0)
        let state = State {}
        sh.run_with(mut scene, mut state, 16u64, draw, on)
        0u8
    }
}
```

```sh
blood build tiny.main -o tinyapp
./tinyapp
```

Four pieces make up the whole app, and Nebula has the same four:

| Piece | Its job |
|---|---|
| `State` | Everything the app remembers |
| `Msg` | Everything that can happen |
| `on` | Changes the state when something happens |
| `draw` | Turns the state into what you see |

`draw` never changes the state. It only reads it, so there is one place to look when a value is
wrong: `on`.

**Three bits of Blood to notice**

- `mut s` means the function may change `s`. Without `mut`, it can only read it.
- `{ mut v => ... }` after a call is a block of code passed to it. Here it fills the row or column.
- `defer sh.close()` runs when the block ends, however it ends.

**Try it:** add a `Reset` message, and a key that sends it.

## 3. How Nebula is organised

| File | Read it for |
|---|---|
| [`main.blood`](main.blood) | The messages, `on`, and opening the window. **Start here.** |
| [`sim.blood`](sim.blood) | The state and the invented data |
| [`view.blood`](view.blood) | `draw`: the layout, buttons and keys |
| [`charts.blood`](charts.blood) | Lines, bars and gauges |
| [`m3.blood`](m3.blood) | Vectors and the camera, in 76 lines |
| [`scene.blood`](scene.blood) | The 3D models, lighting and drawing order |

### What makes it move

The tiny app only changes when you click. Nebula also sends itself a `Tick` message about 60 times
a second. This is from `on` in `main.blood`:

```blood
.Tick => {
    s.step()
    cmds.after(std.time.millis(16), .Tick)
}
```

`s.step()` moves everything forward a little. `cmds.after` asks for the next `Tick` in 16
milliseconds. That loop is the whole animation system.

**Try it:** in `view.blood`, change the number in `cyan()` to `0xFF8A3Du32`, then build and run
again. Every cyan part of the dashboard turns orange.

## 4. How the 3D view works

A screen is flat, so 3D drawing means working out where each point of a model lands on it. Nebula
does this for every frame, in five steps.

### Step 1: describe a surface

Picture a sheet of paper wrapped around a model. Two numbers, `u` and `v`, each from 0 to 1, say
where you are on the paper. A model is a function that answers: *what is at this spot?*

```blood
pub struct Sample { p: nebula.m3.V3, n: nebula.m3.V3, rgb: nebula.m3.V3, glow: f32 = 0.0 }
```

- `p` is the point in space.
- `n` is the *normal*: the direction the surface faces there.
- `rgb` is its colour, and `glow` is light of its own.

`globe`, `knot` and `terrain` in `scene.blood` are three such functions.

### Step 2: cut it into triangles

`model` asks for points on a grid. Each square of the grid becomes two triangles:

```text
a ---- b
| \    |      a, c, b   is one triangle
|   \  |      a, d, c   is the other
d ---- c
```

A finer grid looks smoother and costs more. The planet uses 56 by 30 squares.

### Step 3: turn it and put it on screen

`Cam.view` turns each point by the camera's angles. `Cam.project` then does the one thing that
makes a picture look 3D: it **divides by the distance**, so far things look smaller.

```blood
let k = c.focal / d
Spot { x: c.cx + p.x * k, y: c.cy - p.y * k, z: p.z, k }
```

Dragging the mouse only changes the two camera angles, `yaw` and `tip`. The model stays as it is.

### Step 4: light it

`light` compares the direction the surface faces with the direction of the sun, using a *dot
product*. The result is 1 when they point the same way, and 0 or less when the surface faces away:

```blood
let diff = std.f32.max(nn.dot(sun), 0.0)
```

More `diff` means brighter. The function then adds a shiny spot, a blue edge, and the planet's
city lights on the dark side.

### Step 5: draw the far parts first

Triangles are painted one over another, like paint on a canvas, so the nearest must come last.
`Frame.sorted` puts them into 256 layers by distance and draws from the back. Triangles that face
away on a closed shape are skipped, because you could never see them.

This is called the *painter's algorithm*. It is simple, but it can go wrong where large triangles
cross each other. Real 3D engines check the depth of every pixel instead.

**Try it:** in `build`, change the planet's grid from `56, 30` to `12, 8`. You can now see the
triangles.

## 5. Add your own 3D model

Now add a donut, on key `4`.

![Nebula showing a striped donut](docs/donut.png)

**1. Give it a number.** In `sim.blood`, below `MESH_TERRAIN`:

```blood
pub const MESH_DONUT: u8 = 3u8
```

**2. Describe its surface.** In `scene.blood`, above `fn wave`:

```blood
/// A donut: a ring of radius 0.95 with a tube of radius 0.42 around it.
pub fn donut(u: f32, v: f32, t: f32) -> Sample {
    let around = u * TAU
    let tube = v * TAU
    let out = nebula.m3.v3(std.f32.cos(around), 0.0, std.f32.sin(around))
    let n = out.scale(std.f32.cos(tube)).add(nebula.m3.v3(0.0, std.f32.sin(tube), 0.0))
    let stripe = 0.5 + 0.5 * std.f32.sin(u * TAU * 8.0 + t)
    Sample {
        p: out.scale(0.95).add(n.scale(0.42))
        n: n
        rgb: mix(nebula.m3.v3(0.9, 0.1, 0.4), nebula.m3.v3(1.0, 0.6, 0.1), stripe)
    }
}
```

`u` goes around the ring and `v` goes around the tube. `out` points from the middle of the donut
to the ring. `t` is the time, so the stripes move.

**3. Connect it.** Also in `scene.blood`, add this line to `surface`, just before `terrain(u, v, t)`:

```blood
    if kind == nebula.sim.MESH_DONUT { return donut(u, v, t) }
```

In `build`, add this branch just before the last `} else {`:

```blood
    } else if s.mesh == nebula.sim.MESH_DONUT {
        model(mut f, cam, s.mesh, s.t, 64, 24, true, s.holo)
```

`64, 24` is the grid. `true` says the shape is closed, so its back can be skipped.

**4. Add a button, a key and a name.** In `view.blood`, add the button in `header`, after `3  Waves`:

```blood
        chip(mut v, "m3", "4  Donut", s.mesh == nebula.sim.MESH_DONUT, .Mesh(nebula.sim.MESH_DONUT))
```

Add the key in `draw`, after the line for `MESH_TERRAIN` (52 is the character code of `4`):

```blood
        v.key(ui.KeyIn.Char { ch: 52u32 }, ui.Mods {}, Msg.Mesh(nebula.sim.MESH_DONUT))
```

And the name, in `model_name`, before `"WAVE FIELD"`:

```blood
    if mesh == nebula.sim.MESH_DONUT { return "DONUT" }
```

**5. Run it** and press `4`:

```sh
blood build nebula.main -o nebula && ./nebula
```

You did not touch the camera, the lighting or the mouse code. They work on any surface.

## 6. Test it

The 3D code is ordinary functions, so you can test it without opening a window. Add this at the end
of `scene_tests.blood`:

```blood
test "every donut normal is one unit long" {
    for i in 0..=8u64 {
        let k = i.to_f32() / 8.0
        let l = nebula.scene.donut(k, k, 0.0).n.len()
        assert std.f32.abs(l - 1.0) < 0.001
    }
}
```

```sh
blood test
```

This matters because a normal of the wrong length makes the lighting too bright or too dark, which
is easy to miss by eye. [`main_tests.blood`](main_tests.blood) goes further and tests a whole mouse
drag, also without a window.

### Take a picture without a screen

The `ui` package can also save the window as a PNG. `NEBULA_SHOT` picks the model and ignores the
test clicks and key presses that this mode sends:

```sh
NEBULA_SHOT=globe      ./nebula --headless-render globe.png --frames 400
NEBULA_SHOT=knot       ./nebula --headless-render knot.png  --frames 400
NEBULA_SHOT=waves-holo ./nebula --headless-render waves.png --frames 400
```

## 7. Ideas to try next

From easiest to hardest:

1. Change the sun's direction in `light`.
2. Give the planet a fourth satellite: copy one of the `orbit` lines in `build`.
3. Add zoom: put a `dist` value in the state, change it with two keys, and use it in `camera`.
4. Make a new surface, such as a seashell or a Möbius strip. Pass `false` for `cull` if the shape is
   open.
5. Replace the invented data in `sim.blood` with real numbers from your own computer.

### If something goes wrong

| Problem | Likely reason |
|---|---|
| The program ends at once with code 2 | No window could be opened. Check the packages in step 1, then build again. |
| `wgpu.h` or `webgpu.h` is not found | wgpu-native is not in `/usr/local`. A copy in your home folder is not found on its own. |
| Your model looks inside out | Its triangles face the wrong way. Use `1.0 - v` in place of `v`. |
| It does not compile on a newer Blood | The language is still changing. Install 0.0.25 with `--version 0.0.25`. |

`blood guide` prints the language guide, and `blood guide std` lists the standard library.

## Known limits

- The window layout has a fixed size of 1400 by 860 points and does not rearrange.
- There is no zoom yet.

## Sharing and licence

Questions, fixes and pictures of your own models are welcome as issues and pull requests.

Nebula is an independent community project, not an official part of Blood. It is free to use, change
and share under the [MIT licence](LICENSE).
