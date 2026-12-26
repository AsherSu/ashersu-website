---
title: "从零搭建 Hugo 博客：Stack 主题、HTTPS、文章发布与项目卡片"
description: "记录 AsherSu 的博客从服务器部署、Stack 主题配置、HTTPS 接入，到文章、图片、侧边栏和 GitHub 项目卡片维护的完整过程。"
date: 2026-11-23T03:30:00+08:00
lastmod: 2026-11-23T03:30:00+08:00
draft: false
categories:
  - 工程实践
tags:
  - Hugo
  - Nginx
  - HTTPS
  - GitHub
  - 博客
toc: true
---

这篇文章记录本站从零部署到可持续维护的完整过程，包括 Hugo 安装、Stack 主题配置、Nginx 与 HTTPS、文章和图片发布、侧边栏页面，以及手动维护 GitHub 项目卡片。

文中的服务器地址、登录密码、证书私钥等信息均使用占位符。生产环境中不要把这些敏感信息写入文章、Git 仓库或公开脚本。

## 一、最终目录结构

本站的 Hugo 源码目录为：

```text
/var/www/hugo-site/
├── archetypes/
├── assets/
├── config/
├── content/
│   ├── page/
│   │   ├── about/
│   │   └── projects/
│   └── posts/
├── data/
│   └── projects.yaml
├── layouts/
│   └── _shortcodes/
│       └── project-cards.html
├── public/
├── static/
└── themes/
    └── hugo-theme-stack/
```

Nginx 直接提供 `public` 目录中的静态文件：

```text
/var/www/hugo-site/public
```

## 二、连接服务器并准备目录

使用 SSH 登录服务器：

```bash
ssh root@<服务器IP>
```

创建站点、备份和临时文件目录：

```bash
mkdir -p /var/www/hugo-site
mkdir -p /root/hugo-backups
mkdir -p /tmp/hugo-upload
```

建议在每次修改前创建备份：

```bash
tar -czf "/root/hugo-backups/hugo-site-$(date +%Y%m%d-%H%M%S).tar.gz" \
  -C /var/www hugo-site
```

## 三、本地下载并上传 Hugo

为了避免服务器直接访问下载站点，可以在本地下载 Hugo Extended，再上传到服务器。Stack 主题需要 Extended 版本来编译 SCSS。

本地上传示例：

```bash
scp hugo_extended_<版本号>_linux-amd64.tar.gz root@<服务器IP>:/tmp/hugo-upload/
```

服务器安装：

```bash
cd /tmp/hugo-upload
tar -xzf hugo_extended_<版本号>_linux-amd64.tar.gz
install -m 0755 hugo /usr/local/bin/hugo
hugo version
```

确认输出中包含 `extended`，然后创建站点：

```bash
hugo new site /var/www/hugo-site --force
```

## 四、安装 Stack 主题

主题仓库为 `CaiJimmy/hugo-theme-stack`。同样可以在本地下载后上传，避免服务器直接下载。

本地准备主题压缩包：

```bash
git clone https://github.com/CaiJimmy/hugo-theme-stack.git
tar -czf hugo-theme-stack.tar.gz hugo-theme-stack
scp hugo-theme-stack.tar.gz root@<服务器IP>:/tmp/hugo-upload/
```

服务器解压：

```bash
mkdir -p /var/www/hugo-site/themes
tar -xzf /tmp/hugo-upload/hugo-theme-stack.tar.gz \
  -C /var/www/hugo-site/themes
```

在站点配置中指定主题、域名和标题：

```toml
baseURL = "https://ashersu.cn/"
languageCode = "zh-cn"
title = "AsherSu的博客"
theme = "hugo-theme-stack"
```

实际配置项可以参考主题自带的 `exampleSite`，再根据需要精简。不要直接复制自己不理解的配置。

## 五、配置侧边栏菜单

Stack 主题会根据菜单权重排序。权重越小，位置越靠前。

本站的自定义菜单顺序为：

```text
搜索：-60
项目：-55
关于我：-50
```

“项目”因此会显示在“关于我”上方。页面的 Front Matter 示例：

```yaml
---
title: "项目"
menu:
  main:
    weight: -55
    params:
      icon: brand-github
---
```

关于我页面使用更大的权重：

