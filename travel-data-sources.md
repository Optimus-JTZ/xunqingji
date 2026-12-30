# 城市旅行资料来源与边界

更新：2026-10-14。小程序当前有 390 个可筛选目的地：70 个原有人工整理城市、320 个本次补充目的地。原始天气索引中“钓鱼岛”不是可规划行程的普通旅行目的地，已从目的地清单移除；莱芜等历史地名仍按天气索引保留，但在页面中只作为地区旅行参考。

## 地点资料

- [文化和旅游部全国旅游景区数据服务](https://sjfw.mct.gov.cn/site/dataservice/base)：5A 名录的官方核对入口。
- [Lore Routes 整理的中国 5A 景区清单](https://github.com/tuansuwu/china-5a-scenic-areas)：本次使用的结构化城市与景区对应表，共 373 条；该项目采用 CC BY-SA 4.0，来源为文化和旅游部公布的名录。请留意该项目的经纬度也参考了维基数据等来源，并非景区官方地址。
- [Zheng 等，Scientific Data 2026，旅行游记 POI 数据](https://doi.org/10.1038/s41597-026-06780-9)及[原始数据](https://doi.org/10.6084/m9.figshare.30184726)：本次使用 `POIs_V2.csv` 的 23,736 个地点和 `Edges_Full_Network.csv` 的 126,962 条行程连接。原数据采用 CC BY 4.0。地点来自 2011—2021 年的旅行游记，不是实时景区、餐饮或开放状态清单；地点频次有平台用户偏差。
- POI 匹配优先按城市名称，直辖市区县按坐标近邻筛选；选择两处代表地点时参考历史游记连接度、景点类型与 5A 名录，剔除公司、酒店、交通站点等非景点，并去除同名别称。资料少的城市宁可只展示一处，不补造第二处。
- 发现直辖市区县中心点无法准确代表行政边界后，对北京、天津、上海、重庆的区县旅行看点进行了显式修订，参考[北京景区名录](https://whlyj.beijing.gov.cn/ggfw/ly/202511/t20251119_4287815.html)、[天津文旅线路](https://whly.tj.gov.cn/WZWSREL3Rqc3dsenh3L3N5MS9ybXp4LzIwMjQwNS90MjAyNDA1MjNfNjYzMjAzNC5odG1s)、[上海市公园名录](https://www.shanghai.gov.cn/gwk/search/content/cfa0770c-00d3-4733-ae5a-93ec852c1541)和[重庆博物馆名录](https://whlyw.cq.gov.cn/zwxx_221/bmdt/tzgg/202601/t20260115_15320690.html)等官方资料。其他明显的跨市误配、旧称和重复景区也作了人工修订。
- `travel-profiles.generated.js` 是由上述 CC BY 4.0 / CC BY-SA 4.0 数据和编辑修订生成的衍生地点清单。再分发时应保留本页的来源与许可说明；如对衍生数据作独立发布，请遵守原项目的署名及相同方式共享条款。

历史 POI 数据缺失的城市，改由当地政府或文化和旅游部门资料补核，例如：[伊犁那拉提](https://www.xjyl.gov.cn/xjylz/c112876/200911/ae4c8ae0bae341129faf852b750e6def.shtml)、[克州景区](https://www.xjkz.gov.cn/xjkz/c117530/202309/bf08f96dd96a48799e2c9fda0fcadbed.shtml)、[图木舒克线路](https://zhuanti.mct.gov.cn/xjbt_detail/469.html)、[铁门关线路](https://zhuanti.mct.gov.cn/csxz2022/xjbt/detail_g7yU_734/4500.html)、[五家渠青格达湖](https://www.xjbt.gov.cn/c/2024-07-11/8346983.shtml)、[开州汉丰湖](https://www.cqkz.gov.cn/kz/fzhggwyh_80934/zwxx/dt/202403/t20240301_12980405.html)、[白沙县](https://baisha.hainan.gov.cn/baisha/index.html)、[屯昌木色湖](https://www.mct.gov.cn/whzx/qgwhxxlb/hn_7734/202209/t20220928_936224.htm)、[绥化金龟山庄](https://www.suihua.gov.cn/sh/rwsh/202306/fb39c27f20ac47469e648e09a18455bd.shtml)、[七台河森林旅游](https://www.forestry.gov.cn/c/www/dfdt/550296.jhtml)、[漯河](https://www.henan.gov.cn/2023/01-30/2680736.html)、[文山州](https://zhuanti.mct.gov.cn/dhxlsfn2022/yunnan/detail/2504.html)、[天门](https://wlt.hubei.gov.cn/bmdt/szyw/tm/202605/t20260519_5939281.shtml)、[仙桃](https://zhuanti.mct.gov.cn/mmyghcyt2023/dcxc/detail/5052.html)、[杨凌](https://yangling.gov.cn/zgyl/lyzy/1.html)、[莱芜片区](https://jnly.jinan.gov.cn/col117783/art/2025/art_117783_4780814.html)。景点的当期开放、预约、交通和费用必须以景区官网或当地文旅部门为准。

## 四项评分

风景、亲子、人文、美食的 1—5 心是**旅行主题吸引力的编辑参考**，不是官方等级、景点质量判定或实时客流排名。1 心表示“不建议仅为这个主题专程前往”，不代表当地景点或食物不好。

- 风景、人文、亲子：从地点类型、5A 地点及公开资料所呈现的玩法丰富度保守分档；原先普遍偏高的 70 城评分作了降档，少数全国代表性目的地保留 5 心。历史游记更偏向知名景点，资源少的城市可能被低估。
- 美食：依据明确的地方饮食旅游辨识度作编辑分档；没有餐饮质量、店铺数量和用户评价数据，不能声称是“食物好吃程度”。普通城市采用 2—3 心保守起点，已知美食旅游目的地可为 4—5 心。此项最需要以后引入可核对的餐饮资料后继续校正。
- 评分不参与天气或交通可达性的计算。天气数据的准确性应单独判断。

重新生成补充表：`node scripts/curate-travel-profiles.mjs <POIs_V2.csv> <Edges_Full_Network.csv> <china-5a-scenic-areas.json>`；检查覆盖与评分：`npm run data:check-travel-profiles`。
