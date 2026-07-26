---
title: "OpenClaw 联网搜索配置全攻略 —— 让 AI 自由访问互联网"
date: 2026-07-25
slug: openclaw-web-search-setup
tags: [openclaw, search, self-hosted, parallel, searxng]
---

## 背景

OpenClaw 是一个强大的自托管 AI Agent 框架，但它**无法开箱即用地联网搜索**。

原因很简单：OpenClaw 内部没有自带搜索引擎。`web_search` 只是个工具接口——它本身不会搜索，需要对接一个真正的搜索后端。这和浏览器不同：浏览器自带搜索框，直接用 Google/Bing。而 OpenClaw 是一个运行在服务器上的 AI 框架，它需要通过 **搜索 API** 来获取网页信息。

卡点在于：

1. **没有默认搜索提供商**：新安装的 OpenClaw 不主动配任何搜索 API。需要手动指定 `tools.web.search.provider`。
2. **大部分搜索 API 需要付费**：Google、Bing、Brave 等主流搜索引擎的 API 都要注册账号、绑定信用卡、获取 API Key。对个人用户有天然的摩擦成本。
3. **免费方案信息分散**：DuckDuckGo 免费但需要配置；Parallel 免费但知道的人不多；SearXNG 可以自建但需要额外部署。没有一篇文章把这几条路讲清楚。

OpenClaw 在 2026 年 6 月与 Parallel 合作推出了默认免费的 `parallel-free` 方案，但**已有安装不会自动切换**——需要手动安装插件并配置。这也是为什么很多老用户发现 `web_search` 返回 "no provider available"。

---

## 可选方案对比

| 方案 | 费用 | 需要 API Key | 英文效果 | 中文效果 | 部署难度 |
|------|------|-------------|---------|---------|---------|
| **Parallel Free** | 免费（数千次/月） | ❌ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐ 极简 |
| **SearXNG 自建** | 免费（无限制） | ❌ | 取决于引擎 | 取决于引擎 | ⭐⭐⭐ 需 Docker |
| **Tavily** | 免费 1000次/月 | ✅ `tvly-` | ⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐ 简单 |
| **Brave Search** | 免费 2000次/月 | ✅ | ⭐⭐⭐⭐ | ⭐⭐ | ⭐ 简单 |
| **DuckDuckGo** | 免费 | ❌ | ⭐⭐⭐ | ⭐⭐ | ⭐⭐ 需插件配置 |

**一句话总结**：个人用户首选 Parallel Free（零配置 + 效果好）；重度用户备一个 SearXNG（无限制 + 可加百度引擎）；偶尔用的直接用 Tavily 免费额度。

---

## 实践：我试了哪些

### 1. Parallel Free → ✅ 推荐方案

最顺畅的一条路。

```bash
openclaw plugins install @openclaw/parallel-plugin
```

然后在 `~/.openclaw/openclaw.json` 中加入：

```json
{
  "tools": {
    "profile": "coding",
    "alsoAllow": ["browser", "web_search", "web_fetch"],
    "web": {
      "search": {
        "provider": "parallel-free"
      }
    }
  }
}
```

重启 Gateway 即可。**完全免费，无需注册，搜索质量在多项 benchmark 上超越付费竞品**（SimpleQA 准确率 98%，Tavily 93%，Exa 87%）。

### 2. SearXNG 自建 → ⚠️ 看网络环境

Docker 部署 SearXNG，配百度搜索引擎：

```bash
docker run -d --name searxng -p 8888:8080 \
  docker.m.daocloud.io/searxng/searxng
```

配置文件 `settings.yml`：

```yaml
use_default_settings: true
search:
  formats:
    - html
    - json
engines:
  - name: baidu
    engine: baidu
```

**结论**：SearXNG 本身跑通了，但容器内能访问的搜索引擎取决于你的网络环境。我在 WSL2 Docker 里测试——Google、Bing、DuckDuckGo 全部超时，只有百度可用。百度能搜中文内容，但技术英文资料的覆盖远不如 Parallel。如果你的网络能直连 Google，SearXNG 会是免费的完美方案；如果不能，Parallel Free 是目前最全面的选择。

### 3. `web_fetch` 直接拼 URL

这是最原始但有效的方法——不配任何搜索 API，直接用 `web_fetch` 访问搜索引擎的结果页：

```
web_fetch(url="https://github.com/openclaw/openclaw/issues?q=browser+control")
web_fetch(url="https://duckduckgo.com/html/?q=openclaw+search")
```

实际上我也用它从 GitHub Issue 列表中找到了关键修复方案。GitHub 的 `?q=` 参数天然支持搜索，`web_fetch` 直接拿结果。缺点是结构不规整、结果质量参差、只适合定向搜索。

### 4. DuckDuckGo 插件 → ❌ 没走通

OpenClaw 内置了 DuckDuckGo 插件，但默认 disabled。启用后依然报 "no provider available"——原因是 DuckDuckGo 插件需要在 `tools.web.search.provider` 中显式指定，而当时没有正确配置它。

### 5. 付费方案 → 备选

Tavily 和 Brave 都需要注册拿 Key，不展开了。适合重度用户或商业场景。

---

## 几个容易被忽略的坑

### OpenAI 模型会绕过你的搜索配置

OpenAI 的 Responses 模型自带原生 web search。如果你用的是 OpenAI 模型且没有显式设置 `tools.web.search.provider`，OpenClaw 会直接走 OpenAI 的搜索而不是你配置的方案。**必须显式指定 provider 才能接管。**

### 安装的插件不等于已启用

`openclaw plugins list` 能看到插件状态。`disabled` 的插件不会生效。DuckDuckGo 和 Parallel 都是捆绑插件，但需要手动 enable 或通过 `tools.web.search.provider` 激活。

### 改搜索配置通常不用重启

`tools.web.search.provider` 的修改是热加载的，不需要重启 Gateway。只有**安装新插件**才需要重启。

---

## 效果验证

配置完成后，终端测试：

```bash
# 直接通过 Gateway RPC 测试
openclaw config get tools.web.search.provider
# 返回 "parallel-free"

# 或直接在 OpenClaw 会话中说"搜索 xxx"
```

当前我的配置：**Parallel Free**。搜索英文技术内容精度高、延迟合理（约 3-7 秒）、每月数千次调用额度对个人用户绰绰有余。截至 2026 年 7 月，这是 OpenClaw 联网搜索的最优解。
