# Building a GUI in `Rust` with `GPUI`: first attempt

> [!NOTE]
> Since I hadn't written anything in `Rust` before (except for an experiment writing a shell interpreter,
> which turned from learning the language with an LLM into learning what LLMs can do when writing programs -
> <https://www.linkedin.com/pulse/будущее-разработки-это-код-который-никто-не-читает-чередниченко-ozzmc/>),
> I'll describe the steps in more detail.

## Step 0. Initializing the project

So, I created a project with `cargo new tggpui`, it creates a directory with the following structure:

```out
$ tree
.
├── Cargo.lock
├── Cargo.toml
├── src
    └── main.rs
```

`main.rs` just prints a line:

```rustc
fn main() {
    println!("Hello, world!");
}
```

then I added the `gpui` dependency:

```shell
$ cargo add gpui
# ...
$ cat Cargo.toml
[package]
name = "tggpui"
version = "0.1.0"
edition = "2024"

[dependencies]
gpui = "0.2.2"
```

### The `xattr` problem

and let's try to run the project:

```out
$ cargo run
   Compiling unicode-ident v1.0.27
   Compiling cfg-if v1.0.5
   Compiling memchr v2.8.3
   Compiling bitflags v2.13.2
   Compiling libc v0.2.191
   Compiling serde_core v1.0.229
   Compiling typeid v1.0.3
   Compiling pin-project-lite v0.2.18
   Compiling libm v0.2.16
   // ...
error[E0425]: cannot find value `ENOATTR` in crate `::libc`
   --> /home/gs/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/xattr-0.2.3/src/sys/mod.rs:12:56
    |
 12 |               pub const ENOATTR: ::libc::c_int = ::libc::ENOATTR;
    |                                                          ^^^^^^^
...
 37 | / platforms! {
 38 | |     "android"; "linux"; "macos" => linux_macos,
 39 | |     "freebsd"; "netbsd" => bsd
 40 | | }
    | |_- in this macro invocation
    |
   ::: /home/gs/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/libc-0.2.191/src/unix/linux_like/linux/gnu/b64/x86_64/mod.rs:424:1
    |
424 |   pub const ENOSTR: c_int = 60;
    |   ----------------------- similarly named constant `ENOSTR` defined here
    |
    = note: this error originates in the macro `platforms` (in Nightly builds, run with -Z macro-backtrace for more info)
help: a constant with a similar name exists
    |
 12 -             pub const ENOATTR: ::libc::c_int = ::libc::ENOATTR;
 12 +             pub const ENOATTR: ::libc::c_int = ::libc::ENOSTR;
    |

For more information about this error, try `rustc --explain E0425`.
error: could not compile `xattr` (lib) due to 1 previous error
warning: build failed, waiting for other jobs to finish...
```

The neural net suggested what the problem is and how to fix it: the needed constant is missing
in the `libc` crate, updating `xattr` to a newer version is impossible because it's a transitive
dependency and the package requiring it has locked it to `xattr = 0.2`, so the only option is
to downgrade `libc` itself. The solution:

```shell
# Roll back mio (its 1.2.5 requires libc >= 0.2.190, which blocks the downgrade)
cargo update -p mio --precise 1.2.0

# Roll back libc to a version where ENOATTR still exists
cargo update -p libc --precise 0.2.189
```

after which compilation and run succeeded:

```out
$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.32s
warning: the following packages contain code that will be rejected by a future version of Rust: proc-macro-error2 v2.0.1
note: to see what the problems were, use the option `--future-incompat-report`, or run `cargo report future-incompatibilities --id 1`
     Running `target/debug/tggpui`
Hello, world!
```

There are some warnings, but I don't feel like dealing with them for now.

## Step 1. `Hello, world!` for GUI

```rust
use gpui::*;

struct App;

impl Render for App {
    // "_" at the start of an argument name means its value won't be used
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div().child("Hello, GPUI!") // no ";" needed here, this is the return value
    }
}

fn main() {
    Application::new().run(|cx| {
        cx.open_window(WindowOptions::default(), |_window, cx| cx.new(|_| App))
            .unwrap(); // so the compiler doesn't spam warnings about an unhandled error case
    });
}
```

Running `cargo run` will show a black fullscreen window. Let's make the text visible:
change the text color to white.

```rust
fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
    div().text_color(rgb(0xffffff)).child("Hello, GPUI!") // no ";" needed here, this is the return value
}
```

Now, in the top left corner, we have a white "Hello, GPUI!" label. Great.

## Step 2. Adding interactivity: a counter