```yaml
---
title: "关于我"
menu:
  main:
    weight: -50
    params:
      icon: user
---
```

## 六、配置 Nginx

安装 Nginx 后，为域名创建站点配置：

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name ashersu.cn www.ashersu.cn;

    return 301 https://ashersu.cn$request_uri;
}

server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name ashersu.cn www.ashersu.cn;

    root /var/www/hugo-site/public;
    index index.html;

    ssl_certificate     /etc/nginx/ssl/ashersu.cn/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/ashersu.cn/private.key;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

检查并重新加载：

```bash
nginx -t
systemctl reload nginx
```

## 七、安装 HTTPS 证书

证书压缩包通常包含证书链和私钥。先在本地确认文件，再上传到服务器：

```bash
scp cert.zip root@<服务器IP>:/tmp/hugo-upload/
```

服务器端创建仅限管理员访问的目录：

```bash
mkdir -p /etc/nginx/ssl/ashersu.cn
chmod 700 /etc/nginx/ssl/ashersu.cn
```

解压后，将证书链和私钥复制到固定位置：

```bash
install -m 0644 fullchain.pem /etc/nginx/ssl/ashersu.cn/fullchain.pem
install -m 0600 private.key /etc/nginx/ssl/ashersu.cn/private.key
```

不同证书服务商的文件名可能不同，应以压缩包内的说明为准。部署后检查：

```bash
nginx -t
systemctl reload nginx
curl -I https://ashersu.cn/
curl -I https://www.ashersu.cn/
```

证书到期前需要续签并替换文件。替换后必须再次执行 `nginx -t`。

## 八、发布第一篇文章

推荐使用 Page Bundle，让文章和图片放在同一个目录：

```text
content/posts/my-first-post/
├── index.md
├── cover.jpg
└── architecture.png
```

创建文章：

```bash
cd /var/www/hugo-site
hugo new content posts/my-first-post/index.md
```

文章头部示例：

```yaml
---
title: "文章标题"
description: "用于列表页和搜索结果的简短说明"
date: 2026-11-23T10:30:00+08:00
lastmod: 2026-11-23T10:30:00+08:00
draft: false
categories:
  - Java
tags:
  - Spring
  - 分布式系统
toc: true
---
```

正文直接使用 Markdown：

```markdown
## 问题背景

这里填写文章正文。

## 实现方案

这里填写代码、架构和验证过程。
```

`draft: false` 表示正式发布；设置为 `true` 时，正常构建不会发布这篇文章。

## 九、文章中添加图片

把图片放在文章的目录内：

```text
content/posts/my-first-post/architecture.png
```

然后使用相对路径：

```markdown
![系统架构图](architecture.png)
```

封面图也可以放在文章目录中：

```yaml
image: cover.jpg
```

建议：

1. 图片文件名使用小写英文、数字和连字符。
2. 上传前压缩图片，避免单张图片过大。
3. 截图优先使用 WebP 或压缩后的 PNG。
4. 照片优先使用 JPEG 或 WebP。
5. 为图片填写有意义的说明文字。

## 十、构建并发布文章

在服务器执行：

```bash
cd /var/www/hugo-site
hugo --gc --minify
```

该命令会重新生成 `public` 目录。构建完成后检查：

```bash
nginx -t
curl -I https://ashersu.cn/
curl -I https://ashersu.cn/posts/my-first-post/
```

如果需要在发布前预览草稿：

```bash
hugo server -D --bind 0.0.0.0
```

生产服务器不建议长期暴露 Hugo 开发服务。日常发布仍应使用静态构建结果和 Nginx。

## 十一、修改或删除文章

修改文章后重新构建：

```bash
vim /var/www/hugo-site/content/posts/my-first-post/index.md
cd /var/www/hugo-site
hugo --gc --minify
```

删除文章时先创建备份，再删除整个 Page Bundle：

```bash
tar -czf "/root/hugo-backups/my-first-post-$(date +%Y%m%d-%H%M%S).tar.gz" \
  -C /var/www/hugo-site/content/posts my-first-post

rm -rf /var/www/hugo-site/content/posts/my-first-post
cd /var/www/hugo-site
hugo --gc --minify
```

执行删除命令前必须再次核对绝对路径，避免误删其他文章。

## 十二、维护“关于我”页面

页面位置：

```text
content/page/about/index.md
```

