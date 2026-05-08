# 📱 Termux Setup — Termux ကို Install လုပ်ခြင်း

---

## 🔧 Termux ဆိုတာ ဘာလဲ?

**Termux** သည် Android device အတွက် terminal emulator နှင့် Linux environment ဖြစ်ပါသည်။ Root access မလိုအပ်ဘဲ Linux command-line tools များကို run နိုင်ပါသည်။

---

## 📥 Termux Install ခြင်း

### နည်းလမ်း ၁: F-Droid (အကြံပြုထားသော)

1. **F-Droid** မှ download ရယူပါ
   - URL: `https://f-droid.org/en/packages/com.termux/`
2. APK file ကို install လုပ်ပါ

> ⚠️ **Google Play Store** မှ version ကို အသုံးမပြုပါနှင့် — outdated ဖြစ်နေပြီး issues များ ရှိနိုင်ပါသည်။

### နည်းလမ်း ၂: GitHub Release

```bash
# GitHub releases မှ download ရယူခြင်း
# https://github.com/termux/termux-app/releases
```

---

## 🏁 Termux ပထမဆုံး Run ခြင်း

Termux ကို open လုပ်ပြီးနောက် package database update လုပ်ပါ:

```bash
pkg update && pkg upgrade -y
```

### အခြေခံ Commands များ

| Command | ရှင်းလင်းချက် |
|---------|-------------|
| `pkg update` | Package list update ခြင်း |
| `pkg install <package>` | Package install ခြင်း |
| `pkg list-all` | ရရှိနိုင်သော package အားလုံး ကြည့်ခြင်း |
| `ls` | Directory content ကြည့်ခြင်း |
| `cd <dir>` | Directory ပြောင်းခြင်း |
| `pwd` | လက်ရှိ directory ကြည့်ခြင်း |

---

## 📂 Storage Permission ပေးခြင်း

Termux မှ Android storage ကို access ရန်:

```bash
termux-setup-storage
```

ဒီ command run ပြီးပါက Android permission dialog ပေါ်လာမည်ဖြစ်ပြီး **Allow** ကို နှိပ်ပါ။

ပြီးပါက `~/storage/` directory တွင် storage access ရရှိမည်ဖြစ်ပါသည်။

---

## 🔑 အသုံးဝင်သော Tips များ

### Volume Keys
- **Volume Down** → `Ctrl` key (interrupt, cancel)
- **Volume Up** → `Alt` key (prefix key)

### Extra Keys Row
```bash
# ~/.termux/termux.properties တွင် extra keys ထည့်နိုင်ပါသည်
extra-keys = [['ESC','/','-','HOME','UP','END','PGUP'],['TAB','CTRL','ALT','LEFT','DOWN','RIGHT','PGDN']]
```

### Session Management
- **နောက် session အသစ်** — swipe ဘယ်ဘက်မှ
- **Session ပိတ်ခြင်း** — `exit` command

---

## ✅ အတည်ပြုခြင်း (Verification)

Termux version ကို စစ်ဆေးပါ:

```bash
termux-info
```

Output တွင် Termux version, Android version, architecture စသည်တို့ ပါဝင်ပါသည်။

---

> ⏭️ **နောက်အဆင့်:** [03 — Prerequisites](./03-beginner-prerequisites.md)
