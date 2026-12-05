# MDUI 主题自定义变量

本文列出 MDUI 手机版主题当前实际读取的全部主题自定义变量。

## 配置位置

后台 → 界面 → 风格管理 → 编辑 MDUI 主题 → 自定义变量。

- 变量名不区分大小写，Discuz 会统一转换，但建议按本文的小写写法填写。
- 修改后如页面未立即更新，请在后台更新缓存；开发环境可删除 `data/template` 中对应的模板编译缓存。
- 未列出的 Discuz 内置基础字段（如 `styleimgdir`）通常不应随意修改。

## 变量一览

| 变量名                    | 用途                   | 默认值       |
| ---------------------- | -------------------- | --------- |
| `mdui_color`           | MDUI 主题主色            | `#2B7ACD` |
| `mdui_resource`        | MDUI 核心 CSS、JS 的加载来源 | `local`   |
| `mdui_icons`           | Material Icons 图标字体来源 | `google`  |
| `mdui_my_diy`          | “我的”页底部的静态导航模块       | 空         |
| `mdui_nav`             | 侧边栏自定义导航（每行一条）       | 内置九项（见下文）  |
| `mdui_addcss`          | 全站额外 CSS             | 空         |
| `mdui_head`            | 全站 `<head>` 自定义代码    | 空         |
| `mdui_footer`         | 全站 footer 自定义代码      | 空         |
| `mdui_fonts`          | 全站自定义字体 CSS 链接（每行一个） | 空         |
| `mdui_ladyload`       | 图片懒加载开关             | 空（关闭）     |
| `mdui_extlink`        | 站外链接点击提示开关          | 空（关闭）     |
| `mdui_extlink_white`  | 站外链接提示白名单（每行一个域名） | 空         |
| `mdui_thread_autoload` | 主题帖页自动加载下一页          | 空（关闭）     |
| `mdui_block_cache`    | 门户首页 DIY 模块缓存时间（秒）    | `30`      |

***

## `mdui_color`：主题主色

控制 MDUI 的主色，并同步写入浏览器的 `theme-color`。

### 值格式

填写六位十六进制颜色值。

```text
#2B7ACD
```

### 示例

```text
变量名：mdui_color
变量值：#6750A4
```

### 注意

- 必须填写六位十六进制颜色值；不要填写 CSS 变量声明、RGB/HSL、颜色名称、分号或 `<style>` 标签。
- 空值时主题会回退为 `#2B7ACD`。

***

## `mdui_resource`：MDUI 核心资源来源

决定 MDUI `mdui.css` 与 `mdui.global.js` 从本地还是指定 CDN 加载。

### 可用值

| 变量值             | 资源来源                              |
| --------------- | --------------------------------- |
| `local`         | 主题本地 `template/MDUI/static`，默认且推荐 |
| `cdn`           | 兼容旧值，等同于 `unpkg`                  |
| `unpkg`         | `https://unpkg.com`               |
| `jsdelivr`      | `https://cdn.jsdelivr.net`        |
| `jsdmirror_com` | `https://cdn.jsdmirror.com`       |
| `jsdmirror_cn`  | `https://cdn.jsdmirror.cn`        |

所有外部 CDN 均固定使用 MDUI `2.1.5`，以匹配主题当前组件版本。

### 示例

使用本地资源：

```text
变量名：mdui_resource
变量值：local
```

使用 jsDelivr：

```text
变量名：mdui_resource
变量值：jsdelivr
```

使用 jsdmirror.cn：

```text
变量名：mdui_resource
变量值：jsdmirror_cn
```

### 注意

- 除以上值以外的任意值都会回退为本地资源。
- 图标字体、主题业务样式 `style.css`、Discuz 公共脚本始终从本地加载，不会随该变量切换。
- 生产环境优先使用 `local`；选择 CDN 前应确认客户端网络可访问对应域名。

***

## `mdui_icons`：Material Icons 图标字体来源

决定 Material Icons 图标字体 CSS 从本地还是指定 CDN 加载。移动版与桌面版共用此设置。

