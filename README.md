# N2 公开数据零模型实测 · 千界花园（N 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-opendata-test/commits/main) · **千界花园 N2 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

回答「H2 的零模型判据对真实数据是否有效」——用公开数据（非合成）实测对齐精度。

---

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 公开数据零模型实测 |
| 所属体系 | 千界花园 N2 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 15 次提交 / 2026-12-11 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

**花园运营层**：[状态登记](https://github.com/YIMENGLAOSHI/garden-registry) · [证据链（已归档→registry）](https://github.com/YIMENGLAOSHI/garden-registry) · [自我审计（已归档→registry）](https://github.com/YIMENGLAOSHI/garden-registry) · [总索引](https://github.com/YIMENGLAOSHI/garden-index)

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `open_data_test.py`：无数据时输出 `waiting_for_data` 而不伪造结果 |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 工具冒烟（与 CI 一致；无数据时退出码 0，输出 waiting_for_data）
python3 tools/open_data_test.py
```

未在本机验证：无。
