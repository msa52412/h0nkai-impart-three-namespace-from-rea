# 崩坏3 · 各版本 dispatch 密钥与对接必要信息

整理日期：2026-11-05（2026-12-17 更新：补充 9.2.0 key 与 GenKey 推导算法，见 §3.1 / §4.2 / §十一）
适用范围：本地私服对接（7.6 客户端 + srv76 服务端；9.2 客户端 + KianaBH 9.2 适配）
结论口径：**只写实测确认过的**，未验证的一律标注「未验证」。

---

## 一、一句话结论

dispatch / gateway 用的是 **AES-256-ECB + PKCS7 + Base64**，key 是**按 `x.y` 版本分组的静态常量**。

> **2026-12-17 更正**：原文写「不能从版本号推导」是**错的**。反汇编 7.0 客户端
> `MoleMole.DispatchDecryption.DispatchDecryptionUtil::GenKey`（RVA `0x9C5580`）后确认：
> **key = hex( MD5( 主.次版本号 + "bgyzmmhy" ) )**（32 个 ASCII 字符）。
> 7.6 / 8.2 / 8.3 / 8.4 / 8.5 / 8.8 / 9.0 / 9.2 八把 key 全部符合该公式（见 §十一）。
> 社区表 / 内存 dump 只是「提前把公式结果抄下来」而已。

---

## 二、加密算法（已确证）

| 项 | 值 |
|---|---|
| 算法 | AES-256-**ECB** |
| 填充 | PKCS7 |
| 编码 | Base64（密文传输形态） |
| 明文 | JSON（dispatch / gateway 应答都是） |
| IV | 无（ECB） |
| key 长度 | 32 个 **ASCII** 字节（不是 64 位 hex 串的二进制形式） |
| 作用范围 | `/query_dispatch`、`/query_gateway`，**错误应答同样加密** |

判据旁证：同一版本四个区服（gf/os/jp/kr）的 80 字节密文，block1/2/4/5 完全一致，
只有 block3（区服字段）不同 —— 只有无 IV 的 ECB 才会这样。

---

## 三、各版本 key 一览

### 3.1 本机实测提取

| 版本 | key（32 ASCII 字符） | 来源 | 验证 |
|---|---|---|---|
| **7.6.0**（含 7.6.x 全系列） | `0e1379a5a43c4f9c3196f7bc8c1ea0bb` | 客户端进程内存 dump + 滑窗扫描 | 解 gf/os/jp/kr/pc01 全部得合法 JSON 并回显版本号 |
| **9.2.0**（9.2 CN 客户端） | `e90215768d9f43c4a17ef5f3fc3d3e60` | 静态推导：`md5("9.2bgyzmmhy")`（§十一） | **已验证**：解官方 9.2 `/query_gameserver` 密文（`D:\BH3\9.2\dump\official_92_gameserver.b64`）得合法 JSON；本地 KianaBH 回包也用它解开 |

> 9.2 的 key **没有**在客户端内存里以 32B 明文出现：用 7.6 的 `probe76c` 同款全量 dump
> （`D:\BH3\9.2\dump\full_1388.bin`，2443 MiB，含 MEM_MAPPED）+ `scan_bench.exe` 逐字节
> 全窗口 AES-NI 扫描官方 9.2 密文首块 `a957c2f3961f5410fcfd523fd203de80`，**0 命中**；
> UTF-16 / 空格 hex 候选同样 0。它是 `GenKey()` 运行时由版本号现算的（§十一）。

### 3.2 社区公开表（KianaBH3 fork `946923759/KianaBH3`，比上游多 3 条）

| 版本 | key | 本机验证 |
|---|---|---|
| 8.2.0 | `bcc42b2e8f219fb8382dd6ed6ed46468` | = `md5("8.2bgyzmmhy")`（公式吻合） |
| 8.3.0 | `fd8e2f9318589c2044897a02d37e5b7a` | = `md5("8.3bgyzmmhy")`（公式吻合） |
| 8.4.0（8.4.13 同） | `18a977d73bcd7e3a721225b0174df179` | = `md5("8.4bgyzmmhy")`（公式吻合） |
| 8.5.0（8.5.13 同） | `384d8418d4d5f24283a00425aeb80b4d` | **已验证**（解官方在线 dispatch）；= `md5("8.5bgyzmmhy")` |
| 8.8.0 | `ae6372aeb35194560c1812ed02c8c5c9` | **已验证**；= `md5("8.8bgyzmmhy")` |
| 9.0.0 | `58260189ad8b4ab54d3dde91cb3b24d3` | **已验证**；= `md5("9.0bgyzmmhy")` |

