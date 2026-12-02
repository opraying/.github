> *A tiny studio crafting things we enjoy.*

**Opraying** is an independent two-person studio — one designer, one developer — building thoughtful software and tangible goods we genuinely want to use.

Right now, most of our engineering focus goes into **high-quality native applications**, while keeping one foot in the web. Staying small is intentional: it lets us stay curious about new languages, emerging frameworks, and ideas on the frontier, exploring them firsthand instead of waiting for consensus. Above all, we care deeply about craft — typography, tactile feel, subtle interactions, and finish. We'd rather take the time to get the details right than ship something that feels almost there.

## What We Build With

- **Native Apps & Tooling** — Native software built on our own MoonBit and Hermes stack, alongside deep experience with React Native.
- **Frontend & Web** — Responsive web interfaces crafted with TypeScript, React, Vue, Vite, and Rust.
- **Full-Stack & APIs** — End-to-end web apps and backend services built with [Effect](https://effect.website), often running at the edge on Cloudflare Workers.

## What We're Maintaining

Alongside our own apps, we actively maintain an open-source collection of [MoonBit](https://www.moonbitlang.com) modules spanning UI, native platform bindings, and the Effect ecosystem.

### UI & Runtime

| Module | Description |
| :--- | :--- |
| [`ui`](https://github.com/opraying/mbt-ui) | Core UI framework, view models, and headless components for native and web. |
| [`ui-native`](https://github.com/opraying/mbt-ui-native) | Native UI hosts for AppKit, UIKit, GTK, Android, Win32, and the DOM. |
| [`reactive`](https://github.com/opraying/mbt-reactive) | Fine-grained signals, memos, and incremental computation. |
| [`reconciler`](https://github.com/opraying/mbt-reconciler) | Host-agnostic retained-tree reconciler. |
| [`taffy`](https://github.com/opraying/mbt-taffy) | CSS flexbox, grid, and block layout engine. |
| [`tailwind`](https://github.com/opraying/mbt-tailwind) | Tailwind utility compiler, class merging, and stylesheet generation. |
| [`concurrent`](https://github.com/opraying/mbt-concurrent) | Structured concurrency across native, JS, and WebAssembly. |

### Platform Bindings

| Module | Description |
| :--- | :--- |
| [`objc2`](https://github.com/opraying/mbt-objc2) | Apple SDK bindings for macOS and iOS. |
| [`jni`](https://github.com/opraying/mbt-jni) | Android SDK and JNI bindings. |
| [`win32`](https://github.com/opraying/mbt-win32) | Win32 and WinRT bindings for Windows. |
| [`linux`](https://github.com/opraying/mbt-linux) | GTK, GLib, and XDG portal bindings for Linux. |
| [`js`](https://github.com/opraying/mbt-js) | JavaScript host bindings for the DOM, Web APIs, Node, and Bun. |
| [`hermes`](https://github.com/opraying/mbt-hermes) | Embedded Hermes JavaScript engine for native MoonBit apps. |
| [`webgpu`](https://github.com/opraying/mbt-webgpu) | Unified WebGPU bindings for both native backends and the browser. |

### Effect Ecosystem

| Module | Description |
| :--- | :--- |
| [`effect`](https://github.com/opraying/mbt-effect) | MoonBit bindings for TypeScript's Effect. |
| [`effect-ui`](https://github.com/opraying/mbt-effect-ui) | Components, views, and hosts built on `effect`. |
| [`agent`](https://github.com/opraying/mbt-agent) | Effect-typed agent framework with storage, platform hosts, and testing tools. |
| [`alchemy`](https://github.com/opraying/mbt-alchemy) | Infrastructure described as Effects. |
| [`playwright`](https://github.com/opraying/mbt-playwright) | Effect-powered browser automation with Playwright. |

## About Us & Contact

We're **Qiu** and **Ray**:

- **Qiu** — Designs merchandise and cultural goods, currently crafting physical pieces for coffee shops. Drawn to objects you can hold in your hand that carry real warmth.
- **Ray** — Builds web and native software, drawn to MoonBit, TypeScript, Effect, and quiet attention to detail. Currently working on a native macOS app.

Have an idea, a question, or just want to say hello? Reach us at [hi@opraying.com](mailto:hi@opraying.com), visit [opraying.com](https://opraying.com), or find Ray on X at [@xesrevinu](https://x.com/xesrevinu).
