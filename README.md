

# 教学资源库系统

#### 介绍
教学资源库系统是一个功能完善的企业级教育管理平台，旨在提供全面的课程、资源、作业及人员管理解决方案。系统采用前后端分离架构，基于 RBAC（基于角色的访问控制）模型设计，确保数据访问的安全与高效。

#### 主要功能模块

1.  **教学核心模块 (`study`)**
    *   **课程管理 (Curriculum)**: 维护课程基本信息，关联教师与资源。
    *   **资源库 (CourseResources)**: 管理教学课件、视频、文档等资料。
    *   **作业管理 (Assignment)**: 教师发布作业，学生上传提交，并支持图表数据统计。
    *   **课表管理 (Timetable)**: 安排课程时间，支持按用户或课程查询。
    *   **课程评价 (Appraise)**: 学生对课程进行评分和评价。

2.  **系统管理模块 (`data`)**
    *   **用户与权限**: 用户管理、角色管理 (RBAC)、部门管理、菜单权限控制。
    *   **基础数据**: 字典管理 (系统参数配置)、文件管理 (OSS/本地)、系统配置。
    *   **安全中心**: 登录认证 (支持企微验证码)、JWT Token 鉴权、密码加密、操作日志记录。
    *   **运维监控**: Redis 缓存管理、系统日志审计。

3.  **开发工具与基础设施**
    *   **自动化代码生成**: 内置前后端代码生成器（基于 MyBatis-Plus 和 Vue 模板），大幅提升开发效率。
    *   **通用封装**: 提供了完善的基础类（Controller, Service, Mapper, Entity），支持快速 CURD 操作。
    *   **图表展示**: 集成 Antv 数据可视化工具。

#### 技术栈

*   **后端**: Java, Spring Boot, Spring Data JPA, MyBatis-Plus, Redis, Spring Security, JWT。
*   **前端**: Vue.js, Element UI, Axios。
*   **数据库**: MySQL, Redis (缓存)。

#### 项目结构

```text
├── S050.sql          # 数据库初始化脚本
├── back              # 后端 Spring Boot 项目
│   ├── src/main/java/cn/zwz
│   │   ├── basics        # 基础配置、工具类、安全组件
│   │   ├── data          # 核心数据实体、服务、控制器 (用户/权限等)
│   │   ├── study         # 业务逻辑层 (课程/作业/资源等)
│   │   └── test          # 测试模块示例代码
│   └── resources         # 配置文件与代码生成模板
└── front             # 前端 Vue 项目
```

#### 快速上手

1.  **环境准备**: 确保已安装 JDK 1.8+, MySQL 5.7+, Redis 及 Node.js。
2.  **数据库初始化**: 在 MySQL 中创建数据库，导入 `S050.sql` 脚本。
3.  **后端配置**: 修改 `back/src/main/resources/application.yml` 中的数据库连接信息 (`spring.datasource`) 和 Redis 连接信息。
4.  **运行后端**: 进入 `back` 目录，执行 `mvn spring-boot:run`。
5.  **运行前端**: 进入 `front` 目录，执行 `npm install` (首次) 和 `npm run dev`。

#### License

本项目遵循开源协议。