补充：9.0.0 这条在 KianaBH 源码里是空格分隔的逐字节 hex
（`35 38 32 36 ...`），要 `Split(' ')` 后 `Convert.ToByte(b,16)` 才是 ASCII 串，
直接当 hex 二进制用会解不开 —— 这是个容易踩的坑。
9.2 回填 `ConfigManager.InternalAesKeys["9.2.0"]` 时用的也是这种空格分隔写法
（`65 39 30 32 ...`）。

### 3.3 尚未覆盖

| 版本 | 状态 |
|---|---|
| 7.0.x | 本机未提取（当时 7.0 私服已能跑，未做内存提取） |
| 7.6 之前 / 8.0~8.1 | 社区表里就没有，需要自己 dump |
| 8.6 / 8.7 | 社区表缺号 |

---

## 四、key 的存放机制与规律

### 4.1 存在哪

- **不在客户端可执行代码里**，而在配置 `Config/Hotfix.json` 的 `AesKeys` 字段
  （`Dictionary<string,string>`，值是空格分隔的逐字节 hex）
- Hotfix 由 `https://proxy1.neonteam.dev/{domain}/query_gameserver` 这类第三方镜像代理下发
- 运行期 key 会以 32 字节明文常驻进程内存（GC 堆里成对出现，间隔 0x80），
  这就是 dump 能扫到的原因

### 4.2 三条规律（实测得出）

1. **粒度是 `x.y`**，小版本共用一把（8.4.13 = 8.4.0，8.5.13 = 8.5.0，
   推得 7.6.x 全系列一把）
2. **key 由版本号 + 固定盐 MD5 得到**（2026-12-17 更正，原「无哈希关系」结论作废）：
   `key = hex(MD5(shortVersion + "bgyzmmhy"))`，`shortVersion` = `主.次`（如 `9.2`）。
   之前穷举没命中是因为不知道盐值（`"bgyzmmhy"` 是 7.0 客户端里的字符串字面量）
3. **跨版本必换 key**：7.6 的 key 解 8.5/8.8/9.0 全是乱码，反之亦然

---

## 五、7.6 的 key 是怎么挖出来的（可复用流程）

整体思路：**先 dump 进程内存，再拿官方密文首块当靶子，用 32 字节滑窗当候选 key 逐个试解。**

### 5.1 前置限制

7.6 客户端有进程保护：管理员权限下 `OpenProcess` 能成功，但
`EnumProcessModulesEx` / `ReadProcessMemory` 全部 `ACCESS_DENIED`，
procdump、任务管理器创建转储同样失败。
**只有已经注进进程里的 DLL 才能 dump。**

### 5.2 步骤

1. 注入 `version.dll`（probe76c 载荷）：IAT hook `getaddrinfo`/`connect`，
   按 OID 放行自签证书，用 `VirtualQuery` 全量 dump
2. dump 格式 `BHDMP001`：8B magic + u32 区域数 + 每区域 `{u64 base, u32 size, u32 protect, data}`
3. 离线 `scan_bench.exe --scanfile <dump> --target <官方密文首块>` 扫描
4. 实测：1989 MiB dump 用时 1.5 秒，扫出 **14 处命中，全部是同一把 key**

### 5.3 判据必须用 L3（关键）

「解密后像 JSON」这个判据分三级，只有最严的能用：

| 级别 | 条件 | 50 万随机 key 的误报 | 换算扫 4 GiB |
|---|---|---|---|
| L1 | 首字节 `{` | 1997 次（0.40%） | 约 1700 万假候选 |
| L2 | 前缀 `{"` | 13 次 | 约 11 万假候选 |
| **L3** | `{"` + **前 16 字节全可打印** | **0 次** | 约 0.06 个 |

L3 的交叉矩阵是干净的：6 个版本 key 两两互解，对角 6/6 命中，非对角 0/30。

### 5.4 扫描速度

| 实现 | 每窗口耗时 | 扫 4 GiB |
|---|---|---|
| Python | 3510 ns | 4.2 小时（不可用） |
| 纯 C | 242 ns | 17 分钟 |
| C + AES-NI | 41.3 ns | 3 分钟 |
| C + AES-NI + 8 线程 | **5.7 ns** | **24 秒** |

