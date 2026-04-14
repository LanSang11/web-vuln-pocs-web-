# Web Vulnerability PoCs

This repository documents my journey in learning and exploiting common web security vulnerabilities.

## ✅ Completed: CSRF (Cross-Site Request Forgery)

- **Target**: The `/csrf/unsafe` endpoint in the Yakit vulnerability lab.
- **Vulnerability**: The endpoint lacks any CSRF protection (e.g., anti-CSRF token), allowing an attacker to forge state-changing requests on behalf of a logged-in user.
- **Proof of Concept**:
  - `csrf_poc.py`: A Python script that automates the attack by sending a crafted POST request with a valid session cookie.
  - `attack.html`: A malicious HTML page that, when visited by a victim, silently triggers the CSRF attack.
- **Verification**: The script successfully changes the user's information on the server, as confirmed by the HTTP response.
- **Mitigation**: Implement synchronizer token pattern or SameSite cookie attributes.
# 网络漏洞概念验证（PoCs）

此代码库记录了我在学习和利用常见网络安全隐患方面的历程。

## ✅ 已完成：CSRF（跨站请求伪造）

- **目标**：Yakit 漏洞实验室中的 `/csrf/unsafe` 端点。
- **漏洞**：该端点没有任何 CSRF 防护措施（例如，反 CSRF 令牌），这使得攻击者能够代表已登录用户伪造更改状态的请求。
- **概念验证**：
- `csrf_poc.py`：一个 Python 脚本，通过发送带有有效会话 cookie 的精心构造的 POST 请求来自动执行攻击。
- `attack.html`：一个恶意的 HTML 页面，当受害者访问时，会悄悄触发 CSRF 攻击。
- **验证**：脚本成功更改了服务器上的用户信息，这一点已通过 HTTP 响应得到证实。
- **缓解措施**：实现同步令牌模式或设置 SameSite cookie 属性。