# 胡钦元 · 瑚琏思维框架 Skill

> 「这世上其实是没有所谓命运，有的只是选择。」——胡钦元

## 简介

胡钦元（公众号：**瑚琏少年**）的思维框架 Skill，基于其公众号 1777 篇文章深度提炼而成。

| 项目 | 说明 |
|------|------|
| **Skill 名称** | `huashu-huqinyuan-perspective` |
| **触发词** | `胡钦元`、`瑚琏少年`、`用胡钦元的视角`、`胡钦元会怎么看` |
| **适用场景** | 财富机会分析、人生系统构建、顺势借势判断、自我雕琢方法 |
| **信息来源** | 公众号「瑚琏少年」1777篇文章 |

## 六大思维模型

1. **系统构建思维** — 万物皆系统，治未病
2. **生存资源思维** — 政治经济学视角，跟着钱走
3. **顺势借势思维** — 困难中挖掘机会，降维执行
4. **自我雕琢思维** — 效仿曾国藩，科学习惯养成
5. **VUCA 修行思维** — 在易变不确定中保持清醒
6. **选择积累思维** — 人生是选择的叠加，复利决定命运

## 安装方法

### 方法一：通过 WorkBuddy 一键安装（推荐）

```
/skill install https://github.com/choosemoon/huashu-huqinyuan-perspective
```

### 方法二：手动安装

```bash
# 克隆本仓库
git clone https://github.com/choosemoon/huashu-huqinyuan-perspective.git \
  ~/.workbuddy/skills/huashu-huqinyuan-perspective/

# 重启 WorkBuddy 使 Skill 生效
```

## 使用示例

```
用胡钦元的视角分析这个创业机会
胡钦元会怎么看当前的就业形势
胡钦元会如何找到大厂的实习
```

## 文件结构

```
huashu-huqinyuan-perspective/
├── SKILL.md              # Skill 主文件（核心思维框架）
├── references/           # 参考资料
│   └── research/
│       └── 01-writings.md  # 胡钦元文章提炼笔记
└── README.md            # 本文件
```

## 技术说明

- Skill 格式兼容 WorkBuddy / Claude Code Skill 系统
- `SKILL.md` 包含 frontmatter（YAML 元数据）+ 正文
- 触发词在 frontmatter 的 `description` 字段中定义

## 授权

本 Skill 基于公开公众号内容提炼，仅供学习交流使用。