dump 写盘速度实测 1860 MiB/s。

### 5.5 两个必踩的坑

- `malloc` 大块可能停在 `MEM_RESERVE`，`VirtualQuery` 看不到 → 必须 `VirtualAlloc(..., MEM_COMMIT)`
- 非 `volatile` 的填充循环会被 `-O3` 当成死存储删掉，页面根本不 commit → 要 `volatile` 写
- `WriteFile` 直接从只读页写会返回 **1784 (ERROR_INVALID_USER_BUFFER)** → 先拷到可写中转缓冲

---

## 六、7.6 服务端对接必要配置（srv76）

### 6.1 端口与路径

| 项 | 值 |
|---|---|
| HTTPS / HTTP / 静态 | 443 / 8081 / 80（nginx） |
| 游戏服（**TCP**，非 KCP） | 16100 |
| 部署形态 | **self-contained**（run\ 里带 coreclr.dll，本机没装 .NET 8） |
| 数据库 | `run\data\pemukul.sqlite` |
| 发布命令 | `dotnet publish Server/Server.csproj -c Release -r win-x64 --self-contained true -o run` |

### 6.2 运行期开关（`run\` 下，改文件不用重编译）

| 文件 | 作用 | 当前值 |
|---|---|---|
| `dispatch_encrypt.txt` | `"0"` → 关加密回明文（7.6 客户端会判失败，仅调试） | 缺省 = 开 |
| `dispatch_key.txt` | 换版本 key（32 ASCII 字符） | 缺省 = 内置 7.6 |
| `local_data.txt` | `"1"` → 把三个 `*_use_asset_boundle` 置 0 | 1 |
| `dispatch_scheme.txt` | dispatch 下发的 scheme | https |
| `region_name.txt` | 区服名 | pc01 |

### 6.3 网络接管

- hosts 托管块 `# >>> BH3 srv76 managed block (onekey.py) >>>`，共 **84 个域名**，幂等写入
- mitm 根证书装到「用户 + 本机」两个存储
- 系统代理 `127.0.0.1:8891`（mitmdump）；**mitmdump 没起却留着代理会直接断网**
- 一键脚本：`_launch\onekey.py`（start / stop / restore / status / hosts-apply）
  + 4 个 GBK/CRLF 的 bat

### 6.4 客户端侧注入（`D:\BH3\BH3_v7.6.0_b6f1709c3910`）

| 文件 | 作用 |
|---|---|
| `version.dll`（192512 字节版） | version 代理 + 加载 probe76b + IAT hook + 证书放行；**该版本不含 dump 逻辑** |
| `probe76b.dll` | 实际载荷：hook getaddrinfo/connect/CertVerifyCertificateChainPolicy |

---

## 七、资源版本的链条（卡关顺序）

```
query_dispatch → query_gateway
  → {asset_bundle}/data/editor_compressed/DataVersion.unity3d
  → {asset_bundle}/{event|ai}/.../ResourceVersion.unity3d
  → {asset_bundle}/data/.../patch/patchconfig.xmf
  → 逐个数据包（<数字>_<CRC> 命名）
```

三份清单都是 UnityFS 包、**整体 XOR 0xA5**，内含一个 TextAsset，内容三行结构：
第 1 行 257 字符 hex 头（**不能动**，改了报 `Path is empty`）、第 2 行总数、其后每行一条 JSON。
文件真实路径 = `<RD>/editor_compressed/<N>_<CRC>`。

**已验证的死路（别重复）**：

| 做法 | 结果 |
|---|---|
| 清单清空 | `ArgumentException: Path is empty` |
| 同名替身文件 | 能下但 CRC 不符 → 无限重试卡 0%/98% |
| 替身比原文件小 | 断点续传拿 **416** → 客户端 `CKDNECNCLFA` 直接崩 |
| nginx `max_ranges 0` | 消掉 416，但 CRC 那条过不去 |

---

## 八、本轮（11:00~11:17）新结论：卡死不是协议层

### 8.1 现象与误判

之前把弹窗里的 `InvalidOperationException: code is invalid. code:243` 当成 **opcode 不匹配**
（7.0 服务端里 243 = `FinishIslandEventReq`），方向错了。

