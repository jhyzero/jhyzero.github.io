---
title: "电力电子拓扑怎么选？从 Buck 到固态变压器的 51 张图"
description: "按六类整理 51 项主电路与系统架构，每张图都标出应用场景、优点、缺点、常用控制和选型条件。"
date: 2026-12-12 13:55:00 +0800
categories: [电力电子]
tags: [电力电子, 拓扑选型, 储能, 逆变器, SST]
---

光伏组串的工作电压低于直流母线，用 Boost 升压就够了吗？还得看组串的**最高开路电压**。如果它可能超过母线电压，图 02 里的基本 Boost 就没法主动降压。沿着电感和二极管从左往右看，主开关关断时，输入到输出仍有一条通路。

这也是我把选型条件和电路画在同一张图上的原因。选型时可以先写下三个条件：输入和输出各自的电压范围、是否需要电气隔离、功率是否需要双向流动。再拿候选电路去对照最不利的工况。

<h2 id="atlas">按应用查图</h2>

- [01–11　非隔离直流](#dc)
- [12–24　隔离直流](#isolation)
- [25–30　交流整流](#rectifier)
- [31–37　逆变与交流](#inverter)
- [38–44　多电平](#levels)
- [45–51　系统架构](#system)

点击图片可以打开高清原图。图中开关用简化符号表示，导线交叉处有实心点才相连，绕组旁的小圆点表示同名端。部分图只画一个桥臂、一个子模块或一种典型接法，省略了驱动、保护和部分滤波元件。

<h2 id="dc">01–11　非隔离直流</h2>

电池端电压和母线电压谁更高？如果电池始终在低压侧，图 08 的双向同步半桥就可以降压充电、升压回馈。如果电池电压有时高、有时低，再看图 07。它在电感两端各放了一组开关，代价是要处理好升降压模式之间的切换。

[01 Buck 降压](#p01)　[02 Boost 升压](#p02)　[03 反相 Buck-Boost](#p03)　[04 Ćuk](#p04)　[05 SEPIC](#p05)　[06 Zeta](#p06)　[07 四开关升降压](#p07)　[08 双向同步半桥](#p08)　[09 多相交错 Buck/Boost](#p09)　[10 开关电容 SC](#p10)　[11 混合开关电容](#p11)

<figure id="p01" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/01-Buck%E9%99%8D%E5%8E%8B.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/01-Buck%E9%99%8D%E5%8E%8B.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 01 Buck 降压。单管降压电路，常用于板级电源、直流母线末级。元件少，连续导通时输出电流平滑。输入电流有脉动，大压比时导通时间很短。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">01　Buck 降压　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p02" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/02-Boost%E5%8D%87%E5%8E%8B.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/02-Boost%E5%8D%87%E5%8E%8B.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 02 Boost 升压。二极管升压电路，常用于光伏升压、PFC。输入电流可连续，方便做输入滤波。升压比越大，导通损耗越难控制。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">02　Boost 升压　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p03" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/03-%E5%8F%8D%E7%9B%B8Buck-Boost.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/03-%E5%8F%8D%E7%9B%B8Buck-Boost.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 03 反相 Buck-Boost。单电感反相电路，常用于负偏置、模拟电源。只用一个电感就能升降压并翻转极性。两端电流都有脉动，开关耐压要求高。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">03　反相 Buck-Boost　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p04" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/04-%C4%86uk.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/04-%C4%86uk.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 04 Ćuk。双电感反相电路，常用于低纹波负电源、仪器。输入和输出电流都可以连续。多一个电感和传能电容，补偿设计更复杂。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">04　Ćuk　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p05" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/05-SEPIC.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/05-SEPIC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 05 SEPIC。双电感同相升降压，常用于汽车电子、宽输入 LED。保持正输出，输入电流可连续。输出电流有脉动，传能电容容易发热。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">05　SEPIC　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p06" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/06-Zeta.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/06-Zeta.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 06 Zeta。输出侧带电感的升降压电路，常用于低纹波直流供电、LED。保持正输出，输出电感有助于减小纹波。输入电流有脉动，高侧驱动较复杂。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">06　Zeta　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p07" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/07-%E5%9B%9B%E5%BC%80%E5%85%B3%E5%8D%87%E9%99%8D%E5%8E%8B.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/07-%E5%9B%9B%E5%BC%80%E5%85%B3%E5%8D%87%E9%99%8D%E5%8E%8B.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 07 四开关升降压。双半桥共用一个电感，常用于储能接口、车载电源。输入高于或低于输出时都能稳压。四个开关都要驱动，模式切换会增加损耗。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">07　四开关升降压　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p08" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/08-%E5%8F%8C%E5%90%91%E5%90%8C%E6%AD%A5%E5%8D%8A%E6%A1%A5.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/08-%E5%8F%8C%E5%90%91%E5%90%8C%E6%AD%A5%E5%8D%8A%E6%A1%A5.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 08 双向同步半桥。双向半桥与储能电感，常用于电池测试、超级电容。只用两个开关就能降压充电、升压回馈。轻载可能出现负电流，死区会影响过零。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">08　双向同步半桥　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p09" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/09-%E5%A4%9A%E7%9B%B8%E4%BA%A4%E9%94%99Buck-Boost.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/09-%E5%A4%9A%E7%9B%B8%E4%BA%A4%E9%94%99Buck-Boost.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 09 多相交错 Buck/Boost。两相交错 Buck 示例，常用于大电流 800 V 末级、VRM。各相分担电流，错相工作能抵消部分纹波。磁性元件增多，各相参数不同会导致偏流。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">09　多相交错 Buck/Boost　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p10" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/10-%E5%BC%80%E5%85%B3%E7%94%B5%E5%AE%B9SC.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/10-%E5%BC%80%E5%85%B3%E7%94%B5%E5%AE%B9SC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 10 开关电容 SC。2∶1 串并联降压示例，常用于手机快充、板级中间母线。用电容转移电荷，固定变比时结构紧凑。电荷重新分配会产生损耗和浪涌。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">10　开关电容 SC　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p11" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/11-%E6%B7%B7%E5%90%88%E5%BC%80%E5%85%B3%E7%94%B5%E5%AE%B9.png"><img src="/assets/images/power-electronics-atlas/01-%E9%9D%9E%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/11-%E6%B7%B7%E5%90%88%E5%BC%80%E5%85%B3%E7%94%B5%E5%AE%B9.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 11 混合开关电容。飞跨电容三电平 Buck 示例，常用于48 V 机架供电、CPU 电源。用电容分压，再用电感平滑输出电流。启动预充和开关时序更复杂。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">11　混合开关电容　<a href="#dc">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<h2 id="isolation">12–24　隔离直流</h2>

看反激和正激，可以先找副边二极管，再看绕组旁的小圆点。图 12 的反激在主开关导通时储能，关断后向副边送能。图 13 的单管正激在导通时就向副边送能，左侧还多了一组复位绕组。

[12 反激 Flyback](#p12)　[13 单管正激 Forward](#p13)　[14 双管正激](#p14)　[15 有源钳位正激 ACF](#p15)　[16 推挽 Push-pull](#p16)　[17 隔离半桥 PWM](#p17)　[18 隔离全桥 PWM](#p18)　[19 移相全桥 PSFB](#p19)　[20 串联谐振 SRC](#p20)　[21 LLC 谐振](#p21)　[22 CLLC / CLLLC](#p22)　[23 双有源桥 DAB](#p23)　[24 三有源桥 TAB](#p24)

<figure id="p12" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/12-%E5%8F%8D%E6%BF%80Flyback.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/12-%E5%8F%8D%E6%BF%80Flyback.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 12 反激 Flyback。单开关反激电路，常用于充电器、辅助电源。开关少，增加副边绕组就能提供多路输出。漏感会引起尖峰，多路输出相互影响。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">12　反激 Flyback　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p13" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/13-%E5%8D%95%E7%AE%A1%E6%AD%A3%E6%BF%80Forward.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/13-%E5%8D%95%E7%AE%A1%E6%AD%A3%E6%BF%80Forward.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 13 单管正激 Forward。带复位绕组的正激电路，常用于通信辅助电源、工业电源。开关导通时直接送能，输出电流可连续。复位绕组和输出电感占用空间。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">13　单管正激 Forward　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p14" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/14-%E5%8F%8C%E7%AE%A1%E6%AD%A3%E6%BF%80.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/14-%E5%8F%8C%E7%AE%A1%E6%AD%A3%E6%BF%80.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 14 双管正激。双开关正激电路，常用于工业 AC/DC 后级。二极管回收复位能量，单管电压应力较低。两只开关串联导通，还需要高侧驱动。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">14　双管正激　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p15" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/15-%E6%9C%89%E6%BA%90%E9%92%B3%E4%BD%8D%E6%AD%A3%E6%BF%80ACF.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/15-%E6%9C%89%E6%BA%90%E9%92%B3%E4%BD%8D%E6%AD%A3%E6%BF%80ACF.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 15 有源钳位正激 ACF。高侧钳位支路示例，常用于通信砖式电源。能回收漏感能量，有利于实现零电压开通。辅助支路会产生环流和额外电压应力。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">15　有源钳位正激 ACF　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p16" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/16-%E6%8E%A8%E6%8C%BDPush-pull.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/16-%E6%8E%A8%E6%8C%BDPush-pull.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 16 推挽 Push-pull。原边中心抽头，双管交替导通，常用于低压电池逆变前级。两只主开关都位于低侧，驱动方便。两臂伏秒不对称，磁芯就容易偏磁。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">16　推挽 Push-pull　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p17" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/17-%E9%9A%94%E7%A6%BB%E5%8D%8A%E6%A1%A5PWM.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/17-%E9%9A%94%E7%A6%BB%E5%8D%8A%E6%A1%A5PWM.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 17 隔离半桥 PWM。电容分压半桥，常用于中功率开关电源。只要两只主开关，原边电压摆幅较小。同功率下原边电流较大，电容承受纹波。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">17　隔离半桥 PWM　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p18" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/18-%E9%9A%94%E7%A6%BB%E5%85%A8%E6%A1%A5PWM.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/18-%E9%9A%94%E7%A6%BB%E5%85%A8%E6%A1%A5PWM.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 18 隔离全桥 PWM。全桥驱动与副边整流，常用于焊机、工业直流电源。变压器原边可以利用完整的母线电压。需要四路驱动，频率越高硬开关损耗越大。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">18　隔离全桥 PWM　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p19" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/19-%E7%A7%BB%E7%9B%B8%E5%85%A8%E6%A1%A5PSFB.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/19-%E7%A7%BB%E7%9B%B8%E5%85%A8%E6%A1%A5PSFB.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 19 移相全桥 PSFB。两桥臂之间移相，常用于服务器电源、充电模块。频率固定，合适负载下可实现零电压开通。有续流环流，轻载时滞后臂可能失去软开关。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">19　移相全桥 PSFB　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p20" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/20-%E4%B8%B2%E8%81%94%E8%B0%90%E6%8C%AFSRC.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/20-%E4%B8%B2%E8%81%94%E8%B0%90%E6%8C%AFSRC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 20 串联谐振 SRC。串联 LC 谐振腔，常用于高压电源、固定倍率隔离级。谐振电流平滑，容易实现软换相。轻载调压能力弱，宽调压需要大范围扫频。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">20　串联谐振 SRC　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p21" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/21-LLC%E8%B0%90%E6%8C%AF.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/21-LLC%E8%B0%90%E6%8C%AF.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 21 LLC 谐振。串联谐振支路与励磁电感，常用于数据中心电源、车载充电。设计点附近，原边和副边开关损耗都较低。轻载和宽电压范围下调压较难。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">21　LLC 谐振　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p22" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/22-CLLC-CLLLC.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/22-CLLC-CLLLC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 22 CLLC / CLLLC。双向谐振级，以 CLLLC 为例，常用于双向车载充电、储能隔离。支持双向传能，电压匹配时损耗低。元件参数多，寄生参数和容差会改变谐振点。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">22　CLLC / CLLLC　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p23" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/23-%E5%8F%8C%E6%9C%89%E6%BA%90%E6%A1%A5DAB.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/23-%E5%8F%8C%E6%9C%89%E6%BA%90%E6%A1%A5DAB.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 23 双有源桥 DAB。两座有源全桥，桥间移相，常用于SST、储能、直流充电。隔离且能双向传能，固定频率方便模块化。电压失配会增加环流，轻载软开关较难。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">23　双有源桥 DAB　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p24" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/24-%E4%B8%89%E6%9C%89%E6%BA%90%E6%A1%A5TAB.png"><img src="/assets/images/power-electronics-atlas/02-%E9%9A%94%E7%A6%BB%E7%9B%B4%E6%B5%81/24-%E4%B8%89%E6%9C%89%E6%BA%90%E6%A1%A5TAB.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 24 三有源桥 TAB。三座有源全桥共用一个磁芯，常用于光储直流汇流、多端口供电。三个端口共用磁性元件和隔离链路。端口相互耦合，故障与限流协调困难。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">24　三有源桥 TAB　<a href="#isolation">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<h2 id="rectifier">25–30　交流整流</h2>

三相快充和储能变流器都要把交流变成直流。区别出现在放电时。图 29 的经典 Vienna 整流器只支持单向传能。如果电池还要把能量送回电网，可以对照图 30 的两电平有源前端（AFE），看看三条相线分别接到了哪里。

[25 二极管桥](#p25)　[26 晶闸管全控桥](#p26)　[27 桥式 Boost PFC](#p27)　[28 图腾柱 PFC](#p28)　[29 三相 Vienna](#p29)　[30 两电平 AFE](#p30)

<figure id="p25" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/25-%E4%BA%8C%E6%9E%81%E7%AE%A1%E6%A1%A5.png"><img src="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/25-%E4%BA%8C%E6%9E%81%E7%AE%A1%E6%A1%A5.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 25 二极管桥。单相全波整流桥，常用于普通整流、电源前端。无需门极驱动，结构简单、成本低。接电容滤波时容易出现输入电流尖峰。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">25　二极管桥　<a href="#rectifier">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p26" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/26-%E6%99%B6%E9%97%B8%E7%AE%A1%E5%85%A8%E6%8E%A7%E6%A1%A5.png"><img src="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/26-%E6%99%B6%E9%97%B8%E7%AE%A1%E5%85%A8%E6%8E%A7%E6%A1%A5.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 26 晶闸管全控桥。单相全控整流桥示例，常用于电解、电镀、传统直流传动。改变触发角就能调整平均直流电压。低次谐波和无功较大，存在换相失败风险。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">26　晶闸管全控桥　<a href="#rectifier">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p27" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/27-%E6%A1%A5%E5%BC%8FBoostPFC.png"><img src="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/27-%E6%A1%A5%E5%BC%8FBoostPFC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 27 桥式 Boost PFC。单相整流桥加升压级，常用于服务器前端、家电。能让输入电流接近正弦，同时稳定母线电压。整流桥有导通损耗，单相侧有二倍频功率波动。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">27　桥式 Boost PFC　<a href="#rectifier">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p28" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/28-%E5%9B%BE%E8%85%BE%E6%9F%B1PFC.png"><img src="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/28-%E5%9B%BE%E8%85%BE%E6%9F%B1PFC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 28 图腾柱 PFC。全有源图腾柱结构，常用于高效电源、双向充电。缩短电流导通路径，全有源版本可双向运行。过零换向、共模噪声和驱动设计较复杂。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">28　图腾柱 PFC　<a href="#rectifier">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p29" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/29-%E4%B8%89%E7%9B%B8Vienna.png"><img src="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/29-%E4%B8%89%E7%9B%B8Vienna.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 29 三相 Vienna。单相支路，三相共用分裂母线，常用于直流快充、工业整流。三电平结构可降低部分器件的阻断电压。中点电压容易漂移，过零附近可能出现畸变。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">29　三相 Vienna　<a href="#rectifier">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p30" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/30-%E4%B8%A4%E7%94%B5%E5%B9%B3AFE.png"><img src="/assets/images/power-electronics-atlas/03-%E4%BA%A4%E6%B5%81%E6%95%B4%E6%B5%81/30-%E4%B8%A4%E7%94%B5%E5%B9%B3AFE.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 30 两电平 AFE。三相六开关有源前端，常用于储能 PCS、回馈传动。可双向传输有功功率，并独立调节无功。滤波、共模电压和并网稳定性都要兼顾。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">30　两电平 AFE　<a href="#rectifier">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<h2 id="inverter">31–37　逆变与交流</h2>

对照图 32 和图 33，从输出端往回看。三相四线负载不平衡时，中线可能有电流。图 33 把 N 端接到独立的第四桥臂，能主动控制中线电流，也要为这条桥臂单独核算电流裕量。

[31 单相 H 桥 VSI](#p31)　[32 三相两电平 VSI](#p32)　[33 三相四桥臂 VSI](#p33)　[34 电流源逆变 CSI](#p34)　[35 背靠背 AC/DC/AC](#p35)　[36 直接矩阵变换器](#p36)　[37 交流调压器](#p37)

<figure id="p31" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/31-%E5%8D%95%E7%9B%B8H%E6%A1%A5VSI.png"><img src="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/31-%E5%8D%95%E7%9B%B8H%E6%A1%A5VSI.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 31 单相 H 桥 VSI。单相全桥电压源逆变器，常用于单相 UPS、微逆变器。能输出正负电压，单极性调制可减小差模纹波。死区引起畸变，直流侧存在二倍频纹波。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">31　单相 H 桥 VSI　<a href="#inverter">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p32" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/32-%E4%B8%89%E7%9B%B8%E4%B8%A4%E7%94%B5%E5%B9%B3VSI.png"><img src="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/32-%E4%B8%89%E7%9B%B8%E4%B8%A4%E7%94%B5%E5%B9%B3VSI.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 32 三相两电平 VSI。三桥臂电压源逆变器，常用于电机、光伏、储能 PCS。六只主开关即可驱动三相负载，控制成熟。每只主开关都要承受完整的直流母线电压。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">32　三相两电平 VSI　<a href="#inverter">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p33" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/33-%E4%B8%89%E7%9B%B8%E5%9B%9B%E6%A1%A5%E8%87%82VSI.png"><img src="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/33-%E4%B8%89%E7%9B%B8%E5%9B%9B%E6%A1%A5%E8%87%82VSI.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 33 三相四桥臂 VSI。独立中线桥臂，常用于不平衡负载 UPS、微网。能主动控制中线电流和零序电流。开关数量增加，零序控制与调制相互影响。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">33　三相四桥臂 VSI　<a href="#inverter">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p34" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/34-%E7%94%B5%E6%B5%81%E6%BA%90%E9%80%86%E5%8F%98CSI.png"><img src="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/34-%E7%94%B5%E6%B5%81%E6%BA%90%E9%80%86%E5%8F%98CSI.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 34 电流源逆变 CSI。三相电流源逆变器，常用于中压大传动、专用电源。直流电流平滑，便于控制输出电流。直流电抗器大，换相和滤波较复杂。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">34　电流源逆变 CSI　<a href="#inverter">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p35" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/35-%E8%83%8C%E9%9D%A0%E8%83%8CAC-DC-AC.png"><img src="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/35-%E8%83%8C%E9%9D%A0%E8%83%8CAC-DC-AC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 35 背靠背 AC/DC/AC。双向变流器共用直流母线，常用于风机变流、四象限传动。两侧频率可以独立调节，全控时支持回馈。有两级变换损耗，母线电容寿命受限。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">35　背靠背 AC/DC/AC　<a href="#inverter">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p36" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/36-%E7%9B%B4%E6%8E%A5%E7%9F%A9%E9%98%B5%E5%8F%98%E6%8D%A2%E5%99%A8.png"><img src="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/36-%E7%9B%B4%E6%8E%A5%E7%9F%A9%E9%98%B5%E5%8F%98%E6%8D%A2%E5%99%A8.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 36 直接矩阵变换器。三相输入与三相输出直接连接，常用于紧凑型变频驱动、航空电源。省去大容量直流母线电容，能双向传能。双向开关换流复杂，电压暂降时储能少。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">36　直接矩阵变换器　<a href="#inverter">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p37" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/37-%E4%BA%A4%E6%B5%81%E8%B0%83%E5%8E%8B%E5%99%A8.png"><img src="/assets/images/power-electronics-atlas/04-%E9%80%86%E5%8F%98%E4%B8%8E%E4%BA%A4%E6%B5%81/37-%E4%BA%A4%E6%B5%81%E8%B0%83%E5%8E%8B%E5%99%A8.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 37 交流调压器。反并联晶闸管调压，常用于电热、软启动。结构简单，可以调节负载电压有效值。相控谐波大，整周控制会引起功率波动。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">37　交流调压器　<a href="#inverter">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<h2 id="levels">38–44　多电平</h2>

同样是三电平，图 38 靠二极管钳位，图 40 可以切换钳位路径，图 41 则用飞跨电容建立中间电平。比较这三张图时，可以顺着交流端 a 找回去，看看哪一组器件决定了中间电平，以及要控制哪个电容的电压。

[38 NPC 二极管钳位](#p38)　[39 T 型三电平](#p39)　[40 ANPC 有源钳位](#p40)　[41 飞跨电容 FC](#p41)　[42 级联 H 桥 CHB](#p42)　[43 半桥型 MMC](#p43)　[44 全桥型 MMC](#p44)

<figure id="p38" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/38-NPC%E4%BA%8C%E6%9E%81%E7%AE%A1%E9%92%B3%E4%BD%8D.png"><img src="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/38-NPC%E4%BA%8C%E6%9E%81%E7%AE%A1%E9%92%B3%E4%BD%8D.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 38 NPC 二极管钳位。单相三电平桥臂，常用于中压传动、光伏、PCS。单次电压阶跃较小，器件阻断应力较低。钳位二极管多，器件之间的损耗分配不均。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">38　NPC 二极管钳位　<a href="#levels">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p39" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/39-T%E5%9E%8B%E4%B8%89%E7%94%B5%E5%B9%B3.png"><img src="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/39-T%E5%9E%8B%E4%B8%89%E7%94%B5%E5%B9%B3.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 39 T 型三电平。单相 T 型桥臂，常用于低压光伏、储能 PCS。输出正、负电平时，电流导通路径较短。开关耐压等级不同，换流时序复杂。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">39　T 型三电平　<a href="#levels">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p40" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/40-ANPC%E6%9C%89%E6%BA%90%E9%92%B3%E4%BD%8D.png"><img src="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/40-ANPC%E6%9C%89%E6%BA%90%E9%92%B3%E4%BD%8D.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 40 ANPC 有源钳位。单相有源钳位桥臂，常用于高功率密度光伏与储能。可以选择不同零态路径，分摊器件损耗。开关和驱动增多，换流错误会引起过压。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">40　ANPC 有源钳位　<a href="#levels">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p41" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/41-%E9%A3%9E%E8%B7%A8%E7%94%B5%E5%AE%B9FC.png"><img src="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/41-%E9%A3%9E%E8%B7%A8%E7%94%B5%E5%AE%B9FC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 41 飞跨电容 FC。三电平飞跨电容桥臂，常用于高频多电平变换器。用电容产生中间电平，可选开关状态更多。电容数量、纹波电流和预充成本增加。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">41　飞跨电容 FC　<a href="#levels">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p42" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/42-%E7%BA%A7%E8%81%94H%E6%A1%A5CHB.png"><img src="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/42-%E7%BA%A7%E8%81%94H%E6%A1%A5CHB.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 42 级联 H 桥 CHB。每相两个浮置全桥单元示例，常用于中压 SST、SVG、直挂储能。单元串联提高电压，两个等压单元可合成五电平。单元能量会失衡，绝缘和通信更复杂。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">42　级联 H 桥 CHB　<a href="#levels">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p43" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/43-%E5%8D%8A%E6%A1%A5%E5%9E%8BMMC.png"><img src="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/43-%E5%8D%8A%E6%A1%A5%E5%9E%8BMMC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 43 半桥型 MMC。单相桥臂与半桥子模块，常用于柔直输电、中压变换。子模块可串联扩压，输出电压阶梯细。需要抑制环流，子模块电容占用空间。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">43　半桥型 MMC　<a href="#levels">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p44" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/44-%E5%85%A8%E6%A1%A5%E5%9E%8BMMC.png"><img src="/assets/images/power-electronics-atlas/05-%E5%A4%9A%E7%94%B5%E5%B9%B3/44-%E5%85%A8%E6%A1%A5%E5%9E%8BMMC.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 44 全桥型 MMC。单相桥臂与全桥子模块，常用于柔直、直流电网。能插入负电压，可用于设计直流故障阻断。导通路径更长，需要更多开关和驱动。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">44　全桥型 MMC　<a href="#levels">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<h2 id="system">45–51　系统架构</h2>

回到 10 kV 交流转 800 V 直流的数据中心供电。图 46 让双有源桥（DAB）直接调节输出。如果输出电压固定，隔离级全范围效率也达标，就有机会省去直流后级。如果电压失配带来过大的环流，再对照图 47，看增加独立调压级后，隔离级损耗的下降能否抵消新增一级的损耗。

[45 单级高频链 SST](#p45)　[46 两级 CHB＋DAB](#p46)　[47 三级 CHB＋DAB＋直流后级](#p47)　[48 直流 ISOP](#p48)　[49 直流 IPOP](#p49)　[50 直流 IPOS](#p50)　[51 直流 ISOS](#p51)

<figure id="p45" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/45-%E5%8D%95%E7%BA%A7%E9%AB%98%E9%A2%91%E9%93%BESST.png"><img src="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/45-%E5%8D%95%E7%BA%A7%E9%AB%98%E9%A2%91%E9%93%BESST.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 45 单级高频链 SST。单级高频链固态变压器示例，常用于紧凑交流隔离、研究样机。中间储能少，减少变换级数。换流和故障隔离难，掉电保持时间较短。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">45　单级高频链 SST　<a href="#system">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p46" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/46-%E4%B8%A4%E7%BA%A7CHB%EF%BC%8BDAB.png"><img src="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/46-%E4%B8%A4%E7%BA%A7CHB%EF%BC%8BDAB.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 46 两级 CHB＋DAB。中压交流输入，隔离直流输出，常用于800 V 数据中心、充电站。由双有源桥直接稳压，省去直流后级。公共母线稳压和单元功率分配相互影响。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">46　两级 CHB＋DAB　<a href="#system">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p47" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/47-%E4%B8%89%E7%BA%A7CHB%EF%BC%8BDAB%EF%BC%8B%E7%9B%B4%E6%B5%81%E5%90%8E%E7%BA%A7.png"><img src="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/47-%E4%B8%89%E7%BA%A7CHB%EF%BC%8BDAB%EF%BC%8B%E7%9B%B4%E6%B5%81%E5%90%8E%E7%BA%A7.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 47 三级 CHB＋DAB＋直流后级。中压交流输入，末级独立调压，常用于宽范围直流配电、双向 SST。隔离级可接近匹配点运行，末级单独稳压。多一次能量变换，损耗和环路相互影响增加。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">47　三级 CHB＋DAB＋直流后级　<a href="#system">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p48" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/48-%E7%9B%B4%E6%B5%81ISOP.png"><img src="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/48-%E7%9B%B4%E6%B5%81ISOP.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 48 直流 ISOP。输入串联，输出并联，常用于高压直流降压、电力电子变压器。输入端分担电压，输出端分担大电流。启动分压和模块退出后的电压重分配较难。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">48　直流 ISOP　<a href="#system">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p49" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/49-%E7%9B%B4%E6%B5%81IPOP.png"><img src="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/49-%E7%9B%B4%E6%B5%81IPOP.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 49 直流 IPOP。输入并联，输出并联，常用于并联电源、充电模块。并联扩充电流容量，方便做冗余。模块间可能出现环流，故障时还可能反灌。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">49　直流 IPOP　<a href="#system">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p50" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/50-%E7%9B%B4%E6%B5%81IPOS.png"><img src="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/50-%E7%9B%B4%E6%B5%81IPOS.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 50 直流 IPOS。输入并联，输出串联，常用于高压测试电源、模块化升压。输入端分担电流，输出端叠加电压。输出均压与对地绝缘要求高。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">50　直流 IPOS　<a href="#system">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

<figure id="p51" style="margin:2.5rem auto;max-width:640px;scroll-margin-top:6rem">
  <a href="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/51-%E7%9B%B4%E6%B5%81ISOS.png"><img src="/assets/images/power-electronics-atlas/06-%E7%B3%BB%E7%BB%9F%E6%9E%B6%E6%9E%84/51-%E7%9B%B4%E6%B5%81ISOS.png" width="1440" height="1920" loading="lazy" decoding="async" style="width:100%;height:auto;margin:0 auto" alt="图 51 直流 ISOS。输入串联，输出串联，常用于高压直流互联。输入和输出两侧都能分段承受高电压。单个模块故障可能影响整串，旁路设计复杂。"></a>
  <figcaption style="margin-top:.6rem;font-size:.9em">51　直流 ISOS　<a href="#system">本组目录</a>　<a href="#atlas">总目录</a></figcaption>
</figure>

## 选型时再做一次反向检查

最后四张图可以用来检验接法。高压直流输入、低压大电流输出，先看图 48 的输入串联、输出并联（ISOP）。如果原理图上每个模块的输入都接在同一对母线上，就不能再按串联分压去选器件了。此时看图 49，每个模块都要承受完整的输入电压。

## 延伸阅读

- [TI 电源拓扑图集](https://www.ti.com/lit/ml/sluw001g/sluw001g.pdf) 可对照常见直流变换器的主电路。
- [TI 三相 ANPC 参考设计](https://www.ti.com/lit/ug/tiduez0a/tiduez0a.pdf) 给出了有源钳位桥臂的器件连接。
- [Imperix 模块化多电平变换器示例](https://imperix.com/wp-content/uploads/2018/08/MMC_example_EN.pdf) 展示了半桥子模块和桥臂控制。
- [上一篇 SST 绝缘设计笔记](/articles/aidc-sst-transformer-insulation-design/) 讨论了高频变压器的屏蔽和出线。
