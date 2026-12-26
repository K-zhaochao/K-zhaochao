<h1 align="center">你好，我是 K-zhaochao 👋</h1>

<p align="center">
  计算机科学与技术本科在读，主攻 <strong>Java 后端</strong>，也用 Python 和 TypeScript 做工具。
</p>

<p align="center">
  <a href="https://matehub.top/">Draven's Blog</a> ·
  <a href="https://github.com/K-zhaochao/Draven-Blogs/tree/main/Draven_Note">学习笔记</a> ·
  <a href="https://github.com/K-zhaochao?tab=repositories">全部仓库</a>
</p>

## 查校历，顺便看看猫

<a href="https://ujn.matehub.top/pets/"><img align="right" width="108" alt="济南大学校园通里的 cooler，戴红围巾的「图书馆学长」" src="https://raw.githubusercontent.com/K-zhaochao/ujn-guide/9123c34885fb1970a00dfce6a85e6ce9c9415e3e/docs/assets/images/%E5%AE%A0%E7%89%A9%E6%94%B6%E9%9B%86%E5%BD%95/%E7%8C%AB%E7%8C%AB%E5%9B%BE%E9%9B%86/thumbs/cooler%EF%BC%88%E5%9B%BE%E4%B9%A6%E9%A6%86%E5%AD%A6%E9%95%BF%EF%BC%896.webp"></a>

我和同学一起维护 [**济南大学校园通**](https://ujn.matehub.top/)。除了查校历、找教学楼、算综测，你还可以打开[校园猫图鉴](https://ujn.matehub.top/pets/)，搜「图书馆学长」，认识一下戴红围巾的 cooler。

照片多了，怎么让图鉴加载得快一点？我在[投稿指南](https://ujn.matehub.top/contribute/)里推荐了自己做的 [**WebPForge**](https://webp.royi.net/#playground)。单张照片直接在浏览器里转成 WebP，无需上传。[桌面版](https://github.com/K-zhaochao/WebPForge/releases/latest)能批量处理整个文件夹，默认只保存比原图小的结果。

[校园通源码](https://github.com/K-zhaochao/ujn-guide) · [WebPForge 源码](https://github.com/K-zhaochao/WebPForge)

## 从一个问题读代码

| 项目 | 实现细节 |
| --- | --- |
| **[图书销售管理系统](https://github.com/K-zhaochao/BookSalesManagementSystem)**<br><sub>Spring Boot · MySQL · Redis</sub> | [取消订单后，库存怎么还回去？](https://github.com/K-zhaochao/BookSalesManagementSystem/blob/86c96d7743ec4d482af197ea51389a44f6b4fe7e/backend/src/main/java/com/example/bsm/service/impl/OrderServiceImpl.java#L316-L371)<br>逐项读取订单明细，先恢复 MySQL 库存，再更新 Redis 计数。 |
| **[NoteTrailDesk](https://github.com/K-zhaochao/NoteTrailDesk)**<br><sub>Python · SQLite</sub> | [销量从「999」变成「1000+」，多卖了几件？](https://github.com/K-zhaochao/NoteTrailDesk/blob/b6325a7177a7a183de7df824a6bd0d8741ece906/notetraildesk/goods_data.py#L76-L124)<br>「1000+」只给出了下限。工具保留原文，跳过这次差值计算。 |
| **[智题坊](https://github.com/K-zhaochao/AnswerSystem)**<br><sub>FastAPI · Vue 3</sub> | [怎么从多个题库抽出一张卷子？](https://github.com/K-zhaochao/AnswerSystem/blob/65c1a8e4e35505026d71c994d9b92d669d49f264/services/paper_service.py#L110-L203)<br>先按章节、标签和难度筛题，再按题型随机抽取并设置分值。 |
| **[数据结构可视化](https://github.com/K-zhaochao/DataStructure)**<br><sub>React · TypeScript</sub> | [Dijkstra 算法为什么选这个点？](https://github.com/K-zhaochao/DataStructure/blob/5676eb89d492eda3eacd9fb6d32172ddd588e841/src/algorithms/graph/index.ts#L406-L504)<br>每轮选出距离起点最近的未访问顶点，记录快照供逐步回放。 |
| **[FullStack Coach](https://github.com/K-zhaochao/fullstack-coach)**<br><sub>VS Code · PowerShell</sub> | [怎么让 AI 自己写测试，改业务代码前先征得同意？](https://github.com/K-zhaochao/fullstack-coach/blob/d7987ebcde4186a5cc504bbd9a828897d931875e/src/hooks/scripts/coach-pre-tool.ps1#L34-L59)<br>用 PowerShell 钩子检查当前阶段和文件路径，决定是否需要确认。 |

欢迎和我聊 Java 后端实习或开源合作，邮箱是 [Draven323@matehub.top](mailto:Draven323@matehub.top)。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/K-zhaochao/K-zhaochao/output/github-contribution-grid-snake-dark.svg">
  <img width="100%" src="https://raw.githubusercontent.com/K-zhaochao/K-zhaochao/output/github-contribution-grid-snake.svg" alt="贪吃蛇沿着 K-zhaochao 的 GitHub 贡献记录前进">
</picture>
