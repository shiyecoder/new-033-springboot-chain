# 基于SpringBoot+Vue的干洗连锁收衣取衣与洗涤追溯系统

**项目编号** `NEW-033`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-033，基于SpringBoot+Vue的干洗连锁收衣取衣与洗涤追溯系统」。具体材料以回复为准。

## 项目简介

每件衣物一码到底：收衣拍照记瑕疵、工序节点扫码流转、洗后质检、取衣核销，客户可查每件衣服当前在哪个环节，出问题有据可依。

干洗店收了衣服容易丢、容易串，客户来取时找不到。衣物洗坏了责任难定，因为收衣时的瑕疵没有记录，全靠口头说。

#### 适用角色

- **客户**　下单、查看衣物进度、取衣。
- **门店店员**　收衣、打码、取衣核销。

#### 核心功能

- **价格计算**　按品类与工艺自动计价。

**取衣与赔付**

- **取衣核销**　凭码取衣，超期提醒。
- **客户查询**　小程序查每件状态。

#### 业务流程与规则

**核心业务流程**

客户到店或线上下单，店员收衣并逐件拍照记录瑕疵。每件衣物生成唯一码并绑定订单。分拣按材质与颜色分批次，扫码入洗。洗涤、烘干、熨烫各节点扫码流转。质检合格后入库待取，不合格返洗。客户取衣核销，异常件进入赔付流程。

- **扫码流转**　每个节点扫码记录。

**关键业务规则**

衣物码全局唯一，不可重复使用。质检不合格的衣物不可进入待取状态。赔付金额不超过衣物声明价值的 80%。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **洗涤订单**　相关记录包括订单号、客户、门店、衣物件数、金额、取衣码、已收衣、洗涤中、待取、已取、异常。
- **衣物**　相关记录包括订单、衣物码、品类、颜色、收衣时瑕疵、收衣照片、待洗、洗涤、烘干、熨烫、质检、待取、已取。
- **工序流转**　相关记录包括衣物、工序、操作人、时间。
- **质检记录**　相关记录包括衣物、合格、返洗、损坏、问题说明、照片、质检时间。
- **赔付记录**　相关记录包括衣物、洗坏、丢失、染色、赔付金额、待审、已赔、拒绝。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用洗涤订单、衣物、工序流转定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-033/10.jpg)

### 功能要点

- 收衣

- 洗涤流转

- 取衣与赔付

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-033」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
