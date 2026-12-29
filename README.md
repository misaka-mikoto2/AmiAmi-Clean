# AmiAmi Clean Grid

**把 AmiAmi 日本站的商品列表排成更紧凑的网格。** 宽屏并排看五件商品，小窗口自动减到两列。保留站内搜索、筛选、排序和分页。

[安装 UserCSS](https://raw.githubusercontent.com/misaka-mikoto2/AmiAmi-Clean/main/AmiAmi-Clean.user.css) · [查看样式](AmiAmi-Clean.user.css) · v1.0.1

## 安装

1. 安装 [Stylus](https://add0n.com/stylus.html)，再点击上面的 UserCSS 链接并确认安装。
2. 如果只看到 CSS 文本，在 Stylus 管理页新建 UserCSS 样式，粘贴全文并保存。
3. 刷新 [AmiAmi 日本站商品列表](https://slist.amiami.jp/top/search/)。如果布局异常，先停用其他修改该站布局的样式。关闭本样式即可恢复。

| 测试窗口宽度 | 每行商品 |
| --- | --- |
| 1920 px | 5 |
| 1440 px | 4 |
| 1024 px | 3 |
| 768、390、320 px | 2 |

以上为本地模拟列表的测试结果。样式隐藏部分宣传位，商品图片和库存信息仍由原站提供。修改样式顶部的 `--ami-surface` 与 `--ami-panel` 可调整面板透明度。将 rgba 最后一项设为 1 即为不透明。

## 日本語

AmiAmi 日本サイトの商品一覧を、画面幅に合わせて 2〜5 列で表示します。Stylus をインストールした後、[スタイルを追加](https://raw.githubusercontent.com/misaka-mikoto2/AmiAmi-Clean/main/AmiAmi-Clean.user.css)して一覧ページを再読み込みしてください。検索・絞り込み・並べ替えはそのまま使えます。注文画面や決済画面には適用されません。

## English

Install Stylus, [add the style](https://raw.githubusercontent.com/misaka-mikoto2/AmiAmi-Clean/main/AmiAmi-Clean.user.css), then reload a Japanese AmiAmi listing. The grid adjusts from two to five columns. Disable it in Stylus to restore the original layout.

This unofficial stylesheet only applies to pages under `https://slist.amiami.jp/top/search/`. It contains no scripts or external assets.

## 支持项目

欢迎点 Star 或在 [Issues](https://github.com/misaka-mikoto2/AmiAmi-Clean/issues) 反馈问题。请附浏览器版本和复现步骤，发布前遮住账号、私信、订单与私人链接。

<!-- funding: reserved -->

## 许可

[MIT License](LICENSE)
