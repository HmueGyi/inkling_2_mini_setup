# $\color{#00c853}{\text{Inkling 2 Mini Context Size စမ်းသပ်ချက်}}$

ဒီစမ်းသပ်ချက်သည် [01_inkling_2_mini_local_server_setup.md](01_inkling_2_mini_local_server_setup.md) ပါ server command (`--ctx-size 131072`) ထက် ပိုကြီးသော context size များကို လက်ရှိစက် (`RTX 3060 12 GB VRAM` + `64 GB System RAM`, `llama-server` build `12649`) ပေါ်တွင် ကိုယ်တိုင် run ၍ တိုင်းတာထားသော ရလဒ်ဖြစ်သည်။

## $\color{red}{\text{အဖြေအကျဉ်းချုပ်}}$

`131072` (128K) ထက် ပိုများစွာ ရနိုင်ပါသည်-

1. **လက်ရှိ command အတိုင်း အခြား flag လုံးဝမပြောင်းလျှင်** `--ctx-size 368640` (**360K**) အထိ တည်ငြိမ်စွာ run နိုင်သည် (သို့သော် `131072` ကျော်ပါက GPU layer offload လျော့ကျပြီး generation နှုန်း `13.7 tok/s` မှ `4.2 tok/s` သို့ ကျသည်)။ `393216` (384K) တွင် prompt အရှည်ပို့ချိန် `CUDA out of memory` ဖြစ်သည်။
2. **KV cache quantization flags အနည်းငယ်ထည့်လျှင်** မြန်နှုန်းမကျသလောက်ဖြင့် `262144`–`294912` (**256K–288K**) အထိ သုံးနိုင်ပြီး၊ `524288` (**512K**) နှင့် model ၏ အမြင့်ဆုံး native limit ဖြစ်သော **`1048576` (1M tokens)** အထိ အပြည့် run နိုင်သည်။

## $\color{red}{\text{၁။ Model ၏ Context တည်ဆောက်ပုံ}}$

`Inkling-2-Mini-UD-Q4_K_XL.gguf` ၏ GGUF metadata နှင့် `llama-server` (`-lv 4`) log အရ-

- `inkling2_loop.context_length` (`n_ctx_train`) = **`1048576`** (1M tokens)။ `1048576` ထက် ပိုပေးလျှင် (ဥပမာ `1179648`) `llama-server` က slot context ကို `1048576` သို့ အလိုအလျောက် cap လုပ်သည်။
- Effective layer `48` ခုအနက် **Full Attention layer က `8` ခုသာ** ပါဝင်ပြီး ကျန် `40` ခုမှာ Sliding Window Attention (`sliding_window = 1024`) ဖြစ်သည်။
- ထို့ကြောင့် Full Attention KV cache သည် `f16` တွင် `131072` tokens လျှင် `4096 MiB` သာယူသည်။ `llama-server` ၏ default `--fit on` က MoE expert weights (`~15 GiB`) ကို `64 GB` System RAM ထဲထားပြီး ကျန် dense/attention layers နှင့် KV cache ကို `12 GB` VRAM နှင့် အလိုအလျောက် ချိန်ညှိပေးသည်။

## $\color{red}{\text{၂။ လက်ရှိ Command အတိုင်း Context တိုးစမ်းခြင်း}}$

လက်ရှိ command မှ `--ctx-size` တန်ဖိုးတစ်ခုတည်းကိုသာ ပြောင်း၍ စမ်းသပ်ချက် (`f16` KV cache, `--ubatch-size 256`, auto `n_parallel = 4`)-

| `--ctx-size` | GPU Layers (`--fit`) | Process VRAM | Host RAM (RSS) | Prompt (`11,260` tok) | Generation | အခြေအနေ |
|---|---|---|---|---|---|---|
| `131072` (128K) | `25/25` | `10,430 MiB` | `17.3 GiB` | `84.3 tok/s` | `13.7 tok/s` | အဆင်ပြေ (လက်ရှိ baseline) |
| `163840` (160K) | `13/25` | `9,814 MiB` | `19.6 GiB` | `~78 tok/s` | `10.8 tok/s` | အဆင်ပြေ (KV တစ်ဝက် CPU ရောက်) |
| `262144` (256K) | `1/25` | `8,614 MiB` | `26.1 GiB` | `73.7 tok/s` | `4.5 tok/s` | အဆင်ပြေ (Generation နှေးသွားသည်) |
| `327680` (320K) | `1/25` | `10,374 MiB` | `28.2 GiB` | `73.9 tok/s` | `4.4 tok/s` | အဆင်ပြေ |
| `368640` (360K) | `0/25` | `11,004 MiB` | `30.0 GiB` | `73.6 tok/s` | `4.2 tok/s` | Default flags ဖြင့် အမြင့်ဆုံး တည်ငြိမ်သည့်ပမာဏ |
| `393216` (384K) | `0/25` | `11,480 MiB` | `30.2 GiB` | Crash (`OOM`) | — | Server တက်သော်လည်း token `~4,108` အရောက်တွင် `CUDA out of memory` ဖြစ်သည် |
| `409600`+ (400K+) | `0/25` | — | — | — | — | Model အတင်မှာပင် `CUDA0 compute buffer` မဆံ့ဘဲ ပိတ်သွားသည် |

