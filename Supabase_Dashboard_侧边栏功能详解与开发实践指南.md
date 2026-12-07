# Supabase Dashboard 侧边栏功能详解

> 基于 Supabase Dashboard 截图及本次对话整理\
> 适用场景：Vue 3 + JavaScript + Pinia + Supabase + Vercel 项目开发\
> 整理日期：2026-12-07

------------------------------------------------------------------------

## 目录

1.  [Supabase 是什么](#一supabase-是什么)
2.  [先认识 Dashboard 顶部区域](#二先认识-dashboard-顶部区域)
3.  [侧边栏功能总览](#三侧边栏功能总览)
4.  [逐项详解](#四侧边栏逐项详解)
    -   [Project Overview](#41-project-overview项目总览)
    -   [Table Editor](#42-table-editor数据表编辑器)
    -   [SQL Editor](#43-sql-editor-sql-编辑器)
    -   [Database](#44-database数据库管理)
    -   [Authentication](#45-authentication身份认证)
    -   [Storage](#46-storage文件存储)
    -   [Edge Functions](#47-edge-functions边缘函数)
    -   [Compute](#48-compute计算资源)
    -   [Realtime](#49-realtime实时通信)
    -   [Advisors](#410-advisors自动诊断)
    -   [Observability](#411-observability可观测性)
    -   [Logs](#412-logs日志)
    -   [Integrations](#413-integrations第三方集成)
    -   [Project Settings](#414-project-settings项目设置)
5.  [各功能如何协同工作](#五各功能如何协同工作)
6.  [开发者学习优先级](#六开发者学习优先级)
7.  [容易踩坑的关键问题](#七容易踩坑的关键问题)
8.  [推荐的 Vue 3 + Supabase
    项目实践路线](#八推荐的-vue-3--supabase-项目实践路线)
9.  [官方文档](#九官方文档)
10. [术语速查表](#十术语速查表)

------------------------------------------------------------------------

## 一、Supabase 是什么

Supabase 是一个
Backend-as-a-Service（BaaS，后端即服务）平台。它将传统后端开发中经常需要单独搭建、部署和维护的多种基础服务整合在一起。

核心能力包括：

-   **PostgreSQL 数据库**：关系型数据库，支持
    SQL、索引、事务、视图、函数、触发器等。
-   **Authentication**：用户注册、登录、身份认证和会话管理。
-   **Storage**：文件上传、存储和访问控制。
-   **Realtime**：数据库变更监听、消息广播和在线状态管理。
-   **Edge Functions**：运行在服务端的无服务器函数，适合业务逻辑和第三方
    API 调用。
-   **API**：为数据库等服务提供客户端可调用的 API。
-   **Logs / Observability /
    Advisors**：日志、运行状态监控、安全及性能诊断。
-   **Integrations**：与外部服务和开发工具集成。

可以把 Supabase
理解为一套集成式后端基础设施，而不只是一个数据库托管服务。

### 1.1 典型技术组合

以 Vue 3 项目为例：

``` text
Vue 3 + JavaScript
  ├── Vue Router
  ├── Pinia
  ├── Tailwind CSS
  └── @supabase/supabase-js
          │
          ▼
      Supabase
        ├── PostgreSQL
        ├── Authentication
        ├── Storage
        ├── Realtime
        └── Edge Functions
```

前端负责界面、交互和状态管理；Supabase
提供数据库、身份认证、文件、实时能力及部分服务端业务能力。

------------------------------------------------------------------------

## 二、先认识 Dashboard 顶部区域

截图顶部显示了组织、项目、分支、环境标识和连接入口。

  -------------------------------------------------------------------------------------------------------------
  区域                    含义                    说明
  ----------------------- ----------------------- -------------------------------------------------------------
  Kevin's Org             Organization            当前 Supabase 组织

  FREE                    套餐标识                当前界面显示的组织/项目套餐信息，具体权益以账户实际配置为准

  dataSource              Project                 当前项目名称

  main                    Branch                  当前数据库分支

  PRODUCTION              环境标识                当前界面标识为生产环境

  Connect                 连接入口                获取项目连接信息、数据库连接方式等
  -------------------------------------------------------------------------------------------------------------

### 2.1 Organization（组织）

组织是项目的上层管理单位。一个组织可以管理多个 Supabase 项目。

例如：

``` text
Organization
  ├── inventory-dev
  ├── inventory-test
  └── inventory-prod
```

### 2.2 Project（项目）

一个 Supabase 项目通常拥有独立的：

-   PostgreSQL 数据库
-   Auth 用户和认证配置
-   Storage 文件存储空间
-   API 地址和密钥
-   Realtime 服务配置
-   Edge Functions 等项目资源

开发、测试和生产环境可以使用不同项目隔离。

### 2.3 Branch（分支）

Supabase 支持数据库分支工作流，用于隔离开发、测试等数据库环境。它与 Git
分支理念相似，但不是同一个东西：Git 分支管理代码版本，Supabase
数据库分支管理数据库环境及其变更。

### 2.4 Connect（连接）

Connect 用于查看项目连接信息和连接方式。Vue 前端通常需要项目 URL
和公开客户端密钥。

Vite 项目示例：

``` env
VITE_SUPABASE_URL=https://你的项目ID.supabase.co
VITE_SUPABASE_ANON_KEY=你的公开客户端密钥
```

新项目可能使用 `publishable key`
作为公开客户端密钥。无论名称如何，前端只能使用设计为公开的客户端密钥；`service_role`
或高权限 `secret key` 不能放进浏览器代码。

------------------------------------------------------------------------

## 三、侧边栏功能总览

截图中的菜单按功能可归纳为：

  功能体系     菜单               核心职责
  ------------ ------------------ --------------------------
  项目入口     Project Overview   项目概况、资源及服务状态
  数据管理     Table Editor       可视化管理表和记录
  数据管理     SQL Editor         编写和执行 SQL
  数据管理     Database           PostgreSQL 底层管理
  身份与文件   Authentication     用户身份认证和会话
  身份与文件   Storage            文件存储和访问控制
  后端计算     Edge Functions     服务端业务逻辑
  后端计算     Compute            数据库计算资源
  实时通信     Realtime           数据变更、广播、在线状态
  诊断运维     Advisors           安全、性能等自动检查
  诊断运维     Observability      指标、报告和系统可观测性
  诊断运维     Logs               具体运行日志
  外部生态     Integrations       第三方服务集成
  全局配置     Project Settings   项目级配置和密钥等

------------------------------------------------------------------------

## 四、侧边栏逐项详解

### 4.1 Project Overview（项目总览）

**功能定位：项目的总控制台。**

用于快速了解项目整体状态、服务情况和资源使用情况，并进入常用管理功能。

典型关注点：

-   数据库、API、Auth 等服务状态。
-   项目资源和使用量。
-   服务运行情况及相关统计。
-   项目健康状态和管理入口。

#### 实际场景

库存管理系统上线后，可以从项目总览及相关页面开始检查：

-   数据库空间使用了多少？
-   API 或认证服务是否异常？
-   文件存储是否接近套餐限制？
-   项目服务是否正常？

**使用建议：** 适合日常巡检和了解全局状态，不一定需要长时间停留在这里。

------------------------------------------------------------------------

### 4.2 Table Editor（数据表编辑器）

**功能定位：通过可视化界面管理 PostgreSQL 数据表及记录。**

可以把它理解为一个带有关系型数据库约束的在线表格工具。它不同于
Excel：数据具有字段类型、主键、外键、唯一约束、索引等数据库结构。

#### 4.2.1 创建数据表

例如创建库存系统的商品表 `products`：

  字段          数据类型      用途
  ------------- ------------- --------------
  id            uuid          商品唯一标识
  name          text          商品名称
  sku           text          商品编码
  category_id   uuid          商品分类 ID
  price         numeric       商品价格
  stock         integer       库存数量
  status        boolean       是否启用
  created_at    timestamptz   创建时间

创建字段时常见配置：

-   Column Name：字段名称。
-   Data Type：数据类型。
-   Nullable：是否允许 NULL。
-   Default Value：默认值。
-   Primary Key：主键。
-   Unique：唯一约束。
-   Foreign Key：外键关系。

#### 4.2.2 数据增删改查

常见操作：

-   Insert：插入记录。
-   Select：浏览记录。
-   Update：修改记录。
-   Delete：删除记录。
-   Filter：条件筛选。
-   Sort：排序。
-   分页浏览。

例如查询库存低于 10 的商品：

``` sql
SELECT *
FROM products
WHERE stock < 10
ORDER BY stock ASC;
```

#### 4.2.3 管理表关系

商品表与分类表可以通过外键建立关系：

``` text
products
  ├── id
  ├── name
  └── category_id ─────┐
                       ▼
categories              │
  ├── id ◄──────────────┘
  └── name
```

`products.category_id` 可以引用
`categories.id`。外键帮助数据库保证引用关系的完整性。

#### 4.2.4 RLS 权限

RLS = Row Level Security（行级安全）。

例如：

-   普通员工只能查看自己负责仓库的数据。
-   仓库主管可以查看所属仓库的数据。
-   管理员可以查看全部仓库的数据。

这些权限应由 PostgreSQL 层执行，而不只是 Vue 前端隐藏按钮。

需要注意：

-   使用 Table Editor 创建表时，Supabase 通常会提供启用 RLS
    的选项或默认安全配置，实际应检查表状态。
-   使用 SQL 创建表时，应主动检查并按需启用 RLS。
-   启用 RLS 后，还需要创建正确的 Policy，否则客户端访问可能被拒绝。
-   SQL Editor 的高权限执行环境不能替代真实客户端的 RLS 权限测试。

#### 4.2.5 适用场景

  场景                 建议
  -------------------- -------------------
  创建业务表           适合
  手动插入测试数据     非常适合
  修改单条记录         适合
  查看数据库真实记录   非常适合
  复杂多表查询         更适合 SQL Editor
  数据库结构版本管理   更适合 Migration

**使用建议：** 将 Table Editor
作为可视化检查和简单维护工具；正式数据库结构变更应逐步采用 SQL
Migration + Git 管理。

------------------------------------------------------------------------

### 4.3 SQL Editor（SQL 编辑器）

**功能定位：直接通过 SQL 操作 PostgreSQL。**

SQL Editor
是数据库开发人员的重要工作台，适合复杂查询、结构变更、索引、函数、触发器和权限策略等操作。

#### 4.3.1 查询数据

``` sql
-- 查询全部商品
SELECT *
FROM products;

-- 查询库存不足的商品
SELECT
    id,
    name,
    stock
FROM products
WHERE stock < 10
ORDER BY stock ASC;

-- 统计商品数量
SELECT COUNT(*)
FROM products;
```

#### 4.3.2 创建表

``` sql
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    sku TEXT UNIQUE,
    price NUMERIC(10, 2) DEFAULT 0,
    stock INTEGER DEFAULT 0,
    created_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### 4.3.3 修改表结构

``` sql
ALTER TABLE products
ADD COLUMN description TEXT;
```

#### 4.3.4 创建索引

``` sql
CREATE INDEX idx_products_stock
ON products(stock);
```

索引可以帮助数据库更快地定位符合条件的记录，但索引也会占用空间，并增加写入维护成本，应根据查询模式设计。

#### 4.3.5 创建表关系

``` sql
CREATE TABLE categories (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL
);

ALTER TABLE products
ADD COLUMN category_id UUID
REFERENCES categories(id);
```

#### 4.3.6 创建 RLS 策略

假设 `products` 表已经存在 `owner_id` 字段：

``` sql
ALTER TABLE products
ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Users can view own products"
ON products
FOR SELECT
TO authenticated
USING (
    auth.uid() = owner_id
);
```

这条策略表示：经过认证的用户只能读取 `owner_id` 等于自己 Auth 用户 ID
的记录。实际系统还需要根据 INSERT、UPDATE、DELETE 等操作分别设计策略。

#### 4.3.7 保存 SQL Snippets

可以保存常用 SQL，例如：

-   初始化数据库脚本。
-   创建数据表脚本。
-   测试数据脚本。
-   RLS 策略脚本。
-   数据统计脚本。
-   数据清理脚本。

#### 4.3.8 Table Editor 与 SQL Editor 对比

  对比                 Table Editor     SQL Editor
  -------------------- ---------------- ------------------
  操作方式             可视化           SQL
  创建表               支持             支持
  插入数据             支持             支持
  复杂查询             相对有限         灵活
  JOIN 多表查询        不适合复杂场景   完整支持
  索引、函数、触发器   不适合           适合
  批量修改             相对有限         适合
  结构版本管理         不适合           可配合 Migration

**使用建议：** 以 SQL Editor 作为主要数据库开发工具，以 Table Editor
作为日常检查和简单数据维护工具。

执行更新、删除、结构变更前，先检查影响范围，并确保有适当备份。

------------------------------------------------------------------------

### 4.4 Database（数据库管理）

**功能定位：管理底层 PostgreSQL 数据库及其高级功能。**

Table Editor 和 SQL Editor 更偏向日常数据操作；Database
更偏向数据库本身的结构、性能和能力管理。

#### 4.4.1 Schema（模式）

PostgreSQL Schema 是数据库中的逻辑命名空间。

例如：

``` text
public
  ├── products
  ├── categories
  ├── warehouses
  ├── inventory
  ├── orders
  └── order_items
```

`public` 是常见的默认 Schema。

#### 4.4.2 Indexes（索引）

索引用于提升特定查询的效率。

常见类型：

  类型     常见用途
  -------- ----------------------------
  B-tree   等值、范围、排序等常规查询
  GIN      JSONB、全文搜索、数组等
  GiST     空间数据及特定复杂查询
  Hash     等值查询等特定用途

例如：

``` sql
CREATE INDEX idx_products_name
ON products(name);
```

索引不是越多越好。需要结合查询频率、数据规模、写入量和执行计划进行判断。

#### 4.4.3 Functions（数据库函数）

可以在 PostgreSQL 内部定义函数：

``` sql
CREATE OR REPLACE FUNCTION get_product_count()
RETURNS BIGINT
LANGUAGE SQL
AS $$
    SELECT COUNT(*)
    FROM products;
$$;
```

调用：

``` sql
SELECT get_product_count();
```

适合在数据库内部执行的数据计算和逻辑。

#### 4.4.4 Triggers（触发器）

触发器可以在指定数据事件发生时自动执行逻辑。

示例流程：

``` text
更新 products.stock
        │
        ▼
   Trigger 触发
        │
        ▼
写入 inventory_logs
```

常见用途：

-   自动记录数据修改历史。
-   自动维护统计字段。
-   维护数据关联。
-   写入审计记录。

触发器逻辑应保持清晰，避免隐藏过多业务行为，导致排错困难。

#### 4.4.5 Extensions（扩展）

PostgreSQL 有丰富的扩展生态：

  扩展        用途
  ----------- -----------------------
  pgvector    向量存储、AI 语义搜索
  PostGIS     地理空间数据处理
  pg_cron     定时执行 SQL 任务
  pg_trgm     模糊字符串搜索
  uuid-ossp   UUID 相关功能

例如，AI 知识库可以使用 `pgvector` 保存文档向量，支持语义检索。

#### 4.4.6 Backups（备份）

需要关注：

-   定期数据库备份。
-   备份恢复。
-   时间点恢复（Point-in-Time Recovery，依套餐和配置而定）。
-   数据库迁移和恢复流程。

**注意：** 数据库备份不等于完整项目备份。Storage
中的文件对象不应被假定包含在普通数据库备份中，需要单独规划文件备份。

#### 4.4.7 Migrations（数据库迁移）

Migration 用于记录数据库结构的演进过程。

例如：

``` text
supabase/
  └── migrations/
      ├── 202612010001_init.sql
      ├── 202612020001_add_products.sql
      └── 202612030001_add_barcode.sql
```

当开发环境新增字段时，应通过迁移文件记录变更，再按流程同步到测试和生产环境。

**使用建议：** 正式项目不要只依赖 Dashboard 手动改表。采用 Supabase
CLI + Migration + Git，可以让数据库结构和代码版本保持一致。

------------------------------------------------------------------------

### 4.5 Authentication（身份认证）

**功能定位：用户注册、登录、身份认证和会话管理。**

OA、ERP、库存管理等业务系统通常都需要 Authentication。

#### 4.5.1 Users（用户）

可以查看项目中的 Auth 用户及相关认证信息，例如：

  字段           含义
  -------------- ----------------------------
  User ID        用户唯一标识
  Email          邮箱
  Created At     创建时间
  Last Sign In   最近登录信息（若界面提供）

Auth 用户身份信息通常位于 Supabase
管理的认证体系中。业务资料和角色信息可以放在自建的 profile / role 表中。

#### 4.5.2 常见认证方式

  方式               说明
  ------------------ --------------------------------
  Email + Password   邮箱密码登录
  Magic Link         邮箱免密码登录
  OTP                一次性验证码
  Google OAuth       Google 登录
  GitHub OAuth       GitHub 登录
  Apple OAuth        Apple 登录
  Phone              手机号认证
  SAML SSO           企业单点登录，取决于套餐和配置

#### 4.5.3 Vue 3 初始化客户端

安装：

``` bash
npm install @supabase/supabase-js
```

初始化：

``` javascript
// src/lib/supabase.js
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
)

export default supabase
```

这里的 `VITE_SUPABASE_ANON_KEY`
代表公开客户端密钥变量名；如果项目使用新的 publishable
key，可以按实际密钥类型和项目配置调整命名。

#### 4.5.4 注册、登录、获取用户和退出

``` javascript
// 注册
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: '使用安全密码'
})

// 邮箱密码登录
const { data, error } =
  await supabase.auth.signInWithPassword({
    email: 'user@example.com',
    password: '使用安全密码'
  })

// 获取当前用户
const {
  data: { user }
} = await supabase.auth.getUser()

// 退出登录
await supabase.auth.signOut()
```

示例中的密码仅为占位说明，不应使用弱密码或将真实用户密码硬编码在代码中。

#### 4.5.5 Session（会话）

常见概念：

-   **Access Token**：访问令牌。
-   **Refresh Token**：刷新令牌。
-   **JWT**：JSON Web Token。
-   **Session**：用户会话状态。

监听认证状态：

``` javascript
supabase.auth.onAuthStateChange(
  (event, session) => {
    console.log(event)
    console.log(session)
  }
)
```

#### 4.5.6 Authentication 与 Authorization 的区别

-   **Authentication（身份认证）**：你是谁？
-   **Authorization（授权）**：你能做什么？

例如库存系统：

  角色       业务权限示例
  ---------- ------------------------------
  Employee   查看商品、创建出入库记录
  Manager    查看本仓库数据、审核出入库
  Admin      管理所有仓库、用户和系统配置

常见结构：

``` text
auth.users
    │
    ▼
user_profiles
    ├── id
    ├── username
    └── role
          │
          ▼
      RLS Policies
          │
          ▼
      业务数据访问
```

Auth 负责确认用户身份；角色和业务权限通常需要结合数据库表、RLS Policy
和可信任服务端逻辑实现。

**重要：** 不要仅依靠 Vue Router 路由守卫或 Pinia
中的角色变量保护数据。真正的数据访问权限必须由数据库或可信任服务端校验。

------------------------------------------------------------------------

### 4.6 Storage（文件存储）

**功能定位：上传、保存、管理和访问文件。**

可以把 Storage 理解为云端对象存储服务。

传统方式：

``` text
用户上传图片
     │
     ▼
Node.js / Go 后端
     │
     ▼
本地磁盘或对象存储
     │
     ▼
返回文件 URL
```

使用 Supabase Storage，可以通过 SDK 操作文件。

#### 4.6.1 Buckets（存储桶）

Bucket 是 Storage 的核心组织单位。

例如：

``` text
Storage
  ├── avatars
  │    ├── user_001.png
  │    └── user_002.png
  ├── product-images
  │    ├── product_001.jpg
  │    └── product_002.jpg
  ├── documents
  │    ├── contract.pdf
  │    └── invoice.pdf
  └── attachments
       └── ...
```

#### 4.6.2 Public 与 Private

  类型             访问方式
  ---------------- -------------------------
  Public Bucket    文件可通过公开 URL 访问
  Private Bucket   需要通过授权机制访问

典型建议：

-   用户头像、公开商品图片：视业务情况使用 Public。
-   员工合同、财务报表、私人附件：使用 Private，并配置访问策略。

不要把所有文件都放在公开 Bucket 中。

#### 4.6.3 Vue 上传文件

``` javascript
const file = event.target.files[0]

const filePath = `products/${Date.now()}-${file.name}`

const { data, error } = await supabase.storage
  .from('product-images')
  .upload(filePath, file)
```

获取公开 URL：

``` javascript
const { data } = supabase.storage
  .from('product-images')
  .getPublicUrl(filePath)

console.log(data.publicUrl)
```

私有文件可以生成限时签名 URL：

``` javascript
const { data, error } = await supabase.storage
  .from('documents')
  .createSignedUrl(filePath, 3600)
```

`3600` 表示有效期 3600 秒。

#### 4.6.4 常见应用

  项目       文件类型
  ---------- --------------------------
  OA         请假附件、合同、审批文件
  ERP        产品图片、采购单、发票
  社交平台   用户头像、动态图片
  博客       封面图、文章配图
  AI 应用    文档、PDF、知识库文件
  旅游规划   景点图片、行程附件

------------------------------------------------------------------------

### 4.7 Edge Functions（边缘函数）

**功能定位：在 Supabase 服务端运行无服务器函数。**

Edge Functions 适合承载不宜放在浏览器中的业务逻辑，例如：

-   调用第三方支付接口。
-   处理敏感业务数据。
-   调用 AI 模型 API。
-   发送邮件。
-   执行复杂业务校验。
-   生成安全的文件下载链接。
-   对接第三方系统。

#### 4.7.1 运行流程

``` text
Vue 3 前端
    │
    │ HTTP Request
    ▼
Supabase Edge Function
    │
    ├── 参数验证
    ├── 身份验证
    ├── 业务处理
    ├── 调用第三方 API
    └── 数据库操作
    │
    ▼
PostgreSQL / 外部服务
    │
    ▼
返回 JSON
    │
    ▼
Vue 3 前端
```

Edge Functions 使用 Deno 运行环境，主要使用 TypeScript 编写。

#### 4.7.2 AI 商品描述生成示例

前端调用：

``` javascript
const { data, error } = await supabase.functions.invoke(
  'generate-description',
  {
    body: {
      name: '无线蓝牙耳机',
      category: '电子产品'
    }
  }
)
```

服务端可以依次：

1.  验证用户身份。
2.  验证请求参数。
3.  从服务端环境变量读取 AI API Key。
4.  调用 AI 模型。
5.  返回生成结果。

这样可以避免将第三方 AI API Key 暴露在浏览器中。

#### 4.7.3 Edge Functions 与 Database Functions

  对比             Edge Functions            Database Functions
  ---------------- ------------------------- --------------------------
  运行环境         Deno                      PostgreSQL
  主要语言         TypeScript / JavaScript   SQL / PL/pgSQL 等
  适合任务         HTTP 业务接口             数据库内部逻辑
  调用第三方 API   适合                      通常不适合
  操作数据库       可以                      直接操作
  典型用途         支付、AI、邮件            统计、数据计算、触发流程

#### 4.7.4 建议的函数组织方式

``` text
Vue 3
  │
  ├── Supabase Auth
  ├── Supabase Database
  ├── Supabase Storage
  └── Edge Functions
          ├── create-order
          ├── approve-order
          ├── send-email
          ├── generate-report
          └── ai-assistant
```

普通 CRUD 可以直接通过 SDK + RLS
完成；涉及敏感操作、第三方服务和可信任业务规则的逻辑，再考虑 Edge
Functions。

------------------------------------------------------------------------

### 4.8 Compute（计算资源）

**功能定位：管理项目底层数据库计算资源。**

Compute 与 Edge Functions 不同。这里主要关注 PostgreSQL 实例运行所需的
CPU、内存和相关资源。

可以简化理解为：

``` text
Supabase Project
      │
      ▼
  Compute Instance
      │
      ├── CPU
      ├── RAM
      ├── Database Connections
      └── I/O
```

#### 4.8.1 主要关注指标

  指标           含义
  -------------- ------------------------------
  CPU            数据库查询和计算所需处理能力
  RAM            缓存、查询执行等内存资源
  Connections    数据库连接资源
  I/O            磁盘读写性能
  Compute Size   计算实例规格

#### 4.8.2 何时需要关注？

小型项目可能只有少量用户、少量数据和较低请求量；随着业务增长，数据库可能出现：

-   查询变慢。
-   连接压力增加。
-   CPU 使用率升高。
-   内存压力增加。
-   磁盘读写瓶颈。

排查时应先检查
SQL、索引、连接管理和查询模式，再判断是否需要升级计算规格。

**注意：** Compute 不是可随意部署任意 Go、Python 或 Node.js
常驻服务的通用 VPS。具体规格和配置取决于 Supabase
套餐及其当前提供的选项。

------------------------------------------------------------------------

### 4.9 Realtime（实时通信）

**功能定位：让客户端实时接收数据库变化和其他客户端的消息。**

传统多人协作应用可能需要自行维护 WebSocket、Socket.IO、Redis Pub/Sub
等基础设施。Supabase Realtime 提供了相关能力。

主要包括三种能力：

#### 4.9.1 Postgres Changes（数据库变更监听）

例如 A 用户新增一条库存记录：

``` text
用户 A
  │
  ▼
PostgreSQL
  │
  ▼
数据库 INSERT
  │
  ▼
Realtime
  ├── 推送给用户 B
  ├── 推送给用户 C
  └── 推送给用户 D
```

Vue 订阅示例：

``` javascript
const channel = supabase
  .channel('inventory-changes')
  .on(
    'postgres_changes',
    {
      event: '*',
      schema: 'public',
      table: 'inventory'
    },
    (payload) => {
      console.log('数据库发生变化:', payload)
    }
  )
  .subscribe()
```

事件类型：

  事件     含义
  -------- --------------------
  INSERT   新增记录
  UPDATE   修改记录
  DELETE   删除记录
  `*`      所有支持的变更事件

实际使用前，需要按 Supabase Realtime 文档配置数据库表的变更发布，并考虑
RLS 和订阅权限。

#### 4.9.2 Broadcast（消息广播）

Broadcast 用于实时发送消息，不要求每条消息都先写入业务表。

适合：

-   多人协作编辑。
-   实时聊天。
-   用户操作通知。
-   游戏状态同步。
-   自定义实时事件。

#### 4.9.3 Presence（在线状态）

Presence 用于跟踪在线用户和其状态。

例如：

``` text
当前协作编辑者：

Kevin   ● 在线
Alice   ● 在线
Bob     ○ 离线
```

适合：

-   显示在线人数。
-   显示正在编辑的用户。
-   显示协作状态。
-   实时同步用户在线信息。

#### 4.9.4 旅游行程协作场景

多人共同编辑一份旅游行程：

``` text
Trip: 广西四日游

Day 1
  ├── 08:00 出发
  ├── 12:00 午餐
  └── 15:00 景区游玩

Day 2
  ├── 09:00 早餐
  └── 10:00 景点打卡
```

用户 A 修改 Day 1 活动后，用户 B
可以实时接收数据库变更，不需要手动刷新页面。

**重要：**
实时推送不等于自动解决多人同时修改同一条记录时的冲突。并发编辑仍需要版本号、乐观锁、冲突检测或其他策略。

------------------------------------------------------------------------

### 4.10 Advisors（自动诊断）

**功能定位：自动检查数据库安全性、性能及部分服务健康问题。**

Advisors 不是人工客服，而是一套自动化检查和建议机制。

#### 4.10.1 Security Advisor（安全顾问）

可能检查：

  检查项                      可能风险
  --------------------------- ----------------------------
  RLS Disabled                数据表没有启用行级安全
  RLS Enabled No Policy       启用 RLS 但没有对应策略
  Public Bucket               公开存储桶可能暴露敏感文件
  Sensitive Columns Exposed   敏感字段可能被不恰当地暴露
  Permissive RLS Policy       RLS 策略过于宽松

例如员工表包含薪资：

``` sql
CREATE TABLE employees (
    id UUID PRIMARY KEY,
    name TEXT,
    salary NUMERIC
);
```

如果访问控制配置不正确，员工薪资可能被不恰当地读取。

Security Advisor
可以帮助发现部分配置风险，但不能替代完整的权限设计和人工安全审查。

#### 4.10.2 Performance Advisor（性能顾问）

可能检查：

-   外键缺少索引。
-   重复索引。
-   表缺少主键等结构问题。
-   表膨胀等数据库维护问题。
-   查询性能方面的潜在问题。

例如：

``` sql
SELECT *
FROM orders
WHERE user_id = '某个用户ID';
```

如果经常按 `user_id` 查询，可以评估是否需要建立索引：

``` sql
CREATE INDEX idx_orders_user_id
ON orders(user_id);
```

#### 4.10.3 使用建议

重要数据库结构修改后，以及正式上线前，检查 Advisors。

不要看到所有警告就盲目修复：有些提示需要结合实际业务访问模型判断。

------------------------------------------------------------------------

### 4.11 Observability（可观测性）

**功能定位：从整体维度观察项目运行状态。**

Observability
不只是查看错误日志，而是通过指标、统计和日志等信息，理解系统内部发生了什么。

常见监控维度：

  监控项目         关注内容
  ---------------- ------------------------
  Database         查询、连接、数据库资源
  API              请求量、错误率
  Auth             注册、登录、认证错误
  Storage          文件上传、下载、错误
  Realtime         实时连接和通信情况
  Edge Functions   函数调用及执行情况

#### 典型排查案例

用户反馈商品列表加载很慢：

1.  **Database**：检查慢 SQL、连接压力和资源瓶颈。
2.  **API**：检查请求响应情况和错误率。
3.  **Logs**：查看具体请求和错误日志。
4.  **Advisors**：检查索引和其他性能建议。

Supabase 提供针对数据库、Auth、Storage、Realtime、API
等服务的监控信息；报告范围和保留周期可能受套餐限制。

------------------------------------------------------------------------

### 4.12 Logs（日志）

**功能定位：查看和排查项目各项服务产生的运行日志。**

Observability 更关注整体运行状态；Logs 更关注具体发生了什么事件。

常见日志来源：

  日志来源             主要用途
  -------------------- ----------------------
  API Logs             查看 API 请求情况
  Postgres Logs        查看数据库相关事件
  Auth Logs            查看认证相关事件
  Storage Logs         查看文件操作情况
  Edge Function Logs   查看函数运行情况
  Realtime Logs        查看实时服务相关事件

#### 4.12.1 常见错误排查

假设 Vue 前端执行：

``` javascript
const { data, error } = await supabase
  .from('products')
  .select('*')
```

可能遇到：

**401 Unauthorized**

优先检查：

-   用户是否已经登录？
-   Access Token 是否有效？
-   JWT 是否正确传递？

**403 Forbidden**

优先检查：

-   当前用户是否具有访问权限？
-   RLS Policy 是否正确？
-   数据库角色是否具有对应权限？

**500 Internal Server Error**

优先检查：

-   SQL 是否执行失败？
-   数据库函数是否报错？
-   服务端是否发生异常？
-   Edge Function 是否执行失败？

错误状态码只能提供排查方向，不能单凭状态码断定根因；需要结合响应内容、Network
面板和服务端日志判断。

#### 4.12.2 浏览器 Console 与 Supabase Logs

  对比                     浏览器 Console       Supabase Logs
  ------------------------ -------------------- ----------------------
  前端 JavaScript 错误     适合                 通常不记录
  API 请求错误             可看到客户端结果     可查看服务端相关日志
  SQL 错误                 通常只看到返回结果   可查看相关数据库日志
  Auth 服务错误            部分可见             可查看相关日志
  Edge Function 内部错误   通常只看到调用结果   可查看函数日志

生产环境排错不应只依靠 `console.log()`。

------------------------------------------------------------------------

### 4.13 Integrations（第三方集成）

**功能定位：连接 Supabase 与外部服务及工具。**

现代应用通常会组合多个服务：

``` text
Vue 3
  │
  ▼
Supabase
  ├── PostgreSQL
  ├── Authentication
  ├── Storage
  ├── Realtime
  └── Edge Functions
        │
        ├── OpenAI
        ├── Stripe
        ├── Sentry
        ├── GitHub
        └── 其他第三方服务
```

常见服务及用途：

  服务                  典型用途
  --------------------- ------------------------------
  OpenAI                AI 对话、文本生成、Embedding
  Stripe                支付与订阅
  Sentry                错误监控
  GitHub                代码及开发工作流
  外部数据库/数据平台   数据同步和分析
  日志平台              日志导出及集中管理

以 AI 库存管理系统为例：

-   Supabase：保存商品、库存和用户。
-   OpenAI：根据商品信息生成描述。
-   Sentry：监控前端异常。
-   GitHub：管理项目代码。
-   Vercel：部署 Vue 前端。

**注意：** Integrations
不代表这些服务已经自动连接，也不代表每项功能都包含在免费套餐中。具体需要根据集成类型授权和配置。

------------------------------------------------------------------------

### 4.14 Project Settings（项目设置）

**功能定位：管理项目级配置。**

这里是项目配置中心。不同服务的部分设置也可能分布在各自的服务设置页面。

#### 4.14.1 General（常规设置）

可能包括：

-   项目名称。
-   项目 ID。
-   项目区域。
-   项目管理信息。
-   暂停或删除项目等高风险操作。

#### 4.14.2 API 配置

重点关注：

-   Project URL。
-   API Keys。
-   API 访问配置。
-   Schema 暴露范围。

这些配置关系到 Vue 前端如何连接 Supabase。

#### 4.14.3 Database 配置

可能涉及：

-   数据库连接信息。
-   数据库密码。
-   连接池相关设置。
-   数据库网络访问控制。
-   SSL 配置。

#### 4.14.4 Authentication 配置

例如：

-   Site URL。
-   Redirect URLs。
-   邮件认证设置。
-   OAuth Provider。
-   JWT 相关配置。
-   MFA 设置。

Redirect URLs 配置不正确时，OAuth 登录或邮箱验证后可能无法正确跳回 Vue
应用。

#### 4.14.5 API Keys 与环境变量

此前 Vue + Vercel 部署中常见的错误：

``` text
Uncaught Error: supabaseUrl is required
```

通常意味着前端没有正确读取 Supabase URL。

本地 `.env` 示例：

``` env
VITE_SUPABASE_URL=https://xxxx.supabase.co
VITE_SUPABASE_ANON_KEY=xxxx
```

在 Vercel 项目环境变量中也需要配置对应变量，并重新构建部署。

安全注意事项：

-   `.env` 不要提交到 GitHub。
-   `VITE_` 前缀变量会被打包进浏览器，不能放秘密密钥。
-   `service_role` 和 `secret key` 必须保存在可信任服务端。
-   开发环境和生产环境最好使用不同的 Supabase 项目。

------------------------------------------------------------------------

## 五、各功能如何协同工作

理解菜单之间的协作关系，比单独记住菜单名称更重要。

### 5.1 Vue 3 + Supabase 整体架构

``` text
┌────────────────────────────────────┐
│             Vue 3 前端              │
│                                    │
│ Vue Router / Pinia / Tailwind CSS  │
└─────────────────┬──────────────────┘
                  │
                  │ Supabase JS SDK / HTTP
                  ▼
┌────────────────────────────────────┐
│           Supabase Backend         │
│                                    │
│  ┌─────────────┐  ┌──────────────┐  │
│  │Authentication│  │  Database   │  │
│  │  身份认证    │  │ PostgreSQL  │  │
│  └─────────────┘  └──────────────┘  │
│                                    │
│  ┌─────────────┐  ┌──────────────┐  │
│  │   Storage   │  │  Realtime    │  │
│  │  文件存储    │  │  实时通信     │  │
│  └─────────────┘  └──────────────┘  │
│                                    │
│  ┌──────────────────────────────┐  │
│  │       Edge Functions         │  │
│  │       服务端业务逻辑           │  │
│  └──────────────────────────────┘  │
│                                    │
│        RLS / Policies              │
│          行级权限控制               │
└────────────────────────────────────┘

┌────────────────────────────────────┐
│           项目管理与运维             │
│                                    │
│ Table Editor / SQL Editor          │
│ Advisors / Observability / Logs    │
│ Integrations / Project Settings   │
└────────────────────────────────────┘
```

### 5.2 员工登录并创建商品的完整流程

1.  **Authentication**：验证员工身份。
2.  **Vue 3**：调用 Supabase SDK。
3.  **PostgreSQL**：接收商品新增请求。
4.  **RLS**：判断员工是否有新增商品的权限。
5.  **Database**：保存商品记录。
6.  **Realtime**：通知其他在线用户（如果已配置订阅）。
7.  **Storage**：保存商品图片。
8.  **Logs**：记录相关服务运行情况。
9.  **Advisors**：帮助检查数据库安全及性能。

### 5.3 各菜单的职责边界

  功能               主要回答的问题
  ------------------ --------------------------------
  Project Overview   项目整体状态如何？
  Table Editor       表里有哪些数据？
  SQL Editor         如何查询或修改数据库？
  Database           数据库结构和底层能力如何管理？
  Authentication     当前用户是谁？
  Storage            文件存在哪里、谁能访问？
  Edge Functions     服务端应该执行什么业务逻辑？
  Compute            数据库计算资源是否足够？
  Realtime           数据或消息如何实时传递？
  Advisors           有哪些安全或性能问题？
  Observability      系统整体运行得怎么样？
  Logs               具体发生了什么错误或事件？
  Integrations       如何连接外部服务？
  Project Settings   项目级配置在哪里管理？

------------------------------------------------------------------------

## 六、开发者学习优先级

以下是面向 Vue 3 + Supabase 开发者的学习建议，不是功能重要性的绝对排名。

  优先级   功能               学习重点
  -------- ------------------ ----------------------------
  1        Table Editor       表结构、字段、关系
  2        SQL Editor         SQL、JOIN、索引、事务
  3        Authentication     注册、登录、JWT、Session
  4        Database           PostgreSQL、RLS、Functions
  5        Storage            Bucket、文件上传、权限
  6        Edge Functions     服务端逻辑、第三方 API
  7        Realtime           WebSocket、多人协作
  8        Advisors           安全及性能诊断
  9        Logs               故障排查
  10       Observability      性能和服务监控
  11       Project Settings   项目配置及密钥管理
  12       Integrations       第三方生态
  13       Compute            数据库计算资源管理

生产环境中，安全、备份、监控应从项目早期就纳入考虑，而不是等到最后才补。

------------------------------------------------------------------------

## 七、容易踩坑的关键问题

### 7.1 Supabase 不等于简单的数据库 API

Supabase 底层是
PostgreSQL，具备关系型数据库的完整能力。应当理解关系、约束、索引、事务、权限和查询优化，而不只是把它当作存储
JSON 的服务。

### 7.2 RLS 是核心安全机制

前端隐藏按钮不等于权限控制。数据库必须真正限制用户能够访问哪些数据。

### 7.3 不要把敏感密钥放进 Vue 前端

公开客户端密钥可以用于浏览器；高权限密钥必须放在可信任的服务端环境中。

### 7.4 不要把所有业务逻辑都写在 Vue

-   普通 CRUD：可以通过 Supabase SDK + RLS 完成。
-   敏感业务操作：放在 Edge Functions 或其他可信任后端。
-   数据库内部计算和数据完整性逻辑：视情况使用 SQL、函数、触发器和约束。

### 7.5 不要忽略数据库版本管理

正式项目应考虑：

``` text
本地开发
   │
   ▼
SQL Migration
   │
   ▼
Git 版本管理
   │
   ▼
测试环境验证
   │
   ▼
生产环境部署
```

不要只依赖 Dashboard
手动修改生产数据库，否则开发、测试和生产环境可能逐渐不一致。

### 7.6 数据库备份不等于完整项目备份

需要分别考虑：

-   PostgreSQL 数据。
-   Storage 文件对象。
-   Edge Functions 源代码。
-   数据库 Migration。
-   环境变量和密钥配置。
-   前端代码及部署配置。

------------------------------------------------------------------------

## 八、推荐的 Vue 3 + Supabase 项目实践路线

建议通过一个小型库存管理系统，把核心功能串联起来。

### 阶段 1：数据库基础

目标：

-   创建 `products`、`categories`、`warehouses`、`inventory` 表。
-   理解 UUID、主键、外键、唯一约束。
-   学会 SELECT、INSERT、UPDATE、DELETE、JOIN。
-   学习索引和事务基础。

### 阶段 2：用户认证

目标：

-   实现注册、登录、退出。
-   获取当前用户。
-   监听 Session 状态。
-   使用 Vue Router 控制页面访问。
-   建立用户 Profile 表。

### 阶段 3：RLS 与角色权限

目标：

-   设计 Employee、Manager、Admin 角色。
-   建立角色与用户的关联。
-   为不同业务表编写 RLS Policy。
-   验证用户只能访问授权的数据。
-   不依赖前端变量作为最终权限判断。

### 阶段 4：文件存储

目标：

-   创建 `avatars`、`product-images`、`documents` Bucket。
-   实现图片上传。
-   保存文件路径。
-   实现公开文件和私有文件访问。
-   配置 Storage 访问策略。

### 阶段 5：Edge Functions

目标：

-   创建一个服务端函数。
-   验证用户身份。
-   校验请求参数。
-   调用第三方 API。
-   安全管理服务端密钥。

### 阶段 6：Realtime

目标：

-   监听库存变更。
-   实现多人实时刷新。
-   显示在线用户。
-   处理重复事件和并发修改。

### 阶段 7：上线与运维

目标：

-   使用 Migration 管理数据库结构。
-   配置 Vercel 环境变量。
-   检查 Advisors。
-   熟悉 Logs。
-   观察 Observability 指标。
-   制定数据库和文件备份方案。

### 推荐项目目录结构

``` text
inventory-management/
│
├── src/
│   ├── assets/
│   ├── components/
│   ├── layouts/
│   ├── pages/
│   ├── router/
│   ├── stores/
│   ├── composables/
│   ├── lib/
│   │   └── supabase.js
│   ├── services/
│   └── main.js
│
├── supabase/
│   ├── migrations/
│   └── functions/
│       ├── create-order/
│       ├── approve-order/
│       └── generate-report/
│
├── .env
├── .env.example
├── package.json
└── vite.config.js
```

其中：

-   `src/lib/supabase.js`：初始化 Supabase 客户端。
-   `src/services/`：封装业务数据访问。
-   `src/stores/`：Pinia 状态管理。
-   `supabase/migrations/`：数据库迁移脚本。
-   `supabase/functions/`：Edge Functions 服务端函数。

------------------------------------------------------------------------

## 九、官方文档

以下链接为 Supabase 官方文档入口，适合进一步深入学习。

  ----------------------------------------------------------------------------------------
  主题                                官方文档
  ----------------------------------- ----------------------------------------------------
  Database                            https://supabase.com/docs/guides/database/overview

  Authentication                      https://supabase.com/docs/guides/auth

  Storage                             https://supabase.com/docs/guides/storage

  Edge Functions                      https://supabase.com/docs/guides/functions

  Realtime                            https://supabase.com/docs/guides/realtime

  Observability                       https://supabase.com/docs/guides/observability

  Supabase CLI                        https://supabase.com/docs/guides/cli

  Local Development                   https://supabase.com/docs/guides/local-development
  ----------------------------------------------------------------------------------------

具体功能、界面位置、套餐限制和可用配置可能随 Supabase
产品更新而变化，应以当前官方文档和项目控制台为准。

------------------------------------------------------------------------

## 十、术语速查表

  术语            中文解释                       简要说明
  --------------- ------------------------------ -------------------------------
  BaaS            后端即服务                     托管式后端能力集合
  PostgreSQL      关系型数据库                   Supabase 的核心数据库
  Schema          数据库模式                     数据库对象的逻辑命名空间
  Table           数据表                         保存结构化记录
  Primary Key     主键                           唯一标识一条记录
  Foreign Key     外键                           建立表间引用关系
  Index           索引                           帮助提升查询效率
  RLS             行级安全                       按记录控制数据访问
  Policy          策略                           定义何种角色可执行何种操作
  JWT             JSON Web Token                 常见身份令牌格式
  Session         会话                           用户认证状态
  OAuth           开放授权                       第三方身份认证授权机制
  Bucket          存储桶                         文件存储的组织单位
  Signed URL      签名 URL                       限时访问私有文件的链接
  Edge Function   边缘函数                       服务端无服务器函数
  Deno            JavaScript/TypeScript 运行时   Edge Functions 使用的运行环境
  Realtime        实时通信                       实时数据、消息和状态能力
  Broadcast       消息广播                       实时发送自定义消息
  Presence        在线状态                       跟踪在线用户及状态
  Trigger         触发器                         数据事件触发数据库逻辑
  Migration       数据库迁移                     版本化管理数据库结构变更
  Extension       数据库扩展                     为 PostgreSQL 增加能力
  Observability   可观测性                       通过指标、日志等理解系统状态
  Logs            日志                           记录服务运行事件
  Advisor         自动诊断                       检查安全、性能等问题
  Compute         计算资源                       数据库运行所需计算资源

------------------------------------------------------------------------

## 总结

Supabase Dashboard
的侧边栏并不是一组互不相关的管理菜单，而是一套完整后端平台的不同管理入口。

对于 Vue 3 开发者，最重要的能力组合是：

``` text
PostgreSQL + SQL
        │
        ▼
Authentication + RLS
        │
        ▼
Vue 3 + Supabase SDK
        │
        ├── Storage
        ├── Realtime
        └── Edge Functions
                 │
                 ▼
           第三方服务
```

学习重点建议放在三个方面：

1.  **数据库设计与 SQL**：决定数据模型是否合理、查询是否高效。
2.  **Authentication 与 RLS**：决定用户身份和数据访问是否安全。
3.  **Edge Functions
    与服务端架构**：决定复杂业务逻辑和第三方服务能否安全、可靠地接入。

掌握这三个部分，再逐步补充 Storage、Realtime、监控和部署，就能够利用 Vue
3 + Supabase 构建相当完整的 ERP、OA、库存管理、旅游协作和 AI 应用。
