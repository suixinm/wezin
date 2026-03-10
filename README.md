# wezin

OpenClaw Agent Skills Collection - 技能索引

## 技能列表

| 技能名称 | 描述 | 仓库地址 |
|---------|------|---------|
| skill-image-gen | 免费 AI 图片生成工具，使用 Gitee AI API | [GitHub](https://github.com/suixinm/skill-image-gen) |

---

## 安装方法

### 方法一：直接克隆（推荐）

每个技能都是独立的 Git 仓库，直接克隆到 OpenClaw skills 目录即可：

```bash
# 进入 OpenClaw skills 目录
cd ~/.openclaw/skills/

# 克隆技能
git clone https://github.com/suixinm/skill-image-gen.git

# 安装依赖
pip install -r skill-image-gen/requirements.txt
```

### 方法二：一键安装（Linux/macOS）

```bash
# 安装 skill-image-gen
cd ~/.openclaw/skills/ && git clone https://github.com/suixinm/skill-image-gen.git && pip install -r skill-image-gen/requirements.txt
```

### 方法三：一键安装（Windows PowerShell）

```powershell
cd ~/.openclaw/skills/
git clone https://github.com/suixinm/skill-image-gen.git
pip install -r skill-image-gen/requirements.txt
```

---

## 更新技能

```bash
cd ~/.openclaw/skills/skill-image-gen
git pull
```

---

## 技能详情

### skill-image-gen

**功能**：
- 🆓 完全免费 - 使用 Gitee AI API
- 🎨 多模型支持 - Kolors 等多种图片生成模型
- ☁️ 云端存储 - 可选上传到腾讯云 COS
- 📁 本地保存 - 支持保存到本地目录

**使用**：
```bash
python ~/.openclaw/skills/skill-image-gen/scripts/main.py --prompt "一只可爱的小猫"
```

**获取 API Key**：访问 https://ai.gitee.com/ 注册并获取

---

## 贡献技能

欢迎贡献新的 OpenClaw 技能！

1. Fork 本仓库
2. 在技能列表中添加你的技能信息
3. 提交 Pull Request

---

## License

MIT
