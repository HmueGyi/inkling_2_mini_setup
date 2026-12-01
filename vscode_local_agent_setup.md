# $\color{#00c853}{\text{VS Code Local Code Agent ချိတ်ဆက်ခြင်း}}$

ဒီလမ်းညွှန်က VS Code ထဲရှိ `Cline` extension ကို `Inkling 2 Mini` local server နဲ့ချိတ်ပြီး project ဖိုင်များစစ်ဆေးခြင်း၊ ပြင်ဆင်ခြင်း၊ Linux command များကို အတည်ပြုပြီး run ခြင်းအတွက်ဖြစ်သည်။ Server က model ကိုပေးပြီး Cline က workspace tools ကိုစီမံသည်။

လက်ရှိ server တည်ဆောက်ပုံနှင့် hardware ကို [inkling_2_mini_local_server_setup.md](inkling_2_mini_local_server_setup.md) နှင့် [desktop_specs.md](desktop_specs.md) တွင်ကြည့်ပါ။

## $\color{red}{\text{၁။ ကြိုတင်လိုအပ်ချက်}}$

- Inkling 2 Mini server ကို run လို့ရပြီး `http://127.0.0.1:8080` မှာဖွင့်ထားရမည်။
- VS Code ကိုသုံးမည့်စက်ပေါ်မှာ project folder ကိုဖွင့်ထားရမည်။
- Server ကို တစ်စက်တည်းမှာ run လျှင် `127.0.0.1` ကိုသုံးပါ။ Network ပေါ် `0.0.0.0` နဲ့ဖွင့်ရန် မလိုပါ။

## $\color{red}{\text{၂။ Tool calling အတွက် server ပြင်ဆင်ရန်}}$

`llama.cpp` တွင် OpenAI-style tool calling အလုပ်လုပ်ရန် `--jinja` လိုအပ်သည်။ လက်ရှိ server ကို `Ctrl+C` ဖြင့်ရပ်ပြီး setup guide ၏ server command ကို ပြန်စတင်ရာတွင် `--jinja` ထည့်ပါ။ Cline ၏ system instructions အတွက် လက်ရှိ `--ctx-size 4096` ကို `16384` သို့တိုးပြီး Cline setting နဲ့တူညီအောင်ထားပါ။

```bash
cd "$HOME/tools/inkling-llama"
export LD_LIBRARY_PATH="$HOME/tools/inkling-llama/cuda13-libs/nvidia/cu13/lib"
./llama.cpp/llama-server \
  --model "$HOME/models/Inkling-2-Mini-GGUF/Inkling-2-Mini-UD-Q4_K_XL.gguf" \
  --mmproj "$HOME/models/Inkling-2-Mini-GGUF/mmproj-F16.gguf" \
  --n-gpu-layers 8 --ctx-size 16384 \
  --alias inkling-2-mini --host 127.0.0.1 --port 8080 \
  --jinja
```

Model load မအောင်မြင်လျှင် `--n-gpu-layers 8` ကို `4` သို့လျှော့ပါ။ VRAM အသုံးပြုမှုကို `nvidia-smi` ဖြင့်ကြည့်ပါ။ Context setting ကို Cline မှာလည်း `16384` ထားပါ။ Tool call ပြန်မလာလျှင် server log ထဲရှိ chat template အချက်အလက်ကိုစစ်ပါ။ `--jinja` က tool call format ကိုဖွင့်ပေးသော်လည်း model response မှန်ကန်မှုကို အာမမခံပါ။

Server တက်လာပြီးနောက် Terminal အသစ်တွင် model alias ကိုစစ်ပါ။

```bash
curl http://127.0.0.1:8080/v1/models
```

## $\color{red}{\text{၃။ VS Code ထဲ Cline တပ်ရန်}}$

1. VS Code ရှိ Extensions ကိုဖွင့်ပါ (`Ctrl+Shift+X`)။
2. `Cline` ကိုရှာပြီး official extension ကိုတပ်ပါ။
3. VS Code ကို ပြန်ဖွင့်ရန် prompt ပေါ်လာလျှင် reload လုပ်ပါ။
4. Cline icon ကိုရွေးပြီး Settings ကိုဖွင့်ပါ။

## $\color{red}{\text{၄။ Local API ချိတ်ရန်}}$

Cline Settings ထဲတွင် အောက်ပါအတိုင်းထားပါ။

