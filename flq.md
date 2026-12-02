# flq.md — 本地运行与 server 配置

本 fork（`D:\GitCodes\flq-py-xiaozhi`）在 Windows 上的日常运行方式，以及如何把客户端指向本地/远程 xiaozhi server。

> 首次调通过程中修过的问题见 [`notes/首次调通记录.md`](notes/首次调通记录.md)。

## 1. 环境

- Windows 10/11，Python 3.10（项目自带 `.venv`）
- 依赖管理使用 uv：

```powershell
cd D:\GitCodes\flq-py-xiaozhi
uv sync                # CLI 模式（够用）
uv sync --extra gui    # 需要图形界面时
uv sync --extra tui    # 需要全屏 TUI 时
```

## 2. 无麦克风：纯文字 + server

不接麦克风时，音频插件初始化会失败，默认视为关键插件失败并让进程退出（exit 1）。
设置 `XIAOZHI_DISABLE_AUDIO=1` 可完全跳过音频插件，在 CLI 里直接打字发给 server。

PowerShell：

```powershell
cd D:\GitCodes\flq-py-xiaozhi
$env:XIAOZHI_DISABLE_AUDIO=1
uv run python main.py --mode cli
```

cmd.exe：

```bat
cd /d D:\GitCodes\flq-py-xiaozhi
set XIAOZHI_DISABLE_AUDIO=1
uv run python main.py --mode cli
```

启动后底部是 `输入:` 提示：

- 直接输入文字回车 → 文本发给 server（首次发送时会自动建立 WebSocket）
- `r`：开始/停止对话（依赖音频，纯文字模式可忽略）
- `x`：打断
- `q`：退出
- `h`：帮助

相关环境变量：

| 变量                       | 作用                                            |
| -------------------------- | ----------------------------------------------- |
| `XIAOZHI_DISABLE_AUDIO=1`  | 完全跳过音频插件；没有麦克风/扬声器时用这个     |
| `XIAOZHI_DEGRADED_AUDIO=1` | 仍尝试初始化音频；失败后降级继续（UI/设置可用） |
| 都不设（默认）             | 音频初始化失败 → 退出 1                         |

## 3. 启动本地 server

客户端启动时必须能访问 OTA 接口（10 秒超时，失败即 exit 1），所以先起 server。

本机 server 仓库：`D:\GitCodes\flq-xiaozhi-esp32-server\main\xiaozhi-server`

```powershell
conda activate xiaozhi-server
cd D:\GitCodes\flq-xiaozhi-esp32-server\main\xiaozhi-server
python app.py
```

端口（`config.yaml`）：

- `server.port: 8000` — WebSocket
- `server.http_port: 8003` — HTTP / OTA

验证 OTA：

```powershell
curl.exe -X POST http://127.0.0.1:8003/xiaozhi/ota/
```

返回 200 JSON，其中 `websocket.url` 就是客户端会使用的 WS 地址。

### server 地址 / 网卡

- `config.yaml` 里 `server.websocket` 默认是占位符：server 会自动用本机 LAN IP 生成 `ws://<ip>:8000/xiaozhi/v1/`，并写进 OTA 响应。
- 本机有多网卡、Docker 或公网部署时，自动生成可能不对，直接把 `server.websocket` 改成客户端能访问的地址。
- 推荐用 `data/.config.yaml` 覆盖 `config.yaml`（server 会优先读它，见 server 配置顶部注释），避免污染仓库配置。
- 本地开发默认 `server.auth.enabled: false`，不校验 token；客户端侧 OTA 没返回 token 时会写成 `test-token`。

## 4. 配置客户端 server 地址

配置文件（Windows）：

```
%LOCALAPPDATA%\py-xiaozhi\py-xiaozhi\config\config.json
```

本机实际路径：

```
C:\Users\USTC\AppData\Local\py-xiaozhi\py-xiaozhi\config\config.json
```

需要关注的字段都在 `SYSTEM_OPTIONS.NETWORK`：

| 字段                     | 示例（本机 server）                  | 说明                                       |
| ------------------------ | ------------------------------------ | ------------------------------------------ |
| `OTA_VERSION_URL`        | `http://127.0.0.1:8003/xiaozhi/ota/` | 启动时必读；必须是可达地址                 |
| `WEBSOCKET_URL`          | `ws://<server-ip>:8000/xiaozhi/v1/`  | 实际连接的 WS；每次启动会被 OTA 返回值覆盖 |
| `WEBSOCKET_ACCESS_TOKEN` | `test-token`                         | server 开启认证时填真实 token              |

```json
{
  "SYSTEM_OPTIONS": {
    "NETWORK": {
      "OTA_VERSION_URL": "http://127.0.0.1:8003/xiaozhi/ota/",
      "WEBSOCKET_URL": "ws://127.0.0.1:8000/xiaozhi/v1/",
      "WEBSOCKET_ACCESS_TOKEN": "test-token"
    }
  }
}
```

改法二选一：

1. GUI/TUI 设置页 → 系统选项/网络，修改 `OTA URL`、`WebSocket 服务地址`、Token。
2. 直接编辑 `config.json`（改前先备份为 `config.json.bak`），保存后重启应用。

要点：

- **OTA URL 决定一切**：启动时先请求它，10 秒内失败 → `设备激活失败` → 进程 exit 1（CLI 模式控制台看不到报错，要查日志）。
- `WEBSOCKET_URL` 一般不用手改，OTA 响应里的 `websocket.url` 会自动覆盖它；只有 server 返回错地址（多网卡/Docker）时才需要在 server 侧改 `server.websocket`。
- 换 server 机器 / 换 IP：只改客户端 `OTA_VERSION_URL` 的 host 为那台服务器 IP（端口默认 8003），WS 地址会由 OTA 自动更新。
- 只想临时绕过激活：`uv run python main.py --mode cli --skip-activation`，但此时 `WEBSOCKET_URL` 必须是可用的。

## 5. 日志与常见启动失败

日志目录：

```
%LOCALAPPDATA%\py-xiaozhi\py-xiaozhi\logs\app.log
%LOCALAPPDATA%\py-xiaozhi\py-xiaozhi\logs\error.log
```

CLI/TUI 模式禁用了控制台日志（由界面接管），启动异常以文件日志为准。

- **启动约 10 秒后 exit 1，控制台无 traceback**：OTA 不可达（最常见）。查 `app.log` 里的 `系统初始化失败` / `OTA`，并 `curl` 一下 OTA URL。
- **`sounddevice.PortAudioError: ... WdmSyncIoctl ... GLE = 0x48F`**：没有可用麦克风，或蓝牙设备在 Windows 里是失效/未连接的 AudioEndpoint。纯文字用 `XIAOZHI_DISABLE_AUDIO=1`；接麦克风后则检查 Windows 声音设置。
- **蓝牙耳机 TTS 没声音 / Output 列表没有蓝牙设备**：见 `notes/首次调通记录.md` 第 4 节，已记录配置绕行方式。
- **改完配置不生效**：确认改的是 `%LOCALAPPDATA%` 下的用户配置，不是仓库里的示例；改完重启进程。

## flq

配置在C:\Users\USTC\AppData\Local\py-xiaozhi\py-xiaozhi\config\config.json

1. 如果出现连接官方的设备激活码，则需要把ota和ws地址改成本地xiaozhi-server提供的地址。
2. 如果audio不播放，不要走gui的参数设置，没用。直接改json配置，把输入设备复制到输出设备即可。
