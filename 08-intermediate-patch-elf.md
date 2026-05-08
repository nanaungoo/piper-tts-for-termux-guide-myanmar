# 🩹 Patch ELF — Library Dependency Fix ခြင်း

---

## 🎯 patchelf ဘာကြောင့် လိုအပ်သလဲ?

Build လုပ်ထားသော `libpiper.so` သည် versioned library name ကို ရှာဖွေတတ်ပါသည်။ ဥပမာ `libonnxruntime.so.1` ဟု ရှာသော်လည်း ကျွန်ုပ်တို့ ထားရှိထားသည်မှာ `libonnxruntime.so` ဖြစ်ပါသည်။

ဤကွဲလွဲမှုကို **patchelf** ဖြင့် ပြင်ဆင်ပါသည်။

---

## 🔍 Step 1: Dependency စစ်ဆေးခြင်း

```bash
readelf -d ./install/lib/libpiper.so | grep onnx
```

### Output အမျိုမျိုး

**Case 1: ပြဿနာ ရှိပါက (versioned name)**
```
0x0000000000000001 (NEEDED) Shared library: [libonnxruntime.so.1]
```

**Case 2: ပြဿနာ မရှိပါက (unversioned name)**
```
0x0000000000000001 (NEEDED) Shared library: [libonnxruntime.so]
```

Case 2 ဖြစ်ပါက patchelf လိုအပ်မည် မဟုတ်ပါ။

---

## 🩹 Step 2: patchelf ဖြင့် Fix ခြင်း

### Case 1: libonnxruntime.so.1 → libonnxruntime.so

```bash
patchelf --replace-needed libonnxruntime.so.1 libonnxruntime.so install/lib/libpiper.so
```

### Command ရှင်းလင်းချက်

| Parameter | ရှင်းလင်းချက် |
|-----------|-------------|
| `--replace-needed` | NEEDED entry ပြောင်းလဲခြင်း |
| `libonnxruntime.so.1` | ရှိနေသော library name (အဟောင်း) |
| `libonnxruntime.so` | အသစ်ထားမည့် library name |
| `install/lib/libpiper.so` | ပြင်ဆင်မည့် binary file |

---

## 🔍 Step 3: Fix ပြီးကြောင်း အတည်ပြုခြင်း

```bash
readelf -d ./install/lib/libpiper.so | grep onnx
```

Output:
```
0x0000000000000001 (NEEDED) Shared library: [libonnxruntime.so]
```

`libonnxruntime.so` (version number မပါ) ပြပါက success ဖြစ်ပါသည်။

---

## 📚 ELF Binary Format အကြောင်း

### ELF ဆိုတာ ဘာလဲ?

**ELF** (Executable and Linkable Format) သည် Linux/Android ၏ binary file format ဖြစ်ပါသည်။

### ELF Dynamic Section

ELF binary တစ်ခုတွင် **dynamic section** ရှိပြီး:

- **NEEDED** — လိုအပ်သော shared libraries
- **RPATH** — Library search paths
- **SONAME** — Library ၏ canonical name

စသည်တို့ ပါဝင်ပါသည်။

### readelf Command

```bash
# Dynamic section အပြည့်အစုံ ကြည့်ခြင်း
readelf -d ./install/lib/libpiper.so

# Specific entry ရှာခြင်း
readelf -d ./install/lib/libpiper.so | grep NEEDED
readelf -d ./install/lib/libpiper.so | grep SONAME
readelf -d ./install/lib/libpiper.so | grep RPATH
```

---

## 🛠️ patchelf အခြား Commands များ

### RPATH သတ်မှတ်ခြင်း
```bash
patchelf --set-rpath '$ORIGIN' install/lib/libpiper.so
```
`$ORIGIN` သည် binary ရှိရာ directory ကို ဆိုလိုပါသည်။

### Interpreter ပြောင်းခြင်း
```bash
patchelf --set-interpreter /path/to/linker binary
```

### Current RPATH ကြည့်ခြင်း
```bash
patchelf --print-rpath install/lib/libpiper.so
```

---

## 📊 Library Resolution Order

```
Program Run → DT_RPATH → LD_LIBRARY_PATH → DT_RUNPATH → /etc/ld.so.cache → /lib → /usr/lib
```

1. **DT_RPATH** — ELF binary တွင် embedded ဖြစ်သော path
2. **LD_LIBRARY_PATH** — Environment variable
3. **DT_RUNPATH** — ELF binary တွင် embedded ဖြစ်သော path (RPATH နောက်ပိုင်း version)
4. **ldconfig cache** — System library cache
5. **Default paths** — `/lib`, `/usr/lib`

---

## ⚠️ မှတ်သားရန်

- patchelf သည် binary file ကို directly modify လုပ်ပါသည်
- Original file backup လုပ်ထားသင့်ပါသည်
- ARM64 binary ကို x86 ဖြင့် patch လုပ်၍ မရပါ

---

## ✅ Summary

```
readelf -d ... | grep onnx
        │
        ▼
  libonnxruntime.so.1? ──Yes──▶ patchelf --replace-needed
        │                        │
        No                       ▼
        │                  libonnxruntime.so
        ▼
    ပြီးပါပြီ ✅
```

---

> ⏭️ **နောက်အဆင့်:** [09 — CLI Compile](./09-advanced-compile-cli.md)