| Setting | တန်ဖိုး |
|---|---|
| API Provider | `OpenAI Compatible` |
| Base URL | `http://127.0.0.1:8080/v1` |
| API Key | Server မှာ key မသတ်မှတ်ထားလျှင် `local` ကဲ့သို့ placeholder; server key သတ်မှတ်ထားလျှင် အဲဒီ key |
| Model ID | `inkling-2-mini` |
| Context Window | `16384` |
| Max Output Tokens | `2048` မှစပါ |

`Verify` ရှိလျှင်နှိပ်ပါ။ မရှိလျှင် Cline မှာ စာတိုတစ်ခုမေးပြီး server Terminal log နဲ့တုံ့ပြန်မှုကိုကြည့်ပါ။ Cline က `/v1/chat/completions` ကိုခေါ်ပြီး server က `--alias inkling-2-mini` အမည်ကိုအသုံးပြုသည်။

## $\color{red}{\text{၅။ VS Code workspace နဲ့ အသုံးပြုရန်}}$

VS Code မှာ ပြင်မည့် project folder ကိုဖွင့်ပါ။ Cline task အသစ်ထဲတွင် အရင်ဆုံး စစ်ဆေးခိုင်းပြီး၊ သေးငယ်သောပြင်ဆင်ချက်တစ်ခုနဲ့ စမ်းပါ။ ဥပမာ:

> ဒီ workspace ကိုစစ်ပါ။ ပြဿနာတစ်ခုတွေ့ရင် အကြောင်းရင်းနဲ့ ပြင်ဆင်မည့်ဖိုင်များကို အရင်ပြောပါ။ File edit နဲ့ terminal command မလုပ်ခင် ကျွန်တော့်ခွင့်ပြုချက်ကို စောင့်ပါ။

Cline က ဖိုင်ဖတ်ခြင်း၊ ပြင်ဆင်ခြင်းနှင့် terminal command အတွက် tools ကိုပေးသည်။ Model က tool call တောင်းဆိုပြီး Cline က အဲဒီ call ကို လုပ်ဆောင်ပေးခြင်းဖြစ်သည်။ `llama-server` ကိုယ်တိုင် project ထဲ command များ run မလုပ်ပါ။

VS Code ကို server ရှိတဲ့ Linux desktop ပေါ်မှာမဟုတ်ဘဲ အခြားစက်မှာဖွင့်ထားလျှင် နည်းလမ်းနှစ်ခုရှိသည်။ Remote-SSH workspace ကိုဖွင့်ပြီး Cline ကို SSH host ပေါ် install လုပ်ပါ၊ သို့မဟုတ် client ကနေ SSH port forward အသုံးပြုပြီး `127.0.0.1:8080` ကိုချိတ်ပါ။ Server ကို public network ပေါ် မဖွင့်ပါနှင့်။

## $\color{red}{\text{၆။ Command နဲ့ edit ခွင့်ပြုချက်}}$

- Cline ရဲ့ Auto-approve ကိုပိတ်ထားပါ။ File edit နဲ့ terminal command တစ်ခုချင်းကိုဖတ်ပြီးမှ အတည်ပြုပါ။
- ပထမဆုံး task များတွင် `sudo`, ဖိုင်ဖျက်ခြင်း၊ dependency install လုပ်ခြင်းနှင့် deployment command များကို ကိုယ်တိုင်မစစ်ဘဲ ခွင့်မပြုပါနှင့်။
- မစခင် `git status --short` နဲ့ လက်ရှိပြင်ဆင်ချက်များကိုစစ်ပါ။ အရေးကြီးတဲ့ project ဆိုရင် commit သို့မဟုတ် backup ရှိအောင်လုပ်ပါ။
- Cline ကို လိုအပ်တဲ့ project folder တစ်ခုတည်းမှာပဲ အလုပ်လုပ်ခိုင်းပါ။ `.env`, SSH keys နှင့် password ဖိုင်များကို workspace/context ထဲ မထည့်ပါနှင့်။

## $\color{red}{\text{၇။ Codex ပုံစံ VS Code extension လုပ်နိုင်မှု}}$

လုပ်နိုင်သည်။ ဒီလမ်းညွှန်မှာ သုံးထားတဲ့ `Cline` ကိုယ်တိုင်က VS Code extension ဖြစ်ပြီး `Inkling 2 Mini` local server ကို agent အဖြစ်သုံးနိုင်သည်။ Codex လို chat panel၊ workspace ဖိုင်များဖတ်/ပြင်ခြင်း၊ terminal command တောင်းဆိုခြင်းနဲ့ ပြင်ဆင်ချက်စစ်ဆေးခြင်းတို့ကို extension က ဆောင်ရွက်ပေးသည်။

