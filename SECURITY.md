# 安全说明

本仓库是纯静态站点（GitHub Pages），所有数据访问由浏览器直接连接 Supabase 完成。
因此**前端的任何权限判断都只是界面提示，真正的安全边界完全依赖 Supabase 的行级安全策略（RLS）与列级权限**。

## 关于公开的 anon key

`supabase-config.js` 和页面内联脚本里的 `SUPABASE_ANON_KEY` 是设计上可公开的凭据，不构成泄露。
但它意味着：**任何拿到该 key 的人都能直接调用你的 Supabase REST 接口**，能读能写什么，只由 RLS 决定。

绝对不要将 `service_role` key 放入本仓库或任何前端代码——它会绕过 RLS。

## 必须核对的 RLS 现状

仓库里用到的表与字段：

| 表 | 用到的字段 |
|---|---|
| `articles` | `id`, `title`, `content` |
| `comments` | `article_id`, `user_id`, `content`, `created_at` |
| `user_profile` | `id`, `is_admin`, `is_muted`, `is_banned` |

请逐表执行 `alter table ... enable row level security;`，并用下面的策略替换宽松策略。

```sql
-- 1) 开启 RLS
alter table public.articles      enable row level security;
alter table public.comments      enable row level security;
alter table public.user_profile  enable row level security;

-- 2) 文章：所有人可读，只有管理员可写
create policy "articles_read_all" on public.articles
  for select using (true);

create policy "articles_write_admin" on public.articles
  for all to authenticated
  using  (exists (select 1 from public.user_profile p
                  where p.id = auth.uid() and p.is_admin = true))
  with check (exists (select 1 from public.user_profile p
                  where p.id = auth.uid() and p.is_admin = true));

-- 3) 评论：可读，登录用户只能以自己的身份插入，且不能任意改他人评论
create policy "comments_read_all" on public.comments
  for select using (true);

create policy "comments_insert_self" on public.comments
  for insert to authenticated
  with check (user_id = auth.uid());

-- 4) 用户档案：只能读自己
create policy "profile_read_self" on public.user_profile
  for select to authenticated using (id = auth.uid());
```

## 关键：防止用户把自己提成管理员

上面第 4 条只限制了读。如果 `user_profile` 上还存在任何允许 `authenticated` 角色 `update` 的策略，
用户就可以直接把自己的 `is_admin` 改成 `true`，从而拿到后台写权限。**必须收窄到列级**：

```sql
revoke update on public.user_profile from authenticated;
-- 只放开非敏感列（按你实际的列名调整）
grant update (nickname, avatar_url) on public.user_profile to authenticated;
```

这样一来前端就无法直接改 `is_admin` / `is_muted` / `is_banned` 了。
管理员的禁言、封号操作需要改成走一个 `security definer` 函数（函数内部自行校验 `is_admin`），
例如：

```sql
create or replace function public.admin_set_user_flag(target uuid, flag text, value boolean)
returns void
language plpgsql
security definer
set search_path = public
as $$
begin
  if not exists (select 1 from public.user_profile
                 where id = auth.uid() and is_admin = true) then
    raise exception 'not authorized';
  end if;
  if flag = 'is_muted' then
    update public.user_profile set is_muted = value where id = target;
  elsif flag = 'is_banned' then
    update public.user_profile set is_banned = value where id = target;
  else
    raise exception 'bad flag';
  end if;
end;
$$;

revoke all on function public.admin_set_user_flag(uuid, text, boolean) from public;
grant execute on function public.admin_set_user_flag(uuid, text, boolean) to authenticated;
```

对应地，`admin-panel.html` 里的 `muteUser` / `banUser` 应改为调用该函数（`supabase.rpc(...)`），
而不是直接 `update` 表。

## 已知边界

- 前端已对插入 `innerHTML` 的远端数据做 HTML 转义，但转义不等于完整的 XSS 防护。
  根治办法仍是收紧 RLS，让不可信用户无法写入会被渲染的字段。
- 仓库内未发现 `service_role` key（代码检索结果标记为不完整，建议在 Supabase 后台再确认一次密钥使用情况）。
- 若历史上曾把敏感值写进过前端文件，仅删除文件不够，需要轮换对应密钥。
