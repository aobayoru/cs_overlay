# CS2 战队战术板

一个用于**战队赛训/比赛**的 CS2 战术板（静态网页）。作者（战术负责人）把每张地图的默认与各种战术写成 JSON 提交到仓库，站点默认展示这些内容；终端用户可以自由查看、切换地图/预设、播放演练，也可以**在自己浏览器里**新增/编辑/保存/导出预设——但这些改动**只保存在本机浏览器，不会上传、不影响其他用户**。

## 目录结构

```
.
├─ index.html            # 应用本体（单文件）
├─ data/                 # 作者维护的默认战术，每张地图一个 json
│  ├─ mirage.json
│  ├─ inferno.json
│  └─ ...
├─ mirage.png            # 各地图底图（与 index.html 同级）
├─ inferno.png
├─ ...
├─ .nojekyll             # 关闭 GitHub Pages 的 Jekyll 处理
└─ README.md
```

## 本地预览

浏览器直接用 `file://` 打开会**禁止读取本地 json**（`data/*.json` 拉不到）。请用一个本地服务器打开，例如：

```bash
# 任选其一，在本目录执行
python -m http.server 8080
# 或
npx serve .
```

然后访问 http://localhost:8080/ 。

## 部署到 GitHub Pages

1. 在 GitHub 新建一个**公开**仓库（免费账号的 Pages 需要公开仓库）。
2. 推送本目录：

   ```bash
   git init
   git add .
   git commit -m "init: CS2 战队战术板"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/<仓库名>.git
   git push -u origin main
   ```

3. 仓库 **Settings → Pages**：
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，目录选 `/ (root)`
   - 保存后等待 1~2 分钟，访问 `https://<你的用户名>.github.io/<仓库名>/`

> 更新战术：修改 / 新增 `data/<地图>.json` 并推送，稍等片刻线上即生效。

## 数据格式：`data/<地图>.json`

```jsonc
{
  "map": "mirage",
  // 可选：覆盖默认线型（省略则用内置默认值）
  "style": { "pathWidth": 3.5, "pathOpacity": 0.9, "utilWidth": 2.5, "utilOpacity": 0.9 },
  // 可选：设置选手角色/备注；id 必须是 T1-T5 / CT1-CT5，省略或留空则用内置空模板
  "players": [
    { "id": "T1", "side": "T",  "role": "突破手", "desc": "A1 控坡，信息位" },
    { "id": "CT1", "side": "CT", "role": "B 点主防", "desc": "白车交叉，开局丢 B 二楼前压火" }
  ],
  // 该地图的预设（战术）列表，按数组顺序显示为顶部标签
  "presets": [
    {
      "name": "默认开局",
      "data": {
        // 每名选手：nodes 为走位折线（至少 2 个点，[x,y] 坐标，范围 0-1000），
        // 两点相同表示「站在该点不动」
        "T1": { "nodes": [[834,356],[834,356]], "utils": [] },

        // 带道具示例：utils 里 anchor 表示「道具从第几个节点(t2)开始」，
        // to 表示落点(1，坐标同 nodes 的坐标系)
        "T2": {
          "nodes": [[866,356],[640,430],[520,300]],
          "utils": [
            { "type": "smoke", "name": "A 拱门烟", "anchor": 1, "to": [520,300] },
            { "type": "flash", "name": "打 A 闪",  "anchor": 2, "to": [500,290] }
          ]
        }
      }
    }
  ]
}
```

### 字段说明

| 字段 | 说明 |
| --- | --- |
| `map` | 地图 id，需与文件名一致（`mirage` / `inferno` / `dust2` / `ancient` / `anubis` / `nuke` / `overpass` / `vertigo` / `train` / `cache`） |
| `players` | 可选。选手身份（跨预设共享）。`id` 只能是 `T1`~`T5`、`CT1`~`CT5`；未列的会用空模板补齐 |
| `presets[].name` | 预设（战术）名称，显示在顶部标签 |
| `presets[].data[选手id].nodes` | 走位折线，`[[x,y], ...]`，坐标 0–1000（左上为 0,0）。两点相同 = 原地不动 |
| `presets[].data[选手id].utils[]` | 道具。`type`：`smoke` 烟 / `molly` 火 / `flash` 闪 / `he` 雷；`anchor`：从第几个节点开始（0 起）；`to`：落点坐标 |
| `style` | 可选。全局线型：`pathWidth`/`pathOpacity`（走位线）、`utilWidth`/`utilOpacity`（道具线） |

## 怎么快速产出 JSON（推荐）

在浏览器里用编辑模式把战术摆好 → 点右上角 **导出预设**（导出当前所选的单个预设）→ 把导出文件内容粘贴进 `data/<地图>.json` 的 `presets` 数组即可。手写也可以，参考上面的例子。

## 权限说明

本站是静态页面，没有后端。终端用户的所有改动（新增预设、编辑、保存）都写在**各自的浏览器 localStorage**，互不可见、也不会进入仓库。页面默认展示的内容 = 你提交到 `data/` 的 JSON。用户点「恢复默认」可回到你提交的默认战术。

> 注意：用户一旦在浏览器里点过「保存」，其本机就会以本机存档为准，之后仓库更新的默认不会自动覆盖（需用户点「恢复默认」）。这是刻意的：保证用户自己的编辑不会莫名丢失。
