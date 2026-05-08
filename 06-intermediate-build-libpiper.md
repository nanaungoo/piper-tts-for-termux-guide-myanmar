# ⚙️ libpiper.so Build ခြင်း — Core Library Compile ခြင်း

---

## 🎯 libpiper.so ဆိုတာ ဘာလဲ?

**libpiper.so** သည် Piper TTS engine ၏ core shared library ဖြစ်ပါသည်။ ဤ library တွင် text-to-speech synthesis logic အားလုံး ပါဝင်ပါသည်။

`.so` (Shared Object) သည် Linux/Android ၏ dynamic library format ဖြစ်ပါသည်။ Windows ရှိ `.dll` file နှင့် ဆင်တူပါသည်။

---

## ⚙️ Step 1: CMake Configure ခြင်း

```bash
cmake -Bbuild -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$PWD/install
```

### Command ရှင်းလင်းချက်

| Parameter | ရှင်းလင်းချက် |
|-----------|-------------|
| `-Bbuild` | Build directory အမည် `build` ဟု သတ်မှတ်ခြင်း |
| `-DCMAKE_BUILD_TYPE=Release` | Optimized release build (debug symbols မပါ) |
| `-DCMAKE_INSTALL_PREFIX=$PWD/install` | Install directory ကို လက်ရှိ directory/install ဟု သတ်မှတ်ခြင်း |

### CMake Configure လုပ်သောအခါ ဘာတွေ ဖြစ်ပါသလဲ?

1. `build/` directory ဖန်တီးပါသည်
2. System environment ကို စစ်ဆေးပါသည်
3. Dependencies ရှိမရှိ စစ်ဆေးပါသည်
4. `Makefile` generate လုပ်ပါသည်

---

## ⚙️ Step 2: Build (Compile) ခြင်း

```bash
cmake --build build
```

ဤ command သည်:

1. `build/` directory ထဲရှိ Makefile ကို run ပါသည်
2. C++ source files များကို compile လုပ်ပါသည်
3. Object files (`.o`) များ ဖန်တီးပါသည်
4. `libpiper.so` shared library ကို link လုပ်ပါသည်

### Compile Process

```
source.cpp → [compiler] → source.o → [linker] → libpiper.so
```

---

## ⚙️ Step 3: Install ခြင်း

```bash
cmake --install build
```

ဤ command သည် build output ကို `install/` directory ထဲသို့ copy လုပ်ပါသည်:

```
install/
├── libpiper.so      ← Library file
├── include/         ← Header files
│   └── piper.h
└── espeak-ng-data/  ← eSpeak linguistic data
```

---

## ⚙️ Step 4: Library ကို lib/ သို့ ရွှေ့ခြင်း

```bash
mv ./install/libpiper.so ./install/lib/
```

Standard library path structure အတိုင်း စီစဉ်ပါသည်:

```
install/
└── lib/
    └── libpiper.so   ← ဒီမှာ ရှိရပါမည်
```

---

## 🔍 Build Output စစ်ဆေးခြင်း

### Library File ရှိမရှိ စစ်ဆေးခြင်း

```bash
ls -la ./install/lib/libpiper.so
```

### File Type ကြည့်ခြင်း

```bash
file ./install/lib/libpiper.so
```

Output: `ELF 64-bit LSB shared object, ARM aarch64...`

### Dependencies ကြည့်ခြင်း

```bash
readelf -d ./install/lib/libpiper.so | grep NEEDED
```

ဤ command သည် libpiper.so က ဘယ် libraries တွေ လိုအပ်သလဲ ပြပေးပါသည်။

---

## 📊 Build Process Summary

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   cmake     │────▶│   cmake     │────▶│   cmake     │
│  configure  │     │   build     │     │   install   │
│  (-Bbuild)  │     │ (--build)   │     │ (--install) │
└─────────────┘     └─────────────┘     └─────────────┘
     │                    │                    │
     ▼                    ▼                    ▼
  Makefile           libpiper.so         install/
  generated          compiled            directory
```

---

## 💡 CMake Build Types

| Build Type | ရှင်းလင်းချက် | အသုံးပြုပုံ |
|-----------|-------------|-----------|
| **Release** | Optimized, no debug symbols | Production use |
| **Debug** | Debug symbols included | Development |
| **RelWithDebInfo** | Optimized + debug symbols | Profiling |
| **MinSizeRel** | Size optimized | Embedded devices |

---

## ⚠️ Build Errors ဖြစ်ပါက

| Error | ဖြေရှင်းချက် |
|-------|-----------|
| `CMake not found` | `pkg install cmake` run ပါ |
| `compiler not found` | `pkg install build-essential` run ပါ |
| `missing dependencies` | `pkg update && pkg upgrade` run ပါ |

---

> ⏭️ **နောက်အဆင့်:** [07 — ONNX Runtime Setup](./07-intermediate-onnx-runtime.md)
