# 📂 Repository Clone ခြင်း — Source Code ကူးယူခြင်း

---

## 🎯 ဘာကြောင့် Source မှ Build လုပ်သလဲ?

Pre-built deb package သည် အဆင်ပြေသော်လည်း source code မှ build လုပ်ခြင်းဖြင့်:

- **Customization** — source code ပြင်ဆင်နိုင်ခြင်း
- **Latest features** — နောက်ဆုံး version ရရှိခြင်း
- **Understanding** — internal architecture ကို နားလည်ခြင်း
- **Debugging** — ပြဿနာများကို ကိုယ်တိုင်ဖြေရှင်းနိုင်ခြင်း

---

## 📁 Step 1: Working Directory ဖန်တီးခြင်း

```bash
mkdir -p piper-tts && cd piper-tts
```

ဒီ command သည် `piper-tts` ဟု အမည်ရသော directory အသစ်တစ်ခု ဖန်တီးပြီး ထို directory ထဲသို့ ဝင်ပါသည်။

---

## 📁 Step 2: Repository Clone ခြင်း

```bash
git clone https://github.com/OHF-Voice/piper1-gpl.git
```

ဤ command သည်:

1. GitHub server မှ source code download လုပ်ပါသည်
2. `piper1-gpl` directory တစ်ခု ဖန်တီးပါသည်
3. `.git` folder ထဲတွင် version history သိမ်းဆည်းပါသည်

---

## 📁 Step 3: libpiper Directory သို့ ဝင်ခြင်း

```bash
cd piper1-gpl/libpiper
```

Piper project ၏ structure:

```
piper1-gpl/
├── libpiper/          ← Core library source code
│   ├── CMakeLists.txt ← Build configuration
│   ├── src/           ← Source files
│   └── include/       ← Header files
├── src/               ← CLI source
└── README.md
```

---

## 🔍 Source Code လေ့လာခြင်း

### CMakeLists.txt ကြည့်ခြင်း

```bash
cat CMakeLists.txt
```

**CMakeLists.txt** သည် CMake build system ၏ configuration file ဖြစ်ပြီး:

- Project name
- Source files
- Dependencies
- Build options

စသည်တို့ကို သတ်မှတ်ပေးပါသည်။

### Source Files ကြည့်ခြင်း

```bash
ls src/
ls include/
```

---

## 📊 Directory Structure

```
piper-tts/
└── piper1-gpl/
    └── libpiper/
        ├── build/          ← Build output (ဖန်တီးမည်)
        ├── install/        ← Install output (ဖန်တီးမည်)
        │   ├── lib/        ← .so files
        │   ├── include/    ← Header files
        │   └── espeak-ng-data/
        ├── src/
        ├── include/
        └── CMakeLists.txt
```

---

## 💡 Git Commands အကျဉ်း

| Command | ရှင်းလင်းချက် |
|---------|-------------|
| `git clone <url>` | Repository ကူးယူခြင်း |
| `git status` | လက်ရှိ status ကြည့်ခြင်း |
| `git log --oneline` | Commit history ကြည့်ခြင်း |
| `git pull` | နောက်ဆုံး changes ရယူခြင်း |
| `git branch` | Branch များ ကြည့်ခြင်း |

---

## ✅ အတည်ပြုခြင်း

```bash
ls -la
# CMakeLists.txt, src/, include/ စသည်တို့ ရှိနေပါက success ဖြစ်ပါသည်
```

---

> ⏭️ **နောက်အဆင့်:** [06 — libpiper.so Build](./06-intermediate-build-libpiper.md)
