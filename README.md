# 影行（ShadowRoute）

**Android 虚拟定位 + 路线模拟工具（1.0.1）**

影行（ShadowRoute）是一个基于 Android 调试 API 与百度地图的虚拟定位应用。它可以在不 Root 的情况下，通过系统“模拟位置信息应用”机制修改当前位置，并支持在地图上打点、生成路线、按设定速度自动沿路线移动。

> 本项目基于开源项目 [ZCShou/GoGoGo（影梭）](https://github.com/ZCShou/GoGoGo) 修改而来，遵循 GPL-3.0。
> 仅供学习、开发调试与个人测试使用，**严禁用于考勤代打卡、校园跑代跑、游戏作弊或任何侵犯他人权益的用途**。

---

## 本次更新（1.0.1）

- 应用更名为 **影行**
- 侧边栏路线模拟换用路线图标，并与历史记录分开，新增「功能项目」分组
- 路线页「定位」改为 **定位到第一个点**：点击后真实模拟定位到第一个途经点，并停止当前路线模拟
- 版本号升级至 1.0.1

## 功能

- **虚拟定位**：地图选点、搜索位置、手动输入经纬度，一键传送
- **路线模拟**：地图上添加多个途经点，生成路线后按设定速度自动移动
- **定位到首点**：一键把虚拟位置跳到路线第一个点
- **后台运行**：路线模拟由前台服务驱动，切换到其他应用后仍会继续
- **速度可调**：默认 20 km/h，可在路线页修改
- **历史记录**：保存最近使用的位置与搜索记录
- **抽屉入口**：路线模拟入口位于左上角「功能项目」分组，不占用悬浮窗
- **精简权限**：不读取电话、相册、通讯录等信息

## 截图

| 侧边栏 | 路线模拟 |
|---|---|
| ![侧边栏](drawer.png) | ![路线模拟](route-firstpoint.png) |

## 下载与安装

1. 到本仓库的 **Releases** 页面下载最新 `ShadowRoute-1.0.1.apk`
2. 在 Android 手机上允许“安装未知来源应用”
3. 安装后打开影行，阅读并同意用户协议

**系统要求**

| 项目 | 要求 |
|---|---|
| Android | 8.1（API 27）及以上 |
| ABI | arm64-v8a |
| 模拟位置 | 需要在开发者选项中选择影行为模拟位置应用 |

> 之前安装过 CNSD 1.0.0 的用户，由于签名更换，请先卸载旧版再安装影行。

## 使用

### 1. 开启开发者选项与模拟位置

1. 设置 → 关于手机 → 连续点击“版本号”开启开发者选项
2. 开发者选项 → **选择模拟位置信息应用** → 选择 **影行**
3. 建议关闭 WLAN，只使用移动网络（部分机型 WLAN 会导致定位闪回真实位置）

### 2. 虚拟定位

打开主界面，在地图上点击位置或搜索地点，点击右下角按钮传送到该位置。

### 3. 路线模拟

1. 左上角菜单 → **功能项目** → **路线模拟**
2. 在地图上依次点击，添加至少 2 个途经点
3. 点 **生成路线**（按标点直线连接）
4. 设置速度（默认 20 km/h），点 **开始**
5. 需要回到起点时，点 **定位到第一个点**
6. 切换到目标应用即可看到位置沿路线移动

> 路线模拟需要把影行设为模拟位置应用；如果未设置，应用会弹窗引导。

## 权限说明

影行只申请与定位直接相关的运行时权限：

| 权限 | 用途 |
|---|---|
| `ACCESS_FINE_LOCATION` | 地图定位、路线起点 |
| `ACCESS_COARSE_LOCATION` | 粗略定位 |
| `ACCESS_MOCK_LOCATION` | 让影行出现在“选择模拟位置信息应用”列表（不会弹授权框） |
| `INTERNET` | 百度地图与网络请求 |
| `ACCESS_NETWORK_STATE` | 网络状态判断 |
| `ACCESS_WIFI_STATE` | 只读 WLAN 状态，用于提示关闭 WLAN |
| `FOREGROUND_SERVICE` | 路线模拟前台服务 |

不申请电话、短信、通讯录、相册/存储、后台位置、悬浮窗、安装应用等权限。

## 版本

- 应用名：影行（ShadowRoute）
- `versionName`：1.0.1
- `versionCode`：10001
- 包名：`com.cnsd.app`

## 构建说明

本项目以 APK 形式发布，使用 apktool 反编译、修改 smali/资源后重新打包：

```powershell
java -jar apktool.jar d -f ShadowRoute-1.0.1.apk -o decoded
# 修改 decoded/smali*、decoded/res
java -jar apktool.jar b -f decoded -o build/unsigned.apk
zipalign -p -f 4 build/unsigned.apk build/aligned.apk
apksigner sign --ks keystore.jks --ks-key-alias cnsd `
  --v1-signing-enabled true --v2-signing-enabled true --v3-signing-enabled true `
  --out ShadowRoute-1.0.1.apk build/aligned.apk
```

签名密钥不随仓库提供；如需自行构建，请使用你自己的 keystore。

## 已知问题

- 百度地图 AK 的 Web 服务（逆地理编码/地点检索）需要在百度控制台单独开通，否则地址搜索可能不可用；地图显示与路线模拟不受影响。
- 路线到达终点后，前台服务会保持最后一个坐标和最后一次速度；点“停止”会将速度归零。
- 仅提供 arm64-v8a 原生库，32 位设备无法运行。
- 部分应用会检测 `Location.isFromMockProvider()`，此类应用可能忽略模拟位置。

## 免责声明

- 本软件仅供 Android 开发学习、调试与个人测试使用。
- 请勿用于考勤代打卡、校园跑代跑、运动数据伪造、游戏作弊等违反平台规则或法律法规的行为。
- 使用本软件产生的一切后果由使用者自行承担，作者不承担任何责任。
- 百度地图 SDK 及其相关资源版权归百度所有；本项目仅按其 SDK 许可进行集成。

## 致谢

- [ZCShou/GoGoGo](https://github.com/ZCShou/GoGoGo)：原始开源虚拟定位项目（GPL-3.0）
- 百度地图 Android SDK
- AndroidX / Material Components

## 作者

- GitHub：[@frandl-escarle](https://github.com/frandl-escarle)

## License

本项目基于 GoGoGo 修改，遵循 **GPL-3.0**。
完整许可证文本见 [GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)。
