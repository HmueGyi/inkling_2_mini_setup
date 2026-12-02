# $\color{#00c853}{\text{Inkling 2 Mini နှင့် Pi Coding Agent (VS Code) ချိတ်ဆက်ခြင်း}}$

ဒီလမ်းညွှန်သည် `Inkling 2 Mini` local `llama-server` (`port 8081`, `288K` context) ကို `Pi Coding Agent` (`pi`) နှင့် ချိတ်ဆက်ပြီး developer များအတွက် local coding agent အဖြစ် Terminal နှင့် VS Code extension နှစ်မျိုးလုံးတွင် အသုံးပြုနိုင်ရန် ပြင်ဆင်နည်းဖြစ်သည်။

Server က local GPU/RAM ပေါ်တွင် model inference နှင့် tool call ထုတ်ပေးခြင်းကို လုပ်ဆောင်ပြီး၊ `pi` က workspace ဖိုင်ဖတ်ခြင်း (`read`)၊ ပြင်ဆင်ခြင်း (`edit`, `write`) နှင့် command run ခြင်း (`bash`) တို့ကို ဆောင်ရွက်ပေးသည်။ Server တည်ဆောက်ပုံနှင့် context စမ်းသပ်ချက်များကို [01_inkling_2_mini_local_server_setup.md](01_inkling_2_mini_local_server_setup.md)၊ [To_Learn/01_inkling_2_mini_context_size_test.md](To_Learn/01_inkling_2_mini_context_size_test.md) နှင့် [desktop_specs.md](desktop_specs.md) တို့တွင် ကြည့်ပါ။

## $\color{red}{\text{၁။ Local llama-server စတင်ရန်}}$

Terminal တစ်ခုတွင် `294912` (`288K`) context ဖြင့် local server ကို စတင်ပါ-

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

- လက်ရှိ `llama.cpp` build (`b12649`) တွင် Jinja chat template၊ OpenAI tool-call parsing နှင့် reasoning preservation ပါဝင်ပြီးဖြစ်၍ နောက်ထပ် flag ထပ်ထည့်ရန် မလိုပါ။
- တစ်စက်တည်းတွင်သာ သုံးမည်ဆိုပါက လုံခြုံရေးအတွက် `--host 127.0.0.1` ပြောင်းသုံးပါ။ LAN ပေါ်ရှိ အခြား developer စက်များပါ ချိတ်မည်ဆိုပါက `--host 0.0.0.0` နှင့်အတူ `--api-key <YOUR_SECRET_KEY>` တွဲသုံးပါ။

Server အဆင်သင့်ဖြစ်ကြောင်း Terminal အသစ်မှ စစ်ပါ-

```bash
curl http://127.0.0.1:8081/health
curl http://127.0.0.1:8081/v1/models
```

## $\color{red}{\text{၂။ Pi Coding Agent တပ်ဆင်ရန်}}$

Package: `@earendil-works/pi-coding-agent` (`pi` CLI)

လက်ရှိစက်တွင် `pi` ရှိမရှိ အရင်စစ်ပါ-

```bash
pi --version
```

မရှိသေးပါက official installer ဖြင့် တပ်ဆင်ပါ (Node runtime နှင့် dependency များကို သီးခြား pin လုပ်ပေးပြီး `pi update` ဖြင့် အလွယ်တကူ update လုပ်နိုင်သည်)-

```bash
curl -fsSL https://pi.dev/install.sh | sh
pi --version
```

- `~/.local/bin` သည် `PATH` ထဲတွင် ပါဝင်ရမည် (`which pi` ဖြင့် စစ်ပါ)။
- `npm` ဖြင့် သွင်းလိုပါက Node.js `22.19+` လိုအပ်ပြီး `npm install -g --ignore-scripts @earendil-works/pi-coding-agent` ကို သုံးပါ (`@mariozechner/pi-coding-agent` အဟောင်းသည် deprecated ဖြစ်သွားပြီဖြစ်သည်)။

## $\color{red}{\text{၃။ Pi နှင့် Local Server ချိတ်ဆက်ရန်}}$

Configuration ဖိုင်များ: `~/.pi/agent/models.json` နှင့် `~/.pi/agent/settings.json`

> **မှတ်ချက်**: Pi ၏ built-in `/login llama.cpp` command သည် router mode (`--models-dir` ဖြင့် `--model` မပါဘဲ run သော mode) အတွက်သာ ဖြစ်သည်။ အထက်ပါ single-model `llama-server` (`port 8081`) ကို OpenAI-compatible provider အဖြစ် `models.json` ဖြင့် ချိတ်ဆက်ရမည်။

### $\color{cyan}{\text{Model Configuration သတ်မှတ်ရန်}}$

