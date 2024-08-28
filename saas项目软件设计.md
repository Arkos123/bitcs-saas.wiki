## 技术选型

- 前端：Vue.js + Vite
- 后端：Node.js + Express
- 主要开发语言：javascript
- 数据库：MongoDB

## 开发、运行环境

- 系统：windows11
- 开发工具：vscode

## 项目启动方式：

1. 安装npm、node.js
2. 启动服务器：

- 进入控制台，cd到server文件夹下；
- 运行 npm install，安装依赖；
- 运行 DEBUG=server:\* npm start，启动服务器。

3. 启动客户端app：

- 进入控制台，cd到client文件夹下；
- 运行 npm install，安装依赖；
- 运行npm run dev，运行项目；
- 在浏览器输入 [http://127.0.0.1:5173/](http://127.0.0.1:5173/) ，启动客户端应用。

## 项目开发进度：

- 第一次迭代
  - [x] 需求1-租户管理：前后端开发 by 黄朋悦
  - [x] 需求2-人员与组织管理 by 蒋政
  - [x] 需求3-项目管理 by 席瑞星
  - [x] 需求4-人员分配 by林宇星
  - [x] 需求5-工时登记 by曾语欣
  - [x] 需求6-登录与权限控制 by王嘉兴
    - [x] 公司登录
    - [x] 人员登录
- 第二次迭代
  - [x] 已完成

## 整体架构
整体架构使用CS模型。前端包括UI、逻辑处理；后端包括逻辑处理以及和数据库交互。
### 客户端架构
```mermaid
graph TD
  App[App 总模块] --> LoginPage[登录页]
  App --> RegisterPage[注册页]
  App --> UserPage[用户导航页]
  App --> NotFound[NotFound页]

  
  subgraph UserPage 导航页
UserPage
subgraph Tenant视图
    UserPage --> AllTenantInfo[所有租户信息页]
    UserPage --> ProfilePage[当前租户信息页]
  UserPage --> StaffPage[组织管理页]
  UserPage --> ProjectPage[项目管理页]
  UserPage --> AssignmentPage[人员分配页]
subgraph 组织管理
  StaffPage --> 部门1[部门节点1]
  StaffPage --> 部门2[...]
  部门1 --> 领导[领导节点]
  部门1 --> 子部门1[子部门节点1]
  部门1 --> 子部门3[...]
  子部门1 --> 员工1[员工1节点]
  子部门1 --> 员工3[...]
  end

subgraph 客户项目管理
  ProjectPage[ProjectPage 项目管理] --> 客户1[客户节点1]
  ProjectPage--> 客户3[...]
  客户1 --> 经理1[客户经理节点]
  客户1 --> 合同1[合同节点1]
  客户1 --> 合同3[...]
  合同1 --> 销售人员[销售人员节点]
  合同1 --> 项目1[项目1节点]
  合同1 --> 项目3[...]
  项目1 --> 项目经理[项目经理节点]
  项目1 --> 成员1[成员节点1]
  项目1 --> 成员3[...]
  end

subgraph 人员分配
  AssignmentPage --> 表格[人员分配表格]
  表格 --> 人员1[人员1分配信息]
  表格 --> 人员2[人员2分配信息]
  表格--> 人员3[...]
  end


end

subgraph Staff视图

UserPage --> WorkHourPage[员工工时登记页]
subgraph 工时记录
  WorkHourPage --> 项目表[项目表]
  项目表 --> 单个项目节点[单个项目节点（查看、填报工时）]
  end
  end

  end
```
### 服务器架构
```mermaid
graph TD
  App[app.js 总模块] --> tenantRouter[tenantRouter]
  App --> project[projectRouter]
  App --> struct[structRouter]
  App --> stuff[stuffRouter]
  App--> MongoDB[MongoDB]
  
```


## 类图
![项目类图](uploads/1a6f8dd5febf50c7f9ee0a4936628fd3/项目类图.png)

## 子系统1 - 租户管理系统

### 1\. 架构设计

#### 客户端架构：

```mermaid
graph TD
  App[App 总模块] --> LoginPage[LoginPage]
  App --> RegisterPage[RegisterPage]
  App --> UserPage[UserPage]
  App --> NotFound[NotFound]
  
  subgraph UserPage 子页
    UserPage --> AllTenantInfo[AllTenantInfo]
    UserPage --> ProfilePage[ProfilePage]
  end
```

#### 服务端架构：

```mermaid
graph TD
  App[app.js 总模块] --> tenantRouter[tenantRouter]
  App--> MongoDB[MongoDB]
  
```

### 2\. 模块划分

#### 客户端

1. App.vue：总模块，负责不同页面的路由切换
2. LoginPage：登录页面
   - 页面组成：登录表单，登录按钮，注册跳转按钮
   - 方法：
     - handleSubmit() 提交登录请求，成功后跳转UserPage
     - goToRegister() 点击注册后，跳转注册页
3. RegisterPage：注册页面
   - 页面组成：注册表单，注册按钮，返回按钮
   - 方法：
     - handleSubmit() 提交注册请求
     - validate() 验证注册表单
     - goBack() 返回登录页
4. UserPage：登录后进入的租户导航页面，含子页面。
   - 页面组成：左侧导航栏，右侧子页面显示
   - 方法：侦测页面链接改变，显示子页面
5. ProfilePage：租户资料页
   - 页面组成：租户基本信息表单，修改按钮，注销按钮
   - 方法：
     - mounted() 组件加载后获取租户信息表，填充显示；信息获取失败时（比如token失效），提示重新登录并跳转
     - validate() 验证修改信息表单
     - handleSubmit() 提交修改请求
     - handleDelete() 提交注销租户请求
6. AllTenantInfo：已注册租户信息
   - 页面组成：所有租户的基本信息表格
   - 方法：
     - mounted() 读取所有租户基本信息，并显示
     - fetchTenantData() 拉取所有租户数据

#### 服务端

1. app.js：总模块，负责连接数据库，请求路由
2. routes/tenant.js：管理租户相关请求的API处理

### 3\. API接口设计

1. 注册租户：POST tenant/register { name, password, address, phone }
2. 登录租户：POST tenant/login { name, password }
3. 获取本租户信息：GET tenant/tenant-data ()=\>\[{name, password, address, phone, struct, clients}\]
4. 修改本租户信息：PUT tenant/tenant-data { name, address, phone, contact, password }
5. 注销本租户：DELETE tenant/tenant-data
6. 获取所有租户信息（密码除外）：GET tenant/tenant-data-all ()=\>\[{name, address,...}\]

### 4\. 数据库设计（MongoDB）

#### 租户表（Terant）

| 字段名 | 数据类型 | 约束 | 说明 |
|-----|------|----|----|
| name | String | required, unique, max: 50 | 公司名称 |
| password | String | required, max, 50 | 租户密码 |
| address | String | max: 50 | 公司地址 |
| contact | String | max: 20 | 联系人 |
| phone | String | max: 11 min:11 | 联系电话 |
| stuct | \[type:'dept' | 'stuff', id, stuffs:\[Object\]\] |  |
| clients | Object |  | 公司客户/合同信息 |

---

## 子系统2：人员与组织管理

### 1\. 架构设计

#### 客户端架构：

```mermaid
graph TD
  StaffPage[StaffPage 组织管理页面] --> 部门1[部门节点1]
  StaffPage --> 部门2[部门节点2]
  StaffPage --> 部门3[...]
  部门1 --> 领导[领导节点]
  部门1 --> 子部门1[子部门节点1]
  部门1 --> 子部门2[子部门节点2]
  部门1 --> 子部门3[...]
  子部门1 --> 员工1[员工1节点]
  子部门1 --> 员工2[员工2节点]
  子部门1 --> 员工3[...]
  
```

#### 服务端架构：

```mermaid
graph TD
  App[app.js 总模块] --> struct[structRouter]
  App--> MongoDB[MongoDB]
  
```

### 2\. 模块划分

#### 客户端

1. StaffPage：组织管理页面
   - 页面组成：
     - 递归的树形架构显示：根节点是公司；节点是部门/人员，部门节点下可以有子部门或人员；
   - 方法：
     - mounted() 获取租户树形架构信息、所有员工信息
2. TreeItem：子节点模块，隶属于StaffPage或父节点
   - 功能和组成：
     - 点击部门节点收起/展开子节点
     - 每个部门节点可以添加新的子部门/人员。添加人员时可以注册新的人员信息
     - 每个子节点可以点击编辑/删除当前节点
   - 方法：
     - addChild(name, type='dept'|'stuff') 添加子节点
     - toggle() 展开/收起部门节点
     - handleAddSubmit() 提交注册新人员的表单
     - deleteCurItem() 从架构中删除人员/部门节点
     - editClicked() 编辑节点
     - handleEditSubmit() 处理节点编辑完成的提交

#### 服务端

1. app.js：总模块，负责连接数据库，请求路由
2. routes/struct.js：人员组织管理相关请求的API处理

### 3\. API接口设计

1. 获取组织、员工信息：GET struct/tenant-stuff ()=\>{struct:\[..\], stuffs:\[...\]}
2. 更新结构信息： PUT struct/tenant-stuff { struct }
3. 注册员工，返回员工信息：POST tenant/register-stuff { name, password, phone, position } =\> stuff

### 3\. 数据库设计（MongoDB）

#### 组织结构：

组织结构信息被一起存到了**租户表 Terant 中**

| 字段名 | 数据类型 | 约束 | 说明 |
|-----|------|----|----|
| （其他属性） | ... | ... | ... |
| stuct | \[子节点1, 子节点... \] | 无 | 公司架构信息（递归的部门员工数组） |

其中子节点（部门/员工）属性如下

| 字段名 | 类型 | 描述 | 约束 | 默认值 |
|-----|----|----|----|-----|
| type | String | 类型：部门或员工 | 必填，枚举值：\['dept', 'stuff'\] | 无 |
| id | ObjectId | 可选，员工id | 关联到 Stuff 表 | 无 |
| name | String | 可选，部门名称 | 最大长度 20 | 无 |
| stuffs | \[子节点1, 子节点... \] | 可选，子节点列表 | 默认值为空数组 | \[\] |

#### 员工表（Stuff）：

| 字段名 | 类型 | 描述 | 约束 | 默认值 |
|-----|----|----|----|-----|
| name | String | 姓名 | 必填, 最大长度 25 | 无 |
| password | String | 密码 | 必填, 最大长度 50 | 无 |
| gender | String | 性别 | 枚举: \['male', 'female', 'unknown'\], 默认值 'unknown' | 'unknown' |
| phone | String | 手机号码 | 最大长度 20 | 无 |
| position | String | 职位 | 可选 | '未指定' |
| tenant | ObjectId | 所属租户（公司） | 关联到租户表 | null |
| projects | { \[project_id\]: Object } | 参与的项目信息（项目id：项目信息） | 默认值 {} | {} |

# 子系统3：项目管理

### 1\. 架构设计

#### 客户端架构：

```mermaid
graph TD
  ProjectPage[ProjectPage 项目管理] --> 客户1[客户节点1]
  ProjectPage --> 客户2[客户节点2]
  ProjectPage--> 客户3[客户节点3]
  客户1 --> 经理1[客户经理节点]
  客户1 --> 合同1[合同节点1]
  客户1 --> 合同2[合同节点2]
  客户1 --> 合同3[...]
  合同1 --> 销售人员[销售人员节点]
  合同1 --> 项目1[项目1节点]
  合同1 --> 项目2[项目2节点]
  合同1 --> 项目3[...]
  项目1 --> 项目经理[项目经理节点]
  项目1 --> 成员1[成员节点1]
  项目1 --> 成员2[成员节点2]
  项目1 --> 成员3[...]
  
```

#### 服务端架构：

```mermaid
graph TD
  App[app.js 总模块] --> project[projectRouter]
  App--> MongoDB[MongoDB]
  
```

### 2\. 模块划分

#### 客户端

1. ProjectPage：客户/合同/项目管理
   - 页面组成：
     - 三层树形架构：客户、合同、项目
   - 方法：
     - mounted() 获取树形架构信息、项目信息
2. TreeItem：子节点模块，隶属于主页面或父节点
   - 功能和组成：
     - 节点代表客户/合同/项目/人员
     - 点击节点收起/展开子节点
     - 每个节点(人员节点除外）可以添加新的子节点。
     - 每个子节点可以点击编辑/删除当前节点；项目节点可以开始和结束
   - 方法：
     - addChild() 添加子节点（根据当前节点的类型判断添加内容）
     - toggle() 展开/收起节点
     - handleAddSubmit() 提交新节点的表单
       - 客户节点表单：{name, phone, accountManager}
       - 合同节点表单：{name, salesperson, status}
       - 项目节点表单：{name, manager, dateStart, dateEnd, status}
     - editClicked() 编辑节点
       - 客户节点表单：显示name, 编辑phone，accountManager，解除客户关系
       - 合同节点表单：编辑name, salesperson，显示status, 开始/结束合同，合同删除
       - 项目节点表单：编辑name, manager,dateStart, dateEnd，status，项目完成，项目删除
     - deleteCurItem() 从架构中删除节点
     - handleEditSubmit() 处理节点编辑完成的提交

#### 服务端

1. app.js：总模块，负责连接数据库，请求路由
2. routes/struct.js：人员组织管理相关请求的API处理

### 3\. API接口设计

1. 获取客户结构、项目信息：GET project/clients ()=\>{clients:\[..\], projects:\[...\]}
2. 更新客户结构信息： PUT project/clients { clients }
3. 注册项目，返回项目信息：POST project/register-project {name, manager, dateStart, dateEnd} =\> stuff
4. 修改项目：POST project/edit-project {name, manager, dateStart, dateEnd, status} =\> stuff

### 4\. 数据库设计（MongoDB）

#### 客户/合同/项目结构：

结构信息被一起存到了**租户表 Terant 中**

| 字段名 | 数据类型 | 约束 | 说明 |
|-----|------|----|----|
| （其他属性） | ... | ... | ... |
| clients | \[{客户1}, {客户2}... \] | 无 | 客户信息 |

其中 clients 字段中客户对象属性如下

| 字段名 | 类型 | 描述 | 约束 | 默认值 |
|-----|----|----|----|-----|
| name | String | 客户名称 | 必填，最大长度 20  | 无 |
| phone | String | 电话 | 最大长度 20 | 无 |
| accountManager | ObjectId | 客户经理id | 必填，关联到 Stuff 表 | 无 |
| contracts| \[{合同1}, {合同2}... \] | 合同列表 | 默认值为空数组 | \[\] |

其中 contracts 字段中合同对象属性如下

| 字段名 | 类型 | 描述 | 约束 | 默认值 |
|-----|----|----|----|-----|
| name | String | 合同名称 | 必填，最大长度 20  | 无 |
| salesperson| ObjectId | 销售人员id | 必填，关联到 Stuff 表 | 无 |
| status| String| 合同状态 | 必填，枚举值'on'或'off'| 'on' |
| projects| \[项目id1, 项目id2... \] | 项目id列表 | 默认值为空数组 | \[\] |

#### 项目表（Project）：
以下是 `ProjectSchema` 转换为数据库说明表格：

| 字段名称    | 类型                      | 描述             | 约束条件                |
|-----------|-------------------------|----------------|----------------------|
| name      | String                  | 项目名称          | 必填                   |
| manager   | ObjectId   | 项目经理          | 必填，引用 `Stuff` 表   |
| dateStart | Date                    | 开始日期          | 必填                   |
| dateEnd   | Date                    | 结束日期          | 必填                   |
| status    | String                  | 项目状态          | 必填，枚举值：`finished`，`normal`，`delayed` |


# 子系统4：人员分配

### 1\. 架构设计

#### 客户端架构：

```mermaid
graph TD
  AssignmentPage[AssignmentPage 人员分配页] --> 表格[人员分配表格]
  表格 --> 人员1[人员1分配信息]
  表格 --> 人员2[人员2分配信息]
  表格--> 人员3[...]
  
```

#### 服务端架构：

```mermaid
graph TD
  App[app.js 总模块] --> project[assignmentRouter]
  App--> MongoDB[MongoDB]
  
```

### 2\. 模块划分

#### 客户端

1. AssignmentPage：人员分配页
   - 页面组成：
     - 人员分配表格，每一行是一名员工的分配信息
     - 每一项展示当前员工的事件分配百分比
   - 方法：
     - mounted() 获取人员分配信息
2. TableItem：表格项，展示一个人员的时间分配
   - 功能和组成：
     - 展示该人员的时间分配比例信息
     - 旁边有编辑按钮，可以编辑该人员的时间分配
3. Model：编辑人员时间分配的表单模态框
   - 表单组成：
     - 包含项目列表
     - 每一项包含项目id菜单、投入百分比
     - 填写百分比后自动计算空闲时间
     - 提交表单按钮、取消按钮
   - 方法：
     - handleEdit() 提交对人员时间分配的表单。表单内容： {项目id：{ratio: Number} ... }

#### 服务端

1. app.js：总模块，负责连接数据库，请求路由
2. routes/project.js：人员组织管理相关请求的API处理

### 3\. API接口设计
1. 读取人员分配信息：GET struct/all-assignments ()=>[{员工文档（含分配信息）}]
2. 更新人员分配表单：PUT struct/assignment {stuffId, assignment:{项目id：{ratio: Number} ... }}

### 4\. 数据库设计（MongoDB）

#### 人员分配信息：

人员分配信息被一起存到了**员工表 Stuff 中**

| 字段名 | 数据类型 | 约束 | 说明 |
|-----|------|----|----|
| （其他属性） | ... | ... | ... |
| projects| {"项目id1":{ratio:Number..}..} | 无 | 时间分配信息 |

其中 projects 字段每个项目属性如下

| 字段名 | 类型 | 描述 |
|-----|----|----|
| ratio| Number| 投入占比| 
| workHours| Array | 工时记录信息| 

# 子系统5：工时登记

### 1\. 架构设计

#### 客户端架构：

```mermaid
graph TD
  App[APP总模块] --> 员工登录[员工登录页]
  App --> 员工导航页[员工导航页]
  员工导航页 --> 员工登记工时页[员工登记工时页]
  员工登记工时页 --> 项目表[项目表]
  项目表 --> 单个项目节点[单个项目节点（查看、填报工时）]

  
```

#### 服务端架构：

```mermaid
graph TD
  App[app.js 总模块] --> stuff[stuffRouter]
  App--> MongoDB[MongoDB]
  
```

### 2\. 模块划分

#### 客户端

1. StuffLogin：员工登录页
   - 页面组成：
     - 账户密码表单、登录按钮
   - 方法：
     - handleSubmit() 提交登录表单，跳转员工内部页面
2. StuffPage：员工导航页
   - 页面组成：
     - 左边tab按钮切换子页（改变hash路径）
3. WorkReporting：员工登记工时页
   - 页面组成：
     - 员工所属的项目列表，每一项是一个项目
     - 每个项目显示自己投入占比，旁边有编辑按钮，可以上报
   - 方法：
     - onMount() 获取员工的项目信息和工时记录
4. EditModel：工时登记模态框
   - 功能和组成：
     - 显示员工历史登记的工时列表
     - 员工可以点击添加新的工时记录
     - 员工可以修改工时，或删除错误填写的工时
     - 点击按钮提交修改结果，或取消修改
   - 方法：
     - handleEditSubmit() 提交工时编辑

#### 服务端

1. app.js：总模块，负责连接数据库，请求路由
2. routes/stuff.js：处理员工页面相关请求的API

### 3\. API接口设计

1. 员工登录：POST stuff/login { name, password } => {token}
2. 获取员工信息：GET stuff/stuff-data ()=\>\[{name,position, ...,projects}\]
3. 更新员工工时信息： PUT stuff/workhours { projectId, workHours:[...]}

### 4\. 数据库设计（MongoDB）

#### 员工工时信息：

工信息被一起存到了**人员表 Stuff 中**

| 字段名 | 数据类型 | 约束 | 说明 |
|-----|------|----|----|
| （其他属性） | ... | ... | ... |
| projects| {"项目id1":{ratio:Number..}..} | 无 | 时间分配信息 |

其中 projects 字段每个项目属性如下

| 字段名 | 类型 | 描述 |
|-----|----|----|
| ratio| Number| 投入占比| 
| workHours| Array | 工时记录信息| 

其中 workHours 字段中每个工时信息字段如下

| 字段名 | 类型 | 描述 | 约束 |
|-----|----|----|----|
| date | Date|工作日期| 必填 |
| hours| Number| 工作时长 | 必填 |
| notes| String| 备注信息 | 无| 

# 需求六：登录与权限控制
（此需求已在其他子模块中解决）