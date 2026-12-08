# HawthornCat-Presentation

静态展示站：首页是一个分类目录，链接数据从 `json/links.json` 读取，内容放在 `web/` 下。

## 结构

```
index.html              首页（读取 JSON 并渲染目录）
json/links.json         链接数据，唯一需要手动维护的文件
web/                    具体页面/作品，按需要建子目录
vercel.json             Vercel 静态部署配置
```

## 本地预览

不要直接双击打开 `index.html`——浏览器会禁止 `file://` 读取 JSON。在项目根目录启动静态服务器：

```bash
python3 -m http.server 8000
```

然后访问 <http://localhost:8000>。

## 添加链接

编辑 `json/links.json`：

```json
{
  "site": {
    "title": "站点标题",
    "description": "首页简介，可留空",
    "footer": "页脚文字，可留空"
  },
  "categories": [
    {
      "name": "栏目名称",
      "description": "栏目简介，可留空",
      "links": [
        {
          "title": "链接标题",
          "description": "链接简介，可留空",
          "url": "web/ppt/example.html",
          "tag": "HTML"
        }
      ]
    }
  ]
}
```

说明：

- `url` 用相对项目根目录的路径（如 `web/xxx/index.html`），是不带前导 `/` 的相对地址；填完整 `https://` 地址则视为外链，自动新标签页打开。
- `tag` 可留空，默认显示 `LINK`。
- 新增栏目就往 `categories` 数组里追加对象；栏目顺序即首页顺序。

## 部署到 Vercel

仓库根目录导入 Vercel 即可，框架选 **Other / 静态站点**，构建命令留空，输出目录填 `.`（根目录）。推送到 `main` 会自动重新部署。
