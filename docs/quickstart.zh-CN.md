# 在鸿蒙应用中接入 Tailscale 内核

[返回中文首页](../README.zh-CN.md) · [Build](build.md) · [Integration](integration.md) · [接口参考](api.md)

先确定目标。要验证 Go 逻辑，使用 Linux 和官方 Go。要生成鸿蒙 arm64 动态库，使用 Windows 和锁定的 OpenHarmony Go 工具链。两个流程都从[内核仓库根目录](../README.zh-CN.md#本地检查)开始。

## 与 MeshArc 的区别

| 项目 | 这个仓库 | [MeshArc 2.3.0](https://github.com/flypigJ/MeshArc/tree/v2.3.0) |
| --- | --- | --- |
| 构建目标 | 供应用接入的动态库和头文件 | 含 ArkUI、VPN 扩展和自有桥接层的应用 |
| 依赖依据 | [source.json](../source.json) | [native/engine-lock.json](https://github.com/flypigJ/MeshArc/blob/v2.3.0/native/engine-lock.json) |
| C 接口 | [41 个](../include/tailscale_ohos.h) | [46 个](https://github.com/flypigJ/MeshArc/blob/v2.3.0/native/go_bridge/main.go) |

两者都使用 Tailscale 1.104.5。应用多出了 `TSBackendTrimMemory`、`TSBackendPeerSnapshot`、`TSBackendDNSConfig`、`TSBackendDNSRuntime` 和 `TSBackendPortForward`。要构建 MeshArc，请使用[应用仓库的构建步骤](https://github.com/flypigJ/MeshArc/blob/main/docs/development.md)。替换同名动态库会导致接口缺失。

## 准备依赖

需要 Git、Python 3.11 或更高版本，并能下载 Tailscale 源码和 Go 模块。以下命令中的 `python` 在 Linux 上通常为 `python3`。每条命令成功后再执行下一条。

```bash
python scripts/manage.py prepare
python scripts/manage.py verify
```

首次执行会把固定版本检出到 `.deps/tailscale`，依次应用两个补丁并检查文件摘要。依赖目录里的暂存改动属于预期结果。再次执行只会核对已有目录。遇到摘要不一致，先用 `git -C .deps/tailscale diff --stat HEAD` 查看差异，保留本地工作，必要时另外克隆一份干净的内核仓库。

## 在 Linux 上跑测试

在 Linux/amd64 上安装官方 Go 1.27.3，准备依赖后运行以下命令。

```bash
go version
python3 -m unittest discover -s tests -v
python3 scripts/manage.py test --go-root "$(go env GOROOT)"
```

在 `out/host-tests.json` 中查看执行状态、包名和包含子测试的统计。该流程关闭 CGO，覆盖生命周期、路由、状态备份与文件服务。C 入口、鸿蒙动态加载和真机流量需要单独验证。

## 在 Windows 上交叉编译

使用 Windows/amd64、PowerShell、官方 Go 1.27.3 和完整的 API 26 Release 版 native SDK。这里的 Release 指 SDK 类型。编译动态库无需应用签名。

1. 在内核仓库根目录准备同级的工具链仓库。如果已有专用副本，先保存改动，跳过克隆命令。
2. 从 `source.json` 读取指定提交，用独立安装的官方 Go 引导编译。若该提交已有可验证的编译器构建记录，可复用它。
3. 将 `$nativeSdk` 改为本机含 `oh-uni-package.json`、`llvm/bin` 和 `sysroot` 的目录，再构建内核。

```powershell
git clone https://github.com/flypigJ/go-ohos.git ../go-ohos
go version
$bootstrap = go env GOROOT
$pin = (Get-Content -Raw source.json | ConvertFrom-Json).toolchain_commit
git -C ../go-ohos checkout --detach $pin
python ../go-ohos/ohos/scripts/manage.py verify
python ../go-ohos/ohos/scripts/manage.py bootstrap --bootstrap $bootstrap

$goRoot = (Resolve-Path ../go-ohos).Path
$nativeSdk = 'C:/Program Files/Huawei/DevEco Studio/sdk/default/openharmony/native'
python scripts/manage.py build --go-root $goRoot --sdk $nativeSdk
Get-Content -Raw out/arm64-v8a/build.json
Get-FileHash -Algorithm SHA256 out/arm64-v8a/libtailscale_go.so
```

在 `out/arm64-v8a/` 中保留同一次构建的 `libtailscale_go.so`、`libtailscale_go.h`、`smoke` 与 `build.json`。确认 `status` 为 `passed`、`c_exports` 为 41，动态库摘要与 `library_sha256` 一致。若打包时剥离了符号，另行核对包内库与剥离后的文件。

## 接入应用

1. 先用 [C 示例](../examples/smoke.c)理解加载和释放，再用自己的开发应用运行 [Debug HAP 探针](../examples/hap-probe/README.md)。每个进程只加载一个 Go 运行时。
2. 让一个进程独占节点状态。在工作线程调用 `TSBackendStart`，传入应用私有目录、设备信息和控制服务器地址。读取 `TSBackendStatus`，已有有效会话就继续。只有用户选择网页登录时才请求 `TSBackendAuthURL`。
3. 等后端进入 `Running` 后读取 `TSBackendVPNConfig`。先判断 `FAILED`，再按竖线拆分 IPv4、可为空的 IPv6 和路由列表。出口路由未就绪时留在等待或错误状态，避免使用占位地址创建 VPN。
4. 应用申请系统 VPN 授权，配置路由与 DNS，并确保控制连接和中继流量不会绕回隧道。将有效文件描述符交给 `TSBackendRestartWithTun`。内核复制描述符，原始描述符仍归应用管理。
5. 用已获授权的节点验证实际服务、域名解析、子网和出口路由。断开时调用 `TSBackendStop` 并回收系统 VPN。只有用户明确退出账号时才调用 `TSBackendLogout`。

每个返回的非空 `char *` 都要复制内容，再调用一次 `TSFreeString`。错误和空字符串也要释放。不要在界面线程执行阻塞操作，也不要卸载仍在运行的 Go 库。

## 遇到问题时

| 现象 | 先检查 |
| --- | --- |
| 工具链身份不匹配 | 对照 `toolchain_commit`，确认 `--go-root` 指向已引导的移植仓库 |
| 加载失败或缺少符号 | 核对 CPU 架构、打包后的库名、依赖和同批头文件，参考[加载错误码](integration.md#loader-results) |
| 登录一直等待 | 区分浏览器授权、设备待批准和后端尚未就绪，避免循环触发交互登录 |
| 状态文件被占用或备份校验失败 | 先停止并发实例，保留私有状态、备份与标记，按[恢复说明](integration.md#state-migration-and-recovery)处理 |
| 显示已连接但服务不可达 | 分开检查真实 IP 访问、域名解析、系统路由、访问策略和服务端监听 |

[验证记录](validation.md)按环境区分主机测试、交叉编译和设备加载。反馈时附上仓库提交、SDK 和系统版本、失败步骤及脱敏错误。请保留密钥、登录地址、节点状态和签名文件的私密性。[安全报告](../SECURITY.md)
