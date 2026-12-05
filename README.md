# 简单导航

一个纯静态的网址导航站：前台 `index.html` 显示分类卡片与搜索框，后台 `admin.html` 在浏览器里直接改数据并写回文件。没有构建步骤、没有依赖、没有服务端（可选 Cloudflare Worker 做云端存储）。

当前数据规模：**12 个分类、226 条链接、44 个搜索引擎**。

---

## 一、目录结构

```text
简单导航/
├── index.html              前台（对外访问的就是它）
├── admin.html              后台（浏览器内编辑数据）
├── 404.html                404 页（带加载动画，静态托管可选用）
├── cloudflare/
│   ├── worker.js           Worker：KV 读写后端（GET/PUT /<key>）
│   └── wrangler.toml       Worker 部署配置
├── CNAME                   自定义域名指向（432600.xyz）
├── README.md               本文件
└── _原版基线/               上游原版与历史备份，不参与部署
```

部署时最少只需要 `index.html` 和 `admin.html`，要 404 页再加 `404.html`；用 KV 存储时把 `cloudflare/` 一起部署。

---

## 二、快速开始

**本地直接看**：双击 `index.html` 即可，内置数据立即渲染，不需要服务器。

**管理数据**：

1. 打开 `admin.html`，默认密码 `admin`（登录后右上角「修改登录密码」可改，密码以 SHA-256 哈希存在本地 localStorage）。
2. 选数据源（见第四节），载入 `index.html`。
3. 改完点底部「保存并写回」，前台刷新生效。

**部署到 GitHub Pages**：把 `index.html`、`admin.html`、`404.html`、`CNAME` 推到仓库，Settings → Pages 选分支即可。后台用「GitHub 仓库」模式管理，提交即触发重建。

**部署到 Cloudflare Pages**：直接上传静态文件，或连 GitHub 仓库自动构建；KV 方案见第五节。

---

## 三、前台功能（index.html）

**布局**：左侧分类菜单 + 右侧分类卡片（标题带主题色竖条与延伸分隔线），顶部搜索栏，右下角主题切换按钮。

**搜索**

- 44 个搜索引擎，点搜索框旁的按钮弹出引擎面板选择，默认取列表第一个。
- 输入即实时匹配**本地链接**：在搜索框下方浮层列出匹配项（匹配标题 / 描述 / 网址，标题命中优先，关键字高亮），点击直接打开对应站点；浮层底部还有「用当前引擎搜索」按钮。
- 回车行为：`localSearchFirst: true` 时先看本地有无匹配，有就展示浮层，没有再跳外部引擎；设为 `false` 则回车直接跳外部引擎。
- 引擎面板层级高于结果浮层（`.se` z-index 70 > `.lr` 60），且打开面板时会自动收起本地结果浮层，不会出现「面板被结果盖住点不到」的情况。

**导航**

- 侧栏点击分类平滑滚动到对应版块，滚动时自动高亮当前分类（scroll-spy）。
- 侧栏滚动时临时显示细滚动条，停止 500ms 后隐藏。
- 移动端（≤798px）顶部出现折叠菜单按钮，点分类后自动收起。

**主题**：三轮切换「跟随系统 → 亮色 → 暗色」，选择记在 `localStorage.themePref`，全部由 CSS 变量驱动。

**加载遮罩**：页面骨架先出来、数据还没到时会显示 `>>> LOADING - N%` 进度条与「正在热烈加载中」。进度到 90% 前由计时器推进（越接近越慢），真正的 100% 由数据加载完成回调 `NavLoader.done()` 触发；最少露脸 400ms，12 秒兜底强制放行；淡出后 `pointer-events: none`，不影响操作。颜色取自主题变量，深色模式自动适配。

---

## 四、后台功能（admin.html）

**三种数据源**（顶部标签切换，选择记在 `localStorage.adminSrc`）

| 数据源 | 适用 | 说明 |
| --- | --- | --- |
| 本机文件 | Chrome / Edge | File System Access API 直接读写 `index.html`，句柄存 IndexedDB，下次自动恢复 |
| GitHub 仓库 | 任意浏览器 | GitHub Contents API，填 `owner/repo`、分支、文件路径与 Personal Access Token |
| Cloudflare KV | 任意托管 | 走自建 Worker，填 Worker 地址 + 管理员密钥 + key（默认 `nav-data`） |

