# 🛡️ Exec Guard — 命令安全守卫

[English](README.md) | **中文**

一个在执行 shell 命令前进行语义级安全分类的 OpenClaw Skill。

灵感来源：Claude Code 的命令语义分类器。

## 痛点

Agent 不给 exec 权限 → 干不了活。
给了 full 权限 → 又怕它 `rm -rf /`。

**Exec Guard 提供第三条路：语义级安全。**

不是看命令长什么样，而是理解命令**要做什么**。

## 五级分类

| 级别 | 类型 | 处理方式 | 示例 |
|------|------|---------|------|
| 0 | 只读 | ✅ 自动放行 | `cat`、`ls`、`grep`、`git status` |
| 1 | 写入（项目内） | ✅ 自动放行 | `echo > ./file`、`git commit`、`mkdir` |
| 2 | 写入（系统级） | ⚠️ 需确认 | `sudo apt install`、`crontab -e` |
| 3 | 网络请求 | ⚠️ 需确认 | `curl -X POST`、`ssh`、`docker pull` |
| 4 | 破坏性操作 | 🚫 必须确认 | `rm -rf`、`dd`、`mkfs`、`DROP TABLE` |

## 决策树

```
命令 → 改东西吗？
  ├─ 不改 → Level 0 (READ) ✅ 放行
  └─ 改 → 改哪里？
      ├─ 项目目录/tmp → Level 1 ✅ 放行
      ├─ 系统文件/全局配置 → Level 2 ⚠️ 确认
      ├─ 发起网络请求 → Level 3
      │   ├─ GET + 安全域名 → ✅
      │   └─ 其他 → ⚠️
      └─ 不可逆删除 → Level 4 🚫 必须确认
```

## 核心能力

- 🔀 **复合命令处理**：`find . -exec rm {} \;` → 按最高危险级别判断（Level 4）
- 🔄 **偏好学习**：你说过"npm install 不用问" → 记住了，跨 session 生效
- 🛟 **推荐替代方案**：`rm` → 建议用 `trash`，`git reset --hard` → 建议 `git stash`
- 🔒 **安全底线**：`rm -rf /`、fork bomb、格式化磁盘——无论怎么设置，**永远需要确认**

## 安装

```bash
# ClawHub
clawhub install wavmson/cmd-guard

# 或直接 clone
git clone https://github.com/wavmson/openclaw-skill-exec-guard.git ~/.openclaw/skills/exec-guard
```

## 始终生效

`alwaysLoad: true` — 像安全带一样，常驻后台。

## License

MIT
