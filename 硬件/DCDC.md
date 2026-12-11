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

将BUCK电路工作模式大概可分为四种：**连续模式（[CCM](https://zhida.zhihu.com/search?content_id=236823418&content_type=Article&match_order=1&q=CCM&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTcxMjk2NDUsInEiOiJDQ00iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMzY4MjM0MTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.Atv2ul-H6j58fQ69jQkVQkLfzy1cKC7SuVVd4hYWOb0&zhida_source=entity)）**、**临界模式（[BCM](https://zhida.zhihu.com/search?content_id=236823418&content_type=Article&match_order=1&q=BCM&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTcxMjk2NDUsInEiOiJCQ00iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMzY4MjM0MTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.cTzi_yXGqMVcow0pKz88jYHcSzPB4GYJEWmyEth3S7I&zhida_source=entity)）**、**非连续导通模式（DCM）**、**强制连续导通模式（[FCCM](https://zhida.zhihu.com/search?content_id=236823418&content_type=Article&match_order=1&q=FCCM&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTcxMjk2NDUsInEiOiJGQ0NNIiwiemhpZGFfc291cmNlIjoiZW50aXR5IiwiY29udGVudF9pZCI6MjM2ODIzNDE4LCJjb250ZW50X3R5cGUiOiJBcnRpY2xlIiwibWF0Y2hfb3JkZXIiOjEsInpkX3Rva2VuIjpudWxsfQ.o1nbpwKYHWt5R-VjlGdgtP-sGatqTXG7GQkyhd-W8K8&zhida_source=entity)）**。

![image.png](https://notes-1361987228.cos.ap-beijing.myqcloud.com/20261211104148080.png)

- **[[CCM]]（连续导通模式 / Continuous Conduction Mode）**
  - **特征**：电感电流始终大于 0，不中断。功率管闭合时线圈中仍有电流，电感磁通不归零（不复位）。
- **[[BCM]]（边界导通模式 / Boundary Conduction Mode）**
  - **别称**：临界导通模式（CRM / Critical Conduction Mode）。
  - **特征**：周期结束时电感电流恰好为 0。
  - **控制**：控制器监测到电流归零时立即激活开关。若电流下降斜坡平缓，则延长开关周期。属于**变频系统**。
- **[[DCM]]（非连续导通模式 / Discontinuous Conduction Mode）**
  - **特征**：开关周期未结束，电感电流已降为 0。功率开关闭合前，电感已适当“复位”（电流为零）。
- **[[FCCM]]（强制连续导通模式 / Force Continuous Conduction Mode）**
  - **特征**：常见于**同步 Buck**。当输出电流减小时，变换器不切换至 DCM，而是允许电感电流反向（产生负电流），强行维持连续导通。
  - **对比**：非同步 Buck 使用二极管，其单向导电性自然防止了电流反向，因此不会进入 FCCM。

DCDC的反馈(Feedback)控制方式有**[电压模式](https://zhida.zhihu.com/search?content_id=236823418&content_type=Article&match_order=1&q=%E7%94%B5%E5%8E%8B%E6%A8%A1%E5%BC%8F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTcxMjk2NDUsInEiOiLnlLXljovmqKHlvI8iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMzY4MjM0MTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.ZzveeDDHC10eKp9t5qB-LbS8byMsoVzupRFKpa9VMPE&zhida_source=entity)**(Voltage Mode)、**[电流模式](https://zhida.zhihu.com/search?content_id=236823418&content_type=Article&match_order=1&q=%E7%94%B5%E6%B5%81%E6%A8%A1%E5%BC%8F&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTcxMjk2NDUsInEiOiLnlLXmtYHmqKHlvI8iLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMzY4MjM0MTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.jpI3iHgXzXmvPqKN1GdjOUvCFtcc9ZJpyU_HwEuttcs&zhida_source=entity)**(Current Mode)、**[迟滞控制](https://zhida.zhihu.com/search?content_id=236823418&content_type=Article&match_order=1&q=%E8%BF%9F%E6%BB%9E%E6%8E%A7%E5%88%B6&zd_token=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJ6aGlkYV9zZXJ2ZXIiLCJleHAiOjE3OTcxMjk2NDUsInEiOiLov5_mu57mjqfliLYiLCJ6aGlkYV9zb3VyY2UiOiJlbnRpdHkiLCJjb250ZW50X2lkIjoyMzY4MjM0MTgsImNvbnRlbnRfdHlwZSI6IkFydGljbGUiLCJtYXRjaF9vcmRlciI6MSwiemRfdG9rZW4iOm51bGx9.vCudRHlqsb9mD4PWxKrkm06Z2dphUVJU8erLzFDQH-4&zhida_source=entity)**(Hysteretic Mode)、**COT**、**Peak-Current**等