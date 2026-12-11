# Smart Voucher AI V5 – Free Edition

Bản mã nguồn thử nghiệm nâng cấp từ V4. Không cần Ollama hay máy chủ Windows cho Android. Chưa build APK hoặc kiểm thử trên thiết bị thật. Windows dùng Tkinter, Android dùng Java và ML Kit, AGP 8.7.3, SDK 35, JDK 17. Firebase REST không cần google-services.json.

## 1. Tài khoản miễn phí
- https://aistudio.google.com/apikey : tạo API key trong project không bật billing. Chọn model còn hỗ trợ free tier trong tài khoản (mặc định gemini-2.5-flash-lite, có thể đổi). Không đảm bảo model mặc định còn khả dụng. Hạn mức ứng dụng mặc định 30 lượt/ngày/thiết bị, không phải hạn mức Google. Khi lỗi API dùng từ khóa. Không bật billing.
- https://console.firebase.google.com/ : tạo project Spark, bật Authentication > Email/Password, tạo một user trong Users. Tạo Firestore database, dán nội dung firebase/firestore.rules vào Rules và Publish. Lấy Project ID và Web API Key trong Project settings (hoặc đăng ký Web app để xem apiKey). Dùng cùng email/mật khẩu trên hai thiết bị.
- Chỉ gửi nội dung voucher cần thiết; Gemini free tier có thể dùng dữ liệu để cải thiện dịch vụ. Không dùng cho tin nhắn riêng tư. API key và mật khẩu được lưu cục bộ dạng văn bản trong bản thử nghiệm; không chia sẻ config.json, không phát hành công khai APK đã cấu hình. Dùng tài khoản Firebase riêng.

## 2. Windows
Cài Python 3.12 nếu chưa có (`winget install --id Python.Python.3.12 -e`). Mở CMD trong thư mục giải nén SmartVoucherAI_V5, chạy từng lệnh:

```
py -3.12 -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -r requirements.txt
python gui.py
```

Nhập Gemini key, model, nhu cầu, từ khóa, Firebase Project ID, Web API Key, email, mật khẩu. Thêm nhóm theo đúng tiêu đề thông báo Zalo, lưu rồi Bắt đầu. Windows Notification Listener có thể cần đóng gói MSIX và quyền hệ thống; chưa cung cấp MSIX, nên đọc thông báo tự động Windows chưa được bảo đảm. OCR cần Tesseract và dữ liệu vie+eng, thêm tesseract.exe vào PATH. Nút OCR cho phép chọn ảnh thủ công.

## 3. Android
Mở thư mục android bằng Android Studio. Chọn Gradle JDK 17. Dự án chưa có Gradle Wrapper; dùng script prepare-gradle.bat ở thư mục android để tải Gradle 8.9 từ máy chủ chính thức và tạo wrapper, sau đó chạy gradlew.bat assembleDebug. Hoặc cấu hình Gradle 8.9 local trong IDE. Cần Internet khi tải thư viện lần đầu. APK nằm ở app/build/outputs/apk/debug/app-debug.apk nếu build thành công.

Bật USB debugging trên điện thoại, kết nối USB, chấp nhận xác thực. Trong CMD ở thư mục android:

```
"%ANDROID_HOME%\platform-tools\adb.exe" devices
"%ANDROID_HOME%\platform-tools\adb.exe" install -r app\build\outputs\apk\debug\app-debug.apk
```

Mở app, nhập nhóm mỗi dòng `Tên nhóm | Nhu cầu riêng`, thêm # đầu dòng để tắt. Nhập từ khóa, Gemini key, model và thông tin Firebase như Windows, bấm Lưu bộ lọc. Cấp quyền đọc thông báo và quyền hiển thị thông báo. Kiểm tra bằng tin Zalo thật. Nếu Zalo không tạo thông báo hoặc tiêu đề khác tên nhóm, app không đọc được. Android có thể giới hạn quyền ứng dụng cài ngoài hoặc chạy nền. OCR chỉ đọc ảnh chọn thủ công.

## 4. Đồng bộ
Bấm Đẩy cấu hình đã lưu ở một thiết bị rồi Tải cấu hình ở thiết bị kia. Cấu hình đẩy sau ghi đè cấu hình trước. Voucher phù hợp được thử tải lên Firestore; xem Lịch sử chung. Không đồng bộ API key. Bản này chưa có hàng đợi retry khi mất mạng, đồng bộ realtime, phân trang lịch sử đầy đủ, chống thông báo trùng giữa thiết bị hay lưu bí mật mã hóa. Bộ lọc từ khóa trước AI có thể bỏ sót tin không chứa từ khóa. Android lưu lịch sử giới hạn trong SharedPreferences. Android AI trả kết quả match; chưa có giao diện trích xuất đầy đủ giá/mã. Không tự tắt thông báo Zalo.

## 5. Kiểm thử
Python đã kiểm tra cú pháp và bộ lọc cục bộ. Chưa xác nhận Gemini/Firebase thật, quyền Windows, Gradle build hay APK. Không có API key trong gói. Nếu build lỗi, gửi log (che API key/mật khẩu).
"# -c-chat-Zalo" 
