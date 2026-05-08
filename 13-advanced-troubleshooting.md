# 🔧 Troubleshooting — ပြဿနာဖြေရှင်းခြင်း

---

## 🎯 ပြဿနာ ဖြေရှင်းနည်း

ဤ section တွင် Piper TTS build နှင့် run လုပ်ရာတွင် ကြုံတွေ့နိုင်သော ပြဿနာများနှင့် ၎င်းတို့၏ ဖြေရှင်းချက်များကို ဖော်ပြထားပါသည်။

---

## ❌ Build Errors

### Error 1: cmake not found

```
bash: cmake: command not found
```

**ဖြေရှင်းချက်:**
```bash
pkg install cmake
```

---

### Error 2: g++ not found / compiler not found

```
CMake Error: Could not find compiler
```

**ဖြေရှင်းချက်:**
```bash
pkg install build-essential
```

---

### Error 3: git clone failed

```
fatal: unable to access 'https://github.com/...'
```

**ဖြေရှင်းချက်:**
```bash
# Internet connection စစ်ဆေးခြင်း
ping -c 3 github.com

# Git version စစ်ဆေးခြင်း
git --version

# DNS issue ဖြစ်ပါက
pkg install dnsutils
```

---

### Error 4: CMake configuration failed

```
CMake Error at CMakeLists.txt:...
```

**ဖြေရှင်းချက်:**
```bash
# Build directory ရှင်းလင်းပြီး ပြန်လုပ်ခြင်း
rm -rf build
cmake -Bbuild -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=$PWD/install
```

---

## ❌ Runtime Errors

### Error 5: libpiper.so not found

```
error while loading shared libraries: libpiper.so
```

**ဖြေရှင်းချက်:**
```bash
export LD_LIBRARY_PATH=./install/lib
# သို့မဟုတ် absolute path သုံးခြင်း
export LD_LIBRARY_PATH=/absolute/path/to/install/lib
```

---

### Error 6: libonnxruntime.so not found

```
error while loading shared libraries: libonnxruntime.so
```

**ဖြေရှင်းချက်:**
```bash
# 1. Library ရှိမရှိ စစ်ဆေးခြင်း
ls -la ./install/lib/libonnxruntime.so

# 2. မရှိပါက ONNX Runtime ပြန် download ခြင်း
# (07-intermediate-onnx-runtime.md ကြည့်ပါ)

# 3. Architecture မှားနေခြင်း
file ./install/lib/libonnxruntime.so
# arm64 device တွင် arm64-v8a version သုံးပါ
```

---

### Error 7: espeak-ng-data not found

```
Error: ESPEAK_DATA_PATH not set
```

**ဖြေရှင်းချက်:**
```bash
# Option 1: espeak-ng install ခြင်း
apt install espeak-ng

# Option 2: Path သတ်မှတ်ခြင်း
export ESPEAK_DATA_PATH=./install/espeak-ng-data
```

---

### Error 8: Model not found

```
Error: Model load failed
```

**ဖြေရှင်းချက်:**
```bash
# 1. Model files ရှိမရှိ စစ်ဆေးခြင်း
ls -la ~/voices/*.onnx
ls -la ~/voices/*.onnx.json

# 2. PIPER_VOICE_PATH စစ်ဆေးခြင်း
echo $PIPER_VOICE_PATH

# 3. Model name မှန်မမှန် စစ်ဆေးခြင်း
# -m parameter တွင် .onnx extension မပါရပါ
```

---

### Error 9: No audio output / play command not found

```
bash: play: command not found
```

**ဖြေရှင်းချက်:**
```bash
pkg install sox
```

---

### Error 10: patchelf not found

```
bash: patchelf: command not found
```

**ဖြေရှင်းချက်:**
```bash
pkg install patchelf
```

---

## ❌ Performance Issues

### Issue: TTS နှေးခြင်း

**ဖြေရှင်းချက်များ:**

1. **x-low quality model သုံးခြင်း**
   ```bash
   ./piper -m en_US-lessac-x_low -- "text"
   ```

