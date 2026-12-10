# odoo-graph CLI 参考

示例对应 1.9.2。执行前可用 `odoo-graph --version` 和子命令的 `--help` 核对所在环境。

## 导出与缓存

```bash
odoo-graph dump -c odoo.conf -d <db>
```

- `-d` 覆盖配置文件中的 `db_name`。源码根按 `--odoo-path`、`ODOO_PATH`、自动发现的顺序选择。自动发现依次检查 `.`、`./odoo`、`./odoo-17.0`、`../odoo`、`../odoo-17.0` 是否直接包含 `odoo-bin`，显式值无效会报错。
- 输出包括 `nodes.jsonl`、`edges.jsonl`、`edges_resolved.jsonl`、`summary.json` 和 `meta.json`。默认缓存是 `${XDG_CACHE_HOME:-$HOME/.cache}/odoo-graph/<db>/`。同名 DB 或多个 checkout 建议用不同的 `--out-dir`，避免覆盖。
- 查询按 `--out-dir`、`ODOO_GRAPH_OUT_DIR`、由 `--db` 或 `ODOO_GRAPH_DB` 推导的默认目录查找缓存。显式指定 `--db` 时仍应留意 `ODOO_GRAPH_OUT_DIR`。CLI 不负责判定快照是否过期。
- `dump` 的 DEBUG 日志会记录启动命令，可能含数据库凭据。分享诊断输出前要过滤命令和日志中的秘密值。

## 离线查询

示例使用 `--db` 定位默认缓存。独立快照或 fixture 用 `--out-dir`。

| 命令 | 主要用途 |
| --- | --- |
| `odoo-graph field <model.field> --db <db>` | 查上下游和字段机制。关注 `analysis.kind`、`declared_on_model`、`source_field`、`writable_reason`、`delegation_chain` 和 `shadowing`。 |
| `odoo-graph model <model> --db <db>` | 查模型结构、字段集合与模型级委托链。 |
| `odoo-graph module <module> --db <db>` | 查模块贡献的模型、字段和方法。 |
| `odoo-graph context <model> --db <db>` | 从单个模型发现相关模型，或传入多个已知模型查看组内关系。 |
| `odoo-graph impact <model.field> --db <db> --max-depth 2` | 查限定深度内的下游依赖。 |
| `odoo-graph path <model-or-model.field> <model.field> --db <db>` | 查两个已知端点间的路径。起点可以是模型或字段，终点必须是字段。可按 `--max-depth`、`--max-paths` 和 `--allow-kinds` 收窄。 |
| `odoo-graph overrides <model.method> --db <db>` | 查方法在有效 MRO 中的实现顺序。 |

- `field` 和 `overrides` 可分别传入同类目标，单次最多 50 项。两个及以上目标时返回 `field_batch` 或 `overrides_batch`，按 `targets[].status` 判断逐项结果。部分命中退出码为 0，全部未命中为 1。
- `context` 的 `result=partial` 也返回 0。根据 `selected_models`、`missing_models` 和建议判断哪些结论已得到支持。
- `path` 成功执行但未找到路径时返回 0，检查 `summary.found_paths` 及深度、边类型限制。端点无效或缺失时，根据错误及退出码处理。
- `-f json` 适合提取结构化结果。缺缓存或来源不匹配时，重新核对目标、目录和快照再决定是否刷新。

## Telemetry

普通查询可写入本地 telemetry，可用 `--no-telemetry` 关闭单次采集。仅在调查工具使用情况时运行 `odoo-graph telemetry report`，机器处理可用 `-f json`。可用 `ODOO_GRAPH_TELEMETRY_DB` 指定遥测数据库。
