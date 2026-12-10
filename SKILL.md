---
name: ip_sentinel_reanchor
description: 用 IP-Sentinel（AGPL-3.0，上游 hotyue/IP-Sentinel，本仓为 v4.3.5 资产副本）养护 VPS 出口 IP 的谷歌地理判定：部署、双栈双实例、资格层验证、配套路由与监测。治「送中」/Gemini 1060 时用。
---

# IP-Sentinel 资产养护（送中救治）

上游：https://github.com/hotyue/IP-Sentinel ，作者 hotyue，AGPL-3.0，授权与来源声明见本仓 `NOTICE.md`，我方改动见 `MODIFICATIONS.md`。原理：周期性以目标地区信号（绑定出口 IP、属地坐标抖动、本土站点流量）模拟真实用户行为，锚定谷歌等平台的 IP 地理数据库。

## 判定分层（先搞清再动手）

谷歌的地区判定至少分三层，翻案不同步，**不得互相代证**：

1. **web 层**：google.com 是否跳转地区域名（如 .com.hk）。最容易翻。
2. **App/登录层**：登录态服务是否放行（如 Gemini 报 1060 = 地区未推出）。
3. **资格层**：YouTube Premium 是否可购买——最迟翻、最权威的金标准。Premium 在香港有售、内地无售：页面出现 “Premium is not available in your country” = 被判内地级；页面正常可购 = 已判美国。

**证据纪律**：未登录的 curl 200 只能证明页面壳会发给该出口，证明不了登录后可用；最终验收永远是真实账号登录实测。

## 标准部署（单栈）

独立模式安装（不开 TG 主控、不开 Webhook），关键配置 `config.conf`：

- `REGION_CODE=US`，地区名与出口 IP 的真实地理一致；
- `BIND_IP=<出口IP>`、`IP_PREF="4"`（或 `"6"`）——**决定哨兵绑哪个出口养号，写错等于白养**；
- `COMM_IP="<v4>_[<v6>]"` 仅为通讯标识，不决定出网绑定；
- `ENABLE_GOOGLE=true`、`ENABLE_TRUST=true`；
- systemd：`ip-sentinel-runner.timer`（约每 20 分钟一轮）+ `ip-sentinel-updater.timer`（每日）。

一轮运行约 7–8 分钟（每个动作模拟停留 50–60 秒）：**禁止用阻塞式 `systemctl start` 在 SSH 里等它跑完**，看日志跟进即可。

## 双栈部署（单实例只养一个栈，必须双实例）

上游一个实例只能绑一个 `BIND_IP`/`IP_PREF`。双栈机器（如 v4 已翻、v6 未翻）要给 v6 单开一个实例，实战步骤（cmx 已验证）：

1. `cp -a /opt/ip_sentinel /opt/ip_sentinel_v6`，全目录 sed 把路径改为新目录；
2. 新实例 config：`IP_PREF="6"`、`BIND_IP/PUBLIC_IP/COMM_IP` 改为主用 v6、`NODE_NAME` 加 `-v6` 后缀、`LOG_FILE` 指向新目录；
3. **runner 的防并发锁是全局路径 `/tmp/ip_sentinel_runner.lock`，必须改为实例独立路径**，否则两实例互相取消；
4. 新建独立 systemd unit（`ip-sentinel-v6-runner.service/.timer`），触发分钟与原实例错开（如 `*:05/20`），`enable` 后看首轮日志确认「绑定 IPv6 出口」字样。

## 验证口径（分栈、分层）

```bash
# 资格层：绑源地址查 Premium（unavail=1 被判内地级 / =0 已翻）
curl --interface <IP> -s https://www.youtube.com/premium | grep -c "not available in your country"
curl -4 -s https://www.youtube.com/premium | grep -c "not available in your country"   # 强制 v4 传输
curl -6 -s https://www.youtube.com/premium | grep -c "not available in your country"   # 强制 v6 传输
```

- 同一 /64 的多个 v6 逐个测：历史上 web 层与资格层都是**整段同状态**（未用过的备用地址同样背段的判定），翻案大概率整段一起翻，但须以逐个实测为准。
- 哨兵自身日志含三核判定：`grep "自检结论" logs/sentinel.log`，`✅ 目标区域达成 (Jump: US | Prem: US | Music: US)` 即三核全翻，时间戳可精确到小时——**翻案定日以此为准**。

## 配套措施：谷歌域名路由钉 v4

双栈机上 v6 未翻、v4 已翻时，先把业务救活：代理核心加规则，谷歌系域名强制走 v4 出口（xray：freedom outbound `domainStrategy=UseIPv4`；sing-box：direct outbound `domain_strategy=ipv4_only`），域名至少覆盖 `google.com / youtube.com / googleapis.com / gstatic.com / googlevideo.com / ytimg.com / ggpht.com / googleusercontent.com`。规则置于路由表首位，改前备份、改后用测试模式校验再重启。

## 监测安排

- 未翻案：每日分栈探测（v4、主 v6、一个备用 v6 各查一次 Premium）+ 哨兵双实例存活 + 对照机（已知健康出口）同查；只在翻案、复发、路由失效、哨兵故障时报告，无变化安静。
- 翻案后：监测降为每周，并以哨兵日志复核翻案时刻。
- 预期管理：cmx 实测 v4 从开养到资格层翻案约 **7.5 天**（web 层不到 1 天）；按周级预期向用户汇报，不许诺具体日期。

## 已知坑

- **updater 每日把活日志截断到 2000 行**（上游行为）：历史判定会被销毁。本资产副本已修复（先归档后瘦身，见 `MODIFICATIONS.md` #1）；未打补丁的生产实例查历史前先抢救日志。
- 全局锁文件冲突（见双栈部署第 3 条）。
- 哨兵的 curl 探测都是未登录态：它报「达成」只到页面层，App 层（Gemini 1060）是否放行仍须真人登录实测确认。
- 手机等终端开着定位用被污染段的节点，会持续给谷歌投「真实位置」票，与养护对冲——建议用户在该节点上关定位。
