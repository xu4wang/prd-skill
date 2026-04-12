# prd-skill

产品经理专用的 Claude Code skill,用于**生成**和**优化** PRD(产品需求文档)。

灵感来自 [spec-kit-cn](https://github.com/Linfee/spec-kit-cn) 的 `specify` 和 `clarify` 命令,但去除了 git 集成,专为产品经理的 PRD 写作工作流设计。

## 功能

- **生成模式**: 从一段自然语言功能描述生成一份结构化 PRD(用户故事 + 功能需求 + 可衡量成功标准 + 假设)
- **澄清模式**: 审阅已有 PRD,按 10 个维度扫描模糊点,一次一个问题地与你确认,答案直接写回 PRD
- **扩展模式**: 向已有 PRD 追加新功能,自动保持术语/编号/优先级一致,并维护变更日志

## 安装

在任意 Claude Code 项目中执行:

```
/plugin marketplace add xu4wang/prd-skill
/plugin install prd@prd-skill
```

- 第一条命令添加 marketplace(仓库根目录的 `.claude-plugin/marketplace.json` 会被识别为名为 `prd-skill` 的 marketplace)
- 第二条命令从该 marketplace 安装 `prd` 这个 plugin,语法 `<plugin>@<marketplace>`

安装后在对话中直接使用:

```
/prd 要做一个相册应用,用户可以按日期分组照片,支持拖拽排序
```

或对已有 PRD 进入澄清模式:

```
/prd ./prds/photo-albums.md
```

向已有 PRD 追加新功能(扩展模式):

```
/prd ./prds/photo-albums.md 新增分享功能,支持生成带过期时间的分享链接
```

## 模式判定

- 参数是**已存在的文件路径** + **新功能描述** → 扩展模式
- 参数**只**是已存在的文件路径 → 澄清模式
- 参数是**自然语言描述** → 生成模式

## 输出位置

生成模式默认写入 `./prds/<short-name>.md`。如果当前目录本身就叫 `prd`/`prds`/`docs/prd`,则直接写到当前目录。

## 特性

- 纯中文 PRD 输出
- 关注 **What / Why**,不涉及技术栈和实现细节
- 用户故事按 P1/P2/P3 优先级排序,每个故事可独立测试、独立交付价值
- 成功标准必须可衡量、技术无关
- 生成模式最多保留 3 个 `[NEEDS CLARIFICATION]` 标记,澄清模式最多问 5 个问题
- **不涉及任何 git 操作**

## License

MIT
