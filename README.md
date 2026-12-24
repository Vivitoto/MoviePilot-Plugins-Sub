# MoviePilot Plugin Repository (Sub)

MoviePilot V2/V3 第三方插件仓库，包含以下插件：

- **MoxSignIn**（Mox签到）：自动登录魔性论坛签到。
- **SijisheSignIn**（司机签到）：自动登录并完成论坛签到。
- **SehuatangSignin**（98签到）：推送验证码链接，手动验证后继续提交签到。

## 目录结构

- `plugins.v2/`：MoviePilot V2 插件（`app.core.*` / `app.log` 导入）
- `plugins.v3/`：MoviePilot V3 插件（`app.sdk.*` 导入）
- `package.v2.json`、`package.v3.json`：插件索引
- `icons/`：插件图标
- `tests/`：插件单元测试
- `docs/`：设计与实现记录

## 安装

在 MoviePilot 的插件市场添加本仓库：

```
https://github.com/Vivitoto/MoviePilot-Plugins-Sub
```

或直接把仓库地址加入 `PLUGIN_MARKET` 设置（多个地址用逗号分隔）。

## 说明

- 插件版本与 `package.v2.json` / `package.v3.json` 保持一致。
- 仓库内不包含任何真实账号、Cookie 或密码。
