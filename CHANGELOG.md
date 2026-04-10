# QwenFlow IP 更新日志

## v1.0.02 (2026-04-04)

### 安全修复（关键更新）
- **高危漏洞修复**：
  - XSS 跨站脚本攻击防护：新增 `escapeHtml()` 函数，对所有动态输出进行 HTML 转义
  - DOM-based XSS 修复：IP 地址添加正则验证，所有 API 数据均经过转义处理
- **中危漏洞修复**：
  - 开放重定向防护：新增 `isValidUrl()` 函数验证 URL 协议，外部链接添加 `rel="noopener noreferrer"`
  - innerHTML 滥用治理：所有 innerHTML 使用前进行转义，移除内联 onclick 改用 addEventListener
- **低危漏洞修复**：
  - 第三方资源完整性校验：Font Awesome CDN 添加 SRI (`integrity` + `crossorigin`)
  - localStorage 数据验证：增强缓存数据读取时的验证逻辑
  - CSP 策略：添加内容安全策略头建议

### 代码质量改进
- 事件监听器优化：全面采用 addEventListener 替代内联事件处理器
- 输入验证强化：所有用户输入和外部数据进行严格校验
- 符合 OWASP 安全最佳实践

---

## v1.0.01 (2026-04-04)

### 安全审计
- XSS 防护：所有动态内容使用 `textContent` 渲染，无 innerHTML 拼接风险
- 数据校验：IPv4/IPv6 格式严格校验，杜绝无效 IP 数据
- 请求安全：XHR 超时处理、重试退避、API 故障转移机制完善
- 存储安全：LocalStorage 操作全包裹 try/catch，仅存储非敏感数据

### 版本规范化
- 版本号从 v8.0 规范化为 v1.0.00
- 缓存版本同步更新，旧版本缓存自动清理

### 功能特性
- 核心 IP 查询：多 API 源轮询 + 智能重试
- 本地缓存：5 分钟有效期，版本控制自动清理
- 一键复制：支持 HTTPS 和 HTTP 双协议
- 经纬度隐私开关：用户偏好持久化
- 移动端适配：360px 小屏设备优化
- IE11 兼容：ES5 语法 + XHR + CSS 前缀全覆盖

### 技术规格
- 纯前端静态页面，无后端依赖
- 支持 GitHub Pages / OSS / COS / Netlify / Vercel 部署
- 兼容 IE11+、Chrome、Firefox、Edge、Safari

---

## 历史版本

### v8.0 (2026-03-xx)
- 页脚投稿与广告信息集成
- 移动端间距优化
- 邮件链接体验升级