真实情况：`code:243` 是 **MessagePack 的 `0xF3`**，即 negative fixint 标记字节。
调用栈是 `MessagePack.Decoders.InvalidUInt64.Read` → `MoleMole.Bake.MsgPackUtils.Deserialize[T]`，
发生在**反序列化本地资源**时，跟网络包无关。

### 8.2 真正的崩溃点

客户端 `output_log.txt` 第 524 行（极早，SDK 初始化之后、连游戏服之前）：

```
NullReferenceException
  at MoleMole.ExcelMeta.StigmataMetaDataReaderExtend.CalculateEvoList(...)
  at ...BuildMap()
  at ...<LoadFromFileAndBuildMapAsync>d__8.MoveNext()
```

**圣痕配置表加载空引用**，之后 `code:243` 才开始刷屏（23 万行日志里绝大多数是它）。
表现就是 `BH3.exe` 的 `Responding=False`、内存涨到 2 GiB 左右、UI 彻底卡死。

### 8.3 另一处独立问题：/alive 404

7.6 客户端新增了存活探测，登录拿到 gateway 后每秒发一次 `HEAD /alive`。
7.0 服务端没有这条路由 → 404 → 客户端判定「服务器不可用」，原地重试，**始终不连 16100**。
已在 `Server/Http/ExtraEndpoints.cs` 补上（GET/HEAD/POST 一律 200 +
`{"retcode":0,"message":"OK"}`），修完 404 消失。

### 8.4 当前判断

`Data/data` 下 421 个文件（535 MiB）是 7.0 的 data 资源，客户端下载后确实在用。
7.0 的 `StigmataMetaData` 结构对 7.6 客户端不成立，`CalculateEvoList` 里取字段取到 null。
移走缓存后客户端会**重新下载**（`data_use_asset_boundle=0` 并不能阻止下载），所以这条路没走通。

**下一步的关键方向**（未验证，供下轮直接切入）：
- 用 7.6 自带的 `BH3_Data/StreamingAssets/ctable.dat`（28 MB，加密）作为配置表来源，
  而不是 7.0 的 data 包
- 或者只替换 Stigmata 相关的单个资源，其余保留
- 或者让服务端 `DataVersion` 不触发配置表更新（这条没试过）

---

## 九、文件清单