### 可用值

| 变量值             | 资源来源                              |
| --------------- | --------------------------------- |
| `google`        | Google Fonts 的 Material Icons，默认走 `gstatic.aby.pub` 国内镜像 |
| `local`         | 主题本地 `template/MDUI/static/icons` |
| `cdn`           | 兼容旧值，等同于 `unpkg`                  |
| `unpkg`         | `https://unpkg.com`               |
| `jsdelivr`      | `https://cdn.jsdelivr.net`        |
| `jsdmirror_com` | `https://cdn.jsdmirror.com`       |
| `jsdmirror_cn`  | `https://cdn.jsdmirror.cn`        |
| `https://…`     | 任意以 `https://` 开头的自定义 CSS 链接      |

未填写（空值）时按 `google` 处理，默认请求 `https://gstatic.aby.pub/icon?family=Material+Icons&display=block`（Google Fonts 国内镜像，字体文件同样指向 `gstatic.aby.pub`）。所有外部 CDN 均固定使用 `material-icons@1.13.14` 的 `iconfont/material-icons.css`，包含与本地一致的 5 种图标字体（Filled、Outlined、Round、Sharp、Two Tone）。

`icons/material-icons-base.css` 始终加载，只提供 `.material-icons` 等类名定义；本地字体 `icons/material-icons.css` 仅在 `mdui_icons=local` 或外部来源重试 10 次仍失败时加载，正常成功时不会请求本地字体，避免重复下载。

外部来源由 `static/icons/icon-font-loader.js` 加载：

- 加载失败会自动重试，最多请求 10 次，第 10 次失败后停止并加载本地字体兜底。
- 加载成功后写入 `localStorage`，后续页面加载直接引用，不再重复探测与重试。
- `google` 来源（Google 官方与 `gstatic.aby.pub` 镜像）会额外探测 CSS 中的字体文件：CSS 能加载但字体文件不可用同样视为失败。

### 示例

使用 Google Fonts 镜像（默认）：

```text
变量名：mdui_icons
变量值：google
```

改用 Google 官方源：

```text
变量名：mdui_icons
变量值：https://fonts.googleapis.com/icon?family=Material+Icons&display=block
```

使用本地图标字体：

```text
变量名：mdui_icons
变量值：local
```

使用 jsDelivr：

```text
变量名：mdui_icons
变量值：jsdelivr
```

使用自定义 CDN：

```text
变量名：mdui_icons
变量值：https://example.com/material-icons.css
```

### 注意

- 变量名不区分大小写，Discuz 会统一转换，但建议按本文的小写写法填写。
- 自定义链接必须以 `https://` 开头；除 `local` 与内置 CDN 值外，其余值都按 `google` 处理。
- 该变量只影响图标字体，不影响 MDUI 核心资源，请与 `mdui_resource` 分开配置。
- 默认使用 Google Fonts 的 `gstatic.aby.pub` 国内镜像；海外环境如需官方源，可填写 `https://fonts.googleapis.com/icon?family=Material+Icons&display=block`。镜像不可达时会在重试 10 次后回退本地字体，图标不会消失。

***

## `mdui_my_diy`：“我的”页静态导航模块

在“我的”页的积分、任务、勋章、道具等导航项之后追加静态 HTML。变量为空时整个模块不渲染，不会留下空白。

### 值格式

填写合法的 MDUI/HTML 片段。推荐使用一个或多个 `mdui-list-item`。

### 单个入口示例

```html
<mdui-list-item icon="shopping_bag" data-href="home.php?mod=space&do=shop" rounded>
    我的商城
</mdui-list-item>
```

### 多个入口示例

```html
<mdui-list-item icon="event" data-href="plugin.php?id=example:event" rounded>
    活动中心
</mdui-list-item>
<mdui-list-item icon="redeem" data-href="plugin.php?id=example:exchange" rounded>
    兑换中心
</mdui-list-item>
```

### 与原导航分隔

在第一个入口前加入分割线：

