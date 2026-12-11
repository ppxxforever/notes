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

**肖特基二极管D1/MOS管G2**：在开关开路时为电感提供一条电流通路；由于电感两边电流不能突变

**电感L1**：存储即将传送至负载的能量。

同步Buck中用**导通电阻极低的专用功率MOSFET**，替代了整流二极管以降低整流损耗
