# BÀI LÀM PHA 2 – HACKATHON 02

- **Mã đề:** 07
- **Họ tên:** Nguyễn Trọng Nhân
- **Lớp:** HCM-KS26-CNTT2
- **Link repository Pha2:** https://github.com/IT108-CNTT2/HCM-KS26-CNTT2_PromptAI
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** ChatGPT

> Pha 2 (20 phút cuối). Mỗi mục: mở cuộc trò chuyện mới, gửi nguyên văn prompt đã viết trong bai_lam_pha1.md, dán câu trả lời và link chia sẻ vào đây. Xong, kéo thả file này vào repository Pha2.

## 4.2. Trích xuất tin nhắn đặt vé vào cổng ra JSON

**KET QUA AI**

```text
[
  {
    "loai_ve": "VECH",
    "ngay_choi": "2026-12-20",
    "nguoi_lon": 2,
    "tre_em": 1,
    "loai_tu": "nho",
    "ghi_chu": null
  },
  {
    "loai_ve": "VECN",
    "ngay_choi": "2027-01-03",
    "nguoi_lon": 3,
    "tre_em": 0,
    "loai_tu": null,
    "ghi_chu": "1 người đang bó bột tay"
  },
  {
    "loai_ve": "VEVIP",
    "ngay_choi": null,
    "nguoi_lon": 4,
    "tre_em": 0,
    "loai_tu": "lon",
    "ghi_chu": "1 bạn đi xe lăn"
  }
]
```

**Link trò chuyện:** https://chatgpt.com/share/6b07e4c1-839c-83ec-bb05-674da7f1bd7a

## 4.3. Báo giá bằng Chain-of-Thought

**KET QUA AI**

```text
### **Bước 1: Tính vé người lớn**

- Số lượng: 8 người lớn.
- Giá vé cả ngày (VECN): 250.000 đồng/người.

Tiền vé người lớn:

8 × 250.000 = **2.000.000 đồng**.

### **Bước 2: Tính vé trẻ em**

Trẻ em cao từ 1 m đến 1,4 m được tính 60% giá vé người lớn.

Giá vé mỗi trẻ em:

250.000 × 60% = 150.000 đồng.

Chi tiết:

| Trẻ em | Chiều cao | Quy tắc tính         | Tiền vé |
| ------ | --------- | -------------------- | ------- |
| Trẻ 1  | 1,05 m    | 60% giá vé người lớn | 150.000 |
| Trẻ 2  | 1,15 m    | 60% giá vé người lớn | 150.000 |
| Trẻ 3  | 1,2 m     | 60% giá vé người lớn | 150.000 |
| Trẻ 4  | 1,3 m     | 60% giá vé người lớn | 150.000 |
| Bé 1   | Dưới 1 m  | Miễn phí             | 0       |
| Bé 2   | Dưới 1 m  | Miễn phí             | 0       |

Tiền vé trẻ em:

4 × 150.000 = **600.000 đồng**.

### **Bước 3: Tính tiền vé**

Tiền vé người lớn + tiền vé trẻ em:

2.000.000 + 600.000 = **2.600.000 đồng**.

### **Bước 4: Giảm giá đoàn**

- Số người lớn: 8 người.
- Điều kiện giảm giá: Từ 8 người lớn trở lên.
- Đoàn đủ điều kiện giảm 10% trên tổng tiền vé.

Số tiền được giảm:

2.600.000 × 10% = **260.000 đồng**.

Tiền vé sau giảm:

2.600.000 − 260.000 = **2.340.000 đồng**.

### **Bước 5: Tính phụ thu**

- Số áo phao thuê: 6 chiếc.
- Giá thuê: 40.000 đồng/chiếc.
- Phụ thu không được giảm giá.

Tiền phụ thu:

6 × 40.000 = **240.000 đồng**.

### **Bước 6: Tính tổng tiền**

Tổng tiền = Tiền vé sau giảm + Phụ thu.

2.340.000 + 240.000 = **2.580.000 đồng**.

Tổng tiền báo giá: 2.580.000 đồng

[RESULT: 2580000 đồng]
```

**Link trò chuyện:** https://chatgpt.com/share/6b07e545-5df0-83ec-b086-8b38b2558c22

### b) Kiểm tra kết quả AI

Đúng

## 4.4. Dây chuyền xử lý khiếu nại – kết quả Trạm 1

**KET QUA AI**

```text
{
  "loai_su_co": "dong_khu_choi",
  "so_khach": 4,
  "so_khu_bi_dong": 2,
  "tom_tat": "Gia đình 4 người phản ánh 2 khu trò chơi đóng cửa cả ngày không được website thông báo trước."
}
```

**Link trò chuyện:** https://chatgpt.com/share/6b07e596-6144-83ec-a1c8-a9519b19533b

## 4.5. Prompt chấm bài theo Rubric

**KET QUA AI**

```text
| Tiêu chí | Điểm | Minh chứng | Đề xuất sửa |
| -------- | ---- | ---------- | ----------- |
| **Đúng thông tin (50%)** | **0/5** | **Lỗi 1:** "Vé chiều bên em 150k thôi ạ" — Sai vì giá vé VECH chuẩn là 180.000 đồng/vé người lớn, không phải 150.000 đồng. | |

```

**Link trò chuyện:**
