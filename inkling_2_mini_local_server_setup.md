# $\color{#00c853}{\text{Inkling 2 Mini Local Server တည်ဆောက်ခြင်း}}$

ဒီလမ်းညွှန်က Ubuntu 22.04 desktop ပေါ်မှာ Inkling 2 Mini ကို `llama.cpp` ဖြင့် local inference server အဖြစ် စတင်အသုံးပြုရန်ဖြစ်သည်။ Agent framework သို့မဟုတ် agent လုပ်ဆောင်ချက် မပါဝင်ပါ။

လက်ရှိစက်၏ specification ကို [desktop_specs.md](desktop_specs.md) တွင် မှတ်တမ်းတင်ထားသည်။ ဒီစက်မှာ RTX 3060 VRAM 12 GB နှင့် RAM 64 GB ရှိသဖြင့် 4-bit quantized model ကို RAM နှင့် GPU ကြားခွဲတင်ရန် စီစဉ်ထားသည်။ Model ကို GPU အပြည့်တင်မည်ဟု မယူဆပါနှင့်။

## $\color{red}{\text{၁။ ကြိုတင်စစ်ဆေးရန်}}$

စက်မှာ Ubuntu desktop ထဲဝင်ပြီး Terminal ကိုဖွင့်ပါ။ အောက်ပါ command များဖြင့် GPU driver၊ disk နေရာနှင့် CUDA toolkit ကိုစစ်ပါ။

```bash
nvidia-smi
df -h "$HOME"
nvcc --version
```

Model file `17.6 GB` ခန့်၊ vision projector `639 MB` ခန့်နှင့် runtime အတွက် နေရာလိုမည်ဖြစ်သောကြောင့် model သိမ်းမည့် disk တွင် အနည်းဆုံး `25 GB` လွတ်နေစေပါ။ `nvidia-smi` မှာပြသည့် CUDA version သည် driver ကပံ့ပိုးသော version ဖြစ်ပြီး CUDA toolkit တပ်ထားကြောင်း မဆိုလိုပါ။ `nvcc` မရှိပါက [NVIDIA CUDA Downloads](https://developer.nvidia.com/cuda-downloads) မှ Ubuntu 22.04 အတွက် CUDA 13 toolkit ကိုတပ်ပြီး `nvcc --version` ဖြင့် ပြန်စစ်ပါ။ ဒီလမ်းညွှန်တွင် GPU driver အသစ်တပ်ခြင်း မပါဝင်ပါ။

## $\color{red}{\text{၂။ llama.cpp CUDA build ရယူရန်}}$

Inkling 2 Mini အတွက် looped-layer နှင့် quantization support ပါသော `llama.cpp` build ကိုသုံးပါ။ အောက်ပါ pinned release သည် လမ်းညွှန်ရေးချိန်တွင် Unsloth ၏ Inkling guide ကညွှန်ပြထားသော Linux x64 build ဖြစ်သည်။ စက်၏ NVIDIA driver က CUDA 13.0 ကိုဖော်ပြထားသဖြင့် CUDA 13 portable archive ကိုရွေးထားသည်။

```bash
mkdir -p "$HOME/tools/inkling-llama"
cd "$HOME/tools/inkling-llama"
curl -L -o llama.tar.gz \
  https://github.com/unslothai/llama.cpp/releases/download/b12649-mix-c7059d6/app-b12649-mix-c7059d6-linux-x64-cuda13-portable.tar.gz
mkdir -p llama.cpp
tar -xzf llama.tar.gz -C llama.cpp
./llama.cpp/llama-server --version
```

`llama-server --version` အလုပ်မလုပ်လျှင် Unsloth ၏ release page နှင့် run guide တွင် အဲဒီ Ubuntu, CUDA နှင့် GPU အတွက် လက်ရှိညွှန်ကြားချက်ကို ပြန်စစ်ပါ။ Model runtime build နှင့် model GGUF ကိုက်ညီဖို့ လိုသည်။

## $\color{red}{\text{၃။ Hugging Face download tool တပ်ရန်}}$

Python virtual environment ထဲတွင် Hugging Face download CLI ကိုတပ်ပါ။

```bash
sudo apt update
sudo apt install -y python3-venv
python3 -m venv "$HOME/.venvs/inkling-download"
source "$HOME/.venvs/inkling-download/bin/activate"
python -m pip install --upgrade pip huggingface_hub
hf --help
```

## $\color{red}{\text{၄။ Quantized model နှင့် vision projector ဒေါင်းလုပ်လုပ်ရန်}}$

ဒီစက်အတွက် `UD-Q4_K_XL` ကိုရွေးထားသည်။ ဒီ quant သည် `17.6 GB` ခန့်ဖြစ်ပြီး Unsloth က quality နှင့် size ညှိနှိုင်းချက်ကောင်းသော အကြံပြု quant အဖြစ်ဖော်ပြထားသည်။ 12 GB VRAM ထဲကို အပြည့်မဆံ့နိုင်သဖြင့် အချို့ကို system RAM မှသုံးမည်။ ပထမစမ်းသပ်မှုတွင် speculative drafter ကိုမထည့်ဘဲ model နှင့် image projector ကိုသာယူပါ။

```bash
mkdir -p "$HOME/models/Inkling-2-Mini-GGUF"
hf download unsloth/Inkling-2-Mini-GGUF \
  Inkling-2-Mini-UD-Q4_K_XL.gguf \
  mmproj-F16.gguf \
  --local-dir "$HOME/models/Inkling-2-Mini-GGUF"
```

Download ပြီးလျှင် ဖိုင်အမည်နှင့်အရွယ်အစားကိုစစ်ပါ။

```bash
ls -lh "$HOME/models/Inkling-2-Mini-GGUF"
```

## $\color{red}{\text{၅။ Local server စတင်ရန်}}$

`--n-gpu-layers 8` နှင့် `--ctx-size 4096` ကို အစစမ်းတန်ဖိုးအဖြစ်သုံးပါ။ GPU layer 8 ခုကိုသာ VRAM သို့တင်ပြီး ကျန်တာကို system RAM/CPU ဖြင့်တွက်မည်။ လိုအပ်ပါက VRAM အသုံးပြုမှုကိုကြည့်ပြီး layer အရေအတွက်ကို ဖြည်းဖြည်းတိုးနိုင်သည်။

```bash
cd "$HOME/tools/inkling-llama"
./llama.cpp/llama-server \
  --model "$HOME/models/Inkling-2-Mini-GGUF/Inkling-2-Mini-UD-Q4_K_XL.gguf" \
  --mmproj "$HOME/models/Inkling-2-Mini-GGUF/mmproj-F16.gguf" \
  --n-gpu-layers 8 \
  --ctx-size 4096 \
  --alias inkling-2-mini \
  --host 127.0.0.1 \
  --port 8080
```

Terminal ကိုဖွင့်ထားပါ။ `--host 127.0.0.1` ကြောင့် server ကို ဒီ desktop မှသာရောက်နိုင်သည်။ Router သို့မဟုတ် public internet ပေါ် မဖွင့်ပါနှင့်။

### $\color{cyan}{\text{Memory မလုံလောက်ပါက}}$

- `CUDA out of memory` ဖြစ်လျှင် `--n-gpu-layers 8` ကို `4` သို့လျှော့ပါ။
- Server စတင်သော်လည်း VRAM အလွန်ပြည့်နေလျှင် `nvidia-smi` ဖြင့်ကြည့်ပြီး GPU layer ကို လျှော့ပါ။
- Model load မအောင်မြင်ပါက `--ctx-size 4096` ကို `2048` သို့ လျှော့ပြီး ပြန်စမ်းပါ။
- `--n-gpu-layers 0` သည် CPU-only mode ဖြစ်ပြီး inference နှေးနိုင်သည်။

## $\color{red}{\text{၆။ Server ကို စမ်းသပ်ရန်}}$

Server Terminal ကိုဖွင့်ထားစဉ် အခြား Terminal တစ်ခုဖွင့်ပြီး chat completion တောင်းပါ။

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "inkling-2-mini",
    "messages": [{"role": "user", "content": "မင်္ဂလာပါ။ တစ်ကြောင်းနဲ့ မိတ်ဆက်ပါ။"}],
    "max_tokens": 128
  }'
