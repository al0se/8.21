# Open WebUI：Codex 操作与分析记录

日期：2026-08-21  
工作目录：`D:\learn-agent\test`  
目标：克隆 `https://github.com/open-webui/open-webui` 并在本机运行。

## 环境检查

- 当前目录已有 `.git` 与 `ssh-push-test.txt`，为避免覆盖，仓库克隆到子目录 `open-webui`。
- Git 可用（`2.53.0.windows.2`）。
- Docker / Docker Compose 未安装。
- 可用 Python 为 Conda 提供的 3.12.7；Node.js 为 24.14.1。

检查命令：

```powershell
Get-ChildItem -Force
git --version
docker --version
docker compose version
py --version
python --version
node --version
npm.cmd --version
```

## 克隆与修复

首次使用：

```powershell
git clone https://github.com/open-webui/open-webui.git open-webui
```

传输中断后，工作树仅留下 `.git`，`HEAD` 指向无效的 `refs/heads/.invalid`。通过浅获取并重建 `main` 分支修复：

```powershell
git -C open-webui fetch --depth=1 origin main
git -C open-webui checkout -B main FETCH_HEAD
```

恢复后检出的提交为 `01f4282`（`Merge pull request #27590 from open-webui/dev`）。

## 安装与 Python 环境

由于无 Docker，使用项目 README 的 pip 运行方案。README 建议 Python 3.11，但本机没有该版本，故采用 3.12 并创建隔离环境：

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install open-webui
```

安装结果为 `open-webui 0.11.0`。

环境核验：

```text
prefix      = D:\learn-agent\test\open-webui\.venv
base_prefix = D:\ProgramFile-exp\anaconda3
open_webui  = D:\learn-agent\test\open-webui\.venv\Lib\site-packages\open_webui\__init__.py
```

结论：依赖实际安装在仓库自己的 `.venv` 中，且未使用 Conda 的 site-packages；`.venv` 的基础解释器是 Conda Python 3.12.7。

## 启动故障与诊断

后台启动命令：

```powershell
.\.venv\Scripts\open-webui.exe serve
```

日志写入 `D:\learn-agent\test\open-webui\open-webui.log`。

首次访问 `http://localhost:8080` 显示“拒绝连接”。诊断结果：进程存在但端口尚未监听；日志显示应用正在从 Hugging Face 下载默认 RAG 嵌入模型 `sentence-transformers/all-MiniLM-L6-v2`（30 个文件）。这不是进程崩溃，而是首次初始化尚未完成。

日志特征：

```text
Fetching 30 files:  23%|...
Fetching 30 files:  80%|...
```

## 最终验证

模型下载结束后执行：

```powershell
Get-NetTCPConnection -LocalPort 8080 -State Listen
Invoke-WebRequest -UseBasicParsing http://127.0.0.1:8080 -TimeoutSec 5
```

结果：服务监听 `0.0.0.0:8080`，HTTP 响应状态码为 `200`。访问地址为 <http://localhost:8080>。

## 相关路径

| 用途 | 路径 |
| --- | --- |
| 源码仓库 | `D:\learn-agent\test\open-webui` |
| 虚拟环境 | `D:\learn-agent\test\open-webui\.venv` |
| 运行日志 | `D:\learn-agent\test\open-webui\open-webui.log` |
| 本记录 | `D:\learn-agent\test\case\case01\codex-analysis-record.md` |

