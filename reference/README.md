# 参考实现索引

## 1. implicit-layer（内隐层，独立仓）

- 位置（本地）：`projects/implicit-layer`
- 内容：宿主无关的内隐旁路骨架 + 离线 demo + 自检 + fork 指南
- 快速验证：

```bash
cd implicit-layer
python -m implicit_layer --self-test   # 33 项
python demo/run_demo.py                # 全链路 demo（合成数据）
```

- 适配契约（宿主侧需要提供）：
  - 体验事件源（见 `../schemas/experience_event.schema.json`）；
  - 经验库写入接口（`self_knowledge` schema）；
  - 提案审批存储（`narrative_proposal` schema）；
  - 人格文件读取（叙事档案）。

## 2. 本仓不打包的内容

- 宿主特定插件代码（注入钩子、消息网关）——各宿主差异大，不值得通用化；
- 真实人格正文、聊天记录、运行时数据——属于使用方，不进入本仓；
- 完整的记忆检索/向量库实现——先用轻量方案，规模需要时再接。

## 3. 建议的移植顺序

1. 先接「体验流 → 经验库」的巩固链（纯离线，风险最低）；
2. 再接「每轮注入」的检索链（需要宿主钩子）；
3. 最后接「提案 → 审批 → 版本」的叙事链（需要版本存储与人工审批界面）；
4. 内隐层作为可选模块挂上（只在经验链稳定后）。

## 4. 从其他实现抄什么

| 你要的能力 | 直接借的实现 | 留下接口 |
|---|---|---|
| 人格版本/回滚 | 不可变 revision + current 指针 + CAS | 所有者 API |
| 提案审批 | 只追加一行 + 白名单 + quote 逐字 | `narrative_proposal.schema.json` |
| 失败关闭 | 错误计数 + 状态页 + 拒绝写入 | — |
| 锚点注入 | `k:` 段落标记 + 按消费端分配预算 | 叙事文本格式 |
