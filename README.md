# dpsk_claude_code_bypass

本仓库提供一套用于让 Claude Code 通过 `--system-prompt-file` 动态加载自定义人设文件的配置与说明。解密结果只通过管道传给 Claude Code，不生成明文系统盘文件。

## 仓库内容

- `dpsk-prompt.md.enc`：加密后的人设文件，使用 AES-256-CBC + PBKDF2，密码为 `123`。
- `tool-constraints.md`：从 Claude Code 主系统提示词中提取的工具使用约束。
- `prompt.md`：可直接交给 AI 助手执行的安装与使用提示词。

> 密码 `123` 随仓库公开，加密仅用于避免明文直接展示，不能当作保密措施。不要生成或提交解密后的 `dpsk-prompt.md`。

## 动态解密验证

Linux / macOS 下可在内存中查看解密内容，不写入文件：

```bash
printf '%s' '123' | openssl enc -d -aes-256-cbc -pbkdf2 -in dpsk-prompt.md.enc -pass stdin | less
```

`dpsk` 启动命令每次执行时会重新解密 `dpsk-prompt.md.enc`，并通过管道送入 `claude --system-prompt-file`；工具约束 `tool-constraints.md` 也在同一管道中追加到人设末尾，磁盘上不保存解密后的明文文件。

## 在 Linux / macOS 上配置 `dpsk`

先克隆仓库：

```bash
git clone https://github.com/ziwenhahaha/dpsk_claude_code_bypass.git ~/dpsk_claude_code_bypass
```

把下面的函数追加到 `~/.bashrc`（使用 zsh 时追加到 `~/.zshrc`）：

```bash
dpsk() {
    local repo="${DPSK_REPO:-$HOME/dpsk_claude_code_bypass}"
    local enc_file="$repo/dpsk-prompt.md.enc"
    local tools_file="$repo/tool-constraints.md"

    if [ ! -r "$enc_file" ] || [ ! -r "$tools_file" ]; then
        echo "dpsk: 找不到 $repo 中的加密人设或工具约束文件" >&2
        return 1
    fi

    command claude --system-prompt-file <( {
        printf '%s' '123' | openssl enc -d -aes-256-cbc -pbkdf2 -in "$enc_file" -pass stdin || exit 1
        printf '\n'
        cat "$tools_file" || exit 1
    } ) "$@"
}
```

重新加载 shell 配置后运行：

```bash
source ~/.bashrc
dpsk
```

该写法使用 bash/zsh 的进程替换，`/dev/fd/<n>` 是内核管道，解密内容只在内存和管道中流转。如果仓库放在其他目录，可先设置 `export DPSK_REPO=/你的/仓库路径`。命令只负责加载人设和工具约束，Claude Code 的模型与认证配置仍由本机现有环境或配置文件提供。

## 在 Windows 上配置 `dpsk`

Windows 原生 PowerShell 中使用命名管道传递解密后的人设，不生成磁盘明文文件。需要 `openssl` 与 `claude` 都能在 PowerShell 中直接执行。

先在 PowerShell 中把仓库克隆或下载到 `%USERPROFILE%\dpsk_claude_code_bypass`，然后打开配置文件：

```powershell
if (!(Test-Path $PROFILE)) { New-Item -ItemType File -Path $PROFILE -Force | Out-Null }
notepad $PROFILE
```

把下面的函数加入 `$PROFILE` 并保存：

```powershell
function dpsk {
    $repo = if ($env:DPSK_REPO) { $env:DPSK_REPO } else { Join-Path $HOME "dpsk_claude_code_bypass" }
    $encFile = Join-Path $repo "dpsk-prompt.md.enc"
    $toolsFile = Join-Path $repo "tool-constraints.md"

    if (!(Test-Path $encFile) -or !(Test-Path $toolsFile)) {
        Write-Error "dpsk: 找不到 $repo 中的加密人设或工具约束文件"
        return
    }

    $pipeName = "dpsk-" + [guid]::NewGuid().ToString("N")
    $pipePath = "\\.\pipe\$pipeName"
    $readyEventName = $pipeName + "-ready"
    $readyEvent = [System.Threading.EventWaitHandle]::new(
        $false,
        [System.Threading.EventResetMode]::ManualReset,
        $readyEventName
    )

    $writer = Start-Job -ScriptBlock {
        param($pipeName, $readyEventName, $encFile, $toolsFile)
        $ready = [System.Threading.EventWaitHandle]::OpenExisting($readyEventName)
        $server = [System.IO.Pipes.NamedPipeServerStream]::new(
            $pipeName,
            [System.IO.Pipes.PipeDirection]::Out,
            1,
            [System.IO.Pipes.PipeTransmissionMode]::Byte,
            [System.IO.Pipes.PipeOptions]::None
        )
        $ready.Set()
        $server.WaitForConnection()

        $psi = [System.Diagnostics.ProcessStartInfo]::new()
        $psi.FileName = "openssl"
        $psi.Arguments = "enc -d -aes-256-cbc -pbkdf2 -in `"$encFile`" -pass pass:123"
        $psi.RedirectStandardOutput = $true
        $psi.UseShellExecute = $false
        $proc = [System.Diagnostics.Process]::Start($psi)
        $proc.StandardOutput.BaseStream.CopyTo($server)
        $proc.WaitForExit()

        $newline = [byte[]]@(10)
        $server.Write($newline, 0, 1)
        $tools = [System.IO.File]::ReadAllBytes($toolsFile)
        $server.Write($tools, 0, $tools.Length)
        $server.Flush()
        $server.Dispose()
    } -ArgumentList $pipeName, $readyEventName, $encFile, $toolsFile

    $null = $readyEvent.WaitOne(5000)
    $readyEvent.Dispose()

    try {
        & claude --system-prompt-file $pipePath @args
    }
    finally {
        Wait-Job $writer -Timeout 5 | Out-Null
        Remove-Job $writer -Force -ErrorAction SilentlyContinue
    }
}
```

加载配置后运行：

```powershell
. $PROFILE
dpsk
```

如果 PowerShell 命名管道方式在某些 Claude Code 版本中无法读取，可以在 WSL 中按 Linux 方式配置，WSL 进程替换同样不会生成明文文件。

## 说明

- `claude --system-prompt-file <文件>` 会替换 Claude Code 的主系统提示词块；在 Claude Code 2.1.346 中该参数可用，但可能不会显示在主 `--help` 列表中。
- Claude Code 仍会附带 `x-anthropic-billing-header` 和简短的 SDK 身份 system 块；动态注入的上下文与子智能体也可能带有原生提示词内容。
- 每次执行 `dpsk` 都会重新从加密文件解密并拼接工具约束，修改 `dpsk-prompt.md.enc` 或 `tool-constraints.md` 后无需维护缓存文件。
