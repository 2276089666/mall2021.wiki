1.# 可行性研究
* 经济可行性
* 法律可行性
* 操作可行性

2.# 需求分析

3.# 数据库设计
* 概要设计阶段：绘制数据库的E-R图，确认需求信息的正确性和完整性。
* 详细设计阶段：将E-R 图转换为多张表，进行逻辑设计，确认各表的主外键，并应用数据库设计的三大范式进行审核。
* [分库分表](https://swas.console.aliyun.com/?spm=5176.12818093.products-recent.dswas.33ce16d0BjmJO2#/server/73a7d6544db8476789298e7e7243fc1d/cn-beijing/dashboard)，为保证某些业务的高并发，可以使用适当的冗余字段，抛弃外键。
* 使用powerDesigner生成概念数据模型和物理数据模型。
* 生成sql脚本

4.# 技术选型和架构设计
* 编程语言java
* 某些不追求速度模块采用前后端分离，方便快速开发，其他的模块还是使用模板引擎不分离
* 对外接口模式RestFul
* [模块切分](https://github.com/2276089666/mall2021)
* [技术选型](https://spring.io/projects/spring-cloud-alibaba)
* 项目架构搭建
* [编写测试代码](https://github.com/2276089666/mall2021/blob/main/renren-fast/src/test/java/io/renren/DynamicDataSourceTest.java)

5.# 编码
* 编码规范[阿里巴巴开发手册](https://tool.lu/deck/gK/detail?slide=6)
* 遵循[7大原则，和23种设计模式](https://github.com/2276089666/design-mode/tree/master/src/main/java)
* 尽量面向抽象编程

6.# 测试
* 压力测试jmeter
* 接口测试postmen

7.# 运维
* 基于[docker容器化部署](https://github.com/2276089666/mall2021/blob/main/renren-fast/Dockerfile)
* 基于shell脚本部署