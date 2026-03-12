# ELK 飞书登录配置指南

本指南将帮助您配置 ELK 栈以使用飞书账号进行登录认证。

## 前提条件

- Docker 和 Docker Compose 已安装
- 飞书账号（需要企业管理员权限）

## 步骤 1：在飞书开放平台创建应用

1. 访问 [飞书开放平台](https://open.feishu.cn/app)
2. 登录您的飞书账号
3. 点击「创建企业自建应用」
4. 填写应用名称，如 "ELK 登录"
5. 选择应用类型为「网页应用」
6. 点击「创建」按钮

## 步骤 2：配置飞书应用

1. 在应用详情页，获取「App ID」和「App Secret」
2. 进入「安全设置」页面
3. 在「重定向 URL」中添加：`http://localhost:5601/api/security/v1/oidc/callback`
4. 进入「权限管理」页面
5. 添加以下权限：
   - `user.info`：获取用户信息
   - `email`：获取用户邮箱
   - `profile`：获取用户基本资料
6. 点击「发布」按钮，将应用发布

## 步骤 3：更新 Kibana 配置

1. 编辑 `kibana.yml` 文件
2. 将以下信息替换为您的飞书应用信息：
   - `client_id`：替换为您的飞书 App ID
   - `client_secret`：替换为您的飞书 App Secret

## 步骤 4：启动 ELK 服务

在项目目录下执行：

```bash
docker-compose up -d
```

## 步骤 5：初始化 Elasticsearch 密码

1. 查看 Elasticsearch 容器日志，获取自动生成的密码：

```bash
docker logs elasticsearch
```

2. 复制日志中的 `elastic` 用户密码

## 步骤 6：访问 Kibana

1. 打开浏览器，访问 `http://localhost:5601`
2. 点击「使用飞书登录」按钮
3. 跳转到飞书登录页面，输入您的飞书账号密码
4. 授权应用访问您的信息
5. 成功登录 Kibana

## 故障排查

1. **登录失败**：检查飞书应用的重定向 URL 是否正确配置
2. **权限错误**：确保已添加所需的权限并发布应用
3. **连接错误**：检查网络连接，确保容器可以访问飞书 API

## 注意事项

- 本配置使用的是 HTTP 协议，生产环境建议使用 HTTPS
- 飞书应用需要在企业内发布后才能正常使用
- 首次登录时可能需要企业管理员审批

## 参考文档

- [飞书开放平台文档](https://open.feishu.cn/document)
- [Elasticsearch 安全文档](https://www.elastic.co/guide/en/elasticsearch/reference/current/security.html)
- [Kibana 安全文档](https://www.elastic.co/guide/en/kibana/current/security.html)