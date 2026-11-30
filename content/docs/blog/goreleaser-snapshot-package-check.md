---
title: "用 GoReleaser 快照检查跨平台打包"
slug: "goreleaser-snapshot-package-check"
weight: 14
type: docs
aliases:
  - "/s/c9rx/"
shortlink: "c9rx"
---

# 用 GoReleaser 快照检查跨平台打包

打包 Go 程序时，配置能解析不等于归档文件就是自己想交付的东西。本文用一个临时的命令行示例，分别检查配置、生成 Linux 和 Windows 的快照包，再核对校验和并运行 Windows 程序。示例不发布正式版本。

本例在 Windows、Go 1.25.1、GoReleaser 2.20.3 上验证；Linux 包已生成并核对摘要，但没有在 Linux 上运行。不同版本的默认产物名称可能不同，以实际输出为准。

## 一、创建一次性示例

在新的空目录中操作。下文的 `--clean` 会清理 GoReleaser 的输出目录；不要在存有其他数据的目录中照搬。

```sh
mkdir catalog-demo
cd catalog-demo
go mod init example.com/catalog-demo
```

新建 `main.go`：

```go
package main

import (
    "fmt"
    "os"
    "strings"
)

func main() {
    items := []string{"Python basics", "Creative practice", "Data analysis"}
    query := ""
    if len(os.Args) > 1 {
        query = strings.ToLower(os.Args[1])
    }
    for _, item := range items {
        if strings.Contains(strings.ToLower(item), query) {
            fmt.Println(item)
        }
    }
}
```

新建 `.goreleaser.yaml`：

```yaml
version: 2
project_name: catalog-demo
builds:
  - id: catalog-demo
    binary: catalog-demo
    goos: [linux, windows]
    goarch: [amd64]
archives:
  - formats: [tar.gz]
    format_overrides:
      - goos: windows
        formats: [zip]
checksum:
  name_template: checksums.txt
```

这里只构建 amd64：Linux 使用 tar.gz，Windows 使用 zip。没有为示例配置上传、通知或签名。

## 二、先检查配置，再生成快照

GoReleaser 需要 Git 仓库信息。本地一次性示例可以初始化仓库并提交，再添加占位远端。占位地址只用于满足示例配置，不是可访问的发布目标。

```sh
git init
git add go.mod main.go .goreleaser.yaml
git -c user.name=Demo -c user.email=demo@example.invalid commit -m "demo"
git remote add origin https://example.invalid/owner/catalog-demo.git
goreleaser check
goreleaser release --snapshot --clean
```

本次验证中，未配置远端时 `goreleaser check` 报 `no remote configured to list refs`；加占位远端后检查通过。快照命令完成后，`dist/` 中有两个平台归档及 `checksums.txt`。终端显示跳过 `announce`、`publish` 和 `validate`，因此这次操作不证明正式发布、远端权限或完整发布校验可用。

## 三、核对摘要与运行结果

在示例目录新建 `verify.py`，用 Python 逐项核对生成的清单：

```python
from hashlib import sha256
from pathlib import Path

root = Path("dist")
for line in (root / "checksums.txt").read_text(encoding="utf-8").splitlines():
    expected, filename = line.split(maxsplit=1)
    actual = sha256((root / filename).read_bytes()).hexdigest()
    if actual != expected:
        raise SystemExit(f"checksum mismatch: {filename}")
    print(f"OK: {filename}")
```

```sh
python verify.py
```

本次 Linux 和 Windows 两个归档都匹配清单。将 Windows zip 解压到临时目录后运行 `catalog-demo.exe python`，输出 `Python basics`。另取一份 zip 副本并改动一个字节，再与原清单比对，结果不匹配；原归档未改动。

校验和只能证明文件与手里这份清单一致，不能单独证明发布者身份：如果清单和归档被一起替换，核对仍可能通过。正式发布需要从可信渠道取得清单，并按项目要求验证签名或来源。

## 四、上线前还要做什么

- 在目标系统上运行归档里的程序；本例只实际运行了 Windows 包。
- 检查目标架构、归档内容、文件名和可执行权限是否符合发布要求。
- 在真实仓库和正式环境中，分别验证令牌权限、发布平台配置与签名；不要把占位远端当成发布地址。
- 快照输出与正式发行版本不同；只有真实发布成功，才能称为已经发布。

作者说明：本文示例为独立临时项目，与 [资料星球](https://resources.packscena.com/) 的生产实现无关；资料星球是作者运营的中文学习与创作资料目录。文章由 AI 协助整理，示例按上述环境实际运行。
