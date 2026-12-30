+++
title = "记录使用 Sing box 作为透明代理网关时遇到的问题"
date = "2026-12-30T10:26:14+08:00"
author = "scholar7r"
authorTwitter = "scholar7r"
tags = ["墨技"]
showFullContent = false
draft = true
+++

在 Fedora Server 安装并使用 Sing box 内核接管网络流量，实现透明代理。

由于 ISP 提供的 DNS 服务存在对特定服务的劫持，因此将 DNS 上游指向了阿里云公共 DNS 服务。进行此更改之后，局域网客户端 DNS 请求无法正常经过 Sing box 进行转发。

<!--more-->

## 故障表现

局域网中的设备使用静态 IP 地址上网，网关地址指向 `10.0.0.55`，即 Sing-box 机器地址，DNS 指向路由器地址。此时暴露出来的问题是 DNS 服务存在劫持，故尝试使用 `223.5.5.5` 作为默认 DNS 上游。

```shell
dig @223.5.5.5 google.com
```

DNS 查询发现目标地址不可达，Sing-box 日志中不存在才发起的 DNS 查询请求。

## 障碍排除

在故障排除的尝试中，我首先关闭了防火墙进行测试，发现下游机器的请求能够正常进入 Sing-box 中，但是这意味着我们放弃了部分内网安全性。可以这样做吗？可以，但总能不用西瓜换芝麻吧？

重新打开防火墙，发现地址再次不可达。于是乎，我尝试开放 53 端口，同样也无济于事。

重新思考一下问题可能存在的链路，并用 `nftables trace` 跟踪数据报，发现：

- 请求从 eth0 网卡进入
- Sing-box 的 nftables 规则接管流量
- 数据报被设置 mark 0x2023
- 策略选择 sing-box 接口作为出口
- 最终数据报在 firewalld 的 filter_FORWARD_POLICIES 链中被拒绝

```
iifname "eth0" oifname "sing-box"
reject with icmpx admin-prohibited
```

firewalld 使用不同的 Zone 对不同的网络接口进行隔离。

当前网络结构中：

- eth0 接口属于 FedoraServer 默认 Zone
- sing-box 接口数据 trusted Zone

虽然 Sing-box 已经成功接管了流量，但 firewalld 不会因为两个接口都处于正常工作就允许他们自动转发流量。

因此要放行 Zone 之间的流量转发。当然，在条件允许的情况下也可以尝试把 sing-box 接口指向的 Zone 从 trusted 改为 FedoraServer。

最终解决方案如下。

```shell
firewall-cmd --permanent --new-policy=sing-box-forward

firewall-cmd --permanent --policy=sing-box-forward \
  --add-ingress-zone=FedoraServer

firewall-cmd --permanent --policy=sing-box-forward \
  --add-egress-zone=trusted

firewall-cmd --permanent --policy=sing-box-forward \
  --set-target=ACCEPT

firewall-cmd --reload
```
