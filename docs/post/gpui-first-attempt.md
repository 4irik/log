# Создание интерфейса на `Rust` используя `GPUI`: первый подход

> [!NOTE]
> Т.к. я не писал ничего на `Rust` ранее (не считая эксперимента по написанию shell-интрепритатора, который перешёл
> из изучения языка при помощи LLM в изучение возможностей LLM по написанию программ -
> <https://www.linkedin.com/pulse/будущее-разработки-это-код-который-никто-не-читает-чередниченко-ozzmc/>),
> то буду описывать действия более подробно.

## Шаг 0. Иницализируем проект

Итак, я создал проект через `cargo new tggpui`, он создаст директорию со следующей структурой:

```out
$ tree
.
├── Cargo.lock
├── Cargo.toml
├── src
    └── main.rs
```

В `main.rs` у нас просто вывод строчки:

```rustc
fn main() {
    println!("Hello, world!");
}
```

затем добавил в зависимости `gpui`:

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

### Проблема с `xattr`

и пробудем запустить наш проект:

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

Нейронка подсказала мне в чём проблема и как её решить: нужной константы нет в `libc`-крейте,
обновить `xattr` до более новых версий нет возможность потому, что это транзитивная зависимость и пакет,
его требующий, залочил его на версии `xattr = 0.2`, остаётся только доунгрейдить сам `libc`. Решение:

```shell
# Откатить mio (его 1.2.5 требует libc >= 0.2.190, что блокирует downgrade)
cargo update -p mio --precise 1.2.0

# Откатить libc до версии, где ENOATTR ещё существует
cargo update -p libc --precise 0.2.189
```

после чего компиляция и запуск прошли успешно:

```out
$ cargo run
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.32s
warning: the following packages contain code that will be rejected by a future version of Rust: proc-macro-error2 v2.0.1
note: to see what the problems were, use the option `--future-incompat-report`, or run `cargo report future-incompatibilities --id 1`
     Running `target/debug/tggpui`
Hello, world!
```

Есть какие-то уведомления, но пока я не хочу с ними разбираться.

## Шаг 1. `Hello, world!` для GUI

```rust
use gpui::*;

struct App;

impl Render for App {
    // "_" в начале имени аргумента говорит о том что его значение не будет использоваться
    fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
        div().child("Hello, GPUI!") // ";" тут не нужна, т.к. это возвращаемое значение
    }
}

fn main() {
    Application::new().run(|cx| {
        cx.open_window(WindowOptions::default(), |_window, cx| cx.new(|_| App))
            .unwrap(); // чтобы компилятор не сыпал предупреждения о том что не обработан кейс с ошибкой
    });
}
```

Запуск `cargo run` покажет нам чёрное окно на весь экран. Сделаем чтобы надпись была видна:
поменяем цвет текста на белый.

```rust
fn render(&mut self, _window: &mut Window, _cx: &mut Context<Self>) -> impl IntoElement {
    div().text_color(rgb(0xffffff)).child("Hello, GPUI!") // ";" тут не нужна, т.к. это возвращаемое значение
}
```

Теперь, в верхнел левом углу, у нас красуется белая надпись "Hello, GPUI!". Отлично.

## Шаг 2. Добавляем интерактивность: делаем счётчик

Примерный вид того что я хочу получить:

```text
 ---   ------------------------------   ---
| - | | Текущее значение счётчика: 0 | | + |
 ---   ------------------------------   ---
```

Добавим в нашу структуру поля, а так же сделаем вывод двух кнопок для увеличения и уменьшения счётчика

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
            .child(format!("Текущее значение счётчика: {}", self.count))
            .child(div().child("+"))
    }
}
```

Если сейчас попытаться скомпилировать проект, мы получим ошибку:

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

Оказуется нельзя просто так инициализировать сктруктуру с полями (пока у неё нет полей, то можно, потому,
что она представляет саму себя), нужно создать для неё конструктор. Нейронка мне предложила несколько вариантов,
в том числе вот такой:

```rust
impl Default for App {
    fn default() -> Self {
       Self { count: 0 }
    }
}
```

как идиоматичный для `rust` или вот такой:

```rust
impl App {
   fn new() -> Self {
        Self { count: 0 }
    }
}
```

как удобный именно для `gpui` потому что тут можно передать контекс:

```rust
cx.new(|cx| App::new(cx))
```

но я, на текущем этапе, выбрал самый лаконичный вариант:

```rust
#[derive(Default)]
struct App {
    count: i32,
}
```

его можно использовать только если все поля струкрутры имеют трейт `Default`, `i32` имеет.

> [!NOTE]
> Вообще, не смотря на то что это, вроде как, примитив, у него есть свои методы
> (можно поглядеть их список и как ими пользоваться, тут - <https://doc.rust-lang.org/std/primitive.i32.html>)
>
> Мне кажется, это более удобная, в пользовательском плане, концепция: когда примитив представляется некоторым
> объектом который может иметь методы, нежели иметь кучу примитивов и функций которые к части из них применимы
> а к части нет и нужно помнить кто к кому применим когда хочешь сделать то или иное действие.
> Тут же, т.к. методы прикреплены к примитивам, очень просто посмотреть что он вообще может
> не прибегая к гуглу\llm.

ну и, раз структура имеет конструктор, нужно его вызывать:

```rust
cx.open_window(WindowOptions::default(), |_window, cx| {
    cx.new(|_| App::default())
})
```

В итоге мы видим заветную строку: `-Текущее значение счётчика: 0+`, но нажатие на `-` и `+` пока ничего не даёт.

### Делаем реакцию на нажатие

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
            .child(format!("Текущее значение счётчика: {}", self.count))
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

Собственно на этом всё. Замечу только, что в гайдах пишут что нужно вызывать `cx.notify()`, но
конкретно тут это не нужно, т.к. мы делаем обновление в анонимке которую возвращает `cx.listener()`
и, соответсвенно, он и так помечает нашу сущность как изменённую. Вот если бы мы обновляли этот счётчик
за пределами `render`, то вызов `cx.notify()` был бы обязателен, иначе обновление бы появилось в интерфейсе
только после того как кто-то другой инициирует обновление интерфейса.

Напишу-ка пример, где это нужно.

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

тут, раз в секунду, счётчик обновляется в фоне, и если закоментировать `cx.notify()` то актуальное
значение увидим только при нажатии на `-` или `+`.

### Добавляем оформление

Тут я приведу сразу конечный результат:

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

## Выводы

В общем, создание GUI на `rust` далеко не rocket science, а если кто из вас имел дело
с вёрсткой и React.js то тут вообще всё понятно и знакомо.

Я попросил агента сделать то же самое на `React.js`, вот что получилось:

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

в общем-то, довольно похоже.

PS. Пока это всё делал наткнулся на прикольную библиотеку UI-элементами для `gpui`, а так же туториал
по работе с ней:

- <https://gpui-kit.com/>
- <https://blog.sheerluck.dev/posts/your-first-gpui-app-building-a-desktop-ui-in-rust/>
