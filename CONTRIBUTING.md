# Contributing

感谢帮助改进闪聚星球内容工作台。提交改动前，请先阅读 [README](README.md)、[SECURITY.md](SECURITY.md) 和 [LICENSE-SCOPE.md](LICENSE-SCOPE.md)。本仓库是需要在使用者设备上配置模型与平台登录的本机应用，不是托管服务。

## 本地开发

1. 按 README 安装 Python 3.10+、Node.js/npm 和 Python 依赖。
2. 在 `frontend/` 运行 `npm ci`，再运行 `npm run build`。
3. 运行后端与前端验证：

   ```sh
   python -m pytest -q
   cd frontend
   npm run build
   npm run test:radar-verification
   ```

4. 提交前运行 `git diff --check`，确认 `.workbench/`、数据库、真实抓取内容、浏览器登录态和密钥没有进入暂存区。

## 提交内容

- Issue 或 Pull Request 请描述问题、复现步骤、预期行为、实际行为和验证命令；界面改动可附不含个人或业务资料的截图。
- 不要提交真实账号数据、用户素材、平台抓取正文/图片、Cookie、Token、API Key、日志或本机路径。涉及平台采集时，只使用自己有权访问和处理的内容，不绕过登录或安全验证。
- 对无法在隔离环境验证的模型、平台权限或在线服务行为，要明确写出验证条件和缺口，不要声称已全量可用。
- 新增第三方代码、字体、图片、文案或数据前，确认许可与署名要求，并更新相应许可说明。

请通过 [GitHub Issues](https://github.com/michalflowers245-alt/shanju-content-workbench/issues) 报告问题或提出讨论。