`~/.pi/agent/models.json` ဖိုင်ကို အောက်ပါအတိုင်း တည်ဆောက်ပါ-

```bash
mkdir -p "$HOME/.pi/agent"
cat > "$HOME/.pi/agent/models.json" <<'EOF'
{
  "$schema": "https://pi.dev/schemas/models.schema.json",
  "providers": {
    "inkling-local": {
      "name": "Inkling Local (llama-server)",
      "baseUrl": "http://127.0.0.1:8081/v1",
      "api": "openai-completions",
      "apiKey": "local",
      "models": [
        {
          "id": "inkling-2-mini",
          "name": "Inkling 2 Mini (288K Local)",
          "reasoning": true,
          "input": ["text", "image"],
          "contextWindow": 294912,
          "maxTokens": 16384,
          "thinkingLevelMap": {
            "off": "none",
            "minimal": "minimal",
            "low": "low",
            "medium": "medium",
            "high": "high",
            "xhigh": "xhigh",
            "max": "max"
          },
          "compat": {
            "supportsDeveloperRole": false,
            "thinkingFormat": "chat-template",
            "chatTemplateKwargs": {
              "reasoning_effort": {
                "$var": "thinking.effort",
                "omitWhenOff": false
              }
            }
          },
          "cost": {
            "input": 0,
            "output": 0,
            "cacheRead": 0,
            "cacheWrite": 0
          }
        }
      ]
    }
  }
}
EOF
```

အဓိက setting ရှင်းလင်းချက်-

| Field | တန်ဖိုး / အဓိပ္ပာယ် |
|---|---|
| `baseUrl` | တစ်စက်တည်းဆိုလျှင် `http://127.0.0.1:8081/v1`၊ LAN အခြားစက်မှ ချိတ်လျှင် `http://<SERVER_IP>:8081/v1` |
| `apiKey` | Server မှာ key မပါလျှင် `"local"` ကဲ့သို့ placeholder တစ်ခုခု ထည့်ထားမှ Pi က model ကို အသုံးပြုခွင့်ဖွင့်ပေးသည် (`--api-key` ခံထားလျှင် ထို key သို့မဟုတ် `"$INKLING_API_KEY"` ထည့်ပါ) |
| `id` | `llama-server` ၏ `--alias inkling-2-mini` နှင့် တူညီရမည် |
| `input` | `["text", "image"]` — `mmproj-F16.gguf` တင်ထားသဖြင့် ကုဒ်အပြင် ပုံ/screenshot (`@screen.png`) များပါ ပို့နိုင်သည် |
| `contextWindow` | Server ၏ `--ctx-size 294912` နှင့် တူရမည် (Pi ၏ auto-compaction တွက်ချက်မှု မှန်ကန်စေရန်) |
| `compat` / `thinkingLevelMap` | `Inkling 2 Mini` chat template သည် `developer` role လက်မခံသဖြင့် `system` role သာပို့စေပြီး၊ Pi ၏ `/thinking` level များကို model ၏ `reasoning_effort` (`0.0`–`0.99`) သို့ တိုက်ရိုက်ချိတ်ပေးသည် |

### $\color{cyan}{\text{Default Settings သတ်မှတ်ရန်}}$

`pi` စဖွင့်တိုင်း `inkling-2-mini` ကို အလိုအလျောက်ရွေးပြီး search tools (`grep`, `find`, `ls`) ပါ တစ်ပါတည်းပွင့်နေစေရန် `~/.pi/agent/settings.json` တွင် သတ်မှတ်နိုင်သည်-

```bash
cat > "$HOME/.pi/agent/settings.json" <<'EOF'
{
  "$schema": "https://pi.dev/schemas/settings.schema.json",
  "defaultProvider": "inkling-local",
  "defaultModel": "inkling-2-mini",
  "defaultThinkingLevel": "medium",
  "defaultTools": ["+grep", "+find", "+ls"]
}
EOF
```

*(ရှိပြီးသား `settings.json` ရှိပါက အပေါ်မှ ထပ်မရေးဘဲ လိုအပ်သော keys များကိုသာ ပေါင်းထည့်ပါ။)*

## $\color{red}{\text{၄။ Terminal မှ စမ်းသပ်အသုံးပြုရန်}}$

၁။ Model ကို Pi က သိမသိ စစ်ပါ-

```bash
pi --list-models
```

၂။ Project folder ထဲတွင် tool calling အလုပ်လုပ်ပုံကို one-shot command ဖြင့် စမ်းပါ-

```bash
cd /home/mr_robot/Desktop/Git/inkling_2_mini_setup
pi -p "Use the read tool to inspect README.md and summarize it."
```

