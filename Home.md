Welcome to the passport wiki!

# 基本功能

![passport basic requirements](https://cloud.githubusercontent.com/assets/23731186/21088460/23d46c9c-c06a-11e6-8438-d54d8a647632.jpg)

## 注册

**Issue** [#1](https://github.com/downgoon/passport/issues/1)
![注册会话框](https://cloud.githubusercontent.com/assets/23731186/20995131/e54207ec-bd2f-11e6-956f-edacad4bcec8.jpg
)

**提醒**

- 图片验证码：图片验证码是一张动态图片，前端image标签直接引用即可。主要为简单防自动化注册，以防刷爆数据库。
- 邮箱注册： 邮箱注册后，为方便快速使用，可以不验证就登陆。注册时，验证链接会发送到用户邮箱，如果过期了，可再次发起邮箱验证（具体发起UI尚未设计，或放注册界面）。
- 短信注册： 本期不支持短信注册。

## 登陆

**Issue** [#2](https://github.com/downgoon/passport/issues/2)

![登陆会话框](https://cloud.githubusercontent.com/assets/23731186/20995156/142e22fc-bd30-11e6-9cdf-73af495e6333.jpg)

**提醒**

- 无验证码：登陆不需要验证码。的确存在被自动化试探密码的风险。但考虑到短期内用户在站点没有实质性资产，且密码可通过邮箱找回，于是在安全性、便捷性和快速开发三者权衡，选择无验证码。

## 找回密码

**Issue** [#4](https://github.com/downgoon/passport/issues/4)

“找回密码”又称“忘记密码”。

![找回密码会话框](https://cloud.githubusercontent.com/assets/23731186/20996639/dfa1fafe-bd39-11e6-8d8f-bf994e18a0c6.png)

**提醒**

- 有验证码： 发送邮件是比较消耗资源，频繁发送容易被邮件服务器拉黑的操作。为防止自动化，加验证码。同时找回密码是一个低频操作，对用户使用便捷性影响相对小。