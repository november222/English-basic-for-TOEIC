# English basic for TOEIC

Khóa học TOEIC cơ bản cho người Việt: 8 tuần, 56 buổi, mỗi buổi khoảng 60 phút.

- 560 từ vựng, mỗi từ có phiên âm IPA, tiếng Hàn, tiếng Việt và nút nghe phát âm
- 41 bài giảng ngữ pháp (có bài phân tích câu: từ loại, cụm từ, thành phần câu)
- 8 bài tập tuần chấm tự động, 7 bài đọc ngắn
- Phần Phiên âm riêng: hướng dẫn đọc IPA cho người Việt, nghe mẫu, luyện tai
- Luyện nghe: nhắc lại câu mẫu, chép chính tả, nghe từ chọn nghĩa
- Tích hoàn thành từng buổi, tiến độ lưu trong trình duyệt (localStorage)

## Chạy

Mở bằng một web server tĩnh (cần để tải `data.json`):

```
python3 -m http.server 8000
```

rồi vào http://localhost:8000. Cũng có thể bật GitHub Pages cho nhánh `main`.

Âm thanh dùng giọng đọc của trình duyệt (Web Speech API), chất lượng tùy thiết bị.

## Tài liệu PDF

Thư mục `pdf/`:
- `TOEIC_lo_trinh_giai_doan_1.pdf`: bản in của giai đoạn 1
- `Huong_dan_doc_phien_am_IPA.pdf`: hướng dẫn đọc IPA cho người Việt
