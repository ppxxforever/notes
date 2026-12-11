---
tags:
  - 硬件
  - DCDC
  - BUCK
  - BOOST
data: 2026-12-11
---
DCDC转换器是输入、输出电压类型均为直流的一种开关电源；是一种在[直流电路](https://zhida.zhihu.com/search?content_id=236823418&content_type=Article&match_order=1&q=%E7%9B%B4%E6%B5%81%E7%94%B5%E8%B7%AF&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTcxMjU5OTgsInEiOiLnm7TmtYHnlLXot68iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMzY4MjM0MTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.5Uy-J0z93__kTjXfrksoNaznCIEy6h1ouZnavReBJas&zhida_source=entity)中将一个[电压值](https://zhida.zhihu.com/search?content_id=236823418&content_type=Article&match_order=1&q=%E7%94%B5%E5%8E%8B%E5%80%BC&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTcxMjU5OTgsInEiOiLnlLXljovlgLwiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMzY4MjM0MTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.V_79XKeL1TaiCieuqGC9uecAlAfu9hIhj3UPA-PKHLQ&zhida_source=entity)的电能转换成另一个电压值的电能转换装置
## BUCK

![image.png](https://notes-1361987228.cos.ap-beijing.myqcloud.com/20261211101238428.png)

**输入电容器Cin**：使输入电压平稳；
**输出电容器Cout**：使输出电压平稳；
**肖特基二极管D1/MOS管G2**：在开关开路时为电感提供一条电流通路；由于电感两边电流不能突变，不加二极管或者mos管的话，在电感就或产生极大的反向电动势，会击穿元器件，加了二极管，电压会被钳位固定住。
**电感L1**：存储即将传送至负载的能量。
同步Buck中用**导通电阻极低的专用功率MOSFET**，替代了整流二极管以降低整流损耗

### 工作模式

![image.png](https://notes-1361987228.cos.ap-beijing.myqcloud.com/20261211104148080.png)

- **CCM（连续导通模式 / Continuous Conduction Mode）**
  - **特征**：电感电流始终大于 0，不中断。功率管闭合时线圈中仍有电流，电感磁通不归零（不复位）。
- **BCM（边界导通模式 / Boundary Conduction Mode）**
  - **别称**：临界导通模式（CRM / Critical Conduction Mode）。
  - **特征**：周期结束时电感电流恰好为 0。
  - **控制**：控制器监测到电流归零时立即激活开关。若电流下降斜坡平缓，则延长开关周期。属于**变频系统**。
- **DCM（非连续导通模式 / Discontinuous Conduction Mode）**
  - **特征**：开关周期未结束，电感电流已降为 0。功率开关闭合前，电感已适当“复位”（电流为零）。
- **FCCM（强制连续导通模式 / Force Continuous Conduction Mode）**
  - **特征**：常见于**同步 Buck**。当输出电流减小时，变换器不切换至 DCM，而是允许电感电流反向（产生负电流），强行维持连续导通。
  - **对比**：非同步 Buck 使用二极管，其单向导电性自然防止了电流反向，因此不会进入 FCCM。
### 控制模式
- **电压模式（Voltage Mode）**
  - **原理**：仅反馈输出电压。误差放大器输出与三角波比较，决定 PWM 脉宽。
  - **优缺点**：控制简单、导通时间短、抗噪好；但相位补偿电路复杂。
- **电流模式（Current Mode）**
  - **原理**：检测电感或晶体管电流（通过检测电阻）取代三角波。
  - **优缺点**：双环路（电压+电流）控制较复杂，但相位补偿大幅简化、稳定性高、负载瞬态响应快；**缺点**是容易发生次谐波振荡。
### 主要参数
- **输入/输出电压**：不可超出芯片工作范围，需考虑实际电压波动（如一级 Buck 的浪涌）。
- **输出电流**：需满足持续输出能力，预留峰值与发热余量（降额设计）。
- **纹波**：重点关注轻载情况（轻载纹波通常较大）。建议用示波器（20M带宽、×1探头、就近接地）实测。
- **效率**：轻载效率影响待机功率，重载效率影响温升。
- **瞬态响应**：负载剧烈变化时的稳压能力。输出波动要求越小越好（通常峰峰值在 10% 以下）。
- **开关频率**：常见 500kHz 以上，1.2M~2M 高频亦有。频率越高，开关损耗和散热要求越高，同时影响电感/电容选型。
- **反馈参考电压及精度 (Vfb)**：与外部反馈电阻配合设定输出电压。物料切换时注意 Vfb 差异。常见精度 2% 以下，反馈电阻建议用 1% 精度，阻值不宜过大或过小。
- **线性/负载稳定度**：分别反映输入电压和负载变化时输出稳定性。一般要求 1%，最大不超过 3%。
- **EN 电平**：需满足规格书要求。电阻分压时需考虑及时关断及电压波动。时序控制设计中可能需增加对地电阻用于放电。
### LtSpice 仿真

异步buck
![image.png](https://notes-1361987228.cos.ap-beijing.myqcloud.com/20261211140636017.png)

同步buck
![image.png](https://notes-1361987228.cos.ap-beijing.myqcloud.com/20261211142154208.png)

方针的时候注意不要用理想mos管
仿真的时候参数计算：
根据输出电压得出控制pwm的占空比，即$D=V_{out}/V_{in}$
根据纹波的大小得出电感L1的大小:


