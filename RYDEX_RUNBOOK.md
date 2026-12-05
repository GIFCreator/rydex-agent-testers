# Rydex AI Multi-Device Testers — Hướng dẫn Vận hành (Đợt 2)

Repo runner **PUBLIC** này được khởi tạo từ [`pierridotite/mobile-agent-testers`](https://github.com/pierridotite/mobile-agent-testers) dành riêng cho **Rydex**.
- **Không chứa mã nguồn hay secret của Rydex.**
- Mọi ảnh chụp màn hình, video và báo cáo lỗi đều được mã hoá bằng `results_public.pem` trước khi tải lên GitHub Artifacts; chỉ máy có private key tại `~/.mobile-agent-testers/GIFCreator_rydex-agent-testers.pem` mới giải mã được.

---

## 1. Cấu hình Secret trên GitHub (chỉ làm 1 lần)

Vào `https://github.com/GIFCreator/rydex-agent-testers/settings/secrets/actions`:

- Đã cài sẵn tự động: `ARTIFACT_PASSPHRASE` (bảo vệ artifact APK/iOS build).
- **Bạn cần thêm 1–2 secret sau:**
  1. **Bắt buộc cho mọi lượt AI:** `CLAUDE_CODE_OAUTH_TOKEN` (chạy `claude setup-token` nếu dùng gói Claude Pro/Max) **hoặc** `ANTHROPIC_API_KEY` (trả theo token) **hoặc** `LLM_API_KEY` (nếu dùng model rẻ hơn qua OpenRouter/DeepSeek + input `llm_base_url`).
  2. **Chỉ cần khi chạy Android / iOS build từ repo private `GIFCreator/Rydex`:** `SOURCE_REPO_TOKEN` — tạo GitHub **Fine-grained Personal Access Token** với quyền **chỉ đọc (`Contents: Read`)** duy nhất cho repository `GIFCreator/Rydex`.
     > Mẹo: Chạy test **Mobile Web** trên `https://rydex.vn` hoạt động ngay chỉ với secret (1), **không cần `SOURCE_REPO_TOKEN`**.

---

## 2. Bộ 12 Persona chuyên biệt cho Rydex (`personas.json`)

| Nền tảng | Danh sách ID | Mục đích chính |
|---|---|---|
| **Android (5)** | `minh-small-android`, `lan-a11y-200`, `nam-fast-dark`, `hung-flaky-net`, `tuan-owner-tablet` | Màn nhỏ Nexus 5X + chữ 130%, chữ 200% + tương phản cao, Dark Mode bấm nhanh, mạng `flaky`, Pixel Tablet + mù màu `deuteranopia`. |
| **iOS (3)** | `huong-iphone-se`, `khoa-iphone-pro`, `thao-ipad` | iPhone SE chữ lớn, iPhone 16 Pro Dark Mode + Reduce Motion, iPad Air chữ trợ năng lớn. |
| **Mobile Web (4)** | `web-guest-browse`, `web-partner-center`, `web-academy`, `web-stress-input` | Safari/Chrome mobile trên `https://rydex.vn` cho khách vãng lai, cổng đối tác trung tâm, học lái xe, gõ dấu tiếng Việt + link hỗ trợ. |

---

## 3. Các lệnh chạy nhanh (`gh workflow run`)

> Chạy trong thư mục `rydex-agent-testers` với tài khoản GitHub `GIFCreator`:

### A. Chạy ngay 4 Mobile Web Personas trên `https://rydex.vn` (Miễn phí Linux runner, ~6–8 phút)
```bash
gh workflow run agent-testers.yml \
  -f android_personas=none \
  -f ios_personas=none \
  -f web_personas=all \
  -f web_url=https://rydex.vn \
  -f brief=briefs/rydex-academy-partner.md
```
*(Có thể thay `-f brief=briefs/rydex-renter-e2e.md` hoặc `briefs/rydex-map-all-screens.md`.)*

### B. Chạy song song 5 Android + 3 iOS trên bản build `mock` của `GIFCreator/Rydex` (~20–30 phút)
```bash
gh workflow run agent-testers.yml \
  -f source_repo=GIFCreator/Rydex \
  -f ref=main \
  -f app_dir=. \
  -f app_id=com.rydex.app \
  -f framework=expo \
  -f android_build="if [ ! -f google-services.json ]; then node -e \"const fs=require('fs');const p=JSON.parse(fs.readFileSync('app.json','utf8'));if(p.expo?.android)delete p.expo.android.googleServicesFile;fs.writeFileSync('app.json',JSON.stringify(p,null,2));\"; fi; npm ci && EXPO_PUBLIC_API_MODE=mock CI=1 npx expo prebuild --platform android --no-install && cd android && ./gradlew assembleRelease -PreactNativeArchitectures=x86_64 --no-daemon" \
  -f apk_path=android/app/build/outputs/apk/release/app-release.apk \
  -f ios_build="npm ci && EXPO_PUBLIC_API_MODE=mock CI=1 npx expo prebuild --platform ios --no-install && (cd ios && pod install) && xcodebuild -workspace ios/Rydex.xcworkspace -scheme Rydex -configuration Release -sdk iphonesimulator -destination 'generic/platform=iOS Simulator' -derivedDataPath ios/dd EXCLUDED_ARCHS=x86_64 ONLY_ACTIVE_ARCH=YES CODE_SIGNING_ALLOWED=NO build" \
  -f ios_app_path=ios/dd/Build/Products/Release-iphonesimulator/Rydex.app \
  -f android_personas=all \
  -f ios_personas=all \
  -f brief=briefs/rydex-map-all-screens.md \
  -f record_video=true
```
*(Muốn chạy riêng Android nhanh hơn trước: thêm `-f ios_personas=none`.)*

### C. Chạy chế độ vẽ bản đồ toàn bộ màn hình (`map=robot+agent`) trên 1 máy Android + tạo replay trace miễn phí
```bash
gh workflow run agent-testers.yml \
  -f source_repo=GIFCreator/Rydex \
  -f ref=main \
  -f app_dir=. \
  -f app_id=com.rydex.app \
  -f android_build="if [ ! -f google-services.json ]; then node -e \"const fs=require('fs');const p=JSON.parse(fs.readFileSync('app.json','utf8'));if(p.expo?.android)delete p.expo.android.googleServicesFile;fs.writeFileSync('app.json',JSON.stringify(p,null,2));\"; fi; npm ci && EXPO_PUBLIC_API_MODE=mock CI=1 npx expo prebuild --platform android --no-install && cd android && ./gradlew assembleRelease -PreactNativeArchitectures=x86_64 --no-daemon" \
  -f apk_path=android/app/build/outputs/apk/release/app-release.apk \
  -f android_personas=minh-small-android \
  -f ios_personas=none \
  -f map=robot+agent \
  -f brief=briefs/rydex-map-all-screens.md
```

---

## 4. Theo dõi & Giải mã báo cáo về máy

```bash
# 1. Xem trạng thái run mới nhất
gh run list --workflow=agent-testers.yml --limit 5
gh run watch <RUN_ID>

# 2. Tải & giải mã toàn bộ ảnh chụp + video + SUMMARY.md (tự dùng ~/.mobile-agent-testers/GIFCreator_rydex-agent-testers.pem)
bash scripts/collect.sh <RUN_ID>
```
Báo cáo tổng hợp sau giải mã nằm tại `runs/<RUN_ID>/SUMMARY.md` (đã có trong `.gitignore`).
