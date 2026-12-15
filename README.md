# 基于SpringBoot+Vue的在线点餐系统

**项目编号** `A-087`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-087，基于SpringBoot+Vue的在线点餐系统」。具体材料以回复为准。

## 项目简介

随着互联网技术的快速发展和餐饮行业的数字化转型，传统的线下点餐方式已难以满足现代消费者的需求。本系统旨在设计并实现一套基于 Spring Boot 和 Vue 的在线点餐系统，为用户提供便捷的在线浏览菜品、自定义口味、下单支付等功能，同时为餐厅管理员提供高效的后台管理工具，为后厨人员提供清晰的订单任务传达机制，从而提升餐厅的运营效率和顾客用餐体验。

实现用户在线浏览菜品、自定义口味、选购套餐、在线下单与支付的完整流程。

实现管理员对菜品、套餐、订单、用户、库存、餐台等信息的全面管理。

界面友好、操作简便，满足毕业设计的工作量要求。

#### 适用角色

- **普通用户**　注册登录、浏览菜品、下单支付、管理个人信息。
- **管理员**　后台管理菜品、订单、用户、库存、餐台等。
- **后厨人员**　登录系统、接收并处理用户下单任务。

#### 核心功能

- **用户注册**　用户填写用户名、密码、手机号、姓名、生日日期等信息完成注册。

**美食信息（菜品浏览）**

- **分类浏览**　用户可按菜品分类（热菜、凉菜、汤类、饮品、甜点等）筛选浏览菜品。
- **菜品详情查看**　点击菜品进入详情页，展示菜品大图、详细描述、价格、配料、口味选项等。

- **套餐列表展示**　展示餐厅推出的套餐组合（如双人套餐、家庭套餐等），包含图片、价格。

**在线下单与付款排号**

- **订单确认**　展示订单中的菜品明细、口味、数量、总价等信息，用户确认无误后提交订单。
- **在线支付（模拟）**　提供模拟支付功能（如余额支付），支付成功后生成订单。

**订单管理**

- **订单详情**　查看某一订单的详细信息：菜品名称、口味、数量、金额、下单时间、订单状态。
- **订单状态跟踪**　显示订单当前状态：待支付 → 已支付 → 制作中 → 已完成 → 已取消。

- **数据统计面板**　展示今日订单数、今日营业额、菜品总数、用户总数等核心数据。

- **删除分类**　管理员可删除不需要的分类（若分类下有菜品则提示不可删除）。

**美食信息管理（菜品管理）**

- **菜品上下架**　管理员可控制菜品的上架/下架状态，下架菜品前台不展示。
- **库存数量管理**　管理员可查看和修改每个菜品的库存数量，库存不足时前台提示。

- **餐台列表**　展示所有餐台信息，包括餐台号、容纳人数、当前状态（空闲/占用）。

- **支付记录列表**　展示所有支付记录，包括订单号、支付金额、支付方式、支付时间、支付状态。

**用户管理**

- **用户列表**　展示所有注册用户信息，包括用户名、姓名、手机号、生日日期、注册时间。
- **查看用户详情**　管理员可查看某个用户的详细注册资料（姓名、手机号、生日日期等）。

- **系统公告管理**　管理员可发布、编辑、删除系统公告，公告内容展示在前台首页。

- **待制作订单列表**　实时展示用户已支付的待制作订单列表，按下单时间排序。

#### 业务流程与规则

**订单状态操作**

- **开始制作**　后厨人员确认开始制作某个订单，订单状态变更为"制作中"。
- **制作完成**　后厨人员完成制作后标记为"已完成"，通知前台/用户取餐。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/01.jpg)
[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/02.jpg)

[![演示视频 00:37](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/03.jpg)
[![演示视频 01:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/04.jpg)

[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-087/10.jpg)

图片来自项目原始截图、演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-087」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
