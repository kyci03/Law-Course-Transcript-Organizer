# Law-Course-Transcript-Organizer（法学课程录音稿整理 Skill）

> 将法学课程/讲座的录音稿整理为**极度详尽、知识点零遗漏**的结构化 Markdown 笔记。
> 核心目标不是"概括"，而是"还原"。

[![Skill](https://img.shields.io/badge/skill-law--transcript--organizer-blue)](SKILL.md)
[![Version](https://img.shields.io/badge/version-2.0-orange)](CHANGELOG.md)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## ✨ 功能特性

- **双场景支持**：有讲义+录音稿 / 仅录音稿，均有明确执行流程
- **零遗漏原则**：保留每个知识点、学理论证、案例、法条引用、课堂总结
- **结构化输出**：标题层级 + 内容类型标注（🎤 讲授 / 📌 案例 / 👤 学者观点 / 🌍 比较法 / 💡 课堂总结等）
- **完整性自检**：输出前强制 8 项检查清单
- **讲座特化**：支持评议环节、问答环节的专门整理

## 📁 仓库结构

```
Law-Course-Transcript-Organizer/
├── SKILL.md                  # 核心 skill 文件（指令本体）
├── README.md                 # 本文件
├── LICENSE                   # MIT 许可证
├── CHANGELOG.md              # 版本记录
├── CONTRIBUTING.md           # 贡献指南
├── .gitignore
├── docs/
│   ├── usage.md              # 详细使用说明
│   └── annotation-cheatsheet.md  # 标注符号速查表
└── examples/
    ├── input-transcript.md   # 示例输入（模拟录音稿 + 讲义）
    └── output-note.md        # 示例输出（整理后的完整笔记）
```

## 🚀 快速开始

### 方式一：作为 AI Skill 使用

将 `SKILL.md` 放入你使用的 AI 助手（如 Kimi、Claude 等支持 skill/自定义指令的工具）的 skill 目录，然后在对话中提供：

1. 课程录音稿（文字转录）
2. （可选）配套讲义 / PPT 文字版

AI 将按照 skill 定义的流程输出结构化笔记。

### 方式二：作为人工整理规范使用

即使没有 AI，你也可以把 `SKILL.md` 当作**人工整理录音稿的操作手册**使用——其中的流程、格式规范、自检清单同样适用于人工整理。

详细使用说明见 [docs/usage.md](docs/usage.md)。

## 📋 输出示例片段

```markdown
### （一）成立要件：当事人、标的、意思表示

> 讲义：法律行为以意思表示为核心要素。

🎤 老师在这里强调，意思表示的"表示"不仅仅是外在的动作……

📌 案例：甲向乙购买房屋，但甲为限制行为能力人……

💡 课堂总结：无效法律行为自始、当然、确定无效。
```

完整示例见 [examples/](examples/)。

## 📖 标注符号速查

| 符号 | 含义 |
|------|------|
| 🎤 | 讲授内容（来自录音稿） |
| 📌 | 案例 / 事例 |
| 👤 | 学者观点 |
| 🌍 | 比较法内容 |
| 💡 | 课堂总结 |
| ⚠️ / [sic?] | 存疑 / 勘误 |

完整速查表见 [docs/annotation-cheatsheet.md](docs/annotation-cheatsheet.md)。

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 📄 许可证

[MIT](LICENSE)
