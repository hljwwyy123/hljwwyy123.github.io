---
layout: post
title: 阿里云Supabase迁移到国际Supabase完整指南
date: 2026-02-26 23:30:00 +0800
tags:
  - capmap-ai
  - supabase
  - migration
  - google-oauth
categories:
  - capmap-ai/supabase-migration
---

## 背景

CapMap 最初部署在阿里云 Supabase（cn-beijing），集成 Google OAuth 时发现 Supabase 服务器无法访问 Google OIDC 端点（TCP 握手超时，GFW 所致），导致登录 504。唯一的解法是把 Supabase 迁移到海外。

## 迁移全景

```
阿里云 Supabase (cn-beijing)
  → 国际 Supabase (ap-southeast-1, 首尔)
  → Vercel 环境变量更新
  → Google OAuth 重新配置
  → 域名重新绑定
```

整个迁移分 7 步，约 2 小时完成。

## Step 1: 准备工作

**新项目创建**：在 [supabase.com](https://supabase.com) 创建项目，选择离目标用户近且不受 GFW 影响的区域。

**配置 Supabase MCP**：在 Cursor 中同时保留两个 MCP Server——旧的阿里云和新的国际版，方便对比操作。

```json
{
  "supabase": {
    "command": "npx",
    "args": ["-y", "@aliyun-supabase/mcp-server-supabase@latest", "--features=aliyun", "--project-id=xxx", "--region-id=cn-beijing"]
  },
  "supabasecom": {
    "command": "npx",
    "args": ["-y", "@supabase/mcp-server-supabase@latest", "--access-token", "<token>"]
  }
}
```

**获取 Personal Access Token**：在 supabase.com/dashboard/account/tokens 生成，用于 MCP 和 Management API 调用。

## Step 2: 导出旧项目全量信息

通过阿里云 MCP 的 `execute_sql` 逐项导出：

- **表结构**：`SELECT column_name, data_type, is_nullable, column_default FROM information_schema.columns`
- **约束/索引**：`pg_indexes`、`pg_constraint` 系统表
- **RLS 策略**：`pg_policies` 视图
- **函数/触发器**：`pg_proc`、`pg_trigger`
- **扩展**：`pg_extension`
- **Storage Bucket**：`storage.buckets`
- **数据量**：每张表 `SELECT count(*)`

> 关键：记录所有 FK 约束，特别是自引用的（如 `skill_nodes.parent_id → skill_nodes.id`），迁移时需要临时 drop。

## Step 3: 在新项目重建 Schema

按依赖顺序执行，通过 MCP `apply_migration` 或 `execute_sql`：

1. **启用扩展**：`uuid-ossp`, `pgcrypto`, `pgjwt`, `pg_net`, `vector` 等
2. **建表**：先建无 FK 的独立表，再加 FK
3. **建索引**：包括唯一约束
4. **建函数和触发器**：如 `handle_new_user()`、`clone_public_tree()`
5. **启用 RLS + 创建策略**：逐表启用，逐条创建

> 技巧：`auth.users` 无法直接迁移，所有引用 `user_id` 的 FK 在建表时先不加，数据导入后再处理。

## Step 4: 数据迁移

**小表**（< 50 行）：直接通过 MCP `execute_sql` 插入，如 `technologies`、`relationships`。

**大表**：编写 Node.js 迁移脚本，双端连接：

```typescript
const oldDb = createClient(OLD_URL, OLD_SERVICE_ROLE_KEY)
const newDb = createClient(NEW_URL, NEW_ANON_KEY)
```

迁移前的准备操作：
1. **临时关闭 RLS**：`ALTER TABLE xxx DISABLE ROW LEVEL SECURITY`
2. **临时授权 anon 角色写权限**：`GRANT INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO anon`
3. **临时 drop 自引用 FK**：避免插入顺序问题
4. **strip user_id**：所有 `user_id` 字段设为 NULL（新项目的 UUID 不同）

迁移后的恢复操作：
1. 恢复 FK 约束
2. 撤销 anon 权限
3. 重新启用 RLS

## Step 5: 用户关联

迁移后数据的 `user_id` 全部为 NULL。用户在新项目注册后：

```sql
-- 查新用户 UUID
SELECT id FROM auth.users WHERE email = 'xxx@mail.com';

-- 批量更新所有表
UPDATE skill_nodes SET user_id = '<new-uuid>' WHERE user_id IS NULL;
UPDATE node_tools SET user_id = '<new-uuid>' WHERE user_id IS NULL;
-- ... 所有带 user_id 的表

-- 设置角色
UPDATE user_profiles SET role = 'admin' WHERE id = '<new-uuid>';
```

## Step 6: Auth + OAuth 配置

**核心发现：通过 Supabase Management API 可以绕过 Dashboard 网络问题。**

这是最关键的经验——在国内访问 supabase.com Dashboard 经常 `Failed to fetch (api.supabase.com)`，但终端里 curl 可以直接调用 Management API：

```bash
# 配置 Site URL 和 Redirect URLs
curl -X PATCH \
  "https://api.supabase.com/v1/projects/<ref>/config/auth" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "site_url": "https://your-domain.com",
    "uri_allow_list": "https://your-domain.com/auth/callback,http://localhost:3000/auth/callback"
  }'

# 启用 Google OAuth
curl -X PATCH \
  "https://api.supabase.com/v1/projects/<ref>/config/auth" \
  -H "Authorization: Bearer <access_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "external_google_enabled": true,
    "external_google_client_id": "<client_id>",
    "external_google_secret": "<client_secret>"
  }'

# 获取 service_role key（Dashboard 看不到时）
curl "https://api.supabase.com/v1/projects/<ref>/api-keys" \
  -H "Authorization: Bearer <access_token>"
```

**Google Console 配置**：

- Authorized redirect URI: `https://<ref>.supabase.co/auth/v1/callback`
- Authorized JavaScript origins: `https://your-domain.com`
- 如果旧 Client 保存失败，直接创建新 Client

## Step 7: Vercel 部署

```bash
# 更新环境变量
echo -n 'https://xxx.supabase.co' | vercel env add NEXT_PUBLIC_SUPABASE_URL production
echo -n '<anon_key>' | vercel env add NEXT_PUBLIC_SUPABASE_ANON_KEY production
echo -n '<service_role_key>' | vercel env add SUPABASE_SERVICE_ROLE_KEY production

# 绑定域名到项目（容易遗漏！）
vercel domains add your-domain.com

# 强制清缓存部署
vercel --prod --force
```

> 重要陷阱：`vercel --prod` 会使用构建缓存，`NEXT_PUBLIC_` 变量在构建时内联到 JS 中。如果缓存了旧值，必须 `--force` 清除缓存重建。

> 另一个陷阱：自定义域名必须通过 `vercel domains add` 绑定到项目，否则域名可能指向旧的部署。

## 可复用 Checklist

迁移任何 Supabase 项目时按此顺序：

- [ ] 新项目创建 + MCP 配置
- [ ] 导出旧项目：表结构、约束、索引、RLS、函数、触发器、扩展、Storage
- [ ] 新项目启用扩展
- [ ] 新项目建表（暂不加 user_id FK）
- [ ] 新项目建索引、函数、触发器
- [ ] 临时关闭 RLS + 授权 anon
- [ ] 迁移数据（user_id 设 NULL）
- [ ] 恢复 RLS + 撤销 anon 权限
- [ ] 用户注册 → 关联 user_id
- [ ] Management API 配置 Auth（Site URL / Redirect / OAuth Provider）
- [ ] Google Console 更新 redirect URI
- [ ] Vercel 环境变量更新
- [ ] `vercel domains add` 绑定域名
- [ ] `vercel --prod --force` 清缓存部署
- [ ] 端到端测试 Google 登录

## 收获

1. **Management API 是救命稻草**：在国内操作国际 Supabase，Dashboard 经常不可用，但 `curl` + access token 可以完成几乎所有配置。
2. **`NEXT_PUBLIC_` 变量的陷阱**：它们在 build time 内联，不是运行时读取。换了环境变量必须重新构建，且要清缓存。
3. **Vercel 域名绑定**：`vercel domains add` 和部署是两个独立操作，域名不会自动跟随新部署，必须显式绑定。
4. **GFW 诊断**：可以用 `pg_net` 扩展从 Supabase 服务器内部发起 HTTP 请求，精确定位网络阻断点（DNS 成功但 TCP 超时 = GFW）。
5. **auth.users 不可迁移**：Supabase Auth 的用户表跨项目无法直接迁移，必须重新注册后做 user_id 映射。
