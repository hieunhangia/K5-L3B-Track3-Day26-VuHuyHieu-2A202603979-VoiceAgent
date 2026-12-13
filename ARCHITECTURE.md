# Voice Agent Architecture Record

## 1. System overview

**Domain:** Hỏi đáp dịch vụ, chính sách bảo hành, đổi trả, giao hàng và ưu đãi của cửa hàng công nghệ **TechZone**.
**Người dùng mục tiêu:** Khách hàng cần tra cứu nhanh thông tin mua sắm, bảo hành, thanh toán qua giọng nói.
**Phạm vi:** 16 chủ đề trong `knowledge/faq.md` (giờ mở cửa, chi nhánh, bảo hành, đổi trả 30 ngày, thời gian sửa chữa, máy dùng tạm, giao hàng, thanh toán, trả góp 0%, tra cứu đơn, xuất hóa đơn VAT, thu cũ đổi mới, ưu đãi học sinh/sinh viên, vệ sinh laptop, tổng đài, gửi xe).
**Ngoài phạm vi:** Thời tiết, giá vàng, nấu ăn hoặc kiến thức ngoài tài liệu → từ chối lịch sự và gợi ý hỏi chủ đề TechZone.

```text
Mic ─► WebRTC ─► Silero VAD ─► Gemini STT ─► Google LLM ◄──► search_knowledge (16 mục)
                                                 │
Loa ◄── WebRTC ◄─────────────── Gemini TTS ◄─────┘
                                     └─► logs/transcript-<session>.jsonl
```

## 2. Thành phần và cấu hình chốt

| Thành phần | Provider / model | Tham số chính | Lý do chọn |
| --- | --- | --- | --- |
| STT | Gemini (`GeminiSTTService` / `gemini-3.5-transcribe-live`) | `AGENT_LANGUAGE=vi` | Dùng chung `GEMINI_API_KEY`, hỗ trợ streaming tiếng Việt |
| LLM | Gemini (`GoogleLLMService` / `gemini-3.6-flash`) | `temperature=0.3`, `max_tokens=300` | Hỗ trợ function calling cho `search_knowledge`, phản hồi nhanh |
| TTS | Gemini (`GeminiTTSService` / `gemini-3.8-flash-lite-tts`) | `voice=Kore`, `language=vi` | Dùng chung `GEMINI_API_KEY`, hỗ trợ `TTS_INSTRUCTIONS` tiếng Việt |
| VAD / turn-taking | Silero (`SileroVADAnalyzer`) | `stop_secs=0.2`, `confidence=0.7`, `ALLOW_INTERRUPTIONS=true` | Đạt 1s latency ở CP4, không bị cắt lời khi dùng tai nghe |
| Knowledge base | `knowledge/faq.md` (16 mục TechZone) | `KB_TOP_K=3`, `KB_MIN_SCORE=0.2` | Đạt 89% (17/19) trên `voice-agent eval` offline |

## 3. Grounding và an toàn

- System prompt trong `src/voice_agent/prompts.py` bắt buộc:
  1. Luôn trả lời bằng tiếng Việt, tối đa 3 câu ngắn, không dùng markdown, emoji, bảng hay gạch đầu dòng để phù hợp đọc thành tiếng.
  2. Mọi câu hỏi về kiến thức đều phải gọi tool `search_knowledge` trước khi trả lời và chỉ dùng thông tin tool trả về, không bịa.
  3. Khi `search_knowledge` trả về `found=false`, bot nói `"Xin lỗi, mình chưa có thông tin này trong tài liệu."` và gợi ý hỏi chủ đề khác.
  4. Câu chào hỏi, cảm ơn, tạm biệt trả lời tự nhiên không cần gọi tool; câu mơ hồ thì hỏi lại 1 câu ngắn.
- Bảo mật & log: `TranscriptLogger` (`src/voice_agent/transcript.py`) chỉ ghi text từng lượt (`ts`, `session`, `role`, `text`, `interrupted`, `greeting`) vào `logs/transcript-*.jsonl`; không ghi âm thanh, không ghi API key. File `.env` và `logs/*` nằm trong `.gitignore`.

## 4. Thí nghiệm tuning

Đo latency = từ lúc ngừng nói đến lúc nghe tiếng đầu tiên của bot (bấm giờ hoặc cộng TTFB trong log terminal). Mỗi cấu hình hỏi cùng 6 câu cố định.

| # | Thay đổi so với baseline | Latency TB (s) | Số lần bị cắt lời | Đúng / tổng | Nhận xét |
| --- | --- | ---: | ---: | ---: | --- |
| 0 | Baseline (`.env`: `VAD_STOP_SECS=0.2`, `LLM_TEMPERATURE=0.3`, `LLM_MAX_TOKENS=300`, `KB_TOP_K=3`) | 1 | 0 | 6/6 | Nhanh nhất (1s), không bị cắt lời kể cả câu ngập ngừng |
| 1 | `VAD_STOP_SECS=0.6` | 2 | 0 | 6/6 | Chậm hơn 1s so với baseline, không tăng thêm độ chính xác |
| 2 | `VAD_STOP_SECS=1.0` | 3 | 0 | 6/6 | Chờ quá lâu (3s), hội thoại kém tự nhiên |
| 3 | `VAD_STOP_SECS=0.6`, `LLM_MAX_TOKENS=150`, `LLM_TEMPERATURE=0.2`, `KB_TOP_K=2` | 2 | 0 | 6/6 | Câu trả lời gọn hơn nhưng tổng latency vẫn là 2s do `VAD_STOP_SECS=0.6` |

Kết luận cấu hình chốt và trade-off: Chọn **cấu hình #0 (`VAD_STOP_SECS=0.2`)** làm cấu hình chốt vì cho độ trễ trung bình thấp nhất (**1s**), đạt **6/6** và **0 lần bị cắt lời** khi dùng tai nghe. Tăng `VAD_STOP_SECS` lên `0.6s` và `1.0s` làm độ trễ tăng lên `2s` và `3s` mà không cải thiện thêm kết quả đúng.

## 5. Failure policy

| Tình huống | Hành vi mong muốn | Đã kiểm tra? |
| --- | --- | --- |
| Câu hỏi ngoài tài liệu | Từ chối lịch sự, gợi ý chủ đề khác | Đã kiểm tra trong CP4 (câu giá vàng từ chối đúng) |
| STT nghe sai / câu mơ hồ | Hỏi lại một câu ngắn | TODO |
| Người dùng ngắt lời | Bot dừng phát ngay và lắng nghe câu mới (`ALLOW_INTERRUPTIONS=true`) | TODO |
| Provider lỗi 401/429/timeout | `voice-agent check --online` báo rõ mã lỗi HTTP trước khi chạy | TODO |
| Người dùng im lặng lâu | Bot giữ kết nối và chờ lượt nói mới | TODO |

## 6. Reproducibility

- Môi trường: Python `3.12.16`, `pipecat-ai 1.18.0`, `google-genai 3.9.0`, Linux.
- Lệnh kiểm tra: `.venv/bin/voice-agent check --online` và `.venv/bin/voice-agent eval`.
- Lệnh chạy agent: `.venv/bin/voice-agent run` (mở `http://localhost:7860/client`).
- Mạng / phần cứng khi đo latency: TODO
