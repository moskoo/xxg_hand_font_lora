# **<font style="color:rgb(6, 10, 38);">Qwen-Image中文手写文字设计LoRA</font>**
## **<font style="color:rgb(6, 10, 38);">模型简介</font>**
<font style="color:rgb(6, 10, 38);">这是一个基于 </font>**<font style="color:rgb(6, 10, 38);">Qwen-Image-2512</font>**<font style="color:rgb(6, 10, 38);"> 底模微调的中文纯手写文字设计LoRA模型，专门用于生成具有手写风格的中文文字图像。</font>
[![License](https://img.shields.io/badge/License-CreativeML%20Open%20RAIL--M-blue.svg)](LICENSE)
[![Base Model](https://img.shields.io/badge/Base%20Model-Qwen--Image%20(20B)-orange.svg)](https://modelscope.cn/models/Qwen/Qwen-Image)
[![Version](https://img.shields.io/badge/Version-1.0.0-green.svg)]()

![](./assets/info.jpg)

### **<font style="color:rgb(6, 10, 38);">模型特性</font>**
+ <font style="color:rgb(6, 10, 38);">✍️</font><font style="color:rgb(6, 10, 38);"> 专注于中文手写文字风格生成</font>
+ <font style="color:rgb(6, 10, 38);">🎨</font><font style="color:rgb(6, 10, 38);"> 保留手写笔迹的自然感和个性化特征</font>
+ <font style="color:rgb(6, 10, 38);">📝</font><font style="color:rgb(6, 10, 38);"> 支持多种手写风格的文字设计</font>
+ <font style="color:rgb(6, 10, 38);">🔧</font><font style="color:rgb(6, 10, 38);"> 轻量级LoRA适配器，易于集成</font>

## **<font style="color:rgb(6, 10, 38);">训练数据</font>**
<font style="color:rgb(6, 10, 38);">本模型使用以下数据集进行训练：</font>

| **<font style="color:rgb(6, 10, 38);">数据类型</font>** | **<font style="color:rgb(6, 10, 38);">数量</font>** | **<font style="color:rgb(6, 10, 38);">说明</font>** |
| :--- | :--- | :--- |
| <font style="color:rgb(6, 10, 38);">手写文字扫描图</font> | <font style="color:rgb(6, 10, 38);">800张</font> | <font style="color:rgb(6, 10, 38);">真实手写中文文字样本</font> |
| <font style="color:rgb(6, 10, 38);">正则文字图集</font> | <font style="color:rgb(6, 10, 38);">180张</font> | <font style="color:rgb(6, 10, 38);">标准字体参考样本</font> |
| <font style="color:rgb(6, 10, 38);">总计</font> | <font style="color:rgb(6, 10, 38);">980张</font> | <font style="color:rgb(6, 10, 38);">多样化的训练数据</font> |


## **<font style="color:rgb(6, 10, 38);">使用指南</font>**
#### **<font style="color:rgb(6, 10, 38);">1. 模型安装</font>**
1. <font style="color:rgb(6, 10, 38);">下载模型文件 xxg_hand_font_lora_v1.safetensors</font>
2. <font style="color:rgb(6, 10, 38);">将文件放置到 models/Lora/ 目录下</font>
3. <font style="color:rgb(6, 10, 38);">刷新LoRA列表或重启WebUI</font>

#### **<font style="color:rgb(6, 10, 38);">2. 基本使用步骤</font>**
1. <font style="color:rgb(6, 10, 38);">选择基础模型：Qwen-image</font>
2. <font style="color:rgb(6, 10, 38);">加载LoRA：</font>
    - <font style="color:rgb(6, 10, 38);">在LoRA选项卡中选择 xxg_hand_font_lora</font>
    - <font style="color:rgb(6, 10, 38);">调整权重（建议范围：0.6-1.0）</font>
3. <font style="color:rgb(6, 10, 38);">触发提示词：</font><font style="color:rgb(6, 10, 38);background-color:#D8DAD9;">XXG_HAND_FONT</font>
4. <font style="color:rgb(6, 10, 38);">提示词示例：</font>

```plain
紫色钢笔手写字迹写着“只取悦自己”,位于画面正中央,笔触自由随性带墨痕飞溅感,字体呈连贯流动状,“悦”字上方巧妙融入爱心造型作为装饰元素,末尾附带一个小巧逗号标记,在纯白色背景下凸显文字轮廓,整体呈现出清新治愈的手账式美学风格
```

```plain
白色背景上,以棕色钢笔手写字体书写着“永远向着光走”六个汉字,笔触自由洒脱,墨迹略带飞白,呈现出动态的艺术表现力文字呈斜向排列,从左上方延伸至右下方,构成具有流动感的整体造型“永”字位于最顶端,“走”字收尾于底部末端,末尾处附有一个小巧的圆形顿点作为句号整体布局舒展开阔,无其他辅助图形或装饰性元素干扰视线焦点此设计传递出温暖明亮的情感基调与持续前行的生命意志,在纯净背景下强化了文字本身的感染力与精神象征意义
```

```plain
白色背景上,以红色钢笔手写字体书写着“追我自己的太阳”这句话上方“追我自己”四字字号较大,呈斜向上舒展姿态,下方“的太阳”三字稍小,位于主文字正下方偏右位置“追”字起笔处带长弧线,“日”字末尾收束成圆形顿笔,整体笔触连贯灵动,具有强烈的个人情感表达特征字体无衬线,形态自由流动,呈现出浓郁的手写艺术感画面无其他装饰性元素,纯粹聚焦于文字本身所传递的情感内涵与动态韵律
```

```plain
白色背景上,以黑色钢笔手写字体书写着“无所谓我喜欢我的糟糕”这句话,文字呈自由散落式排列,位于画面中心区域,笔触随性洒脱,墨迹浓淡变化丰富,呈现出强烈的个人情绪表达特征字体无固定规范,形态夸张变形,部分笔画连接处出现飞白与顿挫痕迹,强化了非正式的手写状态全篇共五列竖排组合成一句完整的话,末尾带有一个实心圆点作为句号收束整体视觉焦点集中于文字本身,没有其他辅助图形或装饰元素干扰视线,传递出一种自我接纳与坦然面对缺陷的态度
```

```plain
这张图片的核心主体是由竖排排列的五个黑色毛笔字构成,“凉白开最解渴”,字体呈现出浓墨重彩的手写风格,笔触饱满厚重,具有强烈的视觉冲击力,其中位于第二字“白”的右侧附带一枚小巧的方形红印,印章内刻有难以辨识的具体文字但轮廓完整,在纯白背景下显得格外醒目整个画面无其他辅助性元素干扰视线,聚焦于这些极具表现力的文字本身及其所承载的传统东方美学意境
```



#### **<font style="color:rgb(6, 10, 38);">3. 推荐参数设置</font>**
```plain
Sampling Method: Euler
Sampling Steps: 20-35
CFG Scale: 3.5-10
Resolution: 1024x1024、512x512 、768x1024、1024x768
```

### **<font style="color:rgb(6, 10, 38);">最佳实践</font>**
1. <font style="color:rgb(6, 10, 38);">权重调整：根据需要调整LoRA权重</font>
    - <font style="color:rgb(6, 10, 38);">0.6-0.8：轻微手写风格</font>
    - <font style="color:rgb(6, 10, 38);">0.8-1.0：明显手写效果</font>
    - <font style="color:rgba(6, 10, 38, 0.7) !important;">1.0：强烈手写特征</font>
2. <font style="color:rgb(6, 10, 38);">分辨率选择：</font>
    - <font style="color:rgb(6, 10, 38);">高分辨率（1024x1024）：适合大尺寸文字设计</font>
    - <font style="color:rgb(6, 10, 38);">中等分辨率（768x768）：平衡质量和速度</font>
    - <font style="color:rgb(6, 10, 38);">低分辨率（512x512）：快速测试和预览</font>
3. <font style="color:rgb(6, 10, 38);">提示词优化：</font>**<font style="color:rgba(17, 17, 51, 0.7);background-color:rgb(240, 240, 242);">文本</font>**<font style="color:rgba(17, 17, 51, 0.7);background-color:rgb(240, 240, 242);">编辑</font>

```plain
手写中文字体, “[文字内容]”, [排列方式],[大小比例&颜色],[背景色], [风格描述]...
```

### **<font style="color:rgb(6, 10, 38);">常见问题</font>**
**<font style="color:rgb(6, 10, 38);">Q: 生成的文字不够清晰？</font>**<font style="color:rgb(6, 10, 38);">  
</font><font style="color:rgb(6, 10, 38);">A: 尝试增加CFG Scale到10-12，或使用高清修复功能。</font>

**<font style="color:rgb(6, 10, 38);">Q: 手写风格不明显？</font>**<font style="color:rgb(6, 10, 38);">  
</font><font style="color:rgb(6, 10, 38);">A: 提高LoRA权重到0.9-1.0，或在提示词中强调"手写"、"钢笔字"等。</font>

**<font style="color:rgb(6, 10, 38);">Q: 文字结构变形？</font>**<font style="color:rgb(6, 10, 38);">  
</font><font style="color:rgb(6, 10, 38);">A: 降低LoRA权重，或添加负面提示词如"distorted text"。</font>

## **<font style="color:rgb(6, 10, 38);">技术规格</font>**
+ <font style="color:rgb(6, 10, 38);">基础模型: Qwen-Image-2512</font>
+ <font style="color:rgb(6, 10, 38);">适配器类型: LoRA (Low-Rank Adaptation)</font>
+ <font style="color:rgb(6, 10, 38);">文件格式: safetensors</font>
+ <font style="color:rgb(6, 10, 38);">训练步数: 根据训练配置</font>

## **<font style="color:rgb(6, 10, 38);">许可证</font>**
<font style="color:rgb(6, 10, 38);">本模型仅供学习和研究使用，请遵守相关法律法规。</font>

## **<font style="color:rgb(6, 10, 38);">致谢</font>**
<font style="color:rgb(6, 10, 38);">感谢Qwen团队提供的基础模型架构，以及所有开源社区的贡献。</font>

## **<font style="color:rgb(6, 10, 38);">联系方式</font>**
<font style="color:rgb(6, 10, 38);">如有问题或建议，欢迎通过以下方式联系：</font>

+ <font style="color:rgb(6, 10, 38);">Issues</font>
+ <font style="color:rgb(6, 10, 38);">Email: [</font>[<font style="color:rgb(0, 61, 184);">9080@live.com</font>](mailto:9080@live.com)<font style="color:rgb(6, 10, 38);">]</font>

---

<font style="color:rgb(6, 10, 38);">注意: 使用本模型生成的内容请确保符合相关版权和法律法规要求。</font>

