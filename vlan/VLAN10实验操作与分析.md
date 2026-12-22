# 基于端口划分 VLAN 的跨交换机通信实验

## 当前完成范围

本文依据课程图片整理，已完成拓扑规划、GNS3 EtherSwitch 配置命令、抓包流程、MAC 表推导及报告分析草稿。尚未在模拟器中运行，所有“预期结果”均为理论推导；实际 ping 输出、MAC 表截图和 pcapng 文件需要运行后补充，不能将本文当作实测记录。

默认平台：GNS3 + Cisco EtherSwitch（例如 c3725 的 slot 1 安装 NM-16ESW）+ 两台 VPCS + Wireshark。图片中的 ESW 名称、f1/x 接口与这一平台相符，但仅凭图片不能确定软件。

## 1. 实验目的

1. 将连接 PC 的交换机端口划入 VLAN 10。
2. 配置两台交换机之间的 802.1Q trunk，使 VLAN 10 跨交换机延伸。
3. 用 ping 触发 ARP 和 ICMP 通信，在 trunk 链路抓包观察 VLAN 标签。
4. 解释交换机的源 MAC 学习、广播泛洪、已知单播转发及动态表项老化。

## 2. 拓扑与地址

```text
PC-1 e0 ── f1/1 ESW1 f1/5 ══ trunk ══ f1/5 ESW2 f1/10 ── e0 PC-2
              access VLAN 10                      access VLAN 10
```

| 设备 | 接口/用途 | IP 或配置 | 图片中的 MAC |
|---|---|---|---|
| PC-1 | e0 | 192.168.1.10/24 | 00:50:79:66:68:00 |
| PC-2 | e0 | 192.168.1.20/24 | 00:50:79:66:68:01 |
| ESW1 | f1/1 连接 PC-1 | access VLAN 10 | 无需指定 |
| ESW1 | f1/5 连接 ESW2 | trunk，允许 VLAN 10，native VLAN 1 | 无需指定 |
| ESW2 | f1/10 连接 PC-2 | access VLAN 10 | 无需指定 |
| ESW2 | f1/5 连接 ESW1 | trunk，允许 VLAN 10，native VLAN 1 | 无需指定 |

两台 PC 同属 192.168.1.0/24 和 VLAN 10，可直接进行二层通信。本实验无需配置默认网关、三层 VLAN 接口或路由。

MAC 地址以 VPCS 的 `show ip` 实际输出为准。若与图片不同，后续 MAC 表及报文分析应同步替换，不能只改报告中的文字。

## 3. 搭建及配置

### 3.1 GNS3 拓扑