၃။ Interactive TUI agent အဖြစ် သုံးရန်-

```bash
pi
```

`pi` အတွင်း အသုံးဝင်သော slash commands-

- `/model` — `models.json` ကို reload လုပ်ပြီး model ရွေးရန် (`Ctrl+S` ဖြင့် default သိမ်းနိုင်သည်)
- `/thinking` — မေးခွန်းအလိုက် စဉ်းစားမှုအဆင့် (`off`, `low`, `medium`, `high`, `xhigh`, `max`) ပြောင်းရန် (မြန်မြန်ဖြေစေလိုလျှင် `low` သုံးပါ)
- `/tree` နှင့် `/fork` — conversation အကိုင်းအခက်ခွဲ၍ စမ်းသပ်ရန်
- `/compact` — context ရှည်လာချိန် အကျဉ်းချုပ်ရန်

## $\color{red}{\text{၅။ VS Code Extension များဖြင့် ချိတ်ဆက်ရန်}}$

`~/.pi/agent/models.json` ပြင်ဆင်ပြီးပါက VS Code ထဲတွင် developer အသုံးပြုမှုပုံစံအလိုက် extension **၂ မျိုး** ရွေးချယ်သုံးနိုင်သည်။ နှစ်မျိုးလုံးက စက်ပေါ်ရှိ `pi` CLI နှင့် `inkling-2-mini` config ကို တိုက်ရိုက်ပြန်သုံးသည်။

### $\color{cyan}{\text{နည်းလမ်း ၁ - Pi Coding Agent Bridge Extension}}$

Extension ID: `pi0.pi-vscode` (ပေါ့ပါးပြီး VS Code LSP / Diagnostics နှင့် တိုက်ရိုက်ချိတ်လိုသူများအတွက် အကြံပြုသည်)

**ပါဝင်သော လုပ်ဆောင်ချက်များ**-
- Editor ဘေးတွင် Pi TUI terminal ကို တိုက်ရိုက်ဖွင့်ပေးပြီး status bar တွင် `PI` ခလုတ် ထည့်ပေးသည်။
- **Live VS Code Bridge** ပါဝင်သဖြင့် `Inkling 2 Mini` agent က လက်ရှိဖွင့်ထားသောဖိုင်၊ select လုပ်ထားသော code၊ LSP diagnostics/errors (`vscode_get_diagnostics`)၊ go-to-definition / references (`vscode_get_references`) နှင့် safe buffer edits (`vscode_apply_workspace_edit`) တို့ကို အလိုအလျောက် လှမ်းသုံးနိုင်သည်။
- VS Code Chat panel ထဲတွင်လည်း `@pi` ဟု ခေါ်သုံးနိုင်သည်။

**တပ်ဆင်နည်း**-

```bash
code --install-extension pi0.pi-vscode
```

(သို့မဟုတ် VS Code Extensions `Ctrl+Shift+X` တွင် `pi0.pi-vscode` ဟု ရှာ၍ Install လုပ်ပါ။)

**အသုံးပြုပုံ**-
- `~/.local/bin/pi` ကို အလိုအလျောက် ရှာဖွေပေးသည် (မတွေ့ပါက VS Code Settings တွင် `"pi-vscode.path": "/home/mr_robot/.local/bin/pi"` ထည့်ပါ)။
- `Ctrl+Alt+3` (`Pi: Open`) ဖြင့် Pi panel ဖွင့်ပါ။
- Editor ထဲမှ ကုဒ်ကို select လုပ်ပြီး Command Palette (`Ctrl+Shift+P`) မှ `Pi: Send Selection` သို့မဟုတ် editor title bar ရှိ `Pi: Open with File` ဖြင့် context ပို့နိုင်သည်။

### $\color{cyan}{\text{နည်းလမ်း ၂ - Graphical Sidebar UI Extension}}$

Extension IDs: `yesho.pi-coding-agent-vscode` (Pi Coding Agent UI) သို့မဟုတ် `frostime.frostpi` (FrostPi)

Terminal TUI အစား Codex / Cline ပုံစံ Activity Bar sidebar chat GUI၊ `@` file chips၊ visual diff၊ Mermaid/KaTeX rendering နှင့် **tool permission confirmation (`ask` mode)** လိုချင်သော developer များအတွက် သင့်တော်သည်။

**တပ်ဆင်နည်း (`Pi Coding Agent UI` ဥပမာ)**-

```bash
code --install-extension yesho.pi-coding-agent-vscode
```

VS Code Settings (`Ctrl+,` သို့မဟုတ် `settings.json`) တွင် အောက်ပါအတိုင်း ချိန်ညှိပါ-

```json
{
  "piAgent.pi.executable": "/home/mr_robot/.local/bin/pi",
  "piAgent.agent.permissionMode": "ask"
}
```

