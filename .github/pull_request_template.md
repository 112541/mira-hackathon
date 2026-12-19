<!-- PR 标题格式：[新增] <GitHub 用户名>/<skill-name>，或 [更新] <GitHub 用户名>/<skill-name> -->

## Skill 信息

- Skill 路径：`skills/<GitHub 112541>/<skill-paper-adjusted.skill>/`
- 一句话介绍：臭改论文格式的
- 队伍名称（团队参赛填写）：哦不队

## 测试情况

<!-- 说明你用什么任务测试过、Agent 是否主动选中了这个 Skill、结果是否符合预期 -->
用很多作业小论文文档，都改成了正常格式
## 提交前自查清单

详细说明见 README 第 9 节。

**结构与命名**
- [是的】 Skill 位于 `skills/<我的 GitHub 用户名>/<skill-name>/`
- [是的 ] 文件夹名与 `name` 完全一致，符合命名规则
- [是的 ] `SKILL.md` 位于 Skill 根目录

**SKILL.md**
- [是的 ] frontmatter 是合法 YAML，第一行是 `---`
- [是的 ] 已填写 `name`、`description`、`license`、`metadata.author`、`metadata.version`
- [是的 ] `description` 写清了「做什么」和「什么时候用」，不超过 1024 个字符
- [是的 ] 正文不超过 500 行，包含工作流程和至少一个完整示例
- [是的 ] 文中引用的文件路径都真实存在

**脚本与文件**
- [是的 ] 脚本可以在全新环境中按 `SKILL.md` 的步骤跑通
- 是[ ] Python 依赖已写入 `requirements.txt`
- [ 是] 没有本机绝对路径，没有交互式输入
- [是 ] 所有文件 ≤ 1 MB，Skill 总大小 ≤ 40 MB
- [是 ] 没有编译产物、隐藏文件、`__pycache__/`、运行输出

**安全与合规**
- [是 ] 不包含任何密钥、密码、Token
- [ 是] 外部网络访问已在 `SKILL.md` 中声明
- 是[ ] 第三方代码和数据已注明出处，许可证允许再分发
- [是 ] 本 PR 只改动了我自己目录下的文件
