# 玄鉴仙族 · 道统图鉴

小说世界观构建工具 —— 支持58个道统、190+神通的结构化管理与可视化浏览。

## 技术栈

| 层    | 技术                                      |
|-------|------------------------------------------|
| 后端  | Spring Boot 2.7.18 + Java 17 + MyBatis-Plus 3.5.5 |
| 数据库 | MySQL 8.0 + Redis 7                       |
| 前端  | Vue 3.4 + TypeScript + Vite 5 + Tailwind CSS 3  |

## 快速启动（Docker 一键部署）
提前在本地运行 mysql 服务和 redis 服务

docker run -d \
  --name mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD='HDlNs1ZpG5iR9D9I' \
  -v ./mysql_data:/var/lib/mysql \
  -e TZ=Asia/Shanghai \
  mysql:8.0.32

docker run -d \
  --name redis \
  -p 6379:6379 \
  -v ./redis_data:/data \
  redis:latest --appendonly yes

在 mysql 库 下创建数据库 xuanjian
ALTER DATABASE `xuanjian`
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

```bash
docker-compose up -d

