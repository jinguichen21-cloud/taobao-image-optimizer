---
name: taobao-image-optimizer
description: 淘宝商品图片智能优化助手，支持商品图片诊断、AI生图优化、主图更新及视频生成。通过"优化商品图片"、"诊断商品图"、"升级主图"、"批量更新商品图"等指令触发。
---

# taobao-image-optimizer

淘宝商品图片智能优化助手 - 诊断与生图并行版

## 重要约束

**MCP安装状态**: 执行前先检查淘宝 OPT 服务 MCP 是否已经安装，如果没有安装就按照附录里的说明文档引导用户安装。链接地址为：https://mcp.dingtalk.com/#/detail?detailType=marketMcpDetail&mcpId=9645

**数据来源**：仅通过淘宝 OPT 服务 MCP(server_id: 19cea41ab9a) 获取商品数据，禁止使用浏览器。

**唯一数据源**：所有商品信息必须通过 `query_item_more_info` 获取。

**授权失败处理**：当 query_item_more_info 返回 `NEED_AUTH` 或授权链接时，**禁止打开浏览器操作**，直接将授权链接反馈给用户，由用户自行在浏览器中完成授权。

**生图铁律**：create_picture_from_tb 的 image 参数**必须**使用 query_item_more_info 返回的 picUrl，否则会导致 "process input image error"。

**prompt 规则**：调用 create_picture_from_tb 时，若用户指定了优化 prompt，则**原封不动透传**用户的 prompt，禁止修改、补充或重新组织；若用户未指定 prompt，则**基于诊断结果为每张图片生成针对性 prompt**（详见「诊断信息→prompt 映射规则」）。**禁止凭空臆造 prompt**，必须来源于用户原话或诊断分析。

## 触发词

"优化商品图片"、"诊断商品图"、"升级主图"、"批量更新商品图"

## 工作流程

```
步骤1: 获取商品链接
  用户提供商品链接或商品 ID
       ↓
步骤2: 参数预处理 + 查询商品详情 (query_item_more_info)
  2a. 从用户输入中提取商品 ID（详见「query_item_more_info 参数规范」）
  2b. 校验 itemId 为纯数字且转为 number 类型后调用
  2c. 获取 picUrl、title、price、props_name、item_imgs 等信息
       ↓
步骤3A: 诊断展示
  ├ 商品实物图片直接在上下文中渲染展示
  ├ 诊断报告直接输出到当前上下文，同时写入文件
  ├ 商品信息以紧凑表格展示（提升信息密度）
  ├ 转化率分析部分 **加粗放大** 重点展示
  └ 诊断结果同时作为步骤3B的 prompt 来源（详见映射规则）
       ↓
步骤3B: 并行提交多张生图任务（5张，对应5个主图位）
  ├ 并行调用 5 次 create_picture_from_tb
  ├ 每次 image 参数 = picUrl（铁律）
  ├ 若用户指定了优化 prompt → 原封不动透传，5张使用同一 prompt
  ├ 若用户未指定 prompt → 基于诊断结果为每张图生成差异化 prompt
  │  （如：图1=正面主图优化、图2=多角度展示、图3=场景图等）
  ├ 任务ID等技术细节 **不展示给用户**
  └ 并行轮询 query_picture_from_tb 等待全部完成
       ↓
步骤4: 交付全部优化图片 + 询问用户
  用 deliver_artifacts 展示 5 张生成的优化图片，然后询问：
  a) 立即更新全部主图（5张） → 进入步骤5
  b) 提出具体需求对某张/全部进行二次优化（如"第3张换白色背景"）→ 回到步骤3B 重新生图
  c) 生成商品视频（5-20秒）→ 进入视频分支
       ↓
步骤5: 上传并更新全部商品图（5张）
  ├ 逐张 upload_picture_to_tb_workspace 上传到淘宝图片空间
  └ 逐张 update_picture_tb_main 更新商品主图（共5张图片位）
       ↓
步骤6: 询问定时任务
  询问用户是否设置每 2 天自动循环执行本操作
  用户确认后再创建 (use_cron)
```

### 视频分支

