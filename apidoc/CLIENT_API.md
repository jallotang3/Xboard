# Xboard 客户端 API 文档

> 版本：V1  
> 基础路径：`/api/v1`  
> 所有响应均为 JSON 格式

---

## 目录

- [通用说明](#通用说明)
- [1. 公开接口（Guest）](#1-公开接口guest)
- [2. 认证接口（Passport）](#2-认证接口passport)
- [3. 用户接口（User）](#3-用户接口user)
  - [3.1 用户信息](#31-用户信息)
  - [3.2 订单管理](#32-订单管理)
  - [3.3 套餐管理](#33-套餐管理)
  - [3.4 节点服务器](#34-节点服务器)
  - [3.5 工单系统](#35-工单系统)
  - [3.6 邀请与佣金](#36-邀请与佣金)
  - [3.7 公告通知](#37-公告通知)
  - [3.8 优惠券](#38-优惠券)
  - [3.9 礼品卡](#39-礼品卡)
  - [3.10 知识库](#310-知识库)
  - [3.11 流量统计](#311-流量统计)
  - [3.12 Telegram](#312-telegram)
  - [3.13 通用配置](#313-通用配置)
- [4. 客户端接口（Client）](#4-客户端接口client)
- [错误码说明](#错误码说明)

---

## 通用说明

### 请求头

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `Authorization` | string | 是（认证接口） | Bearer Token，格式：`Bearer {token}` |
| `Content-Type` | string | 是（POST） | `application/json` |

### 统一响应格式

**成功响应：**
```json
{
  "data": { ... }
}
```

**失败响应：**
```json
{
  "message": "错误信息"
}
```

### 认证说明

- 登录/注册成功后，服务端返回 `auth_data` 字段，其值即为 Bearer Token
- 所有需要认证的接口，请求头需携带：`Authorization: Bearer {auth_data}`
- Token 有效期为 1 年

---

## 1. 公开接口（Guest）

无需登录即可访问。

### 1.1 获取站点配置

**GET** `/api/v1/guest/comm/config`

**请求参数：** 无

**响应示例：**
```json
{
  "data": {
    "tos_url": "https://example.com/tos",
    "is_email_verify": 1,
    "is_invite_force": 0,
    "email_whitelist_suffix": ["gmail.com", "outlook.com"],
    "is_captcha": 0,
    "captcha_type": "recaptcha",
    "recaptcha_site_key": "xxx",
    "recaptcha_v3_site_key": "xxx",
    "recaptcha_v3_score_threshold": 0.5,
    "turnstile_site_key": "xxx",
    "app_description": "站点描述",
    "app_url": "https://example.com",
    "logo": "https://example.com/logo.png",
    "is_recaptcha": 0
  }
}
```

**字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `tos_url` | string | 服务条款链接 |
| `is_email_verify` | int | 是否需要邮箱验证码（0/1） |
| `is_invite_force` | int | 是否强制邀请码注册（0/1） |
| `email_whitelist_suffix` | array/0 | 邮箱白名单后缀，为 0 表示不限制 |
| `is_captcha` | int | 是否开启验证码（0/1） |
| `captcha_type` | string | 验证码类型：`recaptcha`/`recaptcha_v3`/`turnstile` |
| `recaptcha_site_key` | string | reCAPTCHA v2 站点密钥 |
| `recaptcha_v3_site_key` | string | reCAPTCHA v3 站点密钥 |
| `turnstile_site_key` | string | Cloudflare Turnstile 密钥 |
| `app_description` | string | 站点描述 |
| `app_url` | string | 站点URL |
| `logo` | string | 站点Logo地址 |

---

### 1.2 获取公开套餐列表

**GET** `/api/v1/guest/plan/fetch`

**请求参数：** 无

**响应示例：**
```json
{
  "data": [
    {
      "id": 1,
      "group_id": 1,
      "name": "基础套餐",
      "tags": ["入门", "稳定"],
      "content": "100GB流量，不限速",
      "month_price": 1000,
      "quarter_price": 2800,
      "half_year_price": 5000,
      "year_price": 9000,
      "two_year_price": null,
      "three_year_price": null,
      "onetime_price": null,
      "reset_price": 500,
      "capacity_limit": 100,
      "transfer_enable": 107374182400,
      "speed_limit": null,
      "device_limit": null,
      "show": true,
      "sell": true,
      "renew": true,
      "reset_traffic_method": 0,
      "sort": 1,
      "created_at": 1700000000,
      "updated_at": 1700000000
    }
  ]
}
```

**价格字段说明（单位：分）：**

| 字段 | 说明 |
|------|------|
| `month_price` | 月付价格（分） |
| `quarter_price` | 季付价格（分） |
| `half_year_price` | 半年付价格（分） |
| `year_price` | 年付价格（分） |
| `two_year_price` | 两年付价格（分） |
| `three_year_price` | 三年付价格（分） |
| `onetime_price` | 一次性付费价格（分） |
| `reset_price` | 流量重置包价格（分） |
| `transfer_enable` | 流量额度（字节） |
| `speed_limit` | 限速（Mbps），null表示不限 |
| `device_limit` | 设备数限制，null表示不限 |
| `capacity_limit` | 购买限制人数，null不限，"Sold out"已售罄 |

---

## 2. 认证接口（Passport）

### 2.1 发送邮箱验证码

**POST** `/api/v1/passport/comm/sendEmailVerify`

**请求体：**
```json
{
  "email": "user@example.com"
}
```

**说明：** 若站点开启了验证码，还需附带验证码参数（由站点配置决定）。验证码60秒内不可重复发送。

**响应：**
```json
{
  "data": true
}
```

---

### 2.2 用户注册

**POST** `/api/v1/passport/auth/register`

**请求体：**
```json
{
  "email": "user@example.com",
  "password": "password123",
  "email_code": "123456",
  "invite_code": "ABCD1234"
}
```

**字段说明：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `email` | string | 是 | 邮箱地址 |
| `password` | string | 是 | 密码，最少8位 |
| `email_code` | string | 条件 | 开启邮箱验证时必填 |
| `invite_code` | string | 条件 | 强制邀请时必填 |

**响应：**
```json
{
  "data": {
    "token": "user-subscribe-token",
    "auth_data": "Bearer xxxxx",
    "is_admin": false
  }
}
```

**字段说明：**

| 字段 | 说明 |
|------|------|
| `token` | 用户订阅 Token（用于生成订阅链接） |
| `auth_data` | Bearer Token（用于后续 API 认证） |
| `is_admin` | 是否管理员 |

---

### 2.3 用户登录

**POST** `/api/v1/passport/auth/login`

**请求体：**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**字段说明：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `email` | string | 是 | 邮箱地址 |
| `password` | string | 是 | 密码，最少8位 |

**响应：**
```json
{
  "data": {
    "token": "user-subscribe-token",
    "auth_data": "Bearer xxxxx",
    "is_admin": false
  }
}
```

---

### 2.4 忘记密码（重置密码）

**POST** `/api/v1/passport/auth/forget`

**请求体：**
```json
{
  "email": "user@example.com",
  "email_code": "123456",
  "password": "newpassword123"
}
```

**字段说明：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `email` | string | 是 | 邮箱地址 |
| `email_code` | string | 是 | 邮箱验证码 |
| `password` | string | 是 | 新密码，最少8位 |

**响应：**
```json
{
  "data": true
}
```

---

### 2.5 通过邮件链接登录

**POST** `/api/v1/passport/auth/loginWithMailLink`

**请求体：**
```json
{
  "email": "user@example.com",
  "redirect": "dashboard"
}
```

**说明：** 发送登录链接到用户邮箱，点击链接后可免密登录。

**响应：**
```json
{
  "data": true
}
```

---

### 2.6 Token 换取登录态

**GET** `/api/v1/passport/auth/token2Login`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `verify` | string | 条件 | 邮件链接中的验证码，用于换取用户认证数据 |
| `token` | string | 条件 | 用于重定向登录（Web 端使用） |
| `redirect` | string | 否 | 重定向页面 |

**用途（Flutter 客户端重点）：** 使用 `verify` 参数换取 `auth_data`：

**响应（verify 模式）：**
```json
{
  "data": {
    "token": "user-subscribe-token",
    "auth_data": "Bearer xxxxx",
    "is_admin": false
  }
}
```

---

### 2.7 获取快速登录 URL（Passport 版，无需 user 中间件）

**POST** `/api/v1/passport/auth/getQuickLoginUrl`

**请求体：**
```json
{
  "auth_data": "Bearer xxxxx",
  "redirect": "dashboard"
}
```

**响应：**
```json
{
  "data": "https://example.com/#/login?verify=xxx&redirect=dashboard"
}
```

---

### 2.8 邀请码浏览量统计

**POST** `/api/v1/passport/comm/pv`

**请求体：**
```json
{
  "invite_code": "ABCD1234"
}
```

**响应：**
```json
{
  "data": true
}
```

---

## 3. 用户接口（User）

> **所有用户接口均需携带认证头：**  
> `Authorization: Bearer {auth_data}`

---

### 3.1 用户信息

#### 3.1.1 检查登录状态

**GET** `/api/v1/user/checkLogin`

**响应：**
```json
{
  "data": {
    "is_login": true,
    "is_admin": true
  }
}
```

---

#### 3.1.2 获取用户基本信息

**GET** `/api/v1/user/info`

**响应：**
```json
{
  "data": {
    "email": "user@example.com",
    "transfer_enable": 107374182400,
    "last_login_at": 1700000000,
    "created_at": 1700000000,
    "banned": 0,
    "remind_expire": 1,
    "remind_traffic": 1,
    "expired_at": 1730000000,
    "balance": 1000,
    "commission_balance": 500,
    "plan_id": 1,
    "discount": 0,
    "commission_rate": 10,
    "telegram_id": null,
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "avatar_url": "https://cdn.v2ex.com/gravatar/xxx?s=64&d=identicon"
  }
}
```

**字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `email` | string | 邮箱 |
| `transfer_enable` | int | 总流量额度（字节） |
| `last_login_at` | int | 最后登录时间（Unix时间戳） |
| `created_at` | int | 注册时间（Unix时间戳） |
| `banned` | int | 是否封禁（0/1） |
| `remind_expire` | int | 是否开启到期提醒（0/1） |
| `remind_traffic` | int | 是否开启流量提醒（0/1） |
| `expired_at` | int/null | 订阅到期时间（Unix时间戳），null表示永不过期 |
| `balance` | int | 余额（分） |
| `commission_balance` | int | 佣金余额（分） |
| `plan_id` | int/null | 当前套餐ID |
| `discount` | int | 专属折扣（百分比） |
| `commission_rate` | int/null | 专属佣金比例（百分比） |
| `telegram_id` | int/null | 绑定的 Telegram ID |
| `uuid` | string | 用户唯一标识 |
| `avatar_url` | string | 头像URL |

---

#### 3.1.3 获取订阅信息

**GET** `/api/v1/user/getSubscribe`

**响应：**
```json
{
  "data": {
    "plan_id": 1,
    "token": "user-subscribe-token",
    "expired_at": 1730000000,
    "u": 1073741824,
    "d": 2147483648,
    "transfer_enable": 107374182400,
    "email": "user@example.com",
    "uuid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "device_limit": null,
    "speed_limit": null,
    "next_reset_at": null,
    "plan": {
      "id": 1,
      "name": "基础套餐",
      "...": "套餐详细信息"
    },
    "subscribe_url": "https://example.com/s/user-subscribe-token",
    "reset_day": 15
  }
}
```

**字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `token` | string | 订阅 Token |
| `u` | int | 已用上行流量（字节） |
| `d` | int | 已用下行流量（字节） |
| `transfer_enable` | int | 总流量额度（字节） |
| `expired_at` | int/null | 到期时间（Unix时间戳） |
| `device_limit` | int/null | 设备数限制，null不限 |
| `speed_limit` | int/null | 限速（Mbps），null不限 |
| `next_reset_at` | int/null | 下次流量重置时间 |
| `subscribe_url` | string | 订阅链接 |
| `reset_day` | int/null | 距离流量重置还有几天 |

---

#### 3.1.4 获取用户统计数据

**GET** `/api/v1/user/getStat`

**响应：**
```json
{
  "data": [3, 2, 5]
}
```

**说明：** 返回数组，依次为：
- `[0]`：待处理订单数
- `[1]`：待处理工单数
- `[2]`：邀请注册用户数

---

#### 3.1.5 修改密码

**POST** `/api/v1/user/changePassword`

**请求体：**
```json
{
  "old_password": "oldpassword123",
  "new_password": "newpassword123"
}
```

**响应：**
```json
{
  "data": true
}
```

---

#### 3.1.6 更新用户设置

**POST** `/api/v1/user/update`

**请求体：**
```json
{
  "remind_expire": 1,
  "remind_traffic": 1
}
```

**字段说明：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `remind_expire` | int | 否 | 开启到期提醒（0/1） |
| `remind_traffic` | int | 否 | 开启流量提醒（0/1） |

**响应：**
```json
{
  "data": true
}
```

---

#### 3.1.7 重置安全凭证（UUID 和订阅 Token）

**GET** `/api/v1/user/resetSecurity`

**响应：**
```json
{
  "data": "https://example.com/s/new-subscribe-token"
}
```

**注意：** 调用此接口后，原订阅链接失效，所有客户端需更新订阅链接。

---

#### 3.1.8 获取快速登录 URL

**POST** `/api/v1/user/getQuickLoginUrl`

**请求体：**
```json
{
  "redirect": "dashboard"
}
```

**响应：**
```json
{
  "data": "https://example.com/#/login?verify=xxx&redirect=dashboard"
}
```

---

#### 3.1.9 获取活跃会话列表

**GET** `/api/v1/user/getActiveSession`

**响应：**
```json
{
  "data": [
    {
      "id": "1",
      "name": "session-name",
      "abilities": ["*"],
      "last_used_at": "2024-01-01T00:00:00.000000Z",
      "created_at": "2024-01-01T00:00:00.000000Z",
      "expires_at": "2025-01-01T00:00:00.000000Z"
    }
  ]
}
```

---

#### 3.1.10 移除活跃会话（退出指定设备）

**POST** `/api/v1/user/removeActiveSession`

**请求体：**
```json
{
  "session_id": "1"
}
```

**响应：**
```json
{
  "data": true
}
```

---

#### 3.1.11 佣金转余额

**POST** `/api/v1/user/transfer`

**请求体：**
```json
{
  "transfer_amount": 500
}
```

**说明：** 将指定金额（分）的佣金余额转入账户余额。

**响应：**
```json
{
  "data": true
}
```

---

### 3.2 订单管理

#### 3.2.1 获取可用支付方式

**GET** `/api/v1/user/order/getPaymentMethod`

**响应：**
```json
{
  "data": [
    {
      "id": 1,
      "name": "支付宝",
      "payment": "AlipayF2F",
      "icon": "https://example.com/alipay.png",
      "handling_fee_fixed": 0,
      "handling_fee_percent": 0
    }
  ]
}
```

**字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | int | 支付方式ID（结算时使用） |
| `name` | string | 支付方式名称 |
| `payment` | string | 支付方式标识符 |
| `icon` | string | 支付方式图标 |
| `handling_fee_fixed` | int | 固定手续费（分） |
| `handling_fee_percent` | float | 百分比手续费 |

---

#### 3.2.2 创建订单

**POST** `/api/v1/user/order/save`

**请求体：**
```json
{
  "plan_id": 1,
  "period": "month_price",
  "coupon_code": "SAVE10"
}
```

**字段说明：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `plan_id` | int | 是 | 套餐ID |
| `period` | string | 是 | 购买周期，见下表 |
| `coupon_code` | string | 否 | 优惠券代码 |

**`period` 可选值：**

| 值 | 说明 |
|----|------|
| `month_price` | 月付 |
| `quarter_price` | 季付（3个月） |
| `half_year_price` | 半年付 |
| `year_price` | 年付 |
| `two_year_price` | 两年付 |
| `three_year_price` | 三年付 |
| `onetime_price` | 一次性买断 |
| `reset_price` | 流量重置包 |

**响应：**
```json
{
  "data": "TRADE_NO_XXXXXXXX"
}
```

> 返回订单号 `trade_no`，用于后续结算操作。

---

#### 3.2.3 结算订单（发起支付）

**POST** `/api/v1/user/order/checkout`

**请求体：**
```json
{
  "trade_no": "TRADE_NO_XXXXXXXX",
  "method": 1,
  "token": "stripe-card-token"
}
```

**字段说明：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `trade_no` | string | 是 | 订单号 |
| `method` | int | 是 | 支付方式ID |
| `token` | string | 否 | Stripe 信用卡 Token（Stripe支付时使用） |

**响应：**
```json
{
  "type": 1,
  "data": "https://pay.example.com/xxx"
}
```

**`type` 说明：**

| 值 | 说明 |
|----|------|
| `-1` | 免费订单，已直接完成 |
| `0` | 返回收款信息（如 QR 码、地址等） |
| `1` | 返回支付页面 URL，需跳转 |

---

#### 3.2.4 查询订单状态

**GET** `/api/v1/user/order/check`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `trade_no` | string | 是 | 订单号 |

**响应：**
```json
{
  "data": 1
}
```

**状态值说明：**

| 值 | 说明 |
|----|------|
| `0` | 待支付 |
| `1` | 开通中 |
| `2` | 已取消 |
| `3` | 已完成 |

---

#### 3.2.5 获取订单列表

**GET** `/api/v1/user/order/fetch`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `status` | int | 否 | 按状态筛选：0待支付/1开通中/2已取消/3已完成 |

**响应：**
```json
{
  "data": [
    {
      "id": 1,
      "user_id": 1,
      "plan_id": 1,
      "coupon_id": null,
      "payment_id": 1,
      "trade_no": "TRADE_NO_XXXXXXXX",
      "callback_no": null,
      "total_amount": 1000,
      "handling_amount": null,
      "balance_amount": 0,
      "surplus_amount": 0,
      "refund_amount": 0,
      "discount_amount": 0,
      "status": 3,
      "period": "month_price",
      "created_at": 1700000000,
      "updated_at": 1700000000,
      "plan": { "...": "套餐信息" }
    }
  ]
}
```

---

#### 3.2.6 获取订单详情

**GET** `/api/v1/user/order/detail`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `trade_no` | string | 是 | 订单号 |

**响应：**
```json
{
  "data": {
    "id": 1,
    "trade_no": "TRADE_NO_XXXXXXXX",
    "total_amount": 1000,
    "status": 0,
    "period": "month_price",
    "try_out_plan_id": 0,
    "plan": { "...": "套餐信息" },
    "surplus_orders": []
  }
}
```

---

#### 3.2.7 取消订单

**POST** `/api/v1/user/order/cancel`

**请求体：**
```json
{
  "trade_no": "TRADE_NO_XXXXXXXX"
}
```

**响应：**
```json
{
  "data": true
}
```

---

### 3.3 套餐管理

#### 3.3.1 获取套餐列表（已登录用户）

**GET** `/api/v1/user/plan/fetch`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | int | 否 | 套餐ID（传入则返回单个套餐详情） |

**响应：**  
同 [1.2 获取公开套餐列表](#12-获取公开套餐列表)。

---

### 3.4 节点服务器

#### 3.4.1 获取可用节点列表

**GET** `/api/v1/user/server/fetch`

**请求头（可选，用于缓存）：**
```
If-None-Match: "previous-etag-value"
```

**响应（200）：**
```json
{
  "data": [
    {
      "id": 1,
      "type": "vmess",
      "version": null,
      "name": "香港节点 01",
      "rate": 1.0,
      "tags": ["HK", "高速"],
      "is_online": 1,
      "cache_key": "xxxx",
      "last_check_at": 1700000000
    }
  ]
}
```

**响应（304）：** 内容未变化，使用缓存。

**字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | int | 节点ID |
| `type` | string | 协议类型：`vmess`/`vless`/`trojan`/`shadowsocks`/`hysteria`/`tuic`/`socks`/`anytls` |
| `version` | int/null | 协议版本（Hysteria: 1或2） |
| `name` | string | 节点名称 |
| `rate` | float | 流量倍率 |
| `tags` | array | 节点标签 |
| `is_online` | int | 是否在线（0/1） |
| `last_check_at` | int | 最后检测时间 |

---

### 3.5 工单系统

#### 3.5.1 获取工单列表

**GET** `/api/v1/user/ticket/fetch`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | int | 否 | 工单ID（传入则返回工单详情含消息） |

**响应（列表）：**
```json
{
  "data": [
    {
      "id": 1,
      "level": 1,
      "reply_status": 1,
      "status": 0,
      "subject": "无法连接节点",
      "message": null,
      "created_at": 1700000000,
      "updated_at": 1700000000
    }
  ]
}
```

**响应（单个，含消息）：**
```json
{
  "data": {
    "id": 1,
    "level": 1,
    "reply_status": 0,
    "status": 0,
    "subject": "无法连接节点",
    "message": [
      {
        "id": 1,
        "ticket_id": 1,
        "user_id": 1,
        "message": "消息内容",
        "is_me": true,
        "created_at": 1700000000
      }
    ],
    "created_at": 1700000000,
    "updated_at": 1700000000
  }
}
```

**字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `level` | int | 优先级：0低/1中/2高 |
| `reply_status` | int | 回复状态：0等待用户回复/1等待客服回复 |
| `status` | int | 工单状态：0开启/1关闭 |
| `is_me` | bool | 消息是否为当前用户发送 |

---

#### 3.5.2 创建工单

**POST** `/api/v1/user/ticket/save`

**请求体：**
```json
{
  "subject": "无法连接节点",
  "level": 1,
  "message": "我在使用香港节点时无法连接，请协助排查。"
}
```

**字段说明：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `subject` | string | 是 | 工单标题 |
| `level` | int | 是 | 优先级：0低/1中/2高 |
| `message` | string | 是 | 初始消息内容 |

**响应：**
```json
{
  "data": true
}
```

---

#### 3.5.3 回复工单

**POST** `/api/v1/user/ticket/reply`

**请求体：**
```json
{
  "id": 1,
  "message": "问题已经解决，谢谢！"
}
```

**响应：**
```json
{
  "data": true
}
```

---

#### 3.5.4 关闭工单

**POST** `/api/v1/user/ticket/close`

**请求体：**
```json
{
  "id": 1
}
```

**响应：**
```json
{
  "data": true
}
```

---

#### 3.5.5 申请佣金提现（通过工单）

**POST** `/api/v1/user/ticket/withdraw`

**请求体：**
```json
{
  "withdraw_method": "USDT-TRC20",
  "withdraw_account": "TXXXxxxxXXXXxxxx"
}
```

**字段说明：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `withdraw_method` | string | 是 | 提现方式（由站点配置决定可用值） |
| `withdraw_account` | string | 是 | 提现账户 |

**响应：**
```json
{
  "data": true
}
```

---

### 3.6 邀请与佣金

#### 3.6.1 获取邀请信息

**GET** `/api/v1/user/invite/fetch`

**响应：**
```json
{
  "data": {
    "codes": [
      {
        "user_id": 1,
        "code": "ABCD1234",
        "pv": 10,
        "status": 0,
        "created_at": 1700000000,
        "updated_at": 1700000000
      }
    ],
    "stat": [100, 50000, 5000, 10, 30000]
  }
}
```

**`stat` 数组说明（依次）：**

| 索引 | 说明 | 单位 |
|------|------|------|
| `[0]` | 邀请注册用户数 | 人 |
| `[1]` | 有效佣金总额 | 分 |
| `[2]` | 确认中的佣金 | 分 |
| `[3]` | 佣金比例 | % |
| `[4]` | 可用佣金余额 | 分 |

---

#### 3.6.2 生成邀请码

**GET** `/api/v1/user/invite/save`

**响应：**
```json
{
  "data": true
}
```

---

#### 3.6.3 获取佣金明细

**GET** `/api/v1/user/invite/details`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `current` | int | 否 | 页码，默认1 |
| `page_size` | int | 否 | 每页条数，最小10，默认10 |

**响应：**
```json
{
  "data": [
    {
      "id": 1,
      "order_amount": 1000,
      "trade_no": "TRADE_NO_XXXXXXXX",
      "get_amount": 100,
      "created_at": 1700000000
    }
  ],
  "total": 50
}
```

---

### 3.7 公告通知

#### 3.7.1 获取公告列表

**GET** `/api/v1/user/notice/fetch`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `current` | int | 否 | 页码，默认1，每页5条 |

**响应：**
```json
{
  "data": [
    {
      "id": 1,
      "title": "系统维护通知",
      "content": "系统将于明日凌晨2点进行维护...",
      "img_url": null,
      "tags": ["维护"],
      "show": true,
      "sort": 0,
      "created_at": 1700000000,
      "updated_at": 1700000000
    }
  ],
  "total": 10
}
```

---

### 3.8 优惠券

#### 3.8.1 验证优惠券

**POST** `/api/v1/user/coupon/check`

**请求体：**
```json
{
  "code": "SAVE10",
  "plan_id": 1,
  "period": "month_price"
}
```

**字段说明：**

| 字段 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `code` | string | 是 | 优惠券代码 |
| `plan_id` | int | 否 | 套餐ID（用于验证套餐限制） |
| `period` | string | 否 | 购买周期（用于验证周期限制） |

**响应：**
```json
{
  "data": {
    "id": 1,
    "code": "SAVE10",
    "name": "新用户优惠",
    "type": 1,
    "value": 10,
    "limit_use": 100,
    "limit_use_with_user": 1,
    "limit_plan_ids": ["1", "2"],
    "limit_period": ["month_price"],
    "started_at": 1700000000,
    "ended_at": 1730000000,
    "created_at": 1700000000,
    "updated_at": 1700000000
  }
}
```

**`type` 说明：**

| 值 | 说明 |
|----|------|
| `1` | 固定金额减免（分） |
| `2` | 百分比折扣 |

---

### 3.9 礼品卡

#### 3.9.1 获取礼品卡类型

**GET** `/api/v1/user/gift-card/types`

**响应：**
```json
{
  "data": {
    "types": {
      "traffic": "流量奖励",
      "balance": "余额充值",
      "days": "天数延长",
      "plan": "套餐激活"
    }
  }
}
```

---

#### 3.9.2 查询礼品卡信息

**POST** `/api/v1/user/gift-card/check`

**请求体：**
```json
{
  "code": "GIFT-XXXX-XXXX-XXXX"
}
```

**响应：**
```json
{
  "data": {
    "code_info": {
      "id": 1,
      "code": "GIFT-XXXX-XXXX-XXXX",
      "template_name": "流量礼品卡",
      "type": "traffic",
      "plan_info": null
    },
    "reward_preview": {
      "traffic": 10737418240,
      "balance": 0,
      "days": 0
    },
    "can_redeem": true,
    "reason": null
  }
}
```

---

#### 3.9.3 兑换礼品卡

**POST** `/api/v1/user/gift-card/redeem`

**请求体：**
```json
{
  "code": "GIFT-XXXX-XXXX-XXXX"
}
```

**字段验证：** `code` 长度8-32位

**响应：**
```json
{
  "data": {
    "message": "兑换成功！",
    "rewards": {
      "traffic": 10737418240,
      "balance": 0,
      "days": 0
    },
    "invite_rewards": null,
    "template_name": "流量礼品卡"
  }
}
```

---

#### 3.9.4 获取兑换记录列表

**GET** `/api/v1/user/gift-card/history`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `page` | int | 否 | 页码，默认1 |
| `per_page` | int | 否 | 每页条数，1-100，默认15 |

**响应：**
```json
{
  "data": [
    {
      "id": 1,
      "code": "GIFT-XXXX****",
      "template_name": "流量礼品卡",
      "template_type": "traffic",
      "template_type_name": "流量奖励",
      "rewards_given": { "traffic": 10737418240 },
      "invite_rewards": null,
      "multiplier_applied": 1.0,
      "created_at": "2024-01-01T00:00:00.000000Z"
    }
  ],
  "pagination": {
    "current_page": 1,
    "last_page": 5,
    "per_page": 15,
    "total": 70
  }
}
```

---

#### 3.9.5 获取兑换记录详情

**GET** `/api/v1/user/gift-card/detail`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | int | 是 | 兑换记录ID |

**响应：**
```json
{
  "data": {
    "id": 1,
    "code": "GIFT-XXXX-XXXX-XXXX",
    "template": {
      "name": "流量礼品卡",
      "description": "赠送流量",
      "type": "traffic",
      "type_name": "流量奖励",
      "icon": "https://example.com/icon.png",
      "theme_color": "#FF5733"
    },
    "rewards_given": { "traffic": 10737418240 },
    "invite_rewards": null,
    "invite_user": null,
    "user_level_at_use": 0,
    "plan_id_at_use": 1,
    "multiplier_applied": 1.0,
    "notes": null,
    "created_at": "2024-01-01T00:00:00.000000Z"
  }
}
```

---

### 3.10 知识库

#### 3.10.1 获取知识库分类

**GET** `/api/v1/user/knowledge/getCategory`

**响应：**
```json
{
  "data": ["使用教程", "常见问题", "客户端下载"]
}
```

---

#### 3.10.2 获取知识库文章

**GET** `/api/v1/user/knowledge/fetch`

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `id` | int | 否 | 文章ID（传入则返回单篇文章） |
| `language` | string | 否 | 语言筛选，如 `zh-CN` |
| `keyword` | string | 否 | 关键词搜索（最长255字符） |

**响应（列表，按分类分组）：**
```json
{
  "data": {
    "使用教程": [
      {
        "id": 1,
        "category": "使用教程",
        "title": "如何配置 Clash",
        "body": null,
        "updated_at": 1700000000
      }
    ],
    "常见问题": []
  }
}
```

**响应（单篇）：**
```json
{
  "data": {
    "id": 1,
    "category": "使用教程",
    "title": "如何配置 Clash",
    "body": "<p>文章内容HTML...</p>",
    "language": "zh-CN",
    "show": true,
    "sort": 1,
    "updated_at": 1700000000
  }
}
```

---

### 3.11 流量统计

#### 3.11.1 获取本月流量使用日志

**GET** `/api/v1/user/stat/getTrafficLog`

**响应：**
```json
{
  "data": [
    {
      "d": 2147483648,
      "u": 1073741824,
      "record_at": 1700000000,
      "server_rate": 1.0
    }
  ]
}
```

**字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `d` | int | 下行流量（字节） |
| `u` | int | 上行流量（字节） |
| `record_at` | int | 记录时间（Unix时间戳） |
| `server_rate` | float | 服务器流量倍率 |

---

### 3.12 Telegram

#### 3.12.1 获取 Telegram Bot 信息

**GET** `/api/v1/user/telegram/getBotInfo`

**响应：**
```json
{
  "data": {
    "username": "MyProxyBot"
  }
}
```

---

### 3.13 通用配置

#### 3.13.1 获取用户端站点配置

**GET** `/api/v1/user/comm/config`

**响应：**
```json
{
  "data": {
    "is_telegram": 1,
    "telegram_discuss_link": "https://t.me/mygroup",
    "stripe_pk": "pk_live_xxx",
    "withdraw_methods": ["USDT-TRC20", "支付宝"],
    "withdraw_close": 0,
    "currency": "CNY",
    "currency_symbol": "¥",
    "commission_distribution_enable": 0,
    "commission_distribution_l1": null,
    "commission_distribution_l2": null,
    "commission_distribution_l3": null
  }
}
```

**字段说明：**

| 字段 | 类型 | 说明 |
|------|------|------|
| `is_telegram` | int | 是否开启 Telegram（0/1） |
| `telegram_discuss_link` | string | Telegram 讨论群链接 |
| `withdraw_methods` | array | 支持的提现方式 |
| `withdraw_close` | int | 是否关闭提现（0/1） |
| `currency` | string | 货币代码（如 CNY） |
| `currency_symbol` | string | 货币符号（如 ¥） |
| `commission_distribution_enable` | int | 是否开启多级佣金（0/1） |
| `commission_distribution_l1/l2/l3` | int/null | 多级佣金各层比例（%） |

---

#### 3.13.2 获取 Stripe 公钥

**POST** `/api/v1/user/comm/getStripePublicKey`

**请求体：**
```json
{
  "id": 1
}
```

**说明：** `id` 为 Stripe 支付方式的 ID。

**响应：**
```json
{
  "data": "pk_live_xxx"
}
```

---

## 4. 客户端接口（Client）

> 这些接口通过**订阅 Token** 认证，不使用 Bearer Token。
>
> **认证方式：** 在请求参数中携带 `token`，或通过订阅 URL 访问。

---

### 4.1 获取订阅配置（代理节点）

**GET** `/{subscribe_path}/{token}`

**说明：** `subscribe_path` 默认为 `s`，`token` 为用户订阅 Token。

**请求参数：**

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `flag` | string | 否 | 客户端标识，用于适配不同协议格式 |
| `types` | string | 否 | 节点类型筛选，如 `vmess,trojan`，`all` 表示全部 |
| `filter` | string | 否 | 关键词过滤，如 `香港,日本`（最长20字符） |

**`flag` 常用值：**

| 值 | 对应客户端 |
|----|-----------|
| `clash` | Clash 系列 |
| `mihomo` | Mihomo (Meta Clash) |
| `sing-box` | Sing-Box |
| `shadowrocket` | Shadowrocket |
| `quantumultx` | Quantumult X |
| `surge` | Surge |
| `v2rayn` | V2RayN |
| `loon` | Loon |

**响应：** 根据客户端类型返回对应格式的配置文件（YAML/JSON/文本）。

---

### 4.2 获取 Clash 配置（旧版）

**GET** `/api/v1/client/app/getConfig`

> **需要认证：** 在请求参数中携带 `token` 参数（用户订阅 Token）

**响应：** 返回 YAML 格式的 Clash 配置文件。

---

### 4.3 获取客户端版本信息

**GET** `/api/v1/client/app/getVersion`

**响应：**
```json
{
  "data": {
    "windows_version": "4.0.0",
    "windows_download_url": "https://example.com/download/windows",
    "macos_version": "4.0.0",
    "macos_download_url": "https://example.com/download/macos",
    "android_version": "4.0.0",
    "android_download_url": "https://example.com/download/android"
  }
}
```

---

## 错误码说明

| HTTP 状态码 | 说明 |
|------------|------|
| `200` | 请求成功 |
| `304` | 内容未变化（ETag 缓存，见节点接口） |
| `400` | 请求参数错误或业务逻辑错误 |
| `401` | 未授权（未登录或 Token 已过期） |
| `403` | 禁止访问 |
| `422` | 参数验证失败 |
| `500` | 服务器内部错误 |

### 错误响应格式

```json
{
  "message": "具体错误描述"
}
```

---

## Flutter 客户端开发建议

### 认证流程

```
1. 调用 GET /api/v1/guest/comm/config 获取站点配置
2. 根据配置决定是否显示验证码、是否需要邀请码等
3. 调用 POST /api/v1/passport/auth/login 登录
4. 保存返回的 auth_data (Bearer Token) 到安全存储
5. 后续所有请求携带 Authorization: {auth_data}
```

### 订阅链接构建

```
subscribe_url = {app_url}/s/{token}
// 或从 /api/v1/user/getSubscribe 接口直接获取 subscribe_url 字段
```

### 流量计算

```
已用流量 = user.u + user.d (字节)
剩余流量 = user.transfer_enable - 已用流量 (字节)
使用百分比 = (user.u + user.d) / user.transfer_enable * 100
```

### 价格显示

```
所有价格单位为"分"，显示时除以 100 转换为元
示例：1000 分 = ¥10.00
```

### Token 刷新策略

- Token 有效期 1 年，建议在收到 401 响应时引导用户重新登录
- 可调用 `/api/v1/user/getActiveSession` 管理多设备会话

### 节点列表缓存

- 节点列表接口支持 ETag 缓存
- 请保存上次响应的 ETag 值，下次请求时在 `If-None-Match` 头携带
- 若返回 304，直接使用本地缓存数据
