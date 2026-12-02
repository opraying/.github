<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
  <img alt="OPRAYING. MoonBit libraries for native platforms and JavaScript." src="./banner-light.svg" width="720">
</picture>

<br>

[opraying.com](https://opraying.com)

</div>

MoonBit libraries for programs that run on a native platform and in JavaScript. The same view, layout, and reactive graph can be used on both. Platform bindings stay in their own modules.

```mermaid
flowchart TD
  hosts["Hosts<br/>agent, alchemy, playwright"]
  effect["Effect<br/>effect, effect-ui"]
  platform["Platform<br/>objc2, jni, win32, linux, js, hermes, webgpu"]
  pure["Pure MoonBit<br/>ui, ui-native, reactive, reconciler, taffy, tailwind, concurrent"]
  hosts --> effect
  hosts --> platform
  effect --> pure
  platform --> pure
```

A module may use one inside it. An inner module does not import an outer one. `effect` and `js` compile to JavaScript only. A native program reaches the operating system through `objc2`, `jni`, `win32`, or `linux`, and reaches JavaScript through `hermes`.

## Pure MoonBit

No FFI. These compile to `native` and `js`. `concurrent` also compiles to `wasm`.

[reactive](https://github.com/opraying/mbt-reactive) is the signal graph. [reconciler](https://github.com/opraying/mbt-reconciler) diffs a keyed tree. [taffy](https://github.com/opraying/mbt-taffy) computes layout. [tailwind](https://github.com/opraying/mbt-tailwind) compiles utility classes. [ui](https://github.com/opraying/mbt-ui) is the view model. [ui-native](https://github.com/opraying/mbt-ui-native) mounts it on AppKit, UIKit, GTK, Android, Win32, and the DOM. [concurrent](https://github.com/opraying/mbt-concurrent) is structured concurrency.

## Platform

Each binding has a runtime, a generated layer, and a typed overlay.

[objc2](https://github.com/opraying/mbt-objc2) is the Apple SDK. [jni](https://github.com/opraying/mbt-jni) is Android. [win32](https://github.com/opraying/mbt-win32) is Windows. [linux](https://github.com/opraying/mbt-linux) is GTK and GLib. [js](https://github.com/opraying/mbt-js) calls `globalThis`. [hermes](https://github.com/opraying/mbt-hermes) embeds the Hermes virtual machine. [webgpu](https://github.com/opraying/mbt-webgpu) is one GPU API for native and the browser.

## Effect

[effect](https://github.com/opraying/mbt-effect) binds the TypeScript Effect library. [effect-ui](https://github.com/opraying/mbt-effect-ui) binds its UI. [agent](https://github.com/opraying/mbt-agent), [alchemy](https://github.com/opraying/mbt-alchemy), and [playwright](https://github.com/opraying/mbt-playwright) are built on `effect`.

<details>
<summary>License</summary>

The MoonBit modules are Apache-2.0. Copyright the opraying contributors.

Upstream libraries keep their own licenses. Effect, Hermes, taffy, and Tailwind are MIT. Playwright is Apache-2.0. GTK and GLib are LGPL and are called as shared libraries.

</details>
