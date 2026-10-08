# 开发、测试与发布

Go 内核与 Python 研究项目独立。常规贡献使用公开夹具和本地服务完成测试；校园网集成测试另外指定源地址与账号。

## Go 开发

使用 Go 1.26 或更新版本，在仓库根目录执行：

```text
go test ./...
go vet ./...
go build -trimpath -o njupt-net ./cmd/njupt-net
```

Windows 输出文件名使用 `njupt-net.exe`。生产代码使用 `golang.org/x/net/html` 解析实际表单，使用 `golang.org/x/sys/windows` 查询 Windows 网卡与地址；其余功能使用 Go 标准库。

业务文件包含自己的类型、请求、解析和状态确认。协议测试贴近对应源码，固定夹具保护真实契约与异常边界。新接口应先说明请求来源、必要参数、认证前提和返回语义，再加入实现。

CLI 的单次命令与 `session` 共用业务分发。会话测试检查单行 JSON 请求和响应、账号隔离、配置快照、门户实例复用、错误后的下一条请求、取消与全部管理会话清理。协议见 [连续命令会话](architecture.md#连续命令会话)。

网络测试分别核对只读连接复用与修改请求的新连接，确保具有修改效果的 GET 也保持每次调用单次提交。网卡绑定测试检查源 IPv4 的唯一启用网卡、连接后套接字的实际网卡索引，以及原生绑定失败的错误传播。Windows、Linux 与 macOS 分别使用 `IP_UNICAST_IF`、`SO_BINDTOIFINDEX` 与 `IP_BOUND_IF`；Linux 运行要求内核 5.7 或更新版本。

重定向测试核对普通读取对跳转的拒绝、GET 与 POST 的单次提交、业务声明的结果页导航和跳转后的读取传输。签名登录入口、退出链和页面修改分别覆盖允许的读取目标、返回初始动作、跨站跳转及管理会话过期。

业务操作所需的动态配置、鉴权、令牌和状态确认由对应包测试。门户登录覆盖直接提交、原生拒绝与 `ret_code` 保留、等待目标账号出现、持续错误身份的核验超时，以及未知结果的立即返回。下线测试覆盖提交前目标 session ID 已不存在、前置查询失败和接受后的状态观察。设备列表覆盖真实字符串在线标记到公开整数的转换及直接查询路径；MAC 解绑覆盖前提失败、明确拒绝、未知结果和接受后的分页确认。

运营商关系与消费保护的测试分别核对 POST 直接返回与 POST 跳转到独立 GET 结果页的流程。独立 GET 已取得当前业务字段时复用该响应，POST 返回的字段通过另一次 GET 核验。每项请求的必要性见 [原子动作与请求边界](../research/requests.md)。

## Python 离线研究

研究环境使用 Python 3.12 与 uv。进入 `research` 后创建独立环境：

```text
uv venv --python 3.12
uv sync --locked
uv run --locked python -m unittest discover -p "test_*.py" -v
```

提交公开说明和离线测试时，请使用合成数据并排除真实账号与采样记录。

新增协议先从页面、脚本和动态配置恢复请求，再以独立请求核对参数、认证前提、响应和状态变化。确认后将必要样本加入测试，再实现 Go 业务方法。前端路径目录、当前功能开关和服务端实测结果分别记录在协议文档中。

## Windows 示例离线测试

可选 Windows 示例使用 PowerShell 7。在仓库根目录运行：

```powershell
pwsh -NoProfile -File examples/windows/tests/test.ps1 -OutputDirectory <OUTPUT_DIRECTORY>
```

将 `<OUTPUT_DIRECTORY>` 替换为本次测试输出目录。离线测试使用模拟 CLI 会话，核对目标已在线、保留已有绑定、迁移唯一持有人绑定、直接绑定等状态分支，以及身份与绑定前提、绑定和下线的单次提交、失败后的阶段记录与会话清理。目标身份已在线但宽带需要迁移时，完成关系变更后读取门户确认身份与 MAC，实际离线时再认证；其他身份在线时按精确 Self 连接清退，并确认门户离线。门户原本离线时直接处理绑定和认证。新绑定的认证测试区分立即成功、明确未绑定后立即串行再次认证、其他拒绝和结果未知；登录成功后使用内核返回的已核对状态。示例脚本的参数与使用方法见 [Windows 示例](../examples/windows/README.md)。

## 校园网集成测试

默认测试不会访问校园服务。实网测试仅供获授权的维护环境使用。安装者和日常开发者可使用公开的离线测试。

## 持续集成

GitHub Actions 在 Windows、Linux、macOS 运行 Go 测试、vet 与 Python 离线测试，并在 Windows 运行 PowerShell 示例流程测试。工作流使用固定提交的官方 Actions，常规任务拥有仓库读取权限。校园网实测状态见 [p](p.md) 和 [zfw](zfw.md)。

## 发布

推送形如 `v4.0.0` 的标签触发发布工作流。工作流先运行同一套 CI，再构建六个目标：

| 系统 | 架构 | 归档 |
|---|---|---|
| Windows | amd64、arm64 | ZIP |
| Linux | amd64、arm64 | tar.gz |
| macOS | amd64、arm64 | tar.gz |

归档包含可执行文件、README、许可证与配置示例，并生成 `SHA256SUMS`。Windows ZIP 另含 `examples/windows/login.ps1` 与使用说明，测试文件保留在源码仓库。每个归档的可执行程序仍为对应平台的一个 `njupt-net`。发布工作流创建草稿 Release，维护者核对版本说明后发布。版本通过 `njupt-net version` 查询；发布构建将标签写入可执行文件。

## 仓库内容

`docs/` 保存 Markdown 协议说明。`examples/windows/` 保存可选 PowerShell 流程与离线测试。`research/` 保存可复用实验和必要自有样本；运行输出通过 `--output` 指定位置。公开样本说明来源或构造方式，优先使用表达协议契约的最小内容。账号配置、真实会话、个人账单与临时抓取留在使用者指定的本地位置。
