# 照片转中国画（Photo to Chinese Painting）

一个面向 Codex 的中国画图像导演 Skill。它可以把照片、图像编辑要求或文字构想整理成结构清晰、可执行的中国画创作方案，并在需要时配合图像生成工具完成生成或修改。

## 主要能力

- 将人物、山水、花鸟、动物、建筑和器物照片转译为中国画视觉语言
- 支持大写意、小写意、工笔、白描、没骨、界画、青绿山水等技法方向
- 在风格化过程中保护人物身份、动物物种、姿态、解剖、数量、视角和关键几何结构
- 处理构图、留白、笔法、墨法、设色、纸绢质感、题款与印章等具体决策
- 为图片生成、局部修改、连续迭代或仅编写提示词提供完整工作流
- 避免把中国画简单处理成泛黄纸张、随机泼墨、红印章或水彩滤镜

## 默认美术方向

当用户没有指定具体技法时，本 Skill 采用以下项目默认值：

- 全局以大写意为主，使用概括而有方向性的书写笔触
- 仅在身份、物种、面部或精确结构需要时，对一个焦点区域使用受控细线或局部工笔
- 底色和真正的留白保持明亮、中性的白色，不自动添加米黄、古旧、霉斑或褪色效果
- 留白必须承担空气、水面、雾、光、距离、静默或节奏停顿等构图作用
- 默认不添加题款、签名、印章、装裱或虚构文字

这些是创作偏好，不是对中国画传统的普遍定义。用户明确指定的画法、材质和底色始终优先。

## 安装

将本仓库克隆或复制到 Codex 的个人 Skills 目录中：

```bash
git clone git@github.com:Agent-Eight/photo-to-chinese-painting.git \
  ~/.codex/skills/photo-to-chinese-painting
```

重新启动 Codex 或开启一个新任务后，即可通过 `$photo-to-chinese-painting` 显式调用。Codex 也可以根据请求内容自动选择这个 Skill。

## 使用示例

### 照片转换

```text
使用 $photo-to-chinese-painting，把这张照片转成亮白底的大写意中国画。
保留人物的脸、姿势和服装结构，只简化背景。
```

### 指定技法

```text
使用 $photo-to-chinese-painting，将这张花卉照片转成没骨花卉册页。
保持花的品种和枝叶关系，不要题款和印章。
```

### 只编写提示词

```text
使用 $photo-to-chinese-painting，为这张城市街景写一份近现代水墨转换提示词，
不要生成图片。
```

### 局部修改

```text
使用 $photo-to-chinese-painting，保留现有主体不变，只把远景改成更疏朗的淡墨，
让右上方留白与画边连通。
```

## 工作方式

Skill 会依次完成以下判断：

1. 区分文字生图、照片转换、局部修改、连续迭代或仅提示词任务。
2. 检查源图中必须保留的身份、姿态、数量、轮廓、视角和空间关系。
3. 选择相互兼容的体裁、技法、历史倾向、幅式和材质表现。
4. 设计主宾、开合、疏密、虚实、留白、笔墨和设色。
5. 生成或修改图像，并针对具体问题逐项校正。

## 项目结构

```text
.
├── SKILL.md                         # Skill 入口、工作流和质量检查
├── agents/openai.yaml               # Codex 中的显示名称与默认提示
└── references/
    ├── chinese-painting-principles.md
    ├── composition-and-brushwork.md
    ├── delivery-and-project-constraints.md
    ├── inscriptions-and-seals.md
    ├── photo-technique-selection.md
    ├── prompt-recipes.md
    ├── style-atlas.md
    └── terminology-glossary.md
```

参考资料按任务需要加载，避免在每次创作中机械堆叠术语。

## 使用边界

本 Skill 用于数字图像创作与美术指导，不用于：

- 书画真伪鉴定或市场估价
- 文物保存、修复或装裱处理建议
- 将生成结果冒充历史真迹
- 未经核验的题款、印章或古文字翻译

数字生成的纸纹、绢纹和矿物色效果只能称为视觉模拟，不能描述为真实材料或历史工艺。

## 许可证

本项目采用 [MIT License](LICENSE)。
