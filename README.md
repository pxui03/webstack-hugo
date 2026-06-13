# Bluqra WebStack

一个基于 Hugo 的静态网址导航站，适合整理常用网站、开发资源和个人收藏，并可部署到 GitHub 或 Cloudflare Pages。

## 项目说明

这个项目当前主要维护以下内容：

- 常用网站导航
- 分类图标和站点图标
- 站点名称、背景图、网站图标
- 静态文件生成与部署

## 目录结构

- `data/webstack.yml`：网站分类和网站列表
- `config.toml`：站点基础配置
- `themes/WebStack-Hugo/static/assets/images/logos/`：本地图标目录
- `public/`：生成后的静态文件目录

## 本地运行

进入项目目录：

```powershell
cd F:\www\WebStack
```

启动本地预览：

```powershell
.\hugo.exe server --bind 127.0.0.1 --port 1313
```

浏览器打开：

[http://127.0.0.1:1313](http://127.0.0.1:1313)

## 添加网站

编辑文件：

[`data/webstack.yml`](/F:/www/WebStack/data/webstack.yml)

### 新增网站示例

```yml
- taxonomy: 搜索入口
  icon: fas fa-search
  list:
    - term: 常用搜索
      links:
        - title: 百度
          logo: https://favicon.im/baidu.com
          url: https://www.baidu.com/
          description: 中文搜索引擎
```

在 `links:` 下继续添加网站：

```yml
        - title: 新网站名称
          logo: https://favicon.im/example.com
          url: https://www.example.com/
          description: 这里写一句简介
```

字段说明：

- `title`：网站名称
- `logo`：图标地址
- `url`：网站链接
- `description`：网站简介

## 新增分类

可以直接在 `data/webstack.yml` 中添加一个分类：

```yml
- taxonomy: 个人网站
  icon: fas fa-id-badge
  list:
    - term: 我的收藏
      links:
        - title: 示例站点
          logo: https://favicon.im/example.com
          url: https://www.example.com/
          description: 示例说明
```

## 分类图标配置

分类图标就在 `data/webstack.yml` 里配置：

```yml
icon: fas fa-id-badge
```

这里使用的是 Font Awesome 5 图标类名，例如：

- `fas fa-id-badge`
- `fas fa-globe`
- `fas fa-user`
- `fas fa-laptop-code`
- `fas fa-map-marked-alt`

## 网站图标配置

优先推荐直接使用：

```text
https://favicon.im/域名
```

例如：

```text
https://favicon.im/zhihu.com
https://favicon.im/douban.com
https://favicon.im/deepseek.com
```

如果在线图标不正常，可以把 `.svg` 或 `.png` 文件放到：

[`themes/WebStack-Hugo/static/assets/images/logos/`](/F:/www/WebStack/themes/WebStack-Hugo/static/assets/images/logos)

然后这样引用：

```yml
logo: assets/images/logos/your-icon.svg
```

## 提交到 GitHub

查看变更：

```powershell
git status
```

添加修改：

```powershell
git add .
```

提交：

```powershell
git commit -m "update navigation"
```

推送：

```powershell
git push origin master:main
```

如果你本地分支已经是 `main`，可以直接：

```powershell
git push origin main
```

## 生成静态文件

执行：

```powershell
.\hugo.exe --cleanDestinationDir
```

生成结果输出到：

[`public/`](/F:/www/WebStack/public)

这个目录就是最终部署文件。

## 部署到 Cloudflare Pages

### 方式一：连接 GitHub 自动部署

在 Cloudflare Pages 中连接 GitHub 仓库，构建参数填写：

- Framework preset: `Hugo` 或 `None`
- Build command: `hugo`
- Build output directory: `public`

如果需要指定 Hugo 版本，可以添加环境变量：

- `HUGO_VERSION=0.147.8`

### 方式二：手动上传静态文件

先本地生成：

```powershell
.\hugo.exe --cleanDestinationDir
```

然后上传 `public` 目录中的全部文件。

## 推荐维护流程

1. 修改 `data/webstack.yml`
2. 本地运行 `.\hugo.exe server --bind 127.0.0.1 --port 1313`
3. 检查页面效果
4. 执行 `.\hugo.exe --cleanDestinationDir`
5. 执行 `git add .`
6. 执行 `git commit -m "update navigation"`
7. 执行 `git push origin master:main`
8. 等待 Cloudflare 自动部署

## 常见问题

### 修改后页面没变化

检查以下内容：

- 是否修改了 `data/webstack.yml`
- 本地预览服务是否已启动
- 浏览器是否已刷新
- YAML 缩进是否正确

### 图标不显示

检查以下内容：

- `logo` 地址是否可访问
- 域名是否写错
- 本地图标路径是否正确

### GitHub 推送失败

可先检查：

```powershell
git status
git remote -v
```

如果是认证问题，优先使用已配置好的 SSH 推送。

### Cloudflare 部署后样式异常

通常检查：

- 输出目录是否为 `public`
- 构建命令是否为 `hugo`
- 上传内容是否来自 `public`
- 是否命中了旧缓存
