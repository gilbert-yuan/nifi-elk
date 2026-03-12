# ELK 账号密码登录配置指南

本指南将帮助您配置 ELK 栈以使用账号密码进行登录认证。

## 前提条件

- Docker 和 Docker Compose 已安装

## 步骤 1：启动 ELK 服务

在项目目录下执行：

```bash
docker-compose up -d
```

## 步骤 2：获取 Elasticsearch 初始密码

1. 查看 Elasticsearch 容器日志，获取自动生成的密码：

```bash
docker logs elasticsearch
```

2. 复制日志中的 `elastic` 用户密码

## 步骤 3：访问 Kibana

1. 打开浏览器，访问 `http://localhost:5601`
2. 使用以下默认账号密码登录：
   - 用户名：`elastic`
   - 密码：步骤 2 中获取的密码

## 步骤 4：修改默认密码（可选）

1. 登录 Kibana 后，进入「Stack Management」→「Users」
2. 选择 `elastic` 用户，点击「Edit」
3. 设置新的密码
4. 点击「Save」保存

## 步骤 5：创建新用户（可选）

1. 进入「Stack Management」→「Users」
2. 点击「Create user」
3. 填写用户名、密码和角色
4. 点击「Create」创建用户

## 故障排查

1. **登录失败**：检查密码是否正确，确保 Elasticsearch 服务正在运行
2. **连接错误**：检查网络连接，确保容器之间可以正常通信
3. **权限错误**：确保用户有足够的权限访问 Kibana

## 注意事项

- 本配置使用的是 HTTP 协议，生产环境建议使用 HTTPS
- 默认的 `elastic` 用户拥有所有权限，建议在生产环境中创建专用用户
- 定期修改密码以提高安全性

## 参考文档

- [Elasticsearch 安全文档](https://www.elastic.co/guide/en/elasticsearch/reference/current/security.html)
- [Kibana 安全文档](https://www.elastic.co/guide/en/kibana/current/security.html)