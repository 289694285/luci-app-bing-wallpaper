# luci-app-bing-wallpaper · 必应每日壁纸

把 Bing 必应每日精选壁纸自动抓取并设置为 **LuCI Carbon 主题背景** 的轻量插件（纯 shell + LuCI JS，无依赖）。本仓库提供编译好的 `.apk` 安装包。

> 项目为作者自研，在本仓库发布安装包；暂未开放源码。


## 界面预览

![必应壁纸 LuCI 界面](docs/screenshot-bing-wallpaper.jpg)

## 功能

- 每日自动抓取必应当日壁纸（zh-CN 市场），替换 LuCI 登录/管理界面背景
- 支持「每 48 小时自动换一张」：从最近 8 张壁纸中洗牌轮播，一轮内不重复
- 明暗两套主题分别叠加半透明遮罩，保证文字可读

## 安装

```sh
apk add --allow-untrusted ./luci-app-bing-wallpaper-<版本>.apk
```

安装后会立即抓取一次壁纸生效（`/www/luci-static/carbon/custom/bing-wallpaper.jpg`）。

## 使用方法

1. LuCI 菜单 → **系统 → 必应壁纸**（Bing Wallpaper）
2. 页面直接显示当前壁纸，勾选/取消「**每48小时自动换一张**」即可控制定时轮播（配置存于 `/etc/config/bing-wallpaper`）
3. 手动命令行操作：

```sh
sh /etc/bing-wallpaper.sh        # 抓取当日壁纸
sh /etc/bing-wallpaper.sh next   # 从轮播队列取下一张
```

## 说明

- 抓取走 `wget` 直连 `www.bing.com`，需路由器能访问外网；若走代理环境请确保 Bing 可达
- 定时任务由安装脚本写入（每 48 小时触发一次 `next` 模式）
- 升级安装时壁纸文件与配置通过 `lib/upgrade/keep.d` 保留
- 版本 **2.0-r5** 为当前发布版
