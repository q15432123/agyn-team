---
name: agyn-team
description: Agyn - Multi-Agent Team-Based Software Engineering System
metadata:
  openclaw:
    emoji: 🏢
    os: [linux, darwin]
    requires: {}
---

# Agyn Team - 多代理軟件工程團隊

基於論文 arXiv:2602.01465 的多代理系統。

## 團隊角色

| 角色 | 代號 | 功能 |
|------|------|------|
| **Coordinator** | 🧑‍💼 | 協調、分配任務、審批 |
| **Researcher** | 🔍 | 研究、分析問題 |
| **Implementer** | 💻 | 實作、寫代碼 |
| **Reviewer** | 👀 | 審查、代碼審計 |

## 工作流程

1. **Issue 分析** - Researcher 理解問題
2. **任務規範** - Coordinator 制定計劃
3. **實現** - Implementer 開發
4. **審查** - Reviewer 審計
5. **迭代** - 重複直到完成

## 使用方法

```
1. 啟動團隊
2. 提交 issue
3. 自動執行開發流程
4. PR 產出
```

## 安裝

```bash
npx skills add agyn-team
```

## 團隊配置

- 每個角色是獨立的代理
- 使用隔離的沙箱進行實驗
- 結構化溝通
- 遵循開發方法論
