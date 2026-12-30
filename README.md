MockGPS · 本地模拟定位器
把自己伪装成一个“位置设备”：持续对外提供当前经纬度，带地图可视化、鼠标定位、Excel报表回放，并给你自己的其他项目提供简单可靠的接入接口。

通讯：Node 24 + TypeScript（原生类型剥离，零构建）+ Fastify 5 + ws
前端：Svelte 5 (符文) + Vite + Leaflet
存储：data/*.json（无数据库）
空闲内存约80MB，空闲CPU ≈ 0（无订阅者时自动停表）
📘启动与部署（含环境要求、生产运行、邻居/手机访问、Docker/systemd、故障排查）参见启动与部署.md

快速开始
npm install
npm run dev
前端开发服务器：http://127.0.0.1:5180
通讯API：http://127.0.0.1:8787/api/v1
生产模式（单端口，后端直接托管前端产物）：

npm run serve          # = npm run build && node server/src/main.ts
# 打开 http://127.0.0.1:8787
其他命令：

命令	作用
npm test	设备单元 + API 测试（62 项，node --test）
npm run test:e2e	真实浏览器端到端验证（24项断言，含瓦片真实性检测）
npm run verify:tiles	像素级瓦片验证（截取区域、解码地图PNG、统计色数/边缘/债务）
npm run verify:warn	验证选到失效源时会弹出提示
npm run verify:nav	验证导航（地址搜索→规划→模拟）与录制调速
npm run verify:pick	验证地图选点（点地图→反查路名→自动规划）
npm run typecheck	服务器tsc --noEmit+ 网站svelte-check
npm run build	构建前端到web/dist
npm run sample	重新生成examples/下一个示例 CSV
npm run clean:data	一键清理运行时数据（路线/设置/录制）
npm run clean:data:dry	预演清理，非实际删除
配置见.env.example（复制.env即可，Node 24 无缝读取，无需dotenv）。

界面
图片 图片
鼠标定位模式
模式	行为	适用
浏览 浏览（默认）	点击地图任意位置 → 立即瞬移	快速跳转点，不会误触发
悬停 hover	鼠标移动即定位（写入 130 毫秒防抖）	沿方向“触摸”位置
拖拽	按住左键连续移动	手动“滑行”
热路径设计保证了流畅度：前端只在本地做 rAF 指数平滑（alpha = 1 - e^(-dt/120ms)），耳机广播 10Hz，屏幕上是 60fps；数据位置不进入Svelte 响应式系统，因此拖动地图不会触发组件重新渲染。

键盘快捷键
按键	作用
Space	回放 播放/暂停
Esc	关闭导入向导
F	切换“跟随”
1//2​3	浏览 / 悬停 / 拖拽
[/]	收起/展开侧栏
瓦片源
默认Esri卫星影像（World Imagery） ——免密钥、WGS-84、全球可用。为什么不是Carto：实测在某些网络（含本机所在的中国网络）下，CARTO对所有z/x/y都返回同一张2513字节、16色的占位图（HTTP 200、带CORS头），地图只显示结构纯色网格。Carto选项仍保留，但已标注「⚠部分网络返回空白占位图」，其fallbackId指向Esri。

可在顶栏切换，每个源都带可用性（⚠不稳/ 仅中国/ 需key）与工具提示：

来源	URL 顺序	CRS	中国可用性	备注
Esri卫星（默认）	{z}/{y}/{x}	WGS-84	✅ 全球 z12–z19	实测色数 4000+
Esri 暗色底图	{z}/{y}/{x}	WGS-84	✅ 全局z≤16	z≥17 为无数据瓦片，已钳制maxZoom=16
Esri 街道图	{z}/{y}/{x}	WGS-84	⚠ 中国z≤13	中国区 z≥14 无数据，已钳制maxZoom=13
卡通 暗色/亮色	{z}/{x}/{y}	WGS-84	❌ 本网络全失效	占位图，保留作排查
开放街道地图	{z}/{x}/{y}	WGS-84	⚠	本机连接超时
高德地图/卫星	{z}/{x}/{y}	GCJ-02	✅ 仅限中国境内	境外返回
天地图	{z}/{x}/{y}	WGS-84	✅ 需要键	顶栏填入，存储 localStorage
Esri 的 URL 是{z}/{y}/{x}（y 之前），与 OSM/Carto/highde 的{z}/{x}/{y}相反。写反不会报错，静默只能返回错位图——新增源时务必确认顺序。

瓦片失效时的变化
这是本项目最容易踩的坑：失效的瓦片源通常返回 HTTP 200 + 正常 PNG，传单不会触发 tileerror，naturalWidth > 0也成立，地图只是变成了一个纯色模型——用户无从判断是“地图没加载”还是“这片区域就这样”。

做了三层防护：

启动探测：对不同断层的瓦片做字节分区比对（真实地图不可能两个远隔重洋的瓦片完全一致，占位图则必然一致）。零阈值、零猜测；颜色数只作辅助显示，唯一的干扰（实测Esri分散瓦片只有75色，任何“色数阈值”都会误伤）。
多档探测：不只探一个缩放级别。因为提供商的覆盖率是按等级分层的（Esri街道图在中国z12正常、z14+完全无数据），而默认应用本开在z15——只探z12会把“一打开就空白”的源判成健康。
手动换源后检查+一键切换：用户从下拉框选到失效源时，后台探测到跑；失败则弹一条提示（相同源只提示一次），带「切到XX」按钮。不会强制改回——尊重选择权，只把事实说清楚。
顶栏的「检测」按钮可随时手动复查当前来源，结果就地显示✓ 正常（3703 色）/ ✗ 返回空白占位图。

高德坐标系是GCJ-02，前端自动做投影（wgs84ToGcj02），真值不变、显示不偏移，切换时reprojectOverlays()会重绘标记与表格。⚠️ webrd0x.is.autonavi.com是非官方公开端点， 仅建议个人本地调试，请走高德开放平台申请密钥。
瓦片自动检测与回退
占位图是HTTP 200，不会触发tileerror，也不会被naturalWidth > 0识别。因此：

启动探测：若初始源非verified（如你手动选了Carto），用「双瓦片稀疏比对」判定——取两个相距很远的断层（全球用北京/巴黎，cn用北京/广州），若千数与一千年即判为占位图。这个比「颜色数阈值」可靠：Esri 稀疏瓦片可能只有 75 色，阈值判别据必然判别。
运行时回退：累计tileerror（8s窗口内3次）才切换，避免偶发5xx误触发。
权力等：每次选择最多自动回退机会（一次fallbackDoneForSelection），并用回退链爆发A→B→A 晕；用户手动换源后会重新获得一次回退机会，且不会被启动探测覆盖。
回退时 toast 提供「再现」，点一下即切回原源
顶栏「检测」按钮可随时调用probeProvider，返回✓ 正常（N 色）或✗ 返回空白占位图。

Excel 导入
支持.xlsx/ .csv（.xls会提示另存）。服务端解析，所以curl也可以导入。

列名自动识别（表头归一化后匹配，支持中英文、全角、带单位备注）：

字段	可识别的列名
纬度	lat latitude lati 纬度 lat_deg y
经度	lng lon long longitude 经度 x
时间	time timestamp datetime date 时间 时间戳 采集时间
速度	speed velocity spd 速度
领地	alt altitude elevation 海拔 高度
驻留	dwell stay 停留 驻留
名称	name label 名称 点名
表头行：自动扫描前10行，取首个同时命中经纬度的行；没有表头则回退第1列=纬度、第2列=经度。
坏行不废整份文件：逐次校验行（数字、±90/±180范围、修理(0,0)），合法行照常入库，坏行返回errors[]（含行号）。
时间：支持ISO、2024/1/2 3:04:05、2024年1月2日、Excel序列日期、10/13位、纯HH:mm:ss（跨午夜自动进一天）。
速度单位：> 60视为km/h自动折成m/s，否则按m/s。
上限：10MB / 200,000点（MAX_IMPORT_BYTES/ MAX_IMPORT_ROWS）。
示例：examples/demo-loop.csv（带计时器）、examples/demo-shanghai-noheader.csv（无表头）。重新生成：powershell -File scripts/make-sample.ps1
回放语义
有时间→时间轴直接用Excel的时间差；倍率整体加速/统计。
没有计时器→ 段时长 = 距离 ÷ 速度。速度优先级：该点速度列 → 默认速度设置。
loop模式：none（到终点停）/ loop（回绕）/ pingpong（来回）。
支持play / pause / resume / stop / seek，seek用二分定位，O(log n)。
加载时按Douglas-Peucker抽取稀仅用于渲染，回放精度不旅途。
录制回放：为什么会有几千公里/小时
记录按20 Hz采样（每50 ms一个点）。如果你快速拖拽鼠标，连续两点可能相距几十米：

50毫秒内移动	等效速度
0.1公里	7200 公里/小时
0.5公里	36,000 公里/小时
1公里	72,000 公里/小时
这不是bug，是数据本身就这么快。右边的「报表布局」对应因此提供了两种回放方式：

模式	行为
原始节奏	严格按录制时的真实时间轴播放（会非常快）
匀速（默认）	忽略录制时间戳，按设定的公里/小时匀速推进
匀速模式可勾选缓动：起步用smoothstep加速度、估计终点终点，总时长与总距离精确固定 （缓动只是把起步/停车的损失摊到中段，中段速度倍率≈1.03）。

导航模拟（零键；可选接入百度提升精度）
左侧「导航模拟」操作：输入起始终点地址，或直接在地图上点选择，然后按设定速度模拟。

两种选点方式
方式	操作
地址搜索	输入关键字 → 下拉建议（自动按到边缘的距离排序，避免同名异地）
地图选点	点输入框右边的自动的📍 → 在地图上点一下 → 反查路名并填入（Esc取消）
选点后卡片会显示解析结果，并标注数据来源：

路名  建国路99号99-15三层   [百度·门牌级]
北京市朝阳区建外街道建国路99号99-15三层
数据来源与精度
配置	地址搜索	地图选点反查路名
无百度 AK（默认）	提名（路名级）	路名级
有百度 AK	百度建议（门牌级）	百度反向（门店级）
实测对比（同一批地址）：

查询	无 AK（OSM）	有 AK（百度）
世纪大道100号	❌ 0条	✅ 上海环球金融中心
建国路93号	❌ 0条	✅ 万达广场东区
深南大道1003号	❌ 0条	✅ 大中华国际金融中心
天安门	✅	✅
所以OSM在中国的门牌号覆盖率实测为0/5，路名等级则完全可用（建国路、南京东路、深南大道都准确）。不配AK也能用，只需地址必须到路名等级。

接入百度（可选，提升到门店级别）
到https://lbsyun.baidu.com/注册 → 控制台 → 应用管理 → 创建应用
应用类型选「服务端」，勾选地理编码 / 逆地理编码 / 地点搜索 / 路线规划
IP白名单填0.0.0.0/0（本地开发公网IP不固定；不填会报status: 210）
把AK写进.env：
BAIDU_AK=你的AK
# 是否让百度也负责路线规划（默认 0：只做地址类，省额度）
BAIDU_ROUTING=0
坐标会自动转换：百度用BD-09，本项目内部恒为WGS-84，坐标转换已在 server/src/http/baidu.ts与web/src/lib/geo/transform.ts实现（实测反查国贸得到「建国路99号」、上海外滩得到「中山东二路1号」，证明转换无误）。

百度失败会自动回退OSM：AK失效、损耗用尽（status: 4/220）、IP校验失败（210）或网络问题时，自动落到Nominatim + OSRM，导航不会整体瘫痪。

路线规划
驾车 / 步行 / 行驶，道路是真实道路长度（实测天安门→国贸：驾车 6.26 km / 步行 5.65 km）。
方案名称显示真实道路（如「俄罗斯 东长安街、西长安街」）。
模拟时长 = 邻近 ÷ 设定速度，可随时用「回放倍率」再加速。
连接你自己的
Base：http://127.0.0.1:8787/api/v1。所有位置接口支持?coord=wgs84|gcj02|bd09（默认wgs84）与?device=<id>。

1. 最简单的：取一次当前位置
curl http://127.0.0.1:8787/api/v1/location
{
  "deviceId": "default", "deviceName": "默认设备",
  "lat": 39.908823, "lng": 116.39747, "alt": 45, "accuracy": 5,
  "speedMps": 8.3, "heading": 47.2,
  "source": "route", "routeId": "r_7f3a2b1c9d",
  "ts": 1764856120123, "seq": 10234, "coord": "wgs84"
}
2. 轮询 / SSE（任何语言互接）
# 服务端推送，text/event-stream
curl -N http://127.0.0.1:8787/api/v1/stream
const es = new EventSource('http://127.0.0.1:8787/api/v1/stream?coord=gcj02');
es.addEventListener('location', (e) => {
  const { lat, lng, speedMps, ts } = JSON.parse(e.data).data;
  console.log(lat, lng);
});
import json, requests
with requests.get("http://127.0.0.1:8787/api/v1/stream", stream=True) as r:
    for line in r.iter_lines():
        if line.startswith(b"data:"):
            msg = json.loads(line[5:])
            print(msg["data"]["lat"], msg["data"]["lng"])
3. WebSocket
const ws = new WebSocket('ws://127.0.0.1:8787/api/v1/ws?coord=gcj02&device=default');
ws.onmessage = (e) => {
  const msg = JSON.parse(e.data);         // {type:'hello'|'location'|'playback'|'devices'|'pong'}
  if (msg.type === 'location') console.log(msg.data.lat, msg.data.lng);
};
// 也可以反写位置（等价于 PUT /location）
ws.send(JSON.stringify({ type: 'location', data: { lat: 39.9, lng: 116.4, coord: 'wgs84' } }));
4. 构造成硬件接收机
curl http://127.0.0.1:8787/api/v1/device/nmea
# $GPGGA,141530.00,3954.5294,N,11623.8482,E,1,08,1.0,45.0,M,0.0,M,,*6A

curl "http://127.0.0.1:8787/api/v1/device/plain"
# 39.908823,116.39747

curl "http://127.0.0.1:8787/api/v1/device/plain?fmt=csv"
# 39.908823,116.39747,45,8.3,47.2,1764856120123
（lat,lng顺序；需要lng,lat时/脚本交互即可。）

5. 完整接口表
方法	路径	说明
获取	/health	健康检查（包含订阅者数量、引擎状态）
获取	/state	全景快照（设备/回放/路线/设置）
放置	/settings	{defaultCoord, defaultSpeedMps}
获取	/location	当前位置（一次性读取）
放置	/location	手动置位{lat,lng,coord?,alt?,accuracy?,heading?,device?}，会抢占回放
获取	/ws	WebSocket 订阅
获取	/stream	SSE 订阅
获取	/devices	设备列表
发布	/devices	新建虚拟设备{id?,name?,lat?,lng?,coord?}
删除	/devices/:id	删除设备（default不可删除）
发布	/routes/preview	multipart 上传，返回列映射 + 前 20 行预览
发布	/routes/import	多部分上传Excel/CSV，或JSON{points:[...], coord?, name?}
获取	/routes	路线列表
获取	/routes/:id	路线详情（?offset&limit&coord）
删除	/routes/:id	删除方向
发布	/playback/start	{routeId, loop?, multiplier?, startAt?, device?}
发布	/playback/pause /resume /stop	回放控制
放置	/playback/seek	{t: 秒}
放置	/playback/speed	{multiplier: 0.05–200}
放置	/playback/loop	{loop: none|loop|pingpong}
获取	/device/nmea	$GPGGA单行文本
获取	/device/plain	lat,lng（?fmt=latlng|csv|json）
发布	/coords/convert	{from,to,lat,lng}或{from,to,points:[...]}，批量上限 10 万点
发布	/recordings/start /stop	录制当前轨迹
获取	/recordings/:device/summary	录制摘要（点数/距离/时长/均速/最高速）
发布	/recordings/:device/to-route	录制转路线，支持uniformSpeed/ speedKmh/rampSeconds
获取	/recordings/:device/export	导出 CSV
获取	/nav/geocode	地址解析（?q=）→ [{name,displayName,lat,lng,type}]；有AK时走百度门牌级
获取	/nav/reverse	反查路名（?lat&lng&coord）→{street, streetNumber, formatted, district, source}
获取	/nav/route	路径规划（?fromLat&fromLng&toLat&toLng&profile&alternatives&coord）
发布	/nav/import-route	规划路线转可中继路线（支持uniformSpeed/ speedKmh/ rampSeconds）
错误统一为{"error":{"code","message","details?"}}，HTTP状态码语义化（400/404/413/422/500）。

6. CORS
默认只监听127.0.0.1时回Access-Control-Allow-Origin: *（无凭证），任何本地项目都可以直接获取。取消像手机一样从邻居访问：

HOST=0.0.0.0 PORT=8787 npm start
# 然后手机浏览器打开 http://<你的内网IP>:8787
此时建议设置白名单：CORS_ORIGINS=http://192.168.1.20:5180,http://192.168.1.20:8787。

多虚拟设备
同一进程里可以有多个“设备”，各自独立位置与回放，用?device=<id>或体里的device区别：

curl -X POST http://127.0.0.1:8787/api/v1/devices \
  -H 'content-type: application/json' \
  -d '{"id":"car-1","name":"测试车","lat":31.23,"lng":121.47}'

curl "http://127.0.0.1:8787/api/v1/location?device=car-1"
curl "http://127.0.0.1:8787/api/v1/stream?device=car-1"
坐标系统
内部权威表示恒为WGS-84。读取时用coord声明来源，读取时用?coord=指定输出。

高德/腾讯 = GCJ-02，百度 = BD-09
GCJ-02 光伏换用不动点迭代（3次，托盘 < 0.1m）
跨境坐标不做偏移（isInChina策略）
项目结构
MockGPS/
├─ server/
│  ├─ src/
│  │  ├─ main.ts              启动 + 优雅退出
│  │  ├─ config.ts            环境变量
│  │  ├─ app.ts               Fastify 装配、全部路由、WS/SSE
│  │  ├─ core/
│  │  │  ├─ coords.ts         WGS/GCJ/BD 转换 + haversine
│  │  │  ├─ route.ts          轨迹预处理/插值/采样
│  │  │  ├─ state.ts          Device（单写者）+ Registry
│  │  │  └─ engine.ts         自调度 tick（无漂移、空闲自停）
│  │  ├─ realtime/hub.ts      WS + SSE 广播（背压丢帧）
│  │  ├─ importer/
│  │  │  ├─ mapping.ts        表头别名 / 单元格 / 时间解析
│  │  │  └─ xlsx.ts           Excel + CSV 导入
│  │  └─ persist/store.ts     原子写 JSON
│  └─ test/                   node:test 单元 + API
├─ web/
│  └─ src/
│     ├─ App.svelte           布局 + 生命周期
│     ├─ components/          面板与地图组件
│     ├─ lib/map/             Leaflet 控制器 + 瓦片源
│     ├─ lib/geo/transform.ts 坐标系 + 抽稀
│     ├─ lib/interaction/     鼠标定位状态机
│     ├─ lib/net/             api.ts + ws.ts
│     ├─ lib/state/           ui.svelte.ts（低频）/ live.ts（热路径）
│     └─ styles/tokens.css    设计令牌
├─ data/                      运行时生成（gitignore）
└─ examples/                  示例 CSV
性能设计要点
无预设时钟：setTimeout自调度+process.hrtime.bigint()真实计算dt，不假设16.67ms。
引擎 20Hz / 广播 10Hz / 前端 rAF 插值：流量减半，观感 60fps。
每打勾 O(1)：路线建设成Float64Array（累积时间/距离），打勾只做二分查找，零对象分配。
空闲自停：无回放、无订阅、无录制 → 勾选循环unref()停表；增加标记收敛后cancelAnimationFrame。
背压丢帧：WS帧是权力等快照，bufferedAmount > 256KB直接跳过本帧，慢客户端不拖累别人。
热路径框架开框架：位置更新只写可变对象+直调marker.setLatLng，不触发组件diff。
速度汇报的精度处理
外部报告的speedMps取仪表时间轴上±0.4s滑动窗口内的瞬时速度，而不是“整段距离÷整段时长”。原因：用户Excel的时钟通常只有秒级精度，整段法将噪声放大成8~15%的工件；滑动窗口能得到稳定的瞬时速度。实测带楼梯的数据，报告值与平均速度< 0.1%。

验证情况
（原文疑似拼写错误，无法翻译）	（原文疑似拼写错误，无法翻译）
设备单元 + API 测试	62项全部通过（1.1s，node --test）
前后端类型检查	0 错误 0 警告（tsc --noEmit+ svelte-check）
生产建设	成功，首屏JS 40.7 KB gzip + Leaflet独立chunk 43.2 KB
真正的浏览器 E2E	23项断言全部通过（含瓦片加载、点击定位、Excel回放、三坐标系读取）
E2E覆盖的实际行为：首屏致命无错误响应、单张瓦片56/56加载成功、WS订阅建立、点击地图→头部seq递增且source=manual、CSV导入120点、回放中位置持续移动且speedMps > 0、三坐标系读数同时正确显示。

已知取舍
回放中禁止鼠标定位：这是刻意设计（单写者模型），UI 会提示“回放进行中，鼠标定位临时取消”。托盘已，先暂停回放或点地图时自动抢占（PUT /location会自动暂停回放）。
live.location恒为WGS-84真值：WS订阅固定用coord=wgs84，坐标转换只发生在渲染层，避免“显示坐标系”污染真值。第三方接入时介入传输?coord=。
高德瓦片为非官方端点：仅建议个人本地调试，请申请官方密钥或使用天地图/Esri修改。
Esri街道/暗灰底图有缩放断档：实测中国区街道图z≥14、全球暗灰底图z≥17返回「无数据瓦片」，已按实测把maxZoom压到13/16，还不等用户看到灰块才发现。
瓦片代理默认关闭：TILE_PROXY=1才启用。它将请求集中到本机出口、放大上游压力、OSM/高德等ToS不允许代理分发；只能在本地自用调试时开启。
空白探测的布拉：双瓦片存储比对能抓住「所有坐标返回同一张图」的占位图，但抓不住「所有坐标都返回同一张真实空白底图」这种极端情况（例如某源在每个 z 都返回纯色海洋图）。像素级统计仅在浏览器可用（节点无颜色OffscreenCanvas），且只作辅助信号。
常见问题
端口被占用→ PORT=8788 npm start（前端dev时同步改API_TARGET）。

地图空白/瓦片加载慢→先用顶栏「检测」确认该源返回占位图；国内建议Esri卫星（默认）或高德（本地自用）或天地图（自备键）。注意Esri街道图在中国z≥14无数据、暗色底图z≥17无数据——这两者已按实测钳制maxZoom。

自动切换了瓦片源→这是空白探测生效（占位图/持续失败）。吐司可点「撤销」切回，或在顶栏自行修改选择。

需要跨域读取瓦片像素→设置TILE_PROXY=1启动硬盘，走同源/api/v1/tiles/:provider/:z/:x/:y.png（200条/5分钟LRU服务器）。

坐标有300–500m偏移→你用的瓦片是GCJ-02（高德/腾讯）却直接传了WGS-84。用?coord=gcj02或让前端自动投影。

.xls打不开→ 旧格式不支持，另存为.xlsx或.csv。

导入后回放速度很奇怪→检查是否带计时器。带计时器的速度路线以计时器为准，倍率才是调速旋钮；没有计时器的才用“基础移动”。

许可与合规
本项目仅用于本地开发与测试。使用高德瓦片时请注意其服务条款（非官方端点为个人调试目的）；请申请官方密钥，或改用 OpenStreetMap / 天地图 / Carto。
