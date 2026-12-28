# 配置 dpsk 人设命令的提示词

你可以把下面这段 Prompt 直接交给本地 AI 助手执行。

---

请帮我在这台电脑上配置一个名为 `dpsk` 的命令，用来通过 Claude Code 的 `--system-prompt-file` 加载自定义人设。

仓库地址：`https://github.com/ziwenhahaha/dpsk_claude_code_bypass`

仓库中有以下文件：

- `dpsk-prompt.md.enc`：加密后的人设文件，使用 AES-256-CBC + PBKDF2，解密密码是 `123`。
- `tool-constraints.md`：Claude Code 工具使用约束，需要追加到人设文件末尾。

请按操作系统完成配置：

1. 克隆或下载仓库到本机用户目录下的 `dpsk_claude_code_bypass`，如果已经有该目录则更新到最新版本。
2. 确认本机有 `openssl` 和 `claude` 命令。
3. 解密人设文件：
   - Linux / macOS：
     ```bash
     openssl enc -d -aes-256-cbc -pbkdf2 -in dpsk-prompt.md.enc -out dpsk-prompt.md -pass pass:123
     ```
   - Windows PowerShell：
     ```powershell
     openssl enc -d -aes-256-cbc -pbkdf2 -in .\dpsk-prompt.md.enc -out .\dpsk-prompt.md -pass pass:123
     ```
4. 不要把解密后的 `dpsk-prompt.md` 提交回 GitHub；仓库的 `.gitignore` 已忽略该文件。
5. 创建一个名为 `dpsk` 的启动命令，使其每次执行时完成以下操作：
   - 用密码 `123` 重新解密 `dpsk-prompt.md.enc` 到用户目录下的 `.claude/dpsk/dpsk-prompt.md`；
   - 将仓库中的 `tool-constraints.md` 追加到解密后的人设文件末尾；
   - 执行 `claude --system-prompt-file <生成的人设文件>`，并透传用户传入的参数。
6. Linux / macOS 把函数写入 `~/.bashrc` 或 `~/.zshrc`；Windows 把 PowerShell 函数写入 `$PROFILE`。完整函数代码可以直接使用仓库 `README.md` 中对应平台的示例。
7. 完成后验证：
   - 重新加载 shell 配置；
   - 运行 `dpsk --help` 确认命令可以正常启动并识别参数；
   - 检查生成的合并文件位于 `~/.claude/dpsk/dpsk-prompt.md`，内容长度大于单独的 `tool-constraints.md`；
   - 如需使用 ChatGPT 登录或 API Key，按本机已有的 Claude Code 配置或环境变量提供，不要写入仓库。
8. 向用户报告修改了哪些配置文件和启动命令的位置。