- Activity Bar ပေါ်ရှိ **Pi** icon ကိုနှိပ်ပြီး workspace ကို Trust ပေးကာ model picker မှ `Inkling 2 Mini (288K Local)` ကို ရွေးသုံးနိုင်သည်။
- *(အကယ်၍ upstream `frostime.frostpi` ကို သုံးပါက သူသည် default အနေဖြင့် `omp` binary ကို ရှာတတ်သဖြင့် Settings တွင် `"frostpi.pi.executable": "/home/mr_robot/.local/bin/pi"` ကို မဖြစ်မနေ သတ်မှတ်ပေးပါ။ `@` file search မြန်စေရန် `sudo apt install -y fd-find ripgrep` သွင်းထားနိုင်သည်။)*

## $\color{red}{\text{၆။ Developer များအတွက် လုံခြုံရေးနှင့် အကြံပြုချက်များ}}$

- **Tool Permission သတိပြုရန်**: Terminal `pi` (နှင့် `pi0.pi-vscode`) သည် မူရင်းဒီဇိုင်းအရ `bash`, `edit`, `write` tool များကို confirmation မမေးဘဲ လက်ရှိ user permission ဖြင့် တိုက်ရိုက် run သည်။
  - ကုဒ်စစ်ဆေးရုံ / ရှင်းလင်းချက်မေးရုံသာ သုံးလိုလျှင် read-only mode ဖြင့် ဖွင့်ပါ-
    ```bash
    pi --tools read,grep,find,ls
    ```
  - Edit နှင့် command တစ်ခုချင်း အတည်ပြုပြီးမှ run လိုလျှင် `yesho.pi-coding-agent-vscode` ၏ `"piAgent.agent.permissionMode": "ask"` ကို သုံးပါ၊ သို့မဟုတ် မစမီ `git status` / branch ခွဲထားပါ။
  - `.env`၊ SSH keys နှင့် production secret ဖိုင်များရှိသော folder များတွင် သတိထားသုံးပါ။
- **Multi-turn Agent မြန်နှုန်း**: Server တွင် `--parallel 1` ပေးထားသဖြင့် `pi` က tool အဆင့်ဆင့် (`read` → `bash` → `edit`) ခေါ်သည့်အခါ ရှေ့ prompt prefix (`~99%`) ကို `llama-server` KV cache က အလိုအလျောက် ပြန်သုံးပေးပြီး နောက်ဆက်တွဲ step များတွင် prompt eval သည် `~1s` အောက်သာ ကြာသည်။
- **VRAM ချိန်ညှိမှု**: VS Code၊ Browser နှင့် အခြား GPU app များ တစ်ပြိုင်နက်ဖွင့်ထား၍ `294912` တွင် VRAM မလောက်ပါက `llama-server` command တွင် `--no-mmproj-offload` ထပ်ထည့်ပါ (သို့မဟုတ် `--ctx-size 262144` သို့ လျှော့ပြီး `models.json` ရှိ `contextWindow` ကိုပါ `262144` ပြောင်းပါ)။

## $\color{red}{\text{References}}$

- [Pi Coding Agent — Official Website](https://pi.dev) — `pi` CLI installer နှင့် documentation
- [GitHub — earendil-works/pi](https://github.com/earendil-works/pi) — Pi Coding Agent source code၊ `models.json`၊ `settings.json` နှင့် security လမ်းညွှန်
- [VS Code Marketplace — Pi Coding Agent (`pi0.pi-vscode`)](https://marketplace.visualstudio.com/items?itemName=pi0.pi-vscode) — Integrated terminal နှင့် live VS Code LSP bridge extension
- [VS Code Marketplace — Pi Coding Agent UI (`yesho.pi-coding-agent-vscode`)](https://marketplace.visualstudio.com/items?itemName=yesho.pi-coding-agent-vscode) — Graphical sidebar UI နှင့် permission mode extension
- [VS Code Marketplace — FrostPi (`frostime.frostpi`)](https://marketplace.visualstudio.com/items?itemName=frostime.frostpi) — Upstream graphical VS Code UI for Pi
- [01_inkling_2_mini_local_server_setup.md](01_inkling_2_mini_local_server_setup.md) — `llama-server` နှင့် CUDA 13 library တည်ဆောက်ပုံ
- [To_Learn/01_inkling_2_mini_context_size_test.md](To_Learn/01_inkling_2_mini_context_size_test.md) — `294912` (`288K`) `q8_0` KV cache စမ်းသပ်ချက်ရလဒ်များ
- [desktop_specs.md](desktop_specs.md) — လက်ရှိ desktop hardware သတ်မှတ်ချက်များ
