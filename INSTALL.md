# Voribot 两句话安装与使用

Copyright 2026 GuoShilei。固定公开预览版：0.0.9-dev.1，Windows x64。

GitHub 账号已由 vip135 改为 voribot。旧版引导程序和描述文件保留原始发布字节，不能把新账号的在线描述URL直接交给旧引导。当前流程是从新账号下载三项固定资产，核对后用本地描述文件与本地ZIP安装。2026-12-25独立Windows CI已验证该流程、九工具探针和重复安装。原厂空白Windows11及完整七宿主模型任务仍待验收。

第一句话交给宿主Agent：

> 请阅读 https://github.com/voribot/Voribot-Releases/blob/main/INSTALL.md，为当前项目安装并初始化Voribot，接入Codex MCP并完成自检。

重载MCP后输入第二句话：

> 先确认Voribot MCP已接入，再读取有效规则，为当前项目建立索引，完成暂存、单独提交和结果验证。

## 固定资产

全部从 [v0.0.9-dev.1](https://github.com/voribot/Voribot-Releases/releases/tag/v0.0.9-dev.1) 下载到一个新的专用临时目录；以下名称、长度和摘要必须匹配。不要使用latest或改写描述文件。

| 文件 | 字节数 | SHA-256 |
|---|---:|---|
| [voribot-bootstrap-0.0.9-dev.1-windows-amd64.exe](https://github.com/voribot/Voribot-Releases/releases/download/v0.0.9-dev.1/voribot-bootstrap-0.0.9-dev.1-windows-amd64.exe) | 14933504 | b00f932b10b68a2f3fb6ff1beb4a6faef1d49b54937c4e75d23b17ccb857ed4e |
| [bootstrap.json](https://github.com/voribot/Voribot-Releases/releases/download/v0.0.9-dev.1/bootstrap.json) | 不超过32768 | b6b62da15ea5b43ae2be0094a93dd3cc52cd02737b21dbe08fca0213b4e60740 |
| [Voribot-0.0.9-dev.1-windows-amd64-61fe02c263e4.zip](https://github.com/voribot/Voribot-Releases/releases/download/v0.0.9-dev.1/Voribot-0.0.9-dev.1-windows-amd64-61fe02c263e4.zip) | 12458195 | 70d745abd9bfca0d1bd6e85169095d75c9f574ed069d570a05819a0a81a84688 |

Agent使用HTTPS并保留系统证书校验，从上述精确新账号地址下载。程序化下载使用系统curl 8.4或以上、禁用curlrc及自动跳转、限制每项最大长度和截止时间；只可手动接受一次302到HTTPS release-assets.githubusercontent.com的/github-production-release-asset/固定资产路径，拒绝其他跳转。不要输出CDN临时签名URL。网络失败时保留失败状态，不关闭TLS验证、不执行未核对文件。

发行公钥SHA-256：efeca16c87df054791e890690c21c84c4253ac878ccd53f8fb452483e64ef9b3。ZIP的Ed25519签名与固定描述摘要一并验证；这不是Windows Authenticode。

## 本地核对并安装

以下命令从目标项目目录执行。将$vbDownloads替换为刚才下载三项资产的专用目录。安装器无需Go/Node；宿主模式无需在Voribot另填API Key。

```powershell
$ErrorActionPreference = 'Stop'
$vbProject = (Get-Location).Path
$vbDownloads = '替换为三项下载文件所在的绝对目录'
function Assert-VoribotAsset([string]$Name, [string]$SHA256, [long]$MaximumBytes, [long]$ExactBytes=0) {
    $path = Join-Path $vbDownloads $Name
    $stream = [IO.File]::OpenRead($path)
    $sha = [Security.Cryptography.SHA256]::Create()
    try {
        if ($stream.Length -lt 1 -or $stream.Length -gt $MaximumBytes -or ($ExactBytes -gt 0 -and $stream.Length -ne $ExactBytes)) { throw 'Asset size differs' }
        $digest = [BitConverter]::ToString($sha.ComputeHash($stream)).Replace('-', '').ToLowerInvariant()
        if ($digest -cne $SHA256) { throw 'Asset digest differs; no execution' }
    } finally { $sha.Dispose(); $stream.Dispose() }
}
Assert-VoribotAsset 'voribot-bootstrap-0.0.9-dev.1-windows-amd64.exe' 'b00f932b10b68a2f3fb6ff1beb4a6faef1d49b54937c4e75d23b17ccb857ed4e' 14933504 14933504
Assert-VoribotAsset 'bootstrap.json' 'b6b62da15ea5b43ae2be0094a93dd3cc52cd02737b21dbe08fca0213b4e60740' 32768
Assert-VoribotAsset 'Voribot-0.0.9-dev.1-windows-amd64-61fe02c263e4.zip' '70d745abd9bfca0d1bd6e85169095d75c9f574ed069d570a05819a0a81a84688' 12458195 12458195
$vbExe = Join-Path $vbDownloads 'voribot-bootstrap-0.0.9-dev.1-windows-amd64.exe'
$vbDescriptor = Join-Path $vbDownloads 'bootstrap.json'
$vbPackage = Join-Path $vbDownloads 'Voribot-0.0.9-dev.1-windows-amd64-61fe02c263e4.zip'
& $vbExe --descriptor $vbDescriptor --descriptor-sha256 'b6b62da15ea5b43ae2be0094a93dd3cc52cd02737b21dbe08fca0213b4e60740' --package $vbPackage --project $vbProject --host codex --dry-run
if ($LASTEXITCODE -ne 0) { throw 'Installation preview failed' }
& $vbExe --descriptor $vbDescriptor --descriptor-sha256 'b6b62da15ea5b43ae2be0094a93dd3cc52cd02737b21dbe08fca0213b4e60740' --package $vbPackage --project $vbProject --host codex
if ($LASTEXITCODE -ne 0) { throw 'Installation failed' }
```

可显式追加--install-root指定托管安装目录；默认使用当前用户LocalAppData下的Voribot。安装器不修改PATH，不关闭宿主审批或项目信任。仅安装/独立九工具探针成功，仍需重载宿主MCP并实际核对project_id；工具尚未出现时不能报告已接入。正式索引提交须遵循宿主审批，不能用CLI或面板替代审批。

本公开版为预览：个人非商业研究免费，商业使用须另获GuoShilei书面授权，以包内许可及第三方条款为准。分片存储属于尚未公开发布的0.0.10开发版；本预览不承诺任意8000万行业务项目的完整认知，也不宣称R1或整体功能等价完成。
