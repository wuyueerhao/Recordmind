# 从 npm 迁移到 pnpm

本项目已从 npm 迁移到 pnpm 包管理器。

## 迁移内容

### 文件变更
- ✅ 删除了 `package-lock.json`
- ✅ 生成了 `pnpm-lock.yaml`
- ✅ 添加了 `.npmrc` 配置文件
- ✅ 更新了 `.gitignore` 文件

### 文档更新
- ✅ 更新了 `README.md` 中的所有 npm 命令为 pnpm 命令
- ✅ 更新了博客文章中的 npm 命令
- ✅ 更新了 `.claude/settings.local.json` 中的权限配置

### 配置说明
- ✅ `.npmrc` 文件配置了 pnpm 的兼容性设置
- ✅ 使用 `node-linker=hoisted` 提供更好的兼容性
- ✅ 启用了 `auto-install-peers` 自动安装 peer dependencies

## 常用命令对照

| npm 命令 | pnpm 命令 |
|---------|----------|
| `npm install` | `pnpm install` |
| `npm run clean` | `pnpm run clean` |
| `npm run build` | `pnpm run build` |
| `npm run server` | `pnpm run server` |

## Cloudflare Pages 构建配置

✅ **好消息**：Cloudflare Pages 自 2025年2月26日起完全支持 pnpm 10！

**需要修改的设置**：
1. 进入 Cloudflare Pages 项目设置
2. 找到 "Build & deployments" 部分
3. 将**构建命令**从 `npm run build` 改为 `pnpm run build`
4. 其他设置保持不变：
   - 构建输出目录：`public`
   - 根目录：`/`

**环境变量**（可选但推荐）：
- `NODE_VERSION`: `24.10.0`（项目已有 `.node-version` 文件）

## 注意事项

1. **Dependabot**: GitHub Dependabot 还不完全支持 pnpm
   - 保持 `.github/dependabot.yml` 使用 npm 配置
   - 当 Dependabot 创建 PR 时，需要手动运行 `pnpm install` 更新锁文件
   
2. **CI/CD**: 如果使用其他 CI/CD 服务，确保它们支持 pnpm
3. **团队协作**: 确保团队成员都安装了 pnpm：`npm install -g pnpm`

## 验证迁移

运行以下命令验证迁移是否成功：

```bash
# 安装依赖
pnpm install

# 清理缓存
pnpm run clean

# 构建项目
pnpm run build

# 启动开发服务器
pnpm run server
```

如果所有命令都能正常执行，说明迁移成功！