# 基于SpringBoot+Vue的智慧医院门诊预约挂号系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向智慧医院门诊场景的在线预约挂号与诊疗服务平台，针对传统线下窗口排队耗时、患者分不清对应科室、号源余量更新滞后以及候诊与缴费环节割裂等痛点，将科室导诊、智能导医、医生排班选号、就诊卡充值扣费、医生叫号接诊与电子病历开方整合于统一系统，构建“导诊选医—预约挂号—候诊叫号—开方缴费—评价归档”的完整门诊服务闭环。

系统采用 SpringBoot + Vue3 前后端分离架构，结合 JWT 实现无状态鉴权与普通患者、出诊医生、系统管理员三端权限隔离；内置排班号源余量校验、就诊卡余额支付与交易流水记录、候诊就诊状态流转及处方费用核算等核心业务规则，配合 ECharts 数据看板实现全院运营监测，适合作为毕业设计、课程设计与医疗信息化开发参考。

## 主要功能模块

- **统一认证与角色分流**：支持普通患者、出诊医生与系统管理员三类角色登录，基于 JWT 令牌校验实现路由守卫与端侧工作台隔离
- **科室导诊与医生检索**：支持按医院科室层级浏览门诊分类，检索医生简介、职称专长与出诊排班余量并进入详情页选号
- **智能导医推荐**：基于症状知识库匹配患者描述的不适症状，智能分析并推荐对应就诊科室与候选专家以降低挂错号概率
- **号源预约与就诊卡结算**：支持维护就诊人档案与就诊卡在线充值，完成挂号下单自动扣减余额与号源并生成卡交易明细
- **我的挂号与候诊跟踪**：实时展示个人挂号订单状态与候诊进度，支持查看已生成的电子病历详情、处方明细与在线缴处方费
- **医生叫号与病历开方**：出诊医生可在工作台推进当日候诊叫号队列状态，录入患者主诉诊断、生成电子病历并开具处方清单
- **医生排班与评价互动**：医生可维护个人出诊时段与号源配额，患者就诊后可提交医生服务评分与评价并支持医生回复互动
- **院务资源与排班管理**：管理员可对全院科室树、医生档案、患者档案、用户账号启停及全院多维度排班号源进行集中维护
- **运营看板与资讯审核**：通过 ECharts 看板可视化呈现预约量、就诊率与评价概况，并支持健康资讯、轮播海报及评价审核

## 技术架构

- **后端**：Spring Boot 2.7.18 + MyBatis-Plus + JWT + Hutool + Lombok
- **前端**：Vue 3.4 + Vue Router + Pinia + Element Plus + Vite 5 + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E6%82%A3%E8%80%85%E9%A6%96%E9%A1%B5.png" alt="患者首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E7%A7%91%E5%AE%A4%E5%AF%BC%E8%AF%8A.png" alt="科室导诊" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E6%99%BA%E8%83%BD%E5%AF%BC%E5%8C%BB.png" alt="智能导医" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E5%8C%BB%E7%94%9F%E8%AF%A6%E6%83%85%E9%A2%84%E7%BA%A6.png" alt="医生详情预约" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E6%88%91%E7%9A%84%E6%8C%82%E5%8F%B7%E8%AE%A2%E5%8D%95.png" alt="我的挂号订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E5%8C%BB%E7%94%9F%E5%8F%AB%E5%8F%B7%E5%B7%A5%E4%BD%9C%E5%8F%B0.png" alt="医生叫号工作台" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E7%AE%A1%E7%90%86%E5%90%8E%E5%8F%B0%E6%95%B0%E6%8D%AE%E7%9C%8B%E6%9D%BF.png" alt="管理后台数据看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/hospitalregistration/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
