# tlias-web-management

这是一个基于Spring Boot的后端管理系统，用于管理学校或培训机构的学生、教师、部门等信息。该项目提供了RESTful API接口，支持班级管理、员工管理、学生管理、部门管理、报告统计等功能。

## 项目特点

- 提供全面的RESTful API接口
- 支持班级、员工、学生、部门等信息管理
- 包含登录认证和权限控制
- 提供数据统计和报告功能
- 支持文件上传功能（集成阿里云OSS）
- 包含全局异常处理和统一返回结果

## 主要功能

- **班级管理**：支持班级信息的增删改查操作
- **员工管理**：支持员工信息的增删改查，包含登录功能
- **学生管理**：支持学生信息的增删改查及违规处理
- **部门管理**：支持部门信息的增删改查操作
- **数据报告**：提供员工职位分布、性别比例、学生学历分布等统计报告
- **文件上传**：集成阿里云OSS实现文件上传功能
- **会话管理**：支持Cookie和Session的管理

## 技术栈

- Spring Boot
- MyBatis
- MySQL
- RESTful API
- JWT（用于身份验证）
- Aliyun OSS（用于文件存储）
- Spring MVC
- Spring Security（基础权限控制）

## 目录结构

```
src/main/java
├── com/itheima
│   ├── TliasWebManagementApplication.java       // Spring Boot启动类
│   ├── config                                   // 配置类
│   ├── controller                               // 控制器层（API接口）
│   ├── exception                                // 异常处理
│   ├── filter                                   // 过滤器
│   ├── interceptor                              // 拦截器
│   ├── mapper                                   // MyBatis Mapper接口
│   ├── pojo                                     // 实体类和通用返回结果
│   ├── service                                  // 业务接口
│   ├── service/impl                             // 业务实现类
│   └── utils                                    // 工具类（JWT、OSS等）
```

## 快速开始

1. 克隆项目到本地
2. 创建并配置MySQL数据库
3. 修改`application.yml`中的数据库连接信息
4. 执行SQL脚本创建表结构
5. 启动Spring Boot应用

## 使用示例

### 登录接口

```http
POST /login
Content-Type: application/json

{
  "username": "admin",
  "password": "123456"
}
```

### 获取员工列表

```http
GET /emps
Authorization: Bearer <token>
```

### 创建新班级

```http
POST /clazzs
Content-Type: application/json
Authorization: Bearer <token>

{
  "name": "Java开发班",
  "room": "A101",
  "beginDate": "2023-09-01",
  "endDate": "2024-06-30"
}
```

## 接口文档

完整的API文档请参考项目中的控制器类，每个接口都有详细的注释说明。

## 贡献指南

欢迎贡献代码！请遵循以下步骤：

1. Fork项目
2. 创建新分支
3. 提交代码更改
4. 创建Pull Request

## 许可证

本项目采用MIT许可证。详情请参阅LICENSE文件。