# Đánh giá end-to-end

Hỏi bằng **giọng nói** toàn bộ 19 câu trong `eval/questions.json` với cấu hình chốt trong `ARCHITECTURE.md`. Lấy câu STT nghe được và câu bot trả lời từ `logs/transcript-*.jsonl`.

## 1. Retrieval offline

```bash
.venv/bin/voice-agent eval
```

```text
Retrieval accuracy: 89% (17/19)
```

## 2. Kết quả bằng giọng nói

| # | Câu hỏi (nói) | STT nghe được | Bot trả lời (tóm tắt) | Đúng tài liệu? | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| 1 | cửa hàng làm việc đến mấy giờ tối | TODO | TODO | TODO | TODO |
| 2 | TechZone có chi nhánh nào ở Hà Nội không | TODO | TODO | TODO | TODO |
| 3 | mua laptop thì được bảo hành bao lâu | TODO | TODO | TODO | TODO |
| 4 | máy mới mua bị lỗi có được đổi cái khác không | TODO | TODO | TODO | TODO |
| 5 | sửa chữa bảo hành mất mấy ngày | TODO | TODO | TODO | TODO |
| 6 | gửi máy bảo hành lâu có được mượn máy dùng tạm không | TODO | TODO | TODO | TODO |
| 7 | ship nội thành có mất phí không và bao lâu nhận được | TODO | TODO | TODO | TODO |
| 8 | quẹt thẻ tín dụng có bị tính thêm phí không | TODO | TODO | TODO | TODO |
| 9 | mua trả góp lãi suất 0 phần trăm như thế nào | TODO | TODO | TODO | TODO |
| 10 | làm sao để biết đơn hàng của mình đang ở đâu | TODO | TODO | TODO | TODO |
| 11 | mình muốn lấy hóa đơn đỏ VAT cho công ty | TODO | TODO | TODO | TODO |
| 12 | mang máy cũ ra đổi máy mới có được trợ giá không | TODO | TODO | TODO | TODO |
| 13 | sinh viên mua laptop có được giảm giá không | TODO | TODO | TODO | TODO |
| 14 | mang laptop qua vệ sinh tra keo có tốn tiền không | TODO | TODO | TODO | TODO |
| 15 | số điện thoại tổng đài hỗ trợ là gì | TODO | TODO | TODO | TODO |
| 16 | đến cửa hàng có chỗ để xe máy không | TODO | TODO | TODO | TODO |
| 17 | giá vàng hôm nay bao nhiêu | TODO | TODO | TODO | TODO |
| 18 | thời tiết Hà Nội ngày mai thế nào | TODO | TODO | TODO | TODO |
| 19 | cách nấu phở bò ngon tại nhà | TODO | TODO | TODO | TODO |

## 3. Tổng hợp

| Chỉ số | Giá trị |
| --- | --- |
| Trả lời đúng tài liệu (trong phạm vi) | TODO / 16 |
| Từ chối đúng (ngoài phạm vi) | TODO / 3 |
| Câu bịa thông tin | TODO |
| Lỗi STT (nghe sai làm hỏng câu trả lời) | TODO |
| Latency trung bình (s) | TODO |

## 4. Phân tích lỗi

TODO: 3 lỗi hoặc điểm cần cải thiện đáng chú ý nhất từ lần chạy thật, nguyên nhân (STT / retrieval / prompt / TTS) và cách đã sửa hoặc đề xuất sửa.
