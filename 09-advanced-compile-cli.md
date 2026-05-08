# 👷 CLI Application Compile ခြင်း — piper.cpp Build ခြင်း

---

## 🎯 CLI ဆိုတာ ဘာလဲ?

**CLI** (Command-Line Interface) သည် terminal မှ အသုံးပြုသော program ဖြစ်ပါသည်။ `libpiper.so` library ကို အသုံးပြု၍ text-to-speech run ပေးမည့် frontend program ဖြစ်ပါသည်။

---

## 📝 piper.cpp Source Code

`piper.cpp` file ကို `libpiper/` directory ထဲတွင် ဖန်တီးပါ:

```cpp
#include <fstream>
#include <iostream>
#include <sstream>
#include <string>
#include <cstring>
#include <cstdlib>

#include <piper.h>

int main(int argc, char *argv[]) {
    std::string model_name;
    std::string output_file = "output.raw";
    bool output_to_stdout = false;
    std::string input_text;

    // espeak data path ကို environment variable မှ ရယူခြင်း
    const char* espeak_path = std::getenv("ESPEAK_DATA_PATH");
    if (!espeak_path) {
        std::cerr << "Error: ESPEAK_DATA_PATH သတ်မှတ်မထားပါ\n";
        return 1;
    }

    // Command-line arguments များ စီမံခြင်း
    for (int i = 1; i < argc; ++i) {
        std::string arg = argv[i];
        if (arg == "-m" && i + 1 < argc) {
            model_name = argv[++i];
        } else if (arg == "-f" && i + 1 < argc) {
            output_file = argv[++i];
        } else if (arg == "--output-raw") {
            output_to_stdout = true;
        } else if (arg == "--" && i + 1 < argc) {
            input_text = argv[++i];
        }
    }

    // input_text မရှိပါက stdin မှ ဖတ်ခြင်း
    if (input_text.empty()) {
        std::ostringstream ss;
        std::string line;
        while (std::getline(std::cin, line)) {
            ss << line << "\n";
        }
        input_text = ss.str();
    }

    // Model path သတ်မှတ်ခြင်း
    std::string model_dir;
    const char* model_path_env = std::getenv("PIPER_VOICE_PATH");
    if (model_path_env) {
        model_dir = std::string(model_path_env) + "/";
    } else {
        model_dir = "./";
    }

    std::string onnx_path = model_dir + model_name + ".onnx";
    std::string json_path = model_dir + model_name + ".onnx.json";

    // Synthesizer ဖန်တီးခြင်း
    piper_synthesizer *synth = piper_create(
        onnx_path.c_str(), json_path.c_str(), espeak_path
    );
    if (!synth) {
        std::cerr << "Error: Model သို့မဟုတ် espeak-ng-data load မရပါ\n";
        return 1;
    }

    // Default options ရယူခြင်း
    piper_synthesize_options options = piper_default_synthesize_options(synth);

    // Output stream သတ်မှတ်ခြင်း
    std::ostream* out = nullptr;
    std::ofstream file_stream;
    if (output_to_stdout) {
        out = &std::cout;
        std::cout.sync_with_stdio(false);
    } else {
        file_stream.open(output_file, std::ios::binary);
        if (!file_stream) {
            std::cerr << "Error: Output file ဖွင့်မရပါ\n";
            piper_free(synth);
            return 1;
        }
        out = &file_stream;
    }

    // Text-to-Speech synthesis စတင်ခြင်း
    piper_synthesize_start(synth, input_text.c_str(), &options);

    piper_audio_chunk chunk;
    while (piper_synthesize_next(synth, &chunk) != PIPER_DONE) {
        out->write(
            reinterpret_cast<const char *>(chunk.samples),
            chunk.num_samples * sizeof(float)
        );
    }

    piper_free(synth);
    return 0;
}
```

---

## 🔍 Source Code ရှင်းလင်းချက်

### Header Files

| Header | အသုံးပြုပုံ |
|--------|-----------|
| `<fstream>` | File I/O operations |
| `<iostream>` | Console I/O (cin, cout) |
| `<sstream>` | String stream processing |
| `<piper.h>` | Piper TTS API declarations |

### Main Function Flow

```
main()
  │
  ├─ Environment variables ဖတ်ခြင်း (ESPEAK_DATA_PATH)
  ├─ Command-line args စီမံခြင်း (-m, -f, --output-raw)
  ├─ Input text ရယူခြင်း (args သို့မဟုတ် stdin)
  ├─ Model path သတ်မှတ်ခြင်း
  ├─ piper_create() — Synthesizer ဖန်တီးခြင်း
  ├─ piper_synthesize_start() — Synthesis စတင်ခြင်း
  ├─ piper_synthesize_next() loop — Audio chunks ထုတ်ခြင်း
  └─ piper_free() — Memory ရှင်းလင်းခြင်း
```

---

## ⚙️ Compile Command

```bash
g++ piper.cpp -I./install/include -L./install/lib -lpiper -o piper
```

### Flag ရှင်းလင်းချက်

| Flag | ရှင်းလင်းချက် |
|------|-------------|
| `g++` | C++ compiler |
| `piper.cpp` | Source file |
| `-I./install/include` | Header files directory (include path) |
| `-L./install/lib` | Library files directory (library path) |
| `-lpiper` | Link against libpiper.so |
| `-o piper` | Output binary name |

### Compiler Flags အကြောင်း

```
g++ piper.cpp -I./install/include -L./install/lib -lpiper -o piper
│              │                    │                  │         │
│              │                    │                  │         └─ Output name
│              │                    │                  └─ Link library
│              │                    └─ Library search path
│              └─ Include search path
└─ Compiler
```

---

## 🧪 Run ခြင်း

### Output File သို့ Write ခြင်း

```bash
export LD_LIBRARY_PATH=./install/lib
export ESPEAK_DATA_PATH=./install/espeak-ng-data
export PIPER_VOICE_PATH=./install

./piper -m en_US-lessac-medium -f output.raw -- "Hello World"
```

### Stdout သို့ Output (pipe to player)

```bash
echo "Hello World" |
  LD_LIBRARY_PATH=./install/lib \
  ESPEAK_DATA_PATH=./install/espeak-ng-data \
  PIPER_VOICE_PATH=./install \
  ./piper -m en_US-lessac-medium --output-raw - |
  play -q -r 22050 -c 1 -e float -b 32 -t raw -
```

---

## 📊 Audio Format

| Property | Value |
|----------|-------|
| **Format** | RAW (headerless) |
| **Sample Rate** | 22050 Hz |
| **Channels** | 1 (Mono) |
| **Bit Depth** | 32-bit float |
| **Byte Order** | Little-endian |

---

## 🔧 Build Errors ဖြေရှင်းခြင်း

| Error | ဖြေရှင်းချက် |
|-------|-----------|
| `piper.h not found` | `-I./install/include` path စစ်ပါ |
| `cannot find -lpiper` | `-L./install/lib` path စစ်ပါ |
| `libpiper.so not found at runtime` | `LD_LIBRARY_PATH` set ပါ |
| `undefined reference to piper_create` | `-lpiper` flag ပါမပါ စစ်ပါ |

---

> ⏭️ **နောက်အဆင့်:** [10 — Environment Variables](./10-advanced-env-variables.md)
