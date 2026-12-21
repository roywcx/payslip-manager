# 薪管家 · 工资 / 绩效 / 年终奖 / 个税 离线管理

完全离线的安卓 App：本地存储、不联网同步、不收集任何数据。
包名 `com.workbuddy.payslip`，覆盖安装不丢数据。

## 当前版本：**v5.84**（versionCode 117）

| 我要… | 下载 |
|---|---|
| 首次安装 / 换手机 | [`payslip-5.84.apk`](https://github.com/roywcx/payslip-manager/releases/download/v5.84/payslip-5.84.apk)（约 30MB，含 OCR 引擎） |
| 已经是旧版 | 打开 App 会自动提示；或「设置 → 在线更新 → 检查更新」（约 180KB，只换界面资源） |
| 看这次改了什么 | [`RELEASE-NOTES.md`](https://github.com/roywcx/payslip-manager/releases/download/v5.84/RELEASE-NOTES.md) · [全部版本](https://github.com/roywcx/payslip-manager/releases) |

## 本次更新

**本次更新 v5.84（2026-12-21）**
- 个税 App 的「收入纳税明细」是竖排版式（月份一行、收入一行、已申报税额一行），老解析要求月份和金额同行 → 一条都读不出
- 改为按月分块解析，按「收入 / 已申报税额」等标签取值；同行老版式仍兼容
- 同月多笔（正常工资 + 全年一次性奖金）自动累加；重复 OCR 行只算一次
- OCR 把中文拆成「所 得 项 目」也能正确合并（只合并同行，不跨行）
**上一版 v5.83（2026-12-21）**

## 在线更新怎么工作

- App 启动后自动比对 `roywcx/payslip-manager` 的 latest Release，有新版才弹窗，可「稍后」或「忽略此版本」。
- 资源包是**整包替换**：清单 `update.json` 带每个文件的 sha256，解压后逐文件核对，任一不符整包丢弃。
- `update.json` 用 RSA-2048 私钥签名，App 内置公钥验签；sha256 再比对一次。两道都过才切换。
- 原生能力、图标、24MB 的 OCR 引擎不在此列，随 APK 更新。

## Release 附件说明

| 文件 | 用途 |
|---|---|
| `payslip-5.84.apk` | 完整安装包（首次安装 / 换机） |
| `README.md` / `RELEASE-NOTES.md` | 本说明 / 该版本更新说明 |
| `update.json` + `update.json.sig` | 更新清单及其签名 |
| `web-5.84.zip` | 热更新资源包（不含 OCR 引擎） |

## 数据与隐私

- 所有记录保存在手机本地（`localStorage` + 原生快照），不上传、不联网同步。
- 备份导出为 JSON / Excel，由你自己保管；安全锁（指纹 / 密码 / 九点）只存本地哈希。
- 唯一的联网行为是「检查更新」：只读 GitHub 的公开 Release 信息。

## 作者

闻春潇 · © 2026 保留所有权利

_本 README 由发版脚本自动更新，对应版本 v5.84。_
