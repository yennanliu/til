# til
> Today I Learned
- Collect & record my daily learning. 
- Tech + product + business. 

---

# PROGRESS

# 20270102
- AI framework scope
<p align="center"><img src ="./doc/pic/framework_scope.png" ></p>

- SWE agents
    - https://youtu.be/gorfUzjFmic?si=UsWFV-FMoVPNvvbm&t=303
	- SWE agent, mini-swe agent
	  - https://swe-agent.com/latest/
	  - https://mini-swe-agent.com/latest/
	  - https://github.com/SWE-agent/mini-swe-agent/ (prefer)
	  - https://github.com/swe-agent/swe-agent
	- openhands
	  - https://github.com/OpenHands/openhands
- workflows
  - DSPy
  - https://jina.ai/zh-TW/news/dspy-not-your-average-prompt-engineering/

- 大神 Matt Pocock 分享了一份 Great AI Coding Talks 播放清單
  - https://www.youtube.com/playlist?list=PLCHWqXZ-4dH0
```
大神 Matt Pocock 分享了一份 Great AI Coding Talks 播放清單，裡面有 89 部影片，
內容全是 AI 寫程式相關的演講。
從怎麼用 AI Agent，
到團隊怎麼把 coding 交給 AI。
還有很多實戰經驗分享。
```

# 20261231
- GCP colab - build-ai-agents-3-ways
  - https://codelabs.developers.google.com/build-ai-agents-3-ways
- prompt to prevent memoery limit exceeded in `claude`
```
想預防的話，可以在 ~/.claude/CLAUDE.md 加一條規則，每個 repo 的 session 都會讀到。這個檔案你目前沒有，內容可以是：

## Auto-memory
- MEMORY.md 每則一行、150 字以內，只寫主題與重點；PR 狀態、revision、進度細節寫在主題檔。
- 更新既有主題時改寫那一行，不要一直往後加。
- 索引超過 20KB 時，先合併已結案的舊條目再新增。
```

# 20261229
- `TLA+` - TLA+（Temporal Logic of Actions）
  - 是一種在正式寫程式碼之前，用來「模擬並找出系統設計漏洞」的數學規格語言。
```
TLA+（Temporal Logic of Actions）是一種在正式寫程式碼之前，用來「模擬並找出系統設計漏洞」的數學規格語言。
對於看不懂 TLA+ 數學符號或語法的人，可以用以下幾種最白話的方式來理解它的價值與運作方式：

1. 用一句話跟非技術人員或工程師解釋

• 給工程師聽： 它是系統架構的「單元測試」，但測的不是程式碼，而是你的設計邏輯。
• 給老闆或 PM 聽： 它就像蓋大樓前的「3D 結構模擬」。在花幾百萬買鋼筋水泥（寫程式）之前，先用電腦模擬地震（網路斷線、同時搶購），看房子會不會倒。

2. 為什麼需要它？（生活化比喻）

想像你跟朋友合開一個銀行共同帳戶，裡面有 100 元。
• 你在 A 提款機按領 100 元。
• 朋友在 B 提款機同一毫秒也按領 100 元。
• 如果系統設計沒考慮好「同時發生」的順序，提款機可能同時吐出 200 元，銀行就虧錢了。
在分散式系統（像網路銀行、訂票系統、雲端硬碟）裡，這種「剛好同時發生」、「網路突然斷掉又連上」的極端狀況有成千上萬種。人類大腦很難靠「想」的把所有組合都想完，寫成程式後也很難用傳統測試測出來。

3. TLA+ 實際上在做什麼？

你可以把 TLA+ 想像成一個「極度悲觀的棋手」：
1. 寫下規則： 工程師用 TLA+ 寫出系統的運作規則（例如：帳戶餘額不能小於 0）。
2. 窮舉所有可能： TLA+ 內建的檢查器（TLC）會像電腦下圍棋一樣，把所有可能的發生順序、網路延遲、當機情況，一秒鐘內模擬幾百萬遍。
3. 抓出鬼故事： 只要有任何一種極端順序會導致「餘額變負數」或「系統卡死」，TLA+ 就會立刻停下來，並給你看一條「犯罪現場重演步驟」（例如：第 1 步 A 請求、第 2 步網路斷線、第 3 步 B 請求……）。

4. 它「不是」什麼？（常見誤解）

• 它不能直接拿來執行： TLA+ 寫出來的東西不是網站也不是 App，它只是一份「藍圖」。藍圖驗證沒問題後，工程師還是要用 Java、Go 或 Python 把真正的程式寫出來。
• 它不檢查語法錯誤： 它不管你變數名稱拼錯或記憶體漏水，它只管「大方向邏輯會不會出包」。

5. 誰在用它？

Amazon（AWS）和 Microsoft 等大型科技公司都公開表示，他們在設計核心雲端資料庫時，靠 TLA+ 抓出了許多靠人類工程師一輩子也想不到的重大設計缺陷。
如果你想進一步用白話理解或應用它，我可以：
• 舉一個更具體的程式碼 vs TLA+ 對照例子
• 告訴你什麼時候該用、什麼時候完全不需要用
• 介紹比純寫 TLA+ 更容易入門的替代工具（例如 PlusCal）

```

# 20261228
- GCP - `VM (GCE) vs Cloud Run VS Cloud Batch`
```
❯ 

1. Q: what's the difference between VM and cloud batch VS cloud run ?
2. VM is GCE ?

----------------------



先答第 2 題：對，VM 就是 GCE（Compute Engine）。 cloudtop 的機器就是 GCE VM。Cloud Batch 底下也是 GCE VM，差別在誰負責開機和刪除。

┌─────────────────┬────────────────────────────────┬──────────────────────────────────┬──────────────────────────────────┐
│                 │   Cloud Run（現在的 coder）    │           Cloud Batch            │     長駐 GCE VM（cloudtop）      │
├─────────────────┼────────────────────────────────┼──────────────────────────────────┼──────────────────────────────────┤
│ 是什麼          │ 給 Google 一個                 │ 送一個 job，Google 自動開 GCE    │ 自己開一台機器，一直開著         │
│                 │ container，它負責跑            │ VM、跑完刪掉                     │                                  │
├─────────────────┼────────────────────────────────┼──────────────────────────────────┼──────────────────────────────────┤
│ 看得到機器嗎    │ 看不到，只有 container         │ 是真的 VM，但只活到 job 結束     │ 完全自己管                       │
├─────────────────┼────────────────────────────────┼──────────────────────────────────┼──────────────────────────────────┤
│ 能跑 Docker     │ 不行，沒有 privileged 模式     │ 可以                             │ 可以                             │
│ compose 嗎      │                                │                                  │                                  │
├─────────────────┼────────────────────────────────┼──────────────────────────────────┼──────────────────────────────────┤
│ 啟動            │ 快，我們的 coder 約 35 秒（含  │ 較慢，要開 VM、拉                │ 不用等，機器已經開著             │
│                 │ clone，只看一筆 log）          │ image，估計數分鐘（未量）        │                                  │
├─────────────────┼────────────────────────────────┼──────────────────────────────────┼──────────────────────────────────┤
│ 每個 task       │ 是                             │ 是，前提是一個 task 一台 VM      │ 不是，檔案、快取、登入都會留著   │
│ 是乾淨的嗎      │                                │                                  │                                  │
├─────────────────┼────────────────────────────────┼──────────────────────────────────┼──────────────────────────────────┤
│ 計費            │ 只算執行時間                   │ 只算 VM 開著的時間，Batch        │ 開著就算，cloudtop 估每台每月    │
│                 │                                │ 本身不收費                       │ $150–300                         │
├─────────────────┼────────────────────────────────┼──────────────────────────────────┼──────────────────────────────────┤
│ 單次最長        │ 7 天                           │ 14 天                            │ 沒有限制                         │
├─────────────────┼────────────────────────────────┼──────────────────────────────────┼──────────────────────────────────┤
│ 誰維護          │ 幾乎都是 Google                │ 我們管 VM image 和設定，Google   │ 我們管更新、磁碟、清理、排隊     │
│                 │                                │ 管開關機與排程                   │                                  │
└─────────────────┴────────────────────────────────┴──────────────────────────────────┴──────────────────────────────────┘

可以這樣想：
- Cloud Run：叫外送，只管菜單（container）。
- Cloud Batch：租一間廚房，用完就還。
- 長駐 VM：自己有一間廚房，隨時能用，但要付房租和打掃。

對 code task 來說，關鍵只有一個：要不要 Docker。
- 現在的 coder 只改 code、跑快速檢查，不需要 Docker，所以 Cloud Run 最合適。
- sw-agent 要用 Docker compose 起整套均一環境，所以需要真的 VM。
- 需要 VM 時，共用的 bot 適合用 Batch：每個 task 都是新機器，上一個 task 的檔案和登入不會留給下一個。人自己的開發機才適合長駐 VM。
```

# 20261227
- macbook NOT goes sleep
  - https://github.com/yennanliu/utility_shell/blob/master/mac_not_sleep.sh
- PStack blog post (mine)
  - https://yennj12.js.org/yennj12_blog_V4/search/?q=pstack
  - https://github.com/cursor/plugins/tree/main/pstack

# 20261226
- codex bypass confirmation
```bash
codex --dangerously-bypass-approvals-and-sandbox

claude --dangerously-skip-permissions
```

# 20261224
- herdr 介紹
- https://herdr.dev/
```
Herdr 是一款專為 AI 程式碼代理人（Coding Agents）打造的開源終端機工作區管理器（以 Rust 編寫的單一執行檔），定位像是「會看懂 Agent 狀態的 tmux」。它採用 Client-Server 架構，讓多個 CLI 代理人在背景持續執行，並把各自狀態彙整成看板，解決同時開好幾個 Agent 時「不知道誰卡住、斷線就丟進度」的痛點。
```

- 網站叫做 OS Visualized，將作業系統的底層原理做成互動式視覺化教學，可以一步一步看到作業系統是怎麼運作的。
  - https://os-visualized.vercel.app/#/what-is-an-os/1
  - https://www.threads.com/@eliolee0925/post/DhR5l4smL2Q?
```
之前有分享過一個演算法學習網站 Algo Lab，最近發現同一位作者又推出了新的作品！
網站叫做 OS Visualized，將作業系統的底層原理做成互動式視覺化教學，可以一步一步看到作業系統是怎麼運作的。
✦ 55 堂課程
✦ 支援 22 種語言
✦ 互動式動畫與圖解
✦ 涵蓋行程與執行緒、CPU 排程、記憶體管理、檔案系統等主題
✦ 免費使用
我覺得這種視覺化的學習方式真的蠻棒的，能讓一些比較抽象的概念更容易理解。

```

# 20261203
- AI Coding Interview Steps
- https://github.com/yennanliu/ai_experiment/issues
```

0. 先講好時間分配（例如 60 分鐘：需求 5 / spec 5 / MVP 15 / 邊界情況 15 / 擴充）

1. 討論需求：目標是什麼、誰會用、規模多大

2. 用具體例子確認語意
   - I/O 範例表（正常情況、cycle、邊界情況），每一列都要對方確認
   - 這張表就是第一批測試

3. Spec（一份 spec.md）
   - 前提：POC、30 分鐘、先做出最簡單能跑的版本再迭代
   - Goal / In scope / Out of scope
   - Done when：驗收條件
   - 設計：tech stack、怎麼 build 和 run、核心演算法、檔案結構
   - 型別規則：不用 Any，同一種狀態只用一種表示方式，邊界用 pydantic，跑 pyright
   - Plan：分成幾個 phase，每個 phase 寫清楚做什麼、怎麼驗證


Spec doc
Plan doc
Tech design doc
discussion log doc


4. 每個 phase 都走這個循環（TDD）
   a. 先寫測試，看到它失敗
Independent checkers

   b. 實作，看到它通過，再跑完整的測試
   c. 用另一種方式驗證：oracle、隨機測試、e2e（核心邏輯不 mock）
   d. 自己 review AI 的 diff，每一行都要能解釋
   e. commit，訊息寫清楚為什麼

5. 需求改變時：先改 spec 和 I/O 範例表，再改 code

6. 全程維護決策紀錄：討論過什麼、同意了什麼、還沒決定什麼、AI 的哪些建議被拒絕以及原因

7. 收尾
   - 更新 spec：已完成 / 已知問題 / Roadmap
   - README 寫上 run 和 test 的指令，working tree 要乾淨
   - 用 30 秒總結取捨和下一步
```

# 20261128
- Claude prompt / skill clean local git worktree
  - https://github.com/yennanliu/utility_shell/blob/master/claude_code/prompt.sh#L36

# 20261124
- Uber LLM skill factory
```
Uber 把 AI 用量放大 7 倍，單位成本反而降下來，他們做了什麼？這篇是 Uber Engineering 8 月底發的長文，作者是 Uday Kiran，標題叫 Running a Software Factory Efficiently at Uber Scale，講的是他們怎麼一邊讓全公司大量使用 AI agent，一邊把每一塊錢的效益榨出來。
```
- https://www.facebook.com/share/p/1CAUHMtL47/
- https://www.uber.com/us/en/blog/efficient-software-factory/
- https://x.com/UberEng/status/2125008806249930999

# 20261123
- manifest vs artifacts 意思
  - Manifest 指的是「清單、宣告或描述規則的說明檔/概念」，而 Artifacts 則指「實際產出的成果、建構物或獨立作品」。兩者最常在軟體開發、DevOps 與 AI 工具（如 Claude）中被放在一起比較。
```
Manifest（清單／規格／顯化）• 科技與開發領域：用來描述「有哪些東西、設定是什麼、機器該怎麼做」的元資料（Metadata）或宣告檔。例如：JAR 的 MANIFEST.MF、PWA 的 manifest.json、Kubernetes 設定檔或套件清單。
• 日常與流行語：作動詞或名詞時，可指「明顯展現、顯化（透過專注與行動實現目標）」或運輸/貨物清單。


Artifacts（產出物／建構物／獨立作品）• 軟體開發與 CI/CD：編譯、打包或建置流程後產生的實體檔案或產出物，例如 JAR、APK、二進位檔、測試報告或管線留存的檔案。
• AI 工具（如 Claude / Claude Code）：AI 生成並放在獨立面板或預覽視窗中的可互動成品、程式碼、文件、圖表或小工具
```


# 20261030
- Github AI code review tools
  - greptile
    - https://app.greptile.com/yen-dev/-/analytics

# 20261023
- CS 329Z: Engineering AI Agents (!!!)
  - https://cs329z.stanford.edu/index.html#schedule
  - https://www.youtube.com/playlist?list=PLVKEyLMx8AmU


# 20261018
- Anthropic 官方出了重構外掛 Code Modernization，改完還會驗證新舊行為一不一樣
	- https://github.com/anthropics/claude-plugins-official/tree/main/plugins/code-modernization
	- https://www.facebook.com/share/r/17gcK9nYJj/
```
① 先讀懂舊程式：畫出架構地圖，把商業規則一條條挖出來，附上檔案和行號
② 計畫你批准了才動工，舊的原始碼一個字都不改；COBOL 改寫成 Java、Java 8 升到 17 都可以
③ 用法：在 Claude Code 打 /plugin install code-modernization@claude-plugins-official，再打 /code-modernization:modernize，它會先問你想怎麼改
最強的是驗證：舊程式能跑的話，新舊吃同一批輸入，腳本比對輸出是不是一模一樣；還自己想至少十個沒用過的輸入，再故意改壞一個地方，確認測試抓得到。每個模組一個判決，由腳本照證據算出來。
```
- Meta Muse on AWS
  - https://github.com/yennanliu/cdk-playground/blob/main/muse-test-1/doc/build-your-own-muse.md
  - https://ai.meta.com/muse/



# 20261003
- Jane Street 是何方神聖？
  - https://news.cnyes.com/news/id/6354914
  - https://blog.janestreet.com/formal-methods-at-jane-street-index

# 20261001
- TradingAgents: Multi-Agents LLM Financial Trading Framework
  - https://github.com/TauricResearch/TradingAgents

# 20260925
- `/claude-api prompt-audit`
```
/claude-api prompt-audit 是 Anthropic 針對 Claude API 與 Claude Code 推出的提示詞審查與優化工具，
旨在幫助開發者清理過時或冗長的系統提示詞，進而降低 API 成本並提升模型準確率。
```
- https://www.bnext.com.tw/article/92211/claude-api-cost-optimization-prompt-cache-effort-guide

- 安全性 —— 密鑰、API 金鑰輪替、稽核日誌、守衛
  - https://yennj12.js.org/ai-engineering-from-scratch/lesson?path=phases%2F17-infrastructure-and-production%2F25-security-secrets-audit&learningPath=software-engineering-fundamentals

# 20260912
- MiniMax Code
  - https://agent.minimax.io/docs/code/welcome
  - https://youtu.be/P2XNG-B_qKY?si=X__YOB7HQm1P4ZEK&t=652

# 20260911

- Stanford、MIT、CMU 的 5 門 AI 課程
- https://cs336.stanford.edu/
  - CS336: Language Modeling from Scratch
```
1️⃣ Stanford — CS329A: Self-Improving AI Agents
How can AI agents continuously learn and improve?
Topics include:
→ Test-time compute and self-improvement
→ Tool use, retrieval, and memory
→ Multi-step reasoning and planning
→ Agent evaluation and orchestration
→ Coding agents, research agents, and robotics
Course:
https://lnkd.in/guXQghc6
2️⃣ Stanford — CS329Z: Engineering AI Agents
A great course on moving from models to complete agentic systems:
LLM Pipelines → Compound AI Systems → Autonomous Agents
Students build RAG, tool use, and agent loops from scratch, then learn how to optimize and evaluate agentic systems.
Course:
https://lnkd.in/gFT9TsJS
3️⃣ Stanford — CS146S: The Modern Software Developer
Software engineering is changing.
Instead of humans writing every line of code:
Humans define intent → Agents execute → Humans evaluate and steer
The course explores coding agents, MCP, agent skills, spec-driven development, loop engineering, and the emerging idea of the “software factory.”
Course:
https://lnkd.in/gr7txcrf
4️⃣ MIT — Modeling: Multimodal AI / How to AI (Almost) Anything
MIT’s Spring 2026 multimodal AI course explores how AI moves beyond text to reason across images, audio, sensors, actions, and other modalities.
The progression is particularly interesting:
Representation → Fusion → Alignment → Reasoning → Generation → Agents
Course:
https://lnkd.in/gnfdcWbY
5️⃣ Carnegie Mellon — 11-768: AI Agents
A new Fall 2026 course taught by Graham Neubig and Daniel Fried.
This one is especially hands-on:
→ Build an agentic harness from scratch
→ Create agent evaluations
→ Tool use, context management, skills, and memory
→ Agent planning and interaction
→ Train agents with SFT and reinforcement learning
→ Agent safety and sandboxing
Course:
https://lnkd.in/gvKKDmdS
```


# 20260910
- `Mem0（Apache 2.0）`
  - `Mem0` 是一個開源的 AI 長期記憶層基礎設施（採用 Apache 2.0 授權），專門用來替 AI 助理與智慧代理（AI Agent）補上跨對話的持續性記憶能力。
  - https://mem0.ai/
  - https://github.com/mem0ai/mem0
  - https://zhuanlan.zhihu.com/p/2056029659347919947
  - https://yennj12.js.org/ai-engineering-from-scratch/lesson.html?path=phases/14-agent-engineering/09-hybrid-memory-mem0

# 20260909
- `MemGPT`
  - https://yennj12.js.org/ai-engineering-from-scratch/lesson.html?path=phases/14-agent-engineering/07-memory-virtual-context-memgpt
  - https://datasciocean.com/paper-intro/memgpt/
  - https://github.com/letta-ai/letta

# 20260906
- LC/code run visualization
  - https://github.com/laike9m/Cyberbrain
  - vscode-debug-visualizer (VS Code plugin)
  - https://mp.weixin.qq.com/s/guCR2DCTGoWf4ojeqq2M8A

# 20260904
- [ai-engineering-from-scratch code demo](https://github.com/yennanliu/ai_experiment/tree/main/ai-engineering-from-scratch-demo)
- https://yennj12.js.org/ai-engineering-from-scratch/ - course ZH

# 20260901
- AI/LLM evaluation tool
  - https://yennj12.js.org/ai-engineering-from-scratch/lesson.html?path=phases/11-llm-engineering/10-evaluation
```
工具	它做什麼	定價
promptfoo	開源評估框架，YAML 設定、LLM 評審、CI 整合	免費（開源）
Braintrust	評估平台，含評分、實驗、資料集、日誌	有免費方案，之後按用量
LangSmith	LangChain 的評估／可觀測性平台，追蹤、資料集、標註	有免費方案，$39/月起
DeepEval	Python 評估框架，14 種以上指標，整合 Pytest	免費（開源）
Arize Phoenix	開源可觀測性 + 評估，追蹤、span 層級評分	免費（開源）
```

# 20260831
- vLLM
  - https://vllm.hyper.ai/docs/
  - https://clay-atlas.com/blog/2023/12/10/vllm-accelerate-decoding/

# 20260827
- Prompt template 提示詞模式
  - https://yennj12.js.org/ai-engineering-from-scratch/lesson.html?path=phases/11-llm-engineering/01-prompt-engineering

# 20260821
- Claude `/design`
  - https://www.qrpass.cc/articles/claude-design-instruction
  - https://rar.design/posts/claude-design-introduction
  - https://claude.com/product/design

# 20260818
- 前言：認為 AI 將會影響 CS 的工作機會，因而決定選擇不讀 CS 的學生，你們都搞錯了...
- https://www.facebook.com/share/p/1K7dKhFvzd/
```
前言：認為 AI 將會影響 CS 的工作機會，因而決定選擇不讀 CS 的學生，你們都搞錯了，AI 影響的是所有領域(科系)的工作機會，只是 CS 被影響得比較快罷了，五年後，第一志願醫學系、法律系、電機系畢業後的醫師、律師、數位IC設計工程師(我覺得是電機系學生最嚮往的工作之一)，有多少工作內容要變成 AI 在做呢！
沒關係，你們已經決定不唸資工系了，請在自己的領域裡，好好地成長，希望五年後，你的工作機會沒有大量被 AI 取代。奇怪，難道你不希望你的工作可以大量被 AI 取代，你就在旁邊爽就好了嗎？就像我身邊很多人跟我說：我已經很久不自己寫 code 了，多爽，不是嗎？
至於資工系的學生，以下給你們參考（感謝 ChatGPT/Gemini 熱情回饋）
========
「資工系學生要怎麼選方向，才能降低未來被 AI 取代的風險？」
我會給一個很明確的原則：
不要跟 AI 比「寫程式」，而要培養 AI 難以單獨完成的能力：理解複雜系統、設計系統、處理真實世界、承擔責任，以及跨領域解決問題。
因此，我會優先推薦以下幾條路線。
1. AI Systems / MLSys
包括：
LLM inference
AI compiler
GPU optimization
Distributed AI
KV-cache
Quantization / Compression
AI serving
Scheduling
Model efficiency
這個方向的核心問題是：
不是「AI 能不能做」，而是「怎麼讓 AI 做得更快、更便宜、更省電、更可靠」。
AI 越強，這些問題反而越重要。
而且這不是單純寫 application code，需要同時理解 AI + OS + architecture + distributed systems + hardware。
2. Computer Architecture + AI Hardware
AI 正在重新改變計算硬體。
可以研究：
GPU / NPU / AI accelerator
Memory hierarchy
High-bandwidth memory
Chiplet
Hardware-software co-design
AI accelerator architecture
Edge AI
這類工作需要非常深的硬體與系統理解。
AI 可以幫你寫 RTL、產生程式碼、做設計探索，但如何決定整個架構與 trade-off，仍然需要非常強的工程與研究能力。
而且這與台灣的半導體、IC、封裝、伺服器與電子產業鏈有很好的連結。
3. Distributed Systems / Cloud Infrastructure
AI 時代並不是所有東西都會變成 AI。
世界仍然需要：
Cloud
Database
Distributed storage
Networking
Data center
Large-scale systems
Reliability engineering
尤其當 AI infrastructure 越來越龐大，Distributed Systems + AI 會非常有價值。
4. Cybersecurity
安全是一場「攻擊者 vs 防禦者」的持續競賽。
包括：
System Security
Network Security
Software Security
AI Security
Privacy
Adversarial ML
Cyber Defense
AI 可以協助攻擊，也可以協助防禦，但不會讓安全問題消失。
反而可能讓問題更加複雜。
5. Robotics / Edge AI / Embedded Systems
這是另一個重要方向：
讓 AI 從螢幕裡走進真實世界。
例如：
Robotics
Autonomous vehicles
Drones
Industrial AI
Edge AI
Embedded AI
Smart manufacturing
AI 可以寫程式，但機器人還必須面對：
感測器、馬達、電力、延遲、環境、不確定性、硬體限制。
這些真實世界的 constraints 很難單純靠生成式 AI 解決。
6. AI + Domain Expertise
這可能是一般資工學生最容易忽略、但未來非常重要的路線。
例如：
AI + Medicine
AI + Finance
AI + Law
AI + Semiconductor
AI + Manufacturing
AI + Biology
AI + Robotics
因為 AI 最容易取代的是「通用型、標準化的工作」。
反過來說：
懂 AI，又真正懂一個產業的人，會比只懂 AI 的人更有價值。
那麼「純軟體工程」呢？
不是不能走。
但我會建議不要把自己的核心競爭力定位成：
「我很會寫 Java / Python / JavaScript。」
而是：
「我能設計、建構並維護複雜的軟體系統。」
差別非常大。
AI 可以產生大量 code，但它不能因此自動理解一個大型企業系統十年的歷史、所有 architectural trade-offs、組織需求、商業風險與可靠性要求。
所以 Software Engineering 本身不會消失，但「純 code production」的價值會下降。
如果我是資工系學生，我會這樣選
我會把能力組合成：
CS Fundamentals
↓
AI / ML
↓
再選一個深度系統方向
例如：
AI + MLSys ⭐⭐⭐⭐⭐
AI + Computer Architecture ⭐⭐⭐⭐⭐
AI + Distributed Systems ⭐⭐⭐⭐⭐
AI + Cybersecurity ⭐⭐⭐⭐
AI + Robotics / Embedded ⭐⭐⭐⭐
AI + Semiconductor / Manufacturing ⭐⭐⭐⭐
而不是：
Python → Framework → AI API → Prompt Engineering
後者很容易被下一代 AI 工具進一步自動化。
最重要的一句話
我會告訴資工系學生：
不要把自己訓練成「會寫程式的人」，要把自己訓練成「即使 AI 幫你寫程式，你仍然知道該做什麼、為什麼這樣做，以及怎麼把它真正做成的人」。
這其實也是為什麼我會認為 MLSys / AI Systems 特別值得台灣資工系學生投入——它剛好位於 AI、軟體、系統、硬體與實際產業需求的交叉點
```

# 20260815
- A Guide for Early-Career Data Analytics Infrastructure Engineers
  - https://www.linkedin.com/pulse/guide-early-career-data-analytics-infrastructure-engineers-nettem-wclmc/


# 20260814
- cmd remove `git worktree`
```
The command is git worktree remove <path>, run from the repo that owns the worktree:

git -C /Users/jliu/CS_basics    worktree remove /Users/jliu/CS_basics-wt-site

git -C <repo> just means "run this in that repo without cd-ing" — you could equally cd /Users/jliu/CS_basics && git worktree remove ../CS_basics-wt-site.

Notes on the family of commands:

┌────────────────────────────────────┬────────────────────────────────────────────────────────────────────────────────────┐
│              Command               │                                    What it does                                    │
├────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────┤
│ git worktree list                  │ Show all worktrees + their branches (how I found them)                             │
├────────────────────────────────────┼────────────────────────────────────────────────────────────────────────────────────┤
│ git worktree remove <path>         │ Delete the directory and its admin entry. Refuses if there are uncommitted changes │
├────────────────────────────────────┼──────────────────────────────────────────────────────────┤
│ git worktree remove --force <path> │ Same, but discards uncommitted changes — only when you mean it                     │
├────────────────────────────────────┼──────────────────────────────────────────────────────────┤
│ git worktree prune                 │ Clean up stale entries after a worktree dir was deleted manually with rm -rf       │
└────────────────────────────────────┴──────────────────────────────────────────────────────────┘

Two things worth remembering: the main repo needse, so run it from the owning repo (the second onehad to run from junyiacademy, not CS_basics). And deletes its branch — that's a separate git branch-d <name>.
```

# 20260812
- Stop Waiting 10 Minutes to Fail: How CDK Comprehensive Validation Catches Misconfigurations Before Deploy
  ```
  ... 讓你在synth階段就幫你預先檢查你很可能馬上要撞牆的問題，然後拋出錯誤給你，讓你的Agent知道怎麼修，然後很快就可以部署成功 ...
  ```
  - https://dev.to/pahud/stop-waiting-10-minutes-to-fail-how-cdk-comprehensive-validation-catches-misconfigurations-before-1907

# 20260809
- 10-k VS 10-Q
- 分別是美股上市公司的 **10-K（年度報告）** 與 **10-Q（季度報告）**。兩者皆為美國證券交易委員會（SEC）要求提交的強制性財務文件，主要差異如下：

| 比較項目 | 10-K（Form 10-K） | 10-Q（Form 10-Q） |
| --- | --- | --- |
| **報告週期** | **年度**（每年提交 1 次） | **季度**（每年提交 3 次，第四季併入 10-K） |
| **審計狀態** | **經外部獨立會計師審計**（Audited） | **未經審計**（Unaudited，僅經內部審查） |
| **內容詳盡度** | 極高，包含完整的業務營運、市場風險、法律訴訟及管理層討論（MD&A） | 較簡略，主要更新該季度的財務數據變化與重大事件 |
| **提交期限** | 會計年度結束後 60 至 90 天內 | 財季結束後 40 至 45 天內 |

核心差異在於：**10-K** 提供企業全年的完整健檢報告，最具權威性與深度；**10-Q** 則是季度的營運追蹤，方便投資人即時掌握最新財務動態。

# 20260806
- How `Stripe` Built Kai, its Company-Wide AI Agent, on Deep Agents
  - https://www.langchain.com/blog/how-stripe-built-their-knowledge-ai-platform-on-deep-agents?
- Forward Deployed Engineering 入門
- https://www.facebook.com/share/p/19McWvtuVF/
```
Anthropic 工程師教你從 Palantir 到 AI 時代的 FDE 基礎介紹和定位，講者Kevin 是 Anthropic applied AI team 的成員，在加入 Anthropic 之前，他到 Rippling 協助建立他們的 FDE function，他是那個團隊的第一位成員，一年之內就把團隊從零擴展到大約 25 人的規模，他自己覺得這件事蠻酷的（that's pretty cool）。更早之前他在 Palantir 做了許多不同的事情。但他開宗明義地說，公司名單本身沒那麼有趣，因為這場演講談的是一個 function。
他要做的事情是給大家一個 Forward Deployed Engineering 101 的演講：帶觀眾走過這個角色的歷史、這個 function 的本質、Palantir 為什麼選擇以 FDE 作為它的 go-to-market motion，然後把這件事延伸到你如何把它應用到自己的組織和商業模式中去。
這場演講學習到的是什麼情況下應該要有FDE, 有一個很好的分類方式，接著是FDE跟外包有什麼不一樣，最好有一個共同協作的平台架構，這是之前比較少聽到資訊提到的。下面為全文
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿
▍ Palantir 做什麼，FDE 在哪裡
從宏觀層面來看（high level），Palantir 是一家科技公司，打造了一個名為 Foundry 的軟體 platform。Foundry 做的事情是讓任意規模的組織能夠把所有數據集中到一個地方，然後創建一個 ontology。所謂 ontology，就是為你的數據創造專有名詞（to create proper nouns out of their data）：不再只是 table one、table two、table three 這種抽象的東西，而是如果你有倉庫，就有一個單一的 source of truth 表格專門對應倉庫這個概念。在這個 ontology 之上，Foundry 進一步讓企業能夠在上面建構各種應用程式。
但如果你把這件事情解釋給某個產業領袖聽，他們的反應會是：好的，你把我的數據整理好了，但這對我的生意到底有什麼用？如果你只是在賣技術（if you're just selling technology），走到這裡故事就停下來了。另一個值得關注的面向是，Foundry 作為一個 app building platform，它的成功完全取決於客戶能夠多好地使用你這個特定的軟體。所以客戶面臨一個巨大的 tax：他們不只要花錢投資購買這個 platform，他們還需要去培訓自己的人員，讓他們在這個 platform 上變得熟練而且有效率。然後等到他們訓練好了之後，然後而且只有到那時候（and then and only then），他們才能開始在上面建構東西。Kevin 直接對著觀眾說了：這是一種很糟糕的商業做法（that is a terrible way to do business）。Palantir 很快就意識到了這一點，與其只賣 services 或只賣 products，應該把兩者結合在一起作為同一個東西賣出去。
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿
▍ 賣的是 outcome，把產品和服務包在一起
這是一個結合了產品與服務的單一交付物（one combined thing）。客戶買的既不是一套軟體（a piece of software），也不是某個人的時間（the time of someone）。他們買的是一個 outcome，也就是一個成果。你派出非常聰明的人，這些人會深入到客戶那邊去，理解客戶業務的本質（the nature of the customer's business），然後在 Foundry 這個 platform 上為客戶建構解決方案。最終你得到的就是那個 outcome，因為客戶在乎的就是那個結果。
Kevin 用了一個具體的情境來說明這件事：如果你是一個產業領袖，假設你在 CPG（消費品）領域工作，你在乎的是讓更多產品擺上貨架（getting more placement on the shelves），或者讓銷售的 throughput 變得更高。你不在乎數據是怎麼組織的，你也不應該在乎，對吧？那更偏向一個 implementation detail，那是人家怎麼幫你做事的內部細節。Kevin 接著用了一個很生動的比喻：想像你在一家 fine dining restaurant（高級餐廳），服務生在那裡的工作就是滿足你的每一個需求（the waiter is there to cater to your every need）。FDE 扮演的就是這樣一個角色。他們會在你身邊幫你搞清楚怎麼解決你的問題（they will figure out how to solve you the problem），然後動手幫你把軟體建出來。
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿
▍ 當你的買家不懂技術：用 Punnett Square 判斷你是否需要 FDE
那這個把工程師送到最前線的想法到底從何而來？Kevin 說這聽起來確實很荒謬（this ridiculous idea of sending engineers to the forefront），因為如果在場各位熟悉軟體工程師的話，包括他自己在內，軟體工程師大概是最不應該去面對客戶的一群人。所以他說他要把這件事講得非常非常清楚。
他要求觀眾想像一個 Punnett square（一個 2x2 的矩陣）。它涉及兩個變數：你賣的是什麼（what it is you're selling），以及誰在跟你買（who it is that's buying from you）。
第一種情況：如果你賣的是一個非常技術性的 platform 或 product，先不管 Foundry，假設你賣的是 GitHub 或者你賣的是 Datadog，那是非常複雜的軟體。但是你的 ICP（ideal customer profile，理想客戶）會是 CTO、CIO，然後你的使用者會是軟體工程師。這些人能夠消化和吸收這種複雜性，因為這本來就是他們工作的一部分（it's part of their job）。這種情況完全沒問題，不需要 FDE。
第二種情況：你賣的東西沒那麼複雜，而你的買家也沒那麼技術化，這也完全沒問題。拿 Rippling、Jira 或 Slack 來說好了，這些工具可能很複雜，但它們是 configurable 的（可配置的），它們的設計目的不是讓人在上面做開發。所以賣給非技術買家也完全行得通。
你只有在 Palantir 所處的那個奇特而獨特的情境下才需要 FDE：你必須把非常技術性的東西賣給非技術性的買家（you are having to sell something very technical to a non-technical buyer）。那為什麼 Palantir 歷史上偏偏就碰上了這種情況？他們就不能做一些比較輕鬆的事情嗎？答案是因為 Foundry 的本質。Foundry 作為一個 app building platform，它天然就對大型科技公司缺少吸引力。Google、Meta 這些公司，還有現在的各個 AI labs，他們都有優秀的軟體工程師，可以自己建構組織需要的任何應用程式。但當你賣給一家在石油和天然氣領域工作的 Fortune 500 客戶時，他們就不太會有那種工程深度（engineering depth）了。他們公司裡面的 pipelines 不是 data pipelines，更多是碳氟化合物（fluorocarbons）之類的東西。
所以為了讓這些客戶真正從你的 platform 獲得完整的價值，你有兩條路可以走。第一條路是你可以選擇相信他們會自己花時間去學習你的 platform、然後使用它。第二條路是你可以這樣跟客戶說：「我們的設定是這樣的（here's the setup）。我們會借給你一些非常優秀的工程師，你不需要雇用他們、不需要招募他們、不需要管理他們、也不需要想辦法留任他們。他們不只受過如何使用這個 platform 的訓練，他們還會非常緊密地跟你一起工作。就像你在一家 fine dining restaurant 裡面一樣，服務生在那裡照顧你的每一個需求。這些 FDE 會幫你搞清楚怎麼解決你的問題，然後動手把軟體建出來。」這就是 Palantir 面向全球 Fortune 500 的 go-to-market 方式。
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿
▍ 商業成果：拿下大型合約的數字證據
這個做法到底實際成效如何？Kevin 說光是他一個人站在台上講「噢這好酷，這裡有一些細節，blah blah blah」是沒有意義的。所以他給了一些具體的數字。看一下 Fortune 500 中的上市 SaaS 公司，用 ACV（average contract value，平均合約價值）來衡量。ACV 的意思就是對於任何一個給定的客戶，那個客戶平均跟那家特定的廠商花了多少錢。
Palantir 排名第一，ACV 為 400 萬美元（他上次查到的數字）。第二大的是 ServiceNow，ACV 120 萬美元。第三大的他記得大概是 Workday，ACV 約 60 萬美元。然後在這三家之後，沒有任何一家上市 SaaS 公司的 ACV 能夠突破 50 萬美元（there is not a single public SaaS company that even cracks half a million ACV）。Palantir 的 ACV 比排名第二的公司高了超過三倍。Kevin 說光從這些數字來看，他會說這個模式運作得相當好（I would say it works pretty well）。Palantir 目前的估值已經是一個很驚人的數字了（at some ridiculous valuation now），而員工人數也就只有幾千人的規模（only at a few thousand headcount）。
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿
▍ FDE 是 design partnership 放大到企業規模，但必須建在可重用 platform 上
那 FDE 到底是什麼模式？它代表什麼意思？Kevin 先問在場有沒有做新創公司或在早期階段的人。有一些人舉手。他說大部分人應該都熟悉 design partnership 的概念。在新創公司的早期，你不知道你的產品是什麼，你的客戶也不知道他們在買什麼。所以你跟客戶說：「讓我跟你非常緊密地合作，讓我搞清楚你需要什麼。我會投入我的時間、我的精力、我的技術、我的資源。你只需要提供你的問題的 context，告訴我你的問題是什麼，然後我會幫你建出一個非常好的解決方案。」這大致上是多數在 B2B segment 裡面的新創找到 product-market fit 的方式。
FDE 基本上就是把 design partnership 這個概念拿出來，然後放大到企業規模去執行（scaling it up into enterprise）。這就是 Palantir 的核心主張（the core assertion of Palantir）：誰說 design partnership 只適用於公司的起步階段？為什麼你不能在企業的規模上做完全同樣的事情？
Kevin 說在場觀眾中那些很聰明、觀察力很敏銳的人可能會提出一個反駁：Kevin，你不能在企業端這樣做，因為你維護不了。如果你為每一個客戶都建構完全客製化的東西，你就是在趕一群貓（herding a whole bunch of cats）。你會有一堆非常糟糕的程式碼（a bunch of really shitty code），沒有工程師會願意替你工作因為他們無法維護這些東西，也沒有人想去學 55 個 repos。
Kevin 說這個反駁完全正確（you would be totally right）。如果你建立的 FDE function 是讓每一個 FDE 都完全從零開始建構東西的話，那麼朋友們（my friends），你有的就是一個 dev shop。Dev shop 當然沒有什麼錯，那些可以是非常賺錢的生意。但讓一個 FDE program 跟一個 dev shop 之間產生本質差異的那個東西在於：FDE 是建構在一個 platform 之上的。他們永遠不會從頭寫軟體（they are never writing software from scratch）。已經有一組 primitives 存在著，FDE 可以把這些 primitives 組裝（assemble）成某個對客戶來說具有任意高價值（arbitrarily valuable）的應用程式、工作流程或解決方案。Kevin 說這就是那個真正的關鍵成分（that is kind of the really key ingredient here），因為如果少了這個關鍵成分，你就是在一次又一次地從頭發明輪子（reinventing the wheel from scratch again and again），然後在你還沒反應過來之前，維護成本就會把你的 P&L 整個吞掉（your P&L will eat you alive from the maintenance costs），前提是你的工程師們還沒有全部先辭職的話（if your engineers don't all quit first）。
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿
▍ 如何開始：先問自己兩個問題
Kevin接著說，你講了一個故事、你提供了一些框架，但我來這裡不是來聽你講話的（I'm not here to listen to you talk），對吧？我想知道怎麼把這些東西應用到我的組織、我的業務中去，怎麼帶回去給我的團隊。那要怎麼開始做呢？
他對每一個正在思考 Forward Deployed Engineering 這個概念的人，首先而且最重要（first and foremost）的建議，也是他對所有考慮這件事的人都會說的同一句話：認真地問自己，我需要一個 FDE function 嗎？像真的需要（do I need one）？注意他強調的字是 need 而非 want。想要流行的東西很容易（it's easy to want things that are in vogue），因為大家都在做 AI 所以也想跟著做 AI 很容易。但真正的核心問題是：我的業務中是否有某個 corner case，讓我必須必須（must must）把一個技術上複雜的東西用 GTM 的方式推向一個非技術性的買家？如果我的業務裡面沒有這種情況，FDE 可能就不是正確的選擇（probably FDE is not the right fit）。
Kevin 接著指出了其他替代方案：如果你有技術性的 go-to-market motion，有很多很棒的事情可以去做，例如做 DevRel（developer relations）、建立一個優秀的 developer engagement 團隊。如果你做的是更傳統的 SaaS 業務，那 SLG（sales-led growth，銷售驅動成長）的 motion 也有很多很好的做法。只有在你需要把技術複雜的東西賣給非技術買家這種特定情境下，你才需要 FDE。這是第一個問題。
第二個問題是：我有一個 platform 嗎？換一種說法（phrased another way），我是否願意投資去建一個？Kevin 保證，無論讓這些工程師替你賺錢（have these engineers that can make you money）這件事有多誘人，如果他們建構的東西不是在一個擁有某些 shared primitives 的 platform 之上的話，你會陷入非常非常糟糕的境地（you are in for a very bad time）。他說他甚至無法開始形容（I could not begin to stress）那種維護負擔施加在你的團隊身上會有多大，即使你已經有一個很完善的 platform，維護負擔都已經很驚人了，更不用說如果你根本連 platform 都沒有的情況（never mind if you don't have one）。
所以從 FDE 101 的角度來看，Kevin 真正鼓勵大家認真去思考的就是這兩個問題：第一，我是否必須把複雜的東西賣給非技術買家？第二，我是否有一個 platform 讓我的 FDE 可以在上面進行建構？
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿
▍ 自 Palantir 以來有什麼改變：AI 讓所有 platform 都變成 agentic 的了
現在是 2026 年，AI 的部分顯然不可迴避。自 Palantir 在大約 2004 或 2005 年進入市場以來到現在，改變的是什麼？人工智慧讓建構軟體變得非常非常容易（really really easy to build），讓寫程式碼變得非常容易，也讓為客戶建構精密的可客製化軟體變得非常容易。Kevin 問在場有多少人正在建構 agent for X（保險、法律之類的）？他說他甚至不需要看舉手就知道答案了（I don't even need to see the hands for this one）。
但 Kevin 說改變的並非全世界突然發現 Palantir 的 FDE motion 是個好主意然後大家都應該去做同樣的事。他個人的 hypothesis（假設）是，改變的是軟體產業本身做生意的方式。為什麼？因為現在幾乎每一個 platform 都是 agentic 的。而這意味著幾乎每一個 platform 都是可客製化的（customizable）。這又進一步意味著你們在場幾乎所有人都會遇到一種情況：你的客戶完全不知道你到底在做什麼
如果你把你產品的成功或失敗交到客戶的手中，讓它取決於他們自己去 implement 的能力，Kevin 保證，當你嘗試向 up market 銷售（sell into the up market）、或嘗試水平擴展（expand horizontally）、或嘗試垂直擴展（expand vertically）的時候，這不會是一個輕鬆的 motion。這也是為什麼 Kevin 認為 FDE 的概念在 2026 年比以往任何時候都更加相關：產業的結構性變化讓越來越多的公司落入了那個 Punnett square 裡面需要 FDE 的象限。
＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿＿
▍ Q&A 精華：primitives 粒度、跨公司合作、platform 與 FDE 的工程邊界、完美 profile
Kevin 說完主要演講內容後開放提問，以下是四個問題的摘錄。
第一個問題問的是 shared primitives 應該要多 atomic，也就是粒度（granularity）應該多細。提問者說希望能有一些具體的例子。Kevin 先承認這是一個很好的問題，然後給了一個他自己稱為「很律師式的回答」（a very lawyerly answer）：it depends，取決於你進入的是什麼領域和情境。他提供了一些指引性的方向。有很多產業和情境允許你有非常完善的 primitives，在那些情況下，應用程式本身可能 60% 已經建好了，使用者和 FDE 只是在客製化剩下的 40%。但在某些特定的 use cases、某些產業和特定的領域裡，這樣做就不合適了，你需要非常細粒度的配置（extremely granular configurations）和極為細粒度的工具（extremely granular tooling）。Kevin 說如果你試圖做涉及 data model 的事情，或許一個起點是讓使用者不需要從零定義一個 data model。
Kevin 舉了一個所有人都應該熟悉的 platform 作為例子：AWS。在場許多人都是很棒的工程師。如果你願意的話，你完全可以自己去買 server racks，讓它們上線，然後自己負責維護它們。但自從 1990 年代以來，誰還在這樣做呢？在 AWS 裡面，他們給你一組 shared primitives，比如 DynamoDB，這樣你就不需要從零開始發明一個 database。但 AWS 之所以把 primitives 設計得如此細粒度，是因為他們要服務的客戶群極為廣泛（they're trying to serve an extremely broad swath of customers）。所以 primitives 的粒度選擇，最終取決於你的使用者群體（it depends on your user base）。
第二個問題涉及多個 FDE 之間的合作機制，特別是來自兩個不同公司的 FDE 在同一個專案上合作的情況。比如像是一個 bake-off 的情境，或是像合作夥伴（partner）這樣的關係。Kevin 說這種模式確實存在。思維模型上就像有一個 contractor（承包商），你需要搞清楚在那個特定情境中誰扮演 contractor 的角色，大致就是這樣的心理框架（that's kind of the mental model）。他也提到，即使是同一家公司內部，讓多個 FDE 一起合作一個專案也是非常被鼓勵的做法（that's a really good pattern），這是一個很好的模式。特別是當你在為客戶做客製化的工作時，你最不想要的就是出現 single point of failure：一個人掌握了所有的資訊，結果他一去度假你就完蛋了（one person knows all the information, they go on vacation and then you're kind of screwed）。
第三個問題問的是哪些工程變更應該進入 platform 那一側（go onto the platform），哪些工程變更應該留在 forward deployed 那一側。Kevin 說這是一個很好的問題，然後給了一個很明確的回答：任何對某一個特定客戶來說是獨特的、客製的（bespoke and unique to a particular customer）東西，就應該只為那一個客戶存在。任何可以被泛化的東西，長期來看都應該被泛化（anything that can be generalizable should be generalized in the long term）。Kevin 補充了一個很有意思的觀點：在你剛開始做 FDE 的早期，你可能不會有很多不同的 primitives，但這完全沒有關係，因為 FDE 同時也是一個很好的前方偵察方式（FDE is also a great way to scout ahead）。透過 FDE 在客戶端的工作，你可以發現你還能建構哪些額外的 product 和 services，來進一步推動你業務的成功（to further enable the success of your business）。FDE 的工作經驗本身就會餵回 platform 的 roadmap。
最後一個問題問的是 FDE 的完美 profile（the perfect profile of an FDE）是什麼。Kevin 給了一個非常簡潔的 tagline 作為收尾：一個 FDE 就是一個 customer-facing 的軟體工程師，這就是全部了（an FDE is nothing more than a customer-facing software engineer）。具體來說，這是一個你會以軟體工程師的標準雇用到你的團隊的人，但同時你也信任他們能夠在某種形式或某種能力上面對客戶（you would trust them in front of a customer in some shape or capacity）。至於剩下的那些細節和眉角，Kevin 說你得自己在過程中去摸索出來了
```

# 20260805
- LLM automation `idempotency_key`
- https://yennj12.js.org/yennj12_blog_V4/posts/ai-eng-from-scratch-phase13-part1-mcp-apis-zh/
- https://yennj12.js.org/CS_basics/faqs/backend_llm_tool_idempotency.html
- `idempotency_key 由 AI Orchestrator 生成（通常為 {session_id}:{tool_name}:{call_index}），確保同一次 LLM 請求中的工具呼叫具有唯一識別。`

---

```
冪等性設計
對有副作用的工具（退款、發信、建立訂單），必須實作冪等性保護，防止 LLM 重試導致重複操作：

 1async def request_refund(order_id: str, amount: float, idempotency_key: str):
 2    # 1. 查詢 idempotency_key 是否已執行過
 3    cached = await redis.get(f"idem:{idempotency_key}")
 4    if cached:
 5        return json.loads(cached)  # 回傳上次結果，不重複執行
 6
 7    # 2. 執行退款
 8    result = await payment_api.refund(order_id, amount)
 9
10    # 3. 儲存結果，TTL 24 小時（覆蓋 LLM 可能重試的時間窗）
11    await redis.setex(f"idem:{idempotency_key}", 86400, json.dumps(result))
12    return result

-> 
idempotency_key 由 AI Orchestrator 生成（通常為 {session_id}:{tool_name}:{call_index}），確保同一次 LLM 請求中的工具呼叫具有唯一識別。
```

```
這段程式碼展示了在大型語言模型（LLM）的 Agent 開發中非常關鍵的「冪等性（Idempotency）」設計模式。

簡單來說，**冪等性確保了「無論同一個操作被執行一次還是多次，其最終的系統狀態與結果都是相同的」**。

## 為什麼 LLM 工具需要冪等性？

在 LLM 的協作環境中，有幾個常見狀況會導致工具被重複呼叫：

1. **網路超時與重試**：AI Orchestrator（調度層）呼叫工具時遇到網路波動，沒收到回應而觸發自動重試。
2. **LLM 幻覺或邏輯錯誤**：模型在同一次對話生成中，因為理解錯誤，連續輸出兩次相同的 Tool Call 請求。
3. **使用者重複點擊**：前端使用者覺得 AI 回應太慢，重複按下送出按鈕，導致整個對話流程被觸發兩次。

如果沒有這層保護，當執行的是「退款」、「寄信」或「扣除點數」這類帶有副作用（Side Effects）的操作時，就會發生重複退款或狂發垃圾信的災難。這段程式碼透過 Redis 的 `Check-act-record`（檢查 - 執行 - 紀錄）機制，完美攔截了這些重複請求。

---

## 產生 `idempotency_key` 的 4 種進階策略

除了範例中提到的 `{session_id}:{tool_name}:{call_index}`（基於對話上下文的識別碼），我們還有以下幾種常見且強大的生成策略，可依據不同的業務場景來選擇：

### 1. 使用 LLM 供應商原生的 Tool Call ID (強烈推薦)

OpenAI、Anthropic 等主流模型在回傳工具呼叫請求時，都會自帶一個唯一的 `tool_call_id`（例如：`call_abc123xyz`）。

* **格式**：直接使用該 ID，例如 `idem:call_abc123xyz`。
* **優點**：最簡單、最直觀。如果是同一次 LLM 生成中的重複執行，這個 ID 會是固定的；它天然與模型綁定，不需要自己維護 `call_index`。
* **缺點**：如果重試是發生在「重新請 LLM 生成回答」的階段，模型會產生一個全新的 `tool_call_id`，此機制就會失效。

### 2. 業務邏輯唯一鍵 (Business Logic Key)

不依賴 AI 的狀態，而是根據「業務本身」的規則來定義唯一性。

* **格式**：`{tool_name}:{業務唯一識別碼}`，例如 `refund:{order_id}`。
* **優點**：極度安全。一筆訂單在業務邏輯上通常只能「全額退款一次」。無論 LLM 怎麼發瘋，只要這筆訂單退過款，Redis 就能擋下第二次。
* **缺點**：缺乏彈性。如果業務允許「多次部分退款」，這個 Key 就會誤擋正常的第二次退款請求。

### 3. 參數雜湊 (Payload Hashing)

將 LLM 傳入的所有參數（Arguments）進行 Hash 運算，並結合 Session ID。

* **格式**：`{session_id}:{tool_name}:{MD5(kwargs)}`。
* **優點**：精準判斷「完全相同的操作」。如果 LLM 傳入了完全一樣的退款金額與訂單號，Hash 值會相同並被攔截；如果 LLM 第二次決定退不同的金額，Hash 值改變，就會放行。
* **缺點**：如果參數中包含時間戳記（Timestamp）或隨機字串，Hash 值每次都會改變，導致防護失效。

### 4. 前端請求 ID (Client Request ID)

將生成 Key 的責任推到最源頭（前端 Web/App）。當使用者送出訊息時，前端生成一個 UUID 並一路傳遞到 Tool Call 中。

* **格式**：`{request_uuid}:{tool_name}`。
* **優點**：能完美解決「使用者狂按送出按鈕」導致的重複執行問題。
* **缺點**：需要前端配合修改 API 規格，架構侵入性較高。

---

## 策略比較總結

| 策略 | 適用場景 | 防禦範圍 | 實作難度 |
| --- | --- | --- | --- |
| **對話索引 (原始範例)** | 適合需要嚴格記錄 Agent 執行步驟的系統 | 攔截 LLM 內部重試 | 中 |
| **原生 Tool Call ID** | 使用 OpenAI/Anthropic 等標準工具呼叫 API | 攔截 Orchestrator 網路重試 | 低 |
| **業務邏輯唯一鍵** | 絕對不能重複執行的關鍵財務操作（如：註銷帳號） | 攔截任何形式的重複 | 低 |
| **參數雜湊 (Hash)** | 同一個對話中，允許對不同參數執行多次相同工具 | 攔截相同參數的幻覺生成 | 高 |
| **前端請求 ID** | 網頁/App 使用者可能因為網路延遲而重複點擊 | 攔截使用者端的重複觸發 | 高 (需跨團隊) |
```

- (continuous from above) 如果真的要`re-try.`
```
**不建議將時間戳記直接加在 Key 後面。**

如果改用 `{tool_name}:{業務唯一識別碼}-{time_stamp}`，因為每次呼叫（包含網路波動造成的 100ms 自動重試）的時間戳記都不一樣，Redis 的快取永遠不會命中，**這會讓冪等性保護完全失效**。

針對你提到的兩種情境（**「執行失敗」** 與 **「真的想重新執行」**），標準的架構設計如下：

---

### 情境 1：如果執行失敗了，該怎麼辦？

如果 API 執行失敗（例如網路斷線、第三方金流 500 錯誤），**絕對不能把失敗結果當作成功快取起來**。

你需要使用 **「分散式鎖 + 失敗釋放（Two-Phase Lock）」** 模式。只有成功的結果才存入 24 小時快取；一旦拋出 Exception，就立即刪除鎖，允許下一次重試。


async def request_refund(order_id: str, amount: float):
    idem_key = f"idem:refund:{order_id}"
    lock_key = f"lock:refund:{order_id}"

    # 1. 檢查是否已有「成功執行」的結果
    cached = await redis.get(idem_key)
    if cached:
        return json.loads(cached)

    # 2. 併發防護：搶占執行鎖（防止同一秒內多個請求同時進來）
    acquired = await redis.set(lock_key, "IN_PROGRESS", nx=True, ex=30)
    if not acquired:
        raise Exception("操作正在處理中，請勿重複送出")

    try:
        # 3. 執行業務邏輯
        result = await payment_api.refund(order_id, amount)

        # 4. 成功：存入 24HR 冪等快取，並解鎖
        await redis.setex(idem_key, 86400, json.dumps(result))
        return result

    except Exception as e:
        # 5. 失敗：不做冪等快取，並立即釋放鎖，允許後續重試
        raise e
    finally:
        await redis.delete(lock_key)


---

### 情境 2：人工或系統「真的需要強制重新執行」？

如果業務邏輯改變，或是前一次失敗後確定要人工干預重新觸發，有 3 種標準解法：

#### 1. 改用「嘗試次數 (Attempt / Version)」而不是時間戳記

由 Orchestrator 或人工明確控制版本號，而不是自動帶入隨機時間。

* **Key 格式**：`idem:refund:{order_id}:v2` 或 `idem:refund:{order_id}:attempt_2`
* **優勢**：在 `attempt_2` 的生命週期內，依然享有自動重試防護；但同時又能實現第二次執行。

#### 2. 快取主動失效機制 (Cache Eviction / Force Retry)

在管理後台（或 Orchestrator 邏輯）提供一個「清除冪等鎖」的選項，或在呼叫時傳入 `force_retry=True` 參數：


if force_retry:
    await redis.delete(f"idem:refund:{order_id}")


#### 3. 綁定「業務交易單號」而非「主實體 ID」

如果這是一筆新的退款意圖，應該為這筆「退款請求」生成一個 unique 的 `refund_request_id`，而不是拿 `order_id` 當 Key。

* **Key 格式**：`idem:refund:{refund_request_id}`
* **效果**：同一個 `order_id` 可以產生多次不同的 `refund_request_id`（適合多次部分退款），而每一次的 `refund_request_id` 自身依然具備冪等性。
```


# 20260802
- `AI eng` learning path
  - https://www.youtube.com/watch?v=3ug0e84EwPA
  - https://app.datacamp.com/learn/career-tracks/associate-ai-engineer-for-developers

# 20260730
- vLLM ?
  - **vLLM** 是一個專門為**大型語言模型（Large Language Models, LLM）推論（Inference）**設計的高效能開源框架。它的目標是在相同硬體資源下，讓模型能夠**服務更多使用者、降低延遲，並提升 GPU 利用率**。

> **PyTorch 負責「訓練模型」，vLLM 則專注於「快速提供模型服務」。**
   - 例如，如果你已經有一個 Llama、Qwen、DeepSeek 或 Mistral 模型，使用 vLLM 可以讓它像 ChatGPT 一樣接受大量並發請求，而不會浪費 GPU 記憶體。

- https://pytorch.com.tw/projects/vllm/
- https://vllm.hyper.ai/docs/
- https://ithelp.ithome.com.tw/articles/10356742
- https://yennj12.js.org/yennj12_blog_V4/posts/ai-eng-from-scratch-phase11-part1-inference-serving-zh/

# 20260729

- AI 展
	- https://aitian.dev/
    - https://www.threads.com/@when_ai_?hl=en
	- thread: when_ai

# 20260728
- Taste skill
  - Taste Skill 教學：用 3 個旋鈕減少 AI `網頁`罐頭感（安裝＋實戰）
  - https://www.alphalab.site/taste-skill?fbclid=IwY2xjawTVtdBleHRuA2FlbQIxMQBzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEeQUnUTf2wFMwVMybrKIvAvqBfoUPfdu2eoV9jnycRnUsDjVH-O6UIga361ww_aem_GUUyhdjyqmhqQI8STDSpEA

# 20260727
- Matt Pocock 的 Agent Skill 設計哲學
	- https://blog.aihao.tw/2026/07/25/mattpocock-skills-design-philosophy
 	- https://github.com/mattpocock/skills
    - https://www.aihero.dev/grill-with-docs
```
他把現在的處境叫做 skill hell: 免費的 skill 到處都是，你可以下載、可以自己寫，但你分不出好壞，也不知道它們該怎麼組在一起。缺的不是 skill，是一套判斷 skill 的共用標準。
——
🎯 skill 存在的目的
他的定義是: skill 存在的目的，是從一個隨機的系統裡硬是逼出確定性。
這裡的「可預測」有明確限定: 指 agent 每次走同樣的流程，不是每次產出同樣的結果。一個 brainstorming skill 應該要「可預測地發散」，token 每次都不一樣，但行為不變。
他把整套 skill 對應到四個軟體工程的老問題:
▸ agent 做出來的不是我要的 → grilling session，讓 agent 反過來訪問你
▸ agent 講話太囉嗦 → CONTEXT.md 共通詞彙表。沒有詞彙表要說「course 的 section 裡的 lesson 被『變成真的』的時候會出問題」，有了就只要說「materialization cascade 會出問題」
▸ 程式不能動 → TDD 的 red-green 迴圈
▸ 做出一個大泥球 → 每隔幾天跑一次架構檢查
小編覺得這組對應就是他設計哲學的核心: 他不是在發明 agent 時代的新流程，而是把已經驗證幾十年的工程紀律，翻譯成 agent 讀得懂的格式。
——
🔌 檢查一: Trigger 怎麼被叫起來
只有兩種選擇:
▸ model-invoked: 保留 description，agent 自己決定要不要用。代價是這段 description 每一輪都在 context 裡，這叫 context load
▸ user-invoked: 加上 disable-model-invocation，agent 看不到、叫不動。context load 是零，但你自己就是那個索引，得記得它存在，這叫 cognitive load
最好的一句話是: cognitive load 不是一個要最小化的成本，而是人保有主導權的代價。這跟一般直覺相反，多數人會預設「能自動就自動」。
他自己明顯偏好 user-invoked。理由是每多一個 model-invoked skill 就多一個 context pointer，而 pointer 有機率不被跟隨; 與其想辦法提高命中率，他寧可讓這一整類問題不存在。這也是他跟 superpowers 最大的差別，他的總結是「Superpowers 是給 agent 超能力，我的 skills 是給你超能力」。
代價他也承認: 他自己得記得這幾十個 skill。換來的是把官方那批全裝上 (影片當時 38 個)，跑 /context 只佔 660 tokens。
user-invoked 一多人就記不住，解法是加一個 router skill，內容就是告訴你有哪些 skill、什麼時候用哪個。
還有一條分工規則: user-invoked 可以呼叫 model-invoked，但不能呼叫另一個 user-invoked。所以 user-invoked 是編排層，model-invoked 是可重複使用的紀律層。
——
🧱 檢查二: Structure 內容怎麼排
skill 只由兩種東西組成: steps (照順序做的動作，每步結束在一個完成標準上) 跟 reference (隨時查的定義、規則、範本)。
這些內容排在三層資訊階層上:
▶ SKILL.md 裡的 step
▶ SKILL.md 裡的 reference
▶ 推到外部檔案的 reference，用 pointer 指過去
要不要往下推，判準不是「檔案太長」，而是 branch。一個 skill 如果有多種用法，每種用法就是一條 branch，每條 branch 都會用到的留在本體，只有部分 branch 用得到的推出去。
還有一條很實用: pointer 沒被跟隨的時候，先修措辭。決定 agent 什麼時候去讀、讀得多可靠的是 pointer 的措辭，不是它指向什麼。
——
🗝 檢查三: Steering 怎麼讓它照做
leading word 是他說整場演講最想給的一件事。它是一個已經存在於模型預訓練裡的壓縮概念，你放進 skill 的文字裡，agent 會在思考過程跟輸出裡把這個詞複述出來，複述的同時就改變了行為。
例子: agent 習慣一層一層寫程式，先寫完資料庫層、再寫 API、最後才寫前端。你當然可以寫一長段解釋，但更好的做法是直接用「vertical slice (垂直切片)」這個詞，模型本來就有的先驗會被叫起來。
兩個要點:
▸ 它是可驗證的。去 reasoning trace 裡看 agent 有沒有把這個詞說回來，有就代表有效
▸ 它同時作用在觸發上。所以 description 要用你「真的會講的那些詞」來寫
他 repo 裡把這件事做得很徹底，幾乎每個術語底下都附一行 Avoid，列出不該用的同義詞，確保意思不會被一堆同義詞換來換去而變模糊。
steering 的第二個手段是完成標準，拆成兩個軸: 清晰度 (模糊的標準會讓 agent 宣稱做完就進下一步，這叫 premature completion) 跟要求強度 (決定 agent 願意做多少前置工作)。
他拿 plan mode 當反例，而且說每一種實作都有這個問題: plan mode 有「問澄清問題」跟「產出計畫」兩步，agent 看得到終點是產出計畫，所以問問題那步永遠敷衍。他的解法是拆成兩個 skill，agent 一次只看得到一步。
但順序是先把完成標準寫明確，再考慮拆。而且藏後續步驟只在真正的 context 邊界才有效 (交給人手動接續、或丟給 subagent)，在同一個 context 裡 inline 呼叫，什麼都沒藏到。
還有一個獨立的失敗模式叫 negation: 用禁令引導會有反效果，因為禁令把被禁的行為帶進了 context。他的說法是「不要想大象」，講完這句，大象就是唯一在場的東西。修法是改成正面描述目標行為。
——
✂️ 檢查四: Pruning 刪到不能再刪
no-op 測試:「commit message 要寫得很詳細」「要徹底」「實作要好讀」這類句子對 agent 的行為毫無影響，因為它本來就會這樣做。刪掉試試，輸出沒變，那行就是 no-op。他說 agent 自己寫的 skill 尤其滿是 no-op。
兩個延伸判斷小編覺得比 no-op 本身更有價值:
▸ no-op 是相對於模型的預設行為，不是相對於讀者。所以兩個人爭論某一行是不是 no-op，其實是在爭論模型的預設行為長什麼樣，該用跑一次來解決，不是用辯的
▸ 太弱的 leading word 本身就是 no-op。寫「be thorough」等於沒寫，修法是換一個更強的詞 (relentless)，不是換一種技巧
另外三種讓 skill 變長的原因:
▸ duplication: 重複會不當抬高這個意思在資訊階層上的位階。它剛好是 leading word 的反面，leading word 是刻意重複同一個詞，duplication 是不小心重複了同一個意思
▸ sediment: 多人共同維護的預設結局，每個人都往裡面加，沒人有把握刪別人寫的
▸ sprawl: 每一行都還有效、都不重複，但整份就是太長
——
📏 他的 skill 實際上有多小
grill-me 的全文含 frontmatter 只有 20 個英文字，本體就一行「Run a /grilling session.」。implement 是 70 個字。真正有內容的是被它們呼叫的 model-invoked skill，grilling 全文 136 個字。
但他的長 skill 也確實存在，wayfinder 兩千多字。所以他的標準不是「一律要短」，而是「每一行都得改變 agent 的行為」。
——
🔁 主流程長什麼樣
grill-with-docs → to-spec → to-tickets → implement → code-review
▸ 前三步要在同一個沒中斷過的 context window 裡跑完，不要 compact 也不要 clear。上限約 120k，超過就開始注意力衰退，快到了就換新對話
▸ spec 是終點，tickets 是路線。要改方向時只改 spec、刪掉還沒做的 tickets，不用重寫整份計畫。每個 ticket 剛好一個 context window
▸ code-review 一定跑 subagent。主 agent 剛把那段程式寫出來，會覺得自己寫得很好，改不動也審不動
▸ review 分兩軸而且不合併: 一軸看規範、一軸看需求，並排呈現，不重新排名。因為「完全符合規範但做錯東西」跟「做對東西但違反慣例」都很常見，合併會讓一軸遮住另一軸
▸ effort 從低往高調，不是從高往低。多數人拿到新模型先開高 effort，他認為順序反了: 高 effort 在 benchmark 上划算，但日常任務只是浪費，而且 token 耗越多注意力衰退越快
——
⚖️ 跟主流的 skill 寫法差在哪
小編另外把 Anthropic 官方的 best practices、Anthropic 工程部落格、Perplexity 團隊的維護經驗都看了一輪，放在一起比有三個地方明顯不一樣:
▸ 主流在教你怎麼讓模型選對 skill，他直接把模型觸發關掉。22 個核心 skill 有 13 個關掉，主流程從頭到尾都是你親手叫
▸ 主流用長度決定要不要拆檔案 (官方建議 500 行以內)，他用 branch 決定
▸ 主流傾向持續累加 (Perplexity 的結論是 skill 基本上只增不減)，他把「刪」列為四個檢查項之一
第 3 點是唯一兩邊建議完全相反的。小編覺得差別來自使用情境: Perplexity 的 skill 跑在自家產品裡給模型用、有 eval 撐著、只有工程師會讀; 他的 skill 是你自己每天打指令叫起來的，你也得讀得懂記得住。所以在挑要照誰的建議之前，先想清楚你的 skill 是哪一種。
```

# 20260724
- Openworker
  - https://openworker.com/
  - https://github.com/andrewyng/openworker

# 20260723

- Anthropic Academy 更新了《Claude Code in Action》課程
- https://anthropic.skilljar.com/claude-code-in-action
```

是把「如何讓 Claude Code 跑久一點，又不容易跑偏」整理成一套完整流程。


光是第一章，就整理了長時間任務很實用的 6 個觀念：
1. Plan Mode：先讓 Claude Code 研究程式碼，在唯讀狀態下把計畫、邊界及目標整理好。
2. /compact：壓縮上下文時，可以指定摘要要保留的重點，降低後面慢慢偏題的機率。
3. /rewind：方向走歪時，可以回到 checkpoint，分別還原對話或程式碼，也能從指定位置重新摘要後繼續。
4. /goal：把「完成」寫成可驗證的條件，讓 Claude Code 跨多個 turn 持續處理，直到 evaluator 判定達標。
5. /loop：在 session 保持開啟時，按間隔重跑 prompt，用來輪詢 CI、部署或其他外部狀態。
6. worktree：讓平行 session 使用獨立的檔案樹與 branch，減少同時修改相同檔案造成的衝突。
```

# 20260723
- Open Knowledge Format (OKF)
  - https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf
  - https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/toolbox/mdcode/demo
  - https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing
- `ai-engineering-from-scratch`
  - https://github.com/yennanliu/ai-engineering-from-scratch
  - https://yennj12.js.org/yennj12_blog_V4/search/?q=AI+%E5%B7%A5%E7%A8%8B%E5%BE%9E%E9%9B%B6%E9%96%8B%E5%A7%8B

# 20260722
- https://www.growin.ai/en
- coderabbit UI
  - https://app.coderabbit.ai/settings/repositories
- AI code review tools
  - CodeRabbit、Greptile、Sourcery、PR-Agent、Qodo, gemini, claude ...

# 20260720
- Leetcode wiki
  - https://leetcode.doocs.org/lc/1/#_1

# 20260719
- https://www.facebook.com/share/p/1ApkAK2jKs/
- 原始文章: https://dev.to/.../master-local-fine-tuning-with-gemma...
- Skill 位置: https://github.com/google-gemma/gemma-skills

```
用一個 Skill 就可以在本地微調 Gemma ？！
Google AI 在原本的 gemma-skills 上增加了 gemma-trainer，協助你在自己的本地硬體上訓練與調整 Gemma 模型。
特點如下：
1. 搭配 Unsloth 進行單 GPU 訓練，速度快、記憶體用量低，一般個人電腦就能順利跑起來
2. 它會引導你使用監督式微調（SFT）教模型新知識、直接偏好優化（DPO）對齊使用者偏好，以及獎勵建模（RM）來為回應評分
3. 支援多模態。除了文字，還提供以影像與音訊訓練模型的清楚指引
4. 可快速將模型轉換為 GGUF 等輕量格式，透過 LiteRT-LM 部署到手機或 IoT 智慧裝置上，而且這份技能還會持續更新最新的最佳化訓練技巧
最厲害的是它與 AI Agent 的整合體驗。你不必再手動拼湊訓練流程，只要對 Agent 下達自然語言指令，Agent 就會與你協作：先驗證資料格式、挑選最合適的 LoRA 參數以避免撐爆記憶體、訓練時將資源效率最佳化，最後評估成效並反覆調整。
```


# 20260716
- https://msty.ai/
  - run `chat gpt` with your own model (e.g. ollama.com)
  - https://youtu.be/GWB9ApTPTv4?si=BhSA9joPvh9R2UCI&t=4303
  
# 20260715
- AIO (AI overview)
  - https://wagikg.com.tw/what-is-aio/
  - https://91app.com/blog/what-is-aioverviews/


# 20260713
- 我去了一趟 世界最大的 AI 工程年會 `AI Engineer World's Fair 2026 · San Francisco`
  - https://doc.jocelinho.com/public/aiewf-2026/
  - https://doc.jocelinho.com/public/
- name that UI
  - https://namethatui.com/

# 20260712

- 不負責漲跌GoOptions
  - https://www.facebook.com/gooptions.cc
  - https://gooptions.cc/trend-core-home/
  - https://gooptions.cc/trend-core-features/

# 20260711

- https://github.com/withmarbleapp/os-taxonomy
- https://unwire.hk/2026/07/10/marble-os-taxonomy-open-source/life-tech/school/?utm_id=97758_v0_s00_e0_tv1_a1demo0ecitoxu&fbclid=IwY2xjawS-u_1leHRuA2FlbQIxMABicmlkETJaUkRzakxQT00wYzhsU0VKc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHhV2LNfKBX3YmgqGXrMkoAE-YyyllRmVlS-akGL3VKsCDRL03qfvmQUoacwQ_aem_z9C9bhRIgisgk7olopbSVw

# 20260707

- LiteLLM intro
  - https://youtu.be/-A9Gk6zFU_M?si=XxwtGlFVSPovWGh-
  - https://www.youtube.com/watch?v=PDFbMJuBg5g
  - https://www.youtube.com/watch?v=WyW4Ifu4rSo
  - https://www.youtube.com/watch?v=5jdpRv-WE2A&t=40s

- `LiteLLM` VS `LiteLLM Gateway`
  - https://llmgateway.io/blog/llm-gateway-vs-litellm

````markdown
## LiteLLM 與 LiteLLM Gateway 的差異

雖然 **LiteLLM** 和 **LiteLLM Gateway** 都屬於 LiteLLM 生態系，但它們的定位不同：

| 項目 | LiteLLM | LiteLLM Gateway |
|------|---------|-----------------|
| 定位 | Python 函式庫（SDK） | API Gateway（代理伺服器） |
| 執行方式 | 直接整合到應用程式中 | 獨立部署的服務 |
| 主要用途 | 在程式中統一呼叫不同 LLM | 集中管理所有 LLM API 存取 |
| 使用對象 | 開發者 | DevOps、平台工程師、企業 IT |
| 是否需要部署 | 不需要 | 需要部署 Gateway |

### LiteLLM：統一的 LLM SDK

LiteLLM 是一個 **Python 函式庫**，提供與 OpenAI API 相容的介面，讓開發者可以用相同的程式碼呼叫不同的大型語言模型（LLM）。

例如，您可以使用同一組 API 呼叫：

- OpenAI GPT
- Anthropic Claude
- Google Gemini
- Azure OpenAI
- Amazon Bedrock
- Vertex AI
- Ollama
- 以及其他數十種模型供應商

開發者只需要更換 `model` 名稱，而不需要修改大量程式碼。

**適合情境：**

- 建立 AI 應用程式
- 快速切換模型供應商
- 避免被單一供應商綁定
- 簡化不同 API 的整合工作

---

### LiteLLM Gateway：企業級 API Gateway

LiteLLM Gateway 是建立在 LiteLLM 之上的 **API Gateway**，通常會部署成一個獨立服務。

所有應用程式都不直接呼叫 OpenAI、Anthropic 等模型，而是先呼叫 LiteLLM Gateway，再由 Gateway 決定實際使用哪個模型。

架構如下：

```text
Application A ─┐
Application B ─┼──► LiteLLM Gateway ───► OpenAI
Application C ─┘                      ├──► Claude
                                     ├──► Gemini
                                     └──► Ollama
```

Gateway 可提供許多企業級管理功能，例如：

- API Key 管理
- 使用者驗證（Authentication）
- 存取權限控制（Authorization）
- Rate Limit（流量限制）
- 配額（Quota）管理
- 成本追蹤（Cost Tracking）
- 使用紀錄（Logging）
- 模型路由（Model Routing）
- 負載平衡（Load Balancing）
- 故障切換（Failover）
- 快取（Caching）
- 統一監控（Observability）

---

## 何時使用 LiteLLM？

如果您的需求是：

- 開發單一 AI 應用
- 在程式中呼叫 LLM
- 希望快速切換模型供應商
- 不需要集中管理 API

**LiteLLM 就足夠了。**

---

## 何時使用 LiteLLM Gateway？

如果您的需求包括：

- 多個應用程式共用 LLM
- 多個團隊共同使用 AI
- 需要統一管理 API Key
- 控制使用成本
- 建立企業 AI 平台
- 需要權限、監控與稽核

**LiteLLM Gateway 會是更適合的選擇。**

---

## 簡單比喻

可以將兩者想像成：

- **LiteLLM**：像是資料庫驅動程式（Driver），讓您的程式可以方便地連接不同的資料來源。
- **LiteLLM Gateway**：像是 API Gateway 或反向代理（如 NGINX），所有請求都先經過它，再轉送到後端服務，並在中間進行安全控管、流量管理與監控。

---

## 如何選擇？

| 使用情境 | 建議 |
|----------|------|
| 個人開發、PoC、原型開發 | 使用 LiteLLM |
| 單一應用程式 | 使用 LiteLLM |
| 多個應用共用 LLM | 使用 LiteLLM Gateway |
| 企業 AI 平台 | 使用 LiteLLM Gateway |
| 需要權限管理與成本控制 | 使用 LiteLLM Gateway |
| 希望集中管理多家模型供應商 | 使用 LiteLLM Gateway |

**總結：**

- **LiteLLM** 著重於**程式開發**，提供統一的 API 介面，讓開發者能輕鬆切換不同的 LLM 供應商。
- **LiteLLM Gateway** 則著重於**企業級管理**，提供集中化的 API 管理、安全控管、流量控制、成本監控與模型路由等功能，適合多團隊或大規模部署的環境。
````


 
- AWS - Guidance for Multi-Provider Generative AI Gateway on AWS (LiteLLM)
  - https://docs.aws.amazon.com/solutions/multi-provider-generative-ai-gateway-on-aws/?utm_source=chatgpt.com

- Google agents-cli
  - 別再手刻 Google Cloud 部署腳本！Google agents-cli 讓你的 AI 助理變身部署專家。
  - https://youtu.be/iznAjWlErWA?si=xyWjepWarIysGOYL
  - https://github.com/google/agents-cli

- Flink at Grab
  - https://engineering.grab.com/an-elegant-platform
  - https://engineering.grab.com/safer-flink-deployments
  - https://engineering.grab.com/the-complete-stream-processing-journey-on-flinksql
  - https://jobs.smartrecruiters.com/Grab/744000136146299-lead-platform-engineer-flink

# 20260704
- https://github.com/anthropics/financial-services
```
/earnings-preview（財報前瞻）： 在公司公布財報前，進行情境分析與關鍵數據預測。讓你能提前做好推演，當數據開出來時，立刻判斷是「超預期」還是「低於預期」。
/earnings（財報後更新）： 財報公布後，秒級產出季度更新報告，抓出電話會議與財務數字的核心重點，不用再一頁頁啃幾十頁的原文 PDF。
2. 機構級的「深度研究與論點維護」
建立投資部位不是看線圖就好，背後的「基本面研究」才是持股底氣的來源：
/initiate（首次覆蓋報告）： 產出機構等級的首次覆蓋報告。對一檔新股票進行全面的基本面健檢與估值分析。
/model-update（更新財務模型）： 隨著新數據注入，自動更新 Excel 或量化模型中的財務參數。
/thesis（維護投資論點）： 投資最怕「抱著錯誤的期待」。這個功能可以幫你定期檢視持股核心邏輯是否有變，進行投資論點的動態修正。
3. 每日交易的「靈感與催化劑追蹤」
這組指令最適合用來做為每日盤前準備與選股策略：
/morning-note（晨會筆記）： 快速整理昨夜市場動態，產出今日的交易想法。
/sector（產業研究）與 /screen（選股篩選）： 從宏觀的產業概況到微觀的條件篩選，幫你源源不絕地提供新的投資點子。
/catalysts（催化事件追蹤）： 精準盯緊手工具體股票即將發生的重大事件（如法說會、新產品發表、臨床解盲等），提早卡位行情。
```

# 20260630
- hello interview
  - https://www.hellointerview.com/experience/stories/cmox72jt90duh0eadek0jdgpj
- book of elon
  - https://eugeneintw.github.io/book-of-elon/

# 20260629

- https://github.com/cloudflare/security-audit-skill
  - Cloudflare 開源了他們的 AI 安全稽核系統 — 六階段 Multi-Agent Pipeline 的教科書級範例
```
Cloudflare 開源了他們的 AI 安全稽核系統 — 六階段 Multi-Agent Pipeline 的教科書級範例

Cloudflare 最近開源了一個叫 security-audit-skill 的專案，把他們內部用 AI agent 做安全稽核的系統公開出來。

這是一個「multi-agent + verification loop」的實戰範例，是 Cloudflare 實際在用來找漏洞的系統。

▋ 六個階段的 Pipeline

整個稽核流程分六個 phase：

1️⃣ Recon（偵察）
• 多個平行 research agents 掃描整個 codebase
• 產出 architecture.md：架構圖、信任邊界、輸入端口
• 就像滲透測試的第一步：先搞清楚這個系統長什麼樣

2️⃣ Hunt（攻擊）
• 多個平行 general agents 從不同角度攻擊 codebase
• 七個攻擊面向：injection、access control、business logic、cryptography、feature abuse、chained attacks、wildcard
• 每個 agent 可以再 spawn sub-agents 往更深的地方挖

3️⃣ Validate（驗證）
• 另一批獨立的 agents 嘗試推翻每一個發現
• 找到漏洞的 agent 跟驗證漏洞的 agent 不是同一個——adversarial review 殺掉 false positives
（跟我績效考核系統的 Writer/Scorer 分離是同一個設計原則）

4️⃣ Report（報告）
• 產出 REPORT.md（人看的）+ FINDINGS-DETAIL.md（MEDIUM 以上的詳細追蹤）

5️⃣ Structured Output（結構化輸出）
• 產出 findings.json，符合預定義的 JSON schema
• 用 Node.js 驗證器確認格式正確

6️⃣ Independent Verification（獨立驗證）
• 全新的 agents 逐一比對結構化輸出中的每一個事實宣稱 vs 實際原始碼
• 最後一道防線：確保報告裡說的每一句話都是真的

▋ 設計原則：只報你能 exploit 的東西

這個系統有幾個我覺得非常硬核的原則：

• 「An attacker could theoretically...」不算 finding。「Send this request, get this result」才算。
• 每個發現都要有具體的攻擊情境：誰是攻擊者、做什麼、得到什麼
• Defense-in-depth 的缺失不是漏洞——如果 Layer A 已經擋住攻擊，Layer B 不存在只是 hardening note
• 嚴重度要同時看 likelihood x impact，不是打勾清單偏差
• 多次 run 是 additive——測試顯示單次 run 大約只能找到所有漏洞的一半

▋ 十大反模式（Anti-Patterns）
他們還列了安全稽核報告最常見的十大爛法，幾個我覺得很有感的：

• 把所有偏離 OWASP 的東西都當 bug 報（OWASP 是 checklist 不是 bug list）
• 用「potentially」「theoretically」這種字眼（你要嘛能 exploit 要嘛不能）
• 用十個 LOW 來充報告厚度（三個 MEDIUM 比十個 LOW 有用）
• 不提 codebase 做得好的地方（如果 auth 很扎實就說，這樣你報的問題才有公信力）
• 太快放棄（「有 parameterized queries 所以沒有 SQL injection」是懶結論——去查每一個 sql.raw()）

▋ 為什麼這跟我們之前聊的都有關

如果你有在追我最近寫的文章，會發現這個系統完美對應了我們討論過的每一個概念：

• Multi-Agent：Hunt phase 用平行 agents 從不同角度攻擊
• Verification Loop：Validate phase 用獨立 agent 推翻發現
• 資訊隔離：找漏洞的跟驗證的不是同一個 agent
• Harness > Model：整個六階段 pipeline 就是 harness，模型只是裡面的一顆引擎
• Hill Climbing：多次 run 是 additive，每次讀前一次的 findings.json 來避開已知問題、補充遺漏
``` 

- langfuse score
  - https://langfuse.com/faq/all/what-are-scores
- AWS learning path
  - https://www.ernestchiang.com/zh/posts/2023/aws-learning-path-and-strategy/
- AWS re-invent note
  - https://www.ernestchiang.com/zh/awscategories/
- Nick Hsu：AI 讓做事的成本趨近零，人類只剩 builder 和 seller
  - https://hackmd.io/@JbhlYkBtRJukuvsXMtL6lg/By85ZqJXMx?fbclid=IwY2xjawSu_JBleHRuA2FlbQIxMABicmlkETJmakk4S1VjRnNtQklGYVBMc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHnmv1hsIlPavQm7m8tiVMVIfxdNI9gk2wyWBTYbdTQfDnLr772o3vwbWM2qk_aem_EVfMgOk2x4G2PUASF11Ofg

# 20260623

- Agent sys note
```
Part 1｜從 chatbot 到能做事的 agent
定義 agent 和一般聊天機器人 chatbot 的差別
chatbot 只有"回答錯"的問題，但 agent 會"真的做錯事"
為什麼 agent 一旦能動手做事，就需要一套可控的工作環境
Part 2｜Agent 的工作環境由哪些部分組成？
Agent harness 的整體架構：資料來源、記憶與狀態、工具、執行流程、權限邊界、紀錄與評估
Agent 到底看到了什麼：文件、程式碼、搜尋結果、資料庫與外部系統
好的設計不應該是把所有資料都丟給模型，需要挑出當下真正需要看的內容
Part 3｜Agent 如何一步步完成任務？
從拿到任務到完成任務的完整流程：理解目標、選擇下一步、使用工具、讀取結果、修正方向
自動化程度的取捨：哪些事 agent 可以自己做、哪些要先產生草稿、哪些高風險操作必須有人確認
繼續、停止、還是問人：agent 的決策邏輯
Part 4｜怎麼讓 agent 變得可追蹤、可評估、可控？
為什麼只知道最後結果不夠：記錄 agent 看了什麼、用了哪些工具、做了哪些決定
怎麼判斷 agent 做得好不好：過程是否合理、成本是否可控、有沒有碰到風險操作
最小可行版本：一開始應該先做哪些保護與檢查
```

# 20260622
- 如何避免用 AI 反而學不到東西
  - ExplainThis 全端開發雙週報 #82
  - https://explainthis.substack.com/p/explainthis-82-ai?utm_source=post-email-title&publication_id=1632126&post_id=202802754&utm_campaign=email-post-title&isFreemail=true&r=1f3twe&triedRedirect=true&utm_medium=email


# 20260618
```
Google 剛推出了一個新標準，做 SEO / GEO 的人值得關注。
叫做 OKF（Open Knowledge Format）。
簡單講，它解決一個問題：
AI 理解你的網站，靠爬 HTML。
但 HTML 充滿版型、廣告、導覽列⋯⋯
真正有用的內容，其實只佔一小部分。
OKF 的邏輯是：
與其讓 AI 辛苦解析你的網站，不如直接給它一份「乾淨的知識地圖」。
OKF 的本質其實很簡單：
📁 一個資料夾
📄 每篇文章 = 一個 Markdown 檔案
🏷️ 頂部加幾行 metadata（標題、類型、標籤）
🔗 文章之間互相連結，形成知識圖譜
沒有新語言。沒有 SDK。沒有伺服器。
就是 Markdown + YAML frontmatter。
跟其他標準有何不同？
llms.txt → 告訴外部 AI 爬蟲「你的網站有什麼」
schema.org → 告訴 Google 搜尋引擎「這頁內容是什麼類型」
OKF → 給 AI Agent 一份可直接讀取、可導航的知識包
三者不互相取代，可以同時部署。
現在值得做嗎？
老實說：OKF 今天不會直接帶來流量或 AI 引用。
但有三個理由讓我認為值得現在動手：
1️⃣ Google 親自制定並推動，被 AI 生態採納的機率不低
2️⃣ 部署成本極低——靜態網站幾乎是「放個資料夾」就完成
3️⃣ 跟 llms.txt、Schema markup 一脈相承，做 GEO 本來就該走這方向 See less
```

# 20260606
- Fast MCP
  - https://gofastmcp.com/getting-started/welcome
  - https://youtu.be/XwlVHm3JKWU?si=RmyexnwaILJ5qPMe&t=424

# 20260605
- Claude code `dynamic workflow.`
  - https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code
  - https://moksaweb.com/claude-dynamic-workflows/

# 20260602
- pi.dev
  - https://pi.dev/
  - https://repoinside.com/badlogic/pi-mono
  ```
  Pi.dev（通常稱為 Pi Coding Agent）是一款專為開發者設計的開源、極簡主義 AI 終端編程助手。它的核心設計理念是提供一個輕量級的「骨架」，讓使用者根據自己的工作流程來打造專屬的開發環境，而不是強迫開發者適應複雜的既有框架
  ```

# 20260601
- `AI agent` learning/concept nb, posts
  - https://github.com/yennanliu/ai_experiment/tree/main/fde_nb
  - https://yennj12.js.org/yennj12_blog_V4/tags/fde/
- `AI agent` docs
  - https://docs.cloud.google.com/architecture/choose-design-pattern-agentic-ai-system?hl=zh-tw
  - https://codelabs.developers.google.com/adkcourse/instructions?hl=zh-tw#0
  - https://cloud.google.com/blog/topics/developers-practitioners/building-collaborative-ai-a-developers-guide-to-multi-agent-systems-with-adk
- `AI agent` videos
  - https://www.youtube.com/watch?v=GDm_uH6VxPY&t=8s
  - https://www.youtube.com/watch?v=KZPo15M2DbM&list=PLIivdWyY5sqLNeW9MPxldbbevMEJGMWBG
  - https://www.youtube.com/@googlecloudtech/search?query=agent
- `AI agent` codelab
  - https://codelabs.developers.google.com/s/results?hl=zh-tw&q=Qingyue(Annie)%20Wang

# 20260531
- AI sys design ref
  - https://github.com/yennanliu/ai-system-design-guide
  - https://www.aidaddy.tech/
  - https://bytebytego.com/courses/genai-system-design-interview/introduction-and-overview
- Smoke test
```
Smoke Testing（冒煙測試） 是軟體開發中一種快速、淺層的驗證測試，目的是確認系統的核心功能是否正常運作，值得進一步進行更完整的測試。

這個名稱源自硬體工程：

當新組裝的電子設備第一次通電時，如果沒有冒煙（Smoke），表示至少沒有立即性的重大故障，可以繼續檢查其他功能。

在軟體開發中，意思類似：

先確認系統沒有「明顯壞掉」，再投入時間做完整測試。
```

| 測試類型                | 目的         | 範圍 |
| ------------------- | ---------- | -- |
| Smoke Testing       | 驗證核心功能是否存活 | 很小 |
| Sanity Testing      | 驗證特定修復是否有效 | 小  |
| Integration Testing | 驗證模組間整合    | 中  |
| Regression Testing  | 確保舊功能沒被破壞  | 大  |
| End-to-End Testing  | 模擬完整使用者流程  | 大  |

->
```
Smoke Testing = 軟體版本的「開機檢查」。

它不保證系統完全正確，只回答一個問題：

「這個版本是否具備基本可運作能力，值得繼續測試或發布？」
```


# 20260521
- VS Code Tunnel (coding via remote server)
  - https://vscode.dev/agents
```
VS Code 推出了一個「基於雲端」的「遠端開發」服務，你只要連到 https://vscode.dev/agents 這個網址，就可以讓你透過 VS Code Tunnel 服務連回你的「本機」。等於你人在外面，用公司的電腦，或是公用的電腦，都可以用家裡的電腦進行「開發」任務，也可以透過 GitHub Copilot 擔任 AI Agent 幫你做任何事，更可以開啟 Terminal 下指令，就跟你「在家」完全一樣！😍
這個「網頁版」的 VS Code 讓你從世界各地都能連上，也支援「行動版網頁」，所以手機也能寫 Code 喔！所以，這跟本就是 GitHub 版的「龍蝦」方案了吧？😄 👍
```

# 20260516
- Agent learning steps
  - https://www.facebook.com/share/p/1E8czhBz78/
<p align="center"><img src ="./doc/pic/agent_1.jpg" ></p>
<p align="center"><img src ="./doc/pic/agent_2.jpg" ></p>
<p align="center"><img src ="./doc/pic/agent_3.jpg" ></p>


# 20260515
- Naive RAG
  - https://youtu.be/ea2W8IogX80?si=aGSjT7_DyuhdjhSU&t=2331
<p align="center"><img src ="./doc/pic/naive_RAG.png" ></p>

# 20260513
- How to get token from google email ? (for LLM app)
 - go to `myaccount.google.com/apppasswords`
```
### Gmail App Password setup

1. Enable **2-Step Verification** on your Google account
2. Go to [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)
3. Create an App Password (select app: **Mail**, device: **Other**)
4. Copy the 16-character password into `.env` as `GMAIL_APP_PASSWORD`
```
- RAG/ embeddings intro nb
  - https://github.com/GoogleCloudPlatform/generative-ai/tree/main/embeddings

# 20260512
- Deploy OpenCLaw on `pure` cloud
  - https://github.com/chrysb/alphaclaw
  - https://github.com/garrytan/gbrain
- How to check AI accuracy?
  - https://github.com/yennanliu/til/blob/master/doc/how_check_AI_accuracy.txt

# 20260511
- Airflow AIP 108
  - `AIP-108 Java Task SDK and the Language Coordinator Layer`
  - https://cwiki.apache.org/confluence/display/AIRFLOW/AIP-108+Java+Task+SDK+and+the+Language+Coordinator+Layer
- Harness engineering
  - `Agent = Model + Harness`
  - https://www.facebook.com/share/p/18bkaDCBSm/
```
Agent Harness Engineering：為什麼 AI Agent 的好壞，取決於模型以外的東西，Addy Osmani 這篇文章整理了一個正在成形的概念，叫 Harness Engineering。簡單講就是：一個 coding agent 不是只有模型，而是「模型加上包在模型外面的整套工作系統」。
Addy Osmani 是知名軟體工程師、作家與技術領袖，目前在 Google 擔任 Google Cloud AI 總監。近年以 AI 代理人（AI Agents）開發而聞名於開發者社群，這篇連文章的幾個附圖都是資訊非常多，也一併翻成中文
━━━━━━━━━━━━━━━━━━━━
▍Harness engineering 把這套外層系統當成一個會持續演化的東西。每次 agent 犯錯，都不是單純重跑一次就算了，而是要把那次失敗變成一個永久修正，讓它下次不要再犯同樣的錯。
過去兩年，大家討論 AI 大多都在比模型：哪個最聰明、哪個寫 React 最乾淨、哪個比較不會亂講話。這些當然重要，但它只看到了系統的一半。
模型只是正在運作的 agent 的其中一個輸入。剩下那一整層就是 harness，包括 prompt（你怎麼交代它）、工具（它能用什麼）、context policy（它要記住什麼、忘掉什麼）、hook（自動檢查機制）、sandbox（安全的工作環境）、subagent（分工的小幫手）、feedback loop（做錯後怎麼回來修）、recovery path（出錯後怎麼補救）。它們共同決定模型能不能真的把事情做完。
所以一個普通模型加上好的 harness，常常會比一個強模型加上爛 harness 更穩。越來越多真正有價值的工程工作，不是在選哪個模型，而是在設計模型外面的支撐結構，也就是讓 AI 有一套更好的工作方法。
這個領域現在也開始有名字了。Viv Trivedy ，LangChain 的工程師提出 harness engineering 這個說法，HumanLayer 把 agent failure 視為 configuration skill issue，Anthropic 的工程團隊在談長時間 app design，Birgitta Böckeler 則從使用者端經驗切入。這些討論其實都在指向同一件事：agent 的表現，不只是模型本身，而是整個外層系統一起造成的。
━━━━━━━━━━━━━━━━━━━━
▍什麼是 Harness
Viv Trivedy 給了一個很乾淨的定義：
Agent = Model + Harness
If you're not the model, you're the harness.
也就是說，只要你做的事情不是模型本身，那幾乎都屬於 harness。
Harness 包含所有不是模型本體的程式碼、設定和執行邏輯。單獨一個 raw model 還不是 agent。模型只有在外層 harness 提供狀態、工具執行、回饋迴路和可被強制執行的限制之後，才會變成真正能做事的 agent。
具體來說，harness 包含下面這些東西。原文的技術詞可以先保留，但可以用更白話的方式理解：
System prompt、CLAUDE.md、AGENTS.md、skill files、subagent instructions
概念就是「工作說明書」。它告訴 agent 這個專案怎麼做事、有哪些規矩、遇到哪些情況要怎麼處理。就像新人到公司第一天拿到的 SOP。
Tools、skills、MCP servers，以及它們的工具描述
概念就是「工具箱」。Agent 不是只會聊天，它可以查資料、讀檔案、跑測試、操作瀏覽器、呼叫外部服務。工具描述則像工具上的標籤，告訴 agent 這個工具可以拿來做什麼。
檔案系統、sandbox、headless browser 這類基礎執行環境
概念就是「工作桌和安全實驗室」。檔案系統讓 agent 有地方放資料，sandbox 讓它可以安全地試錯，headless browser 則讓它可以在沒有打開視覺瀏覽器的情況下檢查網頁。
負責啟動 subagent、handoff、model routing 的 orchestration logic
概念就是「分工和派工機制」。什麼時候要叫另一個 agent 來幫忙？什麼時候要把任務交給別人？什麼任務該用哪個模型？這些都屬於 orchestration。
負責 deterministic execution 的 hook 和 middleware，例如 lint check、context compaction
概念就是「自動檢查和自動整理」。例如寫完 code 自動檢查格式，太長的對話自動整理摘要。它們的目的，是把一些不能只靠模型自覺完成的事情，變成系統自動執行。
logs、traces、cost、latency metering 這類 observability 工具
概念就是「監控儀表板」。你要知道 agent 做了哪些事、卡在哪一步、花了多少錢、跑得慢不慢。沒有這些紀錄，就很難知道問題到底出在哪裡。
從核心來看，agent 就是一個會在 loop 裡呼叫工具、觀察結果、繼續往目標前進的系統。白話說，它不是一次回答完就結束，而是像一個工作者：先做一步、看結果、再決定下一步。真正的工程能力，不只在於選模型，也在於設計工具和設計這個工作循環。
這也是為什麼 Claude Code、Cursor、Codex、Aider、Cline 都可以被看成不同的 harness。底層模型可能一樣，但你實際感受到的行為，很大部分是 harness 決定的。
━━━━━━━━━━━━━━━━━━━━
▍重新理解所謂的 Skill Issue
很多工程師看到 agent 做出奇怪的事情，第一反應會怪模型，然後把問題歸類成「等下一代模型變強就會解決」。
Harness engineering 的思維剛好相反。它會先問：這個錯誤是不是可以被讀懂？是不是可以被系統性修掉？也就是說，不是只罵「AI 怎麼又錯了」，而是把錯誤變成下一版系統的改進素材。
Agent 忽略了某個專案慣例，就把規則寫進 AGENTS.md。Agent 執行了危險指令，就寫 hook 去擋。Agent 在 40 步的長任務裡迷路，就把架構拆成 planner 和 executor，讓一個角色負責規劃，另一個角色負責執行。Agent 每次交出來的 code 都壞，就接一個 typecheck 的回饋機制，讓系統自動檢查錯誤，再把錯誤丟回去讓它自己修。
HumanLayer 的說法很直接：這不是模型的問題，是設定的問題（It's not a model problem. It's a configuration problem）。
同一個模型，放在不同 harness 裡，表現可能差很多。把模型放進一個有更好 codebase 工具、更緊的 prompt、更清楚 back-pressure 的環境裡，會把原本沒有被釋放出來的能力打開。
模型理論上能做到的事情，和你實際看到它做到的事情，中間那段落差，很多時候就是 harness gap。換句話說，不一定是「這個人不聰明」，也可能是「工作環境、流程和檢查機制沒有設計好」。
━━━━━━━━━━━━━━━━━━━━
▍Ratchet：每一次錯誤都變成規則
Harness engineering 最重要的習慣，是把 agent 的錯誤當成永久信號，而不是一次性的意外。
如果 agent 送出一個 PR（程式修改提案），裡面把測試註解掉，結果不小心被 merge（合併進正式程式碼），這不是「下次小心」就好。下一版 AGENTS.md 就應該寫清楚：不要註解掉測試，要刪掉或修好。pre-commit hook 應該自動抓出 diff 裡的 .skip(。reviewer subagent 也應該被更新，遇到這種情況就阻擋。白話說，每一次事故都要變成一條檢查清單，而不是只靠人或 AI 記得。
但規則也不是越多越好。Addy 的重點是：限制應該只在你真的觀察到失敗時才加入；當模型變強，某些限制已經不再必要時，也應該移除。
好的 system prompt 裡，每一條規則都應該能追溯到某個曾經發生過的失敗。這讓 harness engineering 不是一套通用框架，而是一個依照特定 codebase（專案程式碼庫）、特定團隊、特定失敗歷史長出來的紀律。
━━━━━━━━━━━━━━━━━━━━
▍從行為往回設計 Harness
設計 harness 最有效的方法，不是先列一堆工具，而是先問：我希望 agent 出現什麼行為？
也就是：
想要的行為 → 為了達成這個行為，需要什麼 harness 設計
每個 harness 元件都應該有明確工作。如果你說不出某個 prompt、hook、middleware、tool 或 subagent 到底在服務哪個具體行為，它就應該被移除。白話說，不要因為看起來很厲害就加功能；每個設定都要能回答「它幫 agent 變好在哪裡」。
這讓 harness engineering 更像產品設計，而不是單純堆設定。好的 harness 不是越複雜越好，而是每一塊都知道自己要解決什麼問題。
━━━━━━━━━━━━━━━━━━━━
▍Filesystem 和 Git：可持久化的狀態
檔案系統是 harness 最基礎的一層。可以把它想成 agent 的工作桌。
模型只能處理塞進 context window 裡的東西。檔案系統讓 agent 有地方讀資料、保存中間產出、卸載暫時不需要塞進 context 的資訊，也讓多個 agent 之間可以協作。
加上 Git 之後，就有了版本紀錄。這很像工作過程中的存檔點：Agent 可以追蹤進度、開分支實驗、保留可比較的變更，也能在出錯時 rollback。
這些東西看起來很基本，但對 agent 來說，它們就是把一次性的文字生成變成可追蹤工作流程的基礎。
━━━━━━━━━━━━━━━━━━━━
▍Bash 和 Code Execution：通用工具層
大部分 agent 都在一種 ReAct loop 裡運作：reason、呼叫工具、觀察結果、再繼續。白話說，就是「想一下、做一下、看結果、再調整」。
與其幫 agent 預先設計每一種可能會用到的工具，不如給它 bash 和 code execution 的能力，讓它能自己組合需要的解法。
這也是為什麼很多 coding agent 對 shell 指令特別依賴。因為 bash 是一種通用工具層，像是給 agent 一組基本工具：可以搜尋檔案、跑測試、轉換格式、檢查輸出、寫小工具，快速把問題拆成可以被執行的步驟。
━━━━━━━━━━━━━━━━━━━━
▍Sandbox 和預設工具
Bash 很有用，但前提是它必須跑在安全環境裡。
Sandbox 提供隔離邊界，讓 agent 可以執行程式碼、檢查檔案、驗證成果，而不會直接傷到主機環境。可以把它想成一個安全實驗室：裡面可以試錯，但不會把外面的正式環境弄壞。
好的 sandbox 不只是安全而已，還會預裝好常見語言環境、測試 CLI、headless browser。這樣 agent 才能自己看到自己做出來的結果，形成 self-verification loop，也就是「自己做完後，自己先檢查一次」。
如果 agent 只能寫，不能跑、不能看、不能驗證，那它很容易停在「看起來完成」而不是真的完成。
━━━━━━━━━━━━━━━━━━━━
▍Memory 和 Search：持續補上知識缺口
模型本身的知識只來自訓練資料和當前 context。Harness 需要用記憶和搜尋去補這個缺口。
像 AGENTS.md 這類 memory file，可以在每次 session 開始時注入專案知識、團隊慣例、過去踩過的坑。這就像把團隊經驗寫成備忘錄，讓 agent 不用每次都從零開始理解環境。
而即時資訊，例如新版 library、最新 API 文件、線上資料，則需要 web search 或 MCP tools。白話說，模型腦中的知識可能過期，所以 harness 要讓它能「上網查」或「接外部資料源」，才能處理最新資訊。
━━━━━━━━━━━━━━━━━━━━
▍對抗 Context Rot
模型有一個現實限制：context window 越塞越滿，推理品質通常會變差。Addy 稱這是 context rot。
Harness 主要用三種方式管理這件事。
第一是 compaction，把舊對話或中間過程整理成摘要，避免 context 爆掉，也避免模型被太多舊訊息干擾。這像是開會到一半先整理會議紀錄，不要把所有逐字稿都攤在桌上。
第二是 tool-call offloading。像 2000 行 log 這種大型工具輸出，不應該整段塞進 context，而是存在檔案系統裡，只保留必要的開頭、結尾和重點。這就像完整資料放進資料夾，桌面上只留摘要。
第三是 progressive disclosure（漸進式揭露）。工具、指令、文件不要一開始全部塞進去，而是在任務真的需要時才載入。這像教新人時不要第一天塞完整本公司手冊，而是在他做到某個任務時，再給對應章節。
━━━━━━━━━━━━━━━━━━━━
▍Long-Horizon Execution：長任務需要結構
長時間、自主執行的 agent 任務，常見兩個問題：太早停下來，以及不會好好拆解問題。這很像人做大型專案時，容易中途以為完成了，或一開始就沒有把工作切成清楚步驟。
Harness 會用幾種結構處理：
Loop 機制會攔截模型想提早結束的行為，讓它在新的 context window 裡繼續朝完成目標前進。白話說，就是系統會問：「你真的做完了嗎？還有沒有驗證？」
Planning 機制會要求模型先把目標拆成 step-by-step plan file，並且在每一步之後透過 self-verification hook 檢查自己的工作。這就像先寫工作清單，每完成一項就打勾並檢查成果。
Split 機制則把「產出」和「評估」拆給不同 agent。因為讓同一個模型自己評自己的作品，天生會有正面偏差。白話說，就是不要讓同一個人又當考生又當考官。
這些設計的目的都一樣：不要只期待模型自己有毅力、自己會規劃、自己會客觀檢查，而是把這些能力結構化到 harness 裡。
━━━━━━━━━━━━━━━━━━━━
▍Hooks 是執行層的強制機制
Hook 的作用，是把「請 agent 這樣做」變成「系統強制這樣做」。這可以想成自動門禁或自動檢查站。
它們會在特定生命週期自動執行，例如工具呼叫之前、檔案修改之後、commit 之前。Hook 可以阻擋危險指令、執行 auto-formatting 來節省 token、跑 test suite、做 typecheck。一般人可以把它理解成：每次 agent 做出關鍵動作前後，系統都會自動檢查一次。
好的 hook 設計原則是：成功時安靜，失敗時大聲。
Typecheck 通過，agent 不需要看到任何東西。Typecheck 失敗，錯誤訊息就直接注入回 loop，讓 agent 自己修正。
這就是 harness 的執行層價值：它不是建議，而是守門。不是提醒 agent「最好不要犯錯」，而是讓某些錯誤根本過不了關。
━━━━━━━━━━━━━━━━━━━━
▍Rulebook 和工具選擇
放在 repo 根目錄的一份 flat markdown file，目前仍然是最高槓桿的設定點。它可以是 AGENTS.md、CLAUDE.md，或其他類似的專案規則檔。
但這份文件應該像飛行員的檢查清單，不應該像一份冗長風格指南。它要短，每一條規則都要是從過去的失敗中賺來的。
工具選擇也是同樣邏輯。10 個職責清楚、描述精準的工具，永遠比 50 個功能重疊的工具更好用。就像工作現場，不是工具越多越專業，而是每個工具都要知道什麼時候用。
還有一個安全問題：工具描述會直接進到 prompt 裡。這代表一個品質很差、甚至有惡意的外部整合，例如未驗證的 MCP server，可能在 agent 開始工作之前，就已經把不該有的指令注入進去。白話說，工具不只是工具，它的說明文字也會影響 agent 的判斷，所以不能隨便接來路不明的工具。
━━━━━━━━━━━━━━━━━━━━
▍生產環境裡的 Harness 長什麼樣子
Addy 用 Fareed Khan 對 Claude Code 架構的估計拆解，來說明成熟 harness 在生產環境裡可能長什麼樣子。
前面提到的概念，幾乎都能在這種架構裡找到對應元件。
Context injection 是知識層，也就是把必要背景資料送進 agent 的地方。Loop state 會放在 memory store 和 worktree isolator 裡，白話說就是保存任務進度、隔離工作區。Destructive-action hooks 藏在 permission gate 後面，也就是危險操作前要先過安全檢查。Subagent context firewall 是多 agent 層的核心，用來避免不同 agent 之間看到不該看的資訊。Tool dispatch registry 則是 MCP servers 和 bash 接進來的地方，可以把它想成工具總機，負責把任務導向正確工具。
也就是說，Claude Code 這類 coding agent 的演進，不只是底層模型變強而已。它的軌跡至少同樣程度是 harness 的演進。
━━━━━━━━━━━━━━━━━━━━
▍Harness 不會變萎縮，只會移動
模型變強之後，harness 不會消失，只會移動。
很容易以為模型越強，外層 scaffolding 就越不需要。但實際上只是某些舊問題變少，新的問題又會出現。
例如新模型讓早期很多 context anxiety 的防護措施變得沒那麼必要。可是模型能力的地板提高之後，原本做不到的任務現在變得可能，這也會帶來全新的失敗模式。
Harness 裡每一個元件，本質上都編碼了一個假設：這件事模型自己做不好。白話說，每個外部輔助設計，背後都在說「這裡不能完全相信模型自己處理」。
當模型進步，過時的 scaffolding 要移除；同時，為了碰到下一個更高的任務邊界，也要建立新的 scaffolding。
━━━━━━━━━━━━━━━━━━━━
▍Training Loop：Harness 也會影響模型訓練
Harness 設計和模型訓練之間，有一個主動的 feedback loop。
Addy 提到，現在很多模型在 post-training 階段，其實會把特定 harness 放在 loop 裡。這會產生某種程度的 overfitting：模型會特別擅長 harness 設計者重視的動作，例如 filesystem ops、bash、subagent dispatch。白話說，模型不只是學一般知識，也會在特定工作環境裡被訓練，所以它會越來越熟悉那套環境的做事方式。
這代表 harness 不是靜態設定檔，而是一個會跟模型一起演化的 living system。
也因此，所謂「最好的 harness」不是抽象上的最好，而是最適合你的任務、你的 workflow（工作流程）、你的失敗模式的那一套。
━━━━━━━━━━━━━━━━━━━━
▍Harness-as-a-Service 正在成形
產業正在從「用 LLM API 寫東西」轉向「用 Harness API 跑東西」。
LLM API 提供的是 completion，也就是「給你一段回答」。Harness API 提供的是 runtime，也就是「給你一套能執行任務的工作環境」。
現在很多 SDK 已經把 loop、工具管理、context management、hook、sandbox 都包好了。工程師不一定要從零打造 orchestration，而是可以選一個 harness framework，設定核心模組，然後把心力放在自己領域的 prompt 和工具設計上。
這也讓 troubleshooting 變得比較可規模化。你不是每次都重造一套 agent 架構，而是在一個拆分良好的 configuration surface 上調整。白話說，以後做 agent 可能比較像調整一台機器，而不是每次都從零打造整座工廠。
━━━━━━━━━━━━━━━━━━━━
▍接下來會往哪裡走
Addy 的觀察是：現在排名前面的 coding agents，看起來彼此之間的相似度，甚至比它們底下使用的模型還高。
模型不同，但 harness pattern 正在收斂。整個產業正在快速辨認出：要把生成式文字變成可交付軟體，到底需要哪些真正承重的 scaffolding。
下一步更有趣的問題會超過單一 agent。例如多個 agent 並行協作、agent 自己分析自己的執行軌跡來修正 harness 層問題、以及環境能根據任務即時組裝工具。
最後，harness 會越來越不像靜態設定檔，而更像 compiler。白話說，它不只是放幾條規則給 agent 看，而是會根據任務，把工具、流程、限制和檢查機制組裝成一套可執行的工作系統。
ddy 也補充，如果你正在找 agent harness framework，可以看看 Fred K. Schott 做的 Flue。它顯然也受到這篇文章早期版本的啟發
```


# 20260510
- 3 main Agentic framework
  - `LangGraph, AutoGen, CrewAI`
  - https://brianjhang.com/ai/trends/ai-agent-frameworks-battle-2025/
- CrewAI
  - https://github.com/crewAIInc/crewAI
  - https://docs.aws.amazon.com/zh_tw/prescriptive-guidance/latest/agentic-ai-frameworks/crewai.html
```
CrewAI 是一種開放原始碼架構，專門專注於自動多代理程式協同運作，可在 GitHub 上取得。它提供結構化方法來建立專業自主代理程式團隊，以協作解決複雜的任務，而無需人工介入。 CrewAI強調以角色為基礎的協調和任務委派
```
- serpapi API key
  - https://serpapi.com/
```
Serper API Key 是使用 Serper.dev 服務的唯一識別碼，這是一個專門用於快速、低成本獲取 Google 搜尋結果的 API 工具。它常被開發者用來為 AI 代理（如 LangChain、n8n）賦予即時上網搜尋的「眼睛」和「手腳」
```
- Needcode AI coding interview
  - https://neetcode.io/practice/ai-coding
- Claude code context management example:
  - https://www.facebook.com/share/p/14dqDFJHGjA/
```
上回談個人化 Context 的重要性, 其實這觀點用在開發上依然有效｡ 我手上的一個專案, 花了點心思, 把所有的 Context 都集中起來放在同一個 Git Repo, 所有無法直接用理想結構放進 Repo 的資訊, 一律用 Coding Agent ( 其實我們是用 Claude Code, 不過任一套 Coding Agent, 例如 Codex 其實都可以, 以下通稱 Coding Agent ) 處理後再歸檔, 而所有的作業 (開發, 維運) 就用最理想的 Context 為主軸來進行, 若這些資訊有需要對外交流溝通或協作的, 也比照同樣方式靠 Coding Agent  轉換為需要的結構再拿出來｡
從結果來看, 這做法最佳化了中間階段的開發與維運等需要 code / docs 交互作用的部分, 隨時讓兩者都處於最佳狀態, 而各種資訊的進出 (requirement, infrastructure, tech stack 選擇, issue tracking, report / presentation ...) 乍看之下好像多花了些資源在處理, 實際上這些都把不同角色間的 "資訊傳遞" 過程都省掉了｡
別以為只是把規格文件擺在 /docs 而已, 所謂的流程簡化, 改變的是過去習以為常的 "文書處理", 我舉幾個案例:
1. 系統分析設計:
會議上談了一些需求, 我能同時理解商業需求跟技術規格, 於是我會後就開了 coding agent, 把會議上的決議, 直接產成 spec + scenario 放到 git repo, 對於 developer 可以直接看 spec, 對於 product owner / ux designer 可以直接看 scenario, 對我 (architect) 可以隨時核對 spec + scenario 是否一致
2. 系統開發:
開發人員對同一個 repo, 一樣把 coding agent 開起來, spec 早就到位了, 別的會議談過的 tech stack 等等技術選擇相關資訊也到位了, 可以立即開發 (後面的事情大家都很熟了, 略過)
3. 架構溝通:
我需要定期摘要架構上的進展, (也包含我沒親自經手的技術細節) 做成報告或簡報在其他場合說明, 這時相關資訊其實都到位了 (架構, 需求, 進度, code, spec ...), 因此我要的內容也是一樣, coding agent 開起來, 把我需要的方向說明一下, slide 的 agenda / item content 就出來了, 必要時我直接看到對應的 source code 來求證也沒問題.
4. 專案需求與進度溝通:
對於 Product Owner, 做法也是一樣, 需求, 產出, 測試結果, Issues 等待處理事項, 以及 roadmap 都在裡面了, 當 PO 需要產出特定需要的溝通素材時, 也是花一些 token 就能夠搞定, 而且整理這些素材的來源都是第一手資訊 (你只要 git pull 就可以拿到最新狀態了), 比起其他資訊系統, 你掌握的資訊更正確也更及時｡
5. 就連維運, 本來需要開發一些小工具或是 CLI 來處理, 也因為 Context 高度集中, 有些簡單的任務開 coding agent 出來處理就解決了, 需要預先準備 CLI / scripts 也是一樣做法
整套方法執行下來, 我的感想是開發其實跟大家差不多, 我們用 ai coding 並沒有特別快, 然而最有感的差別在於: 我們少掉很多溝通跟協作的浪費, 也少掉很多為了資訊傳遞做的白工... 
歸納成心得, 有這幾點:
1. Core Context:
軟體開發最重要的 Context 就是這些東西 ( requirements, specs, architecture, infrastructure, source code, tests ... ), 務必把他照顧好, 這是最核心的原則
2. 用 Coding Agent 做資料進出的操作介面:
照顧好 context 的方法, 資訊進出這個 repo, 都統一用同樣的工具 ( claude code ) 用一樣的組態來處理, 進去的資料會有一致的規範, 拿出來的資料可以按照你期待的方式調整｡ 在這做法中, 資訊會用最有效率的結構來儲存 ( markdown + link ), 以 "使用" 最佳化的方式, 遠比以 "收集" 最佳化的方式更有效率
3. 省下資訊交接與移轉的浪費:
各種文件的 "交接" 以及 "移轉", 這些是過去人跟人協作最花時間的部分, 過去為了不同的目的跟對象, 我們必須寫許多內容類似但是不同格式的文件, 現在受惠 LLM 對文字的理解, 這些問題都可以靠工具與模型來解決了｡甲要理解問題, 寫成文件 (ex: PRD) 後給 乙, 乙 讀完文件再轉成另一種形式的文件 (ex: SD 文件) 給丙, 這些很浪費人力的流程, 在這架構下不再需要存在了｡
重複上一篇的結論: 
各種使用 AI 的場景, 重要的就三件事, 分別是 LLM x Agent Harness x Context, 而前兩者你大可以花錢選市面上最好的來用, 唯獨第三點 (Context) 你得自己準備, 如果品質不好, 這沒辦法假手他人的｡ 短期來看, 掌握工具是必要的, 但是長期來看, 好好的治理你專案相關的各種 Context 才是最關鍵的差異
```

# 20260508
- https://voidzero.dev/
  - good UI design
- awesome-LangGraph
  - https://github.com/von-development/awesome-LangGraph
   

# 20260507
- Run OpenCLAW on AWS
  - https://github.com/openabdev/openab/blob/main/docs/refarch/aws-ecs-fargate-spot.md
  - https://github.com/openabdev/openab
  - https://www.facebook.com/share/p/1CEuvA4XTr/
- PTT Scraping strategy
  - https://github.com/yennanliu/WebScraping2/blob/main/doc/ptt/scraping_strategy.md
    

# 20260506
- AWS `bedrock agent` examples (amazon-bedrock-agent-samples)
  - https://github.com/awslabs/amazon-bedrock-agent-samples

# 20260505
- Andrej Karpathy: From Vibe Coding to Agentic Engineering
  - https://youtu.be/96jN2OCOfLs?si=Az2tcmd1sClDRRVr
- Agent build tool ref
  - https://github.com/yennanliu/ai_experiment/blob/main/ref/agent_ref.txt
- Obsidian intro
  - https://www.techhanlin.tw/obsidian-what-is-note-app/
- 科技翰林院怎麼用 Claude Code 終端機？8 個實戰設定全公開
  - https://www.techhanlin.tw/claude-code-workflow-8-settings-guide/?fbclid=IwY2xjawRmdxJleHRuA2FlbQIxMABicmlkETFzZEhMQmVxUWJOeG5ETmZWc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHlGAIagzp-TQ5cVYhh9Xm8dqJOAiJjxoWxxW4ktcDW2m9MF9kbpQ7Kxu1bbX_aem_u7OblM7FQ5zrKyGE3mJj8A
- Openclaw `202604` update
  - 用 Anthropic API Key 接龍蝦不會被封帳號，這是 Anthropic 官方認可的做法。會被封的是拿 Claude 訂閱（Pro/Max）的 `OAuth token` 去餵第三方工具。
  - https://www.techhanlin.tw/openclaw-april-2026-update-claude-code-tutorial/

# 20260503
- AI coding terms
  - https://ai-dict.gh.miniasp.com/
- HyDE (Hypothetical Document Embeddings，假想文件嵌入)
  - (RAG advanced optimized tech)
  - https://ywctech.net/ml-ai/beyond-naive-rag-query-transformation/
  - https://learn.microsoft.com/zh-tw/azure/architecture/ai-ml/guide/rag/rag-information-retrieval

# 20260502
- 從會聊天的 AI，到能交辦工作的 Agent (Asgard AI Workshop)
  - https://asgard-ai-platform.github.io/asgard-slides/asgard-ai-agent-workshop/?fbclid=IwY2xjawRioQlleHRuA2FlbQIxMABicmlkETFmemJtVUNpUU5FeENSdDdHc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHsZ-4S0xFxtYZW_sXWTPFsoiO32flkUnzqwhCcKpKv5sLw-SNCif0IcVyJA9_aem_5Z4091AwhwUAC1Fqfge1nA#1
  - progress: `done`
 
<p align="center"><img src ="./doc/pic/six_part_agent_sys.png" ></p>
<p align="center"><img src ="./doc/pic/mcp_cli_a2a.png" ></p>
<p align="center"><img src ="./doc/pic/team_context_rag_harness.png" ></p>

<p align="center"><img src ="./doc/pic/mcp_vs_cli.png" ></p>
<p align="center"><img src ="./doc/pic/a2a.png" ></p>
<p align="center"><img src ="./doc/pic/a2a_in_practice.png" ></p>
<p align="center"><img src ="./doc/pic/skill_pkg.png" ></p>

<p align="center"><img src ="./doc/pic/claude_plugin_1.png" ></p>
<p align="center"><img src ="./doc/pic/claude_plugin_2.png" ></p>
<p align="center"><img src ="./doc/pic/skill_mcp_workflow.png" ></p>

<p align="center"><img src ="./doc/pic/6_layers.png" ></p>
<p align="center"><img src ="./doc/pic/plugin_workflow_skill.png" ></p>
<p align="center"><img src ="./doc/pic/quality_metric.png" ></p>
<p align="center"><img src ="./doc/pic/cost_economics.png" ></p>
<p align="center"><img src ="./doc/pic/prod_checklist.png" ></p>
<p align="center"><img src ="./doc/pic/agent_task_example.png" ></p>
<p align="center"><img src ="./doc/pic/outlook.png" ></p>
<p align="center"><img src ="./doc/pic/take_home_map.png" ></p>



# 20260501
- Hyper：跨平臺的酷炫 Terminal
	- https://hyper.is/
		- https://noob.tw/hyper/

# 20260430
- awesome LLM apps
  - https://github.com/icefort-ai/awesome-llm-webapps
  ```
  Perfect! Here are **practical, real-world LLM backend application examples**:


| Repository | Use Case | Best For | Link |
|---|---|---|---|
| **Continue** | AI code assistant like GitHub Copilot (IDE plugin) | Private coding helper integrated into VSCode/JetBrains | [continuedev/continue](https://github.com/continuedev/continue) |
| **Tabby** | Self-hosted Copilot alternative for code completion | On-premise coding assistant, multiple IDE support | [TabbyML/tabby](https://github.com/TabbyML/tabby) |
| **Open Interpreter** | Execute code via LLM, automate tasks, coding workflows | Interactive LLM that runs/modifies code in your shell | [OpenInterpreter/OpenInterpreter](https://github.com/OpenInterpreter/OpenInterpreter) |
| **OpenAI Issue Labeler** | GitHub issue processing, classification, auto-labeling | Ticket automation system | [openai/openai-issue-labeler](https://github.com/openai/openai-issue-labeler) |
| **github-issue-gpt-bot** | GitHub issue response automation with LLM | Intelligent ticket processing bot | [emptycrown/github-issue-gpt-bot](https://github.com/emptycrown/github-issue-gpt-bot) |
| **CodeGeeX** | Multi-language code generation and completion | Self-hosted code generation backend | [THUDM/CodeGeeX](https://github.com/THUDM/CodeGeeX) |
| **LangChain + RAG Examples** | Document processing, chatbots with knowledge base | Building private document Q&A systems | [langchain-ai/langchain](https://github.com/langchain-ai/langchain) |
| **Haystack** | Advanced RAG pipelines, document processing | Enterprise document search & QA systems | [deepset-ai/haystack](https://github.com/deepset-ai/haystack) |
| **llama-index** | Index and query custom data with LLM | Connect LLM to your own database/documents | [jerryjliu/llama_index](https://github.com/jerryjliu/llama_index) |


# 20260425
- Agentic engineering
  - https://youtu.be/PVceSqzp8sY?si=fOZWLOZNlJ3gbKSI
  - https://yu-wenhao.com/zh-TW/blog/agentic-coding-guide/

# 20260423
- Google Gemini 團隊主管 Addy Osmani 主導開源的 Agent Skills 專案
  - https://github.com/addyosmani/agent-skills
  - https://www.facebook.com/share/p/1CEgrCKGzW/
- RBAC VS ABAC?
  - 角色型存取控制 (Role-Based Access Control,RBAC)
  - 屬性型存取控制 (Attribute-Based Access Control, ABAC)
  - https://www.sailpoint.com/zh-hant/identity-library/rbac-vs-abac-whats-the-difference
- EKS (K8S at AWS) 如何管理權限
  - https://docs.aws.amazon.com/zh_tw/eks/latest/best-practices/identity-and-access-management.html
  - https://zhuanlan.zhihu.com/p/458462186
- JWT 內容物
- Claude skill intro/demo - zh
  - https://www.youtube.com/watch?v=qH5urefmSyk

# 20260421
- install codex CLI
  - https://developers.openai.com/codex/cli

# 20260420
- System Design School - practices
  - https://systemdesignschool.io/problems
- Resource-estimator (sys design)
  - https://systemdesignschool.io/resource-estimator

# 20260418
- Claude code saving token tips:
```
- 一個任務一個 session — 話題切換後，舊對話歷史變成每輪付費的噪音。新任務開新 session，舊 session 讓它留著。
- 批量提問，一次說完 — 「幫我整理這個檔案，列出重點，建議標題」一條訊息搞定。拆成三條 = 三次完整上下文重傳。
- 主動 /compact — 完成一個子任務就手動壓縮，附上你想保留的重點。不要等系統自動壓縮把重要東西丟掉。
- 給精確路徑，不要讓 AI 猜 — 「讀 src/services/auth.ts」比「幫我找處理登入的檔案」省很多。模糊描述會觸發多輪搜索，每輪都是一次 API 呼叫。
- 認真寫好 CLAUDE.md — 這份檔案每次對話都會被載入，第一輪付寫入費（貴 25%），之後每輪只付一折。5,000 token 的 CLAUDE.md 對話 20 輪，比每次手動提供同樣的資訊省將近 90%。你的 CLAUDE.md 還只有一行「請用繁體中文回答」嗎？
--
這次的學習讓我更確信一件事：AI 工具的成本管理，本質上是一個操作紀律的問題，不是技術問題。
你不需要看懂 Transformer 的注意力機制，也不需要讀 Claude Code 的原始碼。你只需要知道三個原則：
保持穩定 — 不要頻繁切模型、改設定、開關 session
前期投資 — 花時間寫好 CLAUDE.md，後面每一輪都在回收
控制增長 — 一任務一 session，主動壓縮，別讓上下文無限膨脹
同樣的 Max 套餐，操作習慣對了，可以多撐 3-5 倍。這不是省 token，是讓每一塊錢花在刀口上。
如果你的團隊正在導入 AI 工具，比起「要不要買更貴的方案」，更該先問一個問題 — 我們有 AI 使用的 SOP 嗎？
PS. 有人用 tmux 每 55 分鐘自動送一句「我斷線了嗎？」來幫快取續命。這大概是我見過最節儉的 keep-alive 方案了。
```

# 20260413
-  run chrome MCP
```bash
# V1
 /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --remote-debugging-port=9222


# V2
  /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
    --remote-debugging-port=9222 \
    --user-data-dir="$HOME/Library/Application Support/Google/Chrome"
```

# 20260412
- block - `From Hierarchy to Intelligence.`
  - https://block.xyz/inside/from-hierarchy-to-intelligence
  - https://www.facebook.com/share/p/14bdRibHDfz/
```
以下是該文章的**繁體中文重點摘要**（精簡且有結構）：

---

## 一、核心論點

這篇文章（由 Jack Dorsey 等人撰寫）主張：

👉 **企業的本質問題是「資訊流動」問題**
👉 **傳統「階層式組織」本質上是用來傳遞資訊的機制**
👉 **AI 的出現，讓這種階層不再必要**

過去公司用「管理層」來傳遞與整合資訊，但未來可以由 AI 系統取代。 ([Project Flux][1])

---

## 二、歷史脈絡：階層為何存在？

文章回顧約 2000 年的組織演化：

* **羅馬軍隊**：建立多層級指揮（8 → 80 → 5000人）
* **普魯士參謀制度**：出現「中層管理」專責資訊處理
* **鐵路公司**：導入第一個企業組織圖
* **泰勒科學管理**：強化分工與效率
* **矩陣組織 / 現代企業**：試圖平衡複雜性

👉 核心限制：

* 一個人只能有效管理 **3～8 人**
* 規模越大 → 層級越多 → **資訊流變慢**

👉 所有組織創新，其實都在試圖解這個問題，但一直沒成功 ([CodeNote][2])

---

## 三、關鍵突破：AI 改變「資訊路由」

文章的關鍵轉折是：

👉 **AI 可以直接處理與同步整個公司的資訊**

因此：

* 不再需要人類層層傳遞資訊
* 可以用「系統」取代「管理階層」

這讓企業有機會從：

> 階層（Hierarchy） → 智能系統（Intelligence）

---

## 四、Block 提出的新組織模型（4 層架構）

### 1️⃣ Capabilities（能力模組）

* 基礎金融能力（支付、貸款等）
* 不直接面向使用者

### 2️⃣ World Model（世界模型）

* **公司模型**：掌握內部運作狀態
* **客戶模型**：基於交易數據理解用戶

👉 取代「管理者掌握情況」的角色

---

### 3️⃣ Intelligence Layer（智能層）

* 自動組合能力來解決問題
* 主動提供解決方案（不是等需求）

👉 重點：

* **產品 roadmap 由「系統失敗」自動產生**
  （哪裡做不到 → 就是下一步要做什麼）

---

### 4️⃣ Interfaces（介面）

* 如 Cash App、Square 等
* 只是「交付渠道」，不是價值核心

---

## 五、組織角色的改變（無中層管理）

傳統：

* Manager = 傳遞資訊 + 做決策

新模型只剩三種角色：

### 1. IC（個人貢獻者）

* 專業執行者
* 直接根據系統資訊做決策

### 2. DRI（直接負責人）

* 負責特定問題（短期、跨部門）
* 有權調動資源

### 3. Player-Coach（教練型角色）

* 一邊做事、一邊培養人才
* 不負責資訊傳遞

👉 **中層管理基本被移除**

---

## 六、「邊緣（Edge）」的重要性

人類不再負責資訊傳遞，而是：

👉 在 AI 無法觸及的地方發揮作用，例如：

* 判斷與直覺
* 文化與信任
* 高風險決策
* 倫理問題

👉 人變成「接觸現實的邊緣節點」

---

## 七、關鍵運作邏輯

新型企業運作方式：

* AI 持續更新「公司與客戶模型」
* 自動組合解決方案
* 發現缺口 → 自動生成 roadmap
* 人類負責例外與高層判斷

👉 本質是：

> **公司變成一個「智能系統」而不是「人類組織」**

---

## 八、結論

文章的最重要一句話可以總結為：

👉 **AI 不是讓公司更有效率，而是讓公司「變成另一種東西」**

如果公司沒有建立「深度理解（world model）」：

* AI 只會變成成本削減工具

但如果有：

* AI 會成為企業的核心競爭力與運作方式 ([Block][3])

---

## 一句話總結

👉 **傳統公司是「人＋階層來傳遞資訊」，未來公司是「AI 系統直接理解與協調」，人只負責關鍵決策與現實接觸。**
```

# 20260410
- Harness Engineering (AI)
  - https://youtu.be/3DlXq9nsQOE?si=tHNZEqiWMduOdeqC
- DP `0/1 knapsack counting`
  - https://yennj12.js.org/CS_basics/cheatsheets/dp.html#ultimate-cheat-sheet-when-to-use-which-pattern
  - https://yennj12.js.org/CS_basics/cheatsheets/dp.html#template-4-0-1-knapsack
  - LC 494

# 20260408
- career-ops
  - https://github.com/santifer/career-ops
- 用 Claude Code + GitHub Copilot Review 打造 AI 驅動的開發流程
  - https://blog.wu-boy.com/2026/03/ai-driven-development-with-claude-code-and-github-copilot-review-zh-tw/?fbclid=IwY2xjawRCgqdleHRuA2FlbQIxMQBzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEejKXQqMT7_fJ6tnd0JEY6D_cl24ek_9YIeFK-aTdW7Y42i_9nfXdhMT-cWqc_aem_6t5KWy8hP4OjYpafu6qFLA

# 20260406

```
Chrome迎來大更新，Chrome 146 最新版，在網址列輸入 chrome://inspect/#remote-debugging，打開遠端偵錯開關。然後給 Claude Code 加一行 MCP 配置：
claude mcp add chrome-devtools -- npx chrome-devtools-mcp@latest --autoConnect
重啟 session，Claude 就直接接管你目前的 Chrome 了。
不是開啟一個新的無頭瀏覽器，不是類比點擊——是你正在登入的那個瀏覽器，你所有的 cookie、session、後台權限全都在。
• "登入我的 GitHub，把所有 star 超過 1000 的 repo 整理成一份表格"
• "打開我的 Google Analytics，告訴我昨天流量最高的 3 篇文章"
• "去我的 Twitter 後台，把過去 7 天點讚數最低的 5 條推文刪掉"
• "幫我檢查一下我的 Stripe 後台，有沒有昨天的退款請求沒處理"
這些任務的共同點：需要登入、沒有公開 API、以前只能手動做。現在扔給 Claude 就行。
```

# 20260403

- https://www.youtube.com/watch?v=krdrkl38nRw&t=329s

```
Block（Square / Cash App / Afterpay 母公司）2月做了40%的裁員
，減少了4000人，上了新聞。
看到Block高層的專訪，太精彩了！趕快抓主要論點出來！一起打造未來，他們看到了什麼？建議按讚留友看，Youtube連結放留言中
--------------
why?
答：
2024 年底到 2025 年初，內部觀察到「少數上手 AI 工具的工程師」生產力可達 10–100 倍，傳統「人數 vs 輸出」的關聯在短時間內被打破。
---
how?
答：
Block 在 Q1 以「AI 時代一個理想組織應該長什麼樣」為出發點，自上而下重新設計組織，而不是單純用財務目標去倒推裁員比例。
----
who?
答：減幅超過 40%，重點集中在產品與開發端；合規、法遵等風險較高區塊幾乎不動，以確保系統穩定和監管關係。
---
so what?
答：新的組織與工作方式
從傳統 BU + 階層制，改成功能型、以 小 squad 為單位：1–6 人一組，可以在不同產品之間流動，取代過去「一個大團隊綁在一個產品線」的模式。
大幅減少管理層級與會議數量（減 70–80%），讓 PM / 設計 / 工程師都直接「自己 push PR」，回到「回頭寫程式、直接 shipping」的文化。
真實的日常變成「同時管理 10–20 個 AI agent 背景跑任務」，人類改成在多個 PR / output 之間來回審查、調整、合併，而不是線性流程。
----
how?
答：內部 AI 基礎設施：Goose、G2、Builder Bot
Goose：內部的 agent harness，模型不可知（支援 Anthropic、OpenAI、開源等約 120 種），大量自動化工作流都透過 Goose 路由。
G2：內部「agentic operating system」，讓任何員工可以把可確定的流程變成自動化 agent，串接到業務與營運流程裡。
Builder Bot：會自動寫 code、開 PR 並 merge；複雜功能有時可完全自動完成，更多時候做到 80–90%，最後 10% 由具備 domain context 的人類收尾。
客戶服務、風控、合規、營運等所有「判斷相對可制度化」的 queue work 正被大量自動化，短期仍強調「human in the loop」，但長期預期 agent 會比大規模人力更好更穩。
產品層：從靜態 UI 到生成式 UI
Block 已從 BU 結構改為跨品牌的平台：金融平台、業務平台等，都同時服務 Square、Cash App、Afterpay，讓 AI 能在整個生態系共用底層能力。
Moneybot（偏「口袋 CFO」）與 Manager Bot（偏商家營運助理）都建構在 Goose 之上，可以主動出擊、讀取數據、為用戶採取動作。
----
future
答：Block 把未來界面形態定義為 Generative UI：
每個人的 Cash App / 管理介面都會依實際需求動態生成，不只是一點個人化，而是「畫面與互動是即時生成」。
例如 Moneybot 會即時產生你的消費圖表與視覺化，但這些 chart 並不是事先寫死在前端程式碼中。
Manager Bot 可依餐廳老闆要求，自動生成排班＋簡訊通知系統的 app，UI/flow 不是硬編碼，而是在 runtime 被生成。
這帶來巨大的 QA 挑戰：如何在數千萬使用者都看到不一樣、且非決定性的 UI 時，保證安全與品質。
----
護城河在哪？
答：他們眼中的 moat 與長期觀點
短中期的護城河仍包括：分發與網路效應（數千萬活躍用戶難以「vibe code」出來）、監管與牌照、硬體佈局等。
真正長期的 moat 在於「對某些難以被他人理解的現象有獨特、持續加深的理解」，並能用 AI 工具高週期迭代這份理解。
Block 正在建構「公司本身的 world model」：
一方面是對客戶與經濟行為的深度模型。
另一方面是對 Block 自身（價值觀、指標、優先順序）的 markdown 式描述，再配合像 Builder Bot 這種 agent 不斷迭代實驗與 shipping。
當迭代週期從「幾個月做出一個 feature」變成「一天跑上百、上千次 loop」，公司就變成一個可快速自我改善的智能系統；若一家公司說不出自己獨特理解的是什麼，就有被「vibe coded 掉」的風險。
```


- https://github.com/garrytan/gstack

```
【YC 執行長開源他的 Claude 工作流，一人獨幹 60 萬行程式碼】
​把 AI 當成 23 個人的虛擬開發團隊，
​這是矽谷頂規的自動化開發 SOP，現在直接免費開源給你抄。
​
​Y Combinator 執行長 Garry Tan，
​釋出他的秘密武器「gstack」。
​他靠這套工具包，在兼顧 YC 全職工作的同時，
​60 天內寫了超過 60 萬行 production 級的程式碼。
​
​▋把空白對話框，變成軟體加工廠
​多數人用 Claude，
​只是給一段空白 Prompt 讓它自由發揮。
​Garry Tan 把 Claude Code 模組化，
​掛載了 23 個專門的虛擬角色。
​
​包含負責打槍創意的 CEO，
​鎖定軟體架構的技術主管，抓 Bug 的 QA，
​甚至是管控部署的 Release Manager。
​這套系統強迫 AI 照著「思考 → 規劃 → 開發 → 測試 → 部署」的正規流程跑。
​
​▋拒絕盲目開發，開工前先過 /office-hours
​這是這套系統最精準的設計：
​它拒絕當唯命是從的打字機。
​
​執行 `/office-hours` 指令，
​它會像個真正的技術幕僚來質疑你的需求。
​
​「你說你要寫一個日曆 App，但你其實需要的是數位秘書。」
​
​它會收斂你的發散思維，幫你把三個月的專案，
​硬是砍到只剩明天就能上線的 MVP，然後才開始出架構圖。
​
​▋多重審查防呆：不再陷入跟 AI 的除錯地獄
​自己手刻過專案就知道，AI 一但寫錯，
​修 Bug 的過程比重寫還痛苦。
​而在 gstack 的標準流程裡，
​有 `/plan-eng-review` 把關防呆，
​
​還有 `/qa` 指令讓 AI 直接開真實瀏覽器手動點擊測試，
​最後甚至得用 `/ship` 確認測試覆蓋率提升了才能合併。
​這套防護網，大幅減少了人類替 AI 擦屁股的時間。
​
​▋只要 30 秒，直接裝進你的電腦
​安裝超級簡單，這套系統基於標準化設計，
​不論你是用 Claude Code、Codex，
​Gemini CLI 還是 Cursor 都能用。

​裝完後，在你的專案底下輸入 /office-hours
​就能立刻請這群虛擬團隊出來幫你整理專案。
​

```

# 20260401
- Claude Code 原始碼洩漏事件完整解析：2026 年 AI 產業最大資安烏龍
	- https://cloudinsight.cc/zh/blog/claude-code-source-leak
- Kustomize
 	- https://ithelp.ithome.com.tw/articles/10352286
- SDD
 	- https://kaochenlong.com/sdd-spec-driven-development
- OpenSpec
 	- [OpenSpec](https://www.youtube.com/watch?v=fiKQwZFBBD0)
    - https://kaochenlong.com/openspec

# 20260330
- RAG chunking
  - https://ihower.tw/blog/12373-rag-chunking
  - https://vip.studycamp.tw/t/%E3%80%8A%E7%AD%86%E8%A8%98%E3%80%8B7-7-rag-context%EF%BC%88%E6%96%87%E6%9C%AC%EF%BC%89%E5%88%87%E5%89%B2/8296
  - https://learn.microsoft.com/zh-tw/azure/architecture/ai-ml/guide/rag/rag-chunking-phase

- Agentic workflow
  - https://marcus-lau.com/writing/skills/
  ```
  前幾天看了 
	@bohr_cc
	 說 agentic workflow 是來真的
	很有感，便趁週末把我如何用 skills 自動跑 PR 的流程寫出來
	agentic workflow 第一步是讓人只需要當決策
	第二步就是給予 agents 足夠的工具讓它自己跑，人只驗收成果
	最近不論是 Karpathy 的 autoresearch 或者是 chroma 的 context-1，感覺都正循這個方向發展
	我深信只要給予 agents 好的 tools，agents 便能自行完成很多困難的任務
  ```

# 20260329

- claude code `/skill-creator`
  - Claude Code 的 skill-creator 是 Anthropic 推出的元技能（meta-skill），讓用戶透過自然語言「教導」Claude 建立、優化和封裝特定的自動化工作流程（Skills）。即使不會程式設計，也能透過與 Claude 對話，定義任務邏輯、預設輸入輸出，將複雜任務封裝為可重複使用的技能包
  - https://yu-wenhao.com/zh-TW/blog/claude-skills-guide/

- OpenCode
  - https://github.com/anomalyco/opencode
  - [Ref 1](https://hackmd.io/@BASHCAT/B1zktAnNZx#:~:text=OpenCode%20%E5%88%B0%E5%BA%95%E6%98%AF%E4%BB%80%E9%BA%BC%EF%BC%9F,%E8%90%AC%E9%96%8B%E7%99%BC%E8%80%85%E5%9C%A8%E4%BD%BF%E7%94%A8%E3%80%82)

- 本週 GitHub 在AI金融領域成長最快的專案
```
//⭐️本週 GitHub 在AI金融領域成長最快的專案：
⸻
1. TauricResearch/TradingAgents（+9.3K ★）
一個多代理（multi-agent）的 LLM 框架，運作方式就像一家交易公司——分析師、研究員、風控會彼此討論後才決定進場。支援 GPT-5、Claude、Grok、Gemini。
⸻
2. virattt/ai-hedge-fund（49.6K ★）
由多個 LLM 代理組成的團隊，各自扮演不同角色：多頭、空頭、基本面、技術面、風控等。可以說是 GitHub 上最接近「AI 對沖基金」的專案。
⸻
3. NoFxAiOS/nofx（11.2K ★）
自動化 AI 交易助理。會自己選模型、抓市場資料、決定何時交易。本週新增「安全模式」，當 AI 連續 3 次以上判斷失誤時，會自動保護部位。
⸻
4. Jon-Becker/prediction-market-analysis（2.3K ★）
目前最大規模的公開預測市場資料集，包含 Polymarket 與 Kalshi 的交易歷史，容量達 36GB。已經有研究者基於這個資料集發表論文。
⸻
5. pmxt-dev/pmxt（1.2K ★）
可以把它想成預測市場版的 CCXT——用單一 API 串接 Polymarket、Kalshi、Limitless、Myriad。本週持續有修正與更新推出。
```


# 20260328
- Claude Code 官方釋出的秘技
	- https://claude.ai/public/artifacts/63f8bd66-e0de-4692-865f-e4b409e211c9?fbclid=IwY2xjawQ0yTFleHRuA2FlbQIxMABicmlkETFRYmR0S3ZJcHh0Qm93VXNac3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHjVR0D4dAlnUAxorc6YrsyzHheIw6Uv5Uawfq63X7M9I5oN7EEkRBrLZ8rxU_aem_gYi-HSg7FUMsGPiyo4AqbQ

```bash
鍵盤快捷鍵
!	Bash 模式（直接輸入 shell 指令）
@	提及檔案 / 資料夾
\	換行（多行輸入）
Esc	中斷目前操作
Esc x2	Rewind 選單（回溯對話/程式碼）
Ctrl+R	顯示完整輸出 context
Ctrl+V	貼上圖片
Ctrl+T	查看 tasks / todos
Ctrl+B	把目前任務移到背景
Shift+Tab	Auto-accept（自動核准工具呼叫）
Slash 指令
Context 管理
/compact	壓縮 context（釋放 token）
/context	視覺化 context 使用量
/resume	恢復上一次對話
/branch	從目前對話建立分支
/clear	清除對話
/rewind	回溯到之前的對話狀態
模型控制
/model	切換模型 (Opus/Sonnet/Haiku)
/fast	快速模式（同模型、更快輸出）
/effort	調整推理強度
開發流程
/diff	查看未 commit 的變更
/plan	進入規劃模式
/pr-comments	讀取 GitHub PR 評論
/btw	附帶問題（不消耗 context）
/loop	排程重複執行任務
/voice	語音模式（20 種語言）
管理與設定
/add-dir	新增工作目錄
/agents	查看可用 agents
/config	編輯設定
/mcp	管理 MCP servers
/memory	管理持久記憶
/permissions	管理權限
/sandbox	沙箱環境
/vim	Vim 模式
自訂指令 & Skills
自訂指令
在 .claude/commands/ 放 .md 檔，以 /my-command arg1 呼叫
# .claude/commands/my-command.md
執行任務：$ARGUMENTS
Skills
放在 .claude/skills/，由模型自動觸發，不需手動呼叫
內建 Skill 功能
/simplify	3 個平行 agent 做 code review
/batch	跨多個 worktrees 平行重構
/debug	標準除錯工作流
Headless 模式（自動化/CI）
claude --print "修復所有 lint 錯誤"
claude -p "分析程式碼" --output-format json
claude -p "重構模組" --max-turns 5
echo "解釋這段 code" | claude -p
MCP (Model Context Protocol)
傳輸方式
HTTP
穩定、跨機器 生產環境
stdio
快速、本地 本地開發
SSE
事件推送 即時串流
設定範圍
全域	~/.claude.json
專案	.mcp.json
使用者	~/.claude/settings.json
CLI 管理
claude mcp add <name> <command>
claude mcp list
claude mcp remove <name>
Agents（子代理）
在 .claude/agents/ 建立 .md 檔，獨立 context、可限制工具權限
內建模板
code-reviewer debugger data-scientist
Git Worktrees（平行開發）
git worktree add <path> <branch>
git worktree list
git worktree remove <path>
Hooks（事件自動化）
PreToolUse	工具呼叫前
PostToolUse	工具呼叫後
UserPromptSubmit	使用者送出提示後
Notification	通知觸發
Stop	停止時
SubagentStop	子代理停止時
PreCompact	壓縮 context 前
SessionStart	Session 開始
SessionEnd	Session 結束
權限管理
Basic	常用開發指令允許，敏感檔案阻擋
Strict	最大限制，適合生產環境
Enterprise	MCP 控制，企業級管理
權限類型：allow ask deny，支援 bash command pattern matching
Checkpoint & 設定優先順序
自動追蹤變更建立回溯點，Esc x2 或 /rewind 開啟回溯選單
Bash 指令和外部編輯器的修改不會被 checkpoint 捕捉
設定載入順序（高 → 低）
/etc/claude-code/managed-settings.json（企業）
.claude/settings.local.json（專案本地）
.claude/settings.json（專案共用）
~/.claude/settings.json（使用者全域）
```

- Vibe Coding 協作到自建 Dev Agent？從 Claude / Codex 到 OpenHands
	- https://openhands.dev/
	- https://blog.caesar-chi.com/2025/06/dev-agent-claude-codex-openhands.html


# 20260327
- Claude Code 新增功能：`自動模式`
  - 自動模式不會像傳統模式一樣逐一批准檔案寫入和 bash 命令，或完全跳過權限檢查，而是讓 Claude 代表你做出權限決定
  -  每個操作在執行前都會經過安全檢查
  - https://www.bnext.com.tw/article/90416/claude-code-auto-mode
```bash
claude --enable-auto-mode
```

# 20260326
- Amazon 技術長如何做筆記
  - https://www.aboutamazon.com/news/workplace/amazon-cto-werner-vogels-note-taking-hacks
  - https://www.facebook.com/share/p/1FyDprNK8z/
- BE programming interview note
  - https://github.com/yennanliu/CS_basics/blob/master/doc/faq/backend/be_programming_notes.md
  - https://github.com/yennanliu/CS_basics/blob/master/doc/faq/backend/be_programming_notes_pt2.md

# 20260321
- `/simplify` claude code plugin
  - https://github.com/anthropics/claude-plugins-official/blob/main/plugins/code-simplifier/agents/code-simplifier.md

# 20260319
- Claude code - official `financial plugins.`
  -  https://github.com/anthropics/financial-services-plugins

# 20260318
- OPENCLAW intro YT
  - https://www.youtube.com/@PahudDev

# 20260317 
- mock interview site:
	- https://www.pramp.com/#/

# 20260316
- Anthropic 官方正式發布了 Claude Certified Architect – Foundations 認證
- Become a Claude Certified Architect
	- https://anthropic.skilljar.com/claude-certified-architect-foundations-access-request

# 20260315
-  AI Agent 透過 Skill 直接操控你正在用的 Chrome 瀏覽器 ?  - `Skill chrome-cdp`
	- https://github.com/pasky/chrome-cdp-skill
    - https://www.facebook.com/share/p/18a83A3tZA/
- Claude code - use cdp (Chrome DevTools Protocol) - reuse existing Chrome cookie (agent web automation)
  - https://github.com/yennanliu/til/blob/master/doc/claude_code_cdp.txt
- Claude code - change using the model
  - https://github.com/yennanliu/utility_shell/blob/master/claude_code/cmd.sh#L135
  ```bash
  # (claude code CLI)
  # /model haiku
  
  /model <model_name>
  ```

# 20260312
- Claude code - scrape and extract `json` only response from claude code regarding gen a json config for AWS event beidge rule
   - system assistant msg
   - stop msg
   - https://anthropic.skilljar.com/claude-in-amazon-bedrock/276724

# 20260311
- `使用 Argo CD 持續部署` - Argo CD 是 Kubernetes 的宣告式 GitOps 持續交付工具
	- https://docs.aws.amazon.com/zh_tw/eks/latest/userguide/argocd.html
- Claude code `stream` API with AWS bedrock
  - https://anthropic.skilljar.com/claude-in-amazon-bedrock/276721

# 20260310
- LC - tree traversal type VS LC problem pattern
  - https://github.com/yennanliu/CS_basics/commit/05c680972d7b61d3c57f2f4ba212d9da1837e187
  - https://github.com/yennanliu/CS_basics/commit/797b3c96c7186591ca4ae94cc5160ccf80f11574

# 20260222
- Claude code tips
- TODO: add it to claude code setting
  - https://github.com/yennanliu/utility_shell/blob/master/claude_code/doc/tip.txt
- Spec driven dev (SDD)
  - https://www.infoq.com/articles/enterprise-spec-driven-development/?topicPageSponsorship=d0a83785-14b2-4600-9447-0cc3487cd745

# 20260217
- Claude code auto allows any cmd
```bash
claude --dangerously-skip-permissions 
```

# 20260216
- Claude plugin marketplaces
 - https://code.claude.com/docs/zh-TW/discover-plugins
 - https://code.claude.com/docs/zh-TW/plugin-marketplaces

# 20260215
- Claude code `Agent Teams`
- https://code.claude.com/docs/en/agent-teams
 - LargitData - 大數軟體  (` example: `BackTester - 投資回測系統)
   - 完整影片教學: https://www.largitdata.com/course/258/
   - 程式碼: https://github.com/ywchiu/vibe-backtester
   - sub agent VS agent team
   - sub agent: 只可以跟main agent溝通, sub agent之間無法彼此溝通
   - agent team: 可跟main agent溝通, sub agent之間可以彼此溝通, 消耗更多tokens
   <p><img src ="./doc/pic/subagent_vs_agent_team.png" ></p>

# 20260214
- https://github.com/anthropics/claude-cookbooks/blob/main/coding/prompting_for_frontend_aesthetics.ipynb
```
FinLab財經實驗室
每次叫 AI 做網頁，出來的都長一樣。
紫色漸層、Inter 字體。
開發圈有個詞叫「AI slop」，就是千篇一律的 AI 產出。
光 2025 年，這個詞就被提到超過兩百萬次。還被選為年度詞彙。
受夠了！但問題到底出在哪？
AI 其實懂設計。字體搭配、色彩理論、動畫節奏，它都知道。
問題是，它預設選最安全的選項。
訓練資料裡最多的網頁長什麼樣？就是那種。所以你不說，它就給你那種。
Anthropic 最近公開了一段提示詞，只有大概 400 字，專門解決這件事。
方法出奇簡單。
它告訴 Claude：「你會傾向做出無聊、保守的設計。不要。」
然後列了一張清單。不要 Inter、不要 Roboto、不要紫色漸層、不要千篇一律的版面。
結果？同樣一句「做一個產品官網」，產出完全不同。有獨特字體、有氛圍配色、有流暢動畫。
整段提示詞，沒有教 AI 任何新東西。
它只是告訴 AI：哪些路不要走。
你帶一隻導盲犬出門，你不會告訴牠每一步怎麼走。
你告訴牠，哪裡不能去。
AI 也一樣。它的能力超過你想像。真正缺的，是限制。
限制，反而產生創意。
試試列一張「不要」清單。
來源：prompting_for_frontend_aesthetics.ipynb (上網搜尋即可)
#FinLabAI
```

# 20260203
- BE interview ref
  - https://www.explainthis.io/zh-hant/swe-questions/backend


# 20260202
- How to `tmp` allow ALL claude code op in a `session` ?

# 20260201
- LC Search
  - https://lcsearch.netlify.app/
- Claude code agent skill course
  - https://www.deeplearning.ai/short-courses/agent-skills-with-anthropic/?fbclid=IwY2xjawPrieBleHRuA2FlbQIxMABicmlkETFXYzRPaWVUSjQwbldQSVl1c3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHvo522NRp1l2oixIrw4sT0SdhJLGZ2u-_CYWb_PG1bjKxyeJf8w-bvGj5U7c_aem_o95l81Qpq4eq3NWS64VNiw

# 20260127
- google workspace sudio
  - automate with gemini (workflow)
    - https://workspace.google.com/studio/
- clawdbot
  - https://github.com/clawdbot/clawdbot
  - https://youtu.be/1qkQEffNacQ?si=r1r1ZkvaZlTBgUTZ  -- install on github code space
  - https://www.aivi.fyi/aiagents/introduce-Moltbot

```bash
  # 安裝
curl -fsSL https://molt.bot/install.sh | bash

# 啟動
clawdbot gateway

# 停止
clawdbot gateway stop

# 使用whatsapp登陸
clawdbot channels login --channel whatsapp

# 檢查WhatsApp是否連通
curl -I https://web.whatsapp.com/

# 選擇模型
clawdbot configure --section model

# 1) 設定 MiniMax Anthropic-compatible Base URL（官方推薦）
clawdbot config set models.providers.minimax.baseUrl "https://api.minimaxi.com/anthropic"

clawdbot config set models.providers.minimax.baseUrl "https://api.minimax.io/anthropic"

# 2) 設定 MiniMax API Key（對應 MINIMAX_API_KEY）
clawdbot config set models.providers.minimax.apiKey "sk-cp-9CcEcNkvBGlY2IQnZt9p6a2dxE8P2pWf7Lys-T3mVu1rZ98IbayEdjErUw-9ufPXbVJVdxFK_mkIZzduCXcuCsSseXxxh37nFeZ7474Zppy74Ek

# 3)（建議）明確走 Anthropic Messages 相容協議
clawdbot config set models.providers.minimax.api "anthropic-messages"
```

# 20260124
- Anthropic 黑客松冠軍的 Claude Code 設置
	- https://github.com/affaan-m/everything-claude-code
    - post
      - https://x.com/affaanmustafa/status/2012378465664745795 (short version)
      - https://x.com/affaanmustafa/status/2014040193557471352
    - other ref (in X post)
      - https://agenticcoding.substack.com/p/32-claude-code-tips-from-basics-to

# 20260123
- Install/setup claude code
  - https://code.claude.com/docs/en/getting-started
  ```
  ? for         Claude Code has switched from npm to native installer. Run `claude install` or see
  shortcuts     https://docs.anthropic.com/en/docs/claude-code/getting-started for more options.
  ```
  - so, if install via `npm`, can run `claude install` migrate to native install

# 20260121
- claude code `superpower`
  - https://github.com/obra/superpowers?fbclid=IwY2xjawPc-31leHRuA2FlbQIxMABicmlkETFXbUJXT3laeWNobTRHazlIc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHv-jdmWClCHDFitsSvmJ2IoYd4Y6HXebI9W2ePNedBEAeFz4IGUt-5l6zgeK_aem_eDEVL1yuUyrrwXRYxK6LnA
  - https://github.com/gtgrthrst/system-monitor-api/tree/main?fbclid=IwY2xjawPc-39leHRuA2FlbQIxMABicmlkETFXbUJXT3laeWNobTRHazlIc3J0YwZhcHBfaWQQMjIyMDM5MTc4ODIwMDg5MgABHhEvEF_1jdL21dZJUv5CYS99S2ZuApFCAdA_8TWvlqIYcxGmAeaBkfiH_GCi_aem_BCZencdryPSXuNpTTjFLuQ

# 20260119
- `cloud code`  multi-agent demo
  - https://youtu.be/-Ffa56oaiIs?si=zyFVVAGpFVWu_Gpc
  - https://github.com/georgevetticaden/multi-agent-health-insight-system-v2-generated-by-3-amigo-agents-pattern
  - https://github.com/georgevetticaden/3-amigo-agents
  - https://www.anthropic.com/engineering/multi-agent-research-system

# 20260117
- `cloud code` when to use `agent, skill, plugin, MCP...` ?
  - https://yennj12.js.org/yennj12_blog_V4/posts/claude-code-architecture-explained-zh/

# 20260115
- claude code `Ralph Wiggum Plugin` plugin
  - https://github.com/anthropics/claude-code/tree/main/plugins/ralph-wiggum

# 20260113
- claude code `coworker`
  - https://claude.com/blog/cowork-research-preview

# 20260101
- Claude code Taipei meetup
- attendant sharing
	- https://www.facebook.com/share/p/1CZSvCp78D/
	- https://www.facebook.com/share/p/1A1n6KPgMc/
    - https://gist.github.com/coodoo/44573fde984b445e8de2d467561a49d0

技術文件
- GitHub Actions 整合：code.claude.com/docs/en/github-actions
- 記憶與 Context：code.claude.com/docs/en/memory
- 外掛開發：code.claude.com/docs/en/plugins
重點外掛
- code-review：具備信賴度評分的多 Agent PR 審查
- pr-review-toolkit：針對評論、測試、錯誤、型別的專門化 Agent
- ralph-wiggum：長時間執行支援


# 20251231
- Claude code `skill`
- https://skillsmp.com/zh
- https://skillsmp.com/
- https://www.youtube.com/watch?v=CEvIs9y1uog

```
又一個 Claude Code Agent Skill 好物 - 控制瀏覽器
是的是的，我們有 Playwright MPC，我們有Google Chrome DevTools，沒事要這個 Skill 幹嘛？我這麼說吧。有了這個browser skill，你可以用它來看瀏覽器，截圖分析並完成所有可以在瀏覽器上的所有動作，而且，省下成千上百個 Token。
因為他是Skill，一開始只會載入小小的 Metadata、要更要的資料時再載入 SKILL.md，真的需要時才會去事入可執行檔案腳本。
速度快，用量小，功能強，控制精準有效，還可以截圖分析。說平替MCP也不為過。大家沒事來試試吧！
安裝方式：
claude 進入
先安裝市集：
/plugin marketplace add iamzhihuix/happy-claude-skills
再從市集安裝 Skill：
/plugin install browser@happy-claude-skills
最後重啟 Claude Code 就行。直接在對話框問問題：
使用方式：
「幫我用browser skill 在 ChatGPT 上問今天的天氣再傳回來」。
就會看到啟動瀏覽器、讀資料，抓圖存檔等等。最後把答案丟回來給你，極好玩，大家趕快來試試
```

- Android dev intro
  - https://kucw.io/blog/android/1/


# 20251217
- `Claude` for Financial Services
  - https://www.anthropic.com/news/claude-for-financial-services
  - https://www.aiposthub.com/anthropic-claude-for-financial-services-excel/
  - https://claude.com/solutions/financial-services

# 20251212
- MFA (Multi-Factor Authentication)?
  - In AWS Cognito, MFA (Multi-Factor Authentication) is an extra security layer requiring users to provide a second verification method (like an SMS code, email code, or TOTP app code) besides their password to log in, preventing unauthorized access even if passwords are stolen

# 20251211
- AWS MCP server
  - https://github.com/awslabs/mcp
  - https://aws.amazon.com/tw/about-aws/whats-new/2025/07/aws-api-mcp-server-available/

# 20251114
- docker instance connects to app (DB, kafka, ...) in different container (e.g. different network)
```bash
docker run -it \
...
--network my-app-my_kafka-network \
....
```

# 20251112
- PyCon Taiwan 2025 videos
  - https://www.youtube.com/playlist?list=PLqtzN042Qpfc00fcQJEJPlg18Vbj0DskX

# 20251109
- Gemini file search API
  - https://ai.google.dev/gemini-api/docs/file-search?linkId=17612261&hl=zh-tw
  - https://ai.google.dev/gemini-api/docs/file-search?hl=zh-tw
  - https://github.com/doggy8088/gemini-api-cookbook

# 20251106
- K8S HPA (`Kubernetes Horizontal Pod Autoscaler (HPA) `)
  - https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/
  - https://ithelp.ithome.com.tw/articles/10197046
  - https://github.com/880831ian/Kubernetes-HPA

# 20251105
- `git fetch && git rebase` VS  `git pull`
   - https://github.com/yennanliu/utility_shell/blob/master/git_github/git_fetch_git_pull_diff.txt

# 20251029

- How to Set Up a `Whatsapp` Companion Phone
```

### 📱 How to Set Up a Companion Phone

The process involves getting a QR code on your new (companion) phone and scanning it with your main (primary) phone.

#### **Step 1: On Your NEW (Companion) Phone**

1.  Download and open the latest version of WhatsApp.
2.  On the first screen where it asks you to agree to the terms and enter your phone number, **do not** enter your number.
3.  Look for an option to link the device. This will be in a different place depending on your phone:
    * **On Android:** Tap the **three-dot menu** (⋮) in the top-right corner and select **"Link as companion device"** or **"Link to existing account."**
    * **On iPhone:** Tap the **"Link this device to an existing account"** option, which should be visible on the phone number registration screen.
4.  A **QR code** will appear on the screen. Leave this code visible.
```

# 20251028
- google Gemini code assistant setup doc
  - https://developers.google.com/gemini-code-assist/docs/review-github-code?hl=zh-tw

# 20251018
- anthropic ` Agent Skills`
  - https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills?fbclid=IwY2xjawNfqABleHRuA2FlbQIxMABicmlkETFBWjhnYjR2bTdJSDhEY1JsAR5CoJUdU8nhBV0wdek0NnPxSozsEPzELAl6sUd2eJhxMQvQKhFDWNNzzOG-WA_aem_IKMDB7C9Qi801CfoqS8Ojg
  - https://colab.research.google.com/drive/1_nF3VCfRAYgSLI3fPab8UfLYA2Q6FsXd?usp=sharing&fbclid=IwY2xjawNfqAJleHRuA2FlbQIxMABicmlkETFBWjhnYjR2bTdJSDhEY1JsAR7P87LXnCvVvGgaqvWML2iC7oGZmPkVIuHX7mXiNscfkTDWnls6FaqvxsGZ9A_aem_3bK5lqJSKODknZMRbK-BUA

# 20251014
- Spec Kit
  - https://github.com/github/spec-kit
  - https://zhuanlan.zhihu.com/p/1955597807982446342
  - https://thecodingpro.com/b/rnd2an5BW9QnJstglRxY
  - https://ithelp.ithome.com.tw/articles/10394078

# 20251011
- Scale out VS Scale up
  - Scale-up: (vertical scaling) Enhances a `SINGLE` server's power by adding more resources like CPU, RAM, or storage.
  - Scale-out: (horizontal scaling) Adds `MORE` servers to a system to distribute the workload across multiple machines.  

# 20251001
- Claude code - `agent`, `Subagent`
  - https://youtu.be/Phr7vBx9yFQ?si=jGlEaz4jgE8B_Tfo&t=149
  - https://www.youtube.com/watch?v=mEt-i8FunG8
  - https://code.claude.com/docs/en/sub-agents
  - https://hackmd.io/@BASHCAT/BJgGV1zvll

# 20250929
- Redis benchmarks
  - https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/
- `Claude code` add sth to memory
  - https://youtu.be/X7lgIa6guKg?si=Tx8MtFypdHKqsKAz&t=660
 ```bash
# things you want Claude code to remember
 ```

# 20250928
- Chrome MCP
  - https://developer.chrome.com/blog/chrome-devtools-mcp?fbclid=IwY2xjawNFda5leHRuA2FlbQIxMABicmlkETFPRDA5dzAxeGNLTWNUaU9IAR5WZ8Hxg1LgYGBvC1Dm9k7tcjY6TQTwQgie9Jj1Az8ikL2LC1YhdsoO9X-YvQ_aem_Qo3ByzdCsjzWK2sHlPwHKg&hl=zh-tw
  - https://blog.huli.tw/2025/09/27/chrome-built-in-prompt-api/?fbclid=IwY2xjawNFdXRleHRuA2FlbQIxMABicmlkETFLR2dSRnlVMVlaRkJUN1lSAR7gSEqjctWBfCdIRClGhKp2Itwa36c0U3zjpr1WcsG-5DlpQA1RW0OX7de7-w_aem_ftkw5TtnX2sJt1p4nezqdg
- Claude code MCP server
  - https://youtu.be/X7lgIa6guKg?si=qfUI9GFE3jm6t2nR
  - https://docs.claude.com/en/docs/claude-code/mcp
  - https://youtu.be/DfWHX7kszQI?si=ZcpdDSvjELWK3q13

# 20250919
- Claude `prompt generator`
   - https://claude.ai/public/artifacts/3796db7e-4ef1-4cab-b70c-d045778f23ec
   - https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/prompt-generator
   - https://learn.deeplearning.ai/courses/building-toward-computer-use-with-anthropic/lesson/kmnd5/real-world-prompting
   - https://docs.claude.com/zh-TW/docs/build-with-claude/prompt-engineering/prompt-generator

# 20250911

- BFS time complexity
Breadth-First Search (BFS) time complexity depends on the way the graph is represented:

🔹 Graph Representations
1.	Adjacency List (most common in practice):
 - Each vertex is enqueued/dequeued once → O(V)
 - Each edge is explored at most once → O(E)
 - ✅ Total = O(V + E)
2.	Adjacency Matrix:
 - Checking all neighbors of a vertex costs O(V)
 - Doing this for all vertices costs O(V^2)
 - ✅ Total = O(V^2)

⸻

🔹 Summary
	•	BFS with adjacency list: O(V + E)
	•	BFS with adjacency matrix: O(V^2)

👉 Space complexity is O(V) for the queue + O(V) for the visited array.

---

## 20250910
- Kafka UI auth
  - https://ui.docs.kafbat.io/configuration/authentication
  - OAuth2: https://ui.docs.kafbat.io/configuration/authentication/for-the-ui/oauth2
  - LDAP: https://ui.docs.kafbat.io/configuration/authentication/for-the-ui/ldap-active-directory

## 20250905
- Twilio whatsapp API doc
  - https://www.twilio.com/docs/whatsapp
  - https://www.twilio.com/docs/whatsapp/tutorial
- Twilio whatsapp
  - https://learn.microsoft.com/zh-tw/shows/on-dotnet/using-twilio-to-send-whatsapp-messages
  - https://medium.com/peerone-technology-%E7%9A%AE%E5%81%B6%E7%8E%A9%E4%BA%92%E5%8B%95%E7%A7%91%E6%8A%80/%E4%BD%BF%E7%94%A8-twilio-python-sdk-%E6%89%93%E9%80%A0%E7%B0%A1%E8%A8%8A%E5%85%A9%E6%AD%A5%E9%A9%9F%E9%A9%97%E8%AD%89%E6%9C%8D%E5%8B%99-78dac4a89e32
  - https://learn.microsoft.com/zh-tw/dynamics365/customer-service/administer/configure-whatsapp-channel
  - https://ithelp.ithome.com.tw/articles/10258646
- Twilio whatsapp Java
  	- https://www.1ju.org/article/spring-boot-twilio-whatsapp
    - code
      - https://github.com/eugenp/tutorials/tree/master/saas-modules/twilio-whatsapp

## 20250902
- Kafka UI project
- https://github.com/kafbat/kafka-ui
  - MSK conn setting
    - https://ui.docs.kafbat.io/quick-start/prerequisites/permissions/msk-+serverless-setup

## 20250901
- Claude code + git `worktree`
  - https://youtu.be/Bz5fyyCa2-0?si=RKj_GQ6bpanrQH4z
  - https://youtu.be/9FOHZo7Gc28?si=jVCSK_swejtqhtJx

## 20250830
- CDC - change data capture
  - tool
    - [debezium](https://debezium.io/)
      - https://github.com/debezium/debezium

## 20250818

- opensearch - `index pattern` ref
	- https://youtu.be/KBMTES9lMOM?si=LeKWn9AV-t6ySL9d
- opensearch `Dynamic templates `
    - https://youtu.be/T6DYdlKBKkA?si=MIWpHBSEVl1-l7kI

- opensearch - `index pattern` example
  
```
PUT _index_template/my-logs-template
{
  "index_patterns": ["my-logs-*"], 
  "template": {
    "settings": {
      "number_of_shards": 3,
      "number_of_replicas": 1,
      "refresh_interval": "30s"
    },
    "mappings": {
      "dynamic": false,  
      "properties": {
        "@timestamp": { "type": "date" },
        "level": { "type": "keyword" },
        "logger_name": { "type": "keyword" },
        "thread_name": { "type": "keyword" },
        "message": { "type": "text" },

        "event": { "type": "keyword" },
        "requestId": { "type": "keyword" },

        "request": { "type": "flattened" },
        "response": { "type": "flattened" },

        "stack_trace": { "type": "text" },

        "properties": { "type": "flattened" } 
      }
    }
  }
}
```

## 20250814

### `/var/log/containers/` vs. `/var/log/pods/`

These two paths on a Kubernetes node serve different but related purposes.

* **`/var/log/pods/`** is where the **actual log files** for each container are stored. The `kubelet` writes the standard output (`stdout`) and standard error (`stderr`) of containers to these files. The structure is nested, with a separate directory for each pod, and then a file (e.g., `0.log`) for each container within that pod. The file names themselves don't contain metadata like the pod or namespace names; that information is derived from the directory path.
* **`/var/log/containers/`** contains **symlinks** that point to the real log files in `/var/log/pods/`. The filenames of these symlinks are the crucial part—they are structured to include important metadata like the pod name, namespace, and container name (e.g., `myapp-abc123_default_myapp-container-1-1234567890abcdef.log`). This makes it easy for log collectors to parse the metadata directly from the filename without having to navigate the directory structure.

***

### How They Work Together

1.  **Kubernetes writes logs:** The `kubelet` on a node writes the raw container logs to a specific file within `/var/log/pods/`.
2.  **Symlinks are created:** The `kubelet` then creates a symbolic link (symlink) for that same log file in the `/var/log/containers/` directory.
3.  **Log collectors read symlinks:** Log collection agents like **Fluent Bit** or **Fluentd** typically **tail** the files in `/var/log/containers/`. Because the symlink filenames are rich with metadata, the collector can easily parse the pod, namespace, and container information, making the log collection process more efficient. This is considered the best practice for log collection in a production environment. 

***

### Summary Table

| Path | What it is | Why it matters |
| :--- | :--- | :--- |
| `/var/log/pods/` | The **real logs** for each container, nested by pod and container. | This is the raw source where `kubelet` writes the logs. |
| `/var/log/containers/` | **Symlinks** to the real log files, with metadata-rich filenames. | This is the **preferred path for log collectors** because the filenames are easy to parse for metadata. |

-------

## 20250809
- `Parlant` - 可控制的大型語言模型對話引擎，專為產業級應用設計
  - https://reporadar.tech/emcie-co/parlant?fbclid=IwY2xjawMD2e9leHRuA2FlbQIxMABicmlkETFMa0QyUDgyemEyMUp5WGtNAR444eqFGHxRmQSuuqK2iyKcM4VwWLgUG8vlXuEEoznahzou31JZbMdrKnO-Dg_aem_romTS8JgpTN0cLPlpc8Jug

## 20250808
- Opensearch `APM` (Application Performance Monitoring)
  - https://docs.opensearch.org/latest/observing-your-data/
  - https://aws.amazon.com/tw/opensearch-service/features/observability/
  - https://discuss.elastic.co/t/apm-server-integration-with-opensearch/287304/3

## 20250805
- VS Code online
  - https://vscode.dev/?vscode-lang=zh-tw

## 20250804
- `uv`: Python dep management tool
  - https://docs.astral.sh/uv/#projects
  - https://blog.awin.one/posts/2025/uv-%E7%B0%A1%E5%96%AE%E4%BB%8B%E7%B4%B9/
  - https://dev.to/codemee/shi-yong-uv-guan-li-python-huan-jing-53hg
  - https://www.datacamp.com/tutorial/python-uv
  - https://learn.deeplearning.ai/courses/mcp-build-rich-context-ai-apps-with-anthropic/lesson/dbabg/creating-an-mcp-server

## 20250801
- DeepWiki
  - https://deepwiki.com/yennanliu/CS_basics/2.4-trees-and-heaps
  - https://deepwiki.com/yennanliu/NYC_Taxi_Pipeline

## 20250731
- Centralized Logging with OpenSearch (EKS, DB...)
  - https://youtu.be/TW_ZJABNeEA?si=8O9GKNX0EuGiEWcy&t=431
- EKS - Fluentbit - Opensearch (logging)
  - https://github.com/RekhuGopal/PythonHacks/tree/main/Kubernetes_logging_with_OpenSearch_FluentBit
  - https://youtu.be/3sMGLmSzCjc?si=Pp9_awM2PBAPr3a2

## 20250729
- AWS - create `https` ingress for EKS (with domain name, Route 53, CNAME)
  - https://youtu.be/5XpPiORNy1o?si=2SU23xR48yoELaG3&t=852
- AWS `cert manager` & `TLS` for EKS
  - https://youtu.be/xwiRjimKW9c?si=IB0wcAfhlzS6-YOZ&t=226

## 20250725
- Online `CIDR` calculator
  - https://mxtoolbox.com/subnetcalculator.aspx
  - https://youtu.be/aRXg75S5DWA?si=YZr6gYU3R3g9FvBE&t=366

## 20250721
- K8S monitor tool:
  - https://k8slens.dev/

## 20250710
- k8s yaml syntax/term explanation
  - https://youtu.be/X48VuDVv0do?si=IqCjtU9raPxYscN9&t=4077

## 20250709

# Docker 中的掛載（Mount）教學 ?

當我們說「掛載（**mount**）」在 Docker 中，指的是將**主機（host）的檔案系統資料夾**掛載進 **容器（container）**中，讓容器可以讀取或寫入這些資料，就像這些檔案是容器的一部分。

---

## 📦 Docker 掛載（Volume / Bind Mount）有什麼用？

- 保留資料（即使容器被刪除也不會消失）✅  
- 與容器外部交換資料（如：程式碼、設定檔、日誌）📁  
- 減少映像大小（不需要將資料寫死在 image）⬇️

---

## 🧱 兩種常見掛載方式

### 1. 🔗 Bind Mount（綁定掛載）

> 把主機上的目錄或檔案**直接映射**到容器內路徑。

```bash
docker run -v /host/path:/container/path my-image
```

📌 例如：

```bash
docker run -v $(pwd)/logs:/app/logs my-image
```

- `/app/logs` 在容器中實際存取的是主機的 `./logs` 資料夾
- 常用於：**開發時**同步程式碼、日誌、設定檔等

---

### 2. 📦 Docker Volume（管理式 Volume）

Docker 自己管理的一塊資料區，存放於 `/var/lib/docker/volumes`

```bash
docker volume create my-vol
docker run -v my-vol:/data my-image
```

📌 特性：

- 路徑抽象化，不依賴主機目錄
- 多個容器可共用
- 適合 **生產環境**中儲存資料庫、持久資料等

---

## 📄 用法範例

### 1️⃣ 把主機的程式碼掛進容器（開發用）

```bash
docker run -it --rm \
  -v $(pwd)/my-app:/app \
  -w /app \
  python:3.10 \
  python main.py
```

### 2️⃣ 建立一個持久的 volume 來保存資料

```bash
docker volume create airflow-db
docker run -v airflow-db:/opt/airflow apache/airflow:2.9.1
```

---

## 🧠 補充：Volume 掛載語法（長格式）

也可以使用 `--mount`（比較清楚，但稍微冗長）：

```bash
docker run --mount type=bind,source=/host/data,target=/app/data my-image
```

或

```bash
docker run --mount type=volume,source=my-vol,target=/data my-image
```

---

## ✅ 小結：掛載（mount）是什麼？

| 類型         | 說明                             | 適合用途               |
|--------------|----------------------------------|------------------------|
| Bind mount   | 把主機檔案/目錄直接映射進容器     | 開發、同步程式碼         |
| Docker volume| Docker 管理的匿名或具名 volume     | 生產環境、資料持久化     |

---


## 20250704

### ✅ L1, L2, L3 Constructors in AWS CDK

In AWS CDK, constructs are organized into three levels:

---

### 🔹 L1 (Level 1) - CFN Resources
- Also called **"CloudFormation-only"** or **"CFN constructs"**
- Direct **1:1 mapping** to CloudFormation resources
- Names always start with `Cfn` (e.g., `CfnBucket`, `CfnInstance`)
- Very **low-level** and require detailed configuration
- **Example:** `aws_s3.CfnBucket`

---

### 🔸 L2 (Level 2) - AWS Constructs
- **Higher-level abstractions** with sensible defaults
- Handle much of the **boilerplate and complexity**
- Automatically implement **AWS best practices**
- Easier and safer to use than L1 constructs
- **Example:** `aws_s3.Bucket` (instead of `CfnBucket`)

---

### 🔺 L3 (Level 3) - Patterns
- The **highest-level** abstractions in CDK
- Combine multiple L1/L2 constructs into **predefined architectural patterns**
- Great for building common infrastructure setups quickly
- **Example:** `aws_ecs_patterns.ApplicationLoadBalancedFargateService`


## 20250703
- DB: Optimistic Lock
	- https://api.rubyonrails.org/v8.0.2/classes/ActiveRecord/Locking/Optimistic.html
- DB: Pessimistic Lock
   - https://api.rubyonrails.org/v8.0.2/classes/ActiveRecord/Locking/Pessimistic.html

## 20250701
- AWS DMS (data migration service)
   - https://aws.amazon.com/tw/dms/
   - https://docs.aws.amazon.com/zh_tw/dms/latest/userguide/Welcome.html
   - https://docs.aws.amazon.com/zh_tw/dms/latest/userguide/CHAP_Task.CDC.html
   - https://github.com/ksmin23/my-aws-cdk-examples/tree/main/dms
   - https://github.com/ksmin23/my-aws-cdk-examples/tree/main/dms-serverless
- CDC (Change Data Capture)
  - https://docs.databricks.com/aws/en/dlt/what-is-change-data-capture
  - https://en.wikipedia.org/wiki/Change_data_capture
  - https://learn.microsoft.com/zh-tw/sql/relational-databases/track-changes/about-change-data-capture-sql-server?view=sql-server-ver17

## 20250629
- Claude code setting
  - https://techmoon.xyz/claude-code-best-practices-guide/

## 20250617
- Install `Redis cluster` on AWS EC2, install django as testing app
  - https://imehboob.medium.com/step-by-step-guide-to-deploy-redis-cluster-in-aws-to-achieve-high-availability-part-2-93d96afdb2b4

## 20250614

- SAGA - distributed transaction
	- 分散式交易（Distributed Transaction）Saga Pattern 是一種設計模式， 用來管理跨多個微服務或資料庫的長時間交易，避免使用傳統的兩階段提交（2PC），從而提高系統的可用性與擴展性。

⸻

✅ Saga Pattern 是什麼？

Saga 是將一個分散式交易拆分成 一連串本地交易（local transaction），每個本地交易完成後，會觸發下一步。如果某一步失敗，則會觸發補償動作（compensating transaction），將前面已成功的操作「回滾」。

⸻

✅ Saga Pattern 的兩種實作方式：

方式	概念	適用情境
Choreography（編排）	每個服務自己監聽事件並觸發下一步	微服務之間耦合度低、流程簡單
Orchestration（協調）	有一個中央協調器控制整個交易流程	較複雜的交易流程，需要可視性


⸻

✅ 範例（訂單服務）

假設你在電商平台下單，這會涉及以下服務：
	1.	建立訂單（Order Service）
	2.	扣庫存（Inventory Service）
	3.	扣款（Payment Service）

正常流程：

Order Created → Inventory Reserved → Payment Successful

如果付款失敗，補償操作：

→ Payment Failed → 取消庫存保留 → 取消訂單


⸻

✅ Saga 優點：
	•	無需使用分散式鎖或兩階段提交（2PC）
	•	更好地支援微服務架構
	•	易於水平擴展
	•	有彈性的錯誤恢復方式

⸻

❗ Saga 缺點與挑戰：
	•	補償邏輯需手動實作，較複雜
	•	資料暫時可能不一致（eventual consistency）
	•	開發測試成本較高
	•	無法涵蓋所有強一致性需求

⸻

✅ 適合用 Saga 的場景：
	•	訂單處理系統
	•	金流系統的異步流程
	•	訂閱/取消訂閱服務
	•	有跨服務的業務流程但不要求強一致性

⸻

# The Saga Pattern for Distributed Transactions

The **Saga pattern** is a crucial design pattern used in distributed systems, particularly in **microservices architectures**, to maintain data consistency when a single business operation spans across multiple services and their respective databases.

---

## Why Saga?

In a microservices environment, each service manages its own data. This makes traditional ACID (Atomicity, Consistency, Isolation, Durability) transactions, which are great for single-database operations, impractical for business processes that involve multiple services. Imagine placing an order: it might touch an Order Service, Payment Service, and Inventory Service. A single "all or nothing" transaction across these independent services is often not feasible due to the complexities of distributed systems like network latency and service failures.

This is where the Saga pattern shines. Instead of one monolithic transaction, a saga breaks down a distributed transaction into a **sequence of local transactions**. Each local transaction is handled by a single service and updates only that service's database.

---

## Core Concepts

* **Sequence of Local Transactions:** A saga is a series of independent, atomic operations, each completed within a single service's scope.
* **Event-Driven Communication:** After a service successfully completes its local transaction, it publishes an event (or sends a message). This event acts as a trigger for the next step in the saga.
* **Compensating Transactions:** This is the cornerstone of the Saga pattern. If any step within the saga fails, **compensating transactions** are initiated. These are inverse operations designed to undo the changes made by any *preceding successful local transactions*, effectively rolling back the entire distributed transaction to a consistent state.

---

## Benefits of Using Saga

* **Data Consistency in Distributed Systems:** Achieves eventual consistency across multiple services without relying on complex, tightly coupled two-phase commit protocols.
* **Fault Tolerance:** If a service fails during a saga, compensating transactions ensure that the system can recover and maintain a consistent data state.
* **Scalability and Decoupling:** Services remain independent, allowing them to scale individually without being constrained by a global transaction manager.
* **Long-Running Transactions:** Sagas are well-suited for business processes that may take an extended period to complete.

---

## Types of Saga Coordination

There are two primary ways to coordinate a saga:

### 1. Choreography-based Saga

* **Decentralized:** Each service directly participates by publishing events and listening for events from other services. There's no central coordinator.
* **How it works:** Service A completes its transaction and publishes an event. Service B, listening for that event, performs its transaction and publishes another event, and so on.
* **Pros:** Simpler for less complex sagas; less prone to a single point of failure.
* **Cons:** Can become challenging to manage and debug as the number of services and steps grows; harder to get an overall view of the saga's progress.

### 2. Orchestration-based Saga

* **Centralized:** A dedicated "orchestrator" service (often implemented as a state machine) manages and directs the flow of the entire saga.
* **How it works:** The orchestrator sends commands to individual services, instructing them on what to do. Services respond with events indicating success or failure. The orchestrator then determines the next step or triggers compensating transactions if necessary.
* **Pros:** Clearer separation of concerns; easier to monitor and manage complex sagas; simplifies error handling and compensating logic.
* **Cons:** The orchestrator can become a single point of failure or a bottleneck if not designed carefully.

---

## Example Scenario: E-commerce Order

Let's illustrate with a customer placing an order:

1.  **Order Service:**
    * **Local Transaction 1:** Creates the order and saves it to its database.
    * **Event:** Publishes "Order Created."
2.  **Payment Service:**
    * Listens for "Order Created."
    * **Local Transaction 2:** Processes payment.
    * **Event:** Publishes "Payment Processed" (on success) or "Payment Failed" (on failure).
3.  **Inventory Service:**
    * Listens for "Payment Processed."
    * **Local Transaction 3:** Reserves items in inventory.
    * **Event:** Publishes "Items Reserved" (on success) or "Inventory Shortage" (on failure).
4.  **Shipping Service:**
    * Listens for "Items Reserved."
    * **Local Transaction 4:** Arranges shipping.

### What if a step fails (e.g., Payment fails)?

* The Payment Service publishes a "Payment Failed" event.
* The Order Service (or the orchestrator, if present) receives this event.
* **Compensating Transaction:** The Order Service then performs a compensating action to "cancel" or "undo" the initial order creation (e.g., marks the order as failed, or removes it).

---

## Important Considerations for Saga Implementation

* **Idempotency:** All operations within the saga, especially compensating transactions, should be **idempotent**. This means performing them multiple times should have the same effect as performing them once, which is crucial for retries and robust error handling.
* **Monitoring and Tracing:** Comprehensive monitoring and tracing are essential to track the progress of a saga and quickly diagnose any issues that arise.
* **Complexity:** While powerful, implementing sagas can introduce significant complexity compared to traditional transactions, particularly when designing compensating actions and handling diverse failure scenarios.

---


## 20250612
- Webhook
  - https://systemdesignschool.io/problems/webhook/solution
  - Stripe: https://docs.stripe.com/webhooks
  - Shopify: https://shopify.dev/docs/apps/build/webhooks
  - GitHub: https://docs.github.com/en/developers/webhooks-and-events/about-webhooks

## 20250611
- Async in python
  - https://docs.llamaindex.ai/en/stable/getting_started/async_python/

## 20250607
- golang intro
  - https://www.forevergame.org/golang/?fbclid=IwY2xjawKwy6tleHRuA2FlbQIxMQBicmlkETFyR0RRRWpYdXRBWHYzTGNWAR45zcBCCuirWRYH8WQi3GySpygpv8pdJ9CcEufQik9J9jxIzDgAZdw4_JEPoQ_aem_cI6n5YGVIrIwDhUuYou96w

- `2 phases commit` VS `TC/C`  transactions

- There are multiple approaches for handling distributed transactions, especially when multiple services or databases are involved. Two of the most discussed ones are:

⸻

✅ 1. Two-Phase Commit (2PC)

🔗 What is it?

A classic consensus protocol that ensures all participants (e.g., databases or services) agree to commit or abort a transaction.

📦 Phases:

Phase 1: Prepare
	•	The coordinator sends a PREPARE request to all participants.
	•	Each participant:
	•	Executes the transaction up to the commit point.
	•	Locks necessary resources.
	•	Responds READY (vote to commit) or NO (vote to abort).

Phase 2: Commit / Abort
	•	If all respond READY, coordinator sends COMMIT.
	•	If any respond NO, it sends ABORT.
	•	Participants act accordingly.

✅ Pros:
	•	Strong consistency across services.
	•	Easy to reason about.

❌ Cons:
	•	Blocking: If coordinator crashes after Phase 1, participants may be stuck holding locks.
	•	No built-in recovery or compensation.
	•	Slow: involves multiple network round-trips and locks.

⸻

✅ 2. Try-Confirm/Cancel (TCC)

🔁 What is it?

A business-level, application-managed protocol to simulate transactions across distributed systems using compensating actions.

📦 Phases:

Phase 1: Try
	•	Reserve resources.
	•	Do tentative operations (e.g., freeze funds, reserve stock).
	•	Must be idempotent.

Phase 2: Confirm
	•	Finalize the reserved actions (e.g., actually deduct funds, ship item).

Phase 3: Cancel
	•	Roll back the tentative actions (e.g., unfreeze funds).
	•	Must also be idempotent.

✅ Pros:
	•	Non-blocking: No locks held after try phase.
	•	More resilient to partial failures.
	•	Great for business transactions (e.g., e-commerce, payments).

❌ Cons:
	•	More complex: requires developer to implement try, confirm, and cancel.
	•	Harder to reason about failure cases and compensation logic.
	•	Needs strong idempotency guarantees.

⸻

🔄 Summary Comparison

| Feature                    | 2PC (Two-Phase Commit)       | TCC (Try-Confirm/Cancel)              |
|---------------------------|------------------------------|----------------------------------------|
| Coordination Level        | Database / Middleware        | Application / Business Logic           |
| Locking                   | Yes (can block resources)    | No (tentative operations only)         |
| Compensation              | Not built-in                 | Explicit cancel logic required         |
| Use Case                  | Distributed DB transactions  | Business logic across services         |
| Failure Handling          | Complex and blocking         | More flexible, with compensation       |
| Performance               | Slower due to blocking       | Faster, non-blocking                   |
| Scalability               | Limited                      | Good for microservices                 |
| Example                   | XA transactions              | Booking, payments, order management    |

⸻


⸻

## 🔧 When to Use What?

### ✅ Use 2PC:
- For **strongly consistent distributed databases** with native **XA support**.
- In **tightly-coupled internal systems** where blocking locks and strict ACID properties are acceptable.

### ✅ Use TCC:
- For **loosely-coupled microservices** architectures.
- When transactions involve **user actions**, **payments**, **bookings**, etc.
- When **eventual consistency** is acceptable but **compensation logic** is required.

⸻


## 20250605
- Why `API gateway` ?
  - https://systemdesignschool.io/primer#core-design-challenges
  - when you have dozens, or even hundreds, of microservices, exposing each one directly to clients can lead to several problems:
    - Inconsistent Interfaces, Increased Latency, Security Concerns, Traffic spikes
    - An API Gateway solves these issues, by acting as a single entry point for all API requests. It routes requests to the appropriate services, handles cross-cutting concerns like authentication, and even helps optimize performance with caching and rate limiting. Think of it as a traffic cop that directs and controls the flow of requests in your system.
   
- API gateway
  - Request Handling: Clients send API requests to the gateway instead of directly to backend services
  - Routing: The gateway then inspects the request and determines which backend service it needs to forward the request to
  - Cross-Cutting Features: While processing requests, the gateway can perform a variety of tasks:
	- Authentication: Ensures the request comes from a valid user or system
	- Rate Limiting: Caps the number of requests a client can make in a specific time frame to protect backend services
	- Caching: Serves frequent requests from a cache instead of hitting backend services, reducing latency
	- Logging and Monitoring: Tracks request details for debugging or usage analytics
  - Response Aggregation: For some use cases, the gateway might fetch data from multiple backend services and combine the responses into a single payload for the client
  - API Gateways not only simplify how clients interact with backend services, but also centralize management for features like security, traffic control, and monitoring, making systems easier to scale and maintain.

- API gateway VS Load balancer

| Feature                       | **Load Balancer**                                           | **API Gateway**                                                 |
| ----------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------- |
| **Primary Role**              | Distribute traffic across multiple backend servers          | Manage and route API requests from clients to services          |
| **Level**                     | Network/Transport Layer (L4) or Application Layer (L7)      | Application Layer (L7 only)                                     |
| **Core Function**             | Balances traffic to ensure availability and fault tolerance | Routes, authenticates, throttles, transforms API requests       |
| **Understands HTTP APIs?**    | Only at L7 (HTTP-aware load balancers)                      | Yes — built for HTTP APIs                                       |
| **Smart Routing**             | Basic (round-robin, IP hash, etc.)                          | Advanced (e.g., path-based `/users`, method-based `POST /auth`) |
| **Security Features**         | Usually minimal (SSL termination, basic filtering)          | Built-in auth, rate limiting, request validation, CORS, etc.    |
| **Aggregation/Orchestration** | ❌ No                                                        | ✅ Can aggregate multiple services into one response             |
| **Example Tools**             | AWS ELB, NGINX, HAProxy, Envoy                              | Kong, Apigee, Amazon API Gateway, Zuul, Spring Cloud Gateway    |


- A Load Balancer is like a traffic cop that distributes cars (requests) evenly across multiple lanes (servers) so that no one lane gets jammed.
  
- An API Gateway is like a concierge desk that:

  - Authenticates your request
  - Decides which internal service should serve you
  - May modify the request/response
  - Keeps track of usage, limits abuse, etc.
 
- Can we use both ? -- yes, they are often used together
  
```
                 +---------------------+
                 |     Load Balancer   |
                 +---------------------+
                        | forwards to
+-------------------------------------------------------+
|                  API Gateway(s)                      |
|  /auth -> Auth Service                                |
|  /user -> User Service                                |
|  /billing -> Billing Service                          |
+-------------------------------------------------------+
                        | calls downstream microservices

```



  
## 20250603
- Cache strategy, general pattern for sys design interview
  - https://systemdesignschool.io/primer#core-design-challenges
- Sys design course
   - video: https://www.youtube.com/@SystemDesignSchool
   - course: https://systemdesignschool.io/primer

## 20250527

1. Spring boot transaction per level
2. ACID in db
3. feign use which design pattern 
4. ribbon use which design pattern
5. redis Sentinel mode explain
	- 哨兵模式用於監控 Redis 系統，哨兵會監控 Master 是否正常運行。當 Master 出現故障或下線時，哨兵會將其所屬的其中一個 Slave 升格為 Master，並將其他的 Slave 指向新的 Master。
	- https://hackmd.io/@tienyulin/redis-master-slave-replication-sentinel-cluster
	- https://redis.io/learn/operate/redis-at-scale/high-availability/understanding-sentinels
6.  Redis Distributed Lock 
7.  explain optimistic lock vs pessimistic lock in DB 
8. msg queue mode
	- ack or send without checking ...
9. spring cloud explain, which components you used ?


## 20250525
- practicing web scraping site
- **[http://books.toscrape.com/](http://books.toscrape.com/)**
- **[https://quotes.toscrape.com/](https://quotes.toscrape.com/)**



## 20250525
- Uber [MoneyCon 2019] Reliable Processing in a Streaming Payment System
- https://youtu.be/5TD8m7w1xE0?si=ituYBgX-iSecIsRe
- HTTP VS SSE
✅ 基本概念比較

特性	HTTP（Request/Response）	SSE（Server-Sent Events）
資料流向	客戶端向伺服器請求，伺服器回應一次	伺服器主動推送資料給客戶端
連線方式	短連線，一次請求一次回應	長連線，持續開啟並推送
協定	HTTP 1.1 / 2	HTTP（Text-based stream）
雙向通訊	❌ 否（僅 client → server）	❌ 否（僅 server → client）
用途	傳統網頁、API 請求	即時通知、即時資料更新
支援度	廣泛支援（所有瀏覽器）	廣泛支援（除了 IE 不完全支援）
輕量程度	較輕	輕量（比 WebSocket 更簡單）
維護連線	每次重新連接	持續連線，斷線會自動重連

⸻

✅ 使用情境

場景	建議技術
表單提交、API 請求	HTTP
即時股票報價、聊天室訊息推送	SSE（或 WebSocket）
即時通知系統（例如後台更新提醒）	SSE
雙向遊戲對戰、語音/視訊通訊	WebSocket


⸻

✅ 範例：SSE 實作（Node.js）

Server（Express）:

app.get('/events', (req, res) => {
  res.setHeader('Content-Type', 'text/event-stream');
  res.setHeader('Cache-Control', 'no-cache');
  res.setHeader('Connection', 'keep-alive');

  setInterval(() => {
    res.write(`data: ${new Date().toISOString()}\n\n`);
  }, 1000);
});

Client（HTML + JavaScript）:

<script>
  const evtSource = new EventSource('/events');
  evtSource.onmessage = (e) => {
    console.log('Received:', e.data);
  };
</script>


⸻

✅ 總結建議
	•	✅ HTTP：適合傳統請求/回應模型。
	•	✅ SSE：適合單向即時推送（通知、系統事件）。
	•	✅ WebSocket：適合雙向即時互動（遊戲、協作工具）。

## 20250515
- Java spring boot Docker `multi-stage build`
   - https://kucw.io/blog/springboot-docker-image/
   - only use the `last built image` so can have smaller fize size

## 20250501
- CDK TS example
  - https://github.com/aws-samples/aws-cdk-examples/tree/main/typescript
  - chat app stack
    - https://github.com/aws-samples/aws-cdk-examples/tree/main/typescript/api-websocket-lambda-dynamodb

## 20250329
- google dynamic-rendering (web scraping for dynamic from js)
   - Dynamic Rendering（動態渲染）是一種技術，專門用來解決 JavaScript 渲染問題，讓 Googlebot 和其他爬蟲 更容易索引 JavaScript 驅動的網站（如單頁應用 SPA）。
   - Google 於 2022 年宣布將逐步淘汰 Dynamic Rendering，因為 Googlebot 已經能夠更好地解析 JavaScript。官方建議改用 SSR（伺服器端渲染）或 Hydration（混合渲染） 來提升 SEO。
   - https://developers.google.com/search/docs/crawling-indexing/javascript/dynamic-rendering?hl=zh-tw
   - https://web.dev/articles/rendering-on-the-web?hl=zh-tw#server-side

## 20250322
- HTTP 301 VS 302 redirect

|  | **301 Redirect** | **302 Redirect** |
|---|---|---|
| **定義** | 永久重定向（Permanent Redirect） | 臨時重定向（Temporary Redirect） |
| **意義** | 告訴瀏覽器與搜尋引擎，原本的 URL 永久搬到新的位置 | 告訴瀏覽器與搜尋引擎，原本的 URL 暫時搬到新的位置 |
| **SEO 影響** | 搜尋引擎會將原網址的權重轉移到新網址上 | 不會將 SEO 權重傳遞，因為是暫時的 |
| **瀏覽器行為** | 會快取結果，下次請求直接走新網址 | 不會快取，每次都先請原網址再轉跳 |
| **使用情境** | 網站永久搬家、更改網址結構 | 網站維護、活動頁面、A/B 測試暫時跳轉 |

---

- 簡單總結：
  - **301**：永久搬家，適合正式轉址。
  - **302**：暫時改道，適合短期用途。

## 20250318
- Linkedin API
  - https://github.com/eracle/linkedin
  - https://learn.microsoft.com/en-us/linkedin/

## 20250316
- SSTable (save which key saved at which  tables)
  - https://ithelp.ithome.com.tw/m/articles/10243418

## 20250312
- Claude artifacts
  - https://youtu.be/EWvNQjAaOHw?si=uBXzmapItK1N-VkA&t=4244
  - https://madewithclaude.com/
  - https://medium.com/@simon3458/claude-artifacts-application-1-55713bb4214e

## 20250309
- Chatgpt
  - thinking model start from `o` (e.g. 01, o3-mini...)
  - https://youtu.be/EWvNQjAaOHw?si=PwnYazMY7Mf2doVw&t=1590

## 20250228
- AI coding tool
  - https://blog.google/technology/developers/gemini-code-assist-free/
   - example cmd:
      - https://github.com/yennanliu/SpringPlayground/pull/193#pullrequestreview-2650437679
  - https://www.cursor.com/
  - https://github.com/features/copilot
     - copilot code review
        - https://docs.github.com/en/copilot/using-github-copilot/code-review/configuring-coding-guidelines

- OpenID Connect (OIDC)
  - https://hennge.com/tw/blog/what-is-openid-connect.html
  - https://learn.microsoft.com/zh-tw/entra/identity-platform/v2-protocols-oidc
  - https://shuninjapan.medium.com/%E6%B7%B1%E5%85%A5%E6%B7%BA%E5%87%BA-openid-connect-%E4%B8%80-8701bbf00958

## 20250131
- `BUD` optimization
   - https://dev.to/coderjay06/the-b-u-d-technique-5ann
   - Bottlenecks
   - Unnecessary Work
   - Duplicated Work

## 20241229
- AWS `VPC(Virtual Private Cloud)`
  - https://godleon.github.io/blog/AWS/AWS-SOA-VPC/

## 20241221
- Selenium IDE, Grid (node) - e2e test
  - https://tech-blog.cymetrics.io/posts/nick/selenuim/
  - https://www.selenium.dev/documentation/grid/
  - https://chromewebstore.google.com/detail/selenium-ide/mooikfkahbdckldjjndioackbalphokd?hl=en&pli=1

## 20241208
- Spring boot `redis` cache
  - https://docs.spring.io/spring-data/redis/reference/redis/redis-cache.html
  - https://www.tpisoftware.com/tpu/articleDetails/1525
  - https://chikuwa-tech-study.blogspot.com/2023/08/spring-boot-using-cache-and-redis.html
  - https://www.baeldung.com/spring-boot-redis-cache

## 20241207
- how to check `console.log` in pop up window
- 1. Open the Popup Window:
    - Trigger the popup window in your application, or open it manually if you have its URL.
- 2. Right-Click in the Popup:
  - In the popup window, right-click anywhere in the content.
- 3. Select “Inspect”:
  - From the context menu, choose “Inspect”.
- 4. Switch to the Console Tab:
      - In the DevTools that open, navigate to the “Console” tab to view the logs.

## 20241123
- Spring boot : `@RequestBody` VS `@Payload`
  - https://stackoverflow.com/questions/22069844/what-is-the-difference-between-a-request-payload-and-request-body
  - https://www.51cto.com/article/786465.html
  - https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/messaging/handler/annotation/Payload.html

## 20241122
- DB N+1 Problem
   - https://docs.sentry.io/product/issues/issue-details/performance-issues/n-one-queries/
   - https://hackmd.io/@were1122was/BkUpHXuAq

## 20241116
- Integration test (e2e) ref:
  - https://github.com/kafbat/kafka-ui/blob/main/e2e-tests/src/test/java/io/kafbat/ui/smokesuite/SmokeTest.java

## 20241105
- git large file storage
  - https://git-lfs.com/

## 20241103
- Allow YouTube embeds in README
  - https://githubvideo.com/

## 20241031
- Django saas
  - https://ithelp.ithome.com.tw/users/20161866/ironman/7404?page=1
- 循序圖 (Sequence Diagram)
  - https://medium.com/@jean-huang/%E5%AD%B8%E6%9C%83%E5%BE%AA%E5%BA%8F%E5%9C%96-sequence-diagram-%E5%9F%BA%E7%A4%8E%E6%A6%82%E5%BF%B5-%E6%95%99%E5%AD%B8-%E5%AF%A6%E4%BE%8B-ad7472f6550f

### 20241017
- `Django` ORM : models.ManyToManyField
    - Django will automatically create `intermedia` table for many-to-many relationship management
    - https://medium.com/my-back-end-life/django-orm-%E6%A8%A1%E5%9E%8B%E5%B1%A4-manytomany-%E5%A4%9A%E5%B0%8D%E5%A4%9A-34dc9faef65c
    - https://docs.djangoproject.com/en/5.1/topics/db/examples/many_to_many/

### 20241005
- Docker : pass env variable to docker env
  - https://release.com/blog/how-to-set-docker-compose-environment-variables#:~:text=Passing%20an%20environment%20variable%20from%20the%20host&text=Save%20the%20file%20and%20run,%26%26%20docker%20compose%20up%20again.
  - https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/

### 20240929
- Java TreeMap `FloorKey()`
  - java.util.TreeMap.floorKey() 方法傳回小於或等於給定鍵的最大鍵，或如果沒有該鍵，則傳回 null。
  - https://www.yxjc123.com/post/v0i7dl
  - https://www.geeksforgeeks.org/treemap-floorkey-in-java-with-examples/

### 20240923
- python test : `flexmock`
   - https://docs.python.org/zh-tw/3/library/unittest.mock-examples.html
   - https://pypi.org/project/flexmock/
   - https://wsfdl.com/python/2015/06/02/Python%E7%9A%84%E6%B5%8B%E8%AF%95%E4%B9%8Bmock.html
   - https://flexmock.readthedocs.io/en/latest/start/

### 20240922
- Rx Java `fromCallable` example:
- Callable Implementation: The lambda expression () -> sendEmail() is replaced by an anonymous inner class that implements Callable<SmtpResponse>. The call() method returns the result of the sendEmail() method.
- fromCallable: The fromCallable(callable) method creates an Observable from the Callable object.
```java
/** V1 : lambda expression */
import static rx.Observable.fromCallable;

Observable<SmtpResponse> rxSendEmail(Ticket ticket) {
    // Create a synchronous Observable
    return fromCallable(() -> sendEmail());
}

/** V2 : WITHOUY lambda expression */
import static rx.Observable.fromCallable;
import java.util.concurrent.Callable;

Observable<SmtpResponse> rxSendEmail(Ticket ticket) {
    // Create a Callable object that calls sendEmail()
    Callable<SmtpResponse> callable = new Callable<SmtpResponse>() {
        @Override
        public SmtpResponse call() throws Exception {
            return sendEmail();
        }
    };

    // Create a synchronous Observable from the Callable
    return fromCallable(callable);
}


/**  equivalent code of lambda expression above */
Callable<SmtpResponse> callable = new Callable<SmtpResponse>() {
    @Override
    public SmtpResponse call() throws Exception {
        return sendEmail();
    }
};

Observable<SmtpResponse> observable = Observable.fromCallable(callable);
```



### 20240908
- Rx Java `fromCallable`:
   - https://blog.csdn.net/u010784887/article/details/79320856
   - https://blog.csdn.net/dingshuhong_/article/details/51088069
   - https://blog.51cto.com/u_16099261/7079805
   - [code example](https://github.com/yennanliu/JavaHelloWorld/blob/main/dev_projects/RxJava/RxJava/src/main/java/com/yen/Util/FileUtil.java#L48)
  ```java
  // example code
   return Single.fromCallable(
            () ->
                //  NOTE !! : java.nio.file.Files
                Files.list(Paths.get(dir))
                    .filter(file -> !Files.isDirectory(file))
                    .map(
                        file -> {
                          System.out.println(
                              "file = " + file + " filename = " + file.getFileName());
                          return file;
                        })
                    .collect(Collectors.toList()))
        .onErrorReturn(
            e -> {
              System.out.println("(RX) get file list exception: " + e.getMessage());
              return List.of(); // return an empty list if an error occurs
            });
  ```

### 20240901
- `lombok.SneakyThrows`:
  - https://www.cnblogs.com/acmaner/p/13967688.html
  - https://github.com/hantsy/spring-reactive-sample/blob/master/schedule/src/main/java/com/example/demo/Application.java#L18
  - 在java的異常體系中Exception異常有兩個分支，一個是運行時異常RuntimeException，一個是編譯時異常，在Exception下的所有非RuntimeException異常，例如IOException、SQLException等；所有的運行時異常不捕獲，編譯時異常是一定要捕獲，否則編譯會報錯。 `@SneakyThrows就是利用了這個機制，將目前方法拋出的異常，包裝成RuntimeException，騙過編譯器，讓呼叫點可以不用顯示處理異常資訊`。


### 20240830
- `Guice` : java dependency injection tool
  - https://github.com/google/guice/wiki/Injections
  - https://www.baeldung.com/guice
  - https://www.digitalocean.com/community/tutorials/google-guice-dependency-injection-example-tutorial
  - https://jimwayne.blogspot.com/2015/09/guice-dependency-imjection.html
  - https://blog.csdn.net/cunchi4221/article/details/107477193
  - https://peter0930260535.medium.com/java%E5%AD%B8%E7%BF%92%E7%AD%86%E8%A8%98-%E6%83%B3%E4%BA%86%E8%A7%A3google-guice-framework-%E5%85%88%E4%BE%86%E8%AA%8D%E8%AD%98dependency-injection-1c6acbdcaf9d
  - https://www.tutorialspoint.com/guice/guice_quick_guide.htm
  - https://github.com/mvpjava/google-guice-tutorials
  - https://medium.com/javarevisited/dependency-injection-using-google-guice-framework-97c3ca5a5d82
  - https://github.com/eugenp/tutorials/tree/master/di-modules/guice

### 20240824
- spring boot SQL logging level
  - https://github.com/yennanliu/SpringPlayground/blob/main/webFluxPoc/src/main/resources/application.yaml#L9
  ```
  logging:
  level:
    org:
      springframework:
        r2dbc: debug
  ```
- R2DBC client : `DatabaseClient`
   - https://github.com/yennanliu/SpringPlayground/blob/main/webFluxPoc/src/test/java/com/yen/webFluxPoc/R2DBCTest.java#L115
   

### 20240822
- Java `@inject`
  - https://blog.51cto.com/u_16175497/7155587
  - https://www.cnblogs.com/yjmyzz/p/j2ee-cdi-inject.html
  - https://blog.csdn.net/qq_34120041/article/details/53672199

### 20240818
- Bazel - build tool
  - https://bazel.build/?hl=zh-tw
  - https://bazel.build/start/java?hl=zh-tw
  - https://earthly.dev/blog/build-java-projects-with-bazel/
  - https://github.com/gautamraj/bazel-java

### 20240813
- Spring boot `SSE` (Server-Sent Events)
  - https://github.com/CodingChaozhang/spring_boot_practice_demo/blob/master/springboot_sse/Spring%20boot%E6%95%B4%E5%90%88SSE%E5%AE%9E%E7%8E%B0%E6%9C%8D%E5%8A%A1%E5%99%A8%E5%AE%9E%E6%97%B6%E6%8E%A8%E9%80%81%E6%B5%81%E4%BF%A1%E6%81%AF.md
  - https://www.baeldung.com/spring-server-sent-events
  - https://medium.com/codimis/what-is-server-sent-event-sse-and-how-to-use-it-in-java-spring-boot-7f4ffa828882
  - SSE VS websocket
    - https://youtu.be/xUux3Ycjh7U?si=2FmjgXG0iBE6NUTl&t=1141


### 20240812
- Protobuf
  - https://www.wdbyte.com/tool/protobuf/
  - https://www.tizi365.com/archives/367.html
  - https://github.com/Byron4j/CookBook/blob/master/Protobuf/ProtobufTutorial/Protobuf%E5%9F%BA%E7%A1%80%E6%95%99%E7%A8%8B.md

### 20240811
- Java grpc
  - https://github.com/yennanliu/til/blob/master/doc/grpc_vs_http.md
  - https://youtu.be/qEB3yFzETVs?si=rx2bn9HEsftZj2VQ
  - https://youtu.be/l1SxNef-vsA?si=kSa0qF9nXBlTlbr7

### 20240729
- 背壓 (back pressure)
   - https://youtu.be/N-c1OV3s-Tk?si=BU0bdNCEaR2hQoBC&t=918

### 20240728
- `Function` - java Lambda expression
  - https://youtu.be/H-ijsS-pfgQ?si=AL7Oqp-7hPmnVyIi
- Reactive Relational Database Connectivity (`R2DBC`)
  - https://r2dbc.io/
  - https://spring.io/projects/spring-data-r2dbc

### 20240727
- Servlet（Server Applet)
   - https://zh.wikipedia.org/zh-tw/Java_Servlet
   - Servlet（Server Applet），全稱Java Servlet。是用Java編寫的伺服器端程式。其主要功能在於互動式地瀏覽和修改資料，生成動態Web內容。狹義的Servlet是指Java語言實現的一個介面，廣義的Servlet是指任何實現了這個Servlet介面的類別，一般情況下，人們將Servlet理解為後者。
  - Servlet執行於支援Java的應用伺服器中。從實現上講，Servlet可以回應任何類別型的請求，但絕大多數情況下Servlet只用來擴充基於HTTP協定的Web伺服器。
- Java JUC `ExecutorService`: `submit() VS execute()`
  - https://www.cnblogs.com/handsomeye/p/6225033.html
  - execute()和submit()方法的差異：
    - 1. 接收的參數不一樣
    - 2. submit()有回傳值，而execute()沒有
  - 例如，有個validation的task，希望該task執行完後告訴我它的執行結果，是成功還是失敗，然後繼續下面的操作。
    - 3. submit()可以進行Exception處理;

### 20240718
- java `Class<?>`
  - https://github.com/yennanliu/JavaHelloWorld/blob/main/src/main/java/dev/ClassType.java#L38

### 20240708
- Spring boot `Qualifier`
   - https://kucw.io/doc/springboot/8/
   - https://blog.csdn.net/qq78442761/article/details/114572648
   ```
   @Qualifier 的用途，是去指定要注入的 Bean 的「名字」是什麼，進而解決同時有兩個同樣類型的 Bean 存在的問題
   ``` 
- Spring boot thread pool
   - https://blog.csdn.net/u010986241/article/details/138205146
   - https://github.com/yennanliu/SpringPlayground/pull/158/commits/aeba8fa68973e4ca7439e0563a2e28a15497d4ae


### 20240705
- java `Future.cancel`
  - https://my.oschina.net/nipin/blog/795485
  - https://wenku.csdn.net/answer/5a6647277c684b3c912f20f177fb5f1a
- java `newScheduledThreadPool`
  - https://www.cnblogs.com/ZXF6/p/14012036.html
  - https://www.jianshu.com/p/a21081cdc1d9
- java `ExecutorService`
  - https://ithelp.ithome.com.tw/m/articles/10207656

### 20240702
- Java get thread memory usage
  - https://blog.csdn.net/xlxxcc/article/details/51121324
  ```bash
  udo jstack -l 14949
  ```

### 20240530
- IntelliJ compile project as jar
  - https://matthung0807.blogspot.com/2022/08/intellij-build-executable-jar.html

### 20240527
- RX Java
  - https://ithelp.ithome.com.tw/users/20141418/ironman/4617
  - https://www.baeldung.com/rx-java
  - https://eric-hisuyi.medium.com/%E4%BB%8B%E7%B4%B9-rxjavar-6374a90f55a8
  - https://juejin.cn/post/6844903656878243847
  - https://www.youtube.com/watch?v=7mbjhNCWqvs&list=PLZ3FH0lcV0117kiek3g-qiQDkO4ezy_Ro
  - https://youtu.be/EExlnnq5Grs?si=fDg8PI4BDW4EmqaQ
  - https://github.com/WebDevSquad/reactive-java-workshop/tree/master
- GCP VM auto-scaling
  - https://kejyuntw.gitbooks.io/google-cloud-platform-learning-notes/content/google-compute-engine/auto-scaling/auto-scaling-README.html

### 20240526
- `jps -l` show running java progress
    - https://javaguide.cn/java/jvm/jdk-monitoring-and-troubleshooting-tools.html#jps-%E6%9F%A5%E7%9C%8B%E6%89%80%E6%9C%89-java-%E8%BF%9B%E7%A8%8B

### 20240524
- When MySQL index failed
  - https://www.51cto.com/article/702691.html
  - https://xiaolincoding.com/mysql/index/index_lose.html#where-%E5%AD%90%E5%8F%A5%E4%B8%AD%E7%9A%84-or
- Why redis is fast?
   - https://blog.csdn.net/CSDN2497242041/article/details/120755188
   - https://boilingfrog.github.io/2022/01/07/%E4%B8%BA%E4%BB%80%E4%B9%88redis%E7%9A%84%E6%9F%A5%E8%AF%A2%E6%AF%94%E8%BE%83%E5%BF%AB/
- Redis部署模式
   - 主從複製模式 (Master-Slave Replication)
   - 哨兵模式 (Sentinel)
   - 叢集模式 (Cluster)
     - https://hackmd.io/@tienyulin/redis-master-slave-replication-sentinel-cluster

### 20240620
- SSL (Secure Sockets Layer)
  - https://www.cloudflare.com/zh-tw/learning/ssl/what-is-ssl/
- Flask + SSL
  - https://medium.com/@charming_rust_oyster_221/flask-%E9%85%8D%E7%BD%AE-https-%E7%B6%B2%E7%AB%99-ssl-%E5%AE%89%E5%85%A8%E8%AA%8D%E8%AD%89-36dfeb609fa8
  - https://blog.miguelgrinberg.com/post/running-your-flask-application-over-https
- Flask + socketIO
  - https://medium.com/@charming_rust_oyster_221/%E4%BD%BF%E7%94%A8-flask-socketio-%E5%AE%8C%E6%88%90-websocket-%E9%9B%99%E5%90%91%E9%80%9A%E8%A8%8A-49fd734f52ae
- IntelliJ format code with `google java code format plugin`
  - https://stackoverflow.com/questions/42979700/how-to-configure-google-java-code-formatter-in-intellij-idea-17
  - https://github.com/yennanliu/utility_shell/blob/master/intellij/intellij_command.sh#L32
  ```
  # step 1) install plugin
  # step 2) enable plugin in whole project
  # step 3) go to java dir / file, press "Option + Command + L" format code ( if do on dir, then can format all files under dir at once)
  ```
  - extra config : https://github.com/google/google-java-format/blob/master/README.md#intellij-jre-config

### 20240530
- Java : `LinkedHashMap` - hashMap with ordering feature
  - https://yanglukuan.github.io/2017/09/05/java/Java%E9%9B%86%E5%90%88%E6%A1%86%E6%9E%B6%E4%B9%8BLinkedHashMap%E8%AF%A6%E8%A7%A3/
  - https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html
  - https://www.baeldung.com/java-linked-hashmap
  - https://doc.yonyoucloud.com/doc/wiki/project/java-collection/linkedhashmap.html#:~:text=LinkedHashMap%20%E6%98%AFHashMap%20%E7%9A%84%E4%B8%80%E4%B8%AA,null%20%E5%80%BC%E5%92%8Cnull%20%E9%94%AE%E3%80%82

- Java : `Entry` - static internal class, for creating a single linked list (example : for LinkedHashMap)
    - https://blog.csdn.net/weixin_44874132/article/details/113367441
    - https://blog.csdn.net/yaomingyang/article/details/78748130
  
### 20240522
- Node js update Mysql client for Mysql 8.x.x
  - use `mysql2` instead of `mysql` client lib
  - https://www.npmjs.com/package/mysql2
  - https://www.npmjs.com/package/@types/mysql
  - https://blog.csdn.net/Mr_Bobcp/article/details/135937091

### 20240423
- K8S basic
  - https://youtu.be/E8NuVrhsCfg?si=aZcEv4uPmgbwzRLs&t=270
  - <p><img src ="./doc/pic/k8s_concept_1.png" ></p>


### 20240422
- VS Code change theme
  - https://blog.csdn.net/qq_21237549/article/details/121515693
- VS code enable TS syntax checks inline
  - https://stackoverflow.com/questions/43908813/how-to-setup-vscode-to-show-typescript-error-inline
  - Steps
    - 1. Edit in setting.json : "editor.hover.enabled": true
    - 2. Settings > TypeScript › Validate: Enable
```json
# .vscode/settings.json
{
    "files.autoSave": "afterDelay",
    "editor.hover.enabled": true
}
```

### 20240417
- AWS RDS Mysql 5.x -> 8.x Upgrade
  - https://aws.amazon.com/cn/blogs/china/amazon-rds-for-mysql-5-7-to-8-0-upgrade-guide/
  - https://www.wake.wiki/archives/mysql57%E5%8D%87%E7%BA%A7%E5%88%B0mysql80%E7%9A%84%E5%AE%9E%E8%B7%B5%E5%88%86%E4%BA%AB -- check script
  - https://dev.mysql.com/doc/refman/8.0/en/upgrading.html -- official doc
  - https://downloads.mysql.com/archives/shell/ - download validate script

### 20240414
- Spring boot create modules under module
  - https://youtu.be/zisQrnBHvn0?si=l53lvIr4Ba978Msl&t=437

### 20240411
- Spring security auth with cookie, token
 -  https://youtu.be/GP5dAxqcO54?si=hc39rO8Py6rWl-58
 - <p><img src ="./doc/pic/spring_security_token.png" ></p>
 - <p><img src ="./doc/pic/spring_security_token2.png" ></p>


### 20240408
- Spring security auth user from DB (custom userid, pwd)
  - https://www.youtube.com/watch?v=JhX1pv1iCFk&list=PLmOn9nNkQxJEnBjOMEXPLRjoTRNvhHIl2&index=8
  - https://youtu.be/HCJH6I5egJk?si=hig7yhJEfPMomAEl
- Spring security custom config (哪些endpoints可被訪問, 跳轉路徑..)
  - https://youtu.be/UWkOQZzAumw?si=KDwX0-1VVQB4yOXW&t=490

### 20240404
- IntelliJ 在 3rd party library source code 加斷點
    - https://youtu.be/uNdIUa_gEVY?si=mhBgwmZF8RSJLs0P&t=470

### 20240401
- AWS Cloudwatch - Slack integration
   - https://medium.com/verybuy-dev/%E5%B0%87-aws-cloudwatch-alarms-%E7%99%BC%E4%BD%88%E5%88%B0-slack-c283959a90ca
   - https://www.youtube.com/watch?v=ox_HJ8w7FPI
     - code : https://github.com/antonputra/tutorials/tree/main/lessons/122
   - msg format
     - https://github.com/assertible/lambda-cloudwatch-slack

### 20240315
- Express js auto generates Swagger doc, and populate
  - https://blog.csdn.net/weixin_48390984/article/details/131962926

### 20240314
- add swagger to NodeJS
  - https://dev.to/desmondsanctity/documenting-nodejs-api-using-swagger-4klp 

### 20240308
- Terraform build ECS service
  - EC2
    - https://spacelift.io/blog/terraform-ecs
  - Fargete
    - https://erik-ekberg.medium.com/terraform-ecs-fargate-example-1397d3ab7f02

### 20240305
- AWS Terraform create app runner with ECR
 - https://medium.com/kocsistem/how-to-deploy-docker-image-to-aws-app-runner-with-terraform-5048eecff047
 - https://prashant-48386.medium.com/terraform-deploy-docker-image-on-aws-apprunner-from-ecr-repository-8ed5423bf3d4

### 20240226
- RDS Mysql upgrade
  - https://aws.amazon.com/cn/blogs/china/amazon-rds-for-mysql-5-7-to-8-0-upgrade-guide/
  - https://aws.amazon.com/cn/blogs/china/amazon-rds-for-mysql-5-7-to-8-0-pre-check/
  - https://blog.bitipcman.com/rds-mysql-57-to-8-major-version-upgrade/
  - https://docs.aws.amazon.com/zh_tw/AmazonRDS/latest/UserGuide/USER_UpgradeDBInstance.MySQL.html

### 20240222
- Spring boot `mockMvc` test controller
   - https://youtu.be/es_fTKyfI4w?si=0i4y2DVyQrNYKeUw&t=1726

### 20240217
- Python scrapy 爬蟲框架
  - https://www.runoob.com/w3cnote/scrapy-detail.html
  - https://www.youtube.com/watch?v=fnwvYAtCFko
  - https://medium.com/seaniap/python%E7%B6%B2%E9%A0%81%E7%88%AC%E8%9F%B2-scrapy%E7%9A%84%E5%AE%89%E8%A3%9D%E8%88%87%E4%BD%BF%E7%94%A8%E5%85%A5%E9%96%80-1-878598d7e0e1
- Spring boot redis lock 3rd party pkg
   - https://github.com/kekingcn/spring-boot-klock-starter
   - https://www.tw511.com/a/01/51578.html

### 20240215
- Spring @Configuration 介紹
  - https://www.youtube.com/watch?v=YkY__WrqejM&list=PLSGSXGjRyTbYqL_tsaFvsyqc0sNDv4j2g&index=26
- Java 常用名詞中英對照
  - https://www.cnblogs.com/harry335/p/5366481.html
  - https://blog.csdn.net/cwdysg/article/details/60952558
- Java 對象 (object) VS 實例 (instance)
  - `實例是對象的實例化`, Car.java是對象, 而 Car car1 = new Car(), car1 是實例
  - https://blog.csdn.net/jinheng_/article/details/109029982
- Spring boot add a custom query in JpaRepository
 ```java
    // Define custom query native sql query with name param
    @Query(value= "select * from employees e where e.first_name =:firstName and e.last_name = :lastName", 
    nativeQuery = true )
    Employee findByNativeSQLNameParam(@Param("firstName") String firstName, @Param("lastName") String lastName);
 ```
 - https://mohosinmiah1610.medium.com/spring-boot-unit-testing-repository-layer-492bd004d417

### 20240214
- JDWP : java遠程調用測試
 - https://youtu.be/Z70NBYFYl0s?si=jZ8-SLuIlKqhcJ-V
 - https://www.jianshu.com/p/4b322505087f
 - https://qsli.github.io/2018/08/12/jdwp/

### 20240212
- 股票除權息
  - https://www.sinotrade.com.tw/richclub/aiinvest/-5ea7edfd0d95d31484fdead5
  - https://www.sinotrade.com.tw/richclub/aiinvest/-62bbe71461e0f7202caa5570

### 20240211
- Jmeter makes POST request
  - https://github.com/yennanliu/utility_shell/tree/master/jmeter/pic

### 20240210
- Postman pressure test
  - Right-click "collections" and select "run collection" (NOT click endpoint), then ...
  - https://juejin.cn/post/7108288696025088008

### 20240126
- Zeppelin Flink interpreter setting
    - https://www.cnblogs.com/shine-rainbow/p/zeppelin-an-zhuang-ji-pei-zhihive-hespark-jie-shi.html

### 20240120:
- Postman : pressure test
  - https://blog.csdn.net/qq_43842093/article/details/125016545
  - https://apifox.com/apiskills/postman-pressure-testing-guide/
  - https://hackmd.io/@mko123654/HkJZiE689

### 20240119
- Web : 會話控制方式:
  - token
  - session
  - cookie
  - [ref](https://www.youtube.com/watch?v=UeENe6tys_U&list=PLmOn9nNkQxJGOPF4yPJ_H8lyn73KBcPtP&index=168)
  - [cookie VS session](https://www.youtube.com/watch?v=qUKeEzl1wPI&list=PLmOn9nNkQxJGOPF4yPJ_H8lyn73KBcPtP&index=178)
  - [sesssion intro](https://www.youtube.com/watch?v=lzFRXiipArg&list=PLmOn9nNkQxJGOPF4yPJ_H8lyn73KBcPtP&index=177)

### 20240117
- TS transaction library : TypeORM
  - https://blog.csdn.net/qq_33270001/article/details/121181295
  - https://hackmd.io/@yygg/rJPQmsLG2?utm_source=preview-mode&utm_medium=rec

### 20240114

- Stock 技術分析 : KD指標(Stochastic Oscillator)
    - https://www.cmoney.tw/learn/course/technicals/topic/484
    - https://www.oanda.com/bvi-ft/lab-education/technical_analysis/use_kd/
    - https://rich01.com/what-is-kd-indicator/

### 20240113

- Java 受檢例外（Checked Exception), 執行時期例外（Runtime Exception）

  - 受檢例外（Checked Exception)
    - 在某些情況下例外的發生是可預期的，例如使用輸入輸出功能時，可能會由於硬體環境問題，而使得程式無法正常從硬體取得輸入或進行輸出，這種錯誤是可預期發生的，像這類的例外稱之為「受檢例外」（Checked Exception），對於受檢例外編譯器會要求您進行例外處理，
  
  - 執行時期例外（Runtime Exception
    - 像 NumberFortmatException 例外是「執行時期例外」（Runtime exception），也就是例外是發生在程式執行期間，並不一定可預期它的發生，編譯器不要求您一定要處理，對於執行時期例外若沒有處理，則例外會一直往外丟，最後由 JVM 來處理例外，JVM 所作的就是顯示例外堆疊訊息，之後結束程式。

  - Thoughts
    - 如果您在方法中會有例外的發生，而您並不想在方法中直接處理，而想要由呼叫方法的呼叫者來處理，則您可以使用 "throws" 關鍵字來宣告這個方法將會丟出例外，例如 java.ioBufferedReader 的 readLine() 方法就聲明會丟出 java.io.IOException。使用 "throws" 聲明丟出例外的時機，通常是工具類別的某個工具方法，因為作為被呼叫的工具，本身並不需要將處理例外的方式給定義下來，所以在方法上使用"throws"聲明會丟出例外，由呼叫者自行決定如何處理例外是比較合適的，您可以如下使用 "throws" 來丟出例外：

  - Ref
    - https://github.com/JustinSDK/JavaSE6Tutorial/blob/master/docs/CH10.md

### 20240112
- JS Promise
    - https://www.runoob.com/js/js-promise.html
    - https://www.runoob.com/nodejs/nodejs-mongodb.html

### 20240109
- VSCode NodeJs 語法提示
    - https://blog.csdn.net/honeycandys/article/details/123489268
    - https://juejin.cn/s/vscode%20nodejs%E4%BB%A3%E7%A0%81%E6%8F%90%E7%A4%BA

### 20240107
- Steps when FE loads HTML (how many requests FE sends to BE ??)
  - https://www.youtube.com/watch?v=mw0fcq3V5rQ&list=PLmOn9nNkQxJGOPF4yPJ_H8lyn73KBcPtP&index=55
    - get HTML
    - get CSS
    - get pic
    - get JS

### 20240106
- Zeppelin SDK + Flink
    - https://www.laitimes.com/article/1pl86_1vmmq.html
    - https://github.com/apache/zeppelin/tree/master/zeppelin-client-examples/src/main/java/org/apache/zeppelin/client/examples - example code
    - https://lrting.top/backend/7737/
    - https://lrting.top/backend/8097/

### 20240103

- InnoDB
  - 是MySQL和MariaDB的資料庫引擎之一，最初由MySQL AB發行。InnoDB由Innobase Oy公司所開發，2006年五月時由甲骨文公司併購。與傳統的ISAM與MyISAM相比，InnoDB的最大特色就是支援了ACID相容的事務（Transaction）功能，類似於PostgreSQL
  - [wiki](https://zh.wikipedia.org/zh-tw/InnoDB#:~:text=InnoDB%EF%BC%8C%E6%98%AFMySQL%E5%92%8CMariaDB,%EF%BC%89%E5%8A%9F%E8%83%BD%EF%BC%8C%E9%A1%9E%E4%BC%BC%E6%96%BCPostgreSQL%E3%80%82)
  - Other Mysql engine : MyISAM

### 20231230
- Spring boot `@bean`
    - 在用@Configuration修飾class後, 在方法上使用`@bean`, 則該方法會自動被註冊入Spring容器, 進行IOC管理(inverse of control)
    - e.g. @Configuration類似於xml文件的配置, 而@bean類似於xml文件裡的配置k-v
    - https://blog.51cto.com/u_15067225/2900410
    - https://blog.csdn.net/z69183787/article/details/108105329
    - https://youtu.be/BXjMbUVs0rY?si=uRgcgOF5grj1MPtb&t=548
- Zookeeper distribution lock client library written in Java - curator
    - https://github.com/yennanliu/curator

### 20231225
- Cache 三大現象
  - 緩存穿透
  - 緩存擊穿
  - 緩存雪崩

### 20231222
- Spring boot exclude sub lib in pom dep
    - [code example](https://github.com/timebusker/spring-boot/blob/master/spring-boot-5-Async/pom.xml#L22)
- Spring boot async (multi thread)
  - https://github.com/timebusker/spring-boot/blob/master/spring-boot-5-Async/src/main/java/cn/timebusker/config/TaskExecutorConfig.java
  - https://zhuanlan.zhihu.com/p/134636915
  - https://www.cnblogs.com/rhy2103/p/16596219.html

### 20231220
- Flink
  - checkpoint
  - checkpoint VS save point ?
    - https://zhuanlan.zhihu.com/p/79526638
    - https://cloud.tencent.com/developer/article/1780677
  - job manager VS task manager
    - job manager ~= master
    -  task manager ~= worker manager
    - https://nightlies.apache.org/flink/flink-docs-master/zh/docs/concepts/flink-architecture/
    - https://nightlies.apache.org/flink/flink-docs-master/zh/docs/try-flink/flink-operations-playground/#:~:text=%E4%B8%80%E4%B8%AAFlink%20%E9%9B%86%E7%BE%A4%E6%80%BB%E6%98%AF,%E7%BB%84%E6%88%90%E4%BA%86%E4%B8%80%E4%B8%AAFlink%20Job%E3%80%82
- Kafka
  - 資料不遺漏 實現方式?
    - via `Ack`
    - [ref](https://github.com/yennanliu/CS_basics/blob/master/doc/faq/kafka/faq_kafka.md#3-how-kafka-avoid-data-missing-)
  - Topic or partition can have ordering ?
    - ONLY partition ordering (Topic is NOT ordering, or lost parallism), but cusumer can consume in ordering
    - https://www.cnblogs.com/yisany/p/14736360.html
  - `Exactly once` 底層實現方式? (Idempotence + Transaction)
    - 冪等性 Idempotence
    - 事務性 Transaction
    - <p><img src ="./doc/pic/kafka_Idempotence.png" ></p>
    - <p><img src ="./doc/pic/kafka_Transaction_1.png" ></p>
    - <p><img src ="./doc/pic/kafka_Transaction_2.png" ></p>
    - https://www.lixueduan.com/posts/kafka/10-exactly-once-impl/
    - https://blog.csdn.net/zc19921215/article/details/108466393#:~:text=Kafka%E5%B9%82%E7%AD%89%E6%80%A7%EF%BC%9A,number%E8%BF%99%E4%B8%A4%E4%B8%AA%E6%A6%82%E5%BF%B5%E3%80%82
    - https://github.com/yennanliu/CS_basics/blob/master/doc/faq/kafka/faq_kafka.md#2-how-does-kafka-implement-exactly-once-
- Redis
  - pros and cons
    - pros:
      - 資料儲存在內存， 讀寫速度快，效能優異
      - 支援資料持久化，便於資料備份、恢復
      - 支援簡單的事務，操作滿足原子性
      - 支援String、List、Hash、Set、Zset五種資料類型，滿足多場景需求
      - 支持主從複製，實現讀寫分離，分擔讀的壓力
      - 支援哨兵機制，實現自動故障轉移
      - 效能極高 – Redis能讀的速度是110000次/s,寫的速度是81000次/s 。
      - 豐富的資料類型 – Redis支援二進位案例的 Strings, Lists, Hashes, Sets 和 Ordered Sets 資料類型運算。
      - 原子 – Redis的所有操作都是原子性的，同時Redis也支援對幾個操作全併後的原子性執行。
      - 豐富的特性 – Redis也支援 publish/subscribe, 通知, key 過期等等特性。
    - cons:
      - 資料儲存在內存，主機斷電則資料遺失
      - 儲存容量受到實體記憶體的限制，只能用於小資料量的高效能操作
      - 線上擴容比較困難，系統上線時必須確保有足夠的空間
      - 用於快取時，易出現’緩存雪崩‘，’快取擊穿‘等問題
      - 單執行緒 – Redis的所有操作都是單執行緒的，這會導致在高並發的情況下，Redis會成為效能的瓶頸。
      - 不支援複雜的查詢 – Redis雖然提供了豐富的資料類型，但還是不支援複雜的查詢。
      - 資料不是真正的刪除，而是被清除 – Redis刪除某個key後，會立即釋放內存，但是對於大key來說，內存釋放會比較慢。

    - https://worktile.com/kb/p/34706
    - https://ibatis.io/2iDF34
  - redis 上鎖 command
- DB
  - 上鎖 command
    - https://www.xiaolincoding.com/mysql/lock/mysql_lock.html#%E8%A1%A8%E7%BA%A7%E9%94%81
    - https://medium.com/@martin87713/mysql-lock-55ca187e4af2
  - Mysql鎖類型: (都是悲觀鎖)
    - 全局鎖
      ```sql
      # sql
      # lock
      flush tables with read lock
      # unlock
      unlock tables
      ```
    - 表鎖
      ```sql
      # lock
      #lock tables user read;
      LOCK TABLE T WRITE;
      # unlock
      #unlock tables
      UNLOCK table;
      ```
    - 行鎖
      ```sql
      select ... for update;
      ```
    - 讀寫鎖
  - 複合index, example create_time + user_id, 如果只有user_id 在where condition, 仍會有索引效果?
   -> NO,  如果 1)非使用全部複合index or 2)where 條件並非從左綴索引開始, 則複合index不發揮作用
   - 複合索引遵循最左匹配原則，只有索引中最左列匹配到，下一列才有可能被匹配。 如果左邊欄位使用的是非等值查詢，則索引右邊的欄位將不會被查詢使用，也不會被排序使用。
   - https://www.begtut.com/mysql/mysql-composite-index.html
   - https://blog.csdn.net/riemann_/article/details/94840416
   - https://www.cnblogs.com/lijiaman/p/14364171.html
   - 
- BE
  - 分庫transaction 如何設計? 實現?
  - 死鎖問題如何發生? 解決方式?
    - https://note.dolyw.com/database/01-MySQL-Lock.html#_6-3-%E5%A6%82%E4%BD%95%E9%98%B2%E6%AD%A2%E6%AD%BB%E9%94%81
  - DB isolcation ? 不同層級?

### 20231218
- Spring boot: `@Component`
   - Spring 啟動後, 會掃描, 初始化該類的無參數構造方法, 並將初始化後的instance放入spring容器
   - so the instance can be injected to the container (if NOT bean, service, controller...)
   - https://youtu.be/dcmhIij3eNM?si=NW2Z4wW_5t6_HitP&t=113
   - https://youtu.be/V5iKz8HPiI4?si=r28o--dQURuUW494&t=395
- Spring boot : `@PostConstruct`
   - 保證該方法在無參數構造方法初始化後 立刻執行 (e.g. @Component -> @PostConstruct)
   - https://youtu.be/dcmhIij3eNM?si=3KKKz3ldEPE0_RFo&t=122
```java
// java

@Component
public class ZKClient{

   @PostConstruct
   public void init(){
  }
}
```

### 20231212
- Java Spring boot OAuth2 login with google
  - https://www.codejava.net/frameworks/spring-boot/oauth2-login-with-google-example
  

### 20231211
- Java : Sorting, Comparable VS Comparator
 - https://www.pkslow.com/archives/java-sorting
 - https://openhome.cc/zh-tw/java/collection/comparator/
 - https://blog.csdn.net/dl962454/article/details/112731217

### 20231209

- Java distribution lock POC
  - Redis
  - MySQL
  - Zookeeper
  - other 3rd party tools

- Java CDC(Change Data Capture) POC
    - https://medium.com/@systemdesignbychk/system-design-demystifying-change-data-capture-cdc-in-event-driven-microservices-using-debezium-7ed24336bc5a
    - https://cloud.tencent.com/developer/article/1483833?fbclid=IwAR1IavrHB41EBjTavtrkIJUSLb1S6o4bKippEKl0L9u65vvwC4VlYPfiPLE
    - https://github.com/confluentinc/demo-change-data-capture

### 20231206

1. mybatis 帶入變數方式? 差別
  - #{}和${}的區別是什麼？
    #{}是預編譯處理，${}是字元串替換。
    Mybatis在處理#{}時，會將sql中的#{}替換為?號，調用PreparedStatement的set方法來賦值；
    Mybatis在處理${}時，就是把${}替換成變數的值。
    使用#{}可以有效的防止SQL註入，提高系統安全性。
    https://www.zendei.com/article/70565.html
  - 批量插入語法?
  -  Mybatis VS Hibernate ?
    Hibernate屬於全自動ORM映射工具，使用Hibernate查詢關聯對象或者關聯集合對象時，可以根據對象關係模型直接獲取，所以它是全自動的。而Mybatis在查詢關聯對象或關聯集合對象時，需要手動編寫sql來完成，所以，稱之為半自動ORM映射工具。

2. redis, Zookeeper 實現分散式鎖

3. websocket實現原理
  - https://www.readfog.com/a/1662980721344614400
  - https://github.com/abbshr/abbshr.github.io/issues/22

4. 如何偵測死鎖? 看什麼metrics ? cmd ?
5. 實現 thread 方式? 如何讓資源獨享?
6. java網路框架? Netty運作方式?
7. 分庫分表方式?
8. http 連線斷開 步驟? (client <-> server)
    - 4 hands shake
    ```
    1. client 發起請求
    2. server 接受請求
    3. server 斷開連接
    4. client 斷開連接
    ```
    - https://blog.csdn.net/myzksky/article/details/80451051

9. redis 支持數據結構?
    - https://segmentfault.com/a/1190000040102333
    - https://javaguide.cn/database/redis/redis-data-structures-01.html
    - basic : string、list、hash、set、sorted set
    - 也支援更高階資料結構, e.g.：HyperLogLog、Geo、BloomFilter

10. 慢查詢? 如何優化?

11. String, StringBuilder, StringBuffer差別, 使用場景?  哪ㄧ個可以用在thread安全?
  
  - https://www.runoob.com/w3cnote/java-different-of-string-stringbuffer-stringbuilder.html
  - https://www.readfog.com/a/1633579016528171008
  - https://c.biancheng.net/view/5822.html
  
  - String VS StringBuffer 主要性能區別：`String 是不可變的對象, 因此在每次對String
    類型進行改變的時候，都會產生一個新的String 對象，然後將指針指向新的String對象`，所以經常改變內容的
    字串最好不要用String ，因為每次產生物件都會對系統效能產生影響，特別當記憶體中無引用物件多了以後， JVM 的GC
    就會開始運作，效能就會降低。

  - 使用 StringBuffer 類別時，每次都會對 StringBuffer 物件本身進行操作，而不是產生新的物件並更改物件引用。 
    所以多數情況下推薦使用 StringBuffer ，特別是字串物件經常改變的情況。

  -  use case
    - 如果要操作少量的數據，用String
    - 單線程操作大量數據，用StringBuilder
    - 多線程操作大量數據，用StringBuffer。

12. java 如何實現比較二個String是否相等 ?

### 20231205
- Redis pros and cons
  - https://prosconslab.com/articles/32/13-advantages-and-disadvantages-of-redis
    - https://bbs.huaweicloud.com/blogs/366040
    - https://juejin.cn/post/7029622373699551245
- 分散式交易 (Distributed Transactions)
    - https://rickhw.github.io/2020/05/16/DistributedSystems/Distributed-Transactions/
    - https://hackmd.io/@KingTheseus/distributed_transaction
    - https://medium.com/brobridge/%E6%B7%BA%E8%AB%87%E5%BE%AE%E6%9C%8D%E5%8B%99%E6%9E%B6%E6%A7%8B%E4%BA%A4%E6%98%93%E5%AF%A6%E7%8F%BE-b6b531b2503a
 - Java how to init Optional
    - https://www.developer.com/java/java-optional-object/#:~:text=You%20can%20create%20an%20Optional,if%20the%20value%20is%20null.
    - https://www.baeldung.com/java-optional
    - https://www.ruoxue.org/java-147-initialize-optional-in-java/

### 20231129
- Spring boot read files under /resources
    - https://www.cnblogs.com/caicz/p/17301789.html
    - [example](https://github.com/yennanliu/SpringPlayground/blob/main/springWarehouse/src/main/java/com/yen/springWarehouse/controller/DownloadController.java#L107)
    ```java
    // java
    // exmaple
    File file = new File("src/main/resources/" + downloadUrl);
    ```

### 20231128
- RedisTemplate basic API (Java redis client)
    - https://ost.51cto.com/posts/2333

### 20231127
- Fix using Swagger 2.x
  - // Fix using Swagger 2.x : https://blog.51cto.com/u_15740726/5540690
  - [commit](https://github.com/yennanliu/SpringPlayground/commit/a130670214eaa15e51705a00acafff97c939bba0)

### 20231124
- Spring boot redirect : RedirectView
    - https://matthung0807.blogspot.com/2021/02/spring-boot-redirect-url.html
    - https://blog.csdn.net/cyan20115/article/details/106551434
    - [example code](https://github.com/DenimMazuki/URLShortener/blob/master/src/main/java/urlshortener/app/controller/URLController.java#L43)
- Jackson : json <--> java class instance
    - https://cloud.tencent.com/developer/article/1704523
- Jedis : java lib for Redis
    - https://www.jianshu.com/p/a1038eed6d44
    - https://www.cnblogs.com/-beyond/p/10991139.html

### 20231123
- Common security issue when web development
 - XSS (Cross-site scripting)
 - SQL Injection
 - CSRF
 - ClickJacking
 - Open Redirect
 - DOS
 - Insecure Direct Object Reference Vulnerability
 - https://www.cloudflare.com/zh-tw/learning/security/what-is-web-application-security/
 - https://medium.com/starbugs/%E8%BA%AB%E7%82%BA-web-%E5%B7%A5%E7%A8%8B%E5%B8%AB-%E4%BD%A0%E4%B8%80%E5%AE%9A%E8%A6%81%E7%9F%A5%E9%81%93%E7%9A%84%E5%B9%BE%E5%80%8B-web-%E8%B3%87%E8%A8%8A%E5%AE%89%E5%85%A8%E8%AD%B0%E9%A1%8C-29b8a4af6e13
  

### 20231122
- Spring boot : @PathVariable VS @RequestParam
- https://www.baeldung.com/spring-pathvariable
- https://www.baeldung.com/spring-requestparam-vs-pathvariable

```
// example

// -------------------
// 1) PathVariable
// -------------------

@GetMapping("/foos/{id}")
@ResponseBody
public String getFooById(@PathVariable String id) {
    return "ID: " + id;
}

-> endpoint
http://localhost:8080/spring-mvc-basics/foos/abc
----
ID: abc

// -------------------
// 2) RequestParam
// -------------------

@GetMapping("/foos")
@ResponseBody
public String getFooByIdUsingQueryParam(@RequestParam String id) {
    return "ID: " + id;
}


-> endpoint

http://localhost:8080/spring-mvc-basics/foos?id=abc
----
ID: abc
```
  
### 20231121
- TCP VS UDP
    - https://nordvpn.com/zh-tw/blog/tcp-udp-bijiao/#:~:text=TCP%20%E6%9C%89%E9%8C%AF%E8%AA%A4%E6%AA%A2%E6%9F%A5%E5%92%8C,%E6%9C%8D%E5%8B%99%EF%BC%8C%E4%BE%8B%E5%A6%82FTP%20%E6%AA%94%E6%A1%88%E5%82%B3%E8%BC%B8%E3%80%82

 - Java concurrency example: bank
    - https://www.unlogged.io/post/java-concurrency-unlocked-a-comparative-guide-to-synchronization-tools

### 20231118
- Java mockito
    - @Mocks VS @InjectMocks
        - https://matthung0807.blogspot.com/2018/08/mockito-mockinjectmocks.html
        - https://juejin.cn/post/7056621888088309790

### 20231117
- Java : Dependency Injection (DI)
    - https://matthung0807.blogspot.com/2019/08/java-dependency-injection.html
    - https://www.digitalocean.com/community/tutorials/java-dependency-injection-design-pattern-example-tutorial

### 20231116
- junit.jupiter : fix "null pointer" error when use @Before
  - https://stackoverflow.com/questions/61692036/setup-function-is-throwing-nullpointerexception-when-using-beforeeach-in-juni
  ```
   *    -> so, do below
   *      - 1) add annotaiton : @ExtendWith(MockitoExtension.class)
   *      - 2) use @BeforeEach
  ```

### 20231114
- Java : throw exception VS try-catch
    ```
  1.throw 是語句拋出一個異常，如throw new Exception();他不處理異常，直接拋出異常；

  2.throws是表示方法拋出異常，需要呼叫者來處理，如果不想處理就一直向外拋，最後會有jvm來處理；
  
  3.try catch 是自己來捕捉別人拋出的異常，然後在catch裡面去處理。
    ```
    - https://www.cnblogs.com/JamesWang1993/p/9066593.html#:~:text=1.throw%20%E6%98%AF%E8%AF%AD%E5%8F%A5%E6%8A%9B,%E5%9C%A8catch%E9%87%8C%E9%9D%A2%E5%8E%BB%E5%A4%84%E7%90%86%E3%80%82
    - https://blog.csdn.net/ztx114/article/details/78251126
    - https://openhome.cc/zh-tw/java/exception/throw/  - Some consideration

### 20231113
- Java : try-with-resource VS try-catch-final ?
    - try-with-resource: prefer, code more elegant, resource closing already implemented automatically
  - https://javaguide.cn/java/basis/syntactic-sugar.html#try-with-resource
- JS SocketJS: common API (e.g. Stomp.over,....)
    - https://www.twblogs.net/a/5c03de16bd9eee728baac84b
- CAS (Compare And Swap) 算法
  - https://javaguide.cn/java/concurrent/java-concurrent-questions-02.html#%E5%A6%82%E4%BD%95%E5%AE%9E%E7%8E%B0%E4%B9%90%E8%A7%82%E9%94%81
  - 實現樂觀鎖(Optimistic lock)
  - compare expected val and actual val, ONLY update if they are the same

### 20231112
- Redis GUI App
    - https://github.com/RedisInsight/RedisInsight
    - https://redis.com/redis-enterprise/redis-insight/#insight-form
    - https://redis.io/resources/tools/ - list

### 20231107
- Spring @Configuration
  - recognized as config class, setup get bean method in it, then bean will be auto injected by Spring boot when app run 
  - https://youtu.be/17Igk4Podd4?si=LxQ353ybO4j4MjVz&t=767

### 20231106
- Software testing
    - Unit test
    - Functional test
    - Integration test
    - end-to-end test
    - https://moduscreate.com/blog/an-overview-of-unit-integration-and-e2e-testing/
    - https://www.twilio.com/blog/unit-integration-end-to-end-testing-difference

### 20231104
- STOMP (Simple Text Oriented Message Protocol)
  - A WebSocket implementation by Spring boot
    - https://blog.csdn.net/qq_21294185/article/details/130657375
    - https://blog.csdn.net/u013749113/article/details/131455579

### 20231103
- CSS grid
  - https://www.youtube.com/watch?v=fYcz3FUqv7M

### 20231009
- Java spring boot :  `object references an unsaved transient instance - save the transient instance before flushing` error
    - https://blog.csdn.net/wsaicyj/article/details/123966389
  ```java
  // java
  // example
  @ManyToOne(cascade = CascadeType.PERSIST)
  ```
  
### 20231008
- Java design pattern
  - 適配器模式 (Adapter Pattern)
    - 創造一個適配器 ，它用於實現上面的接口，但是所有的方法都是空方法 ，這樣，我們就可以轉而定義自己的類來繼承下面這個類即可
    - https://www.readfog.com/a/1639984655800307712
    - https://www.runoob.com/design-pattern/adapter-pattern.html
    - https://youtu.be/r4fdPmZuzmY?si=GmePG_JsutE60l0I&t=1320

### 20231006
- Ways do Client-Server bi communication
  - Comet
  - Web socket

- Web socket
  - WebSocket 是 HTML5 開始提供的一種在單個 TCP 連線上進行全雙工通訊的協定。
  - WebSocket 使得使用者端和伺服器之間的資料交換變得更加簡單，允許伺服器端主動向使用者端推播資料。在 WebSocket API 中，瀏覽器和伺服器只需要完成一次握手，兩者之間就直接可以建立永續性的連線，並進行雙向資料傳輸。
  - 在 WebSocket API 中，瀏覽器和伺服器只需要做一個握手的動作，然後，瀏覽器和伺服器之間就形成了一條快速通道。兩者之間就直接可以資料互相傳送。
  - 簡單的說，就是一次握手，持續通訊。
  - Ref
    - https://tw511.com/a/01/16646.html
    - https://www.syscom.com.tw/ePaper_New_Content.aspx?id=368&EPID=194&TableName=sgEPArticle
    - https://github.com/yennanliu/SpringPlayground/tree/main/springChatRoom
    - https://spring.io/guides/gs/messaging-stomp-websocket/

- Comet
  - Long Polling
  - Streaming

### 20231005
- Javascript print class info instead of "Object"
    - https://stackoverflow.com/questions/41336663/console-logresult-prints-object-object-how-do-i-get-result-name
  ```javascript
  // javascript
  // example
  console.log(JSON.stringify(myClass)))
  ```
- React Hook (useState, useEffect ...)
    - https://medium.com/vita-for-one/react-hooks-%E5%AD%B8%E7%BF%92%E7%AD%86%E8%A8%98-usestate-useeffect-usecontext-b11c33e69bea#:~:text=useEffect%20%E6%B8%85%E7%90%86%E6%A9%9F%E5%88%B6,%E7%A8%AE%E6%98%AF%E9%9C%80%E8%A6%81%E6%B8%85%E7%90%86%E7%9A%84%E3%80%82
    - https://medium.com/vita-for-one/react-hooks-%E5%AD%B8%E7%BF%92%E7%AD%86%E8%A8%98-usestate-useeffect-usecontext-b11c33e69bea#:~:text=useEffect%20%E6%B8%85%E7%90%86%E6%A9%9F%E5%88%B6,%E7%A8%AE%E6%98%AF%E9%9C%80%E8%A6%81%E6%B8%85%E7%90%86%E7%9A%84%E3%80%82
    - https://www.readfog.com/a/1642414651295764480

### 20231001
- Java
  - create SDK and import to project
    - https://blog.csdn.net/u012814856/article/details/113665071
    - https://www.cnblogs.com/h--d/p/13060688.html
    - https://learn.temporal.io/getting_started/java/
    - https://zhuanlan.zhihu.com/p/407358702
  - Arrays.asList VS new ArrayList()
      - https://www.baeldung.com/java-arrays-aslist-vs-new-arraylist#:~:text=asList%20method%20returns%20a%20type,the%20add%20and%20remove%20methods.
  - Continue VS break VS pass
      - https://www.digitalocean.com/community/tutorials/how-to-use-break-continue-and-pass-statements-when-working-with-loops-in-python-3

### 20230903
- Hibernate : “Detached Entity Passed to Persist” Error
  - https://www.baeldung.com/hibernate-detached-entity-passed-to-persist
    - https://blog.csdn.net/Lancis/article/details/128560064
    - code demo:
        - https://github.com/yennanliu/SpringPlayground/blob/assignment-dev-03--FE-view-dev/springAssignmentSystem/backend/SpringAssignmentSystem/src/main/java/com/yen/SpringAssignmentSystem/domain/Assignment.java#L36

### 20230901
- Spring boot security + JWT
  - https://yanbin.blog/springboot-security-jwt-token-how-to-abcs/
    - https://jwt.io/
    - https://jwt.io/introduction
    - code demo
        - https://github.com/yennanliu/SpringPlayground/blob/main/springBasics/springBootBasic1/src/main/java/com/yen/SpringBootPart1/controller/AuthController.java

### 20230819
- Zipkin Spring Cloud
    - Zipkin is an application that monitors and manages the Spring Cloud Sleuth logs of your Spring Boot application.
    - Trace spring app request
  - https://youtu.be/Cm75_MIo_aY?t=626
  - https://www.1ju.org/spring-cloud/tracing-services-with-zipkin
      - https://www.tpisoftware.com/tpu/articleDetails/2682

### 20230816
- VPC peering via CDK
  - https://blog.purple-technology.com/cross-account-vpc-peering-with-aws-cdk/
- Subnet type
    - https://docs.aws.amazon.com/zh_tw/vpc/latest/userguide/configure-subnets.html
- CDK VPC peering video
    - https://www.youtube.com/watch?v=puUpjHWW44c

### 20230814
- VPC peering
  - https://docs.aws.amazon.com/zh_tw/vpc/latest/peering/create-vpc-peering-connection.html
  - https://docs.aws.amazon.com/zh_tw/vpc/latest/peering/create-vpc-peering-connection.html#same-account-same-region
  - https://docs.aws.amazon.com/zh_tw/vpc/latest/peering/vpc-peering-routing.htmlhttps://docs.aws.amazon.com/zh_tw/vpc/latest/userguide/VPC_Route_Tables.html
  - https://rdpapa.tw/2022/09/10/aws-vpc-peering/
  - https://www.kmp.tw/post/awsvpcpeering/
  - https://medium.com/@1000lin/aws-network-planning-d1424e171846
- VPC peering debug
    - https://docs.aws.amazon.com/vpc/latest/peering/troubleshoot-vpc-peering-connections.html
    - https://docs.aws.amazon.com/vpc/latest/reachability/what-is-reachability-analyzer.html
- Create new VPC can be used by redshift ?
    - https://repost.aws/knowledge-center/vpc-redshift-associate
- VPC terms
  - VPC (Virtual Private Cloud): 在實務上我們會將需要獨立的環境(網段)，用VPC區隔開來。例如: vpc-sit、vpc-uat、vpc-prod、vit-workspace
  - Subnet : Subnet就是在VPC的網段下，再細分不同的子網段。Subnet可區分為Public、Private和Vpn-Only三種，在subnet的Route Table中，能將流量route到Internet Gateway的屬於Public Subnet；如果只能將流量route到Virtual Private Gateway就是Vpn-Only Subnet； 否則就是Private Subnet
      - Internet Gateway : Internet Gateway可以attach在vpc上，為該vpc提供向外access internet的能力。
        - NAT Gateway : NAT Gateway扮演了讓Private Subnet可以透過Net Address Translation間接向外訪問Internet的能力；也就是Source NAT。
        - Route Tables : 每個subnet都有一個Route Table，來決定Traffics的流向。
        - Peering Connection : 二個獨立的VPC之間，若需要互相溝通，則需要建立Peering Connection，在本文的範例中，將用來打通vpc-workspace和vpc-sit之間的流量。

### 20230811
- Build BI System from Scratch -- Kinesis firehose s3 prefix
  - https://catalog.us-east-1.prod.workshops.aws/workshops/a861fb26-12b0-4669-b3c3-ae1def49735d/en-US/build-analytics-system/kinesis-data-firehose

### 20230809
- Spark stream + kinesis
  - https://baixin.ink/2018/08/02/spark-streaming-kinesis/

### 20230808
- Spring integration test
  - https://youtu.be/lh1oQHXVSc0?t=1483
    - https://testcontainers.com/

### 20230804
- Cloudwatch -> Kinesis
  - https://repost.aws/zh-Hant/knowledge-center/cloudwatch-logs-stream-to-kinesis
- Akka send to Kinesis
    - https://github.com/Trigl/kinesis-producer
    - https://blog.csdn.net/Trigl/article/details/80475966
    - https://baixin.ink/2018/05/23/akka-study/
- connect to my Amazon Redshift cluster
    - My cluster can't be accessed by an Amazon Elastic Compute Cloud (Amazon EC2) instance that is in a different VPC
    - https://repost.aws/knowledge-center/cannot-connect-redshift-cluster

### 20230802
- SQL cross join
  ```sql
  -- sql
  SELECT .. FROM table_A, table_B
  ```
  - https://www.sqlshack.com/sql-cross-join-with-examples/
  - https://launchschool.com/books/sql/read/joins
  - https://www.experts-exchange.com/questions/23880407/select-from-table-a-table-b.html

### 20230731
- Java : equals() VS ==
  - https://zhuanlan.zhihu.com/p/338350987
  - https://blog.csdn.net/william_munch/article/details/115373117

### 20230726
- Route53 + API
    - https://cloudbytes.dev/aws-academy/cdk-api-gateway-with-custom-domain
    - https://github.com/rehanhaider/aws-cdk-code-samples/tree/main/apigw_route53

### 20230723
- Maven package all dependency in jar
  - https://docs.aws.amazon.com/lambda/latest/dg/java-package.html
  - https://github.com/yennanliu/LambdaHelloWorld/blob/master/lab4/KinesisClient/pom.xml#L85
```
<!-- maven.xml -->
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-shade-plugin</artifactId>
        <version>3.2.2</version>
        <configuration>
          <createDependencyReducedPom>false</createDependencyReducedPom>
        </configuration>
        <executions>
          <execution>
            <phase>package</phase>
            <goals>
              <goal>shade</goal>
            </goals>
          </execution>
        </executions>
      </plugin>
```

### 20230722
- Spring boot security social login: Github, Google
  - https://youtu.be/us0VjFiHogo
 - Spring boot security - in memory user setup
    - https://youtu.be/66DtzkhBlSA?t=515
 - AWS Lambda calculates concurrent
    - https://docs.aws.amazon.com/zh_tw/lambda/latest/dg/lambda-concurrency.html
    - https://docs.aws.amazon.com/zh_tw/lambda/latest/dg/burst-concurrency.html
- 什麼場景（不）適合使用Lambda
  - https://www.51cto.com/article/704630.html

### 20230721
- Metabase environment variables
  - https://www.metabase.com/docs/latest/configuring-metabase/environment-variables

### 20230717
- Metabase connects to DB in VPC
  - https://www.metabase.com/docs/latest/installation-and-operation/creating-RDS-database-on-AWS#decouple-your-rds-database-from-the-elastic-beanstalk-deployment
- Setup subnet in redshift console for using existing VPC
  - https://stackoverflow.com/questions/59451752/cant-access-my-vpc-in-aws-console-for-creating-my-redshift-cluster
  - https://docs.aws.amazon.com/redshift/latest/mgmt/getting-started-cluster-in-vpc.html
  - https://docs.aws.amazon.com/redshift/latest/mgmt/enhanced-vpc-enabling-cluster.html
- NAT gateways
  - https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html

### 20230715
- Step func workshop
  - https://catalog.workshops.aws/stepfunctions/en-US/basics/hello-world/step-1

### 20230710
- Redshift
  - COPY JSON to a table
    - https://docs.aws.amazon.com/redshift/latest/dg/copy-usage_notes-copy-from-json.html
      - https://www.bmc.com/blogs/amazon-redshift-copy-json-data/
        - Monitoring Amazon Redshift using CloudWatch metrics
          - https://docs.aws.amazon.com/redshift/latest/mgmt/metrics-listing.html#redshift-metrics
        - troubleshoot high or full disk usage with Amazon Redshift
          - https://repost.aws/knowledge-center/redshift-high-disk-usage
        - Policy allow Redshift spectrum query s3
          - https://repost.aws/zh-Hant/knowledge-center/redshift-resolve-access-denied-errors
          - https://www.youtube.com/watch?v=yClHAALFXRk
  
- URL VS URI
  - https://codingbeginner01.com/difference-between-uri-and-url/
    - https://www.cnblogs.com/blknemo/p/13198506.html#:~:text=URI%E5%92%8CURL%E7%9A%84%E5%8C%BA%E5%88%AB%20%E2%9F%B3&text=%E7%BB%9F%E4%B8%80%E8%B5%84%E6%BA%90%E6%A0%87%E8%AF%86%E7%AC%A6(Uniform,%E8%B5%84%E6%BA%90%E5%90%8D%E7%A7%B0%E7%9A%84%E5%AD%97%E7%AC%A6%E4%B8%B2%E3%80%82

### 20230705
- CDK create Postgre creds
    - https://blog.phillipninan.com/provision-an-rds-instance-using-the-aws-cdk-and-secrets

### 20230630
- Share S3 with Redshift in different AWS account
    - How do I COPY or UNLOAD data from Amazon Redshift to an Amazon S3 bucket in another account?
  - https://repost.aws/knowledge-center/redshift-s3-cross-account
  - https://repost.aws/zh-Hans/knowledge-center/redshift-s3-cross-account
    - https://stackoverflow.com/questions/36730820/copy-to-redshift-from-another-accounts-s3-bucket

### 20230627
- Spring Cloud AWS
  - https://youtu.be/RN8N3AA6Drw
    - https://awspring.io/
  - https://spring.io/projects/spring-cloud-aws
- Airflow setup ssh conn
  - https://3lexw.medium.com/apache-airflow-2-1-%E5%9F%BA%E7%A4%8E%E6%95%99%E5%AD%B8-3-%E7%94%A8-ssh-%E9%80%A3%E7%B5%90%E4%B8%80%E5%88%87-%E5%86%8D%E5%8A%A0%E9%BB%9E-operator-954384eac36a
  - https://docs.aws.amazon.com/zh_tw/mwaa/latest/userguide/samples-ssh.html
- Airflow XCom, xcom_pull, xcom_push
  - https://docs.astronomer.io/learn/airflow-passing-data-between-tasks?tab=traditional#example-dag-using-xcoms
- Spring JDBC connection pool
  - https://medium.com/learning-from-jhipster/14-%E6%B7%B1%E5%85%A5-jdbc-connection-pool-%E4%B8%A6%E5%B0%8E%E5%85%A5-h2-db-939adee9c50
  - https://www.baeldung.com/spring-boot-hikari
      - https://www.progress.com/tutorials/jdbc/jdbc-jdbc-connection-pooling

### 20230626
- Mapping docker port
  - https://docs.docker.com/network/
```
Flag value  Description
-p 8080:80  Map TCP port 80 in the container to port 8080 on the Docker host.
```

### 20230626
- Elastic search
  - Nested type
    - https://youtu.be/VsbIy4itz5U?t=263
      - https://www.elastic.co/guide/en/elasticsearch/reference/current/nested.html
          - https://opster.com/guides/elasticsearch/data-architecture/elasticsearch-nested-field-object-field/

### 20230623
- Airflow Docker compose
  - https://towardsdatascience.com/setting-up-apache-airflow-with-docker-compose-in-5-minutes-56a1110f4122
- Kinesis dynamic partition keys
  - https://catalog.us-east-1.prod.workshops.aws/workshops/32e6bc9a-5c03-416d-be7c-4d29f40e55c4/en-US/lab-3/lab3-1-jq-partitioner/lab3-1-2-create-fh 

### 20230620
- Spring boot
  - Controller makes HTTP call to the other endpoint (inside it)
      - https://youtu.be/08mo8sMVZnE?t=1020

### 20230619
- Specify an Amazon S3 Destination for the Delivery Stream (Kinesis)
  - https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kinesisfirehose-deliverystream.html
- firehose namespace (Kinesis -> s3)
  - https://docs.aws.amazon.com/firehose/latest/dev/s3-prefixes.html

### 20230616
- squash commits via IntelliJ
  - https://www.jetbrains.com/help/idea/edit-project-history.html#squash-commits

### 20230609
- Redshift Spectrum external tables add partition
  - https://docs.aws.amazon.com/redshift/latest/dg/c-spectrum-external-tables.html

### 20230607
- Lambda : Passing data between Lambdas with AWS Step Functions 
  - https://medium.com/@tturnbull/passing-data-between-lambdas-with-aws-step-functions-6f8d45f717c3

### 20230605
- Bulder pattern
  - https://www.digitalocean.com/community/tutorials/builder-design-pattern-in-java
  - https://howtodoinjava.com/design-patterns/creational/builder-pattern-in-java/
  - https://refactoring.guru/design-patterns/builder/java/example
- Spring boot - Swagger config
  - https://youtu.be/MmVu0sGF8vE?t=123

### 20230601
- S3 bucket size monitoring - console, cloudwatch, shell script
  - https://aws.amazon.com/blogs/storage/find-out-the-size-of-your-amazon-s3-buckets/#:~:text=3.,stored%20in%20an%20S3%20bucket.

### 20230530
- AWS eventbridge
  - https://docs.aws.amazon.com/step-functions/latest/dg/cw-events.html
- AWS lambda return status
- AWS Step function run EMR spark-submit
  - https://stackoverflow.com/questions/63025604/emr-spark-job-with-python-code-through-aws-lambda
- Redshift spectrum
  - https://aws.amazon.com/blogs/big-data/amazon-redshift-spectrum-extends-data-warehousing-out-to-exabytes-no-loading-required/

### 20230529
- Init scala spark project with IntelliJ
  - https://sparkbyexamples.com/spark/spark-setup-run-with-scala-intellij/
  - https://medium.com/@Sushil_Kumar/setting-up-spark-with-scala-development-environment-using-intellij-idea-b22644f73ef1
- P90, P99
  - https://juejin.cn/post/7057415444109459487
  - https://stackoverflow.com/questions/12808934/what-is-p99-latency


### 20230526
- Spark
  - generate schema from case class
    - https://kb.databricks.com/data/schema-from-case-class
  - StructType with ArrayType in nested structure
    - https://sparkbyexamples.com/spark/spark-array-arraytype-dataframe-column/

### 20230524
- EMR
  - aws command run EMR notebook
    - https://docs.aws.amazon.com/emr/latest/ManagementGuide/emr-managed-notebooks-headless-cli.html
  - databricks spark-redshift lib
    - https://github.com/databricks/spark-redshift
- VPC peering
  - https://docs.aws.amazon.com/vpc/latest/peering/what-is-vpc-peering.html
  - https://stackoverflow.com/questions/44968000/connection-timed-out-exception-with-spark-redshift-on-emr
  - https://docs.databricks.com/external-data/amazon-redshift.html
  - https://docs.databricks.com/administration-guide/cloud-configurations/aws/vpc-peering.html#programmatic-peering

### 20230524
- EMR, Lambda
  - Lambda run EMR job
    - https://www.startdataengineering.com/post/trigger-emr-spark-job-from-lambda/
    - https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/launch-a-spark-job-in-a-transient-emr-cluster-using-a-lambda-function.html
  - Step function run EMR job
    - https://aws.amazon.com/tw/blogs/big-data/run-a-data-processing-job-on-amazon-emr-serverless-with-aws-step-functions/

### 20230523
- EMR
  - load external jar in EMR studio (notebook)
    - https://stackoverflow.com/questions/57473914/adding-external-jars-in-emr-notebooks
    ```
    // V1
    // notebook
    %%configure -f
    {
        "conf": {
      "spark.jars":"file:///usr/share/aws/redshift/jdbc/RedshiftJDBC.jar,file:///usr/share/aws/redshift/spark-redshift/lib/spark-redshift.jar,file:///usr/share/aws/redshift/spark-redshift/lib/spark-avro.jar,file:///usr/share/aws/redshift/spark-redshift/lib/minimal-json.jar"
        }
    }
    
    // V2
    // notebook
    %%configure -f
    {
        "conf": {
      "spark.jars": "s3://YOUR_BUCKET/YOUR_DRIVER.jar"
        }
    }
    ```
  - dump data to EMR
    - https://aws.amazon.com/cn/blogs/china/new-amazon-redshift-integration-with-apache-spark/
- Spark
  - flatten array within a Dataframe in Spark
    - https://stackoverflow.com/questions/55479530/flatten-array-within-a-dataframe-in-spark
    ```scala
    // scala spark
    scala> val nested = spark.read.option("multiline",true).json("nested.json")
    nested: org.apache.spark.sql.DataFrame = [array: array<struct<a:string,b:bigint,c:string,d:string,e:bigint>>]
    ```

### 20230519
- AWS Lambda
  - install, deploy, use 3rd party libraries in Lambda py script
    - https://docs.aws.amazon.com/zh_tw/lambda/latest/dg/python-package.html

### 20230517
- Python
  - Logging facility for Python
    - https://docs.python.org/3/library/logging.html#logrecord-attributes

### 20230515
- Spark
  - read s3 and save to Redshift
    - https://aws.amazon.com/blogs/big-data/simplify-and-speed-up-apache-spark-applications-on-amazon-redshift-data-with-amazon-redshift-integration-for-apache-spark/
- Vue
  - negelect format error when build
    - update `.eslintignore`
    - https://blog.csdn.net/qq_34814495/article/details/107990319
    - https://blog.csdn.net/weixin_51169222/article/details/121329741

### 20230513
- Java
  - Multiply a String by an Integer (duplicate String N times)
    - https://stackoverflow.com/questions/26875877/how-to-multiply-a-string-by-an-integer
    ```java
    // java
        private static String multiplyString(String str, int multiplier){
      StringBuilder sb = new StringBuilder();
      for (int i = 0; i < multiplier; i++) {
          sb.append(str);
      }
      return sb.toString();
        }
    ```
  - Reverse String
    - https://stackoverflow.com/questions/49126461/java-reverse-string-method
    ```java
    // java
        public static String reverseString(String str) {
      return new StringBuilder(str).reverse().toString();
        }
    ```

### 20230509
- AWS Lambda
  - Lambda call API and write to S3
    - https://www.startdataengineering.com/post/pull-data-from-api-using-lambda-s3/
  - Processing large payloads with Amazon API Gateway asynchronously
    - https://dev.to/aws-builders/processing-large-payloads-with-amazon-api-gateway-asynchronously-1m4f

### 20230508
- Python
  - time-machine
    - https://pypi.org/project/time-machine/
  - testing
    - https://realpython.com/pytest-python-testing/
    - https://realpython.com/python-testing/

### 20230505
- Python
  - Decorator
    - https://realpython.com/primer-on-python-decorators/#further-reading
  - Test on decorator
    - https://pythonin1minute.com/how-to-test-decorators-in-python/
### 20230430
- ELK
  - Macbook M1 install ELK docker
    - https://stackoverflow.com/questions/65962810/m1-mac-issue-bringing-up-elasticsearch-cannot-run-jdk-bin-java
    ```bash
    docker run -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" docker.elastic.co/elasticsearch/elasticsearch:7.10.2
    ```
### 20230428
- Python
  - How To Use the `__str__()` and `__repr__()` Methods in Python
    - https://www.digitalocean.com/community/tutorials/python-str-repr-functions
    - The __str__() method returns a human-readable, or informal, string representation of an object.
    - The __repr__() method returns a more information-rich, or official, string representation of an object. This method is called by the built-in repr() function. If possible, the string returned should be a valid Python expression that can be used to recreate the object. 
    - Note that str() and repr() return the same value, because str() calls __repr__() when __str__() isn’t implemented.
    ```python
    # python
    # implement a class with __repr__()
    
    class Ocean:

        def __init__(self, sea_creature_name, sea_creature_age):
      self.name = sea_creature_name
      self.age = sea_creature_age

        def __str__(self):
      return f'The creature type is {self.name} and the age is {self.age}'

        def __repr__(self):
      return f'Ocean(\'{self.name}\', {self.age})'

    c = Ocean('Jellyfish', 5)

    print(str(c))
    print(repr(c))
    ```

### 20230424
- Redshift spectrum update with s3 partition
  - https://stackoverflow.com/questions/66280160/redshift-partition-external-table-by-part-of-a-string
  - https://docs.aws.amazon.com/redshift/latest/dg/c-spectrum-external-tables.html#c-spectrum-external-tables-partitioning
  - partition
    - https://blog.csdn.net/weixin_45914070/article/details/108835860
    - https://mazimou.com/p/1028648551407645222.html
  - Create external schema
    - https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_EXTERNAL_SCHEMA.html

### 20230420
- JWT (Json web tokens)
  - JSON web token (JWT), pronounced "jot", is an open standard (RFC 7519) that defines a compact and self-contained way for securely transmitting information between parties as a JSON object. Again, JWT is a standard, meaning that all JWTs are tokens, but not all tokens are JWTs.
  - Because of its relatively small size, a JWT can be sent through a URL, through a POST parameter, or inside an HTTP header, and it is transmitted quickly. A JWT contains all the required information about an entity to avoid querying a database more than once. The recipient of a JWT also does not need to call a server to validate the token.
  - https://medium.com/%E4%BC%81%E9%B5%9D%E4%B9%9F%E6%87%82%E7%A8%8B%E5%BC%8F%E8%A8%AD%E8%A8%88/jwt-json-web-token-%E5%8E%9F%E7%90%86%E4%BB%8B%E7%B4%B9-74abfafad7ba
  - https://jwt.io/
  - https://auth0.com/docs/secure/tokens/json-web-tokens
  - https://www.metabase.com/docs/latest/people-and-groups/authenticating-with-jwt#enabling-jwt-authentication
  - https://github.com/metabase/sso-examples
<p><img src ="https://github.com/yennanliu/til/blob/master/doc/pic/JWT_1.png" ></p>

### 20230417
- SSL/TLS certificate
  - https://aws.amazon.com/tw/what-is/ssl-certificate/
- Cloudfront - Lambda@Edge function (Viewer request, Origin request, Origin response, Viewer response)
  - https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/lambda-cloudfront-trigger-events.html
  - request and response 
    - https://docs.aws.amazon.com/zh_tw/AmazonCloudFront/latest/DeveloperGuide/lambda-generating-http-responses.html

### 20230319
- Deep copy, shallow copy
  - https://youtu.be/iJmOIzo4kL0?t=268
  - https://youtu.be/PU74J-hk7xg?t=1
  <p><img src ="https://github.com/yennanliu/til/blob/master/doc/pic/shallow_copy.png" ></p>
  <p><img src ="https://github.com/yennanliu/til/blob/master/doc/pic/deep_copy.png" ></p>

### 20230316
- AWS
  - CDK
    - [update CDK online directly](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/using-cfn-updating-stacks-direct.html)

### 20230315
- AWS
  - VPC subnet, CIDR
    - https://docs.aws.amazon.com/zh_tw/vpc/latest/userguide/configure-subnets.html
    - https://docs.aws.amazon.com/zh_tw/vpc/latest/userguide/vpc-subnets-commands-example.html
    - https://ithelp.ithome.com.tw/articles/10234482

### 20230314
- AWS RDS
  - VPC
    - https://docs.aws.amazon.com/zh_tw/AmazonRDS/latest/UserGuide/USER_VPC.WorkingWithRDSInstanceinaVPC.html
    - https://docs.aws.amazon.com/zh_tw/AmazonRDS/latest/UserGuide/USER_VPC.Scenarios.html
    - https://docs.aws.amazon.com/zh_tw/AmazonRDS/latest/UserGuide/CHAP_Tutorials.WebServerDB.CreateVPC.html

### 20230313
- CDK
  - Port mapping
    - https://cloud.tencent.com/developer/ask/sof/947933
    - https://stackoverflow.com/questions/69739519/cdk-fargate-map-subdomain-to-different-container-port

### 20230312
- Typescript
  - ? in attr name
    ```typescript
    // typescript
    let a{name: string, age: number};
    let b{name: string, age?: number}; // age attr for b is optional
    
    // test
    b = {name: 'iori'};
    ```
    - https://youtu.be/aUxOW6Rirhs?t=314
  - readonly
    - https://youtu.be/tA5AzJBevzo?t=838
  - class constructor : this
    - https://youtu.be/BA7IvQGBB-k?t=373
  - extends
    - https://youtu.be/K0MQLF-qH2g?t=512
  - override
    - https://youtu.be/K0MQLF-qH2g?t=1171
  - super
    - https://youtu.be/UDBhubQGmVs?t=26
    - https://youtu.be/UDBhubQGmVs?t=361 : important!!, super used in constructor
  - generic type
    - https://youtu.be/Al44tYBPy_0?t=512

### 20230310
- how to solve "The maximum number of addresses has been reached" for AWS VPC Elastic IP addresses?
  - Go to https://us-east-1.console.aws.amazon.com/servicequotas/home/services/ec2/quotas and search for "IP". Then, choose "EC2-VPC Elastic IPs".
  - https://stackoverflow.com/questions/71807998/how-to-resolve-the-maximum-number-of-addresses-has-been-reached-for-aws-vpc-el

### 20230309
- CDK
  - constructor
    - https://towardsthecloud.com/aws-cdk-construct
    - https://github.com/aws/aws-cdk/discussions/23839

### 20230304
- Java
  - volatile
    - `Java volatile 關鍵字作用是，使系統中所有線程對該關鍵字修飾的變量共享可見，可以禁止線程的工作內存對volatile修飾的變量進行緩存。`
    - https://www.baeldung.com/java-volatile
    - https://jenkov.com/tutorials/java-concurrency/volatile.html
    - https://zhuanlan.zhihu.com/p/151289085
    - https://blog.csdn.net/u012723673/article/details/80682208
    - https://cloud.tencent.com/developer/article/1803803
    - https://zhuanlan.zhihu.com/p/145902867
    - example
      - https://youtu.be/TpdPsCGsFVk?t=151
      ```java
      // java, Singleton double check (use volatile)
      public class Singleton{
        // NOTE here
        private static volatile Singleton singleton;
        private Singleton(){};
        public static Singleton getInstance(){
          if(singleton == null){
            synchronized(Singleton.class){
              if (singleton == null){
                  singleton = new Singleton();
                }
            }
          }
          
          return singleton;
        }
      }
      
      ```

### 20230301
- AWS CloudFront
  ```
  Amazon CloudFront 是一種內容交付網路 (CDN)，可加速向最終使用者交付靜態和動態 Web 內容。`
  CloudFront 透過稱為邊緣節點的全球資料中心網路交付內容。當最終使用者請求您使用 CloudFront 提供的內容時，該請求將被路由至距離最終使用者最近且延遲最低的邊緣節點。
  ```
  - https://aws.amazon.com/tw/cloudfront/getting-started/
  - https://docs.aws.amazon.com/zh_tw/AmazonCloudFront/latest/DeveloperGuide/GettingStarted.html
  - tutorial
    - https://ithelp.ithome.com.tw/articles/10192080
      - step 1) set S3 bucket as NON public
      - step 2) go to S3 bucket set up "Bucket policy" as below
      - step 3) then create cloudfront distribution with "Originaccess control settings (recommended)"
        - https://github.com/yennanliu/til/blob/master/doc/pic/cloud-front1.png
        - [Example S3 bucket policy that allows read-only access to a CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html#private-content-oac-permission-to-access-s3)
    ```json
       {
        "Version": "2008-10-17",
        "Id": "PolicyForCloudFrontPrivateContent",
        "Statement": [
      {
          "Sid": "AllowCloudFrontServicePrincipal",
          "Effect": "Allow",
          "Principal": {
        "Service": "cloudfront.amazonaws.com"
          },
          "Action": "s3:GetObject",
          "Resource": "arn:aws:s3:::yen-test-20230413/*",
          "Condition": {
        "StringEquals": {
            "AWS:SourceArn": "arn:aws:cloudfront::77777777777:distribution/EUPA2IOLE7S30"
        }
          }
      }
        ]
    }
    ```
  - video
    - https://www.youtube.com/watch?v=Vr4N_ZA-uGo

### 20230226
- Spring boot
  - logic deletion
    - https://github.com/yennanliu/SpringPlayground/blob/main/springEcommerceGuli/backend/EcommerceGuli/gulimall-product/src/main/java/com/yen/gulimall/product/entity/CategoryEntity.java#L47
  - print SQL in log
    - https://github.com/yennanliu/SpringPlayground/blob/main/springEcommerceGuli/backend/EcommerceGuli/gulimall-product/src/main/resources/application.yml#L34
### 20230225
- Spring boot
  - Entity add field NOT exists in DB table:
    - `@TableField(exist = false)`
    - [code](https://github.com/yennanliu/SpringPlayground/blob/dev-016-be-3-layer-prod-data-query/springEcommerceGuli/backend/EcommerceGuli/gulimall-product/src/main/java/com/yen/gulimall/product/entity/CategoryEntity.java#L63)
    - https://youtu.be/5aWkhC7plsc?t=646
  ```java
  // java
  @TableField(exist = false)
  private List<CategoryEntity> children;
  ```

### 20230222
- Java
  - Spring @Async VS CompletableFuture
    - https://cloud.tencent.com/developer/article/1686016
    - https://spring.io/guides/gs/async-method/

### 20230214
- Java
  - Future VS Promise, CompletableFuture ... (async call)
    - https://popcornylu.gitbooks.io/java_multithread/content/async/cfuture.html
                - https://cloud.tencent.com/developer/article/1845416
                - https://www.liaoxuefeng.com/wiki/1252599548343744/1306581182447650
                - https://www.readfog.com/a/1633195577082744832
- Spring boot
  - JpaRepository
    - JpaRepository 是作為 Repository 應用的一種繼承的「抽象介面」，他允許我們可以透過介面的使用，就直接與資料庫進行映射與溝通。
    - https://medium.com/learning-from-jhipster/20-controller-service-repository%E7%9A%84%E5%BB%BA%E7%AB%8B-1-jparepository-%E7%9A%84%E4%BD%BF%E7%94%A8-6606de7c9d41
    - https://ithelp.ithome.com.tw/articles/10194906
- Redshift
  - data sharing
    - https://www.wellarchitectedlabs.com/sustainability/300_labs/300_optimize_data_pattern_using_redshift_data_sharing/
    - https://docs.aws.amazon.com/redshift/latest/dg/considerations.html
    - [ref code](https://github.com/yennanliu/Redshift-poc/tree/main/lab5)

### 20230212
- Map Reduce
  - Reduce
  ```
  // syntax:
  // array.reduce(function(total, currentValue, currentIndex, arr), initialValue)
  // or
  // array.reduce(callback[, initialValue]);
  function(total, currentValue, index, arr): It is a required parameter used to run for each array element. It contains four parameters which are listed below:
  - total: It is the required parameter used to specify an initialValue or the previously returned value of a function.
  - currentValue: It is the needed parameter and is used to determine the value of a current element.
  - currentIndex: It is the optional parameter used to specify an array index of the current element.
  - arr: It is the optional parameter used to determine an array object the current element belongs to.
    initialValue: The optional parameter specifies the value to be passed to the function as an initial value.
  ```
  ```javascript
  // javascript
  // example:
  const data = [5, 10, 15, 20, 25];

  const res = data.reduce((total,currentValue) => {
    return total + currentValue;
  });

  console.log(res); // 75
  ```
  - https://appdividend.com/2022/03/08/javascript-reduce/
  - https://github.com/yennanliu/JS_Playground/blob/master/es6/map_reduce.html#L31

### 20230210
- [Implementing Stripe-like Idempotency Keys in Postgres](https://brandur.org/idempotency-keys?fbclid=IwAR0qoNeFHfGfcnLzD2ZrxGGCw9v07rf6xYzsRUgY_yaIOqpsh-dxx104TCs)

### 20230209
- LDAP (Lightweight Directory Access Protocol)
  - https://itman.pixnet.net/blog/post/26817279
  - https://www.okta.com/identity-101/what-is-ldap/
  - https://blog.poychang.net/ldap-introduction/
- Others
  - [the-technology-behind-githubs-new-code-search](https://github.blog/2023-02-06-the-technology-behind-githubs-new-code-search/)

### 20230208
- Message queue
  - TTL: time to live
    - https://youtu.be/xDK72L-XZps?t=455
    - msg survive time

### 20230207
- Distribution system
  - 分布式事務方案 (Distribution transaction)
    - 2PC (2 phase commit) (XA)
    - 3PC (3 phase commit) (automated TCC)
    - TCC (Try, Commit, and Cancel (TCC))
    - Local Messaging
    - Transactional Messaging
    - Best-effort Notification
    - Ref
      - https://youtu.be/fBGmuUdNejM
      - https://www.alibabacloud.com/blog/an-in-depth-analysis-of-distributed-transaction-solutions_597232#:~:text=Try%2C%20Commit%2C%20and%20Cancel%20(,%2C%20commit%2C%20and%20cancel%20interfaces.
      - https://medium.com/@dongfuye/the-seven-most-classic-solutions-for-distributed-transaction-management-3f915f331e15
      - https://betterprogramming.pub/a-tcc-distributed-transaction-made-easy-with-go-c0a38d2a8c44
      - https://www.dtm.pub/
    - TCC
      - <p><img src ="./doc/pic/tcc.png" ></p>
- Metadata discover
  - https://datahubproject.io/
- IntelliJ create test from a class directly
  - https://youtu.be/kyWllXOGMWQ?t=472

### 20230205
- Java
  - 本地事務隔離級別, 傳播行為
    - https://youtu.be/Z-sR0K5dVPw?t=944

### 20230203
- 驗證(Authentication)與授權(Authorization)
  ```
  Authentication（驗證）：確認使用者是否真的是其所宣稱的那個人的過程。
  Authorization（授權）：根據使用者的角色來授予應有的權限。
  ```
    - https://youtu.be/L8M_eXV0OVk?si=4Ce72KAIBAzdN9Kw&t=33
      - Authentication : can access the App (software)
        - example : can access a friend's house
      - Authorization : can use the function in an App
          - example : can access rooms in the house
  - https://matthung0807.blogspot.com/2018/03/authenticationauthorization.html
  - https://www.ithome.com.tw/voice/134389
  - https://www.onelogin.com/learn/authentication-vs-authorization#:~:text=Authentication%20and%20authorization%20are%20two,authorization%20determines%20their%20access%20rights.

### 20230201
- Redshift
  - optimazation
    - https://zhuanlan.zhihu.com/p/398754264
    - https://blog.csdn.net/awschina/article/details/121759986
    - https://www.infoq.cn/article/yudaymzeokmbr3zgwxag
    - https://aws.amazon.com/cn/blogs/china/overview-of-ten-amazon-redshift-performance-tuning-techniques/
    - https://docs.aws.amazon.com/zh_cn/redshift/latest/dg/c-optimizing-query-performance.html
  - table design
    - https://aws.amazon.com/cn/blogs/china/amazon-redshift-table-design-databasedata/
  - `sharding, partition, ordering, design ideas` !!!
    - https://aws.amazon.com/cn/blogs/china/amazon-redshift-table-design-databasedata/

### 20230126
- Docker
  - docker container connect to local mysql (macbook)
    - https://juejin.cn/post/6965008009009315848
    - https://blog.csdn.net/JosephThatwho/article/details/103128794
    - https://www.cnblogs.com/aaabbbcccddd/p/14405804.html
- Redshift 
  - Intro
    - http://www.ilongda.com/knowledge/paper/redshift.html
    - https://www.infoq.cn/article/3e09axb8glwhswiskfix
  - WLM queue assignment rules
    - https://docs.aws.amazon.com/redshift/latest/dg/cm-c-wlm-queue-assignment-rules.html

### 20230125
- gitignore
  - negelect all files with below name (spring boot)
  -  https://youtu.be/4NLgelF5-rk?t=546
  -  https://github.com/yennanliu/SpringPlayground/blob/main/.gitignore#L36
```bash
**/mvnw
**/mvnw.cwd
**/.idea
**/.mvn
**/.iml
**/.cmd
**/target/
.idea
```

### 20230124
- Java spring boot/cloud
  - Idea intelliJ : Create multiple modules under a project
    - https://blog.csdn.net/wangmx1993328/article/details/121189232

### 20230121
- Java spring boot + RabbitMQ
  - json serialize / deserialize
    - https://youtu.be/8x4G7rRb9zo?t=624

### 20230114
- Java spring boot : multi thread pool
  - ref1
    - https://youtu.be/c134eGL062g?t=1603
    - https://youtu.be/c134eGL062g?t=2323
    - https://youtu.be/KeDhbCdmIvs?t=61
    - https://youtu.be/s9nJeXOD0C8?t=144
  - code
    - https://github.com/yennanliu/SpringPlayground/tree/main/springAdvance/springThreadPool

### 20230108
- Java
  - ThreadLocal : share data in the same thread
    - https://youtu.be/dop2UFz4am4?t=1198
    - https://kucw.github.io/blog/2018/7/java-thread-local/
- Linux
  - Access-Control list (ACL)
    - https://youtu.be/0vYydtG1Xi4?t=1517
    - `ownwer group others`
    - R: read
    - W : write
    - X : execute
    - modfiy ACL via `chmod`

### 20221213
- HTML
  - Nu HTML checker
    - https://validator.w3.org/nu/#textarea
    - https://stackoverflow.com/questions/56667637/getting-nullpointerexception-while-converting-html-to-pdf-using-java-and-itext7
- DB
  - partial index
    - https://docs.postgresql.tw/the-sql-language/index/partial-indexes
    - https://blog.csdn.net/neweastsun/article/details/113096327

### 20221211
- MySQL
  - `group_concat()` function
    - https://www.yiibai.com/mysql/group_concat.html#:~:text=GROUP_CONCAT%20%E5%87%BD%E6%95%B0%E8%BF%94%E5%9B%9E%E4%BA%8C%E8%BF%9B%E5%88%B6%E6%88%96,%E5%8F%98%E9%87%8F%E6%9D%A5%E6%89%A9%E5%B1%95%E6%9C%80%E5%A4%A7%E9%95%BF%E5%BA%A6%E3%80%82
    - https://www.footmark.com.tw/news/database/mysql/mysql-group-concat-json/
    - https://www.w3resource.com/mysql/aggregate-functions-and-grouping/aggregate-functions-and-grouping-group_concat.php
    - https://youtu.be/k9i6bOMt4rg?t=500

### 20221130
- Java
  - sort double list
    - https://stackoverflow.com/questions/16252269/how-to-sort-a-list-arraylist
    ```java
    // java
    testList.sort((a, b) -> Double.compare(b, a));
    ```

### 20221129
- SQL
  - compress SQL code
    - https://tool.lu/sql/
    - https://www.toolnb.com/tools-lang-zh-TW/sqlFormat.html
  - Mysql text type : TEXT, TINYTEXT, MEDIUMTEXT, LONGTEXT
    - https://www.analyticsvidhya.com/blog/2020/11/guide-data-types-mysql-data-science-beginners/#:~:text=LONGTEXT%20can%20store%20the%20maximum,LONGTEXT%20takes%204%2DBytes%20overhead.
    - https://blog.csdn.net/youcijibi/article/details/80673811
    ```sql
    # mysql cmd
    alter table my_db.my_table modify sql_template LONGTEXT
    ```

### 20221115
- Sringboot Java
  -  ObjectMapper : json <--> Java Object transformation
    - https://kucw.github.io/blog/2020/6/java-jackson/
    - https://tw.gitbook.net/jackson/jackson_objectmapper.html

### 20221114
- AWS S3 token expire with IAM, access key...
  - https://aws.amazon.com/premiumsupport/knowledge-center/presigned-url-s3-bucket-expiration/
  - https://stackoverflow.com/questions/57511301/load-data-from-s3-the-provided-token-has-expired

### 20221111
- Millisecond to day/hour/min..
  - https://www.calculateme.com/time/milliseconds/to-days/900000

### 20221105
- Java
  - super()
  - https://github.com/yennanliu/SpringPlayground/blob/main/courses/springBoot_springCloud_%E9%A0%82%E7%B4%9A%E9%96%8B%E7%99%BC_src_code/chapter04-efence/src/main/java/com/wudimanong/efence/exception/ServiceException.java#L11
  ```java
  // java
      public ServiceException(Integer code, String message) {
    super(message); // TODO: double check this
    this.code = code;
      }

  ```
  - Spring boot
    - @ExceptionHandler(Exception.class)
    - @ControllerAdvice
    - https://github.com/yennanliu/SpringPlayground/blob/main/courses/springBoot_springCloud_%E9%A0%82%E7%B4%9A%E9%96%8B%E7%99%BC_src_code/chapter04-efence/src/main/java/com/wudimanong/efence/exception/GlobalExceptionHandler.java#L23

### 20221105
- Java
  - generic type
    - https://www.runoob.com/java/java-generics.html
    ```
    java 中泛型标记符：
    
    E - Element (在集合中使用，因为集合中存放的是元素)
    T - Type（Java 类）
    K - Key（键）
    V - Value（值）
    N - Number（数值类型）
    ？ - 表示不确定的 java 类型
    ```
  - stream
    - https://mycollegenotebook.medium.com/java-stream-%E7%AD%86%E8%A8%98-%E4%B8%8A-34df0e282fc8
    - https://mycollegenotebook.medium.com/java-stream-%E7%AD%86%E8%A8%98-%E4%B8%8B-d8fc2d227e16
    - https://tw511.com/a/01/22301.html

### 20221104
- Spring boot
  ```java
  // java
  @Target({METHOD, FIELD, ANNOTATION_TYPE, CONSTRUCTOR, PARAMETER}) // TODO : double check it
  @Retention(RUNTIME)
  @Documented
  @Constraint(validatedBy = {EnumValue.EnumValueValidator.class})
  ```
- Java
  - Class<?>
  

### 20221102
- Java
  - `Collectors.groupingBy`
  ```java
      Map<String, List<MyReport>> monthReportMap = myReport.stream()
        .collect(Collectors.groupingBy(MyReport::getOwnerGroupKey));
  ```
  - https://github.com/yennanliu/JavaHelloWorld/blob/e3f4dc87ddbe034d5ae1eff09ea209478596e7fc/src/main/java/dev/StreamTest1.java#L60

### 20221029
- Java
  - parse object (whatever type) to json
    - https://youtu.be/wGtcsi65arQ?t=494
    - https://blog.csdn.net/xuexi_gan/article/details/114915890
    - https://www.runoob.com/w3cnote/fastjson-intro.html
    ```java
    // java
    Map<String, List<Catelog2Vo>> result = JSON.parseObject(CatelogJSON, new TypeReference<Map<String, List<Catelog2Vo>>>() {} );
    ```

### 20221028
- Java
  - `@Import` annotation
    - https://www.itread01.com/article/1532997860.html
    - https://blog.csdn.net/tuoni123/article/details/80213050
    - https://www.jianshu.com/p/6b2f672e2446
    - https://blog.csdn.net/qq_52496081/article/details/121833395
- AWS
  - S3 presignedURL max expire time
    - https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-query-string-auth.html
      - Provides the time period, in seconds, for which the generated presigned URL is valid. For example, 86400 (24 hours). This value is an integer. The minimum value you can set is 1, and the maximum is 604800 (seven days).
      - A presigned URL can be valid for a maximum of seven days because the signing key you use in signature calculation is valid for up to seven days.
    - https://stackoverflow.com/questions/24014306/aws-s3-pre-signed-url-without-expiry-date
    - https://docs.amazonaws.cn/en_us/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html
    
### 20221024
- Java
  - Jshell (java REPL)
    - https://docs.oracle.com/javase/9/jshell/introduction-jshell.htm
    - https://www.tpisoftware.com/tpu/articleDetails/1089 

### 20221023
- System monitoring
  - Skywalking
    - https://dubbo.apache.org/zh/docs/v2.7/admin/ops/skywalking/#:~:text=%E5%88%86%E5%B8%83%E5%BC%8F%E8%B7%9F%E8%B8%AA-,Apache%20Skywalking%20%E7%AE%80%E4%BB%8B,%E9%97%B4%E5%85%B3%E7%B3%BB%E4%BB%A5%E5%8F%8A%E6%9C%8D%E5%8A%A1%E6%8C%87%E6%A0%87%E3%80%82
    - https://juejin.cn/post/7002389720315461640
    - https://www.jianshu.com/p/ffa7ddcda4ab
  - General
    - https://www.youtube.com/watch?v=6pquxpmk4R8&list=PLmOn9nNkQxJEwPjhNwGliP_bw3RjkgFCf&index=141
    - <p><img src ="./doc/pic/sys_metric1.png" ></p>
    - <p><img src ="./doc/pic/sys_metric2.png" ></p>

### 20221022
- Java
  - Java Collectors toMap()
    - https://www.baeldung.com/java-collectors-tomap
    - https://vimsky.com/zh-tw/examples/usage/collectors-tomap-method-in-java-with-examples.html
    - https://youtu.be/lq-xGkEm140?t=693
    ```java
    // java
    data.stream().collect(Collectors.toMap( k -> k.getId(), v -> {return v.gatValue()} )) 
    ```
- Nginx conf
  - <p><img src ="./doc/pic/nginx_conf.png" ></p>

### 20221019
- Java
  - x == null VS x.equals(null)
  - can also use `spring StringUtils.isEmpty` check if empty
    - https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/util/StringUtils.html

### 20221013
- Spring boot
  - Pinpoint
    - https://pinpoint-apm.github.io/pinpoint/2.1.0/main.html
    - https://blog.csdn.net/it_lihongmin/article/details/124160500
    - https://www.jianshu.com/p/03dc1377f137

### 20221004
- Spring boot
  - MapStruct
    - `XXXDTO <----> XXXVO <----> XXXBO <----> ....` transformation
    - https://www.tpisoftware.com/tpu/articleDetails/2443
    - https://springboot.io/t/topic/4162
    - https://www.itread01.com/details/MnRvMA==.html

### 20221003
- Java
  - [netty](https://netty.io/)
  - [dubbo apache](https://dubbo.apache.org/en/)

### 20220929
- sdkman
  - https://sdkman.io/

### 20220927
- Java
  - Stream map op (get collections of Stream map result)
        - <img src ="https://github.com/yennanliu/til/blob/master/doc/pic/stream_map1.png">
  - Ref
    - video
      - https://www.youtube.com/watch?v=PFtMlUlCZgY&list=PLmOn9nNkQxJEwPjhNwGliP_bw3RjkgFCf&index=81
      - https://www.youtube.com/watch?v=7JOhxs7lYbE&list=PLmOn9nNkQxJEwPjhNwGliP_bw3RjkgFCf&index=80
    - code
      - https://github.com/yennanliu/JavaHelloWorld/blob/main/src/main/java/dev/StreamMapTest.java
  ```java
  // java
  List<String> brand_list = car_list.stream().map(x -> {
            String brand = x.getBrand();
            return brand;
        }).collect(Collectors.toList());
  ```

### 20220919
- Spring boot
  - user-defined general exceptions
    - https://www.youtube.com/watch?v=UT9lRWUwDGQ&list=PLmOn9nNkQxJEwPjhNwGliP_bw3RjkgFCf&index=68

### 20220915
- Spring boot
  - `this` VS `self`

### 20220915
- Spring boot
  - `@Transactional` (事務性)
    - https://www.tpisoftware.com/tpu/articleDetails/2741
    - https://www.readfog.com/a/1637926921197162496
    - https://kknews.cc/zh-tw/code/9ggzjq8.html
    - https://www.marcobehler.com/guides/spring-transaction-management-transactional-in-depth
    - https://www.gushiciku.cn/pl/givy/zh-tw

### 20220914
- Mybatis plus lambda
  - https://www.796t.com/content/1541640975.html
  - https://blog.csdn.net/m0_37034294/article/details/82917234
  - https://blog.csdn.net/liuxing201122013/article/details/120874343
- Spring booot
  - `consumes, produces` in RequestMapping
    - https://medium.com/@lemonchen/requestmapping-%E8%A8%BB%E8%A7%A3%E4%B8%ADconsumes-produces-%E5%B7%AE%E5%88%A5-d0a9a79fdbb8
    - https://blog.csdn.net/jaryle/article/details/72965885
- HTTP
  - MIME TYPE
    - https://topic.alibabacloud.com/tc/a/network-what-is-mime-type_1_38_30917192.html
    - https://www.796t.com/p/616463.html
- Eng soft skill
  - [An Elegant Puzzle: Systems of Engineering Management](https://www.amazon.com/dp/1732265186/ref=as_sl_pc_as_ss_li_til?tag=danlebrero-20&linkCode=w00&linkId=a91305ee2692c674733bd592ec7c897d&creativeASIN=1732265186)
  - [Staff Engineer: Leadership beyond the management track ](https://www.amazon.com/Staff-Engineer-Leadership-beyond-management-ebook/dp/B08RMSHYGG)
  - [will larson twitter](https://twitter.com/Lethain)

### 20220912
- Spring boot
  - `Validation`, `valid`
    - https://bingdoal.github.io/backend/2021/10/spring-boot-validate-request-body-and-nest-validate/
    - https://bingdoal.github.io/backend/2021/10/spring-boot-validation-customize-validator-and-annotation/
    - https://morosedog.gitlab.io/springboot-20190403-springboot20/
  - `切面導向程式設計（Aspect Oriented Programming，AOP`
    - https://chikuwa-tech-study.blogspot.com/2021/06/spring-boot-aop-introduction.html
    - https://ithelp.ithome.com.tw/articles/10279178
    - https://medium.com/appxtech/spring-aop%E7%99%BD%E8%A9%B1%E6%96%87-%E6%B7%BA%E8%AB%87spring-aop%E7%9A%84%E5%AD%B8%E7%BF%92%E5%88%86%E4%BA%AB-1985489d008
  - `AOP` terms
    - https://ithelp.ithome.com.tw/articles/10270418
    - @Aspec : 用於標記切面類別。
    - @Pointcut : 標記切入點。
    - @Before : 在切入點開始處執行。
    - @After : 在切入點結尾處執行。
    - @AfterReturning : 在切入點傳回(return)內容後執行，用於對傳回內容進行一些加工處理。
    - @Around : 在切入點前後執行，並可控制何時執行切入點本身的內容。
    - @AfterThrowing : 當切入點拋出例外後執行。
- Scala
  - `ZIO` course
    - https://rockthejvm.com/p/zio
      - ZIO is a Scala toolkit that allows us to write powerful, concurrent, and high-performance applications in Scala using pure functional programming.
    - https://github.com/rockthejvm/zio-course

### 20220907
- Mysql
  - BLOB VS Binary
    - http://c.biancheng.net/view/2428.html
    - https://blog.csdn.net/weixin_42363501/article/details/113424096

### 20220904
- Web dev
  - 跨域請求 Cross-Origin Resource Sharing (CORS)
    - https://www.youtube.com/watch?v=VNP6inKmw5I&list=PLmOn9nNkQxJEwPjhNwGliP_bw3RjkgFCf&index=48
    - https://developer.mozilla.org/zh-TW/docs/Web/HTTP/CORS
- Java
  - load files under `/resources`
    - https://github.com/yennanliu/JavaHelloWorld/blob/main/src/main/java/dev/ParseCSVTest.java
    - https://stackoverflow.com/questions/15749192/how-do-i-load-a-file-from-resource-folder

### 20220903
- Spring boot
  - lombok `@Builder`
    - https://hackmd.io/@KaiChen/S145q3NP8
    - https://matthung0807.blogspot.com/2019/11/lombok-builder.html
    - https://walkonnet.com/archives/10611
  - JSP
- Java
  - set default val if null
    - https://youtu.be/5aWkhC7plsc?t=1099
    ```java
    // sample code
    (menu1.getSort() == null ? 0);
    ```

### 20220901
- PageHelper doc
  - https://pagehelper.github.io/docs/howtouse/

### 20220830
- AWS S3
  - Why is my presigned URL for an Amazon S3 bucket expiring before the expiration time that I specified?
    - https://aws.amazon.com/premiumsupport/knowledge-center/presigned-url-s3-bucket-expiration/
  - Examples: Signature Calculations in AWS Signature Version 4 (java)
    - https://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-examples-using-sdks.html#sig-v4-examples-using-sdk-java
  - How do I utilize AWS Signature v4 when generating a presigned S3 URL?
    - https://stackoverflow.com/questions/50090241/how-do-i-utilize-aws-signature-v4-when-generating-a-presigned-s3-url
  - How to check presignedURL expire time (Signature Version 4)?
    - https://stackoverflow.com/questions/46865679/amazon-s3-how-to-check-if-presigned-url-is-expired
    - `Amz-Expires is the expiration time in seconds, while X-Amz-Date is the the timestamp `

### 20220822
- Spring boot
  - cron scheduling
    - https://stackoverflow.com/questions/26147044/spring-cron-expression-for-every-day-101am
    - https://docs.spring.io/spring-framework/docs/3.2.x/spring-framework-reference/html/scheduling.html#scheduling-annotation-support
  - spring cron generator/explanation (with cron code)
    - https://www.javainuse.com/cron
    - https://codepen.io/etienne582/pen/xxOgwzX
  ```java
  * "0 0 * * * *" = the top of every hour of every day.
  * "*/10 * * * * *" = every ten seconds.
  * "0 0 8-10 * * *" = 8, 9 and 10 o'clock of every day.
  * "0 0 8,10 * * *" = 8 and 10 o'clock of every day.
  * "0 0/30 8-10 * * *" = 8:00, 8:30, 9:00, 9:30 and 10 o'clock every day.
  * "0 0 9-17 * * MON-FRI" = on the hour nine-to-five weekdays
  * "0 0 0 25 12 ?" = every Christmas Day at midnight
  ```

### 20220816
- AWS S3
  - 存取控制清單(Access Control List, ACL
    - https://zh.wikipedia.org/zh-tw/%E5%AD%98%E5%8F%96%E6%8E%A7%E5%88%B6%E4%B8%B2%E5%88%97
    - https://docs.aws.amazon.com/zh_tw/AmazonS3/latest/userguide/amazon-s3-condition-keys.html
    - https://aws.amazon.com/tw/premiumsupport/knowledge-center/s3-bucket-owner-full-control-acl/
  - `Timeout waiting for connection from pool while calling S3client.getObject`
    - https://github.com/aws/aws-sdk-java/issues/1405

### 20220814
- Spring boot
  - RestTemplate
    - https://openhome.cc/Gossip/Spring/RestTemplate.html
    - https://elim168.github.io/spring/bean/30.Spring%E4%B9%8BRestTemplate%E4%BB%8B%E7%BB%8D.html#:~:text=RestTemplate%E6%98%AFSpring%20Web%E6%A8%A1%E5%9D%97,RestTemplate%E6%93%8D%E4%BD%9C%E5%B0%86%E9%9D%9E%E5%B8%B8%E6%96%B9%E4%BE%BF%E3%80%82
    - https://www.796t.com/article.php?id=38894
    - https://zhuanlan.zhihu.com/p/78261630
- Apache JMeter
  - designed to load test functional behavior and measure performance. It was originally designed for testing Web Applications but has since expanded to other test functions.
  - https://jmeter.apache.org/download_jmeter.cgi
  - https://ithelp.ithome.com.tw/articles/10203900#:~:text=%E7%B0%A1%E4%BB%8B,Mac%20OS%20X%20%E4%B8%8A%E5%9F%B7%E8%A1%8C%E3%80%82
  - https://ithelp.ithome.com.tw/articles/10186852
  - https://stackoverflow.com/questions/22610316/how-do-i-install-jmeter-on-a-mac

### 20220811
- Freemarker
  - `freemarker.template.TemplateNotFoundException: Template not found for name “xxx.ftl“`
    - https://blog.csdn.net/hdn_kb/article/details/108405971
    - https://blog.csdn.net/weixin_45196863/article/details/119428018
    - https://www.twblogs.net/a/5efdd05ee53eaf40aa871903
    - https://www.cnblogs.com/chenfeng1122/p/6884576.html
  ```xml
  <!-- example V1 -->
  <!-- put below in <build></build> in pom.xml -->
  <resources>
            <resource>
                <directory>${basedir}/src/main/java</directory>
                <includes>
                    <include>**/*.*</include>
                </includes>
                <excludes>
                    <exclude>**/*.java</exclude>
                </excludes>
                <filtering>false</filtering>
            </resource>
        </resources>
  
  <!-- example V2 -->
  <resources>
            <resource>
                <directory>src/main/resources</directory>
                <includes>
                    <include>**/*.*</include>
                </includes>
            </resource>
        </resources>
  ```

### 20220809
- AWS S3
  - download s3 file by the URL in a browser
    - https://stackoverflow.com/questions/50151062/unable-to-download-a-file-from-s3-by-the-url-in-a-browser
  - presigned URL from S3 object
    - https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/examples-s3-presign.html
    - https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html

### 20220806
- Spring boot
  - 跨域訪問
    - jsoup
    - CORS (cross-origin resource sharing)
      - https://bbs.huaweicloud.com/blogs/346514

### 20220805
- FreeMarker
  - `Apache FreeMarker™ is a template engine: a Java library to generate text output (HTML web pages, e-mails, configuration files, source code, etc.) based on templates and changing data.`
  - https://freemarker.apache.org/
  - http://freemarker.foofun.cn/index.html
  - http://blog.appx.tw/2017/05/10/freemarker1/
  - http://blog.appx.tw/2017/05/11/freemarker2/
- DB
  - SQL jdbc connection pool
    - https://www.baeldung.com/java-connection-pooling
    - https://www.progress.com/tutorials/jdbc/jdbc-jdbc-connection-pooling

### 20220804
- Apollo
  - `conf ordering : Apollo VS local conf (e.g. application.yml, bootstrap.properties..)`
    - https://www.modb.pro/db/126648
    - https://blog.csdn.net/lonelymanontheway/article/details/119968760
    - Conclusion : `will load Apollo conf only if both (Apollo, local) are set`

### 20220803
- AWS
  - IAM key
    - https://docs.aws.amazon.com/zh_tw/IAM/latest/UserGuide/id_credentials_access-keys.html
- Spring cron setting (e.g. : `@Scheduled(cron = "0 0 12 * * * ")`)
  - https://blog.csdn.net/weixin_39925350/article/details/111391748
- `lombok @Accessors(chain=true)`
  https://blog.51cto.com/wangzhenjun/4314997
  - https://www.jianshu.com/p/67a15b2e4a92
  - https://blog.csdn.net/weixin_38229356/article/details/82937420
```java
// traditional
Person person = new Person();
person.setName("wang");
person.setSex("male");
person.setEmail("123@XXX.com");
person.setDate(new Date());
person.setAddr("NY");

// with @Accessors(chain = true)
Person person = new Person();
person.setName("wang").setSex("male").setEmail("123@xxx.com").setDate(new Date()).setAddr("NY");
```

### 20220802
- XXL-JOB
  - integrate with java (spring boot)
    - https://www.xuxueli.com/xxl-job/#3.3%20GLUE%E6%A8%A1%E5%BC%8F(Java)
    - https://www.796t.com/article.php?id=161562
    - https://iter01.com/663746.html
    - https://juejin.cn/post/7068110940499083271
- Java AWS S3 SDK
```java
import com.amazonaws.services.s3.AmazonS3;
import com.amazonaws.services.s3.AmazonS3ClientBuilder;
import com.amazonaws.services.s3.AmazonS3URI;
```

### 20220731
- Java
  - 自旋鎖 spinlock
    - https://learnku.com/articles/49689
    - https://codertw.com/%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80/748267/

### 20220728
- Java
  - JSONObject -> HashMap
    - https://stackoverflow.com/questions/21720759/convert-a-json-string-to-a-hashmap
- Python
  - GIL（Global Interpreter Lock）
    - https://iter01.com/596673.html
    - https://www.maxlist.xyz/2020/03/15/gil-thread-safe-atomic/
  - GIL VS regular lock, and their low level implementation
  - Mutable & Immutable Objects in Python
    - https://www.guru99.com/mutable-and-immutable-in-python.html
    - https://towardsdatascience.com/https-towardsdatascience-com-python-basics-mutable-vs-immutable-objects-829a0cb1530a
  - python multiprocessing vs multithreading
    - https://timber.io/blog/multiprocessing-vs-multithreading-in-python-what-you-need-to-know/
    - https://stackoverflow.com/questions/3044580/multiprocessing-vs-threading-python

### 20220727
- Airflow
  - Airflow as KafkaProducer, send event to kafka topic
    - https://pypi.org/project/airflow-provider-kafka/0.1.0/
    - https://stackoverflow.com/questions/46778171/stream-files-to-kafka-using-airflow
- Backend
  - Distributed lock - `Zookeeper, Redis, Mysql`
    - `Zookeeper` is better solution in general
    - https://codertw.com/%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80/717420/
    - https://www.796t.com/p/1123418.html
    - https://gitbook.cn/books/5dd75cffd251cc422ab2e7fb/index.html
    - https://blog.yowko.com/redlocknet-redis-lock/
    - https://yuanchieh.page/posts/2020/2020-01-14_redis-lock-redlock-%E5%8E%9F%E7%90%86%E5%88%86%E6%9E%90%E8%88%87%E5%AF%A6%E4%BD%9C/
    - https://redis.io/docs/reference/patterns/distributed-locks/
  - ScheduledThreadPool (Java)
    - https://blog.csdn.net/qq_35580883/article/details/78747263
    - https://www.jianshu.com/p/925dba9f5969
    - https://ithelp.ithome.com.tw/articles/10207656
    - https://www.cjavapy.com/article/2621/

### 20220726
- Spring boot form
  - https://www.writebug.com/explore/article/g5wnHnxy
  - https://github.com/forezp/SpringBootLearning
  - https://github.com/yennanliu/SpringPlayground/tree/main/ref_project/markdown-blog-main
- Mybatis
  - via `resultMap` do java attr - Db column name mapping
    - https://www.youtube.com/watch?v=gk_pm_Uaa_Y&list=PLmOn9nNkQxJEWFBs6hVmDC5m8SbbIiDwY&index=42
    - https://blog.csdn.net/weixin_40340362/article/details/93128692
    - https://www.796t.com/content/1547529875.html
    - https://xuzhongcn.github.io/mybatis/MyBatis-02.html
  - `org.apache.ibatis.binding.BindingException: Invalid bound statement (not found)` error
    - https://blog.csdn.net/weixin_43570367/article/details/103147854
    -> can try to rebuild maven project first

### 20220724
- Nginx : `Reverse Proxy web server`
  - Web Serveer VS Application Server, Forward Proxy VS Reverse Proxy, 反向代理
    - https://medium.com/starbugs/web-server-nginx-1-cf5188459108
    - https://www.maxlist.xyz/2020/06/18/flask-nginx/
    - https://zh.m.wikipedia.org/zh-hant/Nginx#:~:text=Nginx%EF%BC%88%E7%99%BC%E9%9F%B3%E5%90%8C%E3%80%8Cengine%20X,%E5%85%AC%E5%8F%B8%E4%BB%A5%E6%8F%90%E4%BE%9B%E6%94%AF%E6%8C%81%E6%9C%8D%E5%8B%99%E3%80%82
  - 前向代理（Proxy)（網路代理)
    - 也稱網路代理，是一種特殊的網路服務，允許一個終端（一般為客戶端）通過這個服務與另一個終端（一般為伺服器）進行非直接的連接。一些閘道器、路由器等網路裝置具備網路代理功能。一般認為代理服務有利於保障網路終端的隱私或安全，在一定程度上能夠阻止網路攻擊。
    - 前向代理作為客戶端的代理，將從網際網路上取得的資源返回給一個或多個的客戶端，伺服器端（如Web伺服器）只知道代理的IP位址而不知道客戶端的IP位
    - https://zh.wikipedia.org/zh-tw/%E4%BB%A3%E7%90%86%E6%9C%8D%E5%8A%A1%E5%99%A8
  - 反向代理
    - 反向代理在電腦網路中是代理伺服器的一種。伺服器根據客戶端的請求，從其關聯的一組或多組後端伺服器（如Web伺服器）上取得資源，然後再將這些資源返回給客戶端，`客戶端只會得知反向代理的IP位址，而不知道在代理伺服器後面的伺服器叢集的存在`。
    - 而反向代理是作為伺服器端（如Web伺服器）的代理使用，而不是客戶端。客戶端藉由前向代理可以間接存取很多不同網際網路伺服器（叢集）的資源
    - https://zh.wikipedia.org/zh-tw/%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86#:~:text=%E5%8F%8D%E5%90%91%E4%BB%A3%E7%90%86%E5%9C%A8%E9%9B%BB%E8%85%A6,%E4%BC%BA%E6%9C%8D%E5%99%A8%E5%8F%A2%E9%9B%86%E7%9A%84%E5%AD%98%E5%9C%A8%E3%80%82
  - <p><img src ="./doc/pic/reverse_proxy1.png" ></p>
  - <p><img src ="./doc/pic/reverse_proxy2.png" ></p>

### 20220722
- Mybatis plus
  - queryWrapper
    - https://blog.csdn.net/m0_37034294/article/details/82917234
  - com.baomidou.mybatisplus.extension.service.impl.ServiceImpl
    - https://www.twblogs.net/a/5c8a4f2bbd9eee35cd6a9d76

### 20220719
- Java
  - time zone enum example
    - https://github.com/roth-source/roth-lang/blob/master/roth-lang/src/main/java/roth/lang/TimeZone.java
    - https://www.w3resource.com/java-exercises/datetime/java-datetime-exercise-43.php
    - https://mkyong.com/java/java-display-list-of-timezone-with-gmt/

### 20220718
- Spring boot
  - POJO、PO、DTO、VO、BO
    - brief :
      - PO (persistent object)
      - DTO (Data Transfer Object)
      - VO (value object)
      - DAO (data access object)
      - BO (business object)
    - Ref :
      - https://hackmd.io/@MonsterLee/HJyAdgRBB
      - https://www.cnblogs.com/tooyi/p/13340374.html

### 20220716
- Mybatis grammer
  - dynamic SQL
    - https://mybatis.org/mybatis-3/dynamic-sql.html
- Postman
  - HTTP request to `gray deployment`
    - TODO
- Devop
  - Using Services to Implement Simple Grayscale Release and Blue-Green Deployment
    - https://support.huaweicloud.com/intl/en-us/bestpractice-cce/cce_bestpractice_10002.html
    - https://support.huaweicloud.com/intl/en-us/bestpractice-cce/cce_bestpractice_10003.html

### 20220715
- Java
  - map Enum type to DB
    - https://vladmihalcea.com/the-best-way-to-map-an-enum-type-with-jpa-and-hibernate/
    - https://www.baeldung.com/jpa-persisting-enums-in-jpa
    - https://thorben-janssen.com/hibernate-tips-map-enum-database-column/

### 20220709
- Mybatis paging (分頁)
  - https://www.cnblogs.com/tanghaorong/p/14017180.html
  - https://tw.gitbook.net/mybatis/mybatis_pagination.html
  - https://blog.csdn.net/feinifi/article/details/88769101
  - https://juejin.cn/post/6996303139540467749
  - https://aijishu.com/a/1060000000023074
  - https://www.google.com/search?q=mybatis+%E5%88%86%E9%A0%81&rlz=1C5CHFA_enTW908TW908&oq=mybatis+%E5%88%86%E9%A0%81&aqs=chrome..69i57j0i5i30j0i8i30.3887j0j7&sourceid=chrome&ie=UTF-8
  - code
    - https://github.com/yennanliu/SpringPlayground/blob/dev-017-prod-api-group-sub-group/springEcommerceGuli/backend/EcommerceGuli/gulimall-product/src/main/java/com/yen/gulimall/product/config/MybatisConfig.java
    - https://github.com/yennanliu/SpringPlayground/tree/dev-017-prod-api-group-sub-group/springBasics/PaginationDemo

### 20220708
- Mybatis
  - #{} VS ${}
    - https://www.w3cschool.cn/mybatis/mybatis-yta93bpj.html
  - w3school
    - https://www.w3cschool.cn/mybatis/mybatis-dyr53b5w.html

### 20220705
- Mysql
  - insert update update if duplicate
    - https://www.alibabacloud.com/help/en/analyticdb-for-mysql/latest/insert-on-duplicate-key-update
    - https://www.mysqltutorial.org/mysql-insert-or-update-on-duplicate-key-update/
    - https://blog.csdn.net/u011066470/article/details/100098626

### 20220703
- Spring Boot
  - Spring Data JPA
    - https://www.gss.com.tw/blog/spring-data-jpa-1#:~:text=Spring%20Data%20JPA%20%E6%98%AFSpring,%E4%BD%A0%E5%AF%A6%E4%BD%9C%E5%85%B6%E5%8A%9F%E8%83%BD%E3%80%82
    - https://ithelp.ithome.com.tw/articles/10194906

### 20220701
- Spring Boot
  - `@Configuration` annotation
    - https://blog.csdn.net/loongkingwhat/article/details/105752446
    - https://juejin.cn/post/7034421582034370597
    - https://iter01.com/580722.html

### 20220629
- Spring boot
  - `Error creating bean with name 'dataSource' defined in class path resource`
    - https://blog.csdn.net/wcc27857285/article/details/90679424
  - `@RequestBody VS @RequestParam`
    - https://blog.csdn.net/weixin_38004638/article/details/99655322
    - https://www.gushiciku.cn/pl/pnqB/zh-tw
  - POSTMAN sends user-defined-class with `@RequestParam` via GET request
    - https://www.twblogs.net/a/5eeec3017301656afddacbd8/?lang=zh-cn

### 20220627
- Micro service
  - CircuitBreaker (服務熔斷)
    - https://martinfowler.com/bliki/CircuitBreaker.html
    - https://youtu.be/FOHjhgdc6tw?t=371
- Spring boot
  - Paging
    - https://hackmd.io/@KaiChen/HJEN-mMVw
    - https://rumenz.com/java-topic/spring-boot2/pagination-sorting-example/index.html
    - https://matthung0807.blogspot.com/2019/09/spring-data-jpa-pagination-and-sorting.html
  - Unit test
    - https://kucw.github.io/blog/2020/2/spring-unit-test-mockito/
    - https://www.tpisoftware.com/tpu/articleDetails/1256
    - https://spring.io/guides/gs/testing-web/
    - https://www.baeldung.com/spring-boot-testing
    - [ref code](https://github.com/yennanliu/LambdaHelloWorld/blob/master/lab2/simple-handler/src/test/java/com/yen/SimpleHandlerTest.java) : unit test with mockito
    - [ref code2](https://github.com/yennanliu/JavaHelloWorld/blob/main/src/test/java/MockitoDemo/MyClassTest.java)

### 20220624
- MyBatis
  - mapper.xml, java bean - JDBC table col name mapping
    - https://youtu.be/4wWM7MmfxXw?t=1171
    - https://github.com/yennanliu/SpringPlayground/blob/main/springCloud1/cloud-provider-payment8001/src/main/resources/mapper/PaymentMapper.xml
  - enable camel style (java bean <-> SQL fields)
    - https://www.cnblogs.com/gavincoder/p/10140562.html
- `Pom.xml`
  - scope (e.g. `<scope>compile</scope>`, `<scope>provided</scope>`...)
    - https://blog.csdn.net/mccand1234/article/details/60962283
    - https://blog.csdn.net/kimylrong/article/details/50353161
    - https://segmentfault.com/a/1190000038594247

### 20220622
- Mybatis
  - `Error:java: Can‘t generate mapping method with primitive return type.`
    - https://www.cnblogs.com/andjieran/p/15974630.html
    - https://www.cnblogs.com/mike-mei/p/15792360.html
- Mybatis plus
  - BaseMapper
    - https://walkonnet.com/archives/452416
    - https://blog.csdn.net/qq924862077/article/details/81774958

- mysql insert with increment id
  - https://www.fooish.com/sql/auto-increment.html

### 20220621
- Maven (pom.xml)
  - `dependencyManagement VS dependency`
    - https://youtu.be/uG_UKEa41-s?t=51
    - https://kknews.cc/zh-tw/code/bmyyy4j.html
    - https://blog.csdn.net/vtopqx/article/details/79034835
    - https://www.796t.com/content/1546777827.html
- Mybatis dynamic SQL
  - https://mybatis.org/mybatis-3/dynamic-sql.html
- spring-cloud-starter-feign
  - https://spring-cloud-wiki.readthedocs.io/zh_CN/latest/pages/feign.html#:~:text=Feign%E6%98%AF%E4%B8%80%E4%B8%AA%E5%A3%B0%E6%98%8E%E5%BC%8F,%E6%9C%8D%E5%8A%A1%E8%AF%B7%E6%B1%82%E5%8F%8A%E7%9B%B8%E5%85%B3%E5%A4%84%E7%90%86%E3%80%82
  - https://tw511.com/a/01/26332.html

### 20220617
- Spring boot
  - @RestController VS @Controller
    - 如果返回 String 或者 json 的話就直接類上用 @RestController
    - 如果想要頁面跳轉的話，就使用 @Controller
    - 如果只有在某方法上返回 json，其他方法跳轉頁面，則在類上新增 @Controller，在需要返回 String 和 json 的方法上新增 @ResponseBody 註解
    - https://www.796t.com/content/1546330804.html
    - https://blog.csdn.net/ld1170813335/article/details/78690713

### 20220615
- Spring boot/cloud
  - use user-defined modules
    - https://blog.csdn.net/liaomingwu/article/details/122442649
    - https://blog.51cto.com/u_15239532/5144312
    - https://blog.csdn.net/qq_29718835/article/details/120828561
  - Download API code example
    - https://www.callicoder.com/spring-boot-file-upload-download-rest-api-example/
    - http://www.mastertheboss.com/jboss-frameworks/resteasy/using-rest-services-to-manage-download-and-upload-of-files/
    - https://www.devglan.com/spring-boot/spring-boot-file-upload-download#:~:text=Spring%20Boot%20File%20Download%20from%20Local%20File%20System&text=It%20is%20a%20simple%20GET,as%20application%2Foctet%2Dstream.
  - Spring Boot + AWS S3 Download Bucket File
    - https://www.techgeeknext.com/cloud/aws/amazon-s3-springboot-download-file-in-s3-bucket
    - https://codezup.com/upload-download-and-delete-file-from-aws-s3-spring-boot/

### 20220614
- Deployment Strategies: `Blue-Green, Canary (AKA 灰度發布 gray deployment), Red-Black Deployment`
  - https://harness.io/blog/continuous-verification/blue-green-canary-deployment-strategies/
  - https://segmentfault.com/a/1190000040892537/en
  - https://dev.to/mostlyjason/intro-to-deployment-strategies-blue-green-canary-and-more-3a3
  - http://www.uj5u.com/qita/281580.html
  - https://codertw.com/%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80/725615/
  - Red-Black Deployment
    - https://www.gushiciku.cn/pl/gUOs/zh-tw

### 20220606
- Spring boot
  - BeanUtils.copyProperties
    - https://www.796t.com/article.php?id=20809
    - https://www.796t.com/p/588001.html
  - Mybatis plus
    - @TableLogic
      - https://blog.csdn.net/qq_39454665/article/details/116199952
      - https://blog.csdn.net/Rm_and_Rf/article/details/106927318
- AWS
  - Redshift API (java)
    - https://docs.aws.amazon.com/zh_tw/redshift/latest/mgmt/data-api.html
    - https://sdk.amazonaws.com/java/api/latest/software/amazon/awssdk/services/redshiftdata/RedshiftDataClient.html

### 20220604
- Spring boot
  - ApplicationRunner VS CommandLineRunner 
    - https://segmentfault.com/a/1190000039421968
    - https://juejin.cn/post/6844903589232508942
    - https://blog.csdn.net/qq_20919883/article/details/111412077
    - https://www.gushiciku.cn/pl/pZxA/zh-tw
    - ApplicationRunner跟CommandLineRunner是區別是在run方法裡接收的參數不同，
      - CommandLineRuner接收的參數是String... args
      - ApplicationRunner的run方法的參數是ApplicationArguments

### 20220603
- Apache Dubbo
  - https://dubbo.apache.org/zh/index.html
  - https://kknews.cc/zh-tw/tech/2nkyamy.html
  - https://www.youtube.com/watch?v=k39CmgKxO3k&list=PLmOn9nNkQxJESDPnrV6v_aiFgsehwLgku&index=31
- Spring Cloud
  - https://www.youtube.com/watch?v=P5o-6Od5cfc&list=PLmOn9nNkQxJESDPnrV6v_aiFgsehwLgku&index=34
  - https://www.gushiciku.cn/pl/pUgh/zh-tw
  - https://ithelp.ithome.com.tw/articles/10192488
  - https://zhuanlan.zhihu.com/p/369125275#:~:text=Spring%20Cloud%E6%98%AF%E4%B8%80%E4%B8%AA%E4%B8%80,%E5%92%8C%E9%9B%86%E7%BE%A4%E7%8A%B6%E6%80%81%E7%AE%A1%E7%90%86%E7%AD%89)%E3%80%82

### 20220601
- DW layer : `ODS,DM,DWD,DWS,DIM`
  - https://help.aliyun.com/apsara/enterprise/v_3_15_0_20210816/dide/enterprise-ascm-user-guide/overview-of-data-warehouse-planning-1.html
  - https://blog.51cto.com/u_15162069/2772331
  - https://blog.csdn.net/pmdream/article/details/113601956
  - https://chowdera.com/2021/12/202112310752342124.html
  - https://www.cnblogs.com/yoyo008/p/15213829.html

### 20220531
- Spring boot
  - `Consider defining a bean of type ‘xxx.mapper.UserMapper‘ in your configuration`
    - https://blog.csdn.net/cnds123321/article/details/118222109
    - https://blog.csdn.net/qq_38974638/article/details/105739795
    - https://blog.csdn.net/cnds123321/article/details/118224473
    - https://stackoverflow.com/questions/70565863/interface-not-recognized-as-a-bean-by-spring-boot
- Project management
  - PRD (business requirements document)
    -  The BRD describes the problems the project is trying to solve and the required outcomes necessary to deliver value.
    -  https://www.lucidchart.com/blog/tips-for-a-perfect-business-requirements-document#:~:text=The%20foundation%20of%20a%20successful,everyone%20on%20the%20same%20page.

### 20220530
- REST request
  - `PUT VS POST`
    - https://blog.51cto.com/u_15301829/3095822#:~:text=%E5%9C%A8http%E4%B8%AD%EF%BC%8Cput%E8%A2%AB,%E7%9A%84%EF%BC%8C%E9%82%A3%E5%B0%B1%E6%98%AF%E5%B9%82%E7%AD%89%E3%80%82
    - https://www.w3help.cc/a/202109/1093210.html
    - https://hackmd.io/@monkenWu/Sk9Q5VoV4/https%3A%2F%2Fhackmd.io%2F%40gen6UjQISdy0QDN62cYPYQ%2FHJh9zOE7V?type=book

### 20220528
- JMS (Java Message Service) VS RabbitMQ
  - https://www.oracle.com/technical-resources/articles/java/intro-java-message-service.html
  - https://openhome.cc/Gossip/EJB3Gossip/JavaMessageService.html
- RabbitMQ
  - https://www.youtube.com/watch?v=IVjsiu0OrfQ&list=PLmOn9nNkQxJESDPnrV6v_aiFgsehwLgku&index=16

### 20220527
- Postman
  - send request via raw paste
    - https://github.com/yennanliu/utility_shell/blob/master/postman/postman_cmd.sh#L1

### 20220526
- Spring boot
  - Flyway : DB migration (version control)
    - https://www.baeldung.com/database-migrations-with-flyway
    - https://iter01.com/504630.html
    - https://www.tpisoftware.com/tpu/articleDetails/2422
 
### 20220523
- Linux
  - tmux
    - https://blog.darkthread.net/blog/tmux/?fbclid=IwAR2TSuzKnqrp_6tZmD_6VZPT83valr_a16RBWD7Kg2wtdsd9FY8mBLYt_9cg

### 20220522
- Spring boot
  - webflux : sync, async request
    - https://medium.com/swlh/spring-boot-webclient-cheat-sheet-5be26cfa3e
- Data
  - data validation
    - Integrity
    - Uniqueness
    - Consistency
    - Accuracy
    - Delay

### 20220521
- Internet
  - `cert驗證機制 `
    - https://ithelp.ithome.com.tw/articles/10193095 
  - API cert ? (SSL relative)
    - API gateway
      - https://docs.aws.amazon.com/zh_tw/apigateway/latest/developerguide/getting-started-client-side-ssl-authentication.html
      - https://docs.microsoft.com/zh-tw/azure/api-management/api-management-howto-mutual-certificates-for-clients
  - DNS
    - https://aws.amazon.com/tw/route53/what-is-dns/#:~:text=DNS%EF%BC%8C%E4%B9%9F%E5%B0%B1%E6%98%AF%E7%B6%B2%E5%9F%9F,%E4%BE%8B%E5%A6%82%EF%BC%8C192.0.2.44)%E3%80%82
    - https://www.nss.com.tw/domain-name-system/

- Spring boot
  - mybatis plus
  - JPA

### 20220519
- Spring boot
  - mybatis
    - https://autoposter.pixnet.net/blog/post/121469360
- DW/DB
  - starrocks
    - https://docs.starrocks.com/zh-cn/main/quick_start/Create_table

### 20220514
- Spring boot
  - `@bean`
    - https://chikuwa-tech-study.blogspot.com/2021/05/spring-boot-bean-introduction.html
    - https://chikuwa-tech-study.blogspot.com/2021/05/spring-boot-construct-bean-programmatically.html
    - https://zhuanlan.zhihu.com/p/60256169
    - https://iter01.com/609191.html
    - https://ithelp.ithome.com.tw/articles/10268064
  - `@Autowired`
    - https://walkonnet.com/archives/464370
    - https://iter01.com/558676.html
    - http://tw511.com/20/238/8850.html
  - 透過AppConfig元件進行建立兩項Bean類別元件，當我們服務啟動的時候，會自動將Bean載入Spring IoC容器中，故我們亦可透過ApplicationContext方式取得Bean類別，亦可透過註解方式(@Autowired)獲取Bean類別

### 20220426
- CS general
  - recent backend interview questions
    - https://angelswengineer.medium.com/2021%E5%BA%95-2022%E5%88%9D-backend-software-engineer-interview-%E5%B8%B8%E8%A6%8B%E8%80%83%E9%A1%8C-92d5c6ba384c

### 20220425
- Java Spring
  - https://www.baeldung.com/spring-cloud-netflix-eureka : Introduction to Spring Cloud Netflix
  - https://netflix.github.io/ :  netflix oss
  - https://spring.io/projects/spring-cloud-netflix : Spring Cloud Netflix
- CS general topics
  - https://hexus.net/tech/tech-explained/ram/702-ddr-ii-how-it-works/ : DDR II : how it works
  - https://en.wikipedia.org/wiki/Round-robin_scheduling : round robin scheduling
  - https://en.wikipedia.org/wiki/C10k_problem : c10k problem

### 20220418
- GraphQL
  - Scala
    - Caliban
      - https://www.youtube.com/watch?v=lgxUKsOH65k
      - https://www.youtube.com/channel/UCKvhw2CPR-0S4XZ1bNlihnw

### 20220406
- GraphQL
  - Scala 
    - server
      - https://github.com/sangria-graphql/sangria
      - https://github.com/ghostdogpr/caliban
    - client
      - https://github.com/ghostdogpr/caliban
  - Python
    - https://graphql.org/code/#python
  - Ref
    - https://graphql.cn/code/#scala


### 20220401
- DB
  - Hbase
  - dynamoDB
  - column based VS row based storage

### 20220323
- GraphQL
  - intro
    - https://ithelp.ithome.com.tw/articles/10200678
    - https://graphql.cn/learn/
    - https://hackmd.io/@dennySORA/GraphQL
### 20220322
- Scala
  - make GraphQL API call with scala
    -  https://sysgears.com/articles/how-to-create-a-graphql-api-with-scala-and-sangria/
- Java
  - reflection, dynamic Proxy
    - https://dunwu.github.io/javacore/basics/java-reflection.html#_4-%E5%8A%A8%E6%80%81%E4%BB%A3%E7%90%86
- API
  - Comparing API Architectural Styles: SOAP vs REST vs GraphQL vs RPC
    - https://www.altexsoft.com/blog/soap-vs-rest-vs-graphql-vs-rpc/

### 20220321
- Java
  - JVM error handling
  - how to config different apps run with different conf in SAME JVM
    - different spring aps run in the same JVM for example
### 20220314
- webSocket
  - https://hoohoo.top/blog/gain-an-in-depth-understanding-of-websocket-protocols-common-attack-techniques-and-protection-strategies/
  - https://hackmd.io/@dez/rJRxmO2qS

### 20220313
- Hexo : tool for static personnel site
  - https://hsins.github.io/blog/2018/01/04/Built-Personal-Website-with-Hexo/

### 20220223
- Python
  - Sorting time complexity
    - quick sort : O(NlogN) ~ O(N**2)
    - merge sort : O(NlogN) ~ O(N**2)
  - arr.sort() # time complexity ? -> use quick sort by default
  - py OOP
    - https://learn.markteaching.com/%E3%80%90python-%E6%95%99%E5%AD%B8%E3%80%91oop-%E7%B9%BC%E6%89%BF-%E5%B0%81%E8%A3%9D-%E5%A4%9A%E5%9E%8B-%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95-example/
    - https://www.learncodewithmike.com/2020/01/python-class.html
    - https://june.monster/python-101-object-oriented-programming/

### 20220209
- Scala/Java
  - MockConsumer : for kafka unit test
    - https://www.baeldung.com/kafka-mockconsumer

### 20220208
- Scala
  - if, and logic in pattern match
    - https://www.codenong.com/17034404/
    - https://stackoverflow.com/questions/17034404/matching-on-class-members-error-not-found-value
    - https://alvinalexander.com/scala/how-to-use-if-then-expressions-guards-in-case-statements-scala/
- Python
  - sum() time compmexity : O(N)
  - https://blog.finxter.com/python-sum/#:~:text=Report%20Ad-,Python%20sum()%20Time%20Complexity,touch%E2%80%9D%20every%20iterable%20element%20once.
  - https://stackoverflow.com/questions/20135093/what-is-the-time-complexity-of-sum-in-python

### 20220207
- Spark
  - Shuffle system
    - https://books.japila.pl/apache-spark-internals/shuffle/
    - https://www.slideshare.net/databricks/apache-spark-at-scale-in-the-cloud

### 20220125
- Kafka
  - get offset (per topic, partition)
  - https://gist.github.com/erhwenkuo/019ada38e645b4b76862918fe5205c9c
  - https://gist.github.com/erhwenkuo/bc4020112367af7abb78357963306ce0
- Flink
  - kafka client
    - https://github.com/yennanliu/scala-kafka-client/blob/master/akka/src/main/scala/cakesolutions/kafka/akka/TrackPartitions.scala
    - https://github.com/yennanliu/KafkaHelloWorld/tree/master/src/main/scala/Consumer
    - https://github.com/yennanliu/KafkaHelloWorld/blob/master/src/main/scala/common/KafkaProducerRecord.scala

### 20220124
- Flink
  - implement `FlinkKafkaConsumer` read kafka traffic in `defined period`
    - https://blog.csdn.net/qq_42164959/article/details/109295530?spm=1001.2101.3001.6661.1&utm_medium=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1.pc_relevant_default&depth_1-utm_source=distribute.pc_relevant_t0.none-task-blog-2%7Edefault%7ECTRLIST%7ERate-1.pc_relevant_default&utm_relevant_index=1
    
### 20220120
- Flink
  - bugs : `org.apache.flink.runtime.fs.hdfs.HadoopRecoverableFsDataOutputStream.safelyTruncateFile`
    - https://issues.apache.org/jira/browse/FLINK-18592
    - https://issues.apache.org/jira/browse/FLINK-18592
    - https://www.saoniuhuo.com/question/detail-1935177.html
    - example code
      - https://xie.infoq.cn/article/4106f684280aa60ac7cb7c269
  - kafka consumer with custom offset
    - https://nightlies.apache.org/flink/flink-docs-release-1.12/dev/connectors/kafka.html

### 20220115
- Python
  - py memory management
    - https://realpython.com/python-memory-management/
    - https://docs.python.org/zh-tw/3.7/c-api/memory.html
    - https://www.itread01.com/content/1546061954.html
- Java
  - java memory management
    - https://dzone.com/articles/java-memory-management
    - https://docs.oracle.com/cd/E13150_01/jrockit_jvm/jrockit/geninfo/diagnos/garbage_collect.html
    - https://www.geeksforgeeks.org/java-memory-management/
    - https://www.javatpoint.com/memory-management-in-java

### 20220105
- Spark
  - write to HDFS setting
    - https://spark.apache.org/docs/2.3.0/configuration.html
    - https://www.cnblogs.com/chhyan-dream/p/13492589.html
    - If you plan to read and write from HDFS using Spark, there are two Hadoop configuration files that should be included on Spark’s classpath:
      - hdfs-site.xml, which provides default behaviors for the HDFS client.
      - core-site.xml, which sets the default filesystem name.
    - The location of these configuration files varies across Hadoop versions, but a common location is inside of /etc/hadoop/conf. Some tools create configurations on-the-fly, but offer a mechanism to download copies of them. To make these files visible to Spark, set HADOOP_CONF_DIR in $SPARK_HOME/conf/spark-env.sh to a location containing the configuration files.

### 20211221
- Flink
  - Flink internal memory model
    - https://www.codetd.com/en/article/12787053

### 20211215
- Scala
  - package object
    - https://docs.scala-lang.org/zh-cn/tour/package-objects.html
    - https://www.jianshu.com/p/9d6facd14472
    - https://blog.csdn.net/lovehuangjiaju/article/details/47022989

### 20211208
- Spark3
  - https://spark.apache.org/docs/latest/monitoring.html : Monitoring and Instrumentation

### 20211207
- Flink
  - Rolling policy
  - file sink cycle
  - conf checks

### 20211203
- Flink
  - flink memory management ref
    - https://nightlies.apache.org/flink/flink-docs-master/docs/deployment/memory/mem_setup_tm/
    - https://nightlies.apache.org/flink/flink-docs-release-1.12/deployment/memory/mem_setup.html#configure-total-memory
    - https://www.modb.pro/db/142743
    - https://www.gushiciku.cn/pl/abdS/zh-hk
    - https://jxeditor.github.io/2020/12/14/Flink%E7%B3%BB%E7%BB%9F%E9%85%8D%E7%BD%AE%E5%8F%82%E6%95%B0%E4%B8%80%E8%A7%88/
### 20211110
- Java
  - java.lang.OutOfMemoryError: unable-to-create-new-native-thread
    - https://www.baeldung.com/java-outofmemoryerror-unable-to-create-new-native-thread

- Spark stream foreachRDD
  - https://blog.allegro.tech/2015/08/spark-kafka-integration.html
  - https://spark.apache.org/docs/latest/streaming-programming-guide.html
  - https://stackoverflow.com/questions/46015704/spark-streaming-on-yarn-there-is-insufficient-memory-for-the-java-runtime-envi

### 20211109
- Spark
  - SF : Understanding Spark serialization
    - https://stackoverflow.com/questions/40818001/understanding-spark-serialization?fbclid=IwAR3r4HcbOf0wQnPUg7UcKyTYkIMeaxUMGpgSsQJIKI6kXrGGpurCVKDfVg0
    
### 20211108
- Spark
  - Serialization issues part 1 & 2
    - https://www.waitingforcode.com/apache-spark/serialization-issues-part-1/read
    - https://www.waitingforcode.com/apache-spark/serialization-issues-part-2/read
    - https://github.com/bartosz25/spark-scala-playground
### 20211026
- Scala
  - Shapeless
    - https://jto.github.io/articles/getting-started-with-shapeless/
    - https://github.com/milessabin/shapeless

  - HList
    - https://www.baeldung.com/scala/generic-programming

- Spark
  - Spark Standalone Mode
    - https://spark.apache.org/docs/2.3.1/spark-standalone.html#cluster-launch-scripts

### 20210923
- Python
  - Deep copy VS shallow copy
    - https://www.runoob.com/w3cnote/python-understanding-dict-copy-shallow-or-deep.html
    - https://iter01.com/578999.html

### 20210912
- ETL
  - [Top 8 Best Practices for High-Performance ETL Processing Using Amazon Redshift](https://aws.amazon.com/tw/blogs/big-data/top-8-best-practices-for-high-performance-etl-processing-using-amazon-redshift/)

### 20210908
- Python
  - `if __name__ == '__main__'`
    - http://blog.castman.net/%E6%95%99%E5%AD%B8/2018/01/27/python-name-main.html
- Java
  - heap, off-heap
    - https://www.itread01.com/content/1549478361.html
  - spark tune heap, off-heap memory
    - https://www.waitingforcode.com/apache-spark/apache-spark-off-heap-memory/read
    - https://stackoverflow.com/questions/43330902/spark-off-heap-memory-config-and-tungsten
  
### 20210722
- Scala
  - generic type
  - upper/lower bound
  
### 20210720
- Java
  - mini progrject : Employer system
- Scala
  - flat map `transform to` for
  - design pattern
    - proxy
    - decorator
- Flink
  - SQL, Table API
  - status programming
    - exactly once

### 20210717
- Java
  - RMI VS RCP
    - [ref1](https://www.geeksforgeeks.org/difference-between-rpc-and-rmi/)
  - RMI in java
    - [ref1](https://www.tutorialspoint.com/java_rmi/java_rmi_introduction.htm)
- Flink
  - Exactly one when `sink`
    - Idempotent writes (冪等寫入)
      - [ref](https://stackoverflow.com/questions/2597876/how-to-make-write-operation-idempotent)
    - Transactional write (事務寫入)
      - Either all success or all fail
      - DB ACID
        - [ref](https://oldmo860617.medium.com/database-transaction-acid-156a3b75845e)
- Spark
  - make Spark CAN coneect to remote HIVE
    - put core-site.xml .... in main/resources -> 

- Scala
  - RMI in Scala
  - FP map filter and remove
    - [code](https://github.com/yennanliu/utility_Scala/blob/master/src/main/scala/AkkaDemo4SparkMasterWorker/master/SparkMaster.scala#L72-L77)

### 20210716
- Java
  - Hadoop filesystem for HDFS IO

### 20210703
- Java
  - SPRING VS Sprting MVC VS SPRING BOOT
    - [ref1](https://codertw.com/%E4%BC%BA%E6%9C%8D%E5%99%A8/141111/)
    - [ref2](https://kknews.cc/zh-tw/code/rlqroa4.html)
  - Spring IOC
    - Inversion Of Control
    - [ref1](https://ithelp.ithome.com.tw/articles/10156571)
    - [ref2](https://www.itread01.com/content/1550530454.html)
  - Spring DI
    - Dependency Injection
    - [ref1](https://iter01.com/520833.html)
  - java pojo
    - Plain old Java object
    - [ref1](https://www.baeldung.com/java-pojo-class)
    - [ref2](https://programdoubledragon.blogspot.com/2017/12/javabean-pojo.html)
- Scala
  - Design pattern : factory
  - Design pattern : abstract factory 


### 20210702
- Java
  - [java native memory tunnning](https://docs.oracle.com/javase/8/docs/technotes/guides/troubleshoot/tooldescr007.html)
- Spark
  - combineByKey
- Flink
  - Window API

### 20210629
- Spark
  - spark.speculation (Boolean)
    - `If set to "true", performs speculative execution of tasks. This means if one or more tasks are running slowly in a stage, they will be re-launched.`
    - https://spark.apache.org/docs/2.3.0/configuration.html
    - https://stackoverflow.com/questions/45265682/speculative-execution-mapreduce-spark

### 20210624
- Spark stream
  - spark stream save offset (in java)
    - https://blog.csdn.net/xueba207/article/details/50381821
  - spark stream Spark Streaming `numRecords must not be negative` error
    - https://blog.csdn.net/xueba207/article/details/51135423?utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromMachineLearnPai2%7Edefault-3.baidujs&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogCommendFromMachineLearnPai2%7Edefault-3.baidujs

### 20210612
- https://medium.com/erens-tech-book/%E7%90%86%E8%A7%A3-process-thread-94a40721b492
- https://docs.python.org/zh-tw/3.8/library/collections.html#collections.defaultdict

### 20210531
- Flink
  - keyedStream and its op
  - datastream -> keyedStream
  - datastream op

### 20210530
- Scala
  - AKKA mini project : yellow chicken messenger
    - AKKA internet programming (via pcpip)
    - closure, curry review
- Java
  - abstract class, method, examples
  - polymorphism, downcasting review
- Spring framework
  - search twitter via controller
    - [ref](https://github.com/yennanliu/JavaHelloWorld/blob/main/SpringTwitter/src/main/java/com/yen/tweet/controller/TweetController.java)
  - code review
- Flink
  - DataStream API : basics
  - DataStream API : transformation
  - DataStream API : aggregation
  - user defined source
- Hadoop
  - file IO upload (via java client)
  - file IO download (via java client)
  - check file or directory (via java client)
- Django
  - ListView, DetailView

### 20210517
- Flink
  - slot
  - parallelism
  - combine 2 "missions" into one mission : if
    - one to one
    - parallelism are the same
    -  [ref1](https://www.youtube.com/watch?v=pYJsPxfytrY&list=PLmOn9nNkQxJGLnTsoWaHfvXrfpWiihoxV&index=14)
    - [ref2](https://www.youtube.com/watch?v=pYJsPxfytrY&list=PLmOn9nNkQxJGLnTsoWaHfvXrfpWiihoxV&index=15)
  - job DAG in taskmanager, workmanager, actual implementation step
- Spark
  - aggregatedBykey -> foldedBykey -> reducedBykey
- Java
  - block : more examples (static block, regular block)

### 20210516
- Hadoop
  - java client app : more file IO demos
  
### 20210515
- Hadoop
  - java client app : file IO, file delete, repartition
- Spark
  - reducebyKey VS groupby
  - map source code
- Scala
  - AKKA intro
  - AKKA factory
  - AKKA actror
  - async
- Java
  - singleton use cases
  - "餓漢式" VS "懶漢式" and its demo code

### 20210512
- Flink
  - Rolling policy
    - Row-encoded Formats
      - Custom RollingPolicy : Rolling policy to override the DefaultRollingPolicy
      - bucketCheckInterval (default = 1 min) : Millisecond interval for checking time based rolling policies
    - Bulk-encoded Formats
      - Bulk Formats can only have `OnCheckpointRollingPolicy`, which rolls (ONLY) on every checkpoint. 
    - [ref1](https://www.gushiciku.cn/pl/pdso/zh-tw)
    - [ref2](https://min.news/tech/e3d77943f8784d74b2d6eca0545a3ec3.html)
    - [ref3](https://ci.apache.org/projects/flink/flink-docs-release-1.13/docs/connectors/datastream/streamfile_sink/)
    - [ref4](http://jacobs.wanhb.cn/2018/12/20/Flink%E5%AE%9E%E6%88%98%E6%80%BB%E7%BB%93/)
- Hadoop
  - distcp command argument
    - [ref1](https://hadoop.apache.org/docs/current/hadoop-distcp/DistCp.html)

### 20210511
- Scala
  - build.sbt shadow dependency when assembly to jar
    - [ref1](https://stackoverflow.com/questions/57521738/how-to-solve-sbt-dependency-problem-with-spark-and-whisklabs-docker-it-scala)

### 20210510
- Java
  - static intro
  - static method, use example, use case
- Spark
  - zip
- Hadoop
  - java client install, intro

### 20210509
- Django
  - use `base.html` (html patten) and extend it in other htmls
    - [base.html](https://github.com/yennanliu/dj-restaurants/blob/main/mysite/templates/base.html)
    - [menu.html](https://github.com/yennanliu/dj-restaurants/blob/main/mysite/templates/menu.html)
- Flink
  - submit jobs
  - stand alone VS yarn
  - stand alone VS yarn architecture
  - Note : only stand alone mood has `flink UI` (or will use yarn UI)
  - flink CLI
  - core cocept : task manager, job manager, resource manager task slot... ( may different in stand alone VS yarn mood)

### 20210508
- AWS EMR
  - basics : master node, task node, worker node ..
  - how namenode, datanode installed in EMR clusters
  - minimum requirement for a working EMR clusters
  - hive : basics
  - hive 1.x over mapreduce VS hive 2.x on tez
    - [ref](https://www.infoq.cn/article/apache-tez-saha-murthy?fbclid=IwAR3LpojhZRbUYWHBRX97CDLOhr0BpzgNsbL_IzqLOznPrOOBkEdSZMc8SDI)
  - beestream 

### 20210507
- HDFS
  - more basic commands : 
    - check file size : hdfs dfs -du, hdfs dfs -du -h, hdfs dfs -du -h -s
    - file permission : -chgrp, chmod, -chown
      - [example](https://github.com/yennanliu/utility_shell/blob/master/hadoop/hadoop_command.sh#L205)
  - HDFS RM API
    - [example](https://github.com/yennanliu/utility_shell/blob/master/hadoop/hadoop_command.sh#L218)
- Spark
  - union, intersect, Cartesian product

### 20210506
- Flink
  - save kafka event to HDFS
    - [code](https://github.com/yennanliu/flinkhelloworld/blob/master/src/main/scala/streamKafkaToHDFS/streamKafkaToHDFSV1.scala)

### 20210505
- Flink
  - process from socket
  - process from kafka
  - process from socket and save to HDFS
  - submit job command to local job manager
  - stand alone mood VS job manager- task manager - worker mode
- Spark
  - source code : repartition VS coalesce
  - source code : filter
  - source code : distinct
  - process stream from multiple kafaka topic and save to different HDFS bucket
    - [code](https://github.com/yennanliu/KafkaSparkPoc/blob/main/spark/src/main/scala/com/yen/streamKafkaToHDFS/streamKafkaToHDFSV2.scala)

### 20210503
- Java
  - class Encapsulation
- Spark
  - RDD partition, map, flatMap source code go through
- Hadoop
  - hdfs architecture
    - basic
    - HA
  - data block & size  -> default block size : 128 MB
  - common hdfs issues
  - factors affect HDFS IO speed
    - partition
    - block size
    - file counts
    - hard disk speed (data transmission)
    - metastore

### 20210501
- DynamoDB
  - read capacity unit (RCU)
  - write capacity unit (WCU)
  - architecture
  - index, secondary index
  - sorting key
  - partition
  - read/write consistency
  - basic commands

### 20210430
- Scala
  - mini project : customer system - modify/delete customer
- Java
  - unit-test intro
  - toString, equals re-write
- Django
  - user permission, comment permission
  - local auth, comment auth

### 20210429
- Spark
  - mapPartition - define partition explicitly
  - "nearby rules" ( mapping with anonymous func)
    - [ref](https://www.youtube.com/watch?v=TVWJ-YBfKWQ&list=PLmOn9nNkQxJF-qlCCDx9WsdAe6x5hhH77&index=33)


### 20210427
- Scala
  - [parallel collections](https://github.com/yennanliu/utility_Scala/blob/master/src/main/scala/ScalaAdvance/parallel_Demo_1.scala)
  - [operaor](https://github.com/yennanliu/utility_Scala/blob/master/src/main/scala/ScalaBasic/Operator_demo1.scala)
- Java
  - [extends intro](https://github.com/yennanliu/JavaHelloWorld/blob/main/src/main/java/Basics/Extends_demo1)

### 20210426
- Spark
  - add watermark to stream strcture df
    - [code](https://github.com/yennanliu/KafkaSparkPoc/blob/main/spark/src/main/scala/com/yen/streamSocketToHDFS/streamSocketEventToHDFSV4.scala)
  - load stream with schema
    - [code](https://github.com/yennanliu/KafkaSparkPoc/blob/main/spark/src/main/scala/com/yen/streamSocketToHDFS/streamSocketEventToHDFSV3.scala)
- Scala
  - mini project : customer system - adding customer
- Java
  - `==` VS equals
  - re-write `equals`
- Hadoop
   - hadoop source code intro
   - compile Hadoop source code
- Flink
  - submit task, and test
  
### 20210425
- Java
  - `==` intro
  - `equals` intro

### 20210424
- Java
  - object's finalize() method
  - java's gc (garbage collection) mechanism
- Spark
  - spark core source code visit
  - ways create RDD
  - defince RDD partition explicitly
- Hadoop
   - sync time within clusters
   
### 20210421
- Scala
  - [try - catch example](https://github.com/yennanliu/utility_Scala/blob/master/src/main/scala/ScalaBasic/ExceptionDemo3.scala)
- Java
  - polymorphism upcasting
  - polymorphism downcasting

### 20210418
- Hadoop
  - Thing to note when lanuch hadoop cluster in "distributed" mood

### 20210417
- Django
  - form model (generate form from Django class)
    - [example](https://github.com/yennanliu/dj-restaurants/blob/main/mysite/restaurants/views.py#L25)
  - login auth
- Scala
  - DatetimeUtils
- Java
  - polymorphism examples
- Spark
  - stand alone VS yarn VS local
  - spark yarn mood job history config setup

### 20210416
- Java
  - polymorphism intro
- Scala
  - "control abstraction"
    - [video](https://www.youtube.com/watch?v=wxF1PWk7U4E&list=PLmOn9nNkQxJEqCNXBu5ozT_26xwvUbHyE&index=172)

### 20210415
- Spark
  - case class -> RDD -> df (?)
  - Array -> RDD -> df
  - df -> Parquet (append mood)

### 20210413
- Python
  - multi processing
    - [multi parallel process via multiprocessing](https://stackabuse.com/parallel-processing-in-python/)
    - [multi process via threading](https://realpython.com/intro-to-python-threading/)
  - multi threading
    - [code](https://github.com/yennanliu/utility_Python/blob/master/multi_treading/multi_thread2.py)

### 20210410
- Django
  - form interact with views, urls and DB
    - [commit](https://github.com/yennanliu/dj-restaurants/commit/ea148eca550de9dba416b2958c799937914af4a9)
- Scala
  - Currying Function
  - closure
    - [ref](https://www.tutorialspoint.com/scala/scala_closures.htm#:~:text=A%20closure%20is%20a%20function,variables%20declared%20outside%20this%20function.&text=Now%20factor%20has%20a%20reference,its%20current%20value%20each%20time.)
- Java
  - steps by stpes : children class instantiation
- Spark
  - SparkYarnCluster running mode intro

### 20210409
- MapReduce
  - MapReduce OOM exception (out of memory)
    - [ref1](https://community.cloudera.com/t5/Support-Questions/Map-and-Reduce-Error-Java-heap-space/td-p/45874)
- Hadoop Streaming
  - [ref1](https://blog.csdn.net/baichoufei90/article/details/82861440)
- Java
  - super call attr, methods...
  - super call constructor
- Spark
  - - SparkYarnStandAlone running mode intro

### 20210408
- Zookeeper
  - [zk cli](http://www.corejavaguru.com/bigdata/zookeeper/cli)

### 20210407
- Scala
  - [future](https://docs.scala-lang.org/overviews/scala-book/futures.html)

### 20210406
- Java
  - override details 

### 20210405
- Scala
  - anonymous function
- Java
  - debug in Eclipse
  - debug in Eclipse in a project
- Saprk
  - spark stand alone architecture
  - spark stand alone env setup/build

### 20210404
- Scala
  - partialFunction
- Django
  - model
  - admin app

### 20210401
- gRPC intro : [ref](https://pjchender.blogspot.com/2021/03/grpc-golang.html?fbclid=IwAR3xhGHhRQHLYm0I7Z3A42-PSU5CYRqRI4ioP0Gc0hq3vZtWNH0ky--k2nc)
- Java
  - Spring
    - cache
- Hadoop 
  - checksum
    - [ref1](http://hadoop.apache.org/docs/current/hadoop-project-dist/hadoop-common/FileSystemShell.html#checksum)
    - [ref2](https://blog.csdn.net/lb812913059/article/details/79718303)
    - [ref3](https://community.cloudera.com/t5/Community-Articles/Comparing-checksums-in-HDFS/ta-p/248617)
  - FileSystem javs class
    - [hadoop/fs/FileSystem](https://hadoop.apache.org/docs/r2.8.2/api/org/apache/hadoop/fs/FileSystem.html)
    - [hadoop/fs/FileStatus](https://hadoop.apache.org/docs/r2.8.2/api/org/apache/hadoop/fs/FileStatus.html)

### 20210331
- Scala
  - pattern matching "nest structure" 1
- Java
  - Inheritance intro
- Spark-stream
  - [streaming-kafka-integration](http://spark.apache.org/docs/latest/streaming-kafka-integration.html)
  - [streaming-programming-guide](http://spark.apache.org/docs/latest/streaming-programming-guide.html)

### 20210330
- Scala
  - pattern matching "inner" expression :  ```case first::second::rest => println(first, second, rest.length)```
- Java
  - mini project : CMutility
    - project summary
- Hadoop
  - scp
  -  sudo chown give file permission from root to user : [code](https://github.com/yennanliu/utility_shell/blob/master/hadoop/hadoop_command.sh#L14)
- Docker support file system

### 20210329
- Scala
  - case class
- Java
  - mini project : CMutility
    - "CustomView" delete client 
- Distcp
  - what if file already existed in the "destination path" ?
    - https://hadoop.apache.org/docs/current/hadoop-distcp/DistCp.html
    - By default, files already existing at the destination are skipped (i.e. not replaced by the source file). A count of skipped files is reported at the end of each job, but it may be inaccurate if a copier failed for some subset of its files, but succeeded on a later attempt.
  - atomic commit
    - https://hadoop.apache.org/docs/current/hadoop-distcp/DistCp.html
    - `-atomic {-tmp <tmp_dir>}`
    - `-atomic instructs DistCp to copy the source data to a temporary target location, and then move the temporary target to the final-location atomically. Data will either be available at final target in a complete and consistent form, or not at all. Optionally, -tmp may be used to specify the location of the tmp-target. If not specified, a default is chosen. Note: tmp_dir must be on the final target cluster. `

### 20210328
- Scala
  - var match pattern
  - for loop match pattern
  - Nest class (inner, outer) review
- Java
  - mini project : CMutility
    - "CustomView" delete/modify client
- Django
  - [restaurants app](https://github.com/yennanliu/dj-restaurants)
    - views, urls, db model, db migration

### 20210326
- Scala
  - pattern match with tuple
- Java
  - mini project : CMutility
    - "CustomView" development
- Flink
  - env set up (config, scripts) intro

### 20210325
- Airflow
  - [dynamic-task-definition-in-airflow](https://stackoverflow.com/questions/48825335/dynamic-task-definition-in-airflow)
  - [airflow-trigger-schedule-dag-rerun-on-completion-file-sensor](https://stackoverflow.com/questions/44770070/apache-airflow-trigger-schedule-dag-rerun-on-completion-file-sensor)
  - [hdfs_sensor](https://airflow.apache.org/docs/apache-airflow/1.10.4/_modules/airflow/sensors/hdfs_sensor.html#HdfsSensor)

### 20210324
- Scala
  - pattern match with List, class array
- Airflow
  - [retrieve a value in xcom pushed via BashOperator](https://groups.google.com/g/airbnb_airflow/c/-5WvigVS0ks/m/90b41NaMAQAJ)

### 20210323
- Airflow
  - [Airflow 2.0: DAG Authoring Redesigned : XCom, XComArg, @task decorator, Custom XCom backends](https://medium.com/apache-airflow/airflow-2-0-dag-authoring-redesigned-651edc397178)
  - [example_xcom](https://github.com/apache/airflow/blob/master/airflow/example_dags/example_xcom.py)
  - [xom example1](https://towardsdatascience.com/elementals-of-airflow-part-1-6e4ce1de4dfb)
- Hadoop
  - Hadoop run jar (built from scala)

### 20210322
- Scala
  - value with pattern match
- Spark-streaming
  - updateStatusBykey more examples

### 20210321
- Airflow
  - dynamic workflows in DAG
    - [ref1](https://stackoverflow.com/questions/41517798/proper-way-to-create-dynamic-workflows-in-airflow)
- Scala
  - pattern match "daemon"
  - pattern match more examples
- Java
  - import
  - MVC more understanding

### 20210320
- Scala
  - GENERIC CLASSES
    - [ref1](https://docs.scala-lang.org/tour/generic-classes.html)
    - [ref2](https://www.jianshu.com/p/caca1ba8976e)
  - match intro (pattern match)
- Java
  - package intro
  - MVC intro
- Spark-streaming
  - transform
  - updateStatusBykey

### 20210319
- Server
  - generate public key so can ssh connect to remote server : [ref](https://cloud.ibm.com/docs/ssh-keys?topic=ssh-keys-generating-and-using-ssh-keys-for-remote-host-authentication) : useful for airflow
- Unix
  - [unix file permission](https://www.elated.com/understanding-permissions/)
- Hadoop
  - [Hadoop Delegation Token 1](https://www.athemaster.com/resources/47)
  - [Hadoop Delegation Token 2](https://www.athemaster.com/resources/48)

### 20210318
- Scala
  - group op : stream, view, concurrent 
- Java
  - `this` example, `this` call constructor

### 20210311
- Java
   - Encapsulation basic usage
- Scala
  - flatMap, filter (functional programming)
- Spark
  - executor memory
  - executor OOM
  - groupBykey
  - cache VS persist

### 20210310
- Java
  - [Java Class Modifiers](https://www.w3schools.com/java/java_modifiers.asp)
- Scala 
  - Map operation (functional programming)
  - high order function intro
    - [ref](https://docs.scala-lang.org/tour/higher-order-functions.html)
    - Functions that accept functions

### 20210309
- Hive
  - make db, create table, load jar, load data, add partition : [ref code](https://github.com/yennanliu/utility_shell/blob/master/hive/hive_command.sql)
- Bash
  - split string by value
    - [code1](https://github.com/yennanliu/utility_shell/blob/master/text/split_string1.sh)
    - [code2](https://github.com/yennanliu/utility_shell/blob/master/text/split_string2.sh)
- Scala
  - set
- Java
  - Encapsulation implementation (getter, setter)

### 20210308
- HDFS
  - `filter` : exclude files with pattern when copy via distcp
    - [ref1](https://sapser.github.io/bigdata/2016/09/30/distcp-filters-usage)
    - [ref2](https://cloudera.ericlin.me/2016/01/how-to-use-filters-to-exclude-files-when-in-distcp/)
- Java
  - anonymous object implementation
    - [ref1](https://github.com/yennanliu/JavaHelloWorld/blob/main/src/main/java/Basics/AnonymousObject1.java)
    - [ref2](https://github.com/yennanliu/JavaHelloWorld/blob/main/src/main/java/Basics/AnonymousObject2.java)

### 20210307
- Java
  - Encapsulation intro
- Scala
  - Map (immuatable, mutable)
  - Map create, get values from Map
  - go through Map, add/delete elements from Map
- HDFS
  - [Unable to close file because the last block does not have enough number of replicas](https://blog.csdn.net/u013289115/article/details/105220663/?utm_medium=distribute.pc_relevant.none-task-blog-baidujs_title-0&spm=1001.2101.3001.4242)
  - [understanding-hdfs-recovery-processes pt.1](https://blog.cloudera.com/understanding-hdfs-recovery-processes-part-1/)
  - [understanding-hdfs-recovery-processes pt.2](https://clouderatemp.wpengine.com/blog/2015/03/understanding-hdfs-recovery-processes-part-2/)
  - [appendDesign3](https://github.com/yennanliu/data_science_repo/blob/master/book/hadoop/appendDesign3.pdf)
- Flink
  - [Unable to close file because the last block does not have enough number of replicas](https://blog.csdn.net/knowledgeaaa/article/details/103117868)
  - [bulk-format](https://ci.apache.org/projects/flink/flink-docs-stable/dev/connectors/streamfile_sink.html#bulk-encoded-formats)

### 20210306
- Scala
  - either : left, right
    - [ref1](https://alvinalexander.com/scala/scala-either-left-right-example-option-some-none-null/)
    - [ref2](https://www.scala-lang.org/api/2.12.0/scala/util/Either.html)

  - option : some, none

- Spark-streaming
  - digest from kafka (low level api)
    - [ref](https://www.youtube.com/watch?v=sDytAIL7CJY&list=PLmOn9nNkQxJF-qlCCDx9WsdAe6x5hhH77&index=100)

- Hadoop
  - RM : resource manager : manage resources : [ref](https://hadoop.apache.org/docs/current/hadoop-yarn/hadoop-yarn-site/ResourceManagerHA.html)
  - NM : node manager : manager for single node : [ref](https://hadoop.apache.org/docs/r3.1.1/hadoop-yarn/hadoop-yarn-site/NodeManager.html)

### 20210305
- Spark-streaming
  - Kafka integration : spark-streaming-kafka jar
    - KafkaUtils : read stream from kafka
    - KafkaCluster : save the offset
  - mainly using kafka `low level` API
    - low level : Direct Dstrean
    - high level : Receiver Dstream
  - [ref](https://www.youtube.com/watch?v=kBvFSbXjKD4&list=PLmOn9nNkQxJF-qlCCDx9WsdAe6x5hhH77&index=97)
- Scala
  - Queue op : enqueue, dequeue, last, head...
- Java
  - class design part 2, class in-memory (stack, heap)
  - Spring with css, jquery
- Apache Flume : 
  - Apache Flume is a distributed, reliable, and available system for efficiently collecting, aggregating and moving large amounts of log data from many different sources to a centralized data store.
  - [ref1](https://flume.apache.org/FlumeUserGuide.html)
  - [ref2](https://data-flair.training/blogs/apache-flume-installation-tutorial/)
  - [ref3](https://blog.csdn.net/qq_39521554/article/details/81194772)
- Kafka:
  - kafka connect:
    - https://www.confluent.io/blog/kafka-connect-deep-dive-converters-serialization-explained/
    - https://www.confluent.io/blog/kafka-connect-deep-dive-error-handling-dead-letter-queues/
    - https://talks.rmoff.net/DQkDj3#sw2vXks
    - https://www.instaclustr.com/apache-kafka-connect-architecture-overview/
- Big Data SMACK:  `Apache Spark, Mesos, Akka, Cassandra, and Kafka`
  - https://bigdata-madesimple.com/smackspark-mesos-akka-kafka/

### 20210304
- Scala
  - Queue : basic ops
- Spark
  - spark read ORC data : [ref](https://sparkbyexamples.com/spark/spark-read-orc-file-into-dataframe/)
```python
# pyspark
orc_data = spark.read.orc(orc_path)
orc_data.createOrReplaceTempView("orc_table")
```
  
### 20210303
- Scala
  - List basics ops 1-3
  - tuple
  - Scala object <--> Java object
- Java
  - recursion
  - method pass dynamic param

### 20210302
- Scala
  - apply re-visit
  - case class VS case class instance
- HDFS
  - stale datanode

### 20210301
- Java
  - value transfer : basic data structure
  - value transfer : reference class/array
- Scala
  - Java collections <--> Scala collections
  - 1-D, N-D (dimension) array
  - tuple
  - list
  - update list method : (1), (2)

### 20210228
- Scala
  - dynamic array
  - 1-D  (dimension) array
  - immutable, mutable relation

### 20210225
- Java
  - Lambda function
  - array class in-memory

- Scala
  - immutable and mutable
  - immutable and mutable layer

### 20210224
- Spark
  - [ScalaReflection](https://github.com/apache/spark/blob/master/sql/catalyst/src/main/scala/org/apache/spark/sql/catalyst/ScalaReflection.scala)
- Scala
  - Option:
    - [ref1](https://blog.csdn.net/JasonDing1354/article/details/46788787)
    - [ref2](https://www.tutorialspoint.com/scala/scala_options.htm)

### 20210223
- Scala
  - companion
  - Object VS class : [ref](https://github.com/yennanliu/utility_Scala/blob/master/src/main/scala/ScalaBasic/Class_VS_Object_2.scala)

- Java
  - static method/value....

### 20210221
- Flink
  - flink save to HDFS
  - flink api with scala 2.12.X (to fix)
    - [scala versions](https://www.scala-lang.org/download/)
- Luigi
  - allocate workers to jobs
- Airflow
  - default config, init DB get DAG reloaded
- Java
  - object, class in-momory
  - Spring RESTful
- Scala
  - implicit value
  - implicit class
  - implicit method
  - implicit transformation
  - "class in class"
- SBT
  - allocate more resources on scala/sbt build server : [ref](https://github.com/yennanliu/utility_shell/blob/master/intellij/intellij_command.sh)

### 20210217
- Hadoop
  - [QoS (quality of service)](https://tech.ebayinc.com/engineering/quality-of-service-in-hadoop/) : use Qos deal with namenode slowdown

### 20210215
- Java
  - class im-memory
    -[ref](https://github.com/yennanliu/CS_basics/tree/master/doc/pic/java)
  - class basics
  
### 20210214
- Flink
  - scala example implementation
    - [GroupedProcessingTimeWindowExample.scala](https://github.com/yennanliu/flinkhelloworld/blob/master/src/main/scala/examples/GroupedProcessingTimeWindowExample.scala)
    - [TopSpeedWindowing.scala](https://github.com/yennanliu/flinkhelloworld/blob/master/src/main/scala/examples/TopSpeedWindowing.scala)
- Scala
  - review : super in parent, children class, constructor
    
### 20210210
- Hadoop
  - Hadoop rebalancing
    - [ref1](https://www.informit.com/articles/article.aspx?p=2755708&seqNum=5)
  - Hadoop NN active, standby (HA)
  - Hadoop config
  - Hadoop pseudo mode
  - HDFS formatting
  - Hadoop MR (map reduce) job (wordcount)
  - Hadoop check logs
- Scala
  - trait (sth similar to java interface)
  - trait basics, trait "dynamic import"
  - trait implementation
- Java
  - interface
- Git
  - git stash, git stash apply
    - [ref code](https://github.com/yennanliu/utility_shell/blob/master/git_github/git_command.sh#L91)

### 20210201
- Scala
  - Companion, Singleton
  - Anonymity sub class
  - abstract class
- Hadoop
  - HDFS trash
  - "small files" in Namenode
  - copy files
- Java
  - Bit operation   (>>, <<, ..)
  - logic operation (||, &&, |, &, ^, ...)

### 20210129
- Hadoop
  - kerberos, core-site.xml...
- Airflow
  - ssh to local machine (via insert setting to connections table in DB)
  - [example](https://github.com/DataEngDev/airflow_in_docker_compose/blob/master/docs/quick_start_airflow.md)
- Scala
  - super method, re-write method

### 20210125
- Hadoop
  - hadoop streaming concept
  - hadoop streaming arguments
  - hadoop streaming output
  - hadoop streaming avoid key as prefix :
    - [ref](https://stackoverflow.com/questions/7153087/hadoop-compress-file-in-hdfs/9572706)
  - [ref1](http://hadoop.apache.org/docs/r1.2.1/streaming.html#:~:text=Hadoop%20streaming%20is%20a%20utility,mapper%20and%2For%20the%20reducer.)
- Scala
  - super method in class
  - transform class type
  - rewrite method
- Spark streaming
  - left, right join

### 20210124
- Hadoop kerberos
   - [ref1](https://www.twblogs.net/a/5c3608aabd9eee35b21d35ed)
- Hadoop realms

### 20210123
- Java Visibility of Variables and Methods
  -  Visibility modifiers
    - default, public , protected, private
  - [ref1](https://www.oreilly.com/library/view/learning-java-4th/9781449372477/ch06s04.html#:~:text=Private%20members%20are%20not%20visible,other%20classes%20in%20the%20package.&text=The%20protected%20modifier%20allows%20special%20access%20permissions%20for%20subclasses.&text=Methods%20and%20variables%20are%20always,doesn't%20address%20that%20scope.)
  - [ref2](https://www.runoob.com/java/java-modifier-types.html)
  - [ref3](https://www.youtube.com/watch?v=t0rVwF5AF4E&list=PLmOn9nNkQxJEqCNXBu5ozT_26xwvUbHyE&index=69)

### 20210120
- Scala
  - import packages
  - OOP design 1st part
  
- Hadoop
  - namespace intro
  - connection between namenode, datanode
  - set up namespace in datanode
  - white, black list
  
- Spark stream
  - join stream
  
- Airflow
  - docker-compose airflow
  
### 20210114
- Hadoop
  - [NS2](https://hadoop.apache.org/docs/r2.7.0/hadoop-project-dist/hadoop-hdfs/HDFSHighAvailabilityWithQJM.html)
- Java
  - [Stack](https://www.javatpoint.com/java-stack)

### 20210112
- Scala
  - constructor parameter, attribution
  - @BeanProperty
  - Scala class create steps
- Java
  - basic data type revisit : char, double, float...
  - variable
  - operator

### 20210111
- Spark-streaming
  - joining streaming to static source
  
### 20210110
- System design
  - GFS (google file system)
  - big table
- Scala
  - constructor
- Java
  - constructor
- Hadoop
  - haddop 1 VS hadoop 2
  - hadoop version
  - hadoop ecosystem (in layers)
  - hadoop architecture

### 20210108
- Java
  - JDK, JRE, JVM
  - JDK : java development kit (for java program development), including JRE.
  - JRE : java runtime environment (offer environment for java program running), including JVM.
  - JVM : java virtual machine (the virtual machine that runs java program).
  - summary:
    - JDK = JRE + development kit ( e.g. javac ..)
    - JRE = JVM + JAVA SE library
  - [ref](https://www.youtube.com/watch?v=JMqb_VP_Myw&list=PLmOn9nNkQxJH0qBIrtV6otI0Ep4o2q67A&index=27)
- Scala
  - default value, class, class Polymorphism, more OOP
- Spark-streaming
  - sliding window VS tumbling window
- Hadoop
  - `NameNode (nn)` : storage metadata for data, e.g. : created_time, doc name, doc structure, partition, access level ..
  - `DataNode (dn)` : storage data (data block) and data block information
  - `Secondary NameNode (2nn)` : monitor hadoop backend processing, do snapshot on hadoop data 

### 20210107
- Scala
  - class attribute value, class member value
  - default value must with explicit type 
    - [video](https://www.youtube.com/watch?v=_4nmcvaB3Tg&list=PLmOn9nNkQxJEqCNXBu5ozT_26xwvUbHyE&index=53)
- Java
  - getter, setter : 
    - the way encapsulation for field in the object.
    - The `public access interface` for `private values/field` interaction
    - In OOP, we want to keep some values "private", prevent them from changed by others, so we use `setter` set up the values, and `getter` get the values
    - [ref](https://pydoing.blogspot.com/2011/05/java-getter-and-setter.html)
    - [ref2](https://dotblogs.com.tw/law1009/2012/01/06/64665)
- Hadoop
  - [BZIP2 is splittable in hadoop](https://stackoverflow.com/questions/14820450/best-splittable-compression-for-hadoop-input-bz2)
  - [Spark process BZIP2](https://www.waitingforcode.com/apache-spark/bzip2-compression-apache-spark/read)
- Spark-streaming
  - watermarking on windows
  - watermarking on output modes (append..)

### 20210106
- Spark-streaming
  - watermark
  - watermark with window
- Scala
  - error handling
  - exception
    - try-catch-finally
  - Scala OOP
    - everything in Scala is "object"

### 20210105
- Kubernetes
  - [Kubernetes Tutorial for Beginners [FULL COURSE in 4 Hours]](https://www.youtube.com/watch?v=X48VuDVv0do)
### 20210104
- Hadoop
  - klist
  - kinit
  - hadoop client connect to clusters
  - hadoop compress
- Flink
  - value broadcast
  - cache
  - distributed cache
  - [ref code](https://github.com/yennanliu/flinkhelloworld/blob/master/src/main/scala/examples/BatchDemoDistributedCache.scala)

### 20210103
- Hadoop
  - keytab & Kerberos
    - ref : https://codertw.com/%E7%A8%8B%E5%BC%8F%E8%AA%9E%E8%A8%80/585988/
  - hadoop-streaming
    - ref : https://hadoop.apache.org/docs/r1.2.1/streaming.html#:~:text=Hadoop%20streaming%20is%20a%20utility,mapper%20and%2For%20the%20reducer
- Spark-streaming
  - Tumbling window VS sliding window
    - Tumbling window : `Non-overlap` window
    - Sliding window : `Overlap` window
    
### 20210102
- Scala
  - recursion
  - function 
    - without return : Unit
    - type inference
    - case class
- Spark-streaming
  - working with kafka
  - kafka stream serialization & deserialization
  - kafka AVRO sinks 
  - kafka AVRO sources
  - Stateless VS Stateful
- Hive
  - general intro
  - architecture
  
### 20201226
- Java
  - Ternary Operator
    - [ref1](https://yubin551.gitbook.io/java-note/basic_java_programming/operator/ternary_instanceof)
- Scala
  - Control logic
  
### 20201225
- Spark
  - Streaming basic
  - Streaming config
  - Streaming from port

### 20201224
- Scala
  - `Implicit`
    - `implicit` is the way that you dont need to pass parameters explicitly in functions in Scala, but Scala will be able to find them from the `implitict scope` once you defined them. Use implicit can make your function more general and easy to import/deal with different cases per pattern
    - [ref](https://docs.scala-lang.org/tour/implicit-parameters.html)
  - Scala `control logic` (if else..)
- HDFS
  - compression HDFS file
    - [ref](https://dev.classmethod.jp/articles/compress-output-of-hadoop-streaming-on-emr/)
- Flink
  - java code exmaple
  - pipeline workflow
  - clusters build doc
  - build project with maven
  
- Airflow
  - work with macro, timestamp

### 20201223
- Scala
  - run object method directly in application scala
  - Scala read std in from CLI
  - Scala read args in from CLI
    - [ref](https://www.youtube.com/watch?v=L5guBZlFsU8&list=PLmOn9nNkQxJEqCNXBu5ozT_26xwvUbHyE&index=31)
    - [ref code : read args](https://github.com/yennanliu/utility_Scala/blob/master/src/main/scala/ScalaBasic/ScalaReadCLIArgs_Demo1.scala)
    - [ref code : read std](https://github.com/yennanliu/utility_Scala/blob/master/src/main/scala/ScalaBasic/ScalaReadCLIArgs_Demo1.scala)

- Hive
  - [Metastore](https://jaceklaskowski.gitbooks.io/mastering-spark-sql/spark-sql-hive-metastore.html)
  - [Catelog](https://docs.cloudera.com/csa/1.2.0/flink-sql-table-api/topics/csa-hive-catalog.html)

### 20201222
- Alluxio
  - HDFS cache
  - [Alluxio](https://www.alluxio.io/)
- HDFS
  - compression
  - file type
- Scala
  - akka intro : [ref](https://www.yangbajing.me/scala-web-development/)

### 20201217
- git
  - git stash
  - git stash list
  - git stash pop stash@{2}
  - git stash pop ( = git stash pop stash@{0})
  - git stash apply stash@{0} ( = git stash pop stash@{0} )
  - git stash drop stash@{0}
  - [ref](https://gitbook.tw/chapters/faq/stash.html)
  
- hadoop distcp arguments
- Scala
  - implicits
  - partial function
  - partial apply function
  
### 20201216
- sbt
  - sbt docker
    - [poc project](https://github.com/yennanliu/sbtDockerPOC)
    - [spark-jobserver](https://github.com/yennanliu/spark-jobserver)
- Scala
  - Typeconfig
  - load different config
  
### 20201211
- Hadoop
  - hadoop distcp
    - atomic
    - update
    - replace
- SBT
  - sbt-docker
  - sbt publish
- Scala
  - AppConfig
  - Configfactory

### 20201210
- Kafka
  - Confluent examples
    - https://kafka-tutorials.confluent.io/kafka-connect-datagen-local/kafka.html
    - https://kafka-tutorials.confluent.io/create-tumbling-windows/ksql.html

### 20201209
- Kafka
  - consumer low level API
  - source code go through
- Scala
  - Any, AnyValue, AnyRef
  - implicit transform
  - can give "low level" dtype to "high level" dtype, but not vice versa
- Hive
  - alter table command
  - update schema
  - external VS internal table
  - ddl build, alter table
- sbt
  - build-info
  - sbt version
  - sbt assembly, sbt plugin

### 20201125
- Scala
  - comment -> auto generate API doc
  - var, val point to storage space
  - how scala use/re-write part of java lib as well as write itself one
  - sbt publish
    - [ref](https://www.itdaan.com/tw/7467238dd6d1)
- Hive
  - repartition
- [Apache ORC](https://orc.apache.org/)
  - the smallest, fastest columnar storage for Hadoop workloads.
- Jenkins
  - check `.git` when specific branch is merged/... then run
  
### 20201124
- Spark
  - dataframe concat 2 / multitple columns
  - saveToTable/save partition by list of columns
  - data skew consideration (per executor)
- Hive
  - external table
  - partition
  - create table from parquet file
- Airflow
  - run hive distcp
  - run spark

### 20201124
- Kafka
  - Producer hive level API implementation
    - [ProducerHighLevelAPI](https://github.com/yennanliu/KafkaHelloWorld/blob/master/KafkaJava/src/main/java/KafkaCourse/ProducerHighLevelAPI.java)
  - kafka stream
  - source code
- Scala
  - scala compile process
  - scala basic syntax/style revisit
  - scala VS java
- Java
  - Spring RESTful API dev
    - [/src/main/java/com/yen/payrollREST](https://github.com/yennanliu/JavaHelloWorld/tree/main/SpringRESTService/src/main/java/com/yen/payrollREST)

### 20201116
- Kafka
  - high level API
  - low level API
  - re-write method
  - re-load method
  - Java API consumer
  - Java API producer
- Zookeeper
  - zookeeper file structure (storage for meta)
- Apache Flume
  - https://flume.apache.org/
- Apache Nifi
  - https://nifi.apache.org/
- Spark
  - RM (resource manager)
  - AM (application manager)

### 20201115
- Kafka
  - Java API consumer source code
  - Java API producer source code
  
### 20201111
- Hive
  - save partitioned hive tabl
  - insert file/HDFS file to existing hive table

- Spark
  - set up metastore, warehouse path for hive IO
  - write df to hive with option

### 20201107
- Redis 
  - 5 main data structure
    - Strings
    - Lists
    - Sets
      - can save "offset" of kafka consumer, avoid "duplicated consuming" issue
    - Hashes
    - Sorted sets
    - Bitmaps and HyperLogLogs (also supports)
    - ref
      - https://redis.io/topics/data-types
      - https://redis.io/topics/data-types-intro
- Java
  - project naming
    - "domain name inverse" + "project name" + "module" + "program type"
    - example:
      - com.yen + bigdata.spark + services + aaa.java
    -  "module" : controller, service, bin...
  - Multi-threading
  - Multi-process
    - thread
    - runnable
    - callable
  - process cycle
    - NEW
    - RUNNABLE
      - READY
      - RUNNING
    - BLOCKED
    - WATING
    - TIMED_WATING
    - TERMINATED
  - process priority
  - process sleep
  - process yield
- Flink
  - Watermark
    - ordering stream
    - non-ordering stream
    - multi-thread stream
  - Window

### 20201106
- Luigi
  - luigi.Task
  - luigi basic concepts review
  - luigi get arg, config...
- Hadoop
  - discp
- Hive
  - hive partitioned table
  - spark save to hive partitioned table
- Docker
  - spark/hadoop physical/pseudo memory using setting
    - [example](https://github.com/yennanliu/data_infra_repo/commit/f74da253e5d159c853bd832aeab46e9092ac54f4)
- Spark
  - run via yarn/client...
- Python args
  - [example](https://github.com/yennanliu/utility_Python/blob/master/args_kwargs/args_kwargs_demo_2.py)

### 20201030
- SBT
  - [sbt-docker](https://index.scala-lang.org/regis-leray/sbt-docker/sbt-docker/0.6.0?target=_2.12_1.0)
    - [sbt-docker repo](https://github.com/marcuslonnberg/sbt-docker)
- Spark
  - Dataframe filter
    - `df.filter("col1 not like 'MSL%' and col2 not like 'HCP%'").show`
    - https://stackoverflow.com/questions/42951905/spark-dataframe-filter

- Hadoop-Spark set up via Docker-compose
  - [repo](https://github.com/yennanliu/data_infra_repo/tree/master/hadoop_yarn_spark)

### 20201028
- Shell
  - run 1 shell func inside the other shell func
    - [example](https://github.com/yennanliu/utility_shell/blob/master/export_var_func.sh)
- Spark
  - Spark-submit tuning : memory usage caculation
  - network traffic 
    -  more data size -> more traffic -> cost more time

### 20201027
- Spark
  - Spark-submit config
  - Spark-submit tuning
  - Spark-submit with different env
- Java
  - build project with maven
  - maven commands
  - [pom.xml set up](https://github.com/yennanliu/JavaHelloWorld/blob/main/pom.xml)
  - add dependency in  pom.xml
  - unit test in java

### 20201026 
- Kafka 
  - partition mode
  - offset background concept
  - load data with load

### 20201020
- Flink
  - Broadcast VS accumulator
- MongoDB
  - PyMongo API : find, find_one

- Design pattern
  - [intro video](https://www.youtube.com/watch?v=pkm5jQfnKGs&feature=youtu.be&fbclid=IwAR0lJWhN4ZivfrrYs9cI1L80EuZNQ61Byaj897irXtHFq4g5tyXRSxmLe4s)
  - [book](https://www.books.com.tw/products/0010750585?fbclid=IwAR3wCw19RRmz9-pMovdwvYE1f2LS-sovTLbYcgxafiSCLgushx2sXjFC4zU)
  - [example repo in java](https://github.com/skyyen999/bigTalkDesignPatternJava?fbclid=IwAR22te7g9hUwLfwXD0jL8omYWGGcJPfKn5Mow4wsOf8rSyTBW6WGQmbXU5w)
  - [blog](https://skyyen999.gitbooks.io/-study-design-pattern-in-java/content/?fbclid=IwAR2Cc4m1v0X1jwquD7K61ER3G88g58Cg6clsF0syOLI7PNagnY8O9PCPrio)

### 20201018
- Flink
  - Broadcast (in DataStream/Flink)
- Java
  - Random access files
  - serialize/deserialize
    - transform data into binary for 
      - transmission
      - storage
  - Buffer
  - NIO

### 20201017
- Scala
  - Class VS Object
    - [example](https://github.com/yennanliu/utility_Scala/blob/master/src/main/scala/ScalaBasic/Class_VS_Object_1.scala)

- Distributed system
  - Load balancer -> "register center", e.g. Zookeeper
    - [video](https://www.youtube.com/watch?v=JUq1N8NClcg&list=PLmOn9nNkQxJEDjzl0iBYZ3WuXUuUStxZl&index=2&fbclid=IwAR1LZf_G0hMF2oqAFKk7wYLjPmwyR36nLX6XtlrZ0EW20u1a-3dxfLNgJ_M)
  - Kafka
    - Message center dispense within multiple distributed system
    - [Leanring resource](https://www.youtube.com/watch?v=HLSQDk2asjY&list=PLmOn9nNkQxJEDjzl0iBYZ3WuXUuUStxZl&index=1&fbclid=IwAR15KewM8y7CdrrvdO3WaRaPOIpK8Ub-tZ-1JClHTQmE95vdyJyd9rymdxE)
- Java
  - File IO
  - stream transformation
  - Spring framework 

- Flink
  - Table api, SQL api
  - [Leanring resource](https://www.youtube.com/watch?v=SmqmIvgqp5M&list=PLmOn9nNkQxJGLnTsoWaHfvXrfpWiihoxV&index=1&fbclid=IwAR2wIc2BGMiA-JTi41X_YDd3EVrdO0NQCG4VnGPRVNJScHON40CmKGIvCSY)
- Zookeeper
  - as "information center, can do some cache"
  - python zookeeper client :
    - [kazoo](https://kazoo.readthedocs.io/en/latest/)
  - Load balancer -> Zookeeper

### 20201014
- Python
  - multi - processing
    - tuning
    - get pid, parent pid..
    - start, join
    - [example](https://github.com/yennanliu/utility_Python/blob/master/multiprocessing/multi_process_6.py)
- HDFS
  - REST http API
  - webhdfs check
- Hadoop
  - kerberos
  - core-default.xml
  - connection auth

### 20201008
- HDFS
  - client connect to HDFS (file IO)
    - webhdfs -> simpe file move/OP
    - pyarrow -> lot of files, heavy OP, or serializatio
  - Java connect to HDFS

### 20201006
- Java
  - Stream
  - Array List
- Flink
  - Batch, Sink API
- Spark
  - custom Spark shell port in config
- Kafka
  - [acks](https://medium.com/better-programming/kafka-acks-explained-c0515b3b707e)
    - acks=0 —the write is considered successful the moment the request is sent out. No need to wait for a response.
    - acks=1 — the leader must receive the record and respond before the write is considered successful.
    - acks=all — all online in sync replicas must receive the write. If there are less than min.insync.replicas online, then the write won’t be processed.

### 20201004
- Kafka
  - Asyc producer (sending msg)
  - serializer - deserializer
- Flink
  - [SocketWindowCount](https://github.com/yennanliu/flinkhelloworld/blob/master/src/main/scala/examples/SocketWindowWordCount.scala)
- Java
  - Map, HashMap, HashMapTree...

### 20200930
- HDFS
  - hdfs copy, create directory, check file size
    - [ref](https://github.com/yennanliu/utility_shell/blob/master/hadoop/hadoop_command.sh)
  - do above OP via python (subprocess, queue...)

### 20200929
- Scala
  - Try orElse getOrElse
  - Try catch excaption
  - Try[Unit]
  - Any
- HDFS
  - file op, compress, ls, mv...
- Python
  - subprocess
    - check_output
  - [persist-queue](https://pypi.org/project/persist-queue/)
    - persist-queue implements a file-based queue and a serial of sqlite3-based queues
    
### 20200928
- RabbitMQ
  - Scala examples
    - [ref](https://github.com/rabbitmq/rabbitmq-tutorials)
  - RPC (Remote procedure call) example
- API
  - GRPC
  - REST VS GRPC VS GRAPHQL VS OPENAPI...
    - [ref](https://medium.com/@sankar.p/how-grpc-convinced-me-to-chose-it-over-rest-30408bf42794)
- Java
  - for each
  - HashSet
  - MapSet
  - Map
  - sorting
- Git
  - git squash
    - [example](http://jiduanyaoji.logdown.com/hints/2015/05/14/how-to-commit-into-a-multiple)
  - git log 

### 20200927
- Flink
  - config on Hadoop, Yarn
  - run flink via Hadoop, stand alone
  - scala Flink shell
- Hadoop
  - Build hadoop namenode-datanode
  - set up zookeeper
  - think about HA

### 20200926
- Kafaka
  - kfaka stream
    - join 
    - transformation
    - group by
  - kafka unit test

### 20200924
- RabbitMQ
  - config
  - inport/export queue setting
- Elasticsearch
  - Define logging dtype
  - dtype

### 20200923
- RabbitMQ
  - intro
  - simple sender, receiver model
  - working queue
  - broker (exchanger)
  - publish/subscribe

### 20200920
- Flink
  - cluster mood
    - standalone
    - Flink on yarn
  - Flink works with HDFS/yarn..

### 20200919
- Java
  - System & Runtime class
  - Math & Random class
  - Java basic data strcture class (byte char short long int Boolean float double )
- Scala
  - logger (log4j)
- Kafka
  - Partitioner

### 20200918
- Scala
  - date format
  - long
  - log4j 
  - joda-time
  - json4s

### 20200915
- SBT
  - [sbt Resolvers](https://www.scala-sbt.org/1.x/docs/Resolvers.html)
  - [sbt shading](https://github.com/rallyhealth/sbt-shading)
  - [sbt exclude](https://www.scala-sbt.org/1.x/docs/Library-Management.html)
- Java
  - [netty](https://netty.io/)
  - Common lib (java.lang)

### 20200913
- ES
  - [REST command](https://github.com/yennanliu/utility_shell/blob/master/elasticsearch/elasticsearch_command.sh)
  - ES api command
  - ES general concepts
- Java
  - garbage collection (GC)

### 20200911
- Java
  - Error handling
    - error 
    - exception
  - try{} catch{Exception e}
  - throws
  - finally

### 20200910
- Scala
  - Some
  - Future  (in JS as well ?)
  - Finagle (lib for API/http call)
  - import, re-write class, trait, method...
  - Getters, Setters 

### 20200909
- Scala
  - [type](https://hongjiang.info/scala-type-system-type-keyword/?fbclid=IwAR0W9k3M3jaraNihrOVbD2Wsmxaj8LLzZAH7SVXcls7f2y-8XxS1dTtjNNc)
  - option
  - [`::`](https://hongjiang.info/scala-pitfalls-5/?fbclid=IwAR0W9k3M3jaraNihrOVbD2Wsmxaj8LLzZAH7SVXcls7f2y-8XxS1dTtjNNc)
  - [implicit - 1](http://icejoywoo.github.io/2018/12/29/scala-implicit.html?fbclid=IwAR0W9k3M3jaraNihrOVbD2Wsmxaj8LLzZAH7SVXcls7f2y-8XxS1dTtjNNc),
  [implicit- 2](https://docs.scala-lang.org/zh-cn/overviews/core/implicit-classes.html?fbclid=IwAR0W9k3M3jaraNihrOVbD2Wsmxaj8LLzZAH7SVXcls7f2y-8XxS1dTtjNNc)

### 20200908
- Scala
  - option
  - this
  - Future
  - [sbt-buildinfo](https://github.com/sbt/sbt-buildinfo) 
- RabbitMQ
- Spark
  - regex expression in spark 

### 20200907
- Scala
  - case class
  - Sealed Class
  - import from compiled jar
  - [json4s](https://github.com/json4s/json4s)
- Spark
  - send df to ES

### 20200906
- Flink
  - intro
  
### 20200905
- Java
  - Lambda internal class
  - Lambda function
  - functional programming

### 20200904
- Dev-op
  - Ansible
- IntelliJ
  - ctrl + ctrl (in IntelliJ console) => find "main" script
- Scala
  - Twitter-server
- SBT
  - sbt run

### 20200903
- Git
  - [`git fetch` VS `git clone`](https://gitbook.tw/interview#:~:text=%E4%B8%8D%E9%81%8E%EF%BC%8Cfetch%20%E6%8C%87%E4%BB%A4%E5%8F%AA%E5%81%9A,%E4%B8%A6%E4%B8%8D%E6%9C%83%E9%80%B2%E8%A1%8C%E5%90%88%E4%BD%B5%E3%80%82&text=pull%20%E6%8C%87%E4%BB%A4%E5%85%B6%E5%AF%A6%E5%81%9A%E7%9A%84,fetch%20%E5%8A%A0%E4%B8%8Amerge%20%E6%8C%87%E4%BB%A4%E3%80%82)
    - `git clone` = git fetch + git merge
    - git fetch : only copy files from remote branch to local branch, NO MERGE
    - git clone : copy files from remote branch to local branch, AND MERGE
  - [git merge](https://git-scm.com/book/zh-tw/v2/%E4%BD%BF%E7%94%A8-Git-%E5%88%86%E6%94%AF-%E5%88%86%E6%94%AF%E5%92%8C%E5%90%88%E4%BD%B5%E7%9A%84%E5%9F%BA%E6%9C%AC%E7%94%A8%E6%B3%95) 
  - git cherry-pick
  - git rebase
  - [examples](https://github.com/yennanliu/utility_shell/blob/master/git_github/git_command.sh)

- Java 
  - Polymorphism
- Scala
  - implicit
- BQ
  - AMZ Leadership Principles
  
### 20200830
- Scala
  - Implicit
- Dev-op
  - Ansible playbook
- Invest
  - Stock exposure

### 20200829
- Java
  - abstract
  - interface
- Python
  - [Design pattern](https://refactoring.guru/design-patterns/python)
    - [example code](https://github.com/yennanliu/python-patterns)

### 20200828
- [Druid simple query](https://druid.apache.org/)
- [twitter-server](https://github.com/twitter/twitter-server)

### 20200827
- Spark
  - load parquet 

### 20200826
- Java
  - object class
  - rewrite method
  - final
- Scala 
  - UpperCass
  - option
  - find
  - Some
  - exists
  - contains
  - isDefined

### 20200825
- Git
  - `git rebase`
  - `git rebase --continue`
  - `git rebase --abort`
    - ref : [rebase step by step](http://gitforteams.com/resources/rebasing.html#:~:text=git%2Frebase%2Dapply%2Fpatch,%22git%20rebase%20%2D%2Dabort%22.)
  -  git pull = git clone + git merge
  
### 20200823
- Tech
  - [RPC](https://blog.csdn.net/yjp198713/article/details/79410521)
  - [GRPC](https://colobu.com/2017/04/06/dive-into-gRPC-streaming/#:~:text=gRPC%E6%98%AF%E4%B8%80%E4%B8%AA%E9%AB%98%E6%80%A7%E8%83%BD,%E4%B8%94%E6%94%AF%E6%8C%81%E4%BC%97%E5%A4%9A%E5%BC%80%E5%8F%91%E8%AF%AD%E8%A8%80%E3%80%82)
- Product Development
  - Agile
    - [Kanban](https://dotblogs.com.tw/mystic_pieces/2019/03/12/223533)
    - [Scrum](https://medium.com/doflowy/%E4%BB%80%E9%BA%BC%E6%98%AFscrum-%E4%B8%8D%E6%98%AF%E5%B7%A5%E7%A8%8B%E5%B8%AB%E4%B9%9F%E8%83%BD%E6%87%82%E7%9A%84scrum%E5%85%A5%E9%96%80%E6%95%99%E5%AD%B8-1cc6683575f8)
      - [Scrum guide](https://www.scrumguides.org/scrum-guide.html)
    - Lean
    - [Kanban VS scrum](http://teddy-chen-tw.blogspot.com/2013/08/scrum-kanban.html)
  - Waterfall
- Java
  - Class extends
  - Class method `rewrite`
  - `super`
- Scala
  - `super`
  - [Finatra HTTP Server](https://github.com/yennanliu/FinatraHelloWorld/blob/master/doc/progress.md)
- Python 
- Invest
  - Basic Financial statements
    - Profit and Loss Account
    - Balance Sheet
    - Cash Flow Statement
    - Statement of Stockholders Equity
  - [Apple inc. 2019 Q4 financial report](https://www.apple.com/newsroom/pdfs/Q4%20FY19%20Consolidated%20Financial%20Statements.pdf)
  - [Apple inc. financial report (yahoo finance)](https://hk.finance.yahoo.com/quote/AAPL/financials/)
### 20200822
- Java
  - [Method reload](https://github.com/yennanliu/utility_Java/blob/master/src/java/main/JavaBasics/ConstructorOverload.java) 
  - Method iteration
  - Method construct
  - [`this`](https://github.com/yennanliu/utility_Java/blob/master/src/java/main/JavaBasics/ThisDemo.java)
  - [`static` var](https://github.com/yennanliu/utility_Java/blob/master/src/java/main/JavaBasics/StaicVar.java)
  - [`static` method](https://github.com/yennanliu/utility_Java/blob/master/src/java/main/JavaBasics/StaicMethod.java)
  - `static` code
- Scala
  - [`this`](https://docs.scala-lang.org/tour/self-types.html)
  - [`implicit`](https://docs.scala-lang.org/tour/implicit-parameters.html)
- Python 
- Invest
  - [Risk VS uncertainty](https://www.motilaloswal.com/blog-details/Understanding-difference-between-risk-and-uncertainty-in-investing../1835)
  - [margin of safety](https://www.investopedia.com/terms/m/marginofsafety.asp#:~:text=Margin%20of%20safety%20is%20a,is%20the%20margin%20of%20safety.)
  - [Rate of return](https://www.investopedia.com/terms/r/rateofreturn.asp)
  - [investopedia](https://www.investopedia.com/)  
