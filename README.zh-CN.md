# Tailscale OHOS core

[English](README.md) · [构建与接入](docs/quickstart.zh-CN.md) · [C 接口](docs/api.md) · [验证记录](docs/validation.md) · [上游维护](docs/maintenance.md)

[![Linux 主机检查](https://github.com/flypigJ/tailscale-ohos-core/actions/workflows/core.yml/badge.svg?branch=main)](https://github.com/flypigJ/tailscale-ohos-core/actions/workflows/core.yml)

这个仓库面向在鸿蒙应用中集成 Tailscale 的开发者。它把 Go 桥接层编译为 **arm64 动态库 `libtailscale_go.so`**，通过 [41 个 C 接口](include/tailscale_ohos.h)提供登录、节点查询、路由偏好、文件传输和连接诊断。应用负责申请 VPN 授权、创建系统隧道、配置路由与 DNS，并管理后台生命周期。

**想安装客户端？** 请看 [MeshArc 中文首页](https://github.com/flypigJ/MeshArc/blob/main/README.zh-CN.md)。[MeshArc 2.3.0](https://github.com/flypigJ/MeshArc/tree/v2.3.0) 自带的桥接层导出 46 个接口，直接换用这里的开发者预览库会缺少 5 个符号。[查看接口差异](docs/quickstart.zh-CN.md#与-mesharc-的区别)

## 按任务开始

| 要做什么 | 从哪里开始 | 能验证什么 |
| --- | --- | --- |
| 检查源码 | [本地检查](#本地检查) | 脚本测试、文档链接、接口清单 |
| 运行主机测试 | [Linux 测试](docs/quickstart.zh-CN.md#在-linux-上跑测试) | 关闭 CGO 后的 Go 桥接逻辑 |
| 编译动态库 | [Windows 构建](docs/quickstart.zh-CN.md#在-windows-上交叉编译) | 生成动态库、头文件、加载示例和构建记录 |
| 在设备加载 | [Debug HAP 示例](examples/hap-probe/README.md) | 进程冷启动、符号解析、回调和引擎初始化 |
| 接入系统 VPN | [接入步骤](docs/quickstart.zh-CN.md#接入应用) | 明确登录、隧道交接、流量验证和断开的次序 |

## 本地检查

安装 Git 和 Python 3.11 或更高版本。在准备存放代码的目录运行以下命令。如果系统使用 `python3`，请替换命令中的 `python`。

```bash
git clone https://github.com/flypigJ/tailscale-ohos-core.git
cd tailscale-ohos-core
python scripts/check_docs.py
python scripts/check_api.py
python -m unittest discover -s tests -v
```

这一步无需安装华为 SDK。继续[准备依赖](docs/quickstart.zh-CN.md#准备依赖)时需要联网。

## 当前版本与验证范围

- [source.json](source.json) 固定 Tailscale **v1.104.5**、[平台补丁](patches/platform.patch)、[节点信息尚未就绪时的路由补丁](patches/cold-peer.patch)及对应文件摘要。
- 目标是 **HarmonyOS API 26 / arm64**。[OpenHarmony Go 工具链](https://github.com/flypigJ/go-ohos/tree/9f8bcc797b210e67c32e538df4af4293cf420d0e) 标识为 `go1.27.3-ohos-devel`。桥接代码是 `package main`，应用通过 C 接口调用动态库。
- 2026-11-05，签名 Debug HAP 在三个冷启动进程中加载了内核，完成 1,200 次跨线程回调，并检查了 41 个导出和引擎初始化。[真机记录](docs/validation.md)列出了当时的包和库摘要。集成到自己的应用后，还要验证 VPN 流量、DNS、状态迁移和后台恢复。

## 维护与许可

[上游监测](docs/maintenance.md)每天检查正式版本和主线变化。更新锁定版本前需要审查补丁并重新验证。[参与贡献](CONTRIBUTING.md) · [反馈问题](https://github.com/flypigJ/tailscale-ohos-core/issues/new/choose) · [报告敏感问题](SECURITY.md)

本项目由社区独立维护，与 Tailscale 和华为无隶属关系。flypigJ（flypigJ）独立拥有的原创部分采用 [MITNC-1.0](LICENSE)。其他贡献者已有的 [BSD-3-Clause](LICENSE-BSD-3-Clause) 授权继续有效。依赖保留各自的[许可和来源声明](NOTICE.md)。仓库不分发商业 SDK、签名凭据或授权文件。