| 用途 | 路径 |
|---|---|
| 服务端源码 | `D:\BH3\srv76\server-v2\` |
| 服务端运行目录 | `D:\BH3\srv76\server-v2\run\` |
| **服务端文件日志（本轮新增）** | `run\logs\server-YYYYMMDD-HHMMSS.log` |
| 一键启停 | `D:\BH3\srv76\_launch\onekey.py` |
| 服务端资源 | `D:\BH3\srv76\runtime\web\asset_bundle\android01\1.0\{data,event,ai}` |
| 7.0 原版资源 | `D:\BH3\7.0\app\runtime\web\asset_bundle\overseas01\1.1` |
| 内存 dump 工具 | `D:\BH3\analysis\probe76\`（probe76c.c / test_host.c） |
| 扫描与验证 | `D:\BH3\analysis\keyverify\`（scan_bench.c / dump_read.py / 验证报告.md） |
| dump 产物 | `D:\BH3\analysis\dump76\dump76_104459.bin`（**2 GB，含账号 token，待删**） |
| 崩溃现场日志 | `D:\BH3\analysis\output_log_crash_1112.txt`（20 MB） |
| 客户端日志 | `%USERPROFILE%\AppData\LocalLow\miHoYo\崩坏3\output_log.txt` |
| 客户端资源缓存 | `%USERPROFILE%\AppData\LocalLow\miHoYo\崩坏3\Data\data\`（421 个，可删） |

---

## 十、待办

1. **清理** `D:\BH3\analysis\dump76\dump76_104459.bin`（2 GB，含 token）
2. 解决 Stigmata 配置表结构不兼容（见 8.4 三个方向）
3. 7.6 协议层还没真正验证过 —— 客户端从未成功连上 16100 并跑完后登录包
4. `%LOCALAPPDATA%Low\miHoYo\崩坏3\Data\` 下留了两份备份
   （`data_70cache_1101`、`data_70cache_1101.txt`），确认无用后可删

---

## 十一、key 生成算法（2026-12-17 新增，静态推导，已全版本验证）

### 11.1 公式

```
shortVersion = 主.次（如 "7.6"、"8.5"、"9.0"、"9.2"）
key          = hex( MD5( shortVersion + "bgyzmmhy" ) )   // 32 个小写 hex ASCII 字符
```

- 盐值字面量 **`bgyzmmhy`**（7.0 客户端字符串字面量索引 `36707`）
- 代码位置（7.0）：`MoleMole.DispatchDecryption.DispatchDecryptionUtil::GenKey`
  RVA `0x9C5580`，符号表 `D:\BH3\7.0\reaout\data\bh3_symtab.tsv`，
  二进制 `D:\BH3\7.0\7.0\BH3_Data\Native\UserAssembly.dll`
- 同类的还有 `TryDecryptStringFromAesAndConfusion`（RVA `0x9C5B70`）、
  `DecodeConfusion`、`GenConfuseTable`、`RecursionDecodeConfusion`、`TryDecryptStringFromAes`
  —— 即 9.2 元数据里的 `MoleMole.DispatchDecryption` / `NDMIMMPIIBK` 6 个方法（索引 410312–410317）

### 11.2 全版本验证表（8/8 命中）

| 版本 | md5(x.y + "bgyzmmhy") | 与已知 key 一致 |
|---|---|---|
| 7.6 | `0e1379a5a43c4f9c3196f7bc8c1ea0bb` | ✅（dump 扫描得到的 key） |
| 8.2 | `bcc42b2e8f219fb8382dd6ed6ed46468` | ✅（社区表） |
| 8.3 | `fd8e2f9318589c2044897a02d37e5b7a` | ✅（社区表） |
| 8.4 | `18a977d73bcd7e3a721225b0174df179` | ✅（社区表） |
| 8.5 | `384d8418d4d5f24283a00425aeb80b4d` | ✅（社区表 + 官方在线验证） |
| 8.8 | `ae6372aeb35194560c1812ed02c8c5c9` | ✅（社区表 + 官方在线验证） |
| 9.0 | `58260189ad8b4ab54d3dde91cb3b24d3` | ✅（社区表 + 官方在线验证） |
| **9.2** | **`e90215768d9f43c4a17ef5f3fc3d3e60`** | ✅（解官方 9.2 `/query_gameserver` 密文成功） |

任意新版本（8.6/8.7/9.1/9.3…）都可以直接算，不必再 dump 内存：

```python
import hashlib
key = hashlib.md5(b"9.2bgyzmmhy").hexdigest()   # e90215768d9f43c4a17ef5f3fc3d3e60
```

```csharp
// KianaBH: ConfigManager.InternalAesKeys 里是空格分隔的逐字节 hex
string sp = string.Join(" ", Encoding.ASCII.GetBytes(key).Select(b => b.ToString("x2")));
// 9.2.0 -> "65 39 30 32 31 35 37 36 38 64 39 66 34 33 63 34 61 31 37 65 66 35 66 33 66 63 33 64 33 65 36 30"
```

### 11.3 9.2 适配落地记录

- 服务端：`D:\BH3\9.2\server\src\KianaCommon\KianaBH.Util\ConfigManager.cs`
  `InternalAesKeys["9.2.0"]` 已填真实 key（空格分隔 hex）；`dispatch_plain.txt` 明文开关已删除
- 自测：本地 KianaBH `/query_dispatch?version=9.2.0_gf_pc`、`/query_gateway?version=9.2.0_gf_pc`
  返回 Base64 密文，用 `e90215768d9f43c4a17ef5f3fc3d3e60` 解密得合法 JSON
- 客户端侧环境（登录联调用）：
  - `D:\BH3\9.2\client\dbghelp.dll`：早期证书放行代理（转发到 `dbghelp_real.dll`，
    日志 `client\dbghelp_proxy.log`），实测 `cert bypass patched` 生效
  - `D:\BH3\9.2\client\BH3_Data\Plugins\Astrolabe.dll`：v6 代理（同样打证书放行补丁）
  - `tools\hosts_toggle.py apply/restore`：hosts 指向 127.0.0.1（备份 `hosts.bak-bh3-92-*`）
  - `tools\https_proxy.py`：443 自签 TLS → 127.0.0.1:80（需常驻，否则客户端「网络连接失败」）
- 9.2 客户端**内存里没有 32B 明文 key**（全量 dump + AES-NI 全窗口扫描 0 命中），
  原因是 `GenKey()` 运行时现算；所以对 9.x 以后不要再走 dump 扫描，直接用 §11.1 公式
