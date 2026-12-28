# 解密参考

加密文件：`dpsk-prompt.md.enc`  
解密密码：`123`

## 算法参数

- 加密算法：AES-256-CBC
- 密钥派生：PBKDF2-HMAC-SHA256
- PBKDF2 迭代次数：10000
- 盐长度：8 字节
- 填充方式：PKCS#7
- 文件格式：OpenSSL `Salted__` 格式
- 原始加密命令：

```bash
printf '%s' '123' | openssl enc -aes-256-cbc -pbkdf2 -md sha256 -iter 10000 -salt \
  -in dpsk-prompt.md -out dpsk-prompt.md.enc -pass stdin
```

## Linux / macOS 查看解密内容

只输出到终端或管道，不生成明文文件：

```bash
printf '%s' '123' | openssl enc -d -aes-256-cbc -pbkdf2 -md sha256 -iter 10000 \
  -in dpsk-prompt.md.enc -pass stdin | less
```

连同工具约束一起查看：

```bash
{
  printf '%s' '123' | openssl enc -d -aes-256-cbc -pbkdf2 -md sha256 -iter 10000 \
    -in dpsk-prompt.md.enc -pass stdin
  printf '\n'
  cat tool-constraints.md
} | less
```

在 `dpsk` 函数中通过进程替换把结果直接交给 Claude Code，明文只经过内存和管道：

```bash
claude --system-prompt-file <( {
  printf '%s' '123' | openssl enc -d -aes-256-cbc -pbkdf2 -md sha256 -iter 10000 \
    -in dpsk-prompt.md.enc -pass stdin
  printf '\n'
  cat tool-constraints.md
} )
```

## Windows PowerShell 查看解密内容

需要 `openssl` 在 `PATH` 中。以下命令直接输出到终端，不写入磁盘文件：

```powershell
& openssl enc -d -aes-256-cbc -pbkdf2 -md sha256 -iter 10000 `
  -in .\dpsk-prompt.md.enc -pass "pass:123"
```

如果中文显示异常，可以在 PowerShell 中先执行：

```powershell
chcp 65001
```

也可以使用 Git Bash 或 WSL，执行上面的 Linux 命令。