```html
<mdui-divider style="margin:.5rem 0"></mdui-divider>
<mdui-list-item icon="shopping_bag" data-href="home.php?mod=space&do=shop" rounded>
    我的商城
</mdui-list-item>
```

只保留留白、不显示线：

```html
<div style="height:.5rem"></div>
<mdui-list-item icon="shopping_bag" data-href="home.php?mod=space&do=shop" rounded>
    我的商城
</mdui-list-item>
```

### 常用图标

可以修改 `icon` 属性，常用值包括：

| 图标值                   | 适用场景  |
| --------------------- | ----- |
| `shopping_bag`        | 商城、购买 |
| `event`               | 活动    |
| `redeem`              | 兑换    |
| `card_giftcard`       | 福利、礼包 |
| `storefront`          | 店铺    |
| `confirmation_number` | 卡券    |
| `extension`           | 插件功能  |
| `help`                | 帮助中心  |

### 注意

- `data-href` 使用站内链接时，主题会统一接管点击跳转；也可以直接写 `href`。
- 变量内容会原样输出，因此仅限可信任的管理员编辑，勿粘贴来源不明的脚本或 HTML。
- 不要再嵌套一层 `<mdui-list>`，因为插槽已经位于现有列表内部。

***

## `mdui_nav`：侧边栏自定义导航

控制侧边栏（抽屉）导航列表的内容，替换 Discuz 后台的导航设置。变量为空时使用主题内置的默认九项。

### 值格式

每行一条，格式为「名称|链接|图标」，图标为 Material Icons 名称，可省略：

```text
名称|链接|图标
```

### 内置默认值

变量留空时，侧边栏显示以下九项：

```text
首页|portal.php?mod=index|home
论坛|forum.php|forum
导读|forum.php?mod=guide&view=newthread|menu_book
圈子|group.php?mod=index|groups
日志|home.php?mod=space&do=blog|article
记录|home.php?mod=space&do=doing|edit_note
勋章|home.php?mod=medal|workspace_premium
任务|home.php?mod=task|task_alt
道具|home.php?mod=magic|auto_awesome
```

### 自定义示例

```text
首页|portal.php?mod=index|home
论坛|forum.php|forum
商店|plugin.php?id=shop:index|storefront
```

### 注意

- 填写该变量后完全覆盖侧边栏导航，后台「界面 → 导航设置」不再影响侧边栏；可同时保留后台导航用于桌面版。
- 链接以 `http://` 或 `https://` 开头时自动新窗口打开，站内链接当前窗口跳转。
- 空行、缺少名称或缺少链接的行会被忽略。
- 图标名称必须是 Material Icons 的合法名称，写错时图标不显示但文字正常。
- 修改后如侧边栏未更新，请更新缓存或清理模板编译缓存。

***

## `mdui_fonts`：全站自定义字体

每行填写一个字体 CSS 的完整 `http://` 或 `https://` 链接，主题会在所有手机版页面的 `<head>` 中自动生成对应的样式表引用；空行和非 HTTP(S) 内容会忽略。

示例：

```text
https://fonts.googleapis.com/css2?family=Noto+Sans+SC:wght@400;500;700&display=swap
https://cdn.example.com/fonts/my-font.css
```

该变量仅负责加载字体文件；要将字体应用到页面，请在 `mdui_addcss` 中写相应的 `font-family` 规则。

## `mdui_head` / `mdui_footer`：全站自定义代码

`mdui_head` 的内容会原样输出到所有手机版页面的 `</head>` 前，`mdui_footer` 的内容会原样输出到公共页脚开始位置，适合放置可信任的全站 HTML、CSS 或 JavaScript 代码。

只允许管理员填写可信内容，不要粘贴来源不明的代码；如果只需要追加 CSS，请继续使用 `mdui_addcss`。

***

## `mdui_extlink` / `mdui_extlink_white`：站外链接提示

`mdui_extlink` 填 `1` 启用。启用后，点击 `http` / `https` 站外链接会先弹窗，深色区域显示完整地址，并提供取消、复制、确定。链接的 `href` 不改。

