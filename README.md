# 王者荣耀世界 · S2 鱼类图鉴 & 养鱼攻略

> 一个纯静态、零依赖的单页攻略站，收录 S2 版本 22 个钓场、77 种鱼类的获取方式、品质分布，以及基于 **6+2 增益** 的 30–60 天长期培养方案。

- **在线站点（GitHub Pages）**：部署后访问 `https://<你的GitHub用户名>.github.io/s2-fishing-guide/`
- **攻略作者**：Socra
- **当前版本**：V3.0（[index.html](index.html)）
- **历史版本**：V2.0（[v2.html](v2.html)）

---

## 一、页面能看什么

| 模块 | 内容 |
|---|---|
| 标题区 | 作者署名、攻略更新时间（静态写死）、每秒刷新的当前时间 |
| 表A | 22 个钓场 → 可钓鱼种速查，表头支持按区域 / 钓场筛选 |
| 表B | 按体型（小 / 中 / 大 / 特大）分类，标注野生与融合来源，格内可换行 |
| 表C | 按种类分类，鱼种列内按品质分行列出，并汇总各区域出没钓场 |
| 表D | 按品质分类（金 / 紫 / 蓝），含定位与使用建议 |
| 表E | 30–60 天培养方案主线（表E-1A 前 30 天 / 表E-1B 第 31–60 天） |
| 表E-2 | 6+2 组型规格与选型（龙斗 / 灵斗 / 斑斗 / 鳇向四种模板） |
| 表E-3 | 品质 × 培养次数 × 方案角色对照 |
| 底部说明 | 培养次数、生长增益、品质与鱼种清单、公开资料参照等口径说明 |
| 设备自适应 | 单页响应式：PC 端为多列表格，手机/平板自动切换为纵向卡片；表头筛选在移动端变为胶囊按钮，下拉居中弹出 |

### V3.0 相对 V2.0 的主要变化

- 培养方案由「3 炉速成」升级为 **12h/炉、30–60 天周期** 的长期排程；
- 以 **6+2**（6 条主分支 + 2 条副分支）为主思路设计每一组配置；
- 写入公开攻略中已验证的「6 条龙鱼 + 2 条蔽日黑鳇」开局参考；
- 紫色与金色培养次数均按 **6 次** 计算，蓝色按 **1 次** 计算；
- 表D「定位与使用建议」、表E 设计原则改为分点换行排版，提升可读性。

---

## 二、移动端适配（自动匹配设备）

同一份 HTML 同时服务 PC 与移动端，无需两套页面：

- **视口**：已声明 `viewport`（`width=device-width, initial-scale=1, viewport-fit=cover`）；
- **触发条件**：`@media (max-width: 820px), (pointer: coarse) and (max-width: 1024px)`，即窄窗口，或触屏设备（手机竖/横屏、平板）自动启用移动端布局；
- **表格卡片化**：每行变为一张卡片，单元格前自动带出列名（由内联脚本读取 `thead` 写入 `data-label`，无需手工维护）；表A 隐藏「序号」列；
- **筛选可用**：表头的可筛选列在移动端显示为胶囊按钮，下拉面板固定居中弹出并限宽 `78vw`；
- **实时跟随**：`matchMedia` 监听视口变化，旋转屏幕或缩放窗口时 `<html data-view="pc|mobile">` 同步更新；
- **直接打开**：PC 端布局保持原样，移动端规则全部包裹在媒体查询内，互不影响。

---

## 三、本地预览

页面为纯静态 HTML，无需构建、无需联网。任选其一：

```bash
# 方式 1：直接双击打开
index.html

# 方式 2：起一个本地静态服务（推荐，链接跳转行为与线上一致）
python -m http.server 8080
# 浏览器访问 http://localhost:8080/
```

---

## 四、部署到 GitHub Pages

仓库已内置 GitHub Actions 工作流 `.github/workflows/pages.yml`，推送到 `main` 分支即自动部署。

### 第 1 步：在 GitHub 新建空仓库

在 GitHub 网页端新建仓库，名称建议 `s2-fishing-guide`，**不要**勾选初始化 README / .gitignore / License（保持空仓库）。

### 第 2 步：推送本地仓库

```bash
cd s2-fishing-guide
git remote add origin https://github.com/<你的GitHub用户名>/s2-fishing-guide.git
git branch -M main
git push -u origin main
```

> 若本机已配置 SSH，可将地址换成 `git@github.com:<你的GitHub用户名>/s2-fishing-guide.git`。

### 第 3 步：开启 Pages

1. 打开仓库 **Settings → Pages**；
2. 在 **Build and deployment → Source** 选择 **GitHub Actions**；
3. 回到 **Actions** 页，等待 `Deploy static site to GitHub Pages` 工作流变绿；
4. 访问 `https://<你的GitHub用户名>.github.io/s2-fishing-guide/`。

<details>
<summary>备选：不使用 Actions 的分支部署</summary>

**Settings → Pages → Source** 选择 **Deploy from a branch**，分支选 `main`、目录选 `/ (root)`，保存后等待 1–2 分钟即可。此时可忽略 Actions 工作流的失败提示，或直接删除 `.github/workflows/pages.yml`。

</details>

### 后续更新

修改 `index.html` 或 `v2.html` 后：

```bash
git add -A
git commit -m "docs: 更新 V3 攻略内容"
git push
```

推送即自动重新部署，通常 1 分钟内生效。

---

## 五、目录结构

```text
s2-fishing-guide/
├─ index.html                  # V3.0 最新版（GitHub Pages 首页）
├─ v2.html                     # V2.0 归档版
├─ README.md                   # 本说明
├─ LICENSE                     # MIT 许可证
├─ .nojekyll                   # 关闭 Jekyll 处理，原样发布静态文件
├─ .gitattributes              # 统一 LF 换行符
├─ .gitignore
└─ .github/
   └─ workflows/
      └─ pages.yml             # GitHub Pages 自动部署工作流
```

页面之间已互相打通：V3 标题区的「旧版 V2.0」跳转到 `v2.html`，V2 标题区的「返回最新版 V3.0」跳回 `index.html`。

---

## 六、维护说明

### 修改「攻略更新时间」

时间戳为静态写死值，位于 `index.html` 与 `v2.html` 的标题区：

```html
<span class="meta-chip">📌 攻略更新：<b>2026-12-18 16:09:05</b></span>
```

每次发布新内容时手动改这一行即可。旁边的当前时间由 `#liveClock` 脚本每秒刷新，无需维护。

### 数据口径

- 鱼类总数 77 种：小型 26 / 中型 26 / 大型 15 / 特大 10，其中 29 种需融合产出；
- 品质口径：金色 2 种（遮天白鳇、蔽日黑鳇）；蓝色为鳅鱼、石斑鱼、燕鱼、鲫鱼、鲳鱼、鲤鱼、小丑鱼中的指定种；其余均为紫色；
- 培养次数：蓝色 1 次、紫色 6 次、金色按 6 次计（规则未明确给出时的暂定口径）；
- 增益：同类 2/4/6 条分别为生长效率 +5% / +15% / +30%；6+2（6 条紫或 6 紫 + 2 同种金）额外获得变异概率 +5%、融合概率 +5%；
- 具体鱼名、概率与次数请以游戏内实际界面为准。

---

## 七、许可

- **攻略内容与数据整理**：© 2026 Socra，采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh) 许可（署名、非商业性使用、相同方式共享）。
- **页面代码**：采用 [MIT](LICENSE) 许可。
- 本攻略为玩家整理内容，与腾讯及《王者荣耀世界》官方无关；游戏内数据与机制版权归原厂所有。
