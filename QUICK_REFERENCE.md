# Prompt Engineer Skill - 快速参考指南

> 5分钟上手世界级提示词工程系统

---

## 🚀 快速开始

### 方式1: 使用打包的.skill文件

```bash
# 直接使用打包好的文件
cp prompt-engineer.skill ~/.opencode/skills/

# 或者解压到skills目录
unzip prompt-engineer.skill -d ~/.opencode/skills/
```

### 方式2: 直接使用源码

```bash
# 技能已就位，直接调用
# 位置: /Users/wanghongjie/Way2AI/openCodeIdeas/skills/prompt-engineer/
```

---

## 📖 使用场景速查

### 场景1: 生成图像提示词

**用法**：直接描述你想要的图像 + 平台名称

```
示例1 - Midjourney:
"用Midjourney生成一个奢侈品手表广告，产品摄影风格"

示例2 - Stable Diffusion:
"Stable Diffusion创建一个动漫女孩角色，魔法森林背景"

示例3 - Nano Banana:
"nano banana生成宋代水墨画风格，表现离别场景"

示例4 - DALL-E 3:
"DALL-E 3制作电影海报，标题是'MARS 2050'，包含宇航员"
```

**自动识别平台**：
- 提到"Midjourney"或"MJ" → Midjourney优化
- 提到"Stable Diffusion"或"SD" → SD权重语法
- 提到"DALL-E"或"Nano Banana" → 自然语言描述
- 未指定 → 提供多平台版本

### 场景2: 优化现有提示词

**用法**：提供现有提示词 + 说明要优化

```
示例:
"优化这个提示词：'一只猫在森林里'"

输出:
- 弱点分析（主体模糊、环境缺失、无风格）
- 多个优化版本（摄影风格、插画风格、写实风格）
- 改进说明（具体改了什么、为什么）
```

### 场景3: 学习模式 - 提取模式

**用法**：提供多个示例提示词，要求提取模式

```
示例:
"从这些提示词中提取共同模式：
1. 'luxury watch on marble, studio lighting'
2. 'premium smartphone on gradient, dramatic light'
3. 'elegant handbag on silk, soft diffused light'"

输出:
- 识别的模式（主体、材质、光线）
- 生成的通用模板
- 模板应用示例
```

### 场景4: LLM系统提示词

**用法**：描述你需要的LLM功能

```
示例:
"创建一个Claude系统提示词，用于技术文档翻译，
要求保持准确性和专业术语"

输出:
- XML结构化系统提示词
- 包含角色、指令、示例
- 应用CoT、Few-shot等最佳实践
```

---

## 🎯 平台选择速查表

### 什么时候用哪个平台？

| 需求 | 推荐平台 | 原因 |
|------|---------|------|
| **最高照片写实度** | Midjourney v7 (--style raw) | 业界标杆 |
| **包含文字的图像** | DALL-E 3 | 文字渲染最强 |
| **动漫/插画风格** | Stable Diffusion | 海量anime模型 |
| **最大控制权** | Stable Diffusion | 权重、LoRA、ControlNet |
| **快速出图** | Nano Banana | 速度快，质量好 |
| **精确物体排列** | FLUX | 空间推理能力强 |
| **预算有限** | Stable Diffusion (自托管) | 一次性硬件成本 |

### 平台语法速记

**Midjourney v7**:
```
[描述], [风格], [光线], [技术细节]
--ar 16:9 --style raw --stylize 150
```

**Stable Diffusion**:
```
Positive: (masterpiece:1.4), [主体], [细节], [质量词]
Negative: (worst quality:1.4), bad anatomy, blurry
```

**DALL-E 3 / Nano Banana**:
```
完整的自然语言描述，像讲故事一样详细说明场景
```

---

## ⚡ 质量提升速查

### 通用质量关键词（适用所有平台）

**基础层**:
```
masterpiece, best quality, highly detailed, professional
```

**摄影层**:
```
shot on [camera model], professional photography, 
sharp focus, perfect composition
```

**艺术层**:
```
trending on ArtStation, concept art, 
painted by [artist name]
```

### 光线关键词速查

| 情绪 | 关键词 |
|------|--------|
| **戏剧性** | dramatic lighting, chiaroscuro, high contrast |
| **柔和** | soft lighting, diffused light, gentle illumination |
| **自然** | natural light, golden hour, window light |
| **商业** | studio lighting, three-point lighting, professional setup |

### 构图关键词速查

| 需求 | 关键词 |
|------|--------|
| **人像特写** | close-up, portrait, shallow depth of field |
| **环境肖像** | environmental portrait, medium shot |
| **全景** | wide shot, establishing shot, epic vista |
| **俯视** | bird's eye view, top-down, aerial view |
| **仰视** | low angle, worm's eye view |

---

## 🔧 常见问题速查

### Q1: 生成的图不够清晰？

**解决方案**:
- Midjourney: 加 `--quality 2` 和 `--style raw`
- SD: 加 `(ultra detailed:1.3), sharp focus, 8k`
- DALL-E: 描述中加 "captured in 4k resolution with perfect clarity"

### Q2: 风格不对？

**解决方案**:
- 添加艺术家参考：`painted by [artist name]`
- 添加艺术运动：`impressionist style`, `Art Nouveau`
- 添加媒介：`oil painting`, `watercolor`, `digital art`

### Q3: Stable Diffusion出现畸形？

**解决方案**:
强化负面提示词：
```
Negative: (worst quality:1.4), (low quality:1.4), 
bad anatomy, bad hands, extra fingers, deformed, 
mutated, ugly, blurry
```

