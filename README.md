# 数学奥林匹克小丛书（第三版）· 初中卷 1–8 册（纯静态精排详解网站）

华东师范大学出版社《数学奥林匹克小丛书（第三版）· 初中卷》（小蓝本）全套 1–8 册 1:1 专著精排与逐题【详细解析】纯静态 HTML 网站，支持直接导入 **Vercel**、GitHub Pages 或 Cloudflare Pages 零构建秒级部署。

## 收录分册与内容统计

| 册次 | 书名 | 作者 | 专题分节 | 逐题【详细解析】 | 入口 |
| :--- | :--- | :--- | :---: | :---: | :--- |
| 初中卷 1 | 《因式分解技巧》 | 单墫 著 | 14 节 | 302 题 | [`vol1/index.html`](vol1/index.html) |
| 初中卷 2 | 《方程与方程组》 | 葛军 编著 | 19 节 | 287 题 | [`vol2/index.html`](vol2/index.html) |
| 初中卷 3 | 《一次函数与二次函数》 | 李惟峰 编著 | 8 节 | 210 题 | [`vol3/index.html`](vol3/index.html) |
| 初中卷 4 | 《三角形与四边形》 | 沈文选 编著 | 19 节 | 369 题 | [`vol4/index.html`](vol4/index.html) |
| 初中卷 5 | 《圆》 | 柯新立 编著 | 12 节 | 218 题 | [`vol5/index.html`](vol5/index.html) |
| 初中卷 6 | 《整除、同余与不定方程》 | 冯志刚 著 | 11 节 | 199 题 | [`vol6/index.html`](vol6/index.html) |
| 初中卷 7 | 《组合趣题》 | 周建新 编著 | 18 节 | 198 题 | [`vol7/index.html`](vol7/index.html) |
| 初中卷 8 | 《初中数学竞赛中的解题方法与策略》 | 冯志刚 编著 | 13 节 | 264 题 | [`vol8/index.html`](vol8/index.html) |

- **全套合计**：8 册完整正文、114 个分章阅读页 + 8 个整册单页连读版、**2047 道例题与习题逐题【详细解析】**、496 幅矢量封面与几何/组合插图。
- **技术架构**：100% 纯静态 HTML5 + CSS3（**零 JavaScript、零外部 CDN 依赖**），全部数学公式采用原生 W3C MathML，配备全局顶部导航、桌面常驻/移动折叠章节目录侧边栏，以及跨章跨册无缝衔接的“上一页 / 下一页”翻页系统。

## 部署到 Vercel

1. 将本仓库推送至 `https://github.com/doubleggagain/chuzhongxiaolanshu.git`：
   ```bash
   git push -u origin main
   ```
2. 登录 [Vercel](https://vercel.com/) → **Add New... → Project** → 导入 `doubleggagain/chuzhongxiaolanshu`。
3. **Framework Preset** 保持 `Other`（无需任何 Build Command，Output Directory 保持默认根目录 `.`），点击 **Deploy** 即可在数秒内上线。