当前页面域名不提示。白名单按域名后缀匹配，一行一个：填写 `111.cn` 时，`111.cn`、`123.111.cn`、`1.1.123.cn` 都不提示。`www.` 前缀会忽略。

留空或非 `1` 即关闭。修改后请更新缓存。

## `mdui_addcss`：全站额外 CSS

向 MDUI 手机端所有页面的 `<head>` 注入额外 CSS，适合少量主题微调。

### 值格式

直接填写 CSS 规则，不要添加 `<style>` 标签。

### 示例

将全局圆角调大：

```css
mdui-card {
    border-radius: 1.25rem;
}
```

隐藏某个自定义导航入口：

```css
.mdui-mycenter-list mdui-list-item[data-href="plugin.php?id=example:event"] {
    display: none;
}
```

### 注意

- 该变量会原样输出到页面内的 `<style>` 标签，只应填写 CSS。
- 不要填写 `<script>`、`<style>` 或不可信内容。
- 需要较大规模或长期维护的样式，应改写主题本地 `static/style.css`，不要堆积在该变量中。

***

## `mdui_ladyload`：图片懒加载开关

启用后，帖子内容图片、版块帖子封面、导读与圈子列表缩略图、图片排行榜等滚动密集区域的图片会带上原生 `loading="lazy"` 属性，由浏览器在图片即将进入视口时才加载，减少首屏流量与请求数。

### 启用方法

变量值任意非空内容即启用，推荐填 `1`：

```text
变量名：mdui_ladyload
变量值：1
```

### 注意

- 留空即关闭（默认），关闭时页面不输出任何懒加载属性。
- 使用的是浏览器原生懒加载（`loading="lazy"`），无额外 JavaScript；低端内核不支持该属性时会自动退化为立即加载，不影响显示。
- 头像与小图标（表情、图章等）不参与懒加载。
- 修改后如未生效，请清理模板编译缓存。

***

## `mdui_block_cache`：门户首页 DIY 模块缓存时间

控制门户首页（portal.php）手机版中，幻灯片、头条、热帖、最新回复、精华帖子、最新帖子这六个「论坛帖子」类 DIY 模块的数据缓存时长（秒）。

### 值格式

填写正整数秒数，默认已填入 `30`。

```text
变量名：mdui_block_cache
变量值：30
```

### 特殊值

| 变量值    | 含义                                       |
| ------ | ---------------------------------------- |
| 留空     | 回退为默认 `30` 秒                            |
| `0`    | 不缓存：每次访问都即时重建全部帖子模块（数据最实时，但每次请求多出约 60 条 SQL 写查询，高并发下会显著拖慢首页，仅调试时使用） |
| 正整数    | 模块数据超过该秒数后，由下一个请求触发重建（受 Discuz 进程锁节流，同一时刻只有一个请求在重建，其余请求继续使用旧数据，不会阻塞） |

### 注意

- 该变量只影响门户首页的帖子类 DIY 模块；后台 DIY 保存时所有模块仍会立即刷新，不受此值影响。
- 官方推荐的默认值 `30` 在保证首页约 0.03 秒响应的同时，数据最多延迟 30 秒。
- 修改后需要更新缓存（后台 → 工具 → 更新缓存）才会生效，因为主题变量会缓存进 `style_default` 系统缓存。
- 高并发站点请勿长期使用 `0`。

***

## 主题基础字段（通常无需修改）

以下字段属于 Discuz 主题的基础配置，不是本主题新增功能变量：

| 字段             | 当前值                    | 说明               |
| -------------- | ---------------------- | ---------------- |
| `styleimgdir`  | `template/MDUI/static` | 主题静态资源目录         |
| `imgdir`       | `template/MDUI/static` | 主题图片目录           |
| `font`         | 系统字体栈                  | Discuz 样式基础字体设置  |
| `fontsize`     | `14px/1.5`             | Discuz 样式基础字号与行高 |
| `contentwidth` | `100%`                 | Discuz 样式基础内容宽度  |

