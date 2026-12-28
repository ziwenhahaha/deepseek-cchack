# 配置 dpsk 人设命令的提示词

你可以把下面这段 Prompt 直接交给本地 AI 助手执行。

---

请帮我在这台电脑上配置一个名为 `dpsk` 的命令，用 Claude Code 的 `--system-prompt-file` 动态加载自定义人设，并且不要在系统盘中生成解密后的明文文件。

仓库地址：`https://github.com/ziwenhahaha/dpsk_claude_code_bypass`

仓库中有以下文件：

- `dpsk-prompt.md.enc`：加密后的人设文件，使用 AES-256-CBC + PBKDF2，解密密码是 `123`。
- `tool-constraints.md`：Claude Code 工具使用约束，需要和加密人设一起送入 Claude Code。

请按操作系统完成配置：

1. 克隆或下载仓库到本机用户目录下的 `dpsk_claude_code_bypass`，如果已经有该目录则更新到最新版本。
2. 确认本机有 `openssl` 和 `claude` 命令。
3. 人设文件必须动态解密，禁止把解密后的提示词写入磁盘文件或提交回 GitHub：
   - Linux / macOS：在 bash 或 zsh 函数中使用进程替换 `<( ... )`，每次运行 `dpsk` 时用密码 `123` 执行 `openssl enc -d -aes-256-cbc -pbkdf2 -in dpsk-prompt.md.enc -pass stdin`，追加 `tool-constraints.md`，把进程替换生成的 `/dev/fd/...` 路径传给 `claude --system-prompt-file`。
   - Windows PowerShell：通过内存命名管道或 WSL 的进程替换传递解密结果，禁止在 `%TEMP%`、`%USERPROFILE%` 等磁盘位置创建明文文件。仓库 `README.md` 提供 PowerShell 命名管道函数和 Linux/WSL 函数示例。
4. Linux / macOS 把函数写入 `~/.bashrc` 或 `~/.zshrc`；Windows 把 PowerShell 函数写入 `$PROFILE`。函数要原样透传用户传给 `dpsk` 的参数。
5. 完成后验证：
   - 重新加载 shell 配置；
   - 运行 `dpsk --help` 确认命令可以正常启动并识别参数；
   - 确认整个运行流程没有生成解密后的 `dpsk-prompt.md`；
   - 如需使用 ChatGPT 登录或 API Key，按本机已有的 Claude Code 配置或环境变量提供，不要写入仓库。
6. 向用户报告修改了哪些配置文件和启动命令的位置。
