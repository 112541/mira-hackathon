---
name: your-skill-name
description: 用一两句话说明这个 Skill 做什么、产出什么（文件格式、结果），以及什么时候应该使用它（用户会怎么说、会提供什么文件、会提到哪些关键词）。建议再写一句不适用的场景。
license: MIT
metadata:
  author: your-github-username
  version: "1.0.0"
---

# Skill 标题

## 概述

用 1–3 句话说明这个 Skill 解决什么问题。

## 何时使用

- 场景 1
- 场景 2

## 何时不使用

- 容易混淆的相邻场景，以及应该改用什么

## 输入

| 参数 | 是否必需 | 说明 | 默认值 |
|------|----------|------|--------|
| 输入文件 | 是 | 支持的格式，如 `.csv`、`.xlsx` | — |
| 某个参数 | 否 | 参数含义 | `xxx` |

缺少必需输入时，先向用户索要，不要自行猜测。

## 工作流程

1. 安装依赖（首次使用时）：
   ```bash
   pip install -r <SKILL_DIR>/requirements.txt
   ```
2. 检查输入：……
3. 运行主脚本：
   ```bash
   python <SKILL_DIR>/scripts/main.py --input data.csv --output result.csv
   ```
4. 检查输出：……
5. 向用户汇报：说明产出了哪些文件，以及关键结论。

需要某类细节时，读取 `references/xxx.md`。

## 输出

- `result.csv`：……
- `figure.png`：……

## 示例

**用户请求：** 「……」

**执行：**
```bash
python <SKILL_DIR>/scripts/main.py --input example.csv --output result.csv
```

**结果：** ……

## 注意事项与已知限制

- 常见错误 A：原因与处理方法
- 适用范围或精度限制
