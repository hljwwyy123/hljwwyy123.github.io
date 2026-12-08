---
layout: post
title: 给Supabase项目接入Google OAuth全记录
date: 2026-02-26 16:00:00 +0800
tags:
  - capmap-ai
  - oauth
  - supabase
  - google
categories:
  - capmap-ai/oauth
---

## 背景

CapMap 之前没有用户概念，所有数据直接裸读 Supabase。这次要加用户认证，第一优先级是 Google OAuth（面向海外用户），微信和手机验证码后续再做。

## 整体链路

Google OAuth 涉及三方配置，任何一环出错都会导致登录失败：

1. **Google Cloud Console**：创建 OAuth 2.0 凭据，配置授权重定向 URI
2. **Supabase Dashboard**：填入 Client ID 和 Client Secret，启用 Google Provider
3. **应用代码**：实现 authorize 跳转和 callback 处理

## 应用侧实现

技术栈是 Next.js 15 App Router + `@supabase/ssr`，需要处理几个关键点：

**三层 Supabase Client：** 不同场景用不同的 client 实例。`lib/supabase/client.ts` 给浏览器用，`lib/supabase/server.ts` 给 Server Component 用（通过 `next/headers` 的 cookies 管理 session），`lib/supabase/middleware.ts` 在 Middleware 层刷新 session。

**OAuth Callback Route：** `app/auth/callback/route.ts` 处理 Google 回调的 code exchange。Supabase 用 PKCE 流程，浏览器发起 authorize 时带 `code_challenge`，回调时用 `exchangeCodeForSession` 换 token：

```typescript
const { searchParams } = new URL(request.url)
const code = searchParams.get('code')
if (code) {
  await supabase.auth.exchangeCodeForSession(code)
}
```

**AuthProvider 全局状态：** 用 React Context 包裹整个应用，监听 `onAuthStateChange` 事件，自动同步 user / session / profile / isAdmin 状态到所有组件。

**Middleware 自动刷新：** `middleware.ts` 拦截所有非静态资源请求，调用 `updateSession` 保持 cookie 里的 session 不过期。

## 数据隔离方案

用 PostgreSQL RLS 实现多租户隔离。6 张已有表（`skill_tree_meta`、`skill_nodes`、`node_tools` 等）都加了 `user_id` 列和对应的 RLS 策略。未登录用户只能看到 `is_public = true` 的数据，登录用户只能操作自己的数据。

现有数据通过迁移脚本一次性绑定到 admin 用户，并标记为 public。新用户注册时通过 `clone_public_tree` 函数自动获得一份公共技能树的副本。

## 收获

1. **`@supabase/ssr` 比旧版 `@supabase/auth-helpers-nextjs` 更简洁**，但需要自己在三个层面（browser / server / middleware）分别创建 client。
2. **PKCE 流程是 Supabase 对 OAuth 的默认选择**，比 implicit flow 更安全，但意味着必须有一个服务端 route 来做 code exchange。
3. **RLS + `user_id` 是 Supabase 多租户的标准模式**，一旦配好，应用层几乎不用写权限逻辑，数据库自动过滤。
4. **Next.js 15 的 `useSearchParams` 必须包在 `Suspense` 里**，否则构建报错——这在 login 页读取 redirect 参数时踩了坑。