### Q4: Midjourney文字不清楚？

**解决方案**:
- Midjourney文字渲染较弱，考虑：
  1. 先生成无文字版本
  2. 用Photoshop后期添加文字
- 或改用DALL-E 3（文字渲染强）

### Q5: 想要特定摄影风格？

**解决方案**:
添加相机和镜头：
```
shot on Canon EOS R5, 85mm f/1.4 lens, 
professional portrait photography
```

---

## 📚 进阶技巧

### 技巧1: 权重控制（SD）

```
(重要元素:1.4)     # 强调40%
(次要元素:0.8)     # 减弱20%
((嵌套强调))       # 指数级强调
```

### 技巧2: 链式提示（逐步细化）

```
基础 → "medieval castle"
+构图 → "medieval castle on hill, sunset"
+风格 → "medieval castle on hill, sunset, fantasy art"
+细节 → "medieval castle on hill, sunset, fantasy art,
         painted by Andreas Rocha, highly detailed"
```

### 技巧3: 参考图像（Midjourney）

```
/imagine [图片URL] [文字描述] --iw 1.5

--iw 0.5  # 轻微影响
--iw 1.0  # 平衡（默认）
--iw 2.0  # 强烈影响
```

### 技巧4: 模板复用

**产品摄影通用模板**:
```
[产品] on [高端材质], [专业光线],
commercial photography, ultra sharp,
--ar 3:2 --style raw
```

**人物肖像通用模板**:
```
(masterpiece:1.4), portrait of [描述],
[服装], [环境], [光线],
professional photography, detailed face

Negative: bad anatomy, blurry
```

---

## 🎨 示例库速查

### 需要灵感？查看这些文档

1. **`prompt-database.md`** (379行)
   - 100+精选案例
   - 按类别组织（摄影、角色、风景、产品等）
   - 每个都有完整提示词

2. **`quality-patterns.md`** (510行)
   - 魔法关键词库
   - 按主题分类
   - 平台特定优化

3. **`advanced-techniques.md`** (474行)
   - 权重语法详解
   - 负面提示词策略
   - 2025最新技术

4. **`platform-comparison.md`** (338行)
   - 平台详细对比
   - 使用场景推荐
   - 成本分析

---

## 💡 最佳实践

### ✅ DO（推荐做法）

1. **具体而非笼统**
   - ❌ "一只狗"
   - ✅ "金毛寻回犬幼犬，毛茸茸的"

2. **描述光线**
   - ❌ "好看的光"
   - ✅ "golden hour soft lighting"

3. **指定风格**
   - ❌ "好看的"
   - ✅ "cinematic, professional photography"

4. **使用参考**
   - ❌ "某种风格"
   - ✅ "painted by Hayao Miyazaki"

5. **层次构建**
   - 从简单到复杂，逐步添加细节

### ❌ DON'T（避免做法）

1. **关键词堆砌**
   - 不要：`amazing, stunning, incredible, beautiful, gorgeous...`

2. **风格冲突**
   - 不要：`photorealistic anime abstract minimalist`

3. **忽略平台差异**
   - SD需要权重，MJ需要参数，DALL-E需要自然语言

4. **过度权重**
   - 不要给所有元素都加权重，选择2-3个关键元素

5. **忽略负面提示词**（SD）
   - SD必须使用negative prompt

---

## 🆘 获取帮助

### 详细文档

1. **`KNOWLEDGE_BASE.md`** - 知识库概览
2. **`COMPLETE_PROCESS.md`** - 946行完整开发过程
3. **`TEST_SCENARIOS.md`** - 7个测试案例
4. **`LIVE_DEMO.md`** - 实战演示

### 目录结构

```
prompt-engineer/
├── SKILL.md                    # 主入口
├── QUICK_REFERENCE.md          # 本文档
├── references/                 # 知识库（按需查阅）
│   ├── advanced-techniques.md
│   ├── prompt-database.md
│   ├── quality-patterns.md
│   └── platform-comparison.md
└── [其他文档]
```

---

## 🎯 30秒速查卡

### 我想...

| 需求 | 操作 |
|------|------|
| **生成提示词** | 描述 + 平台名 |
| **优化提示词** | "优化：[原提示词]" |
| **学习模式** | 提供多个示例，"提取模式" |
| **查看案例** | 看 `prompt-database.md` |
| **了解平台** | 看 `platform-comparison.md` |
| **学习技巧** | 看 `advanced-techniques.md` |
| **找关键词** | 看 `quality-patterns.md` |

---

## 📊 性能指标

**知识库规模**: 2,561行精炼知识  
**数据来源**: 8M+优秀提示词  
**平台支持**: 5个（MJ, SD, DALL-E, FLUX, Nano Banana）  
**测试覆盖**: 100% (7/7场景通过)  
**文件大小**: 54KB (.skill打包文件)  

**准备状态**: ✅ PRODUCTION READY

---

## 🚀 开始使用

现在你已经掌握了基础！

**建议流程**:
1. 从简单请求开始（"用Midjourney生成......"）
2. 查看生成的提示词，理解结构
3. 尝试优化模式（"优化：[简单提示词]"）
4. 探索参考文档，学习高级技巧
5. 创建自己的模板库

**记住**: 这个skill整合了8M+提示词的精华，你只需要提出需求，它会自动应用最佳实践！

---

**版本**: v2.0  
**更新**: 2026-01-09  
**支持**: 查看详细文档或提issue
