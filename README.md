# Hongguo Female Short Drama Skill

一个用于生成红果女频短剧初稿剧本的 Trae Skill。

该 Skill 适用于以下场景：

- 用户提供“阶段3：分集大纲”，要求生成完整短剧剧本
- 用户同时提供“阶段1：原文解析”和“阶段3：分集大纲”，要求按红果女频短剧标准改写
- 用户需要“全剧总结构”“分集集纲”“正文文档”等结构化输出

## 仓库结构

```text
.
├── README.md
└── .trae/
    └── skills/
        └── hongguo-female-short-drama/
            └── SKILL.md
```

## Skill 路径

Skill 文件位于：

`/workspace/hongguo-female-short-drama-skill/.trae/skills/hongguo-female-short-drama/SKILL.md`

## 功能说明

该 Skill 内置以下规则：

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

## 发布到 GitHub

在本目录执行：

```bash
git init
git add .
git commit -m "Initial commit: add hongguo female short drama skill"
git branch -M main
git remote add origin https://github.com/<your-github-username>/<your-repo-name>.git
git push -u origin main
```

如果 GitHub 提示输入密码，请使用 `PAT`，不要使用 GitHub 登录密码。

## 注意事项

- 不要把 GitHub 密码或 PAT 提交到仓库
- 若此前泄露过账号密码，建议尽快修改
- 若需公开分享，可将仓库设为 `Public`
- 若只用于个人使用，建议设为 `Private`
