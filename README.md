<h1 align="center">Ingrain</h1>

<p align="center">
  <b>Learn a programming language by typing it. Keep it by never stopping.</b><br>
  <sub>Rust and Go, in your terminal. No autocomplete. No copy-paste. No AI.</sub>
</p>

<p align="center">
  <img src="docs/assets/ingrain-home.png" alt="Ingrain home screen" width="820">
</p>

<!-- 🎞️ DEMO: the typing GIF → docs/assets/typing-demo.gif -->
<!-- ![Ingrain typing demo](docs/assets/typing-demo.gif) -->

## 📦 Install

**macOS and Linux**

```bash
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/austinbrage/ingrain/releases/latest/download/ingrain-installer.sh | sh
```

**Windows** (PowerShell)

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/austinbrage/ingrain/releases/latest/download/ingrain-installer.ps1 | iex"
```

Then open a new terminal and run it. You don't need Rust.

```bash
ingrain
```

**Updating:** run the install command again. It replaces the old version and keeps your progress.

Prefer to download it yourself? Grab your build from the [latest release](https://github.com/austinbrage/ingrain/releases/latest). The builds are unsigned, so your OS may ask you to allow it the first time.

## 🧠 Why Ingrain

Agents write the code now. Engineers ship things they could not write alone, and the syntax, the idioms and the debugging instincts fade.

Ingrain is the gym for that muscle. It builds it with the oldest method there is: **typing the code by hand until it sticks.**

## ✨ Features

- **⌨️ Ghost typing.** The code appears faded and you type over it, with a short note under each piece saying what it does and why. Your fingers learn the language, not only your eyes.
- **🎯 Made for people who already code.** No lessons on what a variable or a loop is. Every module teaches what the language does *differently*: the rules, the traps and the idioms.
- **🧩 Three ways to practice.** Typing, quizzes and fill-in-the-blank, mixed in short Duolingo-style sessions.
- **🗺️ Real structure.** Courses, modules and sessions, from the first concept to the hardest, each opening with a short explanation.
- **🚀 Pick up where you left off.** Progress is saved, failed exercises come back for a retake, and Continue drops you in the exact exercise you stopped at.
- **📦 One binary, fully offline.** All the content ships inside it. No account, no server, no AI at runtime.
- **🎨 A terminal you will enjoy.** Syntax highlighting, animations and a full-screen explorer.

## ⌨️ Type it, don't read it

Every exercise is typed by hand. Ghost text shows the way and a note explains each piece.

<p align="center">
  <img src="docs/assets/ingrain-exercise.png" alt="Typing exercise with ghost text and a step note" width="820">
</p>

Tired? `Ctrl-F` finishes the chunk for you, but the app reminds you that the typing is the point.

<!-- 📸 SCREENSHOT: the finish modal after repeated Ctrl-F → docs/assets/finish-modal.png -->
<!-- ![Finish modal](docs/assets/finish-modal.png) -->

## 🧩 Quizzes and fill-in-the-blank

Short checks between the typing, on the rules and traps that bite programmers coming from another language.

<!-- 📸 SCREENSHOT: a quiz exercise → docs/assets/quiz.png -->
<!-- ![Quiz](docs/assets/quiz.png) -->

<!-- 📸 SCREENSHOT: a fill-in-the-blank exercise → docs/assets/fill-blank.png -->
<!-- ![Fill in the blank](docs/assets/fill-blank.png) -->

## 🗺️ Courses, modules, sessions

Browse the whole map in a Miller-columns explorer: language, layer, course, module. Each module opens with a short intro before the first exercise.

<p align="center">
  <img src="docs/assets/ingrain-explorer.png" alt="Course explorer in columns mode" width="820">
</p>

<p align="center">
  <img src="docs/assets/ingrain-slice.png" alt="A module intro slide" width="820">
</p>

## 🏆 Finish what you start

Every exercise, session and module ends with a recap. If you fail one, you retake only what you missed. Progress is saved, so tomorrow starts where today ended.

<p align="center">
  <img src="docs/assets/ingrain-complete.png" alt="Exercise complete screen" width="820">
</p>

## 📚 What you can learn

| | Ready now | Coming next |
|---|---|---|
| **Rust** | syntax | ownership, borrowing, lifetimes, traits, generics, iterators, closures, async, unsafe, macros... and tokio, serde, axum... |
| **Go** | syntax, functions, collections, strings and text, pointers | structs, interfaces, error handling, generics, concurrency, testing... and cobra, gin, gorm... |

**800+ exercises** and counting, all free and open source.

## 🛠️ Build from source

With [Rust](https://rustup.rs) installed:

```bash
git clone https://github.com/austinbrage/ingrain.git
cd ingrain
cargo run --release
```

Or install it once and run `ingrain` from anywhere:

```bash
cargo install --path .
```

## ⌨️ Keys

| Key | Does |
|---|---|
| `↑` `↓` or `k` `j` | move |
| `→` `←` or `l` `h` | open and go back in the explorer |
| `Enter` or `Tab` | select, start or continue |
| `Ctrl-F` | finish the current chunk |
| `Ctrl-P` | go back a chunk |
| `Esc` | go back |
| `Ctrl-Q` | quit |

## 🔧 Under the hood

Built with [ratatui](https://ratatui.rs). The content is plain JSON, kept apart from the screens, so the same courses can power a web version.

```
src/
  app/        state and key events
  content/    JSON parsing
  ui/         screen drawing
  highlight/  syntax colors
  progress/   what the user has done
content/      the courses, embedded in the binary
docs/         structure, UI sketches, glossary
```

`ui` reads `app`, and `app` reads `content`.

```bash
cargo test    # end-to-end tests: drive the app with keys and read the screen
```

To see what a test sees, add `println!("{}", screen.text());` to it and run `cargo test <test_name> -- --nocapture`.

## 📄 License

[MIT](LICENSE), for both the app and the courses.
