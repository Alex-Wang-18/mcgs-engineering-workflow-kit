# MCGS Engineering Workflow Kit

[上游项目](https://github.com/SuperWater925/mcgs-engineering-skill) · MIT © 2026 SuperWater925

本机定制源码快照，共 700 个文件。增加设备变量说明、V8 画面风格、Pro 改版指南和副本校验工具。支持 McgsStu 与 McgsPro。未包含厂商安装介质、预编译在线引擎和用户工程。MCP 在这里指 Pro 工程格式。

[安装提示词](install-prompt.json) · [部署清单](MCGS_Deployment.json) · [下载 7z](https://raw.githubusercontent.com/Alex-Wang-18/mcgs-engineering-workflow-kit/refs/heads/main/MCGS-Engineering-Workflow.7z)

Windows 上先按 checksums.json 校验压缩包，解压到短路径空目录（例如 C:/MG），确保文件路径少于260字符，核对部署清单中的 bundle 哈希，审阅脚本后用 PowerShell 7 执行以下命令。

~~~powershell
$ErrorActionPreference='Stop'
$p=(Resolve-Path MCGS_Workflow.bundle.json).Path
$j=Get-Content -Raw -Encoding utf8 $p | ConvertFrom-Json
$x=$j.deployment.powershell_source
if ([Convert]::ToHexString([Security.Cryptography.SHA256]::HashData([Text.Encoding]::UTF8.GetBytes($x))) -ine $j.deployment.sha256){throw 'script checksum'}
& ([scriptblock]::Create($x)) -BundlePath $p -Destination (Join-Path $PWD 'mcgs-engineering')
~~~

在恢复目录读取 SKILL.md 和 references/environment-and-tools.md，按清单测试。只在工程副本上操作。