The approximate look of what I want to get:

```text
 ---   ------------------------------   ---
| - | | Current counter value: 0 | | + |
 ---   ------------------------------   ---
```

Let's add fields to our struct and render two buttons for increasing and decreasing the counter

```rust
struct App {
    count: i32
}

impl Render for App {
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .text_color(rgb(0xffffff))
            .flex()
            .child(div().child("-"))
            .child(format!("Current counter value: {}", self.count))
            .child(div().child("+"))
    }
}
```

If we try to compile the project now, we get an error:

```out
error[E0423]: cannot find value `App` in this scope
  --> src/main.rs:21:75
   |
 4 | / struct App {
 5 | |     count: i32,
 6 | | }
   | |_- `App` defined here
...
21 |           cx.open_window(WindowOptions::default(), |_window, cx| cx.new(|_| App))
   |                                                                             ^^^ help: use struct literal syntax instead: `App { count: val }`
   |
   = note: a struct named `App` exists in another namespace

For more information about this error, try `rustc --explain E0423`.
```

Turns out you can't just initialize a struct with fields like that (as long as it has no fields,
you can, because it represents itself), you need to create a constructor for it. The neural net
suggested several options, including this one:

```rust
impl Default for App {
    fn default() -> Self {
       Self { count: 0 }
    }
}
```

as the idiomatic one for `rust`, or this one:

```rust
impl App {
   fn new() -> Self {
        Self { count: 0 }
    }
}
```

as the convenient one specifically for `gpui` because you can pass the context here:

```rust
cx.new(|cx| App::new(cx))
```

but I, at this stage, chose the most concise option:

```rust
#[derive(Default)]
struct App {
    count: i32,
}
```

it can only be used if all fields of the struct have the `Default` trait, `i32` has it.

