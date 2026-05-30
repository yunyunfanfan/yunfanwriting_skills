# yunfanwriting

一个 Claude Code skill，让 Claude 用云帆的风格写作。

这种风格融合了日记体散文、古典文学意趣与理工科生的真实生活——读诗，跑实验，坐图书馆，飞来飞去开会。不矫情，不鸡汤，有时候一句话单独成段，有时候嵌一篇小品文。

## 触发方式

在对话中说：

- `用我的风格写……`
- `帮我写一篇游记 / 学期回顾 / 随笔`
- `写一段关于……的感受`
- `润色扩充这段话`

skill 会自动识别并介入。

## 适用场景

- 学期 / 年度回顾
- 游记、旅行随笔
- 科研日记、读论文感受
- 图书馆、实验室里的碎碎念
- 任何想用这个腔调写的中文叙事散文

## 安装

### 方式一：.skill 文件一键安装（推荐）

1. 下载本仓库中的 [`yunfanwriting.skill`](./yunfanwriting.skill)
2. 在终端运行：

```bash
claude skill install /path/to/yunfanwriting.skill
```

### 方式二：手动安装

1. 克隆本仓库：

```bash
git clone git@github.com:yunyunfanfan/yunfanwriting_skills.git
```

2. 将 `yunfanwriting` 目录复制到你的 Claude skills 目录：

```bash
cp -r yunfanwriting_skills/yunfanwriting ~/.claude/skills/
```

3. 重启 Claude Code，skill 即生效。

---

> 博观而约取，厚积而薄发。好好生活，才是最重要的。
