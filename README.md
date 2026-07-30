# 口播转视频提示词

面向 Seedance 2.0 的 Codex Skill，将完整中文口播稿转换为前后连贯、可直接复制使用的视频提示词。

## 核心流程

1. A｜导演解析：确认核心叙事主体与声音方式，按每秒 4—5 字估算时长，将口播拆成不超过 15 秒的连续镜头组。
2. B｜提示词编译：为每组设计可执行分镜，固定输出“场景、景别、运镜、角色与动作、台词”五个字段。
3. B2｜交付检查：检查时长、结构、逐字台词和整片连续性。

每个镜头组生成一份不超过 800 个中文汉字的 Seedance 2.0 提示词。全部镜头组台词按顺序拼接后必须与原口播逐字一致。

## 安装

在 Codex 中使用 `$skill-installer`，从以下公开仓库的 `speech-to-video-prompt` 路径安装：

```text
https://github.com/sirius19930603-collab/speech-to-video-prompt
```

安装后调用：

```text
$speech-to-video-prompt
```

## 仓库结构

```text
speech-to-video-prompt/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── director-analysis-contract.md
    └── video-prompt-compiler-contract.md
```

## 许可证

本项目采用 [MIT License](LICENSE)，允许使用、修改和传播。
