# 露营地营位预约与物资租赁管理系统

**项目编号** `043`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 043，露营地营位预约与物资租赁管理系统」。具体材料以回复为准。

## 项目简介

面向中小型露营地运营方，管理营地区域、营位日历、客户预约、同行人员、装备租赁、入住交接、安全巡查、退营验收和线下结算。系统覆盖一次露营服务的完整过程，不接入在线支付、智能门锁和气象物联网设备。

#### 适用角色

- **游客/预订人**　查询营位、提交预约、维护同行人、选择租赁物资和评价服务。
- **前台人员**　确认预约、办理入住退营、登记收款退款和押金。
- **运营经理**　维护营地资源、价格规则、巡检任务、异常审批和经营统计。
- **系统管理员**　管理账号、角色、菜单、字典、公告和日志。

#### 核心功能

**营地门户与查询**

展示营地介绍、区域地图图片、服务设施、入住须知和安全规则。按日期、营位类型、人数、可用状态、是否可用电等条件查询。营位详情展示容量、面积、配套、相邻环境、图片和可订日历。

**营区与营位管理**

维护营区、营位编号、类型、标准容量、最大容量、基础价格和状态。营位状态包括可预订、已预留、已入住、待清洁、维修中和停用。

**预约管理**

预订人选择营位和入住/退营日期，填写人数、车辆和联系方式。系统检查日期重叠、营位容量和停用时段，生成预约编号。支持确认、拒绝、改期、取消、到店和爽约状态，保留变更记录。

**租赁物资管理**

维护帐篷、天幕、桌椅、照明、炊具等物资及规格、库存、押金和租金。预约可添加物资需求，系统校验租用日期内可用数量。根据当日入住生成备货清单，记录发放数量、序列号和物品状态。

前台核验预约，登记实际人数、营位、押金和安全须知确认。

**巡检与异常管理**

巡检人员记录结果、问题级别、图片、整改责任人和期限。对恶劣天气提醒、噪声投诉、设备故障等运营事件单独登记。

**评价与黑名单**

退营完成后可对环境、卫生、设施和服务进行评价。对严重违规、恶意损坏或多次爽约客户建立受限记录。黑名单新增与解除需经理审批并记录原因。

**系统管理**

提供用户、角色、菜单、数据字典、公告、日志和参数管理。仓库人员仅操作物资，前台仅处理预约和入住，权限相互隔离。

**数据统计需求**

首页展示今日入住、今日退营、营位利用率、待备货、待整改和当月收入。图表包括营位预订趋势、类型利用率、物资租赁排行、收入构成、取消原因和评分分布。

#### 业务流程与规则

**关键业务流程与规则**

营位查询 → 预约申请 → 运营确认 → 物资备货 → 到店入住 → 巡查服务 → 退营验收 → 线下结算。同一营位在相交日期范围内不得存在多个有效预约。未完成物资归还和营位验收时，预约不得直接结算完成。

- **主流程**　营位查询→提交预约→确认登记→物资出库→入住核验→退营归还。

#### 系统设计

**技术与运行要求**

前后端分离，统一接口响应、分页、参数校验、异常和时间格式。营位、装备、损坏凭证等图片必须使用上传组件。所有列表分页。角色动态菜单。预订、发放、结算等操作写入日志。

#### 可演示的业务场景

**退营验收与结算**

自动汇总营位费、物资租金、超时费、损坏赔偿、押金退还和优惠。仅登记现金、微信、支付宝等线下收款结果，不接入支付接口。

**验收范围**

实现营位、预约、同行人、物资、入住、巡检、验收、结算和评价闭环。测试数据覆盖周末、工作日、节假日、取消、物资不足和损坏赔偿情形。不要求在线支付、智能门锁、地图导航和物联网设备采集。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/043/10.jpg)

### 功能要点

- 营地门户与查询

- 营区与营位管理

- 预约管理

- 同行人与车辆管理

- 租赁物资管理

- 入住与安全交接

- 巡检与异常管理

- 退营验收与结算

### 演示视频

原项目包含演示视频。联系时发送「领取项目 043」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