**左侧编辑面板**

- 添加分类：填名称，ID 留空自动生成（重名自动加后缀）
- 添加链接：选分类 + 名称 + 网址 + 描述
- 导入收藏夹：读 Chrome / Edge / Firefox / Safari 导出的书签 HTML，按书签文件夹生成分类（更深的层级合并进最近的分类），网址自动归一化判重（忽略协议、`www`、末尾斜杠、`utm_*` 等追踪参数），先预览再确认写入
- 添加搜索引擎：名称 + 查询地址（形如 `https://.../?q=`）
- 本地搜索：开关「搜索时优先显示本地链接」，写入 `NAV_SETTINGS.localSearchFirst`
- 修改登录密码

**右侧「管理已有」**

- 分类与链接都支持折叠、关键字过滤（分类名或链接任意字段命中即显示）
- 分类：改名、删除、置顶 / 置底 / 上移 / 下移
- 链接：编辑（名称 / 网址 / 描述）、删除、置顶 / 置底 / 上移 / 下移
- 列表与搜索引擎列表分标签页，顶部实时显示分类数、链接数、引擎数
- 所有改动先留在内存并标记「未保存」，点底部「保存并写回」才落盘：本机文件走 FSA，GitHub 走 API（带 sha 校验），KV 走 Worker PUT

---

## 五、数据结构与云端存储

`index.html` 里有三个全局量：

```js
var NAV_DATA_URL = '';          // 留空 = 用文件内置数据；填 Worker 地址则运行时拉取
var NAV_DATA = [
  { "id": "cat-常用", "name": "常用推荐", "links": [
      { "url": "https://example.com/", "title": "示例", "desc": "一句话描述" }
  ]}
];
window.SEARCH_ENGINES = [{ "name": "百度", "url": "https://www.baidu.com/s?wd=" }];
window.NAV_SETTINGS = { "localSearchFirst": true };
```

数据结构是**扁平的：分类里只有 `links`，没有子分类**，后台也不会写入嵌套字段。

**Cloudflare KV 方案**

1. `npm install -g wrangler` → `wrangler login`
2. `wrangler kv namespace create NAV_KV`，把输出的 id 填进 `cloudflare/wrangler.toml`
3. `wrangler secret put ADMIN_SECRET`（与后台「管理员密钥」一致）
4. `wrangler deploy`，得到形如 `https://nav-data-api.xxx.workers.dev` 的地址
5. 前台把 `var NAV_DATA_URL = ''` 改成该地址（运行时读 `/nav-data`）；后台切到「Cloudflare KV」填地址与密钥

Worker 接口：`GET /<key>` 公开读（CORS 全开，前台用），`PUT /<key>` 需 `Authorization: Bearer <ADMIN_SECRET>`（后台写回用），key 默认 `nav-data`。

---

## 六、安全与维护

- 后台密码只有前端校验（SHA-256 哈希存 localStorage），**不是真正的权限控制**。放到公网时请配合 Cloudflare Access、Basic Auth，或干脆不部署 `admin.html`。
- GitHub Token 存在 localStorage，建议只给该仓库 Contents 读写权限，用完可撤销。
- `wrangler.toml` 里的 `ADMIN_SECRET` 建议改用 `wrangler secret put`，不要提交明文。
- `CNAME` 里写的是 `432600.xyz`，换域名要相应修改或删除，否则 Pages 会绑定失败。
- `_原版基线/` 保留了上游原版文件与历史备份（含「保留二级分类」的两个版本），需要对比或回退时直接取。
- 语法自检（可选）：用 Node 把每段内联 `<script>` 交给 `new Function` 判一遍，能快速抓出括号或引号错误。

---

## 七、相对上游版本的改动

- 新增：本地链接搜索浮层、引擎面板与结果浮层的层级修复、44 个搜索引擎（原 26 个）、新的搜索框 placeholder 文案
- 新增：数据加载动画遮罩（`NavLoader`）、`NAV_SETTINGS` 配置块
- 新增：后台导入收藏夹、三种数据源、列表折叠与过滤、分类与链接的全套排序按钮
- 移除：二级分类（`children`）相关的前台渲染与侧栏子菜单、后台「添加子分类」面板、升降级与「调整归属」逻辑