# Dự Án TikTok Affiliate 100% AI (Veo 3): Góc Chill Văn Phòng (Hương Thơm & Trà/Cafe)

Dự án sản xuất video ngắn TikTok Affiliate **100% bằng AI (Google Veo 3 + Voice AI + CapCut)** được thiết kế tối ưu để làm việc linh hoạt trên **nhiều máy tính khác nhau qua Git**.

* **Định vị kênh (Umbrella Niche):** Không gian thư giãn, chăm sóc tinh thần cho dân văn phòng & Gen Z (22–34 tuổi).
* **Tổ hợp sản phẩm chủ lực (Hàng TikTok Shop Mall):**
  * **Mũi nhọn #1 (80% giai đoạn đầu - Ca tối):** Nến thơm, Tinh dầu cắm que khuếch tán, Xịt thơm phòng & chăn gối.
  * **Mũi nhọn #2 (20% -> 50% mở rộng - Ca trưa & tối):** Trà hoa cúc/thảo mộc thư giãn ngủ ngon, Cafe muối/Cold brew gói văn phòng.

---

## Cấu Trúc Thư Mục Dự Án

```text
tiktok/
├── README.md                                  # Hướng dẫn tổng quan & quy trình đồng bộ Git đa thiết bị
├── TRACKER_TIEN_DO.md                         # Nhật ký theo dõi tiến độ video, chỉ số view & đơn hàng
├── .gitignore                                 # Chặn file video nặng (.mp4/.mov) & file nháp cũ khỏi đẩy lên Git
├── docs/
│   ├── 01_CHIEN_LUOC_VA_LO_TRINH_21_NGAY.md   # Lộ trình 0 -> 1.000 Follow -> Nổ đơn & Quy tắc thuật toán
│   └── 02_DANH_SACH_SAN_PHAM_MALL.md          # Top 10 thương hiệu Mall hoa hồng cao & bảng lưu link Affiliate
├── prompts/
│   └── 03_KHO_PROMPT_VEO3_VA_KICH_BAN.md      # 10 Kịch bản chi tiết + Prompt Veo 3 ASMR copy-paste ăn ngay
└── assets/
    └── products_png/                          # Nơi lưu ảnh PNG tách nền sản phẩm thật (<5MB) để máy nào cũng mở được
```

---

## Quy Trình 20 Phút / Video (Làm Ở Bất Kỳ Máy Nào)

1. **Mở dự án & kéo bản cập nhật mới nhất về máy đang ngồi:**
   ```powershell
   git pull origin main
   ```
2. **Xem thứ tự video cần làm hôm nay:** Mở `TRACKER_TIEN_DO.md` và lấy kịch bản + Prompt tương ứng trong `prompts/03_KHO_PROMPT_VEO3_VA_KICH_BAN.md`.
3. **Render cảnh nền & ASMR (10 phút):** Copy Prompt dán vào **Google Veo 3** (khung dọc `9:16`, lấy âm thanh ASMR gốc: tiếng mưa, tiếng bấc nến gỗ lách tách, tiếng rót trà/đá viên leng keng).
4. **Tạo giọng đọc cố định (2 phút):** Dán lời thoại (45–60 chữ) vào **MiniMax Audio** hoặc **ElevenLabs** với đúng 1 mã Voice ID duy nhất của kênh.
5. **Ghép sản phẩm thật 100% trên CapCut (8 phút):**
   * Ghép 2 clip Veo 3 (0s–13s) + Cảnh nền bàn gỗ Bokeh (13s–18s).
   * Đưa ảnh PNG sản phẩm thật từ `assets/products_png/` vào 5 giây cuối (đổ bóng nhẹ, tuyệt đối không làm biến dạng logo/nhãn chai lọ).
   * Xuất video `.mp4`, chuyển qua điện thoại đăng TikTok (nhớ **bật nhãn Nội dung do AI tạo - AIGC**).
6. **Cập nhật tiến độ lên Git trước khi rời máy:**
   ```powershell
   git add .
   git commit -m "Cap nhat tien do video moi"
   git push origin main
   ```

---

## Lưu Ý Quan Trọng Khi Đồng Bộ Qua GitHub

* **Không đẩy file video `.mp4` / `.mov` lên Git:** GitHub giới hạn file nặng (100MB) và làm đầy repo rất nhanh. File `.gitignore` đã tự động chặn các đuôi video nặng — bạn cứ xuất video vào máy thoải mái mà không sợ lỗi khi `git push`.
* **Nên đẩy lên Git:** Các file kịch bản `.md`, bảng theo dõi `TRACKER_TIEN_DO.md`, và **ảnh PNG sản phẩm thật đã tách nền** bỏ trong `assets/products_png/` để sang máy khác không tốn công tải và tách nền lại.
* **Bảo mật Repo:** Nếu bạn lưu link Affiliate cá nhân hoặc số liệu doanh thu trong `TRACKER_TIEN_DO.md`, hãy chuyển chế độ repository `timduocroi` trên GitHub sang **Private** (Settings -> Danger Zone -> Change repository visibility -> Private).
