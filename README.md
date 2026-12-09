# Veo3 Studio (LongZenith) — Releases

Kho phát hành công khai cho tính năng **Tự cập nhật (Auto-Update)** của ứng dụng desktop **Veo3 Studio (LongZenith)**.

## Quy tắc tạo bản phát hành (Release)

1. **Tag version (bắt buộc semver):** `vMAJOR.MINOR.PATCH` (ví dụ: `v2.2.4`).
   - Không đánh dấu **Draft** hoặc **Pre-release** nếu muốn người dùng nhận cập nhật chính thức.
2. **File đính kèm hợp lệ (`.exe`):**
   - **Bản portable (Nuitka build):** `veo3-studio.exe` hoặc `veo3-studio-2.2.4.exe` *(app sẽ tự thay thế atomic, giữ nguyên thư mục `data/`, bản quyền và cấu hình)*.
   - **Bản cài đặt (Installer):** `veo3-studio-setup.exe` hoặc `Veo3Studio-Setup-2.2.4.exe` *(app tự dừng tiến trình nền rồi chạy bộ cài)*.
3. **Release notes:** Ghi các thay đổi/bản vá vào phần mô tả Release — nội dung sẽ hiển thị trực tiếp trên màn hình **Cập Nhật** trong app.

## Lệnh đẩy nhanh bằng GitHub CLI

```powershell
gh release create v2.2.4 .\Build_Exe\release\veo3-studio.exe 
  --repo nguyenhoanglong1870-dotcom/veo3-studio-releases 
  --title "Veo3 Studio v2.2.4" 
  --notes "- Sửa lỗi và cải thiện hiệu năng"
```