## $\color{red}{\text{၃။ KV Cache Quantization ဖြင့် 1M အထိ တိုးစမ်းခြင်း}}$

ဒီ `llama.cpp` build တွင် Flash Attention က `q8_0` နှင့် `q4_0` KV cache (`FA_QUANTS`) ကို တိုက်ရိုက်ပံ့ပိုးသည်။ `-ctk` / `-ctv` (KV cache type) နှင့် `-np 1` (`--parallel 1`၊ တစ်ဦးတည်းသုံးရန် slot 1 ခု) တွဲသုံးပြီး `11,260` tokens ရှည်သော passkey retrieval prompt ဖြင့် လက်တွေ့စမ်းသပ်ချက်-

| ရည်ရွယ်ချက် | `--ctx-size` | ထပ်တိုး Flags | GPU Layers | Process VRAM | Host RAM (RSS) | Prompt (`tok/s`) | Gen (`tok/s`) | Passkey စစ်ဆေးချက် |
|---|---|---|---|---|---|---|---|---|
| 256K (4 slots မူလအတိုင်း) | `262144` | `-ctk q8_0 -ctv q8_0` | `23/25`–`25/25` | `10,518 MiB` | `17.4 GiB` | `83.5` | `12.8` | မှန်ကန် |
| **288K Sweet Spot (1 slot)** | `294912` | `-ctk q8_0 -ctv q8_0 -np 1` | `23/25`–`25/25` | `10,496 MiB` | `17.4 GiB` | `85.4` | `13.0` | မှန်ကန် |
| 512K (`q8_0` KV) | `524288` | `-ctk q8_0 -ctv q8_0 -np 1` | `7/25` | `8,756 MiB` | `25.3 GiB` | `79.4` | `6.5` | မှန်ကန် |
| **512K (`q4_0` KV မြန်နှုန်းပိုကောင်း)** | `524288` | `-ctk q4_0 -ctv q4_0 -np 1` | `13/25` | `9,702 MiB` | `19.9 GiB` | `84.5` | `9.1` | မှန်ကန် |
| **1M Native Max (`q4_0` KV)** | `1048576` | `-ctk q4_0 -ctv q4_0 -np 1` | `0/25` | `10,980 MiB` | `27.9 GiB` | `77.3` | `6.0` | မှန်ကန် |
| **1M Native Max (VRAM ပိုချောင်ရန်)** | `1048576` | `-ctk q4_0 -ctv q4_0 -np 1 --no-mmproj-offload` | `0/25` | `10,270 MiB` | `28.5 GiB` | `77.3` | `6.0` | မှန်ကန် |
| 1M (`q8_0` KV + CPU Op) | `1048576` | `-ctk q8_0 -ctv q8_0 -np 1 --no-op-offload` | `7/25` | `4,826 MiB` | `37.9 GiB` | `16.8`* | `6.9` | မှန်ကန် |

*\*မှတ်ချက်: `--no-op-offload` သုံးလျှင် `1048576` (1M) ကို `q8_0` သို့မဟုတ် `f16` (`~50.8 GiB` RAM) ဖြင့်ပါ VRAM အနည်းငယ်သာသုံးပြီး run နိုင်သော်လည်း၊ prompt processing ကို CPU ဖြင့်တွက်သဖြင့် `~17–22 tok/s` သို့ နှေးသွားသည်။ (`4,060` tokens prompt ဖြင့် စမ်းသပ်ထားသည်။)*

## $\color{red}{\text{၄။ အသုံးပြုရန် အကြံပြု Commands}}$

### $\color{cyan}{\text{မြန်နှုန်းနှင့် အရည်အသွေး အကောင်းဆုံး 288K}}$

လက်ရှိ `131072` ၏ မြန်နှုန်း (`~85 tok/s` prompt, `~13 tok/s` generation) အတိုင်းနီးပါး ရပြီး context ၂ ဆကျော် (`294912`) သုံးလိုလျှင် (`q8_0` KV cache သည် အရည်အသွေး ဆုံးရှုံးမှု မရှိသလောက်နည်းသည်)-

```bash
cd "$HOME/tools/inkling-llama"
export LD_LIBRARY_PATH="$HOME/tools/inkling-llama/cuda13-libs/nvidia/cu13/lib"

./llama.cpp/llama-server \
  --model "$HOME/models/Inkling-2-Mini-GGUF/Inkling-2-Mini-UD-Q4_K_XL.gguf" \
  --mmproj "$HOME/models/Inkling-2-Mini-GGUF/mmproj-F16.gguf" \
  --ctx-size 294912 \
  --ubatch-size 256 \
  -ctk q8_0 -ctv q8_0 \
  --parallel 1 \
  --alias inkling-2-mini \
  --host 0.0.0.0 \
  --port 8081
```

