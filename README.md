<p><h1 align="center">70.在线考试管理系统</h1></p>

###  获取完整源码和sql数据库文件（完全免费）: 微信: littlepinia88 qq：1104515926
###  所有项目以及源代码本人均调试运行无问题 可支持远程安装部署调试、定制修改、代码讲解

## 项目介绍

基于jsp+servlet的在线考试管理系统：前端jsp、jquery、bootstrap，后端 servlet、jdbc，集成在线答题、查看错题、管理员发布试卷和试题等功能于一体的系统。

### 访问与账号

- 访问地址：http://localhost:8080/
- 管理员：admin 123456
- 学生：student 123456

### 技术实现

- 前端：Bootstrap / JSP
- 后端：Servlet + JDBC
- 数据访问：JDBC
- 项目类型：JSP / Servlet Web 应用

### 核心代码模块

- 核心类：FunServlet、PaperServlet、RoleServlet、StudentpaperServlet、SubjectServlet、UserServlet、FunDao、IFunDao、IPaperDao、IRoleDao、IStudentpaperDao、ISubjectDao
- 页面文件：index.jsp、login.jsp、add.jsp、edit.jsp、list.jsp、subjects.jsp、paper.jsp、studenterror.jsp、studentpaper.jsp

### 主要功能

#### 学生

- 在线答题：从试题列表中选择一套试题，点击开始答题，进入在线答题环节，开始答题后，右上角回显示答题倒计数和答题进度，每次答完一题会实时更新，确认答完题，点击最下方的交卷
- 查看错题：交卷后可以查看自己哪些题目做错了，错题会用红色进行标记，并绿色进行标注正确答案，便于学生复习错题

#### 管理员

- 题目管理：题目的增删改查，关键词搜索，题干加选项，标准答案选项，试题状态为锁定状态则为不可用
- 试卷管理：试卷的增删改查，关键词搜索，填入试卷名称和数量
- 系统功能管理：菜单列表查询，子功能编辑
- 用户管理：用户信息的增改查，关键词搜索
- 角色管理：角色信息的增改查，权限分配

## 环境

- <b>IntelliJ IDEA 2021.3</b>

- <b>Mysql 5.7.26</b>

- <b>Tomcat 7.0.73</b>

- <b>JDK 1.8</b>

## 运行截图
![](screenshot/1.png)

![](screenshot/2.png)

![](screenshot/3.png)

![](screenshot/4.png)

![](screenshot/5.png)

![](screenshot/6.png)

![](screenshot/7.png)

![](screenshot/8.png)

![](screenshot/9.png)