# 阿本影视（改名版）构建

已改：app_name → 阿本影视（中英文两个 strings.xml）

## 你还差两步（在 GitHub 网页上，共 1 分钟）

### 1. 把 workflow 放对位置
本仓库根目录有 `ABEN_BUILD_WORKFLOW.yml`，请把它**复制到** `.github/workflows/build-aben.yml`
（GitHub 网页：点开 ABEN_BUILD_WORKFLOW.yml → 右上 "..." / "Copy raw file"，
　再进 `.github/workflows/` → Add file → Create new file → 文件名填 `build-aben.yml` → 粘贴 → Commit）

### 2. 填 4 个 Secrets（Settings → Secrets and variables → Actions）
| Name | Value |
|---|---|
| `ABEN_KEYSTORE_BASE64` | 本仓库根目录 `ABEN_KEYSTORE.b64` 的全文 |
| `ABEN_KEYSTORE_PASSWORD` | `aben123456` |
| `ABEN_KEY_ALIAS` | `aben` |
| `ABEN_KEY_PASSWORD` | `aben123456` |

### 3. 跑
Actions → Build AbenYingshi (leanback) → Run workflow
→ 约 20 分钟后 Releases 里出现 APK

## 结果
- 应用名：阿本影视
- 图标：NewTV2 原图标
- 包名：com.fongmi.android.tv（与 NewTV2 原版同）
- 架构：arm64-v8a / armeabi-v7a
