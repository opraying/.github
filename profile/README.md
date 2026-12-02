<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./banner-light.svg">
  <img alt="OPRAYING" src="./banner-light.svg" width="640">
</picture>

<br>

[opraying.com](https://opraying.com)

</div>

我们是两个人。一个做设计，一个写代码，一起做想做的小东西。眼下主要在写原生应用，Web 也还在做。官网有标志，也有我们各自在忙什么。

## 我们在意的

人很少，所以新东西会自己上手，而不是先看别人怎么评价。Web、原生，以及刚出现的工具，都愿意试。界面、细节和完成度，不打算将就。

## 最近在做

这些是正在维护的 MoonBit 模块。外层可以使用内层，内层不反过来依赖外层。`effect` 和 `js` 只编译到 JavaScript。原生程序通过平台绑定接触系统，通过 `hermes` 接触 JavaScript。

### 界面与运行时

没有外部函数。除特别注明的以外，都同时编译到 `native` 和 `js`。

- [ui](https://github.com/opraying/mbt-ui)：视图模型和无头组件。浏览器宿主单独放在只面向 `js` 的包里。
- [ui-native](https://github.com/opraying/mbt-ui-native)：把同一棵视图装到 AppKit、UIKit、GTK、Android、Win32 和网页上。
- [reactive](https://github.com/opraying/mbt-reactive)：信号、记忆和增量计算。
- [reconciler](https://github.com/opraying/mbt-reconciler)：按 key 差分一棵保留树，由宿主去改节点。
- [taffy](https://github.com/opraying/mbt-taffy)：计算 flex、grid 和 block 的几何，不负责绘制。
- [tailwind](https://github.com/opraying/mbt-tailwind)：把工具类编译成样式表，并合并冲突的类名。
- [concurrent](https://github.com/opraying/mbt-concurrent)：结构化并发，另有 `wasm` 目标。

### 平台

每个绑定都有运行时、生成层和手写的类型层。

- [objc2](https://github.com/opraying/mbt-objc2)：Apple SDK。
- [jni](https://github.com/opraying/mbt-jni)：Android SDK。
- [win32](https://github.com/opraying/mbt-win32)：Win32 和 WinRT。
- [linux](https://github.com/opraying/mbt-linux)：GTK 和 GLib。
- [js](https://github.com/opraying/mbt-js)：浏览器、Node 和 Bun 上已经存在的接口。
- [hermes](https://github.com/opraying/mbt-hermes)：嵌入 Hermes 虚拟机，链接预编译的 kit。
- [webgpu](https://github.com/opraying/mbt-webgpu)：原生和浏览器共用的一套 GPU 接口。

### Effect

编译到 JavaScript，不另做一套运行时。

- [effect](https://github.com/opraying/mbt-effect)：绑定 TypeScript 的 Effect。数据、模式、服务和层都由 MoonBit 描述。
- [effect-ui](https://github.com/opraying/mbt-effect-ui)：绑定 Effect 的界面。纯 MoonBit 的界面在 `ui`。
- [agent](https://github.com/opraying/mbt-agent)：Yielded Agent，包括存储、平台宿主和测试。
- [alchemy](https://github.com/opraying/mbt-alchemy)：用 Effect 描述基础设施。
- [playwright](https://github.com/opraying/mbt-playwright)：浏览器自动化。`Browser` 是服务，`Page` 和 `Locator` 是值。

## 联系

欢迎来信 [hi@opraying.com](mailto:hi@opraying.com)。

<details>
<summary>许可</summary>

这些 MoonBit 模块是 Apache-2.0，版权归 opraying 贡献者。

上游库保留各自的许可。Effect、Hermes、taffy 和 Tailwind 是 MIT。Playwright 是 Apache-2.0。GTK 和 GLib 是 LGPL，这里以共享库的方式调用。

</details>
