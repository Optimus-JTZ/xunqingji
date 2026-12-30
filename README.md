# 寻晴纪 · 微信小程序开发备份

**[下载完整项目恢复包](./XunQingJi-6fa5584.zip)**。打开文件页后点右上角的下载按钮（Download raw file）。解压到一个新目录，打开里面的 `恢复开发.md`。如果使用 GitHub 的 Code → Download ZIP，请再解压里面的项目恢复包。

恢复包包含 89 个文件。源码和素材保留了原始目录结构，仓库首页另附三份开发文档，方便在线查阅。

| 路径 | 内容 |
| --- | --- |
| `src/` | 小程序页面、天气筛选、地图、390 个目的地的旅行资料、图片 |
| `cloudfunctions/weather-proxy/` | 天气云函数源码、依赖声明和环境变量样例 |
| `scripts/` | 构建、数据维护与测试脚本 |
| `docs/`、`output/` | 设计稿、Logo、数据说明、宣传图及文案 |
| `dist/build/` | 备份时的微信小程序及 H5 构建，可快速预览 |

## 重装后继续开发

1. 安装 Node.js 24、pnpm 11 和微信开发者工具。备份时使用 Node.js 24.24.0、pnpm 11.25.0。
2. 在解压后同时含有 `src` 和 `package.json` 的目录打开终端，执行以下命令。

```powershell
pnpm install --frozen-lockfile
pnpm run build:mp-weixin
```

3. 用微信开发者工具导入含有 `project.config.json` 的项目根目录。登录原小程序开发者账号，选择原云环境，确认 `weather-proxy` 能正常返回天气。需要重新部署时，参考压缩包里的 README.md。
4. 网页预览运行 `pnpm run dev:h5`。备份时已用解压副本验证微信和 H5 构建、日期测试与城市资料检查。

云端环境变量、密钥、数据库、设备个人数据、本机私有配置和 node_modules 未归档。请保留原微信云开发及和风天气账号的访问权限。

## 开发资料

[数据约定](./data-contract.md) · [节假日规则](./holiday-calendar.md) · [旅行资料来源](./travel-data-sources.md)

## 文件校验

项目快照 `6fa5584`，恢复包共 21,519,590 字节。可在下载目录运行 `Get-FileHash .\XunQingJi-6fa5584.zip`，对照下面的 SHA-256。

```text
D79B9C000DEF060AE68D7A59D5BF07E0376C5D91B0748967FF695EB880DD9D52
```
