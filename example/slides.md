---
marp: true
theme: premium
paginate: true
size: 16:9
style: |
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 2em;
    align-items: center;
  }
  .glass {
    background: rgba(255, 255, 255, 0.5);
    backdrop-filter: blur(12px);
    border: 1px solid rgba(255, 255, 255, 0.6);
    border-radius: 16px;
    padding: 1.5em;
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.04);
  }
  section.invert .glass {
    background: rgba(0, 0, 0, 0.3);
    border: 1px solid rgba(255, 255, 255, 0.1);
  }
  .tag {
    display: inline-block;
    padding: 0.3em 0.8em;
    border-radius: 20px;
    font-size: 0.6em;
    background: #3b82f6;
    color: white;
    font-weight: bold;
    margin-bottom: 1em;
  }
---

<!--
_class: lead
_paginate: false
-->

# Beyond the Default 🎉

探索更强劲、更美观的 **Marp** 演示文稿设计

**主讲人：Your Name**
**日期：2026年3月11日**

---

# 📝 核心优化在哪里？
<span class="tag">Design System</span>

相比于默认的主题，我们定制全套的视觉风格：

- **排版 (Typography)**：现代感更强的无衬线字体，增大层级对比。
- **色彩体系 (Color Palette)**：高级优雅的径向渐变背景和高亮文字。
- **质感与光影 (Glassmorphism)**：玻璃拟物化卡片组件。
- **布局容器 (Grid Layout)**：双列并行网格结构。

---

# 🚀 全新的深色模式适配
<span class="tag">Dark Mode</span>

<!-- _class: invert -->

你可以通过 `<!-- _class: invert -->` 启用黑夜流星风格的深色模式。

<div class="glass">
  <h3>提示与强调</h3>
  <p>在深色模式下，玻璃态组件依然能保证视觉平衡，可以作为一个绝佳的过渡页面展示。</p>
</div>

---

# 📊 突破限制：双列布局 + 毛玻璃

<div class="grid">
  <div>
    <h3>传统 Markdown 局限</h3>
    <p>原本普通 Markdown 很难做到左图右文或卡片并排。</p>
    <br/>
    <h3>网格系统带来自由</h3>
    <p>直接使用内嵌 html 结合 <code>grid</code> 与 <code>glass</code> class 实现高级排版。</p>
  </div>
  
  <div class="glass">
    <img src="https://images.unsplash.com/photo-1550439062-609e1531270e?ixlib=rb-4.0.3&auto=format&fit=crop&w=800&q=80" style="border-radius: 8px; width: 100%; box-shadow: 0 10px 15px -3px rgba(0,0,0,0.2);">
  </div>
</div>

---

# 💻 代码块全面优化

拥有更专业的开发者体验：

```javascript
/* 优秀的深色代码块设计 */
import { Presentation } from 'modern-marp';

class SlideOptimized extends Presentation {
  render() {
    return console.log("Your slides look premium now!");
  }
}
```

> "细节决定成败。一个经过调校的行间距，一段微小的阴影，都能潜移默化地影响观众的感受。" 
> — 设计法则

---

<!--_class: lead-->
# 谢谢观看！

现在，在你的仓库中安装并开始部署你的超酷幻灯片吧。
