# 你是复联5里的哪个英雄？

一个可直接打开、无需安装的「复联5 · 人格频谱」测试 H5。

**入口：双击 `index.html`。** 单文件、离线可用，手机浏览器直接访问也正常。

---

## 1. 玩法

- **30 道情境题**：危机反应、失败、背叛、权力、规则、亲密关系、末日选择等。
- **8 维人格频谱**：智略 / 意志 / 共情 / 战力 / 秩序 / 协作 / 冒险 / 魅力。
- **46 位角色**：复仇者、X 战警、神奇四侠、银河护卫队、多元宇宙反派。
- 结果包含：匹配角色、契合度、雷达图、8 维分数、核心力量、3 条待唤醒特质、人格裂缝、宿敌、互补坐标、其他高同频角色。
- **保存结果卡**：一键生成 1080×1440 的分享图，直接发小红书。
- **角色图鉴**：46 位角色的像素形象、台词、核心力量与频谱。

参考图里的「雷达图 + 分数 + 核心力量 + 待唤醒特质」结构全部保留，并补上了：
匹配度环、8 维解释、人格裂缝、关系网、Top 3 同频角色、可下载分享卡。

---

## 2. 角色范围（46 位 / 5 阵营）

| 阵营 | 角色 |
|---|---|
| 复仇者 | 钢铁侠、美国队长、雷神、绿巨人、黑寡妇、鹰眼、绯红女巫、幻视、猎鹰、冬兵、蚁人、黑豹（苏睿）、惊奇队长、奇异博士、蜘蛛侠、尚气、叶莲娜、美国密探、哨兵、凯特·毕肖普 |
| X 战警 | 金刚狼、X 教授、万磁王、镭射眼、琴·葛蕾、暴风女、野兽、魔形女、夜行者、牌皇、死侍 |
| 神奇四侠 | 神奇先生、隐形女、霹雳火、石头人 |
| 银河护卫队 | 星爵、卡魔拉、火箭、格鲁特、星云 |
| 多元宇宙 | 毁灭博士、灭霸、奥创、康、天启、洛基 |

以《复仇者联盟5：毁灭日》已公布阵容为骨架，补入 X 战警、神奇四侠、银河护卫队与多元宇宙支线。
属于同人娱乐，不代表漫威官方设定。

---

## 3. 计分与匹配

不是「选 A 得钢铁侠」的硬编码，而是：

1. 每个选项对 3 个维度加分、对 1 个维度减分。
2. 用固定种子模拟 12000 份随机答卷，得到每一维的自然均值与标准差，做**基线校正**，避免题目本身偏心某个维度。
3. 把 0–100 的答卷分数映射到角色卡的绝对尺度（保留「强弱」信息）。
4. 与 46 份角色画像算欧氏距离，并对「最强三维重合」做小幅加权。
5. 契合度 = `100 - 距离 × 0.82`，再按名次做轻微衰减。
6. 互补坐标：在英雄池里，优先选择能补上你最低两维的人。

`verify.mjs` 会检查：46 位角色是否都能被随机答卷命中、分数分布、典型画像（谋略 / 共情 / 战力 / 秩序 / 混沌魅力）会被分到谁。

---

## 4. 像素形象

46 个角色全部由 `src/render/sprite.js` 程序化绘制，40×40 像素网格、9 遍描边、纯 `fillRect`：

- 体型：normal / bulk / tall / small / wheelchair
- 发型：short / long / spiky / bald / bob / braid / ponytail / wavy / flame / leaf
- 面罩：iron / spidey / bp / wolvie / helmet / visor / ant / crown / horns / doom / cyborg
- 配饰：披风、盾牌、锤子、弓、爪、双刀、权杖、扑克牌、十环、无限手套、翅膀、轮椅
- 角色级细节：Hulk 的绿皮肤紫裤、Thing 的岩石裂纹、Groot 的树皮与叶冠、Rocket 的浣熊眼罩与尾巴、Vision 的额头宝石、Doom 的绿兜帽金属面具

没有使用外部图片素材，避免版权问题，也保证 46 个形象风格统一。

---

## 5. 文件结构

```
avengers-quiz/
├─ index.html           # 成品，单文件，双击即开
├─ src/
│  ├─ data/heroes.js    # 46 位角色：文案、8 维、像素造型
│  ├─ data/questions.js # 30 道题与选项权重
│  ├─ core/engine.js    # 基线校正、计分、匹配、结果文案
│  ├─ render/sprite.js  # 像素英雄生成器
│  ├─ render/radar.js   # SVG 八维雷达图
│  ├─ app.js            # 页面与交互
│  └─ styles.css
├─ build.mjs            # 合并成单文件 index.html
├─ verify.mjs           # 计分分布测试
├─ shot.mjs             # CDP 移动端截图（开发用）
├─ flow.mjs             # 30 题全流程自动测试（开发用）
└─ preview/             # 成品截图
```

修改源码后：

```bash
node build.mjs
```

---

## 6. 自测情况

已跑通：

- 30 题完整作答 → 扫描动画 → 结果页
- 46 位角色随机答卷全部可命中，契合度分布 76–97
- 390×844 移动端布局（iPhone 12/13/14 尺寸）
- 首页 / 答题 / 扫描 / 结果 / 图鉴 / 角色弹层 / 分享卡
- 分享卡 1080×1440 导出
- 键盘 A/B/C/D 作答、左右方向键返回

---

## 7. 数据来源

- [Marvel 官方：Avengers: Doomsday](https://www.marvel.com/movies/avengers-doomsday)
- [Marvel：Everything to Know About Avengers: Doomsday](https://www.marvel.com/articles/movies/avengers-doomsday-everything-to-know)
- [HK01：《复仇者5》懒人包｜30 位英雄跨宇宙集结](https://global.hk01.com/%E7%94%B5%E5%BD%B1/60415292/)
- [Freudly：Which Avenger Are You Quiz](https://freudly.ai/tests/which-avenger-are-you-quiz/)
- [ProProfs：Which Avengers Character Are You?](https://www.proprofs.com/quiz-school/story.php?title=mte5nzy4oqxm9r)

题目为原创情境题，未复制现有测试题干；维度设计参考了常见人格测验的「理性—共情—秩序—冒险—协作—魅力」结构，并针对超级英雄叙事做了重写。

---

## 8. 开发用调试参数

- `index.html?demo=quiz` 直接看答题页
- `index.html?demo=result` 直接看钢铁侠结果
- `index.html?demo=result&hero=doom` 看毁灭博士结果
- `index.html?demo=gallery` 看角色图鉴
- `index.html?demo=share` 看分享卡
- `index.html?demo=analyze` 看扫描动画

---

角色版权归 MARVEL 所有。本作是同人娱乐测试，不用于商业售卖。
