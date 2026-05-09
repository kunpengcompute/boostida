# 最新消息<a name="ZH-CN_TOPIC_0000002503536782"></a>

- \[2026.03.30\]：更新BoostIDA项目全景介绍。


# 项目介绍<a name="ZH-CN_TOPIC_0000002535416437"></a>

**概述**

网络安全智能数据分析领域是典型的计算密集型场景，随着对5G流量解析还原的算力需求增长以及国产化政策落地，在运营商、泛政府、安平等领域，鲲鹏可参与空间增长迅猛。
鲲鹏BoostKit智能数据分析使能套件（以下简称鲲鹏BoostKit智能数据分析）优化数据处理流程，提升计算并行度，充分发挥鲲鹏系列处理器的并发能力，给客户提供更高的数据分析业务性能，支持鲲鹏服务器与业界其他架构服务器混合部署，保护客户已有投资，不捆绑客户的服务器架构选择。

**架构图**

<div align="center">
  <img src="figures/image.png" width="80%">
</div>
 
**社区主页**

[鲲鹏社区-鲲鹏BoostKit智能数据分析场景](https://www.hikunpeng.com/document/detail/zh/kunpengddk/overview/index.html)

# 特性介绍<a name="ZH-CN_TOPIC_0000002535536613"></a>

<a name="table19342832113412"></a>
<table><thead align="left"><tr id="row23424320348"><th class="cellrowborder" valign="top" width="12.861286128612862%" id="mcps1.2.4.1.1"><p id="p103431532193412"><a name="p103431532193412"></a><a name="p103431532193412"></a>特性大类</p>
</th>
<th class="cellrowborder" valign="top" width="16.89168916891689%" id="mcps1.2.4.1.2"><p id="p8494111359"><a name="p8494111359"></a><a name="p8494111359"></a>特性名称</p>
</th>
<th class="cellrowborder" valign="top" width="70.24702470247026%" id="mcps1.2.4.1.3"><p id="p1049711113520"><a name="p1049711113520"></a><a name="p1049711113520"></a>特性介绍</p>
</th>
</tr>
</thead>
<tbody><tr id="row8343133223416"><td class="cellrowborder" rowspan="4" valign="top" width="12.861286128612862%" headers="mcps1.2.4.1.1 "><p id="p10893123823617"><a name="p10893123823617"></a><a name="p10893123823617"></a><strong id="b1589315383368"><a name="b1589315383368"></a><a name="b1589315383368"></a>智能数据分析</strong></p>
</td>
<td class="cellrowborder" valign="top" width="16.89168916891689%" headers="mcps1.2.4.1.2 "><p id="p849151111353"><a name="p849151111353"></a><a name="p849151111353"></a><a href="https://gitcode.com/boostkit/suricata/tree/suricata-7.0.8-dadk" target="_blank" rel="noopener noreferrer">Suricata</p>
</td>
<td class="cellrowborder" valign="top" width="70.24702470247026%" headers="mcps1.2.4.1.3 "><p id="p84991173516"><a name="p84991173516"></a><a name="p84991173516"></a>Suricata是OISF（Open Information Security Foundation）开发的高性能开源IDP（Intrusion Detection & Prevention），支持多线程，针对多模式字符串规则和单字符串规则匹配采用Hyperscan进行算法优化。华为提供Suricata在鲲鹏平台的最优适配。</p>
</td>
</tr>
<tr id="row1834363210344"><td class="cellrowborder" valign="top" headers="mcps1.2.4.1.1 "><p id="p949811183519"><a name="p949811183519"></a><a name="p949811183519"></a><a href="https://gitcode.com/boostkit/hyperscan" target="_blank" rel="noopener noreferrer">Hyperscan</a></p>
</td>
<td class="cellrowborder" valign="top" headers="mcps1.2.4.1.2 "><p id="p164941113356"><a name="p164941113356"></a><a name="p164941113356"></a>Hyperscan是Intel开发并开源的高性能正则表达式匹配库，利用x86向量指令做了极致优化。华为基于鲲鹏平台做了arm指令集适配和优化，并针对实际数据分流业务规则集的弱点做了算法革新（例如短规则旁路混合模型）。</p>
</td>
</tr>
<tr id="row4343232173416"><td class="cellrowborder" valign="top" headers="mcps1.2.4.1.1 "><p id="p1149181163514"><a name="p1149181163514"></a><a name="p1149181163514"></a>KDADK-MMPM（待开源）</a></p>
</td>
<td class="cellrowborder" valign="top" headers="mcps1.2.4.1.2 "><p id="p34915113359"><a name="p34915113359"></a><a name="p34915113359"></a>KDADK（ Kunpeng Data Analytics Development Kit ）是华为开发的高性能数据分析开发套件，MMPM（ Million-rule Multi-Pattern Matcher ）是其中的超大规模规则匹配库，可有效处理千万数量级的规则匹配。</p>
</td>
</tr>

<tr id="row4343232173416"><td class="cellrowborder" valign="top" headers="mcps1.2.4.1.1 "><p id="p1149181163514"><a name="p1149181163514"></a><a name="p1149181163514"></a><a href="https://gitcode.com/boostkit/KDADK-TOOLS" target="_blank" rel="noopener noreferrer">KDADK-APPID</a></p>
</td>
<td class="cellrowborder" valign="top" headers="mcps1.2.4.1.2 "><p id="p34915113359"><a name="p34915113359"></a><a name="p34915113359"></a>KDADK-APPID是鲲鹏数据分析开发套件的网络加密流量分类库，包含流汇聚、协议检测、特征计算、AI引擎和训练工具包，针对鲲鹏特性进行极致亲和优化，在具备对明文流量分析能力的同时，亦能对加密流量进行实时分析，弥补传统基于规则检测的DPI方案无法分析加密流量的短板，为解决业界普遍难题提供端到端参考方案。 KDADK-TOOLS是基于网络流分类库接口实现的demo示例，提供了特征提取及推理相关接口的使用示例；同时提供了一些工具用于流量采集、特征过滤、模型训练及自适应打标签。</p>
</td>
</tr>

</tbody>
</table>


# 关于社区<a name="ZH-CN_TOPIC_0000002535416581"></a>

提供社区治理架构、SIG组织运作章程、参与贡献、邮件订阅、社媒联系方式等公共模块内容简介和指引。

# 贡献、建议与交流<a name="ZH-CN_TOPIC_0000002503696628"></a>

欢迎大家为社区做贡献，如果使用过程中有任何问题/建议，或者需要反馈特性需求和bug报告，可以提交Issues联系我们，具体贡献方法可参考[这里](https://gitcode.com/boostkit/community/blob/master/docs/contributor/contributing.md)。同时也欢迎大家在[讨论专区](https://gitcode.com/boostkit/boostida/discussions)展开讨论交流。感谢您的支持。

# LICENSE<a name="ZH-CN_TOPIC_0000002535536615"></a>

本项目的文档适用CC-BY 4.0许可证，具体请参见[LICENSE](LICENSE)文件。

