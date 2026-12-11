# Dự Án TikTok Affiliate 100% AI (Google Vids / Veo 3): Góc Chill Văn Phòng (Hương Thơm & Trà/Cafe)

Dự án sản xuất video ngắn TikTok Affiliate **100% bằng AI (Ảnh Keyframe đồng nhất + Google Vids Image-to-Video + Voice AI + CapCut)** được thiết kế tối ưu để làm việc linh hoạt trên **nhiều máy tính khác nhau qua Git**.

* **Định vị kênh (Umbrella Niche):** Không gian thư giãn, chăm sóc tinh thần cho dân văn phòng & Gen Z (22–34 tuổi).
* **Tổ hợp sản phẩm chủ lực (Hàng TikTok Shop Mall):**
  * **Mũi nhọn #1 (80% giai đoạn đầu - Ca tối):** Nến thơm bấc gỗ, Tinh dầu cắm que khuếch tán, Xịt thơm phòng & chăn gối.
  * **Mũi nhọn #2 (20% -> 50% mở rộng - Ca trưa & tối):** Trà hoa cúc/thảo mộc thư giãn ngủ ngon, Cafe muối/Cold brew gói văn phòng.

---

## Cấu Trúc Thư Mục Dự Án

```text
tiktok/
├── README.md                                  # Hướng dẫn tổng quan & quy trình Google Vids + Git đa thiết bị
├── TRACKER_TIEN_DO.md                         # Nhật ký theo dõi tiến độ video, chỉ số view & đơn hàng
├── .gitignore                                 # Chặn file video nặng (.mp4/.mov) khỏi đẩy lên Git
├── .agents/
│   └── skills/
│       └── google-vids-keyframe/
│           └── SKILL.md                       # Skill tự động vẽ ảnh Keyframe 9:16 đồng nhất + xuất Motion Prompt Google Vids
├── docs/
│   ├── 01_CHIEN_LUOC_VA_LO_TRINH_21_NGAY.md   # Lộ trình 0 -> 1.000 Follow -> Nổ đơn & Quy tắc thuật toán
│   └── 02_DANH_SACH_SAN_PHAM_MALL.md          # Top 10 thương hiệu Mall hoa hồng cao & bảng lưu link Affiliate
├── prompts/
│   └── 03_KHO_PROMPT_VEO3_VA_KICH_BAN.md      # Kho Kịch bản & Cặp Prompt [Ảnh trước -> Google Vids Motion sau]
└── assets/
    ├── room_anchors/                          # Ảnh gốc "Góc bàn chữ ký" (Đêm mưa & Nắng sớm) làm mốc đồng nhất mọi video
    ├── keyframes/                             # Các ảnh tĩnh 9:16 từng cảnh để Upload vào Google Vids
    └── products_png/                          # Ảnh PNG tách nền sản phẩm thật (<5MB) để ghép CapCut ở 5 giây cuối
```

---

## Quy Trình "Tạo Ảnh Trước $\rightarrow$ Google Vids Sau" (Khớp Bối Cảnh 100% Giữa Các Cảnh)

1. **Kéo bản cập nhật mới nhất về máy đang ngồi:**
   ```powershell
   git pull origin main
   ```
2. **Tạo bộ ảnh Keyframe `9:16` đồng nhất cùng 1 căn phòng (2 phút):**
   * *Cách nhanh nhất ngay trong Antigravity:* Gõ yêu cầu *"Tạo bộ ảnh keyframe Google Vids cho Video V01"* $\rightarrow$ Antigravity sẽ tự kích hoạt Skill `google-vids-keyframe` sinh ra các ảnh `9:16` khớp 100% vân bàn gỗ và đèn ngủ lưu vào `assets/keyframes/V01/`.
   * *Hoặc tự tạo:* Copy `[1. Image Prompt]` trong `prompts/03_KHO_PROMPT_VEO3_VA_KICH_BAN.md` dán vào Gemini / công cụ tạo ảnh.
3. **Đưa ảnh vào Google Vids biến thành Video 8s có tiếng ASMR (8 phút):**
   * Mở **Google Vids** $\rightarrow$ Vào **`File` $\rightarrow$ `Video size` $\rightarrow$ chọn `Vertical (9:16)`**.
   * Mở cột bên phải **`Generate (Veo)` $\rightarrow$ `Upload image`** $\rightarrow$ Chọn ảnh `scene_01.png` vừa tạo.
   * Dán dòng **`[2. Google Vids Motion Prompt]`** ngắn gọn tương ứng vào để lấy chuyển động mượt + tiếng ASMR gốc.
4. **Tạo giọng đọc cố định & Hậu kỳ CapCut (10 phút):**
   * Xuất lời thoại qua **MiniMax Audio / ElevenLabs** (1 mã Voice ID cố định).
   * Ghép trên **CapCut**: Cảnh 1 + Cảnh 2 + Phôi nền bàn gỗ đè ảnh PNG sản phẩm thật từ `assets/products_png/` ở 5 giây cuối $\rightarrow$ Xuất **`1080p` – `30fps` – `H.264 (.mp4)`** *(Tăng Sharpen `+10` trên CapCut; khi đăng TikTok bật **Cho phép tải lên chất lượng cao** + **Nội dung do AI tạo - AIGC**)*.
5. **Đồng bộ tiến độ & ảnh Keyframe lên GitHub trước khi rời máy:**
   ```powershell
   git add .
   git commit -m "Cap nhat tien do va keyframe video moi"
   git push origin main
   ```
