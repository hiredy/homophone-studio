# 谐音工坊 Homophone Studio

谐音工坊是一个基于 Tauri、React、TypeScript 和 Rust 的桌面工作台，用于管理英语谐音选题、生成短视频分镜提示词、维护角色与素材，并把经过审核的作品提交到豆包生产队列。

## 功能

- 批量获取英文单词、中文释义和谐音选题
- 生成 10 秒或 15 秒、固定五镜结构的 Seedance 分镜提示词
- 管理批次、作品状态、提示词、角色参考图和生产资产
- 支持多个豆包账号及分波次提交任务
- 导出 TXT、JSON、CSV 和 XLSX
- 本地保存配置和任务状态，支持中断恢复

## 开发环境

- Windows 10/11
- Node.js 20 或更高版本
- Rust stable 和 Cargo
- Tauri 2 所需的 WebView2、Visual Studio C++ Build Tools

## 开始运行

```powershell
npm ci
npm run dev
```

开发桌面端：

```powershell
npm run tauri:dev
```

构建前端：

```powershell
npm run build
```

运行测试和静态检查：

```powershell
npm test
npm run lint
cargo check --manifest-path src-tauri/Cargo.toml
```

## 配置与数据

应用内的「模型配置」页面用于填写聊天模型、图片模型和资产提取模型配置。密钥只保存在本机运行目录，不需要写入源码或 `.env` 文件。

豆包自动化需要用户在浏览器中完成登录。账号资料、浏览器 profile、Cookie、任务记录、生成图片、导出文件和日志均属于本地运行数据，默认位于 `runtime/`，该目录已被 Git 忽略。

不要提交以下内容：

- API key、Cookie、Authorization header 或浏览器 profile
- `runtime/` 下的任何文件
- `node_modules/`、`dist/`、`target/` 和安装包
- 个人生成素材、账号导出和生产日志

## 目录结构

```text
src/                 React 页面、业务状态和提示词逻辑
src-tauri/           Tauri/Rust 宿主与原生能力
tools/               豆包录制、下载和自动化辅助脚本
public/              前端静态资源
runtime/             本地运行数据（不提交）
```

## 免责声明

本项目只提供本地工作流和浏览器自动化能力。使用者需要遵守所使用模型、网站和账号服务的条款，并自行负责凭据保管、内容合规和请求频率控制。

## 许可证

本项目以 MIT License 发布，详见 [LICENSE](LICENSE)。

