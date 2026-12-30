# 吧台配方 · 查询（公开网站）

个人学习、交流使用的配方查询网站，部署在 GitHub Pages：
https://liangqingkun7k-spec.github.io/luckily/

## 文件说明

- `index.html` — 吧台配方查询页（搜索、分类、分层杯示意图、SOP 步骤表）
- `admin.html` — 配方管理页（离线编辑，导出新的 `recipes.json`）
- `recipes.json` — 配方数据（网站与 App 共用同一份）
- `update.json` — App 更新清单（`apkUrl` 为空时 App 不下载新版，手动安装 APK）

## 如何更新配方

1. 打开网站的 `admin.html`，导入当前 `recipes.json` 后增删改配方。
2. 核对增删改，导出新的 `recipes.json`（版本号会自动递增）。
3. 把导出的文件更新到本仓库根目录覆盖同名文件（找 mius 推送，或在 GitHub 网页上传覆盖）。
4. 等 GitHub Pages 重新部署（通常 1-2 分钟）后刷新网站确认。

注意：这是公开仓库与公开网站，配方任何人可见。

## App 同步地址

在 BarRecipe App 设置里把网站基地址填为：

```
https://liangqingkun7k-spec.github.io/luckily/
```

App 会自动读取该地址下的 `recipes.json` 同步配方、`update.json` 检查新版；同步前会核对增删改，失败保留本机缓存。

## 免责声明

本站为个人学习、交流使用，配方为个人整理速记，仅供参考，实际操作请以门店最新标准为准；与任何品牌、企业、第三方机构无关。