可以在此维护邮箱和 GitHub 地址：

```markdown
## 联系方式

- 邮箱：suhuilong922@gmail.com
- GitHub：https://github.com/AsherSu
```

修改后执行：

```bash
cd /var/www/hugo-site
hugo --gc --minify
```

## 十三、GitHub 项目卡片的实现

项目展示拆分为三部分：

```text
content/page/projects/index.md
data/projects.yaml
layouts/_shortcodes/project-cards.html
```

职责分别是：

1. `index.md`：定义“项目”页面和侧边栏菜单。
2. `projects.yaml`：保存手动维护的项目数据。
3. `project-cards.html`：负责卡片布局、图标、响应式样式和暗色模式。

项目页面调用短代码：

```markdown
{{</* project-cards */>}}
```

短代码读取 `hugo.Data.projects`，因此项目数据和页面布局互不耦合。以后新增项目时不需要修改 HTML。

## 十四、手动增加 GitHub 项目

编辑：

```text
/var/www/hugo-site/data/projects.yaml
```

追加一个项目：

```yaml
- name: "Spring Framework"
  repository: "AsherSu/spring-framework"
  description: "Spring Framework 源码仓库，用于学习核心框架设计与实现。"
  language: "Java"
  url: "https://github.com/AsherSu/spring-framework"
```

增加第二个项目时继续追加：

```yaml
- name: "项目名称"
  repository: "AsherSu/仓库名称"
  description: "说明项目解决了什么问题，以及使用了哪些核心技术。"
  language: "Java"
  url: "https://github.com/AsherSu/仓库名称"
```

保存并重新构建：

```bash
cd /var/www/hugo-site
hugo --gc --minify
curl -I https://ashersu.cn/projects/
```

项目卡片会自动适配桌面端和移动端，也会跟随 Stack 主题的明暗模式。

## 十五、推荐的日常发布流程

每次发布文章可以遵循以下顺序：

```bash
# 1. 创建备份
tar -czf "/root/hugo-backups/before-publish-$(date +%Y%m%d-%H%M%S).tar.gz" \
  -C /var/www hugo-site

# 2. 创建或上传文章目录
mkdir -p /var/www/hugo-site/content/posts/<文章目录>

# 3. 检查 Front Matter
# 确认 title、date、draft、categories 和 tags

# 4. 构建
cd /var/www/hugo-site
hugo --gc --minify

# 5. 检查 Nginx
nginx -t

# 6. 检查线上页面
curl -I https://ashersu.cn/
curl -I https://ashersu.cn/posts/<文章目录>/
```

如果构建失败，不要覆盖配置或批量删除文件。先根据 Hugo 输出定位具体 Markdown、YAML 或模板错误。

## 十六、常见问题

### 1. 新文章没有显示

重点检查：

```text
draft 是否为 false
date 是否设置成了未来时间
文章是否位于 content/posts 下
是否重新执行了 hugo --gc --minify
```

### 2. 图片无法显示

如果使用 Page Bundle，图片路径应相对于 `index.md`：

```markdown
![说明](image.png)
```

不要写成本地 Windows 路径，也不要引用只有自己电脑能够访问的文件。

### 3. 菜单顺序不正确

检查各页面的 `menu.main.weight`。权重越小越靠前，重复权重可能导致顺序不符合预期。

### 4. 修改后线上内容没有变化

检查构建目录和 Nginx 根目录是否一致：

```bash
grep -R "root " /etc/nginx
ls -la /var/www/hugo-site/public
```

### 5. HTTPS 证书异常

执行：

```bash
nginx -t
openssl x509 -in /etc/nginx/ssl/ashersu.cn/fullchain.pem \
  -noout -subject -issuer -dates
```

确认证书域名、有效期、证书链和私钥路径均正确。

## 总结

Hugo 的核心维护方式很简单：内容写入 `content`，结构化数据写入 `data`，页面模板写入 `layouts`，最后通过 `hugo --gc --minify` 生成静态页面。

对于本站，后续最常见的操作只有两类：

1. 在 `content/posts` 下增加文章目录，并将文章图片放在同一目录。
2. 在 `data/projects.yaml` 中追加 GitHub 项目，再重新构建站点。

保持发布前备份、构建后检查和敏感信息不入库，博客就可以长期稳定维护。
