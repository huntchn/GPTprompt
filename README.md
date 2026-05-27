# GPT 提示词库 — ComfyUI 节点

ComfyUI 自定义节点，提供 **64 条精选图像生成提示词模板**，一键选模板、替换内容、输出字符串给其他节点使用。

## 安装

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/huntchn/GPTprompt.git
```

重启 ComfyUI，双击画布搜 `GPT` 即可找到 **GPT 提示词库 (单选)**。

## 使用

1. 添加节点 **Prompt → GPT 提示词库 (单选)**
2. 下拉选择模板（如 `📷 摄影写实 · 专业人像摄影`）
3. 可选填入「替换内容」，自动替换提示词中的 `[xxx]` 占位符
4. 输出 `STRING`，可接 KSampler / CLIP Text Encode 等节点

## 数据来源

提示词模板整理自以下社区仓库，并根据中文场景适配百炼 Wan / Qwen-Image 模型：

| 来源 | 仓库 |
|------|------|
| EvoLinkAI | [awesome-gpt-image-2-API-and-Prompts](https://github.com/EvoLinkAI/awesome-gpt-image-2-API-and-Prompts) |
| freestylefly | [awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) |
| YouMind-OpenLab | [awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) |

## 分类

📷 摄影写实 · 🎬 海报设计 · 📱 UI/UX · 🛍️ 电商运营 · 🎭 角色设计
🔤 文字排版 · 📊 信息图 · 📢 广告创意 · 👤 头像 · 🎮 游戏素材 · 🌸 插画动漫
