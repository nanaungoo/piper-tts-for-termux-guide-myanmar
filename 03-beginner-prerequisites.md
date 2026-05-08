# 📦 Prerequisites — လိုအပ်သော Build Tools များ

---

## 🎯 ဘာတွေ လိုအပ်မလဲ?

Piper TTS ကို build လုပ်ရန် Termux တွင် development tools အချို့ install လုပ်ရန် လိုအပ်ပါသည်။

---

## 📥 အခြေခံ Packages များ Install ခြင်း

တစ်ခုတည်းသော command ဖြင့် လိုအပ်သော tools အားလုံး install လုပ်ပါ:

```bash
pkg update && pkg install git cmake build-essential termux-api sox patchelf
```

---

## 🔍 Package တစ်ခုချင်းစီ၏ အသုံးဝင်ပုံ

| Package | အသုံးပြုပုံ | ရှင်းလင်းချက် |
|---------|-----------|-------------|
| **git** | Source code ကူးယူခြင်း | Repository မှ code clone လုပ်ရန် |
| **cmake** | Build system | C/C++ project များ compile လုပ်ရန် configuration tool |
| **build-essential** | Compiler tools | `gcc`, `g++`, `make` စသည်တို့ ပါဝင်ပါသည် |
| **termux-api** | Android API access | Termux မှ Android features များ အသုံးပြုရန် |
| **sox** | Audio processing | Audio play, convert, edit လုပ်ရန် |
| **patchelf** | ELF binary patching | Shared library dependencies ပြင်ဆင်ရန် |

---

## 🛠️ cmake ဆိုတာ ဘာလဲ?

**CMake** သည် cross-platform build system generator ဖြစ်ပါသည်။ C/C++ projects များအတွက် Makefile ကို automatically generate လုပ်ပေးပါသည်။

### cmake workflow:
```
CMakeLists.txt → cmake configure → Makefile → make → Binary
```

---

## 🛠️ patchelf ဆိုတာ ဘာလဲ?

**patchelf** သည် ELF (Executable and Linkable Format) binary files များ၏ dynamic linker နှင့် shared library paths ကို ပြောင်းလဲပေးသော tool ဖြစ်ပါသည်။

### အသုံးပြုပုံ:
```bash
# Library dependency ပြောင်းခြင်း
patchelf --replace-needed libold.so libnew.so binary

# RPATH ပြောင်းခြင်း
patchelf --set-rpath /path/to/libs binary
```

---

## 🛠️ sox ဆိုတာ ဘာလဲ?

**SoX** (Sound eXchange) သည် audio processing tool ဖြစ်ပါသည်။ TTS output ကို play လုပ်ရန် အသုံးပြုပါသည်။

### အသုံးပြုပုံ:
```bash
# Raw audio play ခြင်း
play -q -r 22050 -c 1 -e float -b 32 -t raw -

# ဆိုလိုသောအချက်များ:
# -r 22050    → sample rate 22050 Hz
# -c 1        → mono (channel 1)
# -e float    → 32-bit float encoding
# -b 32       → 32-bit
# -t raw      → raw audio format
```

---

## ✅ Install စစ်ဆေးခြင်း

တစ်ခုချင်းစီ install ဖြစ်မဖြစ် စစ်ဆေးပါ:

```bash
git --version
cmake --version
g++ --version
sox --version
patchelf --version
```

ဤ command များအားလုံး version output ပြပါက install ပြီးပါပြီ။

---

## 📊 Minimum Requirements

| Requirement | အနည်းဆုံး |
|------------|-----------|
| **Android Version** | 7.0+ |
| **Architecture** | arm64-v8a (64-bit ARM) |
| **Storage** | ~500 MB free |
| **RAM** | 2 GB+ recommended |

---

> ⏭️ **နောက်အဆင့်:** [04 — Quick Start](./04-beginner-quick-start.md)
