# Latest Updates<a name="EN-US_TOPIC_0000002503536782"></a>

- [2026-03-30]: Updated the overview of the BoostIDA project.


# Project Introduction<a name="EN-US_TOPIC_0000002535416437"></a>

**Overview**

In network security scenarios, intelligent data analysis is a compute-intensive workload. As 5G traffic analysis grows more complex and demands powerful processing solutions, Kunpeng is seeing rapid market growth in telecom carriers, public sectors, and public safety with the drive for technological self-reliance.
Kunpeng BoostKit for Intelligent Data Analytics (IDA) optimizes data processing by enhancing computational parallelism to leverage concurrent computing capabilities of Kunpeng processors. It supports hybrid deployment of Kunpeng servers and servers with other architectures, while offering flexibility in server choices.

**Architecture**

<div align="center">
  <img src="figures/image-en.png" width="80%">
</div>
 
**Community Homepage**

[Kunpeng Community - Kunpeng BoostKit for IDA](https://www.hikunpeng.com/document/detail/en/kunpengddk/overview/index.html)

# Feature Description<a name="EN-US_TOPIC_0000002535536613"></a>

<a name="table19342832113412"></a>
<table><thead align="left"><tr id="row23424320348"><th class="cellrowborder" valign="top" width="12.861286128612862%" id="mcps1.2.4.1.1"><p id="p103431532193412"><a name="p103431532193412"></a><a name="p103431532193412"></a>Category</p>
</th>
<th class="cellrowborder" valign="top" width="16.89168916891689%" id="mcps1.2.4.1.2"><p id="p8494111359"><a name="p8494111359"></a><a name="p8494111359"></a>Feature Name</p>
</th>
<th class="cellrowborder" valign="top" width="70.24702470247026%" id="mcps1.2.4.1.3"><p id="p1049711113520"><a name="p1049711113520"></a><a name="p1049711113520"></a>Description</p>
</th>
</tr>
</thead>
<tbody><tr id="row8343133223416"><td class="cellrowborder" rowspan="4" valign="top" width="12.861286128612862%" headers="mcps1.2.4.1.1 "><p id="p10893123823617"><a name="p10893123823617"></a><a name="p10893123823617"></a><strong id="b1589315383368"><a name="b1589315383368"></a><a name="b1589315383368"></a>IDA</strong></p>
</td>
<td class="cellrowborder" valign="top" width="16.89168916891689%" headers="mcps1.2.4.1.2 "><p id="p849151111353"><a name="p849151111353"></a><a name="p849151111353"></a><a href="https://gitcode.com/boostkit/suricata/tree/suricata-7.0.8-dadk" target="_blank" rel="noopener noreferrer">Suricata</p>
</td>
<td class="cellrowborder" valign="top" width="70.24702470247026%" headers="mcps1.2.4.1.3 "><p id="p84991173516"><a name="p84991173516"></a><a name="p84991173516"></a>Suricata is a high-performance open-source Intrusion Detection and Prevention (IDP) engine developed by Open Information Security Foundation (OISF). It supports multi-threading and uses Hyperscan to optimize algorithms for efficient multi-pattern and single-pattern matching. Huawei optimizes Suricata for peak performance on the Kunpeng platform.</p>
</td>
</tr>
<tr id="row1834363210344"><td class="cellrowborder" valign="top" headers="mcps1.2.4.1.1 "><p id="p949811183519"><a name="p949811183519"></a><a name="p949811183519"></a><a href="https://gitcode.com/boostkit/hyperscan" target="_blank" rel="noopener noreferrer">Hyperscan</a></p>
</td>
<td class="cellrowborder" valign="top" headers="mcps1.2.4.1.2 "><p id="p164941113356"><a name="p164941113356"></a><a name="p164941113356"></a>Hyperscan is a high-performance open-source regular expression matching library developed by Intel. It is optimized using x86 vector instructions. Huawei has adapted and optimized Hyperscan for the Arm instruction set on the Kunpeng platform and innovated algorithms (for example, a hybrid model with a short-rule bypass) to address the weaknesses of rulesets used in actual data distribution services.</p>
</td>
</tr>
<tr id="row4343232173416"><td class="cellrowborder" valign="top" headers="mcps1.2.4.1.1 "><p id="p1149181163514"><a name="p1149181163514"></a><a name="p1149181163514"></a>KDADK-MMPM (to be open-sourced)</a></p>
</td>
<td class="cellrowborder" valign="top" headers="mcps1.2.4.1.2 "><p id="p34915113359"><a name="p34915113359"></a><a name="p34915113359"></a>Kunpeng Data Analytics Development Kit (KDADK) is a high-performance data analysis development kit developed by Huawei. Million-rule Multi-Pattern Matcher (MMPM) is integrated into KDADK and can effectively process matching based on tens of millions of rules.</p>
</td>
</tr>

<tr id="row4343232173416"><td class="cellrowborder" valign="top" headers="mcps1.2.4.1.1 "><p id="p1149181163514"><a name="p1149181163514"></a><a name="p1149181163514"></a><a href="https://gitcode.com/boostkit/KDADK-TOOLS" target="_blank" rel="noopener noreferrer">KDADK-APPID</a></p>
</td>
<td class="cellrowborder" valign="top" headers="mcps1.2.4.1.2 "><p id="p34915113359"><a name="p34915113359"></a><a name="p34915113359"></a>KDADK-APPID is the network flow classification library of Kunpeng BoostKit for IDA. It includes flow aggregation, protocol detection, feature calculation, an AI engine, and a training tool package. It is optimized for Kunpeng features and can analyze both plaintext and encrypted traffic in real time. This addresses the limitations of conventional rule-based data distribution solutions that cannot analyze encrypted traffic, providing an end-to-end reference solution for the industry's common challenges. KDADK-TOOLS is a demo implemented based on the APIs of the network flow classification library. It provides examples of using feature extraction and inference APIs, and tools for traffic collection, feature filtering, model training, and adaptive labeling.</p>
</td>
</tr>

</tbody>
</table>


# About the Community<a name="EN-US_TOPIC_0000002535416581"></a>

This part provides the introduction and guidance to the public modules, such as the community governance architecture, SIG operations regulations, contribution, email subscription, and social media contact information.

# Contributions, Suggestions, and Discussions<a name="EN-US_TOPIC_0000002503696628"></a>

We welcome your contributions to the community. If you have any questions/suggestions or want to provide feedback on feature requirements and bug reports, you can submit issues. For details, see the [contribution guideline](https://gitcode.com/boostkit/community/blob/master/docs/contributor/contributing.md). You are also welcome to share insights in the [Discussions](https://gitcode.com/boostkit/boostida/discussions). Thank you for your support.

# License<a name="EN-US_TOPIC_0000002535536615"></a>

The documents of this project are licensed under CC-BY 4.0. For details, see [LICENSE](LICENSE).
