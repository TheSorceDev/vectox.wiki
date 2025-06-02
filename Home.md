# Vectox

**Vectox** is a modern, lightweight 64-bit hobbyist operating system written entirely in **C**. Built from scratch for performance, modularity, and low-level graphics control, Vectox is ideal for learning OS development, experimenting with kernels, and extending advanced graphical systems.

## 🚧 Work in Progress

Vectox is currently under heavy development. Many of the features described below are in progress or planned.

We welcome **issues, feedback, feature suggestions, and contributions**! Feel free to participate and help shape the future of Vectox.

## ✨ Features

* 64-bit architecture (x86\_64)
* Limine bootloader integration
* EXT4 filesystem support (planned)
* Modular kernel with:

  * Basic memory management
  * Multi-threading support (planned)
* Framebuffer-based GPU rendering
* Custom shell and userland utilities
* Tools written in C for boot, kernel, and driver development
* Clean, simple codebase designed for learning and customization
* Open-source and permissively licensed (MIT)

## 🖥️ Framebuffer Rendering

Vectox includes a minimal framebuffer backend for drawing to the screen without heavy dependencies.

Framebuffer drivers include:

* Backbuffering support
* Per-pixel drawing (`VFramebufferDrawPx`)
* Screen clearing (`VFramebufferClear`)
* Double buffering swap (`VFramebufferShow`)

### Example

```c
void kmain(void) {
    VFramebufferInit();                     // Initialize framebuffer
    while (!shouldShutdown) {
        VFramebufferClear(0x16161A);        // Dark gray background
        FontDrawBitmapText("vectox", VMKPoint(20, 20)); // Draw label
        VFramebufferShow();                 // Display result
    }
    VFramebufferRelease();                  // Clean up
}
```

## 📦 File Structure (Key Components)

* `fbdev.c` – framebuffer wrapper for drawing, clearing, and swapping buffers
* `main.c` – main kernel loop and system entry
* `font.h` – basic bitmap font drawing (text rendering)

## ⚙️ Building

### Prerequisites

* `GCC` or `Clang` with C support
* `NASM`
* `make`
* `Limine` bootloader
* `QEMU` or compatible hardware/emulator

### Build

```bash
make
```

## 📄 License

```
MIT License

Copyright (c) 2025 TheSorceDev

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 📚 See Also

* [Getting Started](Getting-Started)
* [Framebuffer System](Framebuffer-System)
* [Kernel Design](Kernel-Design)
* [Shell & Userland](Shell-and-Userland)
* [Contributing](Contributing)

---

Want to contribute or test things? Clone the repo, build the image, and boot it using QEMU or bare metal!