2. **RAM ရှင်းလင်းခြင်း**
   ```bash
   # Background apps များ ပိတ်ခြင်း
   ```

3. **Text ကို ခွဲခြားခြင်း**
   ```bash
   # စာပိုဒ်ရှည်ကြီးများကို ခွဲပြီး run ခြင်း
   echo "First sentence." | ./piper -m model --output-raw - | play ...
   echo "Second sentence." | ./piper -m model --output-raw - | play ...
   ```

---

### Issue: Memory error

```
Killed / Out of memory
```

**ဖြေရှင်းချက်:**
- x-low သို့မဟုတ် low quality model သုံးပါ
- အခြား apps များ ပိတ်ပါ
- Text ကို အပိုင်းခွဲပြီး process လုပ်ပါ

---

## 🔍 Debugging Tips

### Debug Mode

```bash
# Bash debug mode
bash -x ./tts.sh "Hello"

# Verbose output
export LD_DEBUG=libs
./piper -m model -- "text" 2>&1 | head -50
```

### System Information

```bash
# Architecture
uname -m

# Available memory
free -h

# Disk space
df -h

# Termux info
termux-info
```

### Library Dependencies စစ်ဆေးခြင်း

```bash
# ဘယ် libraries တွေ လိုအပ်သလဲ
readelf -d ./install/lib/libpiper.so | grep NEEDED

# ဘယ် libraries တွေ ရှာတွေ့သလဲ
LD_LIBRARY_PATH=./install/lib ldd ./piper
```

---

## 📋 Checklist

ပြဿနာ မတိုင်မီ စစ်ဆေးရန်:

- [ ] `pkg update && pkg upgrade` run ပြီးပြီလား?
- [ ] လိုအပ်သော packages အားလုံး install ပြီးပြီလား?
- [ ] `LD_LIBRARY_PATH` set ဖြစ်ပြီလား?
- [ ] `ESPEAK_DATA_PATH` set ဖြစ်ပြီလား?
- [ ] Model files (`.onnx` + `.onnx.json`) ရှိပြီလား?
- [ ] `PIPER_VOICE_PATH` set ဖြစ်ပြီလား?
- [ ] Architecture မှန်ပြီလား (arm64-v8a)?
- [ ] Storage space လုံလောက်ပြီလား?

---

## 🆘 Help ရယူခြင်း

### Community Resources

- **GitHub Issues:** [gyroing/piper-tts-for-termux/issues](https://github.com/gyroing/piper-tts-for-termux/issues)
- **Piper Documentation:** [OHF-Voice/piper1-gpl](https://github.com/OHF-Voice/piper1-gpl)
- **Termux Wiki:** [wiki.termux.com](https://wiki.termux.com)

### Error Report ပို့ရာတွင် ပါဝင်ရန်

1. Termux version (`termux-info`)
2. Android version
3. Architecture (`uname -m`)
4. Error message (အပြည့်အစုံ)
5. Run ခဲ့သော command
6. `ls -la ./install/lib/` output

---

## 📊 Quick Reference

| ပြဿနာ | ဖြေရှင်းချက် |
|--------|-----------|
| `command not found` | Package install ပါ |
| `library not found` | `LD_LIBRARY_PATH` set ပါ |
| `model not found` | `PIPER_VOICE_PATH` set ပါ |
| `no audio` | `sox` install ပါ |
| `slow` | x-low model သုံးပါ |
| `killed` | RAM ရှင်းပါ, text ခွဲပါ |

---

> 🎉 **ဂုဏ်ယူပါတယ်!** ဤ Learning Path အားလုံး ပြီးဆုံးပါပြီ။ Piper TTS ကို Termux တွင် build လုပ်ခြင်း၊ configure လုပ်ခြင်းနှင့် အသုံးပြုခြင်းတို့ကို ကျွမ်းကျင်စွာ လုပ်ဆောင်နိုင်ပါပြီ။
