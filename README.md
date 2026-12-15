# 基于SpringBoot+Vue的贝壳房屋租赁系统

**项目编号** `A-198`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-198，基于SpringBoot+Vue的贝壳房屋租赁系统」。具体材料以回复为准。

## 项目简介

基于 SpringBoot + Vue3 + MySQL 的房屋租赁管理平台，通过数字化手段整合房源信息、优化租赁流程，为房东、租客和平台管理方提供高效、透明、便捷的租赁服务。

为管理员提供房源、用户、预约、菜单、角色、Announcement等后台管理能力，保证基础数据可维护、业务记录可追溯。

后端由 HouseController、HouseTypeController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　平台后台管理者，负责用户管理、房源审核、系统配置、数据统计等。
- **工作人员**　负责房源信息验证、维修工单处理、日常运营支持。
- **房东**　房屋所有者，发布房源、管理合同、处理报修。
- **租客（客户）**　浏览房源、预约看房、签订合同、提交报修。

#### 核心功能

**注册与登录**

租客和房东可自主注册账号（用户名、手机号、密码、角色选择）。管理员和工作人员账号由管理员后台创建。

- **租客**　查看我的收藏、我的预约、我的合同、我的报修记录。

查看所有用户列表，支持按角色、状态筛选。

- **填写房源信息**　标题、所在区域、详细地址、房屋类型（整租/合租）、户型（几室几厅）、面积、租金（月租）、付款方式（押一付三等）、配套设施（多选：空调/洗衣机/WiFi/热水器等）、房源描述。

**房源审核（工作人员/管理员）**

审核通过 / 审核驳回（填写驳回原因）。审核通过后房源状态变为"已上架"，对租客可见。

- **支持多条件筛选**　区域、房屋类型、户型、租金范围、配套设施。

查看自己发布的所有房源及状态（待审核/已上架/已下架/已出租/审核驳回）。

**租客预约**

在房源详情页提交预约申请（选择预约日期、时间段、联系方式、备注）。查看我的预约列表及状态（待确认/已确认/已完成/已取消）。

**合同签订**

- 看房完成后，房东可向租客发起合同。
- **合同信息**　关联房源、租客信息、房东信息、租赁起止日期、月租金、押金金额、付款方式、特殊约定。
- 双方签署后合同生效，房源状态自动变为"已出租"。

- **合同状态**　待租客确认/生效中/已到期/已终止。

**合同到期提醒**

合同到期前 7 天自动提醒房东和租客（系统消息通知）。到期后合同状态自动变为"已到期"，房源状态恢复"已上架"。

**租金账单**

- 合同生效后，系统按月自动生成租金账单。
- **账单信息**　关联合同、账单月份、应付金额、应付日期、支付状态。

**租金支付（模拟）**

租客点击支付，模拟完成付款（记录支付时间）。超过应付日期未支付自动标记为"已逾期"。

- **选择关联的已租房源，填写报修信息**　报修类型（水电/家具/门窗/其他）、问题描述、上传故障图片。

**报修处理**

- 工作人员查看分配给自己的报修工单。
- **报修流程**　租客提交 → 房东确认 → 分配工作人员 → 处理中 → 处理完成。

**留言功能**

租客可对已租住/已看过的房源发表评价和留言。房源详情页展示该房源的评价列表。

- **房源总数（按状态分类统计**　已上架/已出租/待审核）。

管理首页轮播图（上传图片、设置链接、排序、启用/禁用）。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/01.jpg)
[![演示视频 00:15](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/02.jpg)

[![演示视频 00:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/03.jpg)
[![演示视频 01:12](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-198/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-198」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
