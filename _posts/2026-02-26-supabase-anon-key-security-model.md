---
layout: post
title: Supabase Anon Key的安全模型
date: 2026-02-26 23:55:00 +0800
tags:
  - capmap-ai
  - auth
  - supabase
  - security
categories:
  - capmap-ai/auth
---

## 背景

在审查 CapMap 项目代码时，产生一个疑问：跟 Supabase 的数据交互需要 API key，这个 key 是明文的吗？代码仓库里为什么找不到它？

## 分析过程

首先在仓库里搜了一遍，代码中只引用了环境变量名：

```typescript
// lib/supabase/client.ts
return createBrowserClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
)
```

实际值存在 `.env.local`（被 `.gitignore` 忽略）和 Vercel Environment Variables 中，仓库里没有明文 key。

但 Next.js 的 `NEXT_PUBLIC_` 前缀变量在 `next build` 时会被**内联到 JS bundle** 中。实测验证：下载线上的 JS chunk 文件逐个搜索，在 `420-*.js` 中找到了 Supabase URL 和 anon key。所以浏览器 DevTools 里任何人都能提取到。

## 安全模型

这不是安全漏洞，而是 Supabase 的设计意图。整个认证体系分四层：

**第一层：Anon Key（公开）**
- 相当于"进门卡"，只赋予 `anon` 角色权限
- 设计上就是公开的，类似 Firebase 的 API key

**第二层：OAuth Code → JWT 置换**
- Google OAuth 成功后，Supabase 生成一次性 `code` 重定向到 `/auth/callback`
- `exchangeCodeForSession(code)` 用 code 换取 `access_token` + `refresh_token`
- 这两个 token 写入 **HttpOnly Cookie**，前端 JS 无法读取

**第三层：Middleware 自动刷新**
- Next.js Middleware 每次请求调用 `supabase.auth.getUser()`
- 自动用 `refresh_token` 刷新快过期的 `access_token`
- 三层客户端各司其职：`client.ts`（浏览器）、`server.ts`（Server Component）、`middleware.ts`（Edge）

**第四层：RLS（数据库行级安全）**
- 真正的数据安全屏障
- 即使拿到 anon key，也只能做 RLS 允许 `anon` 角色的操作（比如查看公开的 skill tree）
- 用户私有数据通过 `auth.uid() = user_id` 策略隔离

## 收获

Supabase 的安全不靠 key 保密，靠 RLS 保障。`NEXT_PUBLIC_` 变量虽然会暴露在前端 bundle 中，但 anon key 本身就是设计为公开的。真正需要保护的是 `service_role key`（绕过 RLS），它只存在服务端环境变量中，永远不会出现在前端代码里。
