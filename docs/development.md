# 开发、测试与发布

Go 内核与 Python 研究项目独立。常规贡献使用公开夹具和本地服务完成测试；校园网集成测试另外指定源地址与账号。

## Go 开发

使用 Go 1.26 或更新版本，在仓库根目录执行：

```text
go test ./...
go vet ./...
go build -trimpath -o njupt-net ./cmd/njupt-net
```

Windows 输出文件名使用 `njupt-net.exe`。生产代码直接依赖 `golang.org/x/net/html` 解析实际表单；其他网络与 CLI 功能使用 Go 标准库。

业务文件包含自己的类型、请求、解析和状态确认。协议测试贴近对应源码，固定夹具保护真实契约与异常边界。新接口应先说明请求来源、必要参数、认证前提和返回语义，再加入实现。

## Python 离线研究

研究环境使用 Python 3.12 与 uv。进入 `research` 后创建独立环境：

```text
uv venv --python 3.12
uv sync --locked
uv run --locked python -m unittest discover -p "test_*.py" -v
```

提交公开说明和离线测试时，请使用合成数据并排除真实账号与采样记录。

新增协议先从页面、脚本和动态配置恢复请求，再以独立请求核对参数、认证前提、响应和状态变化。确认后将必要样本加入测试，再实现 Go 业务方法。前端路径目录、当前功能开关和服务端实测结果分别记录在协议文档中。

## 校园网集成测试

默认测试不会访问校园服务。实网测试仅供获授权的维护环境使用。安装者和日常开发者可使用公开的离线测试。

## 持续集成

GitHub Actions 在 Windows、Linux、macOS 运行 Go 测试、vet 与 Python 离线测试。工作流使用固定提交的官方 Actions，常规任务拥有仓库读取权限。校园网实测状态见 [p](p.md) 和 [zfw](zfw.md)。

## 发布

推送形如 `v3.0.0` 的标签触发发布工作流。工作流先运行同一套 CI，再构建六个目标：

| 系统 | 架构 | 归档 |
|---|---|---|
| Windows | amd64、arm64 | ZIP |
| Linux | amd64、arm64 | tar.gz |
| macOS | amd64、arm64 | tar.gz |

归档包含可执行文件、README、许可证与配置示例，并生成 `SHA256SUMS`。发布工作流创建草稿 Release，维护者核对版本说明后发布。版本通过 `njupt-net version` 查询；发布构建将标签写入可执行文件。

## 仓库内容

`docs/` 保存 Markdown 协议说明。`research/` 保存可复用实验和必要自有样本；运行输出通过 `--output` 指定位置。公开样本说明来源或构造方式，优先使用表达协议契约的最小内容。账号配置、真实会话、个人账单与临时抓取留在使用者指定的本地位置。
