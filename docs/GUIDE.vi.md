# G-Labs Music Forge: hướng dẫn chi tiết

[Về README](../README.vi.md) · [duckspace.net/music-forge](https://duckspace.net/music-forge/)

---

## Không cần tài khoản

Music Forge **miễn phí**: không có gói trả phí, không mã bản quyền, không cần đăng nhập. Mô hình AI (Demucs, basic-pitch) và FFmpeg đã nằm sẵn trong bộ cài, nên không phải cài Python hay FFmpeg, và việc phân tích chạy được cả khi không có Internet.

Ứng dụng **tự cập nhật**: khi khởi động nó kiểm tra GitHub Releases, và huy hiệu phiên bản cho phép tải bản mới ngay trong ứng dụng. Trên Windows trình cài đặt sẽ chạy rồi mở lại ứng dụng; trên macOS ứng dụng đóng lại và mở tệp `.dmg` mới - kéo ứng dụng vào Applications để thay bản cũ, rồi mở lại.

---

## Lần chạy đầu tiên

1. **Mở ứng dụng.** Chấm engine trên thanh tiêu đề chuyển xanh khi engine phân tích đã sẵn sàng.
2. **Thêm bản nhạc** - kéo thả hoặc bấm **Chọn file**: tệp nhạc (MP3, WAV, M4A, AAC, FLAC, OGG, OPUS, WEBM, AIFF, WMA) hoặc MIDI (`.mid`, `.midi`). Thêm được nhiều tệp cùng lúc.
3. **Chọn trích xuất gì** - Nhạc không lời & vocal, Giai điệu → MIDI, Hợp âm, tông & tempo, Sheet nhạc; chọn nguồn chép sheet và độ chi tiết nốt.
4. Bấm **Bắt đầu xử lý** và theo dõi tiến độ từng bài ở **Các bản phân tích**.
5. Khi bài báo **Xong**, bấm **Xem kết quả** để nghe thử, nghe theo hợp âm, phát sheet, hoặc mở thư mục rồi kéo tệp thẳng vào DAW.

---

## Tính năng

![G-Labs Music Forge](screenshots/vi/cover.webp)

- **Tách stem & nhạc không lời** - Demucs tách vocal / trống / bass / nhạc cụ khác. Bản nhạc không lời tạo bằng cách trừ vocal khỏi bản gốc, nên phần nhạc giữ nguyên chất lượng. Bật **Giữ đủ các stem** để lấy thêm trống, bass và nhạc cụ khác.
- **Giai điệu → MIDI** - basic-pitch chép giai điệu hát thành một dòng lead một bè (`melody.mid`). Cổng năng lượng vocal chặn tiếng sót sau tách sinh nốt "ma" ở những đoạn không ai hát.
- **Nguồn chép sheet & độ chi tiết nốt** - chép sheet từ **Tự động · Vocal · Nhạc · Cả bài**, kèm độ chi tiết **Gọn / Chuẩn / Chi tiết** đánh đổi luyến láy lấy độ dễ đọc.
- **Hợp âm, tông & tempo** - vòng hợp âm theo nhịp với chế độ nghe kèm: nhạc không lời chạy bên dưới, hợp âm đang phát sáng lên, bấm hợp âm bất kỳ để nhảy đến đúng đoạn.
- **Sheet nhạc biết tự chơi** - MusicXML khắc ngay trong ứng dụng; piano chơi đúng từng nốt trên sheet, nốt đang phát sáng lên và trang tự cuộn theo. Tốc độ phát 0.5-1.5× (giữ nguyên cao độ) và zoom.
- **Hợp âm 7, đổi tông & capo** - trang hợp âm ghi cả hợp âm 7, maj7, sus khi bài thật sự chơi, và hiển thị được vòng hợp âm ở tông khác hoặc theo thế bấm có capo (chỉ đổi tên hợp âm, nhạc phát vẫn ở tông gốc).
- **Chỉ xử lý một đoạn** - bật **Chỉ xử lý một đoạn** rồi nhập thời điểm bắt đầu và kết thúc để phân tích riêng một phần bài.
- **Xuất sheet ra PDF** - nút **Xuất PDF** lưu sheet đã khắc thành các trang A4.
- **Kết quả không mất khi tắt app** - các bài đã xong hiện lại trong danh sách ở lần mở sau, mở xem hoặc chạy lại được. Chạy lại sẽ thay thư mục kết quả cũ.
- **Hàng chờ nhiều bài** - thêm nhiều tệp, rồi **Bắt đầu xử lý / Tạm dừng** (bài đang chạy hoàn tất nốt) **/ Dừng hẳn** (huỷ luôn bài đang chạy).
- **Tạo lại theo tuỳ chọn hiện tại** - tick thêm mục trích xuất rồi bấm ↻ ở bài đã xong, hoặc kéo khung chọn nhiều hàng (Shift cộng, Alt trừ) rồi **Chạy mục đã chọn**.
- **Dùng MIDI có sẵn** - thả tệp `.mid` vào là ứng dụng dựng sheet và bản piano nghe thử thẳng từ đó, không cần tách stem.
- **Kết quả sẵn cho DAW** - mỗi bài một thư mục gồm MP3 nhạc không lời/stems, `melody.mid`, `sheet.mid` đã quantize, `sheet.musicxml`, `chords.json` và bản piano nghe thử MP3.
- **Cục bộ & riêng tư** - mọi thứ chạy trên máy bạn, không tải gì lên. Mạng chỉ dùng để kiểm tra bản cập nhật.
- **6 ngôn ngữ** - English, Tiếng Việt, 简体中文, Español, العربية (phải sang trái), Русский.

---

## Các trang

### 🎛 Cửa sổ chính - thêm bài &amp; hàng chờ

![Hàng chờ đang chạy](screenshots/vi/queue.webp)

Thêm bài ở bên trái, chọn **Trích xuất gì**, các bài sẽ vào **Các bản phân tích**. Mỗi hàng hiện bước đang chạy (giải mã, tách stem, chép giai điệu, khắc sheet…) và tiến độ. Từ mỗi hàng bạn có thể xem kết quả, mở thư mục, tạo lại theo tuỳ chọn hiện tại, huỷ hoặc xoá khỏi danh sách. **Nhật ký hoạt động** sao chép hoặc xuất ra được, còn **Cài đặt** chứa thư mục kết quả.

### 🎧 Nghe thử

![Nghe thử](screenshots/vi/listen.webp)

Nghe nhạc không lời, vocal và (nếu giữ) trống, bass, nhạc cụ khác, kèm nút tải từng tệp và bản piano nghe thử giai điệu.

### 🎸 Hợp âm

![Hợp âm](screenshots/vi/chords.webp)

Tông, tempo và vòng hợp âm theo nhịp. Bấm **Nghe theo hợp âm**: nhạc không lời phát, hợp âm đang chơi sáng lên, bấm hợp âm bất kỳ để nhảy đến đoạn đó.

### 🎼 Sheet nhạc

![Sheet nhạc](screenshots/vi/sheet.webp)

Bản MusicXML đã khắc. **Nghe thử sheet này** cho piano chơi đúng những gì được viết, có chỉnh tốc độ (0.5×-1.5×) và zoom. Bản chép là bản phác thảo có chủ đích - hãy xem như nháp để chỉnh tiếp, chưa phải sheet hoàn chỉnh.

### 📁 Tệp

Mọi tệp đầu ra của bài (MP3, `melody.mid`, `sheet.mid`, `sheet.musicxml`, `chords.json`) kèm nút **Tải về** và **Hiện trong thư mục**.

### 🌐 Ngôn ngữ

![Tiếng Ả Rập (RTL)](screenshots/06-rtl-arabic.png)

Đổi ngôn ngữ giao diện bất kỳ lúc nào; tiếng Ả Rập dùng bố cục phải sang trái đầy đủ.

---

## Cách hoạt động

```
bài hát.mp3 ──► giải mã ──► hợp âm/tông/tempo (chroma + Viterbi)
                    │
                    ├──► Demucs tách stem ──► nhạc không lời = bản gốc − vocal
                    │
                    └──► basic-pitch (ONNX) ──► melody.mid ──► quantize ──► sheet.musicxml
                                                        └──► piano nghe thử (render từ bản ĐÃ
                                                             quantize - nghe gì thấy nấy trên sheet)
```

Đoạn rap vốn dĩ chép ra dày nốt; độ chi tiết **Gọn** hợp nhất ở đó.
