# Hongguo Female Short Drama Skill

这是一个用于生成红果女频短剧初稿剧本的 Trae Skill。

## 直接查看 Skill

- 根目录镜像版：[`SKILL.md`](./SKILL.md)
- Trae 实际加载路径：[` .trae/skills/hongguo-female-short-drama/SKILL.md `](./.trae/skills/hongguo-female-short-drama/SKILL.md)

如果你打开仓库首页看到的是 `README.md`，这是 GitHub 的默认展示行为，不是文件丢失。真正的 Skill 内容在上面的两个链接里。

## 仓库结构

```text
.
├── README.md
├── SKILL.md
└── .trae/
    └── skills/
        └── hongguo-female-short-drama/
            └── SKILL.md
```

## 功能说明

- 阶段3分集大纲是唯一剧情依据
- 阶段1原文解析仅用于辅助人物人设表达
- 严格遵循红果女频短剧的字数、时长、钩子、卡点、格式规则
- 支持输出全剧总结构、1-40集分集集纲和正文文档

## 使用方式

将本仓库拉取到本地后，确保 Trae 可以访问仓库中的 `.trae/skills/` 目录。

示例调用意图：

```text
我给你阶段1原文解析和阶段3分集大纲，按红果女频短剧标准，输出全剧总结构、1-40集分集集纲和正文初稿。
```

## 注意事项

- 不要把 GitHub 密码或 PAT 提交到仓库
- 若需公开分享，可将仓库设为 `Public`
- 若只用于个人使用，建议设为 `Private`