新建工程，添加两台 EtherSwitch 和两台 VPCS，并按上表连接。EtherSwitch 应使用 slot 1 的交换端口；该平台的 f0/0、f0/1 是路由端口，不适用于这里的 access/trunk 配置。若没有设备模板，需要先导入课程提供的 IOS 镜像，并在 slot 1 安装 NM-16ESW。[GNS3 官方说明](https://docs.gns3.com/docs/using-gns3/beginners/switching-and-gns3)

启动所有节点并打开控制台。第一次启动如出现初始配置对话，选择不进入配置向导，等待命令提示符。

### 3.2 ESW1

以下命令适用于新建实验节点，在控制台执行；同目录 `ESW1-GNS3.txt` 可用于复制粘贴。逐段执行并确认没有报错。

```text
enable
configure terminal
hostname ESW1
end
vlan database
vtp transparent
vlan 10 name VLAN10
exit
configure terminal
interface FastEthernet1/1
switchport mode access
switchport access vlan 10
spanning-tree portfast
no shutdown
exit
interface FastEthernet1/5
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan add 10
no shutdown
exit
end
write memory
```

### 3.3 ESW2

同目录 `ESW2-GNS3.txt` 为可复制命令。

```text
enable
configure terminal
hostname ESW2
end
vlan database
vtp transparent
vlan 10 name VLAN10
exit
configure terminal
interface FastEthernet1/10
switchport mode access
switchport access vlan 10
spanning-tree portfast
no shutdown
exit
interface FastEthernet1/5
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan add 10
no shutdown
exit
end
write memory
```

说明：`vtp transparent` 使 VLAN 在每台设备上本地创建。`allowed vlan add 10` 确保允许 VLAN 10，不表示 trunk 只允许 VLAN 10。两端 native VLAN 均设为 1，因此 VLAN 10 的普通数据帧在 trunk 上携带标签。旧 EtherSwitch 仅支持 802.1Q，不必加入可能不受支持的 `switchport trunk encapsulation dot1q`。[Cisco EtherSwitch 配置说明](https://www.cisco.com/en/US/docs/ios/lanswitch/configuration/guide/lsw_enet_switch_net.pdf)

PortFast 仅配置在直连 PC 的 access 口。交换机之间的 trunk 等待生成树进入转发状态。

### 3.4 两台 VPCS

PC-1：

```text
ip 192.168.1.10/24
show ip
save
```

PC-2：

```text
ip 192.168.1.20/24
show ip
save
```

记录两台 PC 实际 MAC 地址。上述 IP、查看及保存命令见 [GNS3 VPCS 文档](https://docs.gns3.com/docs/emulators/vpcs)。

### 3.5 配置检查

两台 EtherSwitch 均执行：

```text
show vlan-switch brief
show interfaces FastEthernet1/5 switchport
show spanning-tree vlan 10
show mac-address-table
show mac-address-table aging-time
```

应确认：VLAN 10 已创建且可用；ESW1 f1/1 和 ESW2 f1/10 属于 VLAN 10；两端 f1/5 工作在 trunk 模式、允许 VLAN 10、native VLAN 为 1；相关端口在 VLAN 10 中处于 forwarding 状态。

某些 IOS 版本的显示命令不同，可用 `?` 查询。Catalyst/Packet Tracer 常用 `show vlan brief`、`show interfaces trunk`、`show mac address-table`；旧 EtherSwitch 则常用上面带连字符的命令。

## 4. 抓包与连通性测试

1. 等交换链路进入转发状态。在两台 VPCS 控制台分别执行 `clear arp`，清空之前的 ARP 缓存。该命令见 [VPCS 官方手册](https://github.com/GNS3/vpcs/blob/master/man/vpcs.1)。
2. 为观察从空表开始的学习过程，可在这两台专用实验交换机上执行 `clear mac-address-table dynamic`；若该 IOS 不支持此参数，用 `clear mac-address-table ?` 查询支持的形式。清理后立即抓包并发起测试，后台流量可能使表项重新出现。
3. 在 GNS3 中右键 **ESW1 f1/5—ESW2 f1/5** 的连线，选择 Start capture，使用 Wireshark 打开。先不设置捕获过滤器，以免漏掉带标签的报文。
4. 在 PC-1 执行：

   ```text
   ping 192.168.1.20
   show arp
   ```

5. 在 Wireshark 的“显示过滤器”输入：

   ```text
   vlan.id == 10 && (arp || icmp)
   ```

   `vlan.id` 是 VLAN ID 字段，见 [Wireshark 字段参考](https://www.wireshark.org/docs/dfref/v/vlan.html)。若没有显示报文，先清除过滤器或用 `arp || icmp` 检查是否抓错链路、VLAN 是否成为 native VLAN。

6. 展开 Ethernet II、802.1Q Virtual LAN，以及 ARP 或 IPv4/ICMP，记录关键字段。在两台交换机上立即查看 MAC 表，在两台 PC 上查看 ARP 表。
7. 停止抓包，保存为 `VLAN10-trunk.pcapng`。再次 ping 可观察已有 ARP 缓存时主要出现 ICMP 通信。

预期 ping 能收到回复。第一次测试可能受 ARP 解析或生成树收敛影响；不能预先填写具体时延、TTL、丢包率或“全部成功”。

## 5. 预期报文及其含义

以下按图片 MAC 地址推导，假设开始时 PC-1 未缓存 PC-2 的 MAC。实际可能包含额外 ARP、控制报文或重复请求，不应把总包数固定为 4。

| 阶段 | trunk 上 Ethernet 源 MAC | trunk 上 Ethernet 目的 MAC | 关键协议字段 | VLAN ID |
|---|---|---|---|---|
| ARP 请求 | 00:50:79:66:68:00 | ff:ff:ff:ff:ff:ff | Opcode=1，Sender IP=192.168.1.10，Target IP=192.168.1.20 | 10 |
| ARP 应答 | 00:50:79:66:68:01 | 00:50:79:66:68:00 | Opcode=2，Sender IP=192.168.1.20，Target IP=192.168.1.10 | 10 |
| ICMP Echo Request | 00:50:79:66:68:00 | 00:50:79:66:68:01 | IP .10→.20，Type=8，Code=0 | 10 |
| ICMP Echo Reply | 00:50:79:66:68:01 | 00:50:79:66:68:00 | IP .20→.10，Type=0，Code=0 | 10 |

### 5.1 ARP 请求与 MAC 学习

PC-1 通过 /24 掩码判断 PC-2 在本地网段，先广播询问 192.168.1.20 的 MAC。ARP 请求的**以太网目的 MAC** 是广播地址；它不同于 ARP 内容中的 Target MAC，后者在普通初始请求中通常为全零。[ARP 字段参考](https://www.wireshark.org/docs/dfref/a/arp.html)

ESW1 从 f1/1 收到请求，学习“VLAN 10、PC-1 MAC、f1/1”，再向 VLAN 10 中其他可转发端口泛洪；发往 trunk 时加入 VLAN 10 标签。ESW2 从 f1/5 收到，学习“VLAN 10、PC-1 MAC、f1/5”，将广播从 VLAN 10 的 access 口发给 PC-2，并去掉标签。

### 5.2 ARP 应答与单播转发

PC-2 通常单播回答 PC-1。ESW2 从 f1/10 收到应答，学习 PC-2 的 MAC 在 f1/10；由于已知 PC-1 的端口，它通过 f1/5 转发。ESW1 从 f1/5 学习 PC-2 的 MAC，再从 f1/1 发送给 PC-1。

### 5.3 ICMP 与标签

ARP 解析完成后，PC-1 将 ICMP 请求封装为发往 PC-2 MAC 的单播帧；PC-2 回送 ICMP 应答。正常情况下，跨交换机转发保留端到端源/目的 MAC 和 IP，不会把 PC 的 MAC 替换成交换机的 MAC。

普通 PC 侧 access 链路的数据帧不带 VLAN 标签；本实验 trunk 上的 VLAN 10 数据帧带 4 字节 802.1Q 标签。其 TPID 为 0x8100，TCI 中 VID 为 10；封装的 ARP EtherType 为 0x0806，IPv4 为 0x0800。PCP/DEI 通常为 0，但应以实际抓包为准。仅做二层交换不会递减 IP TTL。[Wireshark VLAN 说明](https://wiki.wireshark.org/vlan)、[ICMP 说明](https://wiki.wireshark.org/internet_control_message_protocol)

## 6. 图片中的 MAC 地址表怎么填

**这是可能的 MAC 表格式，但必须标明属于哪台交换机。** 两台设备各维护自己的表，不能合并成一张而省略设备名。以下仅列与实验两台 PC 有关的 VLAN 10 动态表项，前提是通信已发生、学习正常且尚未老化。

ESW1：

| MAC 地址 | 接口 | 类型 | 有效时间/老化说明 |
|---|---|---|---|
| 00:50:79:66:68:00 | f1/1 | 动态 | 以实测 aging-time 为准 |
| 00:50:79:66:68:01 | f1/5 | 动态 | 以实测 aging-time 为准 |

ESW2：

| MAC 地址 | 接口 | 类型 | 有效时间/老化说明 |
|---|---|---|---|
| 00:50:79:66:68:00 | f1/5 | 动态 | 以实测 aging-time 为准 |
| 00:50:79:66:68:01 | f1/10 | 动态 | 以实测 aging-time 为准 |

Cisco IOS 相关平台常见默认动态 MAC 老化配置为 **300 秒**。若课程的“有效时间”指老化周期，确认默认配置后可填写“300 s（动态老化周期）”；若指剩余时间，则无法从拓扑推算，不应每行写死为 300 秒。端口再次收到以该 MAC 为源的帧会刷新学习时间；同一表项在两台设备上的计时也不必完全一致。[Cisco MAC 老化命令说明](https://www.cisco.com/c/en/us/td/docs/ios/lanswitch/command/reference/lsw_book/lsw_m1.html)

广播目的地址 ff:ff:ff:ff:ff:ff 不会作为普通动态主机表项学习。MAC 表记录“VLAN、MAC、端口”，PC 的 ARP 表记录“IP、MAC”；二者用途不同。

## 7. 报告分析草稿

以下为理论分析，可在实测符合时采用，并补充截图、实际 MAC 地址及测量数据：

> 本实验将 ESW1 的 f1/1 和 ESW2 的 f1/10 配置为 VLAN 10 的 access 端口，将两台交换机的 f1/5 配置为允许 VLAN 10 的 trunk 端口。两台 PC 位于同一 IP 子网和同一 VLAN，预期能够跨交换机进行二层通信。首次通信在 ARP 缓存为空时，PC-1 先发送 ARP 广播请求，PC-2 返回 ARP 应答，随后双方交换 ICMP Echo Request 和 Echo Reply。交换机依据入站帧的源 MAC 地址建立动态 MAC 表，在同一 VLAN 内泛洪广播，对已知目的 MAC 的单播帧按表转发。VLAN 10 的数据帧在 trunk 上携带 802.1Q 标签，在连接普通 PC 的 access 口发出时不携带标签。因此，VLAN 10 可以跨越多台交换机形成同一个二层广播域。

## 8. 实测记录与提交材料

| 记录项 | 实测填写 |
|---|---|
| 软件及版本、设备型号/IOS | 待运行填写 |
| PC-1、PC-2 实际 MAC | 待运行填写 |
| 两端 VLAN/access/trunk 检查 | 待截图 |
| ping 成功次数、失败次数、时延 | 待运行填写 |
| ARP 请求/应答的帧编号 | 待抓包填写 |
| ICMP 请求/应答的帧编号 | 待抓包填写 |
| 802.1Q TPID、VID | 待抓包核对 |
| ESW1、ESW2 的 VLAN 10 MAC 表 | 待截图 |
| MAC aging-time | 待运行填写 |

建议保存：拓扑截图、两台 PC 的 `show ip`、ping 输出、两台交换机 MAC 表、带 VLAN 10 标签的 ARP 与 ICMP 详情截图，以及原始 pcapng。最后保存 GNS3 工程和设备配置。

## 9. 常见问题与其他平台

| 现象 | 检查与处理 |
|---|---|
| ping 不通 | 核对 IP/掩码、接线端口、两端 VLAN 10、trunk 允许列表、端口状态和 STP forwarding |
| 抓不到 ARP | 先开始抓包，再清理 PC ARP 缓存并 ping；仅清交换机 MAC 表不能保证重新触发 ARP |
| 抓不到 VLAN 10 标签 | 确认抓的是 trunk；两端 native VLAN 不应为 10；先清显示过滤器查看原始流量 |
| MAC 表没有预期条目 | 先发起通信并立即查看；检查实际 MAC 是否与图片不同、条目是否已老化 |
| `vlan 10` 或 `show vlan brief` 报错 | 旧 EtherSwitch 使用特权模式 `vlan database` 和 `show vlan-switch brief` |
| `switchport` 报错 | 检查是否用了 EtherSwitch 的路由口 f0/x，或设备是否缺少交换模块 |

若使用 Packet Tracer/Catalyst，在全局配置模式创建 VLAN：

```text
configure terminal
vlan 10
name VLAN10
exit
```

然后按实际接口名称配置 access/trunk，PC 地址在 Desktop → IP Configuration 中设置。固定支持 dot1q 的 2960 通常无需 encapsulation 命令；支持多种封装的平台可能需要先执行 `switchport trunk encapsulation dot1q`。查看命令可用 `show vlan brief`、`show interfaces trunk`、`show mac address-table`。Packet Tracer 可使用 Simulation 模式观察 ARP/ICMP，但不能把模拟事件截图写成实际 Wireshark trunk 抓包结果。
