# 📖 Piper TTS for Termux — လေ့လာရေးလမ်းကြောင်း (Learning Path)

> **Android ဖုန်းတွင် Termux အသုံးပြု၍ Local Neural Text-to-Speech (TTS) Engine တစ်ခု တည်ဆောက်ခြင်း**

---

## 🎯 ဤ Learning Path ၏ ရည်ရွယ်ချက်

ဤ Learning Path သည် Android device ပေါ်တွင် **Piper TTS** (Text-to-Speech) engine ကို Termux terminal emulator မှတစ်ဆင့် build လုပ်ခြင်း၊ configure လုပ်ခြင်းနှင့် အသုံးပြုခြင်းတို့ကို အဆင့်ဆင့် သင်ကြားပေးပါသည်။

**Piper** သည် lightweight, fast, local neural TTS engine တစ်ခုဖြစ်ပြီး ONNX Runtime ကို အသုံးပြုကာ အသံထွက်ပေးပါသည်။ Internet ချိတ်ဆက်စရာ မလိုအပ်ဘဲ offline အသုံးပြုနိုင်ပါသည်။

---

## 📂 မာတိကာ (Table of Contents)

### 🟢 Beginner (အခြေခံအဆင့်)
| Section | အကြောင်းအရာ |
|---------|-------------|
| [01](./01-beginner-overview.md) | Overview — Piper TTS ဆိုတာ ဘာလဲ? |
| [02](./02-beginner-termux-setup.md) | Termux Setup — Termux ကို Install လုပ်ခြင်း |
| [03](./03-beginner-prerequisites.md) | Prerequisites — လိုအပ်သော Build Tools များ |
| [04](./04-beginner-quick-start.md) | Quick Start — Deb Package ဖြင့် အမြန်သုံးခြင်း |

### 🟡 Intermediate (အလယ်အလတ်အဆင့်)
| Section | အကြောင်းအရာ |
|---------|-------------|
| [05](./05-intermediate-clone-repo.md) | Repository Clone ခြင်း |
| [06](./06-intermediate-build-libpiper.md) | libpiper.so Build ခြင်း |
| [07](./07-intermediate-onnx-runtime.md) | ONNX Runtime Setup |
| [08](./08-intermediate-patch-elf.md) | patchelf ဖြင့် Library Fix ခြင်း |

### 🔴 Advanced (အဆင့်မြင့်အဆင့်)
| Section | အကြောင်းအရာ |
|---------|-------------|
| [09](./09-advanced-compile-cli.md) | CLI Application Compile ခြင်း |
| [10](./10-advanced-env-variables.md) | Environment Variables များ |
| [11](./11-advanced-voice-models.md) | Voice Models များ အသုံးပြုခြင်း |
| [12](./12-advanced-automation.md) | Automation & Scripting |
| [13](./13-advanced-troubleshooting.md) | Troubleshooting — ပြဿနာဖြေရှင်းခြင်း |

---

## 🔗 Reference

- **Repository:** [gyroing/piper-tts-for-termux](https://github.com/gyroing/piper-tts-for-termux)
- **Piper Core:** [OHF-Voice/piper1-gpl](https://github.com/OHF-Voice/piper1-gpl)
- **ONNX Runtime:** [Maven Repo](https://repo1.maven.org/maven2/com/microsoft/onnxruntime/onnxruntime-android/)

---

> ⚠️ **မှတ်ချက်:** ဤ Learning Path သည် Termux (Android) environment အတွက်သာ ရည်ရွယ်ပါသည်။ Root access မလိုအပ်ပါ။