```

JSON response ထဲတွင် assistant ၏အဖြေပြန်လာလျှင် local API အလုပ်လုပ်နေသည်။ Browser ဖြင့် `http://127.0.0.1:8080` ကိုဖွင့်ပြီး built-in chat UI ကိုလည်း စမ်းနိုင်သည်။

Server ပိတ်ရန် server Terminal ထဲတွင် `Ctrl+C` နှိပ်ပါ။ နောက်တစ်ကြိမ်အသုံးပြုရန် အဆင့် ၅ မှစတင်ပါ။

## $\color{red}{\text{မှတ်ချက်}}$

`UD-Q4_K_XL` ကို 12 GB VRAM တစ်ခုတည်းထဲ အပြည့်မတင်နိုင်ပါ။ RAM offload ကြောင့် အလုပ်လုပ်နိုင်သော်လည်း speed သည် GPU-only run ထက်နိမ့်မည်။ Context length တိုးခြင်းက memory ထပ်သုံးသည်။ ဒီ setup သည် local inference server တစ်ခုသာဖြစ်ပြီး authentication, TLS, remote access, automatic startup နှင့် agent ချိတ်ဆက်မှုများကို မသတ်မှတ်ရသေးပါ။

## $\color{red}{\text{References}}$

- [Thinking Machines Lab — Inkling 2 Mini Model Card](https://thinkingmachines.ai/model-card/inkling-2-mini/) — official checkpoint အရွယ်အစားနှင့် GPU/VRAM အကြံပြုချက်။
- [Unsloth — Inkling 2 Mini Run Guide](https://unsloth.ai/docs/models/inkling-2-mini) — quant အရွယ်အစား၊ NVIDIA runtime, download နှင့် `llama-server` command။
- [Unsloth — Inkling 2 Mini GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) — GGUF, image projector ဖိုင်အမည်များနှင့် current `llama.cpp` support။
- [Unsloth llama.cpp release](https://github.com/unslothai/llama.cpp/releases/tag/b12649-mix-c7059d6) — pinned Linux CUDA prebuilt။
- [NVIDIA CUDA Downloads](https://developer.nvidia.com/cuda-downloads) — Ubuntu အတွက် CUDA toolkit။
- [desktop_specs.md](desktop_specs.md) — ဒီစက်၏ hardware specification မှတ်တမ်း။
