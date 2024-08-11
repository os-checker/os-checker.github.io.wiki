## os-checker 是什么？

**os-checker 旨在集成众多 Rust 代码检查工具，自动运行它们，最终报告并展示这些工具的检查结果和统计数据。**

os-checker 由以下四个部分组成：

<img src="https://github.com/user-attachments/assets/b0a02af6-e602-4fc2-9cdf-37c7ec01c41b" height="180px">

其中，[os-checker CLI](https://github.com/os-checker/os-checker) 只需要读取一个 yaml 配置文件，然后做以下事情：
* 从 github 上拉取该配置文件中罗列的仓库
* 运行该配置文件指定的检查工具，比如
  * `all` 表示以默认方式运行所有检查工具
  * `fmt` 表示运行 `cargo fmt` 来检查是否含有未格式化的代码
  * `clippy` 表示运行 `cargo clippy` 来检查代码是否含有编译错误、是否编写地道的 Rust 代码
  * 以及其他静态代码检查工具（尚在开发中）
* 输出检查结果：目前主要面向 WebUI 来提供 JSON 数据

## 如何使用/我应该做什么？

**对于使用者来说，你只需要改动本仓库的 [repos.yaml](https://github.com/os-checker/os-checker.github.io/blob/main/repos.yaml) 文件，然后等待 CI 检查完，最后前往 [os-checker.github.io](https://os-checker.github.io/) 网页查看检查结果。**

## 如何添加配置？

示例：

```yaml
# 描述你的 github 用户名和仓库（可以从浏览器网址栏截取最后两部分）
arceos-org/arceos:
  all: true

rel4team/sel4_cspace:
  all: true
  # 不使用 all 所指定默认的 clippy 运行方式：比如你的代码只针对 riscv64 平台
  clippy: cargo clippy --target riscv64gc-unknown-none-elf --no-deps --message-format=json
```

你可以了解该配置文件的 [具体设计](https://github.com/os-checker/os-checker/issues/5)。

如果你的仓库比较奇特，需要特定的检查前提，不限于需要额外的 features/targets/cfg-flags/rustc-flags 等等编译条件，那么可以到 
[discussions](https://github.com/os-checker/os-checker.github.io/discussions) 和我进行讨论，以帮助你编写检查配置。
