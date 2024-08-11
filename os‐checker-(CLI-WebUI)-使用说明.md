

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
