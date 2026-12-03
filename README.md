<img src="https://gamedevs.ai/eazy-favicon.svg" alt="Eazy" width="64" height="64">

# GDAI MCP · Ask before you build.

Eazy is an MCP design referee for indie games. Bring a design decision to your coding agent. Eazy can check it against your project, compare the options and suggest a playtest that would change its recommendation.

**Try a question from your own game**

> When players run out of energy, should I shorten the wait? First show me every way they can start another round, where each rule comes from, and what the project files leave unanswered.

Open the game repository in your coding agent. Start with the current build and the design notes you want it to use. Review the local draft and correct anything it misunderstood. Before sending a consultation, check the question, the selected material and the project it will go to. You can return to a saved report with the original request identifier.

## Set up the public client

1. Use Node.js 20 or newer. Keep the unpacked plugin directory intact.
2. From the package's `plugins/gdai/eazy-mcp/t1` directory, run `npm ci --omit=dev`.
3. In Codex, install GDAI from the unpacked local marketplace. For another MCP host that supports stdio, set the command to `node` and pass the absolute path to `launch-public.mjs` in that directory, followed by `stdio`.
4. Open a new chat and ask your agent to run `gdai_connection`. You can prepare a draft locally before pairing. For a cloud consultation, pair the intended project and review the material before confirming.

[Meet Eazy](https://gamedevs.ai/gdai/welcome.html) · [MCP setup and reference](https://gamedevs.ai/gdai/mcp.md)

## 中文使用说明

做下一版之前，先用自己的项目问一个具体问题。比如「玩家体力耗尽后，缩短等待时间值得做吗？」让编程助手先列出玩家能重新开局的所有方式，标明规则出处和仍待确认的地方。这样你能先判断它是否读懂了游戏，再让 Eazy 比较方案、提出试玩方法。

本机草稿可以在配对前整理。准备咨询时，核对目标项目、问题和选中的材料，再确认发送。保存原请求编号，之后可以用它重新打开报告。安装需要 Node.js 20 或更高版本，步骤见上文。
