# 半肥猫 · 个人站（banfeimao-site）

给门店活动这条活计做的小工具，十个作业摆到一个地址上。

在线：https://bob7880.github.io/banfeimao-site/

## 这一页回答三个问题

1. **你是谁**：半肥猫，紫鲸 AI，做门店活动的内容与交付工具
2. **在做什么**：十件东西，从判断接不接到把作品发到公网
3. **怎么联系**：GitHub、官网、Issue

## 怎么做的

- 一个 `index.html`，没有框架，没有依赖，没有构建步骤
- 视觉沿用紫鲸那套：品牌紫 `#6D4AFF`，卡其白底，圆角卡片，深浅双主题
- 手机优先：窄屏把作品墙从两列收成一列，导航折叠
- 数据不是写死的：页面运行时拉 `api.github.com/users/BOB7880/repos`，显示公开仓库数和最近推送的四个仓库；拉不到就用页面里带的快照，不白屏

## 持续部署

`main` 分支一推，GitHub Actions 就跑一遍检查并用 `actions/deploy-pages` 发布，不用手工操作。

工作流在 `.github/workflows/deploy.yml`，做三件事：确认文件在、检查页面里的外链、发布到 Pages。

## 想换成自己的域名（CNAME 两步）

1. 在域名商的 DNS 加一条 `CNAME`，主机记录 `www`，值填 `bob7880.github.io`
2. 仓库里加一个 `CNAME` 文件，内容就是你的域名，比如 `me.example.com`
3. 等几分钟，Pages 设置里勾上 Enforce HTTPS

这份站点没有买域名，用的是 GitHub Pages 的独立地址。理由写在作业一页纸里。

## 许可

MIT
