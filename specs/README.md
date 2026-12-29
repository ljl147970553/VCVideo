# VCVideo 规格目录

`specs/baseline/` 是初始基线，写入后不再改内容。后续实现和评审都以该基线为对照。

基线包含：

- `specs/baseline/requirements.md`：一期需求规格
- `specs/baseline/technical.md`：一期技术规格
- `specs/baseline/architecture.md`：已确认的总体架构

以后每次迭代新增一个目录：

```
specs/iterations/<id>-<name>/
  requirements.md
  technical.md
```

迭代规格必须引用 `specs/baseline/`，只写相对基线的增量和变更。不要改写基线文件。未建立迭代目录之前，实现范围就是基线本身。

当前迭代：

- `specs/iterations/001-agent-design/`：编排 Agent 的职责、校验归属、从输入到导出的流程，以及模块交互。需求增量见 `requirements.md`，技术增量见 `technical.md`。
