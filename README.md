# Wrap4D Farm V16

面向 Windows 局域网的 Pointart Wrap4D 分布式任务调度运行包。项目采用 **Master / Worker** 架构：Master 负责工程队列、Worker 管理和任务分配，Worker 负责接收并执行计算批次。

> 本仓库用于保存部署说明和发布包，不是源代码仓库。完整程序请从 [Releases](https://github.com/anli1231381-del/Wrap4D-Farm/releases) 下载。

## 当前版本

| 项目 | 信息 |
| --- | --- |
| 发布版本 | V16 |
| 程序版本 | 16.0.0 |
| 目标平台 | Windows x64 |
| 随包运行时 | .NET 8.0.18 |
| 发布方式 | 自包含运行包，无需单独安装 .NET |
| 最新发布 | [Wrap4D Farm V16](https://github.com/anli1231381-del/Wrap4D-Farm/releases/tag/v16) |

## 主要功能

- Master 统一管理工程队列、Worker 在线状态、任务批次和执行顺序。
- Worker 自动发现 Master，并持续等待任务分配。
- 使用动态端口和局域网自动发现，无需固定 IP、固定端口或路由器端口映射。
- 支持 Worker 版本、协议和 Session 代际查看，隔离旧 Session 回执。
- 支持监测目录后台扫描、Worker 备注、人工排序和界面布局调整。
- Worker Supervisor 负责异常退出、健康超时和退避重启处理。
- 支持 Worker 运行报告打包并上报 Master；上传成功前保留本地日志。

## 目录结构

下载并解压发布包后，主要目录如下：

```text
Pointart-Wrap4D-Farm-V16/
├─ Master/                         # 群控端，部署到 Master 电脑
│  ├─ Pointart.Wrap4D.Master.exe   # Master 启动程序
│  └─ Runtime/                     # Master 运行时和配套组件
├─ Worker/                         # 计算端，部署到每台计算电脑
│  ├─ Pointart.Wrap4D.Worker.exe   # Worker 启动程序
│  └─ Runtime/                     # Worker 运行时和配套组件
├─ 使用说明.txt
└─ SHA256SUMS.txt                  # 解压后逐文件校验清单
```

请完整复制 `Master` 或 `Worker` 目录，不要只复制单个 EXE，也不要移动或直接运行 `Runtime` 内的程序。

## 下载与完整性校验

下载 [Pointart-Wrap4D-Farm-V16.zip](https://github.com/anli1231381-del/Wrap4D-Farm/releases/download/v16/Pointart-Wrap4D-Farm-V16.zip)。

发布包 SHA-256：

```text
6E509D84A78AE579C29B6B6032436668F98108B57EF910318A43908964162480
```

PowerShell 校验命令：

```powershell
Get-FileHash -Algorithm SHA256 .\Pointart-Wrap4D-Farm-V16.zip
```

解压后还可以使用包内的 `SHA256SUMS.txt` 逐文件核对 Master、Worker 和 Runtime 内容。

## 快速开始

1. 从 Releases 下载 ZIP，并完整解压到本机磁盘。
2. 将整个 `Master` 目录复制到负责群控的局域网电脑。
3. 将整个 `Worker` 目录复制到每台计算电脑。
4. 先运行 `Master\Pointart.Wrap4D.Master.exe`。
5. 再运行各计算机上的 `Worker\Pointart.Wrap4D.Worker.exe`。
6. 首次启动如出现管理员或防火墙确认，请仅允许专用局域网访问。
7. 先使用一台 Worker 和 1–5 帧任务验证流程；稳定后再逐台增加 Worker。

## Master 使用要点

- 工程按队列顺序执行，运行中的工程属性不可修改。
- 每台 Worker 的每批帧数修改只影响后续批次。
- 配置监测目录后，Master 默认每 30 秒在后台扫描一次，并在工程加入、修改、恢复或手工刷新时按需扫描。
- Worker 在线模式下不会重复扫描共享目录。
- Worker 备注和人工顺序保存在 Master 数据库中，可通过按钮或拖拽调整顺序。
- “设置 → 查看 Worker 报告”会在后台读取报告 ZIP，避免界面线程直接扫描网络目录。

## Worker 使用要点

- 更新前先从托盘明确退出旧 Worker，再替换整个 Worker 目录。
- Worker 启动后默认在线并自动等待 Master 分配任务。
- 已有托盘实例时重复启动只会唤醒原窗口，不会创建第二个实例。
- 静默模式下 Wrap 不显示在前台属于正常行为；关闭静默模式后从后续批次生效。
- 强制停止会清理本 Worker 所属的 WrapServer 和受管 Wrap，随后继续接受调度。
- 在线模式的“监测目录最近完成”由 Master 统一扫描后下发；离线模式仍由本机扫描。

## 网络与配置注意事项

- Master 和 Worker 应位于可信的专用局域网。
- 默认启用自动发现和动态端口，不需要手工填写固定 IP 或配置公网映射。
- 同一发布包中的 Master 与 Worker 配置已配对，请勿混用其他版本的 `Runtime` 或 bootstrap 配置。
- bootstrap 配置包含部署配对信息，不应复制到公开仓库、聊天记录或其他无关环境。
- 不要单独替换 EXE、DLL 或 Runtime 文件；版本混用可能导致协议或 Session 不一致。

## 自动测试边界

本发布包的自动测试使用模拟 Worker，未在测试过程中启动、关闭或控制真实的 `Wrap.exe` / `WrapServer.exe`。正式部署前请按“单台 Worker、少量帧数”的方式完成现场验证。

## 发布记录

- [V16](https://github.com/anli1231381-del/Wrap4D-Farm/releases/tag/v16)：当前 Windows x64 自包含发布包。