> [!NOTE]
> By the way, even though it's supposedly a primitive, it has its own methods
> (you can look at their list and how to use them, here - <https://doc.rust-lang.org/std/primitive.i32.html>)
>
> I think this is a more convenient concept, from a user's perspective: when a primitive is represented
> by some object that can have methods, rather than having a bunch of primitives and functions
> that apply to some of them but not others, and you have to remember which applies to which
> when you want to do something. Here, since the methods are attached to the primitives,
> it's very easy to see what it can do without resorting to Google\llm.

and since the struct has a constructor, it needs to be called:

```rust
cx.open_window(WindowOptions::default(), |_window, cx| {
    cx.new(|_| App::default())
})
```

In the end we see the long-awaited string: `-Current counter value: 0+`, but clicking `-` and `+` does nothing yet.

### Making it react to clicks

```rust
impl Render for App {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        div()
            .text_color(rgb(0xffffff))
            .flex()
            .child(
                div()
                    .id("decrement-btn")
                    .child("-")
                    .on_click(cx.listener(|this, _, _, _| {
                        this.count -= 1;
                    })),
            )
            .child(format!("Current counter value: {}", self.count))
            .child(
                div()
                    .id("increment-btn")
                    .child("+")
                    .on_click(cx.listener(|this, _, _, _| {
                        this.count += 1;
                    })),
            )
    }
}
```

That's basically it. I'll just note that guides say you need to call `cx.notify()`, but
specifically here it's not needed, because we do the update inside the anonymous function
returned by `cx.listener()`, and accordingly it marks our entity as changed anyway. If we updated
this counter outside of `render`, the `cx.notify()` call would be mandatory, otherwise
the update would only appear in the interface after someone else triggers an interface update.

Let me write an example where it's needed.

```rust
fn main() {
    Application::new().run(|cx| {
        cx.open_window(WindowOptions::default(), |_window, cx| {
            cx.new(|cx| {
                cx.spawn(async move |this, cx| {
                    loop {
                        cx.background_executor()
                            .timer(std::time::Duration::from_secs(1))
                            .await;

                        let Ok(()) = this.update(cx, |app: &mut App, cx| {
                            app.count += 1;
                            cx.notify();
                        }) else {
                            break;
                        };
                    }
                })
                .detach();

                App::default()
            })
        })
        .unwrap();
    });
}
```

here, once a second, the counter is updated in the background, and if you comment out `cx.notify()`
the actual value will only be seen when clicking `-` or `+`.

### Adding styling

Here I'll give the final result right away:

```rust
use gpui::*;

#[derive(Default)]
struct App {
    count: i32,
}

impl Render for App {
    fn render(&mut self, _window: &mut Window, cx: &mut Context<Self>) -> impl IntoElement {
        let counter_bg_color = if self.count < 0 { 0x4a1c24 } else { 0x1f222a };

        div()
            .text_color(rgb(0xffffff))
            .flex()
            .items_center()
            .justify_center()
            .gap_4()
            .child(
                div()
                    .id("decrement-btn")
                    .w_8()
                    .h_8()
                    .flex()
                    .items_center()
                    .justify_center()
                    .bg(rgb(0x2a2d35))
                    .border_1()
                    .border_color(rgb(0x454a56))
                    .rounded_md()
                    .cursor_pointer()
                    .hover(|style| style.bg(rgb(0x3a3f4b)))
                    .child("-")
                    .on_click(cx.listener(|this, _, _, _| {
                        this.count -= 1;
                    })),
            )
            .child(
                div()
                    .min_w_12()
                    .px_3()
                    .py_1()
                    .flex()
                    .items_center()
                    .justify_center()
                    .rounded_md()
                    .bg(rgb(counter_bg_color))
                    .text_xl()
                    .child(format!("{}", self.count)),
            )
            .child(
                div()
                    .id("increment-btn")
                    .w_8()
                    .h_8()
                    .flex()
                    .items_center()
                    .justify_center()
                    .bg(rgb(0x2a2d35))
                    .border_1()
                    .border_color(rgb(0x454a56))
                    .rounded_md()
                    .cursor_pointer()
                    .hover(|style| style.bg(rgb(0x3a3f4b)))
                    .child("+")
                    .on_click(cx.listener(|this, _, _, _| {
                        this.count += 1;
                    })),
            )
    }
}

fn main() {
    Application::new().run(|cx| {
        cx.open_window(WindowOptions::default(), |_window, cx| {
            cx.new(|cx| {
                cx.spawn(async move |this, cx| {
                    loop {
                        cx.background_executor()
                            .timer(std::time::Duration::from_secs(1))
                            .await;

                        let Ok(()) = this.update(cx, |app: &mut App, cx| {
                            app.count += 1;
                            cx.notify();
                        }) else {
                            break;
                        };
                    }
                })
                .detach();

                App::default()
            })
        })
        .unwrap();
    });
}
```

## Conclusions

So, building a GUI in `rust` is far from rocket science, and if any of you have dealt
with layout and React.js then everything here is clear and familiar.

I asked an agent to do the same thing in `React.js`, here's what came out:

```jsx
import { useEffect, useState } from "react";

export default function App() {
  const [count, setCount] = useState(0);
  const [hovered, setHovered] = useState(null);

  useEffect(() => {
    const id = setInterval(() => setCount((c) => c + 1), 1000);
    return () => clearInterval(id);
  }, []);

  return (
    <div
      style={{
        minHeight: "100vh",
        background: "#1f222a",
        color: "#ffffff",
        display: "flex",
        alignItems: "center",
        justifyContent: "center",
        gap: 16,
        fontFamily: "sans-serif",
      }}
    >
      <div
        style={{
          width: 32,
          height: 32,
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          background: hovered === "dec" ? "#3a3f4b" : "#2a2d35",
          border: "1px solid #454a56",
          borderRadius: 6,
          cursor: "pointer",
          fontSize: 16,
          userSelect: "none",
        }}
        onMouseEnter={() => setHovered("dec")}
        onMouseLeave={() => setHovered(null)}
        onClick={() => setCount((c) => c - 1)}
      >
        -
      </div>
      <div
        style={{
          minWidth: 48,
          padding: "4px 12px",
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          borderRadius: 6,
          background: count < 0 ? "#4a1c24" : "#1f222a",
          fontSize: 20,
        }}
      >
        {count}
      </div>
      <div
        style={{
          width: 32,
          height: 32,
          display: "flex",
          alignItems: "center",
          justifyContent: "center",
          background: hovered === "inc" ? "#3a3f4b" : "#2a2d35",
          border: "1px solid #454a56",
          borderRadius: 6,
          cursor: "pointer",
          fontSize: 16,
          userSelect: "none",
        }}
        onMouseEnter={() => setHovered("inc")}
        onMouseLeave={() => setHovered(null)}
        onClick={() => setCount((c) => c + 1)}
      >
        +
      </div>
    </div>
  );
}
```

well, it's quite similar.

PS. While doing all this I came across a cool library of UI elements for `gpui`, and also a tutorial
on working with it:

- <https://gpui-kit.com/>
- <https://blog.sheerluck.dev/posts/your-first-gpui-app-building-a-desktop-ui-in-rust/>