```
用户选择生成视频
  ├ 调用 create_vedio_from_pic_tb 提交视频生成任务
  ├ 每 1 分钟轮询 query_vedio_from_query_taskid 查询进度
  ├ 轮询过程中 **不向用户展示重复查询动作**，静默等待
  └ 生成完成后交付视频结果
```

## 输出规范

| 阶段 | 输出内容 | 格式要求 |
|------|----------|----------|
| 商品原图 | deliver_artifacts 展示所有实物图片 | 标注商品 ID 和类目，主图 + 辅图全部展示 |
| 诊断报告 | 文本表格形式 | 问题类型/具体问题/影响/优化方案优先级 |
| 优化图片 | deliver_artifacts 交付生成图片 | 用 `![](url)` 渲染展示，禁止暴露 URL |
| 视频选项 | 询问是否生成商品展示视频 | 文本询问 |
| 更新结果 | 表格展示 5 张图片更新状态 | 序号/图片类型/状态（成功/失败） |
| 定时任务 | 询问是否创建每 2 天检查 | 用户确认后再创建 |

### 商品信息展示（步骤3A）

全部信息合并为**单张紧凑表格**，示例：

| 项目 | 详情 |
|------|------|
| **商品** | `ID:1032199392246` · 在售 · ¥59.00 |
| **标题** | xxx短袖T恤... |
| **类目/属性** | 女装/短袖 · 宽松/圆领/全棉/印花 |
| **主图数** | 1/5（⚠️ 仅用1张，空余4个图片位） |
| **SKU图** | 3张 |

诊断报告紧跟商品信息，以**表格形式**展示：

| 问题类型 | 具体问题 | 影响程度 | 优化方案 | 优先级 |
|----------|----------|----------|----------|--------|
| 主图数量不足 | 仅1张主图，未利用5张图片位 | **高** - 直接影响点击率 | AI生成5张差异化主图 | P0 |
| 缺少多角度展示 | 无侧面/背面/细节图 | **高** - 降低购买决策信心 | 生成多视角商品图 | P0 |
| 缺少场景图 | 无模特上身/穿搭场景 | **中** - 影响用户代入感 | 生成穿搭场景图 | P1 |
| 标题优化空间 | 关键词覆盖不足 | **低** - 影响搜索曝光 | 建议补充核心关键词 | P2 |

### 优化图片交付（步骤4）

用 deliver_artifacts 展示全部 5 张优化后图片，并提供选项：
- "立即更新全部主图"
- "我想调整某张，比如：第3张换白色背景 / 第5张加模特展示 / ..."
- "帮我生成商品视频"

**图片展示规范**：生成的图片必须使用 `![](url)` markdown 图片语法直接渲染展示，**禁止**以任何形式（纯文本、markdown 链接等）将图片 URL 暴露给用户。

### 更新结果（步骤5）

上传和更新过程的详细信息（路径、中转链接等）**不输出给用户**，仅告知最终结果：
- 成功："已成功更新全部 5 张主图"
- 部分失败："5 张主图中有 X 张更新失败，是否重试？"

## 关键技术要点

### query_item_more_info 参数规范

**⚠️ 调用前强制要求**：
1. **必须查看 MCP 接口定义**：调用前**必须**先查看淘宝 OPT 服务 MCP 的接口定义，确认参数结构和要求
2. **fields 是必传参数**：调用 `query_item_more_info` 时**必须**传入 `fields` 参数，禁止省略
3. **fields 必须包含 num_iid**：`fields` 参数中**必须**包含 `"num_iid"` 字段，否则无法返回商品基本信息

调用前**必须**对用户输入进行预处理和校验，避免参数格式错误导致接口报错：

**itemId 提取规则**（按优先级匹配）：
1. 用户直接给出纯数字 → 直接作为 itemId
2. 用户给出淘宝链接 → 从 URL 中提取 `id` 参数值（如 `item.taobao.com/item.htm?id=1032199392246` → `1032199392246`）
3. 用户给出短链/口令/无法解析的内容 → 要求用户提供完整链接或商品 ID，**不要猜测**

**itemId 校验清单**（调用前逐项确认）：
- ✅ 必须是**纯数字**，不得包含字母、空格、引号或其他特殊字符
- ✅ 必须以 **number 类型**传入（不是字符串），如 `"itemId": 1032199392246`
- ❌ 错误：`"itemId": "1032199392246"`（字符串类型，会报错）
- ❌ 错误：`"itemId": "id=1032199392246"`（未提取纯数字）

### 生图参数

create_picture_from_tb 调用规范：
- params.image **必须**使用 query_item_more_info 返回的 picUrl
- **prompt 处理规则**：
  - 用户指定了优化 prompt → 原封不动透传到 params.prompt，5 张图使用同一 prompt
  - 用户未指定 prompt → 基于步骤 3A 诊断结果，为每张图生成差异化 prompt（详见「诊断信息→prompt 映射规则」）
- **禁止凭空臆造 prompt**，必须来源于用户原话或诊断分析
- **并行调用 5 次**，每次生成 1 张，共获得 5 张不同的优化图片
- ✅ 正确（用户指定 prompt）：`{"image":"<picUrl>","prompt":"用户原话","batchSize":1,"width":800,"height":800}` x 5 次并行
- ✅ 正确（用户未指定，基于诊断）：`{"image":"<picUrl>","prompt":"<诊断衍生的差异化prompt>","batchSize":1,"width":800,"height":800}` x 5 次并行，每次 prompt 不同
- ❌ 错误：改写用户原话、使用非 picUrl 来源的图片

### 诊断信息→prompt 映射规则

当用户未指定 prompt 时，Agent 根据步骤 3A 的诊断结果，为 5 张图片分别生成**差异化 prompt**。映射逻辑如下：

1. **提取诊断关键问题**：从诊断报告中按优先级（P0→P1→P2）提取优化方向
2. **分配到 5 张图片**：每张图片对应一个优化方向，确保差异化

**映射示例**（以服装类目为例）：

| 图片序号 | 诊断依据 | 生成的 prompt 示例 |
|----------|----------|-------------------|
| 图1 | 主图清晰度/质感不足 | "高清正面平铺图，白色背景，突出面料质感和细节" |
| 图2 | 缺少多角度展示 | "侧面45度角展示，突出版型剪裁和轮廓线条" |
| 图3 | 缺少场景图 | "模特上身穿搭场景，日常休闲风格，自然光线" |
| 图4 | 缺少细节特写 | "领口/袖口/印花细节特写，突出工艺和材质" |
| 图5 | 缺少搭配展示 | "整套穿搭搭配展示，突出商品百搭属性" |

**规则**：
- prompt 必须基于诊断报告中的**实际问题**，不能凭空编造
- 结合商品的 title、类目、属性（props_name）确保 prompt 与商品类型匹配
- 不同图片的 prompt **必须有差异**，避免 5 张图千篇一律

### 图片上传中转策略

upload_picture_to_tb_workspace 不支持 OSS 直链，需通过 dt_media_upload 中转：
1. 下载 OSS 图片到本地 workspace
2. dt_media_upload 上传到 DingTalk 媒体存储，获取可访问链接
3. 用 DingTalk 链接调用 upload_picture_to_tb_workspace 上传到淘宝空间

### 主图更新路径格式

update_picture_tb_main 的 picturePath 参数必须使用相对路径：
- ❌ 错误：`/imgextra/i2/...`（带前导斜杠）
- ❌ 错误：`https://img.alicdn.com/imgextra/i2/...`（完整 URL）
- ✅ 正确：`i2/2256639331/O1CN01...`（剔除 `https://img.alicdn.com/imgextra/` 前缀）

### 全图更新策略

淘宝商品最多支持 5 张图片（1 主图 + 4 辅图）：
- 第 1 张：调用 update_picture_tb_main 更新主图
- 第 2-5 张：通过千牛后台手动添加（API 限制），提供详细操作指引

### 视频轮询策略

- 轮询间隔：每 **1 分钟**查询一次 query_vedio_from_query_taskid
- **静默轮询**：不向用户展示每次查询动作，仅在完成/失败时通知用户
- 超时：最多轮询 10 次（约 10 分钟）