*(တစ်ပြိုင်နက် request အများသုံးရန် slot 4 ခု လိုအပ်ပါက `--parallel 1` ကိုဖြုတ်ပြီး `--ctx-size 262144` ထားပါ။)*

### $\color{cyan}{\text{Context အလယ်အလတ် 512K}}$

Codebase အကြီးများအတွက် `524288` (512K) ကို မြန်နှုန်းသင့်တင့်စွာ (`~84.5 tok/s` prompt, `~9.1 tok/s` generation) သုံးလိုလျှင်-

```bash
cd "$HOME/tools/inkling-llama"
export LD_LIBRARY_PATH="$HOME/tools/inkling-llama/cuda13-libs/nvidia/cu13/lib"

./llama.cpp/llama-server \
  --model "$HOME/models/Inkling-2-Mini-GGUF/Inkling-2-Mini-UD-Q4_K_XL.gguf" \
  --mmproj "$HOME/models/Inkling-2-Mini-GGUF/mmproj-F16.gguf" \
  --ctx-size 524288 \
  --ubatch-size 256 \
  -ctk q4_0 -ctv q4_0 \
  --parallel 1 \
  --alias inkling-2-mini \
  --host 0.0.0.0 \
  --port 8081
```

### $\color{cyan}{\text{Model အမြင့်ဆုံး 1M Context}}$

Model ၏ အမြင့်ဆုံး `1048576` (1M tokens) အပြည့်ကို GPU prompt acceleration မပျက်ဘဲ တည်ငြိမ်စွာ သုံးလိုလျှင် (`--no-mmproj-offload` က vision encoder `~610 MiB` ကို CPU RAM တွင်ထားပေးသဖြင့် desktop/browser VRAM အတက်အကျကြောင့် OOM မဖြစ်အောင် ကာကွယ်ပေးသည်)-

```bash
cd "$HOME/tools/inkling-llama"
export LD_LIBRARY_PATH="$HOME/tools/inkling-llama/cuda13-libs/nvidia/cu13/lib"

./llama.cpp/llama-server \
  --model "$HOME/models/Inkling-2-Mini-GGUF/Inkling-2-Mini-UD-Q4_K_XL.gguf" \
  --mmproj "$HOME/models/Inkling-2-Mini-GGUF/mmproj-F16.gguf" \
  --ctx-size 1048576 \
  --ubatch-size 256 \
  -ctk q4_0 -ctv q4_0 \
  --parallel 1 \
  --no-mmproj-offload \
  --alias inkling-2-mini \
  --host 0.0.0.0 \
  --port 8081
```

## $\color{red}{\text{၅။ သတိပြုရန်အချက်များ}}$

- **Desktop VRAM အသုံးပြုမှု**: Browser သို့မဟုတ် GUI app အများဖွင့်ထားပါက free VRAM လျော့နည်းနိုင်သည်။ `1048576` (1M) run စဉ် `CUDA out of memory` ပြပါက `--no-mmproj-offload` ပါမပါ စစ်ပါ သို့မဟုတ် VRAM အသက်သာဆုံး `--no-op-offload` ကို တွဲသုံးပါ။
- **KV Quantization အရည်အသွေး**: `q8_0` သည် `f16` နှင့် အရည်အသွေး ကွာခြားချက် မရှိသလောက်နည်းပြီး နေ့စဉ်သုံးရန် အသင့်တော်ဆုံးဖြစ်သည်။ `q4_0` သည် memory ထက်ဝက်ထပ်သက်သာသော်လည်း အလွန်ရှည်သော context ထဲရှိ အသေးစိတ်ကိန်းဂဏန်းများတွင် တိကျမှုအနည်းငယ် လျော့နိုင်သည်။
- **လက်တွေ့ Token အရှည်နှင့် အမြန်နှုန်း**: `--ctx-size` အကြီးပေးထားသော်လည်း အမှန်တကယ် ပို့လိုက်သော prompt token များလာသည်နှင့်အမျှ (ဥပမာ 100K+ tokens) attention တွက်ချက်ချိန် ပိုကြာလာမည်ဖြစ်သည်။

## $\color{red}{\text{References}}$

- [01_inkling_2_mini_local_server_setup.md](01_inkling_2_mini_local_server_setup.md) — လက်ရှိ `llama-server` တည်ဆောက်ပုံနှင့် အခြေခံ command
- [desktop_specs.md](desktop_specs.md) — စမ်းသပ်သည့်စက်၏ CPU, GPU VRAM (`12 GB`) နှင့် RAM (`64 GB`) သတ်မှတ်ချက်များ
- [Thinking Machines Lab — Inkling 2 Mini Model Card](https://thinkingmachines.ai/model-card/inkling-2-mini/) — `1M` context length နှင့် hybrid attention အချက်အလက်
- [Unsloth — Inkling 2 Mini GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) — `Inkling-2-Mini-UD-Q4_K_XL.gguf` model ဖိုင်