ရွေးချယ်စရာများ:

| နည်းလမ်း | အသုံးပြုမှု |
|---|---|
| လက်ရှိ `Cline` | အပို extension မရေးဘဲ ဒီဖိုင်ရဲ့ အထက်ပါအဆင့်များအတိုင်း local model နဲ့ စတင်သုံးရန်။ |
| VS Code `Custom Endpoint` | VS Code ရဲ့ language model ချိတ်ဆက်မှုမှတစ်ဆင့် local `Chat Completions` endpoint ကိုသုံးရန်။ Agent အသုံးပြုဖို့ model က tool calling ကို ပံ့ပိုးရမည်၊ သုံးမည့် agent harness ကလည်း အဲဒီ model ချိတ်ဆက်နည်းကို ပံ့ပိုးရမည်။ |
| ကိုယ်ပိုင် VS Code extension | ကိုယ့်လိုအပ်ချက်နဲ့ကိုက်တဲ့ Codex ပုံစံ UI၊ project tools၊ diff ပြသမှုနဲ့ command အတည်ပြုမှုတို့ကို `TypeScript` နဲ့ တည်ဆောက်ရန်။ Extension က `llama-server` API ကိုခေါ်ပြီး ဖိုင်/terminal tools တွေကို ကိုယ်တိုင်ချိတ်ဆက်ပေးရမည်။ |

ကိုယ်ပိုင် extension တည်ဆောက်မည်ဆိုလျှင် အရင်ဆုံး chat နဲ့ ဖိုင်ဖတ်/search လုပ်နိုင်တဲ့ အခြေခံပုံစံကိုလုပ်ပါ။ နောက်မှ patch/diff ပြသခြင်း၊ ဖိုင်ပြင်ဆင်ခြင်း၊ terminal command အတွက် တစ်ကြိမ်ချင်း အတည်ပြုခိုင်းခြင်းတို့ကို ထည့်ပါ။ Model က tool call တောင်းဆိုတာနဲ့ command ကို အလိုအလျောက်ယုံပြီး မလုပ်ပါနှင့်။

OpenAI ရဲ့ Codex IDE extension ကို VS Code ထဲသုံးနိုင်သည်။ သို့သော် OpenAI ရဲ့ нийтэд зориулсан ညွှန်ကြားချက်များတွင် ဒီ `llama-server` `Inkling 2 Mini` endpoint ကို Codex extension ထဲ provider အဖြစ် တိုက်ရိုက်ထည့်နိုင်ကြောင်း မအတည်ပြုထားပါ။ ဒါကြောင့် local Inkling အတွက် ဒီစာမျက်နှာက `Cline` သို့မဟုတ် VS Code `Custom Endpoint` လမ်းကို သုံးရန် အကြံပြုသည်။

## $\color{red}{\text{မှတ်ချက်}}$

RTX 3060 ၏ VRAM သည် `12 GB` ဖြစ်ပြီး Q4 model ကို system RAM သို့ offload လုပ်ထားသောကြောင့် response နှေးနိုင်သည်။ Agent prompt နှင့် tool output များက context ကို မြန်မြန်ပြည့်စေနိုင်သည်။ Context ကို `16384` ထားသော်လည်း model ၏ tool calling တိကျမှု၊ edit အရည်အသွေးနှင့် Linux command မှန်ကန်မှုကို အမြဲစစ်ဆေးပါ။

## $\color{red}{\text{References}}$

- [Cline — OpenAI Compatible provider](https://docs.cline.bot/provider-config/openai-compatible) — local OpenAI-compatible endpoint ချိတ်နည်း။
- [Cline — VS Code IDE usage](https://docs.cline.bot/usage/ide) — ဖိုင်ပြင်ဆင်မှုနှင့် terminal command approval။
- [llama.cpp — Function calling](https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md) — `--jinja` နှင့် tool-call format။
- [Thinking Machines Lab — Inkling 2 Mini Model Card](https://thinkingmachines.ai/model-card/inkling-2-mini/) — model ၏ agentic နှင့် tool-use ရည်ရွယ်ချက်။
- [VS Code — Add model providers and local models](https://code.visualstudio.com/docs/agent-customization/model-providers) — custom endpoint၊ local model နှင့် tool-calling လိုအပ်ချက်များ။
- [OpenAI — Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan) — Codex ကို IDE ထဲအသုံးပြုနိုင်သည့်အချက်အလက်။
- [inkling_2_mini_local_server_setup.md](inkling_2_mini_local_server_setup.md) — လက်ရှိ local server setup။
