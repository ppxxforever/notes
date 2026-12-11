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
- **输入/输出电压**：输入电压是芯片 VIN 引脚承受的供电电压，输出电压是反馈环路调节后送到负载的电压。规格书给出绝对最大额定值（器件不损坏的极限）和推荐工作范围（能正常工作的区间）。输出电压由反馈网络设定，可调范围受内部参考、最小导通/关断时间、占空比能力等限制。
- **输出电流**：电源在指定条件下能够持续提供给负载的电流能力。规格书通常给出额定持续输出电流、峰值电流限值，以及不同输入/输出电压、温度下的降额曲线。它反映功率级（开关管、电感、检流电路等）的载流能力，而非某个瞬时值。
- **纹波**：输出电压上叠加的周期性交流波动，主要来源于开关动作——电感电流纹波在输出电容 ESR 和电容充放电上产生电压波动。通常用峰峰值表示，大小与开关频率、电感值、输出电容容量及 ESR、负载电流有关。轻载时电源可能进入跳周期或低功耗模式，纹波波形和幅值与重载连续模式不同。
- **效率**：输出功率与输入功率之比，即 $\eta = P_{out}/P_{in}$。它衡量芯片及外围功率级把输入电能转换成输出电能的有效程度，损耗来源包括开关损耗、导通损耗、驱动损耗、电感铜损铁损、电容 ESR 损耗等。效率随负载电流、输入输出电压比、开关频率和温度变化，规格书常给出效率-负载曲线。
- **瞬态响应**：负载电流发生阶跃变化（突加或突卸）时，输出电压偏离设定值后再恢复稳定的动态过程。描述量包括输出电压最大偏差（过冲/下冲）、恢复时间、振铃衰减情况。它由反馈环路带宽、相位裕度、输出电容及 ESR、电感等共同决定，反映闭环系统对负载扰动的抑制能力。
- **开关频率**：功率开关管每秒钟导通/关断的次数，单位 Hz。它是电源功率级的基本工作节拍，决定电感电流纹波的频率和输出纹波频率，也直接影响电感量和电容量的选取。开关频率由芯片内部振荡器或外部电阻/同步信号设定，部分芯片支持频率折返或扩频。
- **反馈参考电压及精度 (Vfb)**：Vfb 是芯片内部误差放大器同相端（或反馈比较器）的基准电压，闭环稳态下反馈引脚电压会被调节到等于该基准。输出电压由 $V_{out} = V_{fb} \times (1 + R_1/R_2)$ 设定，R1、R2 为反馈分压电阻。Vfb 精度指该基准电压在工艺、温度、输入电压变化下的偏差范围，通常以百分比表示，直接决定输出电压的设定精度。
- **线性/负载稳定度**：线性稳定度（line regulation）指输入电压在规定范围内变化时输出电压的相对变化量，通常表示为 ΔVout/Vout 或 mV/V；负载稳定度（load regulation）指负载电流从空载到满载变化时输出电压的相对变化量。两者都反映闭环调节后输出对输入扰动和负载扰动的静态抑制能力，是直流层面的指标，与瞬态响应（动态层面）不同。
- **EN 电平**：EN 是使能引脚（Enable）的逻辑输入电平。芯片规定 EN 高于某阈值时开启、低于某阈值时关断.
### LtSpice 仿真

异步buck
![image.png](https://notes-1361987228.cos.ap-beijing.myqcloud.com/20261211140636017.png)

同步buck
![image.png](https://notes-1361987228.cos.ap-beijing.myqcloud.com/20261211142154208.png)

方针的时候注意不要用理想mos管
$$输入输出电压与占空比（V_{in}, V_{out}, D）$$
根据[[伏秒平衡定律]]，稳态下电感两端平均电压为零。图中设置输入为 $24V$，目标输出约为 $5V$。理想占空比公式为：
$$D = \frac{V_{out}}{V_{in}}$$
代入计算：$D = 5V / 24V \approx 0.208$（即 20.8%）。图里给开关周期设为 $2\mu s$（频率 500kHz），因此高边开关导通时间 $T_{on} = 2\mu s \times 0.208 \approx 0.416\mu s$。*(注：原图 PULSE 参数中的 0.96u 与实际 5V 输出目标不符，此处以理论推导为准)*。
$$负载电流与电感（R, I_{out}, L）$$
图中负载设置为 $R = 1\Omega$。在 $5V$ 输出下，基准负载电流为：
$$I_{out} = \frac{V_{out}}{R} = \frac{5V}{1\Omega} = 5A$$
为保证工作在 [[CCM 连续导通模式]]，需设定纹波电流 \(\Delta I_L\)（通常取输出电流的 20%~40%，这里取 30% 即 $1.5A$）。电感量计算公式为：
$$L = \frac{V_{out} \cdot (1-D)}{f_s \cdot \Delta I_L}$$
代入 $500kHz$ 频率计算：$L = \frac{5V \cdot (1-0.208)}{500kHz \cdot 1.5A} \approx 5.28\mu H$。*(注：图中选用 $33\mu H$ 是偏大的工程余量，实际会导致纹波更小，波形更平滑)*。
$$输出滤波电容（C_{out}）$$
电容用于抑制输出电压纹波。设允许的电压纹波 \(\Delta V_{out}\) 为输出电压的 1%（即 $50mV$）。电容计算公式为：
$$C_{out} = \frac{\Delta I_L}{8 \cdot f_s \cdot \Delta V_{out}}$$
代入计算：$C_{out} = \frac{1.5A}{8 \cdot 500kHz \cdot 0.05V} = 7.5\mu F$。实际工程中，因考虑[[等效串联电阻（ESR）]]及动态响应，图中使用了 $220\mu F$ 的电容，远大于理论值，能极大地降低输出纹波。
$$死区时间（Dead Time）$$
为防止上下管同时导通导致 [[直通（Shoot-through）]]，PWM 驱动必须错开。经验值通常取周期的 1%~2%（$10ns$ ~ $100ns$）。图中上管脉冲延时了 $1.020\mu s$，下管导通 $1.000\mu s$ 后关断。中间的 \(0.020\mu s\)（即 $20ns$）就是死区时间，保证电路安全换流。
