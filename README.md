<p align="center">
  <a href="https://huahua-technophile.github.io/api-image-generation-tutorial/">
    <img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/docs/showcase/banner.jpg" width="1100" alt="生图 API 实战教程的示意封面，提示纸通过连接线变成山景照片。">
  </a>
</p>

<h1 align="center"><a name="生图-api-入门"></a><a name="-生图-api-入门"></a><a name="-生图-api"></a>🎨 生图 API</h1>

<div align="center">
  <a href="#guide-11"><img alt="Cherry Studio" src="https://img.shields.io/badge/Cherry%20Studio-6252ac?style=flat-square"></a>
  <a href="#guide-12"><img alt="Playground" src="https://img.shields.io/badge/Playground-087c90?style=flat-square"></a>
  <a href="#guide-13"><img alt="curl / Python" src="https://img.shields.io/badge/curl%20%2F%20Python-7250bd?style=flat-square"></a>
</div>

<div align="center">

**第一次接生图 API，先拿到一张能打开的图片。** 这份教程从选模型、读接口文档讲起，再用 Cherry Studio、GPT Image Playground 或命令行提交同一个简单需求。三条路线可以任选其一。

</div>

<div align="center">

[🧭 路线](#从哪一节开始) · [🧪 试用](#跟着做一遍留下三个结果) · [🔍 排错](#12-常见报错与解决方法)<br>[🌐 网页导览](https://huahua-technophile.github.io/api-image-generation-tutorial/) · [🔐 密钥安全](#13-密钥与隐私安全)

</div>

<a name="从哪一节开始"></a>

## 🧭 从哪一节开始

| 你手头有什么 | 建议先看 |
| --- | --- |
| 想在本机客户端选模型 | [Cherry Studio](#9-方法一在-cherry-studio-中使用) |
| 想看浏览器里的生成界面 | [GPT Image Playground](#10-方法二使用在线-gpt-image-playground) |
| 想核对请求字段或响应 | [接口对照](#4-不同模型的-api-格式有什么区别) · [curl 与 Python](#11-方法三使用-curl-或-python-直接调用) |

- **想在桌面客户端操作**。打开 [Cherry Studio 小节](#9-方法一在-cherry-studio-中使用)，添加供应商和图片模型，确认客户端已经选中该模型。
- **想先看浏览器里怎样操作**。打开 [GPT Image Playground 小节](#10-方法二使用在线-gpt-image-playground)，先读[在线工具的安全提醒](#104-在线工具的安全提醒)，再了解配置、预览与下载。
- **想核对请求本身**。先查[接口格式对照](#4-不同模型的-api-格式有什么区别)，再用 [curl 或 Python](#11-方法三使用-curl-或-python-直接调用)看清发送的字段和服务返回的内容。

> [!NOTE]
> 正文采用 WAWA ZZ API 举例，两条注册链接带推荐参数。也可直接从供应商官网进入。截图记录的是当时的操作，模型名、接口与价格以你所用供应商的文档和控制台为准。

<a name="跟着做一遍留下三个结果"></a>

## 🧪 跟着做一遍，留下三个结果

<div align="center">

[![首次生图请求的三个步骤，读接口、只试一张、打开结果并记录错误或输出](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/docs/showcase/first-request-map.png)](https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/docs/showcase/first-request-map.png)

</div>

1. **写下路径与返回类型。** 从供应商文档找到请求路径和模型字段，确认它返回图片链接、图片数据，还是需要继续查询的任务编号。
2. **选中模型，只试一张。** 可以用「木桌上一只白瓷杯，窗边自然光」这样的提示词。若供应商提供测试项目、密钥限额或项目预算，先限制测试的使用范围。
3. **存好结果或记下错误。** 打开下载后的图片，核对文件能否读取。失败时，只记录状态码、模型名、接口类型和去除凭据的错误说明，再按[排错表](#12-常见报错与解决方法)对照。

<div align="center">

<a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/09-cherry-add-all-models.webp" title="Cherry Studio 原教程截图，供应商配置中显示已添加的图片模型清单。"><em>原教程的 Cherry Studio 模型列表。点击可放大，对照自己的模型是否出现在列表中。</em></a>

</div>

<details>
<summary>查看完整目录</summary>

1. [AI 生图已经发展到了什么程度](#1-ai-生图已经发展到了什么程度)
2. [当前主流生图与图片编辑模型](#2-当前主流生图与图片编辑模型)
3. [去哪里查看模型能力排行](#3-去哪里查看模型能力排行)
4. [不同模型的 API 格式有什么区别](#4-不同模型的-api-格式有什么区别)
5. [直接使用官方 API 有哪些不便](#5-直接使用官方-api-有哪些不便)
6. [为什么选择 WAWA ZZ API](#6-为什么选择-wawa-zz-api)
7. [如何找到并进入 WAWA ZZ API](#7-如何找到并进入-wawa-zz-api)
8. [如何创建 API 密钥](#8-如何创建-api-密钥)
9. [方法一，在 Cherry Studio 中使用](#9-方法一在-cherry-studio-中使用)
10. [方法二，使用在线 GPT Image Playground](#10-方法二使用在线-gpt-image-playground)
11. [方法三，使用 curl 或 Python 直接调用](#11-方法三使用-curl-或-python-直接调用)
12. [常见报错与解决方法](#12-常见报错与解决方法)
13. [密钥与隐私安全](#13-密钥与隐私安全)

</details>

---


<a name="1-ai-生图已经发展到了什么程度"></a>

## 🖼️ 1. AI 生图已经发展到了什么程度

早期的 AI 生图更像“抽卡”：输入一句提示词，得到一张大致符合主题、但细节经常失控的图片。如今的主流模型已经从单纯的“文生图工具”，逐渐发展成了可以理解自然语言、参考多张图片并反复修改的视觉创作助手。

当前一线模型通常已经具备以下能力：

- **自然语言理解更强**：可以处理包含主体、动作、镜头、光线、材质、构图和文字排版的长指令。
- **文字生成明显进步**：海报标题、商品包装、菜单和 Logo 草案中的中英文文字，比早期模型准确得多。
- **图片编辑更实用**：可以换背景、换服装、删除物体、修改局部颜色，同时尽量保持人物或商品主体不变。
- **多图参考**：能够同时参考人物、服装、姿势、场景和风格图，完成组合创作。
- **角色与商品一致性提高**：更适合连续海报、电商套图、漫画分镜和品牌视觉制作。
- **输出分辨率提高**：不少模型支持 2K，部分服务还提供 4K、超分辨率或高清重绘。
- **从“一次生成”走向“对话修改”**：用户可以继续说“把背景改成夜景”“保持人物不变，只换衣服”，而不必每次重写完整提示词。

不过，AI 生图仍然不是完全可控的 Photoshop。超长文字、精确的小字号排版、复杂手部动作、多人关系、严格产品结构以及跨几十张图片的绝对一致性，仍可能需要多次生成或人工修图。

<a name="2-当前主流生图与图片编辑模型"></a>

## 🧩 2. 当前主流生图与图片编辑模型

下表不是一份永久排名，而是帮助新手快速认识目前经常被讨论和接入 API 平台的模型家族。

| 模型家族 | 厂商 | 主要特点 | 常见接入方式 |
| --- | --- | --- | --- |
| GPT Image 2、GPT Image 1.5 | OpenAI | 综合能力强，指令遵循、图片编辑、文字渲染和多图参考较均衡 | OpenAI Images API、Responses API、兼容接口 |
| Nano Banana 2、Nano Banana Pro | Google | 原生多模态、对话式编辑、多图理解和一致性表现突出 | Gemini 原生 `generateContent` / Interactions API、兼容接口 |
| Grok Imagine Image | xAI | 生成速度快，写实、创意内容与编辑能力较强 | xAI Images API、兼容接口 |
| Seedream 5.0 Pro | 字节跳动 | 中文语义、商业设计、写实人像和图像编辑表现突出 | 火山引擎/豆包原生接口、第三方兼容接口 |
| MAI-Image-2.5 | Microsoft AI | 综合生成与图片编辑能力较强 | 微软相关产品或合作平台，公开 API 可用性以官方说明为准 |
| Muse Image | Meta | 在图片编辑榜单中表现突出 | Meta 产品或合作渠道，公开 API 可用性以官方说明为准 |
| Reve 2.1 | Reve | 提示词遵循、设计感和编辑能力较强 | 官方服务或第三方平台 |
| FLUX 系列 | Black Forest Labs | 写实、摄影、商业视觉和生态工具丰富 | BFL API、Replicate、fal 等任务式接口 |
| Recraft 系列 | Recraft | 平面设计、品牌视觉、图标和矢量风格见长 | Recraft 官方 API、第三方平台 |
| Ideogram 系列 | Ideogram | 海报设计和文字排版是传统强项 | Ideogram 官方 API、第三方平台 |
| Midjourney | Midjourney | 审美、风格化和成片效果强 | 官方网页/Discord；第三方所谓 API 需特别核验合规性与稳定性 |

### 怎么选择适合自己的模型

- 做海报、包装和带文字图片：优先实测 GPT Image、Ideogram、Recraft 等文字与设计能力较强的模型。
- 做人物或商品改图：重点看图像编辑榜，而不是只看文生图榜。
- 做中文商业内容：重点测试中文提示词理解、中文文字生成和本地审美风格。
- 追求低成本批量出图：比较低质量/中质量档、并发限制和失败是否收费。
- 需要接入软件或代码：先确认模型是否提供稳定 API，而不是只看网页端效果。

上表适合用来快速认识模型，但不能代替实际效果对比。如果想了解模型在真实用户投票中的近期表现，可以继续查看下一节的 Arena 榜单。

<a name="3-去哪里查看模型能力排行"></a>

## 📊 3. 去哪里查看模型能力排行

推荐查看 [Arena 图像编辑模型榜单](https://arena.ai/leaderboard/image-edit)。

Arena 采用匿名对战和用户投票的方式，让两个模型对同一任务生成结果，再由用户选择更好的结果。与厂商自己的宣传样例相比，这种榜单更接近日常用户的真实偏好。

在 Arena 的 **Image Edit Arena / Single Image Edit** 榜单中，截至 2026 年 7 月 25 日，前列模型包括 `gpt-image-2`、`muse-image`、`mai-image-2.5`、`grok-imagine-image-quality`、Nano Banana Pro、`seedream-5.0-pro`、`reve-2.1` 等。榜单会持续变化，这份名单只代表当时的结果，不建议仅凭一次名次决定长期使用的模型。

查看榜单时建议注意以下几点：

1. **先选对榜单**：文生图、单图编辑、多图编辑、文字渲染、写实和动漫不是同一项能力。
2. **不要只看名次**：分数差距很小、置信区间重叠时，两个模型未必存在明显能力差距。
3. **注意 Preliminary 标记**：新模型票数较少时，名次可能快速变化。
4. **查看投票数量**：票数越多，结果通常越稳定。
5. **最终仍要自己测试**：用自己的商品图、人物图和提示词进行同条件对比，才最有参考价值。

<a name="4-不同模型的-api-格式有什么区别"></a>

## 🔌 4. 不同模型的 API 格式有什么区别

“平台支持某个模型”不代表所有模型都能用同一种请求格式。当前常见接口大致可以分为四类。

### 4.1 OpenAI Images API 格式

这是第三方中转站最常提供的格式之一，适合单次生成和图片编辑。

文生图通常请求：

```text
POST /v1/images/generations
Content-Type: application/json
Authorization: Bearer YOUR_API_KEY
```

```json
{
  "model": "gpt-image-2",
  "prompt": "一张极简风格的咖啡品牌海报，米白背景，中文标题：今日特调",
  "size": "1024x1024",
  "quality": "medium",
  "n": 1
}
```

图片编辑通常请求：

```text
POST /v1/images/edits
Content-Type: multipart/form-data
```

它与文生图最大的区别是：需要上传本地图片文件，因此不能只发送普通 JSON。

### 4.2 OpenAI Responses API 格式

Responses API 更适合“对话 + 工具”的工作流。模型可以先理解用户要求，再调用图片生成工具；后续还可以继续对话修改。

```json
{
  "model": "支持图片生成工具的对话模型",
  "input": "生成一张雨夜霓虹街道的电影海报",
  "tools": [
    {
      "type": "image_generation"
    }
  ]
}
```

它和 `/v1/images/generations` 不是完全相同的接口。某些中转站只兼容 Images API，却没有完整兼容 Responses API，配置前应查看站点文档。

### 4.3 Gemini 原生格式

Google Gemini 系列通常把文字和图片都放进 `contents[].parts[]`，通过模型的 `generateContent` 或更新的 Interactions API 调用。图片可能以 `inlineData` 的 Base64 数据返回。

```text
POST /v1beta/models/MODEL_NAME:generateContent
```

```json
{
  "contents": [
    {
      "role": "user",
      "parts": [
        {
          "text": "生成一张蓝色玻璃香水瓶的产品广告图"
        }
      ]
    }
  ],
  "generationConfig": {
    "responseModalities": ["TEXT", "IMAGE"]
  }
}
```

如果第三方平台提供的是 OpenAI 兼容格式，调用 Nano Banana 时可能不需要使用这套 Gemini 原生结构；具体取决于中转站做了哪一层协议转换。

### 4.4 异步任务格式

FLUX、部分国内平台和托管服务常使用异步任务：

1. 提交生成任务，返回 `task_id`。
2. 客户端轮询任务状态，或等待 Webhook。
3. 任务完成后取得图片 URL。

```json
{
  "task_id": "task_xxx",
  "status": "processing"
}
```

这类格式适合耗时较长的高清图片和视频，但不能直接套用 OpenAI SDK。

### 4.5 “OpenAI 兼容”也不一定完全相同

不同中转站即使都写着“OpenAI 兼容”，仍可能在以下方面存在差异：

- Base URL 是否需要包含 `/v1`；
- 使用 `/images/generations`、`/responses` 还是 `/chat/completions`；
- 图片返回 `url` 还是 `b64_json`；
- `quality` 可填写 `low/medium/high`，还是平台自定义值；
- 图片尺寸、数量、透明背景和审核参数是否支持；
- 图生图是 `multipart/form-data`、图片 URL，还是 Base64；
- 是否使用官方模型名，或者使用平台自定义别名。

因此，配置第三方 API 时最重要的不是“照抄官方示例”，而是同时确认：**Base URL、接口路径、模型名称、请求格式和返回格式**。

<a name="5-直接使用官方-api-有哪些不便"></a>

## 🧾 5. 直接使用官方 API 有哪些不便

官方 API 的优点是来源直接、文档权威、模型更新及时，适合对合规性和稳定性要求较高的生产项目。不过，对国内个人用户或想同时测试多家模型的人来说，也可能遇到一些实际门槛：

- 不同厂商需要分别注册、验证、充值和管理账单；
- 支付方式、币种、可用地区和风控要求不同；
- 每家 API 请求结构、SDK 和错误码不同；
- 新账户常有较低的速率限制，高清生成又可能耗时较长；
- 某些模型只在特定云平台、地区或受邀账户中开放；
- 海外网络链路可能造成连接失败、超时或下载图片缓慢；
- 成本可能按 Token、图片质量、尺寸、张数等组合计算，不容易快速估价；
- 从浏览器网页直接请求官方接口时，可能遇到 CORS 限制。

如果只使用一家模型，且能够顺利注册和支付，官方 API 通常仍是首选。如果需要频繁横向测试多家模型，中转站会更省配置时间。

<a name="6-为什么选择-wawa-zz-api"></a>

## 📋 6. 为什么选择 WAWA ZZ API

如果你的目标是先把多种生图模型跑起来，再根据实际效果决定长期使用哪一家，WAWA ZZ API 可以作为一个比较省事的入口。它把不同厂商的模型集中在同一个控制台中，用户通常只需要注册一个账户、创建一个 API 密钥，就能在统一的模型列表里进行测试和切换。

对生图用户来说，WAWA ZZ API 的便利主要体现在：

- **一个控制台集中试用多种模型**：可以横向比较 GPT Image、Gemini、Grok、Seedream 等不同模型，不必反复注册多个平台。
- **优先提供 OpenAI 兼容接入方式**：对于已经在使用 Cherry Studio、GPT Image Playground、OpenAI SDK 或 curl 的用户，通常只需替换 Base URL、API 密钥和模型名称。
- **适合从低门槛测试开始**：先用低质量、较小尺寸生成测试图，确认提示词和接口配置无误后，再逐步尝试更高质量或更复杂的图片编辑。
- **方便按软件或项目拆分密钥**：可以为 Cherry Studio、在线 Playground、Python 脚本分别创建密钥，后续管理和停用更清晰。
- **便于快速验证模型是否适合自己的工作流**：无论是海报、商品图、人物改图还是中文文字排版，都可以先用同一套提示词做对比，再决定是否迁移到官方生产环境。

因此，本教程后面的示例会以 WAWA ZZ API 为主线，分别演示桌面客户端、在线工具和代码调用三种方法。具体可用模型、接口地址和参数，请以 WAWA 控制台及其文档当前显示为准。

### 使用前仍要留意这些事项

- 平台是否说明上游模型来源和计费规则；
- 是否有稳定的服务状态、售后渠道和退款说明；
- 是否记录提示词、输入图片或生成结果；
- 是否支持设置单个密钥的额度与有效期；
- 是否存在模型名相同但实际路由不同的情况；
- 业务图片是否包含个人隐私、未公开产品或客户资料；
- 平台故障时是否准备了官方 API 或其他供应商作为备用线路。

<a name="7-如何找到并进入-wawa-zz-api"></a>

## 🌐 7. 如何找到并进入 WAWA ZZ API

推荐直接在浏览器地址栏输入：

[https://wawazz.xyz/register?aff=AG2MMEGT3A47](https://wawazz.xyz/register?aff=AG2MMEGT3A47)

打开网站后会进入登录页。已有账户的用户可直接填写邮箱和密码；首次使用时，点击登录框下方的“注册”。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/01-wawa-login-page.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/01-wawa-login-page.webp" alt="WAWA ZZ API 登录页" width="900"></a></p>

注册页需要填写邮箱和密码。完成注册后返回登录页，登录并进入控制台。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/02-wawa-register-page.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/02-wawa-register-page.webp" alt="WAWA ZZ API 注册页" width="900"></a></p>

<a name="8-如何创建-api-密钥"></a>

## 🔑 8. 如何创建 API 密钥

由于控制台版本可能更新，菜单名称可能显示为“API 密钥”“令牌管理”“Token”“个人设置”或相似名称。

操作步骤：

1. 登录 WAWA ZZ API，在左侧菜单进入“API 密钥”。
2. 点击页面右上角的“创建密钥”。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/03-wawa-create-api-key.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/03-wawa-create-api-key.webp" alt="在 WAWA 控制台创建 API 密钥" width="900"></a></p>

3. 为密钥填写容易识别的名称，例如 `Cherry Studio 生图`、`Web 生图`。
4. 按实际需要设置额度、有效期与并发限制；如果页面提供分组，选择可调用目标生图模型的分组。
5. 创建后立即复制密钥，并保存在密码管理器中。

密钥通常类似：

```text
sk-********************************
```

教程截图中只能展示打码后的密钥，例如：

```text
sk-abcd****wxyz
```

创建完成后，密钥列表会显示名称、所属分组、额度、有效期和状态等信息。建议为不同软件分别创建密钥，发生泄露或异常时可以单独停用。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/04-wawa-api-key-list.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/04-wawa-api-key-list.webp" alt="WAWA API 密钥列表与脱敏密钥" width="900"></a></p>

接下来还需要从 WAWA 的文档或控制台复制两项信息：

- **API Base URL**：例如 `https://某个接口域名/v1`；不要凭经验猜测，以控制台显示为准。
- **模型名称**：例如 `gpt-image-2`；模型名必须与平台模型列表完全一致。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/05-wawa-copy-image-endpoint.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/05-wawa-copy-image-endpoint.webp" alt="复制 WAWA ZZ API 的生图地址" width="900"></a></p>

<a name="9-方法一在-cherry-studio-中使用"></a>

<a name="guide-11"></a>

## 🖥️ 9. 方法一：在 Cherry Studio 中使用

[Cherry Studio](https://github.com/CherryHQ/cherry-studio) 是一款本地 AI 客户端，适合统一管理多个模型供应商。新版 Cherry Studio 的绘画功能可以显示支持图片生成接口的自定义供应商。

### 9.1 添加自定义供应商

1. 从 Cherry Studio 官方网站或官方 GitHub 下载并安装软件。
2. 在主界面左下角点击齿轮按钮，打开“设置”。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/06-cherry-open-settings.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/06-cherry-open-settings.webp" alt="打开 Cherry Studio 设置" width="760"></a></p>

3. 进入“模型服务”，滚动到供应商列表底部，点击“添加服务商”。
4. 填写供应商名称，例如 `WAWA ZZ API 生图`。
5. 粘贴刚刚创建的专用 API 密钥。
6. 在 OpenAI 端点中填写 WAWA 控制台显示的 API 地址，然后点击“添加”。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/07-cherry-add-provider.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/07-cherry-add-provider.webp" alt="在 Cherry Studio 中添加 WAWA 自定义供应商" width="760"></a></p>

> Base URL 最容易填错。如果控制台给出的地址已经以 `/v1` 结尾，就不要再重复添加 `/v1/v1`。

### 9.2 添加图片模型

1. 选中刚添加的供应商，确认 API 密钥和 API 地址已经保存。
2. 点击“获取模型列表”。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/08-cherry-fetch-models.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/08-cherry-fetch-models.webp" alt="在 Cherry Studio 中获取模型列表" width="760"></a></p>

3. 在弹出的模型列表中确认图片模型，点击右上角“添加全部模型”；也可以只点击目标模型右侧的加号。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/09-cherry-add-all-models.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/09-cherry-add-all-models.webp" alt="将图片模型添加到 Cherry Studio" width="760"></a></p>

4. 如果自动获取失败，点击模型区域旁的加号，手动添加 WAWA 模型列表中显示的完整模型 ID。
5. 如 Cherry Studio 要求设置模型类型，请选择当前版本对应的图片生成或绘画类型。

设置正确后，自定义供应商会出现在 Cherry Studio 的“绘画”页面中。

### 9.3 生成第一张测试图

1. 点击左侧调色板图标，打开“绘画”页面。
2. 点击底部的模型选择器，在 `WAWA ZZ API 生图` 分组中选择图片模型，例如 `GPT-Image-2`。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/10-cherry-select-image-model.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/10-cherry-select-image-model.webp" alt="在 Cherry Studio 绘画页面选择图片模型" width="760"></a></p>

3. 打开生成参数，选择生成数量、质量和尺寸。首次测试建议生成 1 张，并使用较低质量或较小尺寸控制费用。
4. 输入提示词，然后点击右下角发送按钮。

测试提示词：

```text
一只胖乎乎的蓝灰色英国短毛猫，戴黑色爱心墨镜，穿黑色雨衣，
居中直视镜头，柔和棚拍光，浅色背景，真实毛发与材质细节。
```

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/11-cherry-configure-generation.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/11-cherry-configure-generation.webp" alt="设置 Cherry Studio 生图参数并提交" width="760"></a></p>

提交后，生成区域会显示加载状态。图片模型通常比文本模型耗时更长，请等待任务完成，避免短时间内反复提交造成重复扣费。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/12-cherry-generation-progress.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/12-cherry-generation-progress.webp" alt="Cherry Studio 等待图片生成" width="760"></a></p>

生成完成后，可在结果页预览、缩放、复制或保存图片。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/13-cherry-generation-result.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/13-cherry-generation-result.webp" alt="Cherry Studio 图片生成结果" width="760"></a></p>

<a name="10-方法二使用在线-gpt-image-playground"></a>

<a name="guide-12"></a>

## 🖌️ 10. 方法二：使用在线 GPT Image Playground

如果不想安装本地软件，可以使用 [GPT Image Playground](https://gpt-image-playground.cooksleep.dev/)。其开源代码位于 [CookSleep/gpt_image_playground](https://github.com/CookSleep/gpt_image_playground)。

该工具支持提示词、参考图、尺寸、质量、图片格式、透明背景和生成数量等常见选项。页面显示“请先配置 API”时，需要先打开设置。

### 10.1 配置 API

1. 打开 GPT Image Playground。
2. 点击右上角“设置”。
3. 在“API 配置”中选择 OpenAI 兼容接口。
4. 填写 WAWA 提供的 API URL，以及为该网站单独创建的 API 密钥。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/14-playground-configure-provider.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/14-playground-configure-provider.webp" alt="在 GPT Image Playground 中配置 WAWA API" width="900"></a></p>

5. 向下滚动，填写模型 ID，例如 `gpt-image-2`，并开启“返回 Base64 图片数据”。中转站未提供可公开访问的图片 URL 时，这个选项尤其重要。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/15-playground-enable-base64.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/15-playground-enable-base64.webp" alt="在 GPT Image Playground 中开启 Base64 图片返回" width="900"></a></p>

6. 保存设置并返回画廊。

### 10.2 生成并下载图片

1. 输入提示词，选择尺寸、质量、格式、审核等级和生成数量。
2. 首次测试建议生成 1 张，并先使用较低质量或较小尺寸。
3. 点击右下角箭头提交任务；任务卡片会显示生成进度。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/16-playground-generation-progress.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/16-playground-generation-progress.webp" alt="GPT Image Playground 图片生成进度" width="900"></a></p>

4. 生成完成后打开任务详情，核对尺寸、质量和模型等参数。
5. 点击图片上方的下载按钮保存结果。

<p align="center"><a href="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/17-playground-download-result.webp"><img src="https://cdn.jsdelivr.net/gh/HuaHua-Technophile/api-image-generation-tutorial@main/images/17-playground-download-result.webp" alt="从 GPT Image Playground 下载生成结果" width="900"></a></p>

如果出现 CORS 报错，说明浏览器不允许网页直接访问该 API 域名。此时可以：

- 查看 WAWA 是否提供专用兼容地址；
- 使用该项目支持的代理模式；
- 自行部署 GPT Image Playground；
- 改用 Cherry Studio 或 Python 在本地发起请求。

### 10.3 另一个开源项目：alasano/gpt-image-playground

如果希望尝试另一个开源方案，还可以参考 [alasano/gpt-image-playground](https://github.com/alasano/gpt-image-playground)。该项目可按照仓库 README 自行部署；部署后，在项目配置中填写 WAWA 控制台提供的兼容接口地址、API 密钥和模型 ID。具体配置项请以项目说明和 WAWA 文档当前显示为准。

### 10.4 在线工具的安全提醒

API 密钥一旦填入网页，就会由该网页的前端代码处理。即使开源项目声称只保存在本地浏览器，也建议：

- 只使用可信的官方部署或自己部署的版本；
- 为在线工具创建独立、低额度密钥；
- 不要使用主密钥；
- 用完后可以直接删除或禁用该密钥；
- 不要分享包含 `token=`、`key=` 或登录参数的完整网页地址。

<a name="11-方法三使用-curl-或-python-直接调用"></a>

<a name="guide-13"></a>

## ⌨️ 11. 方法三：使用 curl 或 Python 直接调用

以下代码按常见的 OpenAI Images API 兼容格式编写。请将 Base URL、模型名称和参数替换成 WAWA 文档给出的实际值。

### 11.1 curl 文生图

```bash
curl "YOUR_API_BASE_URL/images/generations" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "gpt-image-2",
    "prompt": "一只穿宇航服的橘猫站在月球上，电影级灯光",
    "size": "1024x1024",
    "quality": "medium",
    "n": 1
  }'
```

如果 Base URL 是 `https://example.com/v1`，最终地址通常是：

```text
https://example.com/v1/images/generations
```

### 11.2 curl 图片编辑

```bash
curl "YOUR_API_BASE_URL/images/edits" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -F "model=gpt-image-2" \
  -F "prompt=保持人物不变，把背景改成雨夜霓虹街道" \
  -F "image=@input.png" \
  -F "size=1024x1024"
```

### 11.3 Python SDK

先安装 OpenAI Python SDK：

```bash
pip install openai
```

设置环境变量，不要把真实密钥直接写进代码：

```powershell
$env:WAWA_API_KEY="你的密钥"
$env:WAWA_BASE_URL="控制台提供的 Base URL"
```

Python 示例：

```python
import base64
import os

from openai import OpenAI


client = OpenAI(
    api_key=os.environ["WAWA_API_KEY"],
    base_url=os.environ["WAWA_BASE_URL"],
)

result = client.images.generate(
    model="gpt-image-2",
    prompt="一张高端护肤品广告图，白色陶瓷瓶，水面倒影，柔和晨光",
    size="1024x1024",
    quality="medium",
)

image = result.data[0]

if getattr(image, "b64_json", None):
    with open("output.png", "wb") as file:
        file.write(base64.b64decode(image.b64_json))
elif getattr(image, "url", None):
    print("图片地址：", image.url)
else:
    raise RuntimeError("响应中没有找到图片数据，请检查中转站的返回格式")
```

不同中转站的 SDK 兼容程度不同。如果 SDK 报参数错误，先用 curl 查看原始 JSON 响应，再根据平台文档调整。

<a name="12-常见报错与解决方法"></a>

## 🔍 12. 常见报错与解决方法

| 报错或现象 | 常见原因 | 解决方法 |
| --- | --- | --- |
| `401 Unauthorized` | 密钥错误、被删除、前后有空格 | 重新复制密钥，检查是否使用了正确站点的密钥 |
| `403 Forbidden` | 账户、模型权限或内容审核限制 | 查看控制台权限、余额和审核提示 |
| `404 Not Found` | Base URL 或接口路径错误 | 检查 `/v1` 是否缺失或重复，确认使用 Images 还是 Responses 接口 |
| `model_not_found` | 模型 ID 填错或当前分组不可用 | 从中转站模型列表复制完整模型 ID |
| `429 Too Many Requests` | 并发、速率或余额限制 | 降低并发，稍后重试，检查密钥额度与账户余额 |
| 请求超时 | 高清生成耗时、网络波动 | 将超时提高到 120 秒以上，先用低质量测试 |
| CORS 错误 | 在线网页被浏览器阻止跨域请求 | 换专用地址、代理、自部署或本地客户端 |
| 返回成功但没有图片 | 图片位于 Base64、URL 或嵌套字段中 | 打印完整响应，确认 `url`、`b64_json` 或平台自定义字段 |
| 图片文字错误 | 模型文字能力有限或提示不清楚 | 把需要显示的文字用引号标出，减少文字数量，多生成几次 |
| 费用高于预期 | 使用了 high/4K、多张生成或高价模型 | 检查质量、尺寸、`n`、参考图数量和模型单价 |

<a name="13-密钥与隐私安全"></a>

## 🔐 13. 密钥与隐私安全

API 密钥相当于账户密码和钱包授权，请遵守以下规则：

1. 不要把密钥发到群聊、帖子、网盘、公开 GitHub 仓库或教程截图中。
2. 不要把密钥直接写进前端 JavaScript、公开网页或可下载的安装包。
3. 每个软件使用独立密钥，并设置尽可能小的额度。
4. 一旦怀疑泄露，立即在控制台删除或禁用密钥，再创建新密钥。
5. 分享网页地址前，删除查询参数中的 `token`、`key`、`authorization`、`user_id` 等内容。
6. 上传人物、证件、内部产品和客户素材前，先确认中转站的隐私政策和数据保留规则。
7. 商业项目应准备备用供应商，并记录每次请求的模型、价格、耗时和错误信息。

---

<a name="参考资料"></a>

## 📚 参考资料

- [Arena Image Edit Leaderboard](https://arena.ai/leaderboard/image-edit)
- [OpenAI：Image generation guide](https://developers.openai.com/api/docs/guides/image-generation)
- [OpenAI：GPT Image 2 model](https://developers.openai.com/api/docs/models/gpt-image-2)
- [OpenAI API pricing](https://developers.openai.com/api/docs/pricing)
- [Google Gemini：Image generation](https://ai.google.dev/gemini-api/docs/image-generation)
- [Cherry Studio：AI 绘画文档](https://docs.cherry-ai.com/en-us/cherry-studio/preview/drawing)
- [Cherry Studio GitHub](https://github.com/CherryHQ/cherry-studio)
- [GPT Image Playground](https://gpt-image-playground.cooksleep.dev/)
- [GPT Image Playground GitHub](https://github.com/CookSleep/gpt_image_playground)
- [alasano/gpt-image-playground GitHub](https://github.com/alasano/gpt-image-playground)
- [WAWA ZZ API](https://direct.wawazz.xyz/register?aff=AG2MMEGT3A47)