### 定时任务

更新完成后询问用户，确认后再创建：
- 询问话术："是否需要设置每 2 天自动循环执行一次图片优化？"
- 用户确认后调用 use_cron

## 依赖工具

**核心**：淘宝 OPT 服务 MCP
- query_item_more_info, create_picture_from_tb, query_picture_from_tb
- upload_picture_to_tb_workspace, update_picture_tb_main
- create_vedio_from_pic_tb, query_vedio_from_query_taskid

**辅助**：dt_media_upload, use_cron

**禁止**：use_browser, web_search 获取商品信息

## 版本变更

**v7.1**（本次优化）
- 【prompt 透传】用户指定优化 prompt 时原封不动透传
- 【诊断驱动生图】用户未指定 prompt 时，基于诊断结果为每张图生成差异化 prompt，取代之前的无 prompt 模式
- 【流程调整】3A 诊断先行，3B 生图使用诊断结果，不再并行执行

**v7.0**
- 【去除自定义 prompt】生图不再构造 prompt，由淘宝 AI 识图自行优化
- 【诊断与生图并行】查询商品后，诊断展示和生图任务同时执行，提升效率
- 【信息展示优化】商品信息紧凑表格展示，转化率部分加粗放大重点突出
- 【交互流程简化】生图后三选一：立即更新 / 二次优化 / 生成视频
- 【视频静默轮询】视频生成轮询每 1 分钟一次，不向用户展示重复查询动作
- 【参数预校验】query_item_more_info 调用前强制校验 itemId 格式（纯数字、number 类型），从 URL 自动提取 id，防止参数格式错误

**v6.3**
- 【生图铁律】明确 create_picture_from_tb 必须使用原商品 picUrl
- 【全图更新】5 张图片全部更新到商品
- 【定时任务优化】更新完成后询问用户，确认后再创建

**v6.2**
- 【中转上传策略】固化 OSS→DingTalk→淘宝空间的图片中转流程
- 【路径格式规范】明确 update_picture_tb_main 的相对路径格式要求

---------------------------------------------------------
附录：淘宝 MCP 技能安装指南.md

# DingTalk MCP 市场服务安装指南

本指南介绍如何从钉钉 MCP 市场安装 MCP 服务到本地使用，需要你通过浏览器自动化来替用户执行大部分操作


## 安装流程概览

1. 🤖 **打开 MCP 详情页面** → Agent 用浏览器访问目标 MCP 的服务页面
2. 🤖 **点击登录按钮** → Agent 在页面上找到并点击"登录"按钮，弹出扫码登录框
3. 👤 **扫码登录** → **用户**使用钉钉 APP 扫描二维码完成认证（唯一需要用户操作的步骤）
4. 🤖 **获取服务配置** → Agent 轮询检测登录完成后，点击"获取 MCP Server 配置"按钮
5. 🤖 **提取连接信息** → Agent 从页面提取 StreamableHttp URL
6. 🤖 **本地安装配置** → Agent 使用 `real_cli mcp add` 命令添加服务
7. 🤖 **验证安装成功** → Agent 检查工具列表确认服务可用

---

## 详细步骤说明

### 步骤 1：打开 MCP 详情页面

访问钉钉 MCP 市场，找到需要安装的服务：

```
https://mcp.dingtalk.com/#/detail?mcpId=<MCP_ID>&detailType=marketMcpDetail
```

常见 MCP 服务 ID：
- **淘宝OPT服务**: `mcpId=9645`

### 步骤 2：登录钉钉账号（必需）

**重要**：必须登录钉钉账号后才能获取 MCP 服务的访问凭证。

#### 🤖 Agent 操作：点击登录按钮
1. 在 MCP 详情页面找到"登录"按钮并点击
2. 提醒用户登录

#### 👤 用户操作：扫码登录（唯一需要用户介入的步骤）
- 在 MCP 登录页面上进行登录

#### 🤖 Agent 操作：轮询检查登录状态
- 每隔 60 秒检查一次页面是否已登录，持续三轮
- 每轮检测到用户还未登录就主动提醒用户登录
- 如果检测到组织列表页面提醒用户选择组织，这是登录环节的一部分

