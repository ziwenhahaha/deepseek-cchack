# dpsk_claude_code_bypass

本仓库提供一套用于让 Claude Code 通过 `--system-prompt-file` 加载自定义人设文件的配置与说明。

## 仓库内容

- `dpsk-prompt.md.enc`：加密后的人设文件，使用 AES-256-CBC + PBKDF2，密码为 `123`。
- `tool-constraints.md`：从 Claude Code 主系统提示词中提取的工具使用约束。
- `prompt.md`：可直接交给 AI 助手执行的安装与使用提示词。

> 密码 `123` 随仓库公开，加密仅用于避免明文直接展示，不能当作保密措施。不要提交解密后的 `dpsk-prompt.md`。

## 解密人设文件

Linux / macOS：

```bash
openssl enc -d -aes-256-cbc -pbkdf2 \
  -in dpsk-prompt.md.enc \
  -out dpsk-prompt.md \
  -pass pass:123
```

Windows PowerShell（需要 `openssl` 在 `PATH` 中，可使用 Git for Windows、WSL 或单独安装 OpenSSL）：

```powershell
openssl enc -d -aes-256-cbc -pbkdf2 -in .\dpsk-prompt.md.enc -out .\dpsk-prompt.md -pass pass:123
```

需要把工具约束拼接到人设后面时：

Linux / macOS：

```bash
printf '\n' >> dpsk-prompt.md
cat tool-constraints.md >> dpsk-prompt.md
```

Windows PowerShell：

```powershell
[System.IO.File]::AppendAllText(
  (Join-Path (Get-Location) "dpsk-prompt.md"),
  "`n" + [System.IO.File]::ReadAllText((Join-Path (Get-Location) "tool-constraints.md"))
)
```

## 在 Linux / macOS 上配置 `dpsk`

先克隆仓库：

```bash
git clone https://github.com/ziwenhahaha/dpsk_claude_code_bypass.git ~/dpsk_claude_code_bypass
```

把下面的函数追加到 `~/.bashrc`（使用 zsh 时追加到 `~/.zshrc`）：

```bash
dpsk() {
    local repo="${DPSK_REPO:-$HOME/dpsk_claude_code_bypass}"
    local prompt_dir="$HOME/.claude/dpsk"
    local prompt_file="$prompt_dir/dpsk-prompt.md"
    local enc_file="$repo/dpsk-prompt.md.enc"
    local tools_file="$repo/tool-constraints.md"

    if [ ! -r "$enc_file" ] || [ ! -r "$tools_file" ]; then
        echo "dpsk: 找不到 $repo 中的加密人设或工具约束文件" >&2
        return 1
    fi

    umask 077
    mkdir -p "$prompt_dir" || return 1
    printf '%s' '123' | openssl enc -d -aes-256-cbc -pbkdf2 -in "$enc_file" -pass stdin > "$prompt_file" || {
        echo "dpsk: 解密失败" >&2
        return 1
    }
    printf '\n' >> "$prompt_file"
    cat "$tools_file" >> "$prompt_file" || return 1

    command claude --system-prompt-file "$prompt_file" "$@"
}
```

重新加载 shell 配置后运行：

```bash
source ~/.bashrc
dpsk
```

如果仓库放在其他目录，可先设置 `export DPSK_REPO=/你的/仓库路径`。命令只负责加载人设和工具约束，Claude Code 的模型与认证配置仍由本机现有环境或配置文件提供。

## 在 Windows 上配置 `dpsk`

以 PowerShell 为例。先把仓库克隆或下载到 `%USERPROFILE%\dpsk_claude_code_bypass`，并确保 `openssl` 与 `claude` 都能在 PowerShell 中直接执行。

在 PowerShell 中打开配置文件：

```powershell
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force | Out-Null }
notepad $PROFILE
```

把下面的函数加入 `$PROFILE` 并保存：

```powershell
function dpsk {
    $repo = if ($env:DPSK_REPO) { $env:DPSK_REPO } else { Join-Path $HOME "dpsk_claude_code_bypass" }
    $promptDir = Join-Path $HOME ".claude\dpsk"
    $promptFile = Join-Path $promptDir "dpsk-prompt.md"
    $encFile = Join-Path $repo "dpsk-prompt.md.enc"
    $toolsFile = Join-Path $repo "tool-constraints.md"

    if (!(Test-Path $encFile) -or !(Test-Path $toolsFile)) {
        Write-Error "dpsk: 找不到 $repo 中的加密人设或工具约束文件"
        return
    }

    New-Item -ItemType Directory -Force -Path $promptDir | Out-Null
    & openssl enc -d -aes-256-cbc -pbkdf2 -in $encFile -out $promptFile -pass "pass:123"
    if ($LASTEXITCODE -ne 0) {
        Write-Error "dpsk: 解密失败"
        return
    }
    [System.IO.File]::AppendAllText(
        $promptFile,
        "`n" + [System.IO.File]::ReadAllText($toolsFile)
    )

    claude --system-prompt-file $promptFile @args
}
```

加载配置后运行：

```powershell
. $PROFILE
dpsk
```

如果在 Git Bash 或 WSL 中使用，直接按 Linux / macOS 的方式配置即可。Windows PowerShell 的脚本文件如使用 UTF-8 保存，建议保存为带 BOM 的 UTF-8，避免中文提示显示异常。

## 说明

- `claude --system-prompt-file <文件>` 会替换 Claude Code 的主系统提示词块；在 Claude Code 2.1.346 中该参数可用，但可能不会显示在主 `--help` 列表中。
- Claude Code 仍会附带 `x-anthropic-billing-header` 和简短的 SDK 身份 system 块；动态注入的上下文与子智能体也可能带有原生提示词内容。
- 每次执行 `dpsk` 都会重新从加密文件生成合并后的提示词，因此修改 `dpsk-prompt.md.enc` 或 `tool-constraints.md` 后无需额外维护缓存文件。
