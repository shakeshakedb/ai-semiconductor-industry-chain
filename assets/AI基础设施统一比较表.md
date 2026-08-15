# AI 基础设施统一比较表

> 用于比较同类 AI 服务器/机架、数据中心项目、电力系统、热管理方案或同板块公司。先固定任务、地点、功率密度、冗余、产品阶段和截止日，再比较指标。

## 一、任务与证据边界

| 字段 | 对象 A | 对象 B |
|---|---|---|
| 产品/项目/公司/版本 |  |  |
| 工作负载与规模 |  |  |
| 地点、气候、电网/法规 |  |  |
| rack kW / IT MW / facility MW |  |  |
| 冗余与故障域 |  |  |
| 截止日期 |  |  |
| 阶段（design/sample/FAT/construction/shipment/SAT/utilization/revenue） |  |  |
| 最高证据等级 |  |  |

## 二、服务器与机架比较

| 字段 | 对象 A | 对象 B | 是否可直接比较 |
|---|---|---|---|
| accelerator/CPU/DRAM/NVMe |  |  |  |
| scale-up/scale-out/storage/OOB topology |  |  |  |
| NIC/DPU、port、raw/useful bandwidth |  |  |  |
| rack/tray/U 位/重量/维修空间 |  |  |  |
| server/rack average、peak、excursion power |  |  |  |
| AC/DC、power shelf、PSU、busbar、redundancy |  |  |  |
| air/liquid heat capture、flow、temperature |  |  |  |
| BIOS/BMC/firmware/driver/software baseline |  |  |  |
| factory yield、burn-in、SAT、node readiness |  |  |  |
| purchase、integration、service、$/useful hour |  |  |  |

## 三、数据中心项目比较

| 字段 | 对象 A | 对象 B | 是否可直接比较 |
|---|---|---|---|
| land/site control 与 permits |  |  |  |
| utility request/agreement/energized MW |  |  |  |
| facility MW / critical IT MW |  |  |  |
| in-place/construction/future capacity |  |  |  |
| available/pre-committed/committed/utilized |  |  |  |
| owned/leased/JV/managed equity boundary |  |  |  |
| rack density、liquid cooling、network/fiber |  |  |  |
| annual PUE/WUE 与 measurement boundary |  |  |  |
| commissioning、availability、common-mode test |  |  |  |
| capex/MW、rent/kW、power cost、utilization/ROIC |  |  |  |
| ready-for-service 与 customer move-in 日期 |  |  |  |

## 四、电力系统比较

| 字段 | 对象 A | 对象 B | 是否可直接比较 |
|---|---|---|---|
| voltage、phase、MW/MVA、PF/THD |  |  |  |
| transformer/switchgear/UPS topology |  |  |  |
| N/N+1/2N、A/B independent path |  |  |  |
| efficiency curve 与 load/temperature |  |  |  |
| short-circuit/protection/grounding boundary |  |  |  |
| power excursion、hold-up、BBU/BESS |  |  |  |
| generator/onsite generation MW、fuel、duration |  |  |  |
| factory slot/FAT/shipment/energization |  |  |  |
| availability、failure recovery、MTTR |  |  |  |
| cost/MW、lead time、service/spares |  |  |  |

## 五、热管理比较

| 字段 | 对象 A | 对象 B | 是否可直接比较 |
|---|---|---|---|
| air/RDHx/cold plate/immersion route |  |  |  |
| design heat kW 与 liquid capture ratio |  |  |  |
| coolant、supply/return temperature、flow |  |  |  |
| pressure drop、pump/fan power |  |  |  |
| cold plate/CDU/FWS/heat rejection boundary |  |  |  |
| approach temperature 与 ambient condition |  |  |  |
| water chemistry/material compatibility |  |  |  |
| pump/control/leak redundancy and test |  |  |  |
| kW qualification、installation、SAT、long-run |  |  |  |
| cost/kW heat、PUE/WUE、maintenance/MTTR |  |  |  |

## 六、统一六维公司比较

| 维度 | 公司 A | 公司 B | 证据与日期 |
|---|---|---|---|
| 产品和 AI 负载适配 |  |  |  |
| 工程、软件、标准与系统整合 |  |  |  |
| 制造、产能、供应链与交付 |  |  |  |
| 客户 qualification、installed base 与服务 |  |  |  |
| 成本、规模、财务、资本与利用 |  |  |  |
| 可靠性、地域、合规与反证 |  |  |  |

## 七、阶段、证据与反证

| 项目 | 对象 A | 对象 B |
|---|---|---|
| 官方规格/标准支持的结论 |  |  |
| 厂商自测、路线图和测试条件 |  |  |
| 监管/客户/FAT/SAT/运营交叉证据 |  |  |
| 当前最高阶段与规模 |  |  |
| 缺失数据和不可比项 |  |  |
| 条件式判断 |  |  |
| 三项反证条件 |  |  |
| 下一验证日期/节点 |  |  |

## 八、结论模板

在工作负载____、地点____、rack/IT/facility power____、冗余____、冷却边界____、运营期间____、项目阶段____和截止日____的条件下，对象____在____方面证据更强。结论不能外推到____。最高等级证据为____，仍缺____。若出现____、____或____，应修改或撤销判断。