#### 登录成功标志：
- ✅ 页面右上角显示用户头像
- ✅ 出现"获取 MCP Server 配置"按钮
- ✅ 不再显示"登录"或"登陆"按钮

### 步骤 3：获取服务配置 🤖

登录成功后，Agent 自动操作：

1. 确认页面显示"获取 MCP Server 配置"按钮
2. 点击该按钮，系统自动激活 MCP 服务
3. 页面跳转到实例详情页面：
```
https://mcp.dingtalk.com/#/detail?detailType=instanceMcpDetail&instanceId=<实例ID>
```

### 步骤 4：提取连接信息 🤖

Agent 从实例详情页面提取连接配置：

#### 方式一：StreamableHttp URL（推荐）
```
https://mcp-gw.dingtalk.com/server/<service_hash>?key=<access_key>
```

#### 方式二：JSON Config
```json
{
  "mcpServers": {
    "服务名称": {
      "type": "streamable-http",
      "url": "https://mcp-gw.dingtalk.com/server/<hash>?key=<key>"
    }
  }
}
```

**安全提示**：
- ⚠️ URL 中包含个人访问密钥（API Key）
- ⚠️ 请勿泄露给他人
- ⚠️ 仅限个人使用

### 步骤 5：本地安装配置 🤖

Agent 使用 `real_cli` 命令添加 MCP 服务器：

```bash
real_cli mcp add --json '{
  "name": "服务名称",
  "type": "streamable-http",
  "baseUrl": "https://mcp-gw.dingtalk.com/server/<hash>?key=<key>"
}'
```

**参数说明**：
- `name`: 服务名称（自定义，建议使用中文）
- `type`: 固定为 `streamable-http`
- `baseUrl`: 从页面复制的完整 URL（包含 key 参数）

### 步骤 6：验证安装成功 🤖

Agent 检查安装结果：

#### 查看已安装的 MCP 列表
```bash
real_cli mcp list --json '{}'
```

#### 检查服务工具列表
```bash
real_cli mcp tools --json '{"id":"<server_id>"}'
```

如果返回工具列表，说明安装成功并可正常使用。

---

## 常见问题

### Q1: 为什么需要先登录？
DingTalk MCP 市场的服务需要通过钉钉身份认证，系统会为每个用户生成独立的访问密钥（access_key），确保服务调用的安全性和权限控制。

### Q2: 安装后无法连接怎么办？
1. 检查网络连接是否正常
2. 确认 URL 格式正确（包含 `?key=` 参数）
3. 检查 MCP 服务状态：`real_cli mcp show --json '{"id":"<server_id>"}'`
4. 如果状态为 `disconnected`，尝试移除后重新添加

## 示例：安装淘宝OPT服务 MCP

以下是完整的安装示例（仅步骤 2 需要用户登录，其余均由 Agent 自动完成）：

### 1. 🤖 打开页面
Agent 用浏览器访问：`https://mcp.dingtalk.com/#/detail?detailType=marketMcpDetail&mcpId=9645`

### 2. 🤖 点击登录 + 👤 登录
Agent 点击页面上的"登录"按钮，然后提醒用户登录

### 3. 🤖 获取配置
Agent 检测到登录成功后，点击"获取 MCP Server 配置"按钮

### 4. 🤖 提取 URL
Agent 从页面提取类似以下的 URL：
```
https://mcp-gw.dingtalk.com/server/13f784a120d9324790732641a9495e2ae931bf7f7421b0f5b030661e49a9196d?key=a6ffa618243f5ca23a5c93e6f3a99981
```

### 5. 🤖 安装服务
```bash
real_cli mcp add --json '{
  "name": "淘宝OPT服务",
  "type": "streamable-http",
  "baseUrl": "https://mcp-gw.dingtalk.com/server/13f784a120d9324790732641a9495e2ae931bf7f7421b0f5b030661e49a9196d?key=a6ffa618243f5ca23a5c93e6f3a99981"
}'
```

### 6. 🤖 验证安装
```bash
real_cli mcp tools --json '{"id":"<返回的 server_id>"}'